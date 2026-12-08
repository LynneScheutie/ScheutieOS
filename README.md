# ScheutieOS

把 `chat.deepseek.com` 装进一个独立窗口，顺便补上网页端最缺的一样东西：**把长对话导出来**。

macOS 版 Swift + WKWebView，Windows 版 C# WinForms + WebView2。两个平台统一为 **8.4.2**（build 842）。

> [!IMPORTANT]
> **本项目已停止维护（2026-12-04）。**
>
> 当初做这个客户端，是为了在 macOS 上给 `chat.deepseek.com` 一个独立窗口。现在 macOS 自带这件事：用 **Safari** 打开 DeepSeek，选菜单 **「文件 › 添加到程序坞」**，就会生成一个独立窗口的 Web App——独立图标、独立窗口、独立会话，和原生应用几乎没有区别，还省掉装包与签名校验。
>
> 该功能需要 **macOS 14 Sonoma 及以上**（Safari 17）；macOS 13 上暂时没有等价替代，继续用旧版客户端即可。
>
> 已装旧版的机器可以继续用，但不会再有更新。源码与安装包继续留在仓库里；导出失效、字数统计失准这类问题不再修复。

## 下载

最后版本 **8.4.2**（build 842）。三个文件内容一样，只是打包方式不同，**任选一个**：

