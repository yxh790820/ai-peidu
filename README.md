# AI 陪读小窗（便携版）

**English** | 中文

A tray-resident Windows reading assistant: **select text or crop a screenshot → it asks automatically → keep asking → save to Obsidian**. Python + tkinter, no Electron, starts fast and stays small.

- Global hotkeys: `Ctrl+Alt+A` for selected text, `Ctrl+Alt+S` for a screen region (multi-monitor, 125%/150% scaling aware)
- Auto-send on capture, continuous follow-up questions with context
- Any OpenAI-compatible endpoint (DeepSeek, llama.cpp / vLLM, Ollama, OneAPI…), switched from a dropdown
- 9 prompt presets (reading, translation, polish, summary, pinyin, classical Chinese ×2, formula OCR, Wikipedia), fully editable
- Wikipedia lookup: local Kiwix or official Wikipedia (proxy supported); toggle in the toolbar
- Formula rendering via matplotlib, one-click save to Obsidian with screenshots
- 📱 Android version: [ai-peidu-android](https://github.com/yxh790820/ai-peidu-android)

---

## 中文

一个常驻托盘的 Windows 读书助手：**划词或框选截图 → 自动提问 → 连续追问 → 一键存进 Obsidian**。

![界面截图](docs/screenshot.png)

> **📱 手机版（安卓）**：[**AI 陪读 · 安卓版**](https://github.com/yxh790820/ai-peidu-android) —— 长按选中文字点「陪读」或点悬浮球框选截图，同一套提示词档位、同样能查维基、能存进 Obsidian。APK 约 3.8 MB，不用装 Python。

看书时选中一段文字按 `Ctrl+Alt+A`，或框选一页书/一道题按 `Ctrl+Alt+S`，小窗自动带着上下文去问模型；答案里的公式会渲染成图片，聊完点「存笔记」直接写进笔记库（截图一起带过去）。

> 个人自用小工具，Windows 10/11 专用。界面是 tkinter，无边框特效、无 Electron，启动快、占内存小。

## 功能

- **全局热键取词 / 截图**：`Ctrl+Alt+A` 模拟 `Ctrl+C` 取当前选中文字（**取不到会自动重发**：等剪贴板序号变化，最多 4 次、第 3 次换 `Ctrl+Insert`，慢程序也能等到）；`Ctrl+Alt+S` 全屏框选，多显示器、125%/150% 缩放都对得齐。
- **取到就自动问**（可关）：取词、截图各一个开关，不用再点发送。
- **新话题与追问**：取词、截图、截公式、从托盘显示窗口或重新运行启动程序时，开启新话题。要追问，在当前输入框继续发送。
- **多服务切换**：任何 OpenAI 兼容接口（DeepSeek、本地 llama.cpp / vLLM、Ollama、OneAPI…），窗口右上角下拉即切，附加请求参数支持 JSON。
- **提示词库**：内置陪读、翻译、润色、总结、拼音注音、古文今译、古文纯译、截图转公式、维基百科九档；可在窗口里增删改。
- **截图转公式**：点提示词那一行的「📐 截公式」，框一处公式 → 模型只回一段 `latex` 代码块，**答案一出来就自动进剪贴板**，去 Word / PPT / Obsidian 直接粘就是能编辑的公式；每个代码块下面还有「⧉ 复制」按钮。**这一档只认截图**：打字或取词发过去会被直接拦下（不调模型），要问文字就把提示词切回「陪读」。
- **维基百科资料**：主界面「☑ 查维基」一键开关（全局，记进 `config.json`，重启保持）；可接本地 Kiwix 服务或官方 Wikipedia（支持代理），先查资料再回答，减少胡编。
- **公式渲染**：`$...$` / `$$...$$` 用 matplotlib 画成图贴进对话，中文不会变方框。
- **存笔记**：一键写 Markdown 到 Obsidian 库，截图复制进 `attachments\` 并以 `![[...]]` 内嵌。
- **托盘常驻**：关窗/最小化收进托盘，热键随时唤出（唤出时窗口会到最前）；可置顶、可反色（浅色/深色）、字号 `A-`/`A+` 可调，全部记进 `config.json`。
- **单实例**：重复双击会唤出现有窗口并开启新话题。

## 快速开始

### 方式一：下载便携包（推荐）

到 [v1.1.14 下载页](../../releases/tag/v1.1.14) 下载 `AI-Peidu-v1.1.14.zip`，解压后：

- 双击 `陪读.exe`，或
- 双击 `启动陪读.bat`（用包内自带的 Python 运行源码）

首次启动会在同目录生成 `config.json`，用窗口右上角 **⚙ 参数** 填服务地址 / 模型 / API Key 即可。

### 方式二：从源码运行

需要 Windows + Python 3.13（tkinter 随官方安装包自带）：

```bat
pip install requests pillow matplotlib
python peidu.py
```

`lib\` 里放了 `pystray`（托盘）、`opencc`（简繁转换）、`PySocks`（SOCKS 代理）三个纯 Python 依赖，程序启动时会自己把它插到 `sys.path`，不用额外安装。

## 热键

| 热键 | 作用 |
|---|---|
| `Ctrl+Alt+A` | 取当前选中的文字并提问（默认，可改） |
| `Ctrl+Alt+S` | 框选屏幕区域（书页 / 公式 / 题目）并提问（默认，可改） |
| `Esc` | 隐藏窗口（程序仍在托盘） |
| `Ctrl+S` | 提示词管理窗口里保存 |

热键可在 **⌨ 热键** 里改，改完立即生效，不用重启（作者自用改成了 `Alt+1` / `Alt+2`）。

## 配置

首次启动生成 `config.json`（已在 `.gitignore` 里，不会进仓库）。字段含义见 [`config.example.json`](config.example.json)：

| 字段 | 说明 |
|---|---|
| `providers` | 服务列表，键名就是下拉里显示的名字。每项含 `base` / `model` / `key` / `params`（并进请求根的附加参数） |
| `default` | 默认服务名 |
| `save_dir` | 「存笔记」写入的目录（Obsidian 库里的文件夹） |
| `hotkey_text` / `hotkey_image` | 取词 / 截图热键，如 `alt+1`、`ctrl+alt+a` |
| `auto_explain` / `auto_explain_image` | 取词 / 截图后是否自动发送 |
| `pin` | 窗口是否置顶 |
| `theme` | `light` / `dark` |
| `font_size` | 对话区字号（8–20） |
| `wiki_base` / `wiki_fallback` / `wiki_proxy` | 维基主地址 / 备用地址 / 代理，留空走直连 |
| `wiki_enabled` | 主界面「☑ 查维基」的全局开关：`true` = 每次提问前先查维基 |

> 本机若装了 STranslate 的 OpenAI 插件，首次启动会尝试从它的配置里导入服务和 Key，省得手填。

## 目录结构

```
AI陪读便携版\
├─ peidu.py             主程序（单文件，约 2900 行）
├─ prompts.json         提示词库（可在界面里改）
├─ lib\                 便携依赖：pystray / opencc / PySocks
├─ runtime\Python313\   便携 Python（仅 Release 包里有，仓库不含）
├─ 陪读.exe             PyInstaller 单文件打包件（仅 Release 包里有）
├─ 启动陪读.bat         用自带 Python 启动源码
├─ config.example.json  配置样例
└─ images\              运行时截图缓存，退出自动清空
```

## 自己打包 exe

用系统 Python 3.13（便携运行时里没有 PyInstaller）：

```bat
"C:\Program Files\Python313\python.exe" -m PyInstaller --noconfirm --clean ^
  --onefile --noconsole --name 陪读 --distpath . ^
  --workpath %TEMP%\peidu_build --specpath %TEMP%\peidu_spec peidu.py
```

约 2 分钟出 76 MB 单文件。`pystray` / `opencc` / `PySocks` 是运行时从 `lib\` 加载的，**不要**加 `--hidden-import`。

打包后自检（GUI 程序没有 stdout，结果写到同目录文本文件）：

```bat
陪读.exe --selftest-wiki=蜀道难
陪读.exe --selftest-math
```

## 常见问题

**改了代码没生效？** 程序是单实例的，旧实例还在托盘里时，新启动只会把旧窗口叫到前面。先托盘右键「退出」，再启动。

**热键没反应？** 被别的软件占用了（常见于输入法、截图工具）。到 **⌨ 热键** 换一个组合。

**取词总失败、提示「热键还按着」？** v1.1.8 起不再等你松手：修饰键还报按下就自己发一遍 keyup 把状态清掉再复制；失败也不再弹主窗（只发托盘气泡），并且复制前会把焦点还给按热键那一刻的窗口——旧版失败弹窗抢焦点，紧接着再按 Alt+1 就会复制到陪读自己身上、连着失败。若仍失败，看 `peidu.log` 那行 `取词: 失败 … fg=类名|标题` 定位是哪个程序没响应 Ctrl+C。

**画面卡在「停止」按钮、一个字都不出？** v1.1.9 起不会无声卡死了：状态栏每秒刷耗时，60 秒没首包会提示「服务器没回数据，可点停止」；点「停止」立刻解锁；任何内部异常都会变成一句 `[出错]` 并写 `peidu.log`（`请求: …` 行能看出卡在发送前还是等首包）。旧版是消息泵遇到一次异常就整体停摆，界面从此停在「停止」。

**托盘图标找不到？** Win11 默认把新图标收进任务栏「^」溢出区，拖出来即可。

**截图/公式图会留着吗？** 不会。`images\` 是运行期缓存，正常退出时清空；要留的图当场点「存笔记」，会被复制进笔记目录的 `attachments\`。

## 更新日志

### v1.1.14（2026-12-12）

- 模型设置新增文字和图片测试，服务下拉框显示已验证的图片能力。
- 失败或停止后可以重试。截图会随问题保留，切到支持图片的模型后可直接重试。
- 公式支持常见矩阵、分段函数和对齐推导。
- 同一话题重复存笔记时更新原小节，保留截图和维基条目链接。

### v1.1.9（2026-11-08）

- **修「画面停住」**：界面停在「取到 N 字 + 停止按钮」，模型一个字都没出，接口那头也没收到请求。原因是**主线程的消息泵（`pump`）里任何一处异常都会让整个 pump 停摆**——之后队列里的 chunk/done/error 再也没人处理，`busy` 永远是 True，用户看到的就是「卡住」。现在：
  - 每条消息单独 try/except，崩了只丢那一条并写日志（`界面处理异常(<kind>)`），pump 永远继续；`chunk/done/error` 出错时顺手把按钮恢复成「发送」
  - 整个 worker 线程也包一层 try/except：任何异常都会变成一句红色「[出错] …」，不再静默变成永久的「停止」
  - **心跳**：忙的时候状态栏每秒刷新「思考中… · 12s」，有内容后变「生成中 · 12s · 120 字」；60 秒还没首包会追加「（服务器没回数据，可点停止）」
  - 点「停止」立刻解锁界面（按钮变回「发送」），后台连接自己超时断开；用**轮次 token** 丢弃上一轮的残留消息，不会画进新一轮
  - 「新话题」在忙时拒绝（原来会把对话清空、`stream_start` 失效，看起来也是「停住」）
  - **每次请求都写日志**：`请求: <url> model=… msgs=…` → `请求: 首包 2.91s` → `请求: 完成 14.5s 736 字`，失败记 `请求: HTTP 4xx` 或 `请求: 失败 …`；下次再卡，日志能直接定位卡在哪一段
- **本地服务地址 `localhost` → `127.0.0.1`**：这台机器上 `localhost` 会先试 IPv6(::1) 再退回 IPv4，白等约 2 秒；本地/内网地址同时显式**不走系统代理**（`HTTP_PROXY` 一开，本地请求会被绕到 socks 上，表现就是「一直不返回」）
- 连接超时改成 `(10, 180)`：服务器不在时 10 秒就报错，不用干等 3 分钟

### v1.1.8（2026-11-08）

- **修「取词经常失败」**：日志里两种失败——① `取词: 跳过，Alt/Ctrl 一直没松开`：热键是 `Alt+1`，旧版最多等 3 秒修饰键松开，超时就放弃，状态栏说「热键还按着，松开 Alt 再按一次」；实际按着不放 / 输入法或钩子把 Ctrl、Alt 状态留成「按下」时，`GetAsyncKeyState` 一直报按住，取词永远失败
  - 现在最多等 0.8 秒，还报按下就**自己发一遍 keyup** 把 Alt/Ctrl/Shift 的逻辑状态清掉再继续取词（物理按着也能复制，不会变成 `Alt+Ctrl+C`）；每次失败重发前都再清一遍
  - **失败不再弹主窗**：旧版失败就 `show()` 抢焦点，用户紧接着再按 `Alt+1` 时 Ctrl+C 复制到陪读自己的输入区，日志表现为 `fg=TkTopLevel|陪读` 连败；现在失败只发托盘气泡
  - 热键那一刻记下前台窗口，复制前若焦点已不在它身上，先 `SetForegroundWindow`（AttachThreadInput）还回去
- 验收：真窗口选中文字，轻按 `Alt+1` → 131ms 取到；**按住 Alt 1.5 秒** → 日志 `修饰键一直没松开，已强制 keyup 后继续` → 129ms 取到

### v1.1.7（2026-11-06）

- **窗口标题、顶栏、托盘提示都带上版本号**：标题栏和托盘显示「陪读 v1.1.7」，主界面「陪读」两个大字后面跟一个浅灰小号 `v1.1.7`。版本只在源码顶部 `VERSION = "1.1.7"` 一处维护，发版改这里三处一起变
- **默认窗口宽度 620 → 720**：DPI 感知下 125% 缩放字体放大 25%、窗口却按物理像素开，620 宽时顶栏本来就放不下——「⌨ 热键」被挤到只剩一个 ⌨ 图标。加到 720 后 陪读 + 版本号 + 热键 + 参数 + 未锁定 + 模型下拉 全部完整显示

### v1.1.6（2026-11-06）

- **修「偶尔取不到选中文字」**：主界面跳出来了，状态栏却说没取到。根因是旧实现**先把剪贴板清空**、发完 `Ctrl+C` **固定只等 0.30 秒**再读——浏览器 / Office 复制大段文字、或者程序复制前先读一次剪贴板时，300ms 根本不够，读到的还是空串
  - 现在改成**记剪贴板序号**（`GetClipboardSequenceNumber`）：不再清空剪贴板（你原来复制的东西一个字都不动），发完 `Ctrl+C` 每 40ms 查一次序号，看见新内容立刻读
  - 1.5 秒内没动静自动重发，最多 4 次，第 3 次换 `Ctrl+Insert`（终端、老阅读器认这一手）
  - 读剪贴板多走一条 `CF_UNICODETEXT`（Win32）：Tk 的 `clipboard_get` 在剪贴板被别的进程短暂占用时会读空
  - 失败时状态栏分原因：「热键还按着」「复制出来的不是文字」「先选中文字再按热键」，不再一律一句笼统话
  - `peidu.log` 每次取词记一行 `取词: OK/失败 {序号/重试/耗时} fg=类名|标题`——万一还挑程序，一眼能看出是哪个程序没响应

### v1.1.5（2026-11-06）

- **修公式渲染失败**：mathtext 不认 `\sum\limits_{}`、`\boxed{}`、`\begin{aligned}` 这类写法，模型写推导时一出现就渲染成一片红字「公式渲染失败」+ 裸 LaTeX。现在 `_math_fix()` 会先把这几种收敛掉：`\limits`/`\nolimits` 直接去掉、`\boxed{X}` 换成 `{X}`、`aligned/align/gather/split/equation` 去掉环境标记并按行压成一行（`&` 清掉、`\\` 变成间隔）。`cases` / `matrix` / `array` mathtext 真没有，仍然回退成原文
- 实测 15 条常见物理/数学写法：修前 7 条渲染不出来，修后 13 条正常（剩 2 条是 cases/matrix）

### v1.1.4（2026-11-06）

- **「截图转公式」只认截图**：提示词停在这一档时，如果你打字（或取词）发过去，程序**直接拦下**，在对话里回一行红字「这一档只认截图：纯文字不发请求」，`messages` 不动、不调模型——原来它会把文字硬编成公式（用户实测「乱写」）。要问文字或追问，把提示词切回「陪读」
- **带图 + 打字**：模板照样带上，你打的字作为「补充要求」附在后面（例：只转第二条）
- **截图转公式不查维基**：勾着「☑ 查维基」也不会为它多跑一次看图提关键词 + 检索
- **没识别到公式时不再乱复制**：模型把「没有识别到公式」包进代码块的（本地模型会这样）会被过滤掉，剪贴板不动，对话里明确写「这张图里没识别到公式：没有复制任何东西」
- 提示词加了第 0 条：没有图片就回「截图转公式只认截图，请按 Alt+2 框选公式」，不猜公式

### v1.1.3（2026-11-06）

- **新增「截图转公式」档**：提示词一行多了「📐 截公式」按钮，一点 = 切到该档 + 直接框选。模型只回一个 ```latex 代码块（纯 LaTeX、不带 `$`），**答完自动复制到剪贴板**，行尾给一行「〔LaTeX 已复制到剪贴板，可直接粘贴〕」；粘到 Word / PPT 公式框、Obsidian 都直接认
- 每个代码块下面加了 **「⧉ 复制」** 按钮（所有提示词都生效，不止公式档）
- 修：**截图 + 没打字**时原来一律发「解释这段」，模板用不上；现在有引用或截图就套对应提示词的模板（截图占位成「见截图」）
- 提示词库升级到 9 档：老 `prompts.json` 启动时自动补上这一档（只加不改，自己改过的档一个字都不动）

### v1.1.2（2026-11-05）

- **翻译档重写**：英文单词 → 中文释义 + 国际音标（IPA）；中文译成英文时，如果译文是单个英文单词也给音标；词组 / 短语 / 整句不给。多义词分行，每行带音标
- 新增 `prompts.default.json`：出厂默认 8 条的**只读备份**，提示词改乱了复制回去就能恢复（`prompts.json.bak` 每次保存都会被覆盖、只保一格，这个文件一直在）
- **「新话题」按钮加大**：62×48，和「发送」同宽竖排，浅底蓝字 + 悬停高亮；「存笔记」同宽排在下面。新增 **`Ctrl+N`** 快捷键
- 新增 `BTN_BG` 主题色，暗色 / 亮色两种主题下按钮都看得清
- 修状态栏：状态文字过长时会盖住右侧「隐藏」等按钮，现在按钮先占位、文字自动裁剪

### v1.1.1（2026-11-05）

- 修「取词了窗口不跳到最前」：窗口被文档盖住、或缩到任务栏时，原来的 `lift()` 会被 Windows 前台锁挡掉；现在走 Win32（`SetWindowPos` + `AttachThreadInput` + `SetForegroundWindow`），唤出时**先临时置顶 1.2 秒**（没锁 📌 会自动撤掉），键盘焦点一起拿回来，取词后能直接追问
- 每次唤出在 `peidu.log` 记一行 `show: … fg0=… fg1=…`：`fg1` 是自己就说明前台已抢到（那是被别的置顶窗口压着），不是就说明没抢到，排障不用瞎猜

### v1.1.0（2026-11-05）

- 维基检索改成主界面 **「☑ 查维基」全局开关**（存 `config.json`，重启保持），不用再切提示词档
- 提示词选「维基百科」但开关没开时，直接回「没有开启查维基」，**不发请求、不编内容**
- 维基支持**本地 Kiwix / 官方 Wikipedia 双模式**（主地址失败自动回退，官方走 MediaWiki API + 代理）
- 「⚙ 参数」可改存笔记目录（可浏览选目录）；提示词管理的保存按钮修好（Ctrl+S）
- 退出自动清空 `images\` 截图缓存；公式渲染中文不再出方框

### v1.0.0（2026-11-05）

- 首个公开版本：划词 / 框选截图 → 自动提问 → 连续追问 → 一键存进 Obsidian

## 许可

MIT，见 [LICENSE](LICENSE)。
