# 视频切割工具

一个基于 Go + ffmpeg 的本地视频管理与切割 Web 工具。扫描指定目录下的视频，在浏览器里浏览故事板、预览画面、切割片段与删除文件。

- 单二进制部署，前端页面内嵌，运行时仅依赖 `ffmpeg` / `ffprobe`
- 无数据库、无用户系统，面向内网 / 单机使用

---

# 第一部分：用户手册

## 快速开始

```bash
# 编译（需 Go 1.18+，因为用了 embed）
go build -o videocut .

# 运行（必须指定视频根目录）
./videocut -root /path/to/videos

# 可选参数
./videocut \
  -root /path/to/videos \   # 视频根目录（必填）
  -port 8080 \               # 监听端口，默认 8080
  -min-size 300              # 最小文件大小，单位 MiB，默认 300
```

启动后浏览器打开 `http://<host>:8080`。

> 首次启动会递归扫描目录，并为每个视频异步生成故事板（5×5 缩略图拼图）。视频较多或较大时，首次完整生成可能需要较长时间，生成结果会缓存为 `storyboard/storyboard_<文件名>.jpg`（位于视频根目录下的 `storyboard/` 子目录），之后启动直接命中。

## 界面概览

```
┌────────────┬────────────────────────────────┐
│  文件列表 ⟳ │  当前文件路径 / 时间           │
│            ├────────────────────────────────┤
│  子目录/    │  [故事板] [预览]               │
│  文件名.mp4 ├────────────────────────────────┤
│  1.2 GB    │                                │
│            │        内容区                   │
│  ...       │                                │
│            ├────────────────────────────────┤
│            │  进度条 / 控制按钮 / 切割操作   │
└────────────┴────────────────────────────────┘
```

## 功能说明

### 文件列表（左侧栏）

- **标题栏刷新按钮 `⟳`**：重新扫描视频根目录，并重新走故事板缓存判定。运行期间新增的文件、切割产物点一下即可出现，无需重启服务
- **两行展示**：第一行为相对路径（灰色小字，超长省略），第二行为完整文件名（超长自动换行，始终完整可见）
- **单击**：选中并加载该视频
- **悬停**出现删除按钮 `✕`：删除文件（会同时删除原视频与其故事板缓存，需确认）

### 故事板 Tab

展示整个视频的 **5×5 缩略图拼图**，用于快速概览内容分布。

- 生成中显示提示，每 3 秒自动重试直到就绪
- 生成失败会显示"故事板生成失败"，可重启服务或检查 ffmpeg

### 预览 Tab

#### 浏览模式

- 拖动进度条 / 点击 `-5s / -1s / +1s / +5s` / 在时间输入框输入（`83` 或 `01:23:45` 或 `01:23`）后点"跳转"
- 画面为**原分辨率单帧截图**，拖动时旧画面保留直到新画面到达，无闪烁

#### 播放模式

- 点"▶ 从此处播放"进入播放：**2 倍速幻灯片**，画面每 2 秒刷新一帧（每格覆盖 2 秒内容），时间轴每秒推进 2 秒
- 播放基于**精灵图缓冲**（每片 20 秒 = 10 格 × 2 秒），若网络较差，播放会在时间片边界短暂停顿等待缓冲，不会"进度条动画面不动"
- 若从奇数秒（如 101s）开始播放，会**向前对齐**到下一格（102s），不会向后回退
- 播放期间禁止跳转 / 切割，需先点"■ 停止"
- 停止后画面与最后一帧严格对齐（`currentT` 始终等于已显示帧的起始时刻），无跳变；停止后立即再播放同样衔接无跳变

#### 切割

1. 在任意位置点"设为起始点"
2. 移动到另一位置点"设为结束点"
3. 点"切割片段"

切割使用 ffmpeg 的 `-c copy` 流复制（秒级完成，无损），输出文件命名：

```
<原文件名>_clip_001<扩展名>
<原文件名>_clip_002<扩展名>
...
```

输出文件位于视频根目录。同一时刻只允许一个切割任务（再次提交会提示冲突）。**切割成功后会自动刷新文件列表**，新片段立即出现在侧栏。

## 已知限制

