# 并发写入同一文件返回 409 EBUSY，导致 Agent 画布操作被误判为失败

- **仓库**：HBAI-Ltd/Toonflow-app
- **复现基线**：`origin/master` @ `28b90183`（本地 master `e5ab96d7` 落后 17 个提交，其后含多租户架构重构等改动）
- **涉及模块**：`apps/server/src/utils/workspace/files.ts`、`apps/web/src/lib/workspaceFiles.ts`、`apps/web/src/pages/workspace/panels/canvas/useCanvasTools.ts`
- **影响级别**：中——单机模式下 Agent 的并发写操作会随机失败，并触发重复执行

---

## 1. 现象

### 1.1 Agent 侧

Agent 操作画布时频繁收到 409，表现为工具调用失败：

```
Request failed with status code 409
```

关键在于**操作其实已经生效**，只是回执是失败。Agent 会据此重试，导致改动被叠加执行。实际会话记录：

> 四次 `node:setText` 均返回 409，但重读节点后确认全部已落盘（total 与文件长度一致）。

> Rename applied too (409 seems to be a "conflict" warning but operation lands).

> 之前因为 4 个子 Agent 并行写画布造成 409 冲突。

### 1.2 用户侧

- 画布保存失败时前端会弹 `ElMessage.error`，但节点改动已在内存中生效，重启后可能与界面不一致
- 4 个子 Agent 并行回填节点时，整轮工作会被 409 打断

---

## 2. 根因

问题由两层叠加造成。

### 2.1 第一层：文件锁冲突时立即失败，不等待

`apps/server/src/utils/workspace/files.ts`：

```ts
export function lockWorkspaceFiles(paths: string[]) {
  const keys = paths.map(path => process.platform === "win32" ? resolve(path).toLowerCase() : resolve(path));
  if (keys.some(path => [...busyFiles].some(busy => isWithin(path, busy) || isWithin(busy, path)))) {
    throw Object.assign(new Error("文件正在使用，请等待操作完成"), { status: 409, code: "EBUSY" });
  }
  keys.forEach(path => busyFiles.add(path));
  return () => keys.forEach(path => busyFiles.delete(path));
}
```

两个特性叠加：

1. **同步函数，冲突立即抛错**。文件锁只在一次文件操作期间持有（毫秒级），冲突是**瞬时**的，但这里没有任何等待或重试。
2. **按路径包含关系判定占用**（`isWithin(path, busy) || isWithin(busy, path)`），而不是仅判相等。锁住 `工作区/assets/a.md` 时，写 `工作区/assets` 也会被判冲突；反之亦然。实际冲突面比预期大。

### 2.2 第二层：保存失败被冒泡成「操作失败」

`apps/web/src/pages/workspace/panels/canvas/index.vue`：

```ts
await saving;
if (saveError) throw saveError;
```

画布保存失败会抛出；而 `apps/web/src/pages/workspace/panels/canvas/useCanvasTools.ts` 中每个非只读画布操作结束前都会等待保存：

```ts
if (!isCanvasRead(request.name) && !["selectNodes", "transcribeAudio", "developPlugin"].includes(request.name)) {
  await options.flushSave();
}
```

于是链路变成：

```
Agent 调 nodeTools
  → 节点数据已改完（内存中已生效）
  → flushSave() → 保存撞上文件锁 → 409 EBUSY
  → saveError 被 throw → 整个 MCP 工具调用失败
  → Agent 判定「操作失败」→ 重试 → 改动被重复执行
```

**这是最坏的一种失败**：副作用已经发生，回执却说失败。

### 2.3 第三层：前端完全没有 EBUSY 重试

`apps/web/src/lib/workspaceFiles.ts` 的 `write` / `writeTextSnapshot` 直接把 409 抛给调用方，不区分 `EBUSY`（瞬时冲突）与其它错误。

---

## 3. 最小复现

不需要 GUI，直接对写接口并发请求即可（Windows / macOS / Linux 通用）：

```js
// repro-409.mjs
const BASE = 'http://127.0.0.1:<桌面服务端口>';
const dir = '<工作区绝对路径>';
const target = 'repro.tmp';

const headers = {
  'Content-Type': 'application/octet-stream',
  'x-toonflow-local-client': '1',
  'x-toonflow-workspace': '1',
  Origin: BASE,
  Referer: `${BASE}/`,
};

const put = (body) => fetch(
  `${BASE}/api/workspaces/files/write?directory=${encodeURIComponent(dir)}&path=${encodeURIComponent(target)}`,
  { method: 'PUT', headers, body },
).then(async r => ({ status: r.status, text: await r.text() }));

const N = 16;
const results = await Promise.all(Array.from({ length: N }, (_u, i) => put(`value-${i}`)));
const ok = results.filter(r => r.status === 200).length;
const busy = results.filter(r => r.status === 409).length;

console.log(`成功: ${ok}/${N}   409 EBUSY: ${busy}/${N}`);
if (busy) console.log(results.find(r => r.status === 409).text);
// => 成功: 1/16   409 EBUSY: 15/16
// => {"code":409,"data":{"code":"EBUSY"},"message":"文件正在使用，请等待操作完成"}
```

