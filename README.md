# Lingo for Mac

**外语开口练，中文看纠错。** 适合想把学过的词用进生活和工作的中文使用者。支持英语、香港粤语、日语和西班牙语。

[**下载 Lingo 1.3.0 统一版**](https://github.com/HE1107/lingo-mac/releases/download/v1.3.0/Lingo-1.3.0-AppleSilicon.zip) · [版本说明与校验文件](https://github.com/HE1107/lingo-mac/releases/latest) · [反馈问题](https://github.com/HE1107/lingo-mac/issues/new) · [English](#english)

Apple 芯片 Mac · macOS 14 或更高版本 · 约 60 MiB · 中文界面 · 本地语音按需下载

![咖啡店点单练习，左侧为陪练和任务，右侧为英文对话与中文纠错](media/conversation.jpg)

*图为应用内的模拟对话，展示中文纠错如何跟随外语对话出现。*

## 第一次可以怎么练

1. 解压后把 Lingo.app 拖入「应用程序」。打开「今日练习」里的「逐句练习」，无需密钥就能试试咖啡店点单。
2. 试着点一杯拿铁，再补充杯型和是否带走。想练自然对话，可以在「设置 → 连接 OpenAI」填入**你自己的 API 密钥**，开启麦克风，点一次「实时通话」。
3. 说到 *because…* 时停一停。自适应模式会根据句尾和以往停顿多等一会儿。遇到抢话，点「抢话了」，也可以手动设置等待 3 秒或 5 秒。
4. 在「表达库」回看场景和语气，在「表达训练」换个情境再练一次。想知道最近哪些说法流行，可以按朋友、同事或网络聊天等场合筛选。

<details>
<summary>看看首页和表达训练</summary>

![今日练习和生活、工作场景](media/home.jpg)

![按场合练习流行口语](media/expressions.jpg)

</details>

## 安装本地音色

1.3.0 起只需要一个安装包。直接打开就能用 Mac 系统朗读。连接 OpenAI 后可以用原声通话，不用先下载模型。

在 **练习设置 → 通话与声音 → 语音模型管理** 选择想练的语言。第一次安装会自动下载共用引擎。安装后切到对应的练习语言，在「通话声音」中选择本机合成或 OpenAI 原声，选择音色、试听并保存设置。

![语音模型管理面板，分别列出五项下载及所需流量](media/voice-models.png)

| 语音 | 音色 | 从零开始下载约需 |
| --- | --- | ---: |
| 英语 | Kokoro，美音和英音共 5 种 | 139 MB |
| 日语 | Kokoro，3 种 | 186 MB |
| 西班牙语 | Kokoro，3 种 | 138 MB |
| 香港粤语女声 | Qwen3-TTS HK | 1.59 GB |
| 香港粤语男声 | Canto-TTS Nano | 455 MB |

表格按首次安装单项计算。英语、日语和西班牙语共用 Kokoro，先装英语，再加西班牙语只需约 1.4 MB。所有语言都装好后共占用约 2.96 GB，安装时需要额外的临时空间。

- 应用从 [GitHub 语音资源](https://github.com/HE1107/lingo-mac/releases/tag/voice-packs-v1) 下载并检查每一段和完整包的 SHA-256。无需手动下载 .pack 文件或安装 Python。下载不需要 OpenAI 密钥。
- 网络中断后点重试可复用校验通过的完整分段。也可取消，或清理未完成的下载。移除音色时会保留其他语言仍需要的文件，学习记录不受影响。
- 语音保存在本机的 `~/Library/Application Support/Lingo/VoicePacks/v1/`。同一资源版本无需随应用升级重新下载。本地合成支持离线朗读，实时对话和 AI 纠错仍需联网。
- 从 1.2.0 Lite 升级时先退出旧版，再替换 Lingo.app。沿用原有的应用标识和钥匙串项目。旧 Full 内测包的内置模型不会随安装包一起搬移，建议先保留旧版，确认新音色可用后再自行清理。

## 安装、费用与隐私

- **这是内测版。** 应用使用本地签名，未经 Apple 公证。若 macOS 阻止打开，请先核对文件来源与校验值，参阅 [Apple 的说明](https://support.apple.com/zh-cn/102445)。无需关闭系统安全保护。若提示已损坏或包含恶意软件，请停止安装。
- **下载和预设练习免费。** 可选本地音色不需要额外的 OpenAI 语音合成请求。实时通话、AI 纠错及联网总结等功能需要自己的 OpenAI API 账户和可用额度，费用由使用者承担。安装包没有开发者密钥。
- **密钥保存在本机登录钥匙串。** 在线通话的语音、对话及相关练习内容会发给 OpenAI 处理。学习记录保存在本机。同步[公开口语词库](https://github.com/HE1107/lingo-feed)不会上传你的对话或密钥。退出应用会停止随附的本机服务。
- 本仓库用于分发 Mac 应用、发布说明和收集反馈。请下载 [最新正式发布页](https://github.com/HE1107/lingo-mac/releases/latest) 中带 **AppleSilicon.zip** 的安装包。GitHub 自动生成的 Source code 压缩包不包含可运行应用。第三方许可随应用提供。

## 反馈

邮件请发到 [1339889206@163.com](mailto:1339889206@163.com?subject=Lingo%20Mac%20feedback)，也可以[提交公开 Issue](https://github.com/HE1107/lingo-mac/issues/new)。欢迎写明 macOS 版本、练习语言、复现步骤和希望的效果。**请勿发送密钥、账号信息、私人录音或未经遮挡的聊天截图。**

## English

Lingo is a Mac speaking practice app for Chinese speakers learning English, Cantonese, Japanese or Spanish. Practice with a 3D partner and get written feedback in Simplified Chinese. Try pausing after “because” or interrupting the tutor. You can adjust the wait manually, too.

[Download the Mac beta](https://github.com/HE1107/lingo-mac/releases/latest) for Apple Silicon, macOS 14+. Choose the AppleSilicon ZIP. Version 1.3 adds optional on-device voices. Install or remove individual languages in the voice manager. The models are stored outside the app and shared components are downloaded only once. Local speech synthesis does not make AI conversations offline. It is locally signed and has not been notarized by Apple. The interface and explanations are in Chinese. Guided exercises are free. Live calls and AI feedback require your own paid OpenAI API access. Audio and relevant conversation content are sent to OpenAI for online features. Your key is stored in macOS Keychain. Please keep keys and private data out of [feedback](mailto:1339889206@163.com).