| 限制                     | 说明                                                                                                             |
| ------------------------ | ---------------------------------------------------------------------------------------------------------------- |
| 播放是 2 倍速幻灯片      | 不是连续视频播放；画面每 2 秒一帧、时间轴每秒推进 2 秒。设计目标是"高延迟网络下也能稳定浏览"，不适合观赏动作场面 |
| 新文件需手动刷新         | 扫描在启动和点击 `⟳` 刷新按钮时执行；运行期间新增文件点一下刷新即可出现                                          |
| 删除只清理原文件与故事板 | 已生成的 `_clip_*` 文件不会被自动清理                                                                            |
| 同名文件故事板可能串用   | 故事板缓存按 `BaseName` 命名，不同子目录下的同名视频会互相覆盖                                                   |
| 播放期间不可切割         | 需先点停止                                                                                                       |

---

# 第二部分：架构与设计

面向后续维护者。目标是让你在改代码之前，先理解"为什么这么写"。

## 技术栈

| 层       | 选型                                                     |
| -------- | -------------------------------------------------------- |
| 后端     | Go 标准库（`net/http`、`os/exec`、`sync`），无第三方依赖 |
| 媒体处理 | 外部命令 `ffmpeg` / `ffprobe`                            |
| 前端     | 原生 JS + 原生 CSS，无框架、无构建                       |
| 部署     | 单二进制（`//go:embed index.html`）                      |

## 文件结构

```
.
├── main.go       # 全部后端逻辑（单文件）
└── index.html    # 全部前端逻辑（单文件，被 embed 进二进制）
```

## 数据流总览

```
浏览器 ──HTTP──> main.go handlers ──os/exec──> ffmpeg / ffprobe
  │                   │
  │                   ├─ videos                       (内存，扫描/刷新时填充)
  │                   ├─ storyboards (map)            (内存 + 磁盘缓存)
  │                   └─ 文件系统
  │
  └─ 渲染 + 本地切格 / 本地状态机
```

## 后端设计

### 启动流程（`main()`）

1. 解析参数，`filepath.Abs` 规整 `rootDir`
2. `scanVideos()`：递归扫描，返回 `[]Video`（内部排序、重复名告警），赋值给全局 `videos`
3. 启动 `storyboardWorkers = 2` 个 goroutine 消费 `storyboardQueue`
4. `loadStoryboardCache(videos)`：对每个视频做缓存判定（见下），未命中入队
5. 注册路由（含 `POST /api/refresh`）并 `ListenAndServe`

> 注意 3 和 4 的顺序：worker 必须先于 `loadStoryboardCache` 启动，否则后者往队列发消息时无人消费（队列容量 100 作为缓冲）。

### 核心数据结构

```go
type Video struct {
    RelPath, AbsPath string       // 相对/绝对路径
    Size int64
    BaseName, Ext    string       // 用于生成缓存文件名与切割产物名
}

type Storyboard struct {
    Data []byte   // 或
    Err  error    // 生成失败
}
```

### 路径校验：`videos` 是唯一真相

所有涉及文件访问的接口（`duration` / `screenshot` / `storyboard` / `sprite` / `clip` / `delete`）都**先用 `findVideoLocked(relPath)` 在 `videos` 中线性查找**，拿到 `AbsPath`，查不到即 404。

```go
// 调用方持锁（RLock）
func findVideoLocked(relPath string) (Video, bool)
```

`videos` 同时充当列表数据和安全边界：用户无法构造任意路径访问，因为 `absPath` 只可能来自扫描结果。不再维护独立的白名单映射，避免两份数据不一致。

刷新时 `scanVideos()` 先在无锁状态构建新切片，再整体替换 `videos`，扫描期间不阻塞 `/api/videos`。

### 故事板生成与缓存

- **生成**：`generateStoryboard` 对 25 个时间点串行调用 `captureFrame`，每帧用**输入 seek + `-noaccurate_seek`** 快速截取（`-ss t -noaccurate_seek -i path -frames:v 1 -vf scale=320:-2 -q:v 3 -f mjpeg -`，单帧超时 60s），截完 25 张后用 `image/draw` 拼成 5×5、`jpeg.Encode`（quality 85）输出
- **时间点**：`interval = max(dur/26, 1)`，取 `interval*1 … interval*25`；若 `interval*25 >= dur` 直接报"视频过短"
- **缓存路径**：`rootDir/storyboard/storyboard_<BaseName>.jpg`（`ensureSubDir` 自动创建子目录）

**缓存命中判定**（`loadStoryboardCache`）：

```
if cache 不存在                                 → 入队
else if cache.mtime + 1s < video.mtime          → 入队（判定过期，容差 1s）
else if 读 cache 失败                           → 入队
else                                            → 内存命中
```

