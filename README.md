# Lingo for Mac

**外语开口练，中文看纠错。** 适合想把学过的词用进生活和工作的中文使用者。支持英语、香港粤语、日语和西班牙语。

[**下载 Lingo 1.2.0 轻量版**](https://github.com/HE1107/lingo-mac/releases/download/v1.2.0/Lingo-1.2.0-Lite-AppleSilicon.zip) · [版本说明与校验文件](https://github.com/HE1107/lingo-mac/releases/latest) · [反馈问题](https://github.com/HE1107/lingo-mac/issues/new) · [English](#english)

Apple 芯片 Mac · macOS 14 或更高版本 · 约 60 MiB · 中文界面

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

## 安装、费用与隐私

- **这是内测版。** 应用使用本地签名，未经 Apple 公证。若 macOS 阻止打开，请先核对文件来源与校验值，参阅 [Apple 的说明](https://support.apple.com/zh-cn/102445)。无需关闭系统安全保护。若提示已损坏或包含恶意软件，请停止安装。
- **下载和预设练习免费。** 轻量版使用系统朗读和 OpenAI 实时语音，不含本地神经语音模型。实时通话、AI 纠错及联网总结等功能需要自己的 OpenAI API 账户和可用额度，费用由使用者承担。安装包没有开发者密钥。
- **密钥保存在本机登录钥匙串。** 在线通话的语音、对话及相关练习内容会发给 OpenAI 处理。学习记录保存在本机。同步[公开口语词库](https://github.com/HE1107/lingo-feed)不会上传你的对话或密钥。退出应用会停止随附的本机服务。
- 本仓库用于分发 Mac 应用、发布说明和收集反馈。请下载 Releases 中带 **Lite-AppleSilicon** 的安装包。GitHub 自动生成的 Source code 压缩包不包含可运行应用。第三方许可随应用提供。

## 反馈

邮件请发到 [1339889206@163.com](mailto:1339889206@163.com?subject=Lingo%20Mac%20feedback)，也可以[提交公开 Issue](https://github.com/HE1107/lingo-mac/issues/new)。欢迎写明 macOS 版本、练习语言、复现步骤和希望的效果。**请勿发送密钥、账号信息、私人录音或未经遮挡的聊天截图。**

## English

Lingo is a Mac speaking practice app for Chinese speakers learning English, Cantonese, Japanese or Spanish. Practice with a 3D partner and get written feedback in Simplified Chinese. Try pausing after “because” or interrupting the tutor. You can adjust the wait manually, too.

[Download the Mac beta](https://github.com/HE1107/lingo-mac/releases/latest) for Apple Silicon, macOS 14+. Choose the Lite ZIP. It is locally signed and has not been notarized by Apple. The interface and explanations are in Chinese. Guided exercises are free. Live calls and AI feedback require your own paid OpenAI API access. Audio and relevant conversation content are sent to OpenAI for online features. Your key is stored in macOS Keychain. Please keep keys and private data out of [feedback](mailto:1339889206@163.com).