桌面服务端口见 `app/bin/app.log` 中的 `桌面服务：http://127.0.0.1:xxxxx`。

> 12 并发时实测为 1 成功 / 11 个 409；16 并发为 1 成功 / 15 个 409。409 比例随并发数上升。

---

## 4. 修复方案

三层分别处理，对应三个根因。全部为**增量改动**，不改变现有函数签名。

### 4.1 后端：锁冲突时等待重试

`apps/server/src/utils/workspace/files.ts` 新增：

```ts
/**
 * 同 lockWorkspaceFiles，但遇到锁冲突时等待重试。
 * 锁只在一次文件操作期间持有，冲突是瞬时的；立即失败会让并发写入（如 Agent 并行回填节点）
 * 整轮报错，而重试几乎总能拿到锁。退避带随机抖动，避免并发请求同时重试再次撞锁。
 */
export async function lockWorkspaceFilesWhenAvailable(paths: string[], timeoutMs = 5000) {
  const deadline = Date.now() + timeoutMs;
  for (;;) {
    try {
      return lockWorkspaceFiles(paths);
    } catch (error) {
      if ((error as { code?: string }).code !== "EBUSY" || Date.now() >= deadline) throw error;
      await new Promise(resolve => setTimeout(resolve, 20 + Math.random() * 60));
    }
  }
}
```

**为什么不直接改 `lockWorkspaceFiles` 本身**：它是同步函数，被 30+ 处调用点使用（含插件安装、技能目录、素材库等）。改成 async 需要改动全部调用点，diff 风险大。新增一个异步包装保持原函数语义不变，只在高并发写路径上替换。

### 4.2 后端：高并发写路径改用等待锁

`apps/server/src/routes/workspaces/files/write.ts`：

```diff
-  const release = u.workspaceFile.lockWorkspaceFiles([path]);
+  const release = await u.workspaceFile.lockWorkspaceFilesWhenAvailable([path]);
```

`apps/server/src/utils/mcp/tools.ts`（MCP 文件工具）：

```diff
-    const release = lockWorkspaceFiles([source.path, ...(destination ? [destination.path] : [])]);
+    const release = await lockWorkspaceFilesWhenAvailable([source.path, ...(destination ? [destination.path] : [])]);
```

`apps/server/src/agent/tools/index.ts`（Agent 文件工具）：

```diff
-    const release = lockWorkspaceFiles(targets);
+    const release = await lockWorkspaceFilesWhenAvailable(targets);
```

```diff
-      const release = lockWorkspaceFiles([target]);
+      const release = await lockWorkspaceFilesWhenAvailable([target]);
```

### 4.3 前端：写文件遇 EBUSY 自动退避重试

`apps/web/src/lib/workspaceFiles.ts`：

```ts
// ACT: 服务端对同一文件的并发写入会立即返回 409 EBUSY（文件锁按路径包含关系判定）。
// 写入本身是幂等覆盖，锁占用只持续到那一次写入结束，退避重试即可拿到锁；
// 不重试会让并发保存直接失败，调用方（如 Agent）会误判操作失败而重复执行。
// 退避带随机抖动，避免并发请求同时重试再次撞锁。
const busyRetryDelays = [50, 100, 200, 400, 800, 1500];

function isFileBusy(error: unknown) {
  return axios.isAxiosError<{ data?: { code?: string } }>(error)
    && error.response?.status === 409
    && error.response.data?.data?.code === "EBUSY";
}

async function retryWhenBusy<T>(action: () => Promise<T>, signal?: AbortSignal): Promise<T> {
  for (let attempt = 0; ; attempt++) {
    try {
      return await action();
    } catch (error) {
      if (!isFileBusy(error) || attempt >= busyRetryDelays.length) throw error;
      signal?.throwIfAborted();
      const base = busyRetryDelays[attempt]!;
      await new Promise<void>(resolve => setTimeout(resolve, Math.round(base * (0.5 + Math.random()))));
    }
  }
}
```

`write` 与 `writeTextSnapshot` 改为经 `retryWhenBusy` 包装。