写内存 map 前先检查 key 是否存在，避免刷新重入时覆盖 worker 正在生成的条目。

**失败处理**：生成失败时 `os.Remove(cachePath)`，避免"旧图 mtime 更旧 → 下次启动永久过期重试"的循环。

**刷新时的处理**：`POST /api/refresh` 重新扫描后，清掉 `storyboards` 中已不在 `videos` 的条目（磁盘缓存保留，由 mtime 判定复用/过期），再后台重新调 `loadStoryboardCache`。

### 并发控制

| 锁 / 信号               | 保护对象          | 策略                                                                          |
| ----------------------- | ----------------- | ----------------------------------------------------------------------------- |
| `videosMu` RWMutex      | `videos` 切片     | 读多写少；刷新时"本地构建 → 整体替换"                                         |
| `storyboardsMu` RWMutex | `storyboards` map | 同上                                                                          |
| `screenshotMu` Mutex    | ffmpeg 截图       | **全局串行**（用户拖动进度条 debounce 后只发 1 个请求，串行不影响单用户体验） |
| `clipMu` TryLock        | 切割任务          | **全局互斥**，冲突返回 409                                                    |
| `storyboardQueue` chan  | 生成任务          | 容量 100，2 个 worker                                                         |

**sprite 不走 `screenshotMu`**：前端通过 LRU + `inflight` 去重自然限制并发，不需要后端额外加锁。

### ffmpeg 调用约定

```go
runFFmpeg(timeout, args...) (stdout, stderr, err)
```

- 用 `context.WithTimeout` 强制超时，返回 `ffmpeg 超时` 而非泛化错误
- stdout / stderr 分别用 `bytes.Buffer` 收集
- **所有 ffmpeg 输出都走内存**（截图、sprite、故事板都是单张 JPEG，不存在流式场景）
- 日志截断到 2048 字符，避免刷屏

### API 一览

| 方法 | 路径                       | 说明                                          |
| ---- | -------------------------- | --------------------------------------------- |
| GET  | `/api/videos`              | 视频列表 JSON                                 |
| GET  | `/api/duration?path=`      | ffprobe 时长                                  |
| GET  | `/api/storyboard?path=`    | 故事板 JPEG；未就绪返回 **202**               |
| GET  | `/api/screenshot?path=&t=` | 原分辨率单帧 JPEG                             |
| GET  | `/api/sprite?path=&t=`     | 20 秒精灵图（5×2，每格 2 秒，单帧 960 宽）    |
| POST | `/api/clip`                | JSON `{path,start,end}`，`-c copy` 切割       |
| POST | `/api/delete`              | JSON `{path}`，删除文件与故事板               |
| POST | `/api/refresh`             | 重新扫描目录并重走故事板判定，返回新列表 JSON |
| GET  | `/`                        | 内嵌 `index.html`                             |

## 前端设计

### 状态对象

```js
state = {
  // 当前文件
  current, duration, currentT, playing, playSeq, busy,
  clipStart, clipEnd,

  // 故事板（异步，可能有 202 轮询）
  pollTimer, storyboardSeq,

  // 单帧截图（浏览 / seek）
  screenshotSeq, screenshotTimer, screenshotAbort,

  // sprite（播放）
  spriteCache, spriteCacheOrder, spriteInflight, spriteAbort,
}
```

`playSeq`、`storyboardSeq`、`screenshotSeq` 是三个**独立**的序列号，分别用于播放、故事板、截图三类异步请求的竞态丢弃。**不要混用**，否则会在边界场景下互相打断（例如停止播放后的 screenshot onload 误切模式打断新一轮播放）。

### 双模式预览（关键架构）

`#previewContainer` 内有两个子元素，通过 `.sprite-mode` class 切换显示：

| 模式        | 显示元素                        | 数据来源                 | 尺寸                                     |
| ----------- | ------------------------------- | ------------------------ | ---------------------------------------- |
| frame-mode  | `#previewFrame` (`<img>`)       | `/api/screenshot`        | 原分辨率，`object-fit: contain`          |
| sprite-mode | `#previewClip > #previewSprite` | `/api/sprite` + 本地切格 | 960 宽单帧，`background-position` 式偏移 |

**为什么分两个元素而不是一个**：两种模式的分辨率、缩放策略、定位方式完全不同。共用一个 `<img>` 会导致 `naturalWidth` 跳变、切格样式残留等 bug。

### 三条异步链路的职责

