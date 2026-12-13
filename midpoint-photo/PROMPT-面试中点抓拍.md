# Prompt：面试「中间照片」动态中点抓拍优化

请帮我优化现有面试系统的候选人抓拍逻辑。开始修改前，请先阅读项目中现有的摄像头 `<video>` 获取方式、拍照工具函数、450s 定时抓拍逻辑和照片上传接口，沿用项目现有的技术栈、代码风格与上传接口。

## 1. 背景与目标
- **现状**：目前在「面试开始」「开始后固定 450s」「面试结束」各抓拍并上传 1 张候选人照片；服务端**没有**保存完整面试录像。
- **问题**：候选人若提前结束面试（例如只面了 4 分钟），原 450s 定时逻辑不会触发，或与实际中点严重偏离。
- **目标**：改为按候选人**实际面试总时长 $T$ 的中点 $T/2$** 确定中间照片（例如 4 分钟结束，则保存约第 2 分钟的照片）。
- **硬性约束**：不能长期占用浏览器内存、不能增加 CPU 负载或引发移动端卡顿，**桌面端与手机端共用同一套实现**。

## 2. 核心方案：等比间隔采样 + 半程淘汰

面试结束前无法预知总时长，因此不要试图提前猜中点，而是在内存中维护一个**上限极小的滚动候选池**，结束时回溯选中最接近 $T/2$ 的一张：

1. **面试开始**
   - 保留原有「开始照」抓拍与上传逻辑；**移除**原 450s 固定定时器。
   - 记录起始时间 `startPerf = performance.now()`，启动中点采样器。
2. **面试进行中（等比拉长间隔采样）**
   - 首次抓拍在开始后 `10s`（`initialDelayMs = 10_000`）。
   - 之后每次抓拍完成，按以下公式计算下一次抓拍时间点，并用**单次 `setTimeout`** 预约（不要高频轮询）：
     `nextTargetMs = Math.max(elapsedMs + 10_000, Math.round(elapsedMs * 1.15))`
   - 期间所有临时抓拍均**仅暂存内存，不提前上传**。
3. **每次抓完立刻「半程淘汰」（锁死内存上限）**
   - 原理：当前已进行 $t$ 毫秒，则最终中点必然 $\ge t/2$，早于 $t/2$ 的旧图永远不可能成为中点。
   - 每次新增快照后，计算 `half = currentElapsedMs / 2`，在按时间递增的缓冲数组中找到最后一个满足 `elapsedMs <= half` 的索引 `idx`；若 `idx > 0`，立即删除 `[0, idx)` 的全部旧快照（仅保留 `idx` 作为左边界）。
   - 效果：无论面试持续 4 分钟还是 1 小时，内存中**永远最多只保留 6–7 张快照**。
4. **面试结束（点击结束访谈或倒计时到期）**
   - 计算实际总时长 `totalElapsedMs = performance.now() - startPerf`，目标中点 `targetMidMs = totalElapsedMs / 2`。
   - 从当前缓冲中选出 `|item.elapsedMs - targetMidMs|` 最小的 1 张作为「中间照」。
   - 将「中间照」与刚抓拍的「结束照」**并行上传**（走项目现有上传接口）。
   - 立即清空缓冲并释放资源。

## 3. 性能、内存与跨端规范
- **统一标准 API**：仅使用标准 `<video>` + `<canvas>` + `canvas.toBlob` + `visibilitychange`，**不使用** `OffscreenCanvas`、`WebCodecs`、`MediaRecorder`，确保桌面浏览器、iOS Safari、Android Chrome / WebView 完全一致。
- **单 Canvas 复用**：全程只创建 **1 个** 离屏 `<canvas>`（`getContext('2d', { alpha: false })`）。
  - 每次绘制按最长边 `maxEdge = 640` 等比缩放（自动适配手机竖屏与横屏，防止画面拉伸），仅在宽高变化时才更新 `canvas.width / height`。
  - 结束或销毁时将 `canvas.width = 0; canvas.height = 0` 主动释放显存。
- **异步低占用编码**：
  - 在 `requestAnimationFrame` 中执行 `drawImage`，再调用异步 `canvas.toBlob(cb, 'image/jpeg', 0.72)` 仅存储二进制 `Blob`（单张约 25–45KB，6 张合计 < 300KB）。
  - **禁止**使用同步 `toDataURL`（会阻塞主线程导致移动端卡顿）。
  - **禁止**在内存中保存 base64 字符串或 `ImageData`。
  - **禁止**调用 `URL.createObjectURL`，**禁止**写入 IndexedDB / localStorage（避免隐私残余与磁盘 I/O）。

## 4. 边界与异常场景
- **防黑屏**：抓拍前检查 `document.visibilityState === 'visible'`、`video.readyState >= 2`、`video.videoWidth > 0`、`!video.paused`，以及视频轨道处于 `live`、已启用且非 `muted`。若不满足则跳过本次抓拍，3 秒后重试（不推进 `nextTargetMs`）。
- **手机切后台 / 息屏恢复**：全程基于 `performance.now()` 计算真实经过时间，不靠定时器累加计数；监听 `visibilitychange`，回到前台时若已超过 `nextTargetMs` 则立即补抓一次。
- **并发与竞态保护**：维护 `isCapturing` 与 `stopped` 标志；调用 `finish()` / `dispose()` 后，若仍有进行中的异步 `toBlob`，回调时必须直接丢弃结果，绝不写回已清空的缓冲。
- **超短面试兜底（< 10s，缓冲为空）**：如果 `finish()` 未拿到中点快照，按业务兜底处理（复用开始照或现场补拍 1 张，确保不缺图）。
- **资源彻底清理**：组件销毁 / 路由跳转时调用 `dispose()`，清理 `setTimeout`、移除 `visibilitychange` 监听、清空缓冲数组并置零 Canvas 尺寸。
- **接口兼容**：不破坏现有上传接口签名；若后端支持附带元数据，可额外记录中点照片的 `capturedAt`、`elapsedMs` 和 `totalElapsedMs`。

## 5. 代码组织与测试要求
- 将采样逻辑封装为独立的工具类或服务（例如 `MidpointPhotoCapturer`），对外暴露清晰接口：`start(video)`、`finish()`、`dispose()`，参数（`initialDelayMs`、`minStepMs`、`ratio`、`maxEdge`、`jpegQuality`）支持配置并保留上述默认值。
- 编写单元测试覆盖核心逻辑：
  1. 长时间运行（如模拟 15 分钟、60 分钟）缓冲张数始终 ≤ 7；
  2. 4 分钟提前结束时，选中的快照时间最接近 2 分钟；
  3. 15 分钟正常结束时，选中的快照时间最接近 7.5 分钟；
  4. 不满 10 秒结束时返回空并走兜底；
  5. `dispose()` / `finish()` 后异步回调不会重新写入缓冲，且定时器和事件监听已清理。