> **抖动是必需的**：固定退避会造成惊群——所有并发请求在同一个时刻重试、再次同时撞锁。实测固定退避（16 并发）只有 7 个成功，加抖动后配合 4.1 的服务端等待可达 16/16。

### 4.4 前端：保存失败不再判定整个画布操作失败

`apps/web/src/pages/workspace/panels/canvas/useCanvasTools.ts`：

```diff
             if (!isCanvasRead(request.name) && !["selectNodes", "transcribeAudio", "developPlugin"].includes(request.name)) {
-              await options.flushSave();
+              // ACT: 画布改动在操作完成时已落到内存，保存失败不再把整个操作判为失败。
+              // 否则调用方（Agent/MCP）会把已生效的操作当成失败而重复执行，改动被叠加；
+              // 顺带抛出的 409 会让 Agent 误判并发冲突而放弃整轮工作。
+              // 保存失败由界面提示，下一次保存会重新落盘；这里只把状态带回给调用方。
+              try {
+                await options.flushSave();
+              } catch (error) {
+                const saveWarning = `画布已改动但保存失败：${error instanceof Error ? error.message : String(error)}`;
+                return result && typeof result === "object" && !Array.isArray(result)
+                  ? { ...result, saveWarning }
+                  : { result, saveWarning };
+              }
             }
```

这样即使保存最终失败，Agent 拿到的是「已改动但保存失败」的明确提示，而不是一个语义相反的「失败」，从而不会盲目重试。保存失败仍会在界面上以 `ElMessage.error` 提示用户，且 `saveCanvasState` 中已有的 `if (saveError && ...) saveCanvas(...)` 会在下一次保存时重新落盘。

---

## 5. 验证结果

### 5.1 复现脚本（客户端零重试，纯服务端等待）

| 版本 | 成功 | 409 EBUSY | 耗时 |
| --- | --- | --- | --- |
| 修复前 | 1/16 | **15** | 48 ms |
| 修复后 | **16/16** | **0** | 181 ms |

### 5.2 客户端退避重试（固定退避 vs 加抖动）

固定退避 12 并发：7 成功 / 5 仍 409（惊群）。
加抖动 + 服务端等待：16/16 成功。

### 5.3 回归检查

- `apps/web` `vue-tsc`：通过（仅剩既有的 `electrobun.config.ts` 缺少 `.hutch/devkit` 类型声明报错，与本改动无关）
- `apps/server` `tsc`：通过（同上）
- `bun run build`（web / server）：通过
- 供应商文件未受影响：媒体供应商在 VM 沙箱中运行且禁止 import/require，本改动不涉及供应商的加载与执行路径；已确认现有自定义供应商文件为纯 `export default`、零 import/require，兼容沙箱限制。

---

## 6. 影响面与兼容性

| 位置 | 影响 |
| --- | --- |
| `lockWorkspaceFiles` | **未改动**，30+ 处调用点零影响 |
| `lockWorkspaceFilesWhenAvailable` | 新增导出，纯增量 |
| 写路由 / MCP 文件工具 / Agent 文件工具 | 锁冲突时改为等待，冲突消失后行为不变 |
| 前端 `workspaceFiles` | 仅对 `409 + EBUSY` 增加重试；`ESTALE`（文件已被其他编辑器修改）、`EEXIST` 等其它 409 不重试，语义正确 |
| 画布工具返回值 | 成功时结构不变；仅在保存失败时多一个 `saveWarning` 字段 |

### 与 `withWorkspaceWrite` 的关系

`28b90183` 引入了 `withWorkspaceWrite`（多租户存储配额事务）。它是**配额/事务协调**，不是并发控制：

- 首行即 `if (!isEnabled()) return write();` —— **单机模式直接透传，不参与并发控制**
- 在 write 路由中它包在 `lockWorkspaceFiles` **之后**，锁冲突先于它发生

因此 409 仍需由文件锁这一层解决。如果后续采纳本修复，**等待锁应放在 `withWorkspaceWrite` 之外的最外层**，避免在多租户事务内等待：

```ts
const release = await u.workspaceFile.lockWorkspaceFilesWhenAvailable([path]);   // 最外层
await u.workspace.withWorkspaceWrite({ bytes: bytes.byteLength, replace: exclusive ? undefined : path }, async () => {
  ...
});
finally { release(); }
```

---

## 7. 备选方案（供讨论）

若希望避免新增导出、让所有调用点统一受益，也可以把 `lockWorkspaceFiles` 改为 async 并在内部等待。代价是 30+ 处调用点需要改成 `await`，且 `lockWorkspaceFiles` 目前被用于插件安装、技能目录等低频路径，这些路径其实不需要等待重试。本方案选择按路径显式启用，把改动面控制在高并发写路径上。