| 链路   | 触发场景                           | debounce | Abort                                  |
| ------ | ---------------------------------- | -------- | -------------------------------------- |
| 故事板 | 选中文件时 / 刷新后重拉            | 无       | `storyboardSeq` 丢弃                   |
| 截图   | 拖动进度条 / ±秒 / 跳转 / 停止播放 | 200ms    | `screenshotAbort` + `screenshotSeq`    |
| sprite | 点播放 / 播放循环内 / 预取         | 无       | `spriteAbort`（切换文件时 abort 全部） |

### sprite 缓冲策略

- **时间片大小**：10 格 × 每格 2 秒 = **20 秒**（`SPRITE_SIZE = 20`）
- **布局**：`5×2`（`SPRITE_COLS × SPRITE_ROWS`）
- **单帧宽**：960 px（`/api/sprite` 内 `scale=960:-2`）
- **对齐规则**：`t0 = floor(t / 20) * 20`，seek 到 153s 实际拉取 140s 片、显示第 7 格
- **LRU**：最多 10 片（约 200 秒内容，内存 1~2 MB）
- **预取**：播放中超前 2 片（40 秒）
- **在途去重**：`spriteInflight` map 保证同一 `t0` 只发一个请求
- **阻塞式首次加载**：点播放前先 `ensureSprite(t0)`，LRU 命中则秒进，未命中则显示"准备播放..."等待

### 播放循环（`play()`）

关键约定：**`currentT` 永远等于最后已显示帧的起始时间**。用独立变量 `pendingT` 表示"下一帧要显示的时间"，与 `currentT` 解耦：

```js
let pendingT = state.currentT;
while (playing && seq === playSeq) {
  curT0 = floor(pendingT / 20) * 20
  sprite = cache.get(curT0) || await ensureSprite(curT0)  // 缓冲不足则等待
  idx = min(ceil((pendingT - curT0) / 2), 9)             // ceil：奇数秒向前对齐
  shownT = curT0 + 2 * idx
  currentT = shownT                                       // 先同步再显示
  showSpriteFrame(sprite, idx)
  更新 timeInfo / progress 为 shownT
  prefetch(curT0 + 20 * k)   // k = 1..2
  await sleep(1000)          // 分片等待，便于快速响应停止
  pendingT = shownT + 2      // 只推进 pendingT，不提前改 currentT
}
```

- **2 倍速**：tick 间隔 1 秒，每次推进 2 秒内容；每 tick 都换格，无空操作
- **`ceil` 而非 `floor`**：`pendingT` 落在奇数偏移时向前对齐到下一格（如 101 → 102），避免向后回退；偶数偏移时 `ceil == floor`，第二轮起行为与原来一致
- **`currentT` 不提前**：等待 1 秒期间、`await ensureSprite` 阻塞期间，`currentT` 都停在画面对应时刻，`stopPlay` 的 `seekTo(currentT)` 才能精确对齐
- **分片等待 100ms** 而不是 `sleep(1000)`：让 `stopPlay()` 能在一帧内响应
- **缓冲不足时自然等待**：`await ensureSprite` 会阻塞推进，实现"进度条与播放同步但可能停顿"的语义

### 停止播放无闪烁（重要时序）

`stopPlay()` 调用 `seekTo(currentT, { keepOldFrame: true })`。在 `seekTo` 内部：

1. 检测到当前是 `sprite-mode` 且 `keepOldFrame` → **不立刻切回 frame-mode**
2. 新截图加载到 `#previewFrame`（此时它被 `display: none`）
3. `img.onload` 触发后才 `remove('sprite-mode')` → 用户看到的是"sprite 最后一帧 → 无缝替换为新帧"

由于 `currentT` 已与画面严格对齐，停止时截图与最后一帧内容一致，不会跳变。

同样机制适用于 sprite-mode 下的任何 seek（虽然播放期间禁止 seek，但停止后立即 seek 会走这条路径）。

### 切换文件清空（`selectFile()`）

**必须做的事**（缺一不可）：

1. `clearTimeout(pollTimer)` + `clearTimeout(screenshotTimer)`
2. `screenshotAbort.abort()` + `spriteAbort.abort()`
3. `spriteCache` 逐项 `URL.revokeObjectURL` 后清空
4. `resetPreviewAll()`：清 `previewFrame` / `previewSprite` 的 src 与样式，移除 `sprite-mode`
5. `resetStoryboard()`：清 `storyboardImg.src` 并显示占位
6. `storyboardSeq++`、`playSeq++`、`screenshotSeq++`：作废所有进行中的异步回调
7. `state.current = v` 等状态重置