| 文件 | 大小 | 说明 |
| --- | --- | --- |
| [ScheutieOS-8.4.2.pkg](https://github.com/LynneScheutie/ScheutieOS/releases/download/macOS-v8.4.2/ScheutieOS-8.4.2.pkg) | 1.5 MB | **最省事**。双击一路「继续」，装完直接可用，不会被标记为「来自网络」 |
| [ScheutieOS-8.4.2.dmg](https://github.com/LynneScheutie/ScheutieOS/releases/download/macOS-v8.4.2/ScheutieOS-8.4.2.dmg) | 1.6 MB | 有拖拽窗口，拖进「应用程序」那种熟悉的流程 |
| [ScheutieOS-8.4.2.zip](https://github.com/LynneScheutie/ScheutieOS/releases/download/macOS-v8.4.2/ScheutieOS-8.4.2.zip) | 1.5 MB | 解压得到 app，自己拖到「应用程序」 |

全部版本见 [Releases](https://github.com/LynneScheutie/ScheutieOS/releases)。

> [!IMPORTANT]
> **仅支持 Apple Silicon（M1 / M2 / M3 / M4），需要 macOS 13.0 及以上。Intel Mac 用不了。**
> Windows 版目前只有源码，需在 Windows 上自行构建，见下方「构建」一节。

## 安装

1. 下载上面任意一个文件
2. `.pkg` 直接双击安装；`.dmg` 拖进「应用程序」；`.zip` 解压后拖进「应用程序」
3. 首次打开若提示「无法验证开发者」，到「系统设置 → 隐私与安全性」点「仍要打开」
4. 如果提示文件已损坏，终端执行：

```bash
xattr -dr com.apple.quarantine /Applications/ScheutieOS.app
```

用 `.pkg` 安装的话一般不会遇到第 3、4 步。

打开后用你自己的 DeepSeek 账号登录即可，**软件不含任何账号或密钥**，聊天记录存在你的账号里，换机器登录就能看到。

## 校验值

| 文件 | SHA-256 |
| --- | --- |
| `ScheutieOS-8.4.2.pkg` | `714e0000713056309079f14bbf927e6d628208733074ef8647d6f8e8c09d2177` |
| `ScheutieOS-8.4.2.dmg` | `ec648d95b0d5ba124a5b1ac1853fe58075927b622966fb51c7f3b0a891b232c9` |
| `ScheutieOS-8.4.2.zip` | `bb9d46132d8c984813c04f998ee57f0556d911ed9033c28281eab844f40fa15b` |

对比方式：`shasum -a 256 文件名`。

## 为什么做这个

**起因很直接：macOS 上没有一个本地的 DeepSeek 软件。** 官方只有网页版和手机 App，在 Mac 上想用，就得开浏览器、在一堆标签页里来回翻。于是先给网页做了个壳——独立图标、独立窗口、独立会话，让它看起来、用起来都像一个正经的 Mac 应用，而不是一个浏览器标签。

**后来真正离不开的，是它补上了网页端做不到的事：导出。** 一段聊了几十轮的对话，想留存只有两个办法：截图，或者手动全选复制——后者会把侧边栏、按钮文字、时间戳一起带进来，粘到文档里还得逐行清理。

这个客户端把对话结构化提取出来，三种格式随便挑，并且给了一个网页端没有的统计：这段对话到底多少字、其中中文多少、英文多少。

## 导出

| 方式 | 说明 |
| --- | --- |
| **PDF** | 「打印 / 存储为 PDF…」（⌘P / Ctrl+P），走系统打印管线，排版与屏幕一致，适合归档与打印 |
| **Markdown** | 保留标题、列表、代码块结构，适合再编辑或放进笔记软件 |
| **纯文本** | 只要文字，不要格式 |
| **剪贴板** | 复制全文、复制选中、复制为 Markdown，三种粒度 |

导出前会先剥掉对话容器之外的界面元素，所以粘出来的是干净的对话，不含按钮和侧栏。

## 字数统计

「统计对话字数」给出三个数字：

```
共 12483 字符 · 中文 6821 字 · 英文 912 词
```

中英文分开计——中文按字计、英文按词计，混排内容不会被算成一个笼统的「字符数」。长对话想估算篇幅、判断该不该拆分时有用。

## 阅读增强

- **外观**：跟随系统 / 强制暗色 / 强制亮色，覆盖网页自身的主题判断
- **自定义 CSS**：粘贴自己的样式表，用来调字号、行距、代码块配色。注入方式是 `adoptedStyleSheets` 构造样式表，绕开页面的 Content-Security-Policy——普通的 `<style>` 标签在这里会被直接拦掉
- **自定义 User-Agent**：网页会识别「非浏览器」并降级渲染，靠 UA 覆盖绕过去
- **多标签**：一个窗口开多个会话
- **八种界面语言**：中、英、法、俄、西、阿、日、韩

## 目录

| 路径 | 说明 |
| --- | --- |
| `macOS/src/main.swift` | 主窗口、菜单、标签会话、导出流程（1636 行） |
| `macOS/src/Enhance.swift` | 外观覆盖、CSS 注入、Markdown 导出、字数统计（611 行） |
| `macOS/src/L10n.swift` | 八语言文案表（317 行） |
| `macOS/src/About.swift` | 关于面板与更新检查 |
| `macOS/tests/` | 导出逻辑的样例与测试 |
| `Windows/src/MainForm.cs` | Windows 主窗口（893 行） |
| `Windows/src/InjectedJs.cs` | 注入到页面的增强运行时，从 macOS 版移植 |
| `Windows/src/Installer.cs` 等 | 自解压安装、卸载、快捷方式（约 400 行） |

## 构建

### macOS

需要 Xcode 命令行工具。图标处理与 DMG 排版用 Python：

```bash
cd macOS
pip3 install pillow            # 仅生成图标时需要
./build.sh                     # 产出 build/ScheutieOS.app
./make_dist.sh                 # 产出 dist/*.dmg / .pkg / .zip
```

`make_dist.sh` 排版 DMG 还需要 `mac_alias` 与 `ds_store`：

```bash
pip3 install mac_alias ds_store pillow
```

### Windows

在 Windows 10+ 上，PowerShell 5.1 起：

```powershell
cd Windows
.\build.ps1
```

没有 .NET SDK 8 会自动装（优先走 winget，无管理员权限也能装到项目目录）。产出 `build\ScheutieOS-Setup.exe`，自包含 .NET 运行时，装到别的机器不需要任何依赖。

### 测试

导出与统计的提取逻辑有离线测试，用 jsdom 跑，不联网：

```bash
cd macOS
npm install --prefix tests jsdom
./tests/run.sh
```

## 已知局限

说在前面，省得装了才发现：

- **依赖上游页面结构**。导出和统计都是解析 `chat.deepseek.com` 的 DOM，DeepSeek 改版就可能失效，得跟着改选择器
- **不是官方客户端**。本项目与 DeepSeek 无关，只是把公开网页装进窗口
- **CSP 收紧会影响注入**。目前靠 `adoptedStyleSheets` 绕过，如果对方改成更严格的策略，自定义 CSS 会先失效
- **导出长度受页面渲染限制**。极长的对话如果网页本身虚拟滚动了，没渲染过的部分取不到

## 事后反思

这件事做完才明白：最该先做的那一步，我跳过了。

**闭门造车。** 立项时的全部依据只有一句——Mac 上没有 DeepSeek 客户端。于是我直接开写壳。可「把网页装成独立 App」本来就是浏览器早做好的事：Safari 17 的「文件 › 添加到程序坞」（macOS 14 起）、Chrome / Edge 的「安装此站点为应用」，现成、免费、跟着系统更新。我在窗口、图标、签名、安装包上花的工夫，效果等同于两次菜单点击，而且更差——要装包、要过 Gatekeeper、还要担心对方改版。

**信息闭塞。** 不是查不到，是没想到要查。脑子里先有了「我要写一个客户端」这个答案，再回过头去找配得上它的问题。只凭自己一个人的观察判断需求，最容易这样出错——我以为自己在开荒，其实那片地早被人住满了，世外桃源连门都开着，只是我没去推。

**壳不值钱，差异才值钱。** 整个项目里，网页端真的没有、也替代不了的只有导出：PDF、Markdown、纯文本，加中英文分开的字数统计。这部分现在仍然成立。「独立窗口」那部分从第一天起就是白干的——它占了大部分工作量，独特价值是零。

**还学到三件事。** 一是动手前先问三个人：「你现在怎么在 Mac 上用 DeepSeek」，十分钟能省两个月；二是别把「能写」当成「该写」，重写轮子最爽的是自己，不是用户；三是架在别人 DOM 上的东西注定短命，我早知道它会碎，只是没想到先碎在「根本不需要它」上。

留着这段不删，当个记号：下次想造轮子之前，先花十分钟确认世上是不是已经有轮子。

## 问题反馈

在 [Issues](https://github.com/LynneScheutie/ScheutieOS/issues) 里提交，请说明系统版本、软件版本，以及具体在做什么操作时出的问题。项目已停止维护，反馈会看，但不再修复功能性问题。

## 许可证

MIT，见 [LICENSE](LICENSE)。

© Eisice