漏掉任何一步都会导致**旧视频内容污染新视频视图**（比如旧故事板显示在新视频下）。

### 刷新与切割后刷新

`refreshAll()` 流程：

1. `POST /api/refresh`，拿新列表
2. 若当前选中文件已不在列表 → `resetToEmpty()` 重置为"未选择文件"
3. 若仍在列表 → 保持选中，`loadStoryboard(current.relPath, ++storyboardSeq)` 重拉故事板（拿刷新后的缓存结果）
4. `renderFileList()`

切割成功后 `cutBtn` 处理器在 `finally` 复位 `state.busy` 后调用 `refreshAll()`，新片段自动出现在侧栏。

## 修改指南

### 想加一个新接口

1. 在 `main()` 里 `http.HandleFunc`
2. **必须**先用 `findVideoLocked` 拿到 `AbsPath`（持 `videosMu.RLock`）
3. 需要 ffmpeg 时用 `runFFmpeg(timeout, args...)`，不要直接 `exec`
4. 前端调用时用 `encodeURIComponent(relPath)` 作为 query 参数

### 想改精灵图参数

需要同步保持以下关系：

- 后端 `handleSprite` 的 `-vf fps=1/<每格秒数>,scale=960:-2,tile=<COLS>x<ROWS>` 与 `-t <覆盖秒数>`，其中 `<覆盖秒数> = <每格秒数> × COLS × ROWS`
- 前端 `SPRITE_SIZE = <覆盖秒数>`、`SPRITE_COLS / SPRITE_ROWS` 与后端 tile 一致
- 前端切格时 `idx = min(ceil((t - t0) / <每格秒数>), SIZE - 1)`

任何一处不一致都会导致切格错位或播放速率不符。

### 想改故事板参数

- 后端常量 `tileCols` / `tileRows` / `tileCount` / `thumbWidth`，以及 `generateStoryboard` 中 `interval` 计算与 `captureFrame` 的 `-vf scale` 宽度
- **缓存不会自动失效**（mtime 判定只看视频文件，不看参数版本）。改参数后需要手动删除所有 `storyboard/storyboard_*.jpg` 或加一个"参数版本号"到 meta

### 想改文件列表布局

- HTML 在 `renderFileList()` 动态生成，`dir` / `name` 是两行 div
- CSS 在 `.file-item .file-text / .dir / .name`，注意 `min-width: 0` 是 flex 子项换行的前提
- 刷新按钮样式在 `.sidebar-head` 与 `#refreshBtn`

## 已知技术债

| 项                              | 影响                            | 建议方向                                                       |
| ------------------------------- | ------------------------------- | -------------------------------------------------------------- |
| 故事板缓存按 `BaseName` 命名    | 同名不同目录串用                | 加 sidecar meta 存 `relPath` 的 hash 做精确匹配                |
| `handleDelete` 不清理 `_clip_*` | 残留文件                        | 删除时用 `filepath.Glob("<base>_clip_*<ext>")` 一并删除        |
| 故事板缓存不感知参数变更        | 改 tile / interval 后旧图仍命中 | 引入 meta 版本号                                               |
| 播放期间不能 seek               | 交互限制                        | 若需要，实现"seek 时中断播放 → 重新起播"                       |
| 前端无单测                      | 竞态回归风险                    | 可引入 Playwright 覆盖"切换视频 / 停止播放 / 快速拖动"三条链路 |

## 调试技巧

- **查看 ffmpeg 日志**：所有失败都会通过 `logMsg` 打印被截断的 stderr，日志关键字：`截图失败`、`精灵图生成失败`、`切割失败`、`故事板生成失败`
- **故事板缓存不更新**：确认视频 mtime 是否真的变化（`stat`），以及 `cache.mtime + 1s >= video.mtime` 是否成立
- **sprite 切格错位**：检查 `SPRITE_SIZE / COLS / ROWS`、后端 `-vf fps=1/<每格秒数>` 与 `-t` 是否一致
- **播放卡顿**：Network 面板看 `/api/sprite` 响应时间，若单次 > 2s 说明后端 ffmpeg 慢（可能是大分辨率源），可考虑降低 `scale` 宽度
- **播放停止/重启画面跳变**：确认 `play()` 里 `currentT` 是在 `showSpriteFrame` 之前赋为 `shownT`、且推进只改 `pendingT`，而不是 `currentT += 2`