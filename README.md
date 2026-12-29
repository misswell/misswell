![misswell，暮色中的 Mac 工作台](./assets/desk.svg)

我是 **misswell**，独立开发者。用 Swift 和 SwiftUI 写 macOS、iOS 应用，也做浏览器扩展。

## Mac 工具箱

**[MacPilot](https://github.com/misswell/MacPilot)** · [下载](https://github.com/misswell/MacPilot/releases/latest)　从菜单栏查看剪贴板历史、提取截图文字，或把录屏转成 GIF。

**[AgentSpace](https://github.com/misswell/AgentSpace)** · [下载](https://github.com/misswell/AgentSpace/releases/latest)　让 AI 在独立的 Mac 桌面上操作应用，不占用你的键盘和鼠标。

**[DevSweep](https://github.com/misswell/DevSweep)** · [下载](https://github.com/misswell/DevSweep/releases/latest)　查看 Xcode、Node.js 和 AI 编程工具的缓存占用，按需清理。

**[IdeaLightRun](https://github.com/misswell/IdeaLightRun)** · [下载](https://github.com/misswell/IdeaLightRun/releases/latest)　不用打开 IntelliJ IDEA，就能按原配置启动 Java 项目或跑 JUnit 测试。

## 照片与视频

- **[OctoShrink](https://github.com/misswell/octo-shrink)** · [下载](https://github.com/misswell/octo-shrink/releases/latest)　拖入图片就能在本机批量压缩，支持 macOS、Windows 和 Linux。
- **[Vimemo 实刻](https://github.com/misswell/Vimemo)**　在 iPhone 或 iPad 上把一段视频做成实况照片，还能自选封面。
- **[Sevqo](https://github.com/misswell/Sevqo)**　用一句话或一张图搜索本地视频，直接跳到匹配的那一秒。

## 浏览器扩展

- **[Octoman 微博备份](https://github.com/misswell/octoman-weibo-backup)**　把公开微博存成离线可读的 HTML 文件。
- **[DeepSeek Sidebar](https://github.com/misswell/deepseek-sidebar)**　在 Chrome 侧栏同时问多个 AI，并排比较回答。
- **[Image Viewer](https://github.com/misswell/ImageViewer)**　直接在浏览器里缩放、旋转图片，给敏感区域打码。

<details>
<summary>更多工具 · 笔记、AI 和前端调试</summary>

- [ClipNest](https://github.com/misswell/ClipNest)　在 iPhone、iPad 或 Mac 上把剪贴板内容存成笔记，能用 Obsidian 继续编辑。
- [CCRBar](https://github.com/misswell/CCRBar)　在 Mac 菜单栏启停 Claude Code Router，查看运行状态。
- [DeepSeek Harness Desk](https://github.com/misswell/deepseek-harness-desk) · [官网](https://harness.liuguofeng.com/)　适用于 macOS、Windows 和 Linux 的 DeepSeek Harness 桌面客户端。
- [Workspace Extensions](https://github.com/misswell/dsh-advanced-provider-settings)　按最近使用时间排列 DeepSeek Harness 工作区，调整界面缩放比例。
- [xfehelper](https://github.com/misswell/xfehelper) 和 [localstore](https://github.com/misswell/localstore)　前端调试和本地数据存储工具。

</details>

## 开源协作

### [TokenHub](https://github.com/astaxie/TokenHub) · AI 网关

这些改动来自我的 [11 个已合并 PR](https://github.com/astaxie/TokenHub/pulls?q=is%3Apr+is%3Amerged+author%3Amisswell)。

- **模型接入**　服务商没有模型列表接口时，可以手动添加模型。导入时会自动识别语音合成模型，类型判错了也能改。
- **模型配置**　可在后台编辑模型说明、推理强度和输入输出类型。删除已发布的模型后，目录里仍保留原来的模板。
- **计费与配额**　语音合成支持按字符计费，中日韩字符可以按两个字符计算。配额页批量读取用量，减少数据库查询。
- **协议兼容**　修复了 Claude Code 读取 PDF 后与 OpenAI 兼容接口的对话中断问题。
- **后台管理**　创建项目或签发 API 密钥时，可以按姓名、邮箱或 ID 搜索负责人。
- **登录与部署**　管理员登录失败后，按账号和来源地址限制重试频率。控制台可以部署在已有网站的子路径下。

我还提交了[健康检查重试方案](https://github.com/astaxie/TokenHub/pull/478)，建议连续三次检查失败后再停用线路，避免偶发超时影响正常请求。

### 开发工具

我改进了 [OpenIDEA](https://github.com/l0ng-ai/openidea/pulls?q=is%3Apr+is%3Amerged+author%3Amisswell) 的 Java 构建和调试。

我还给 [Mayoi](https://github.com/sorrycc/Mayoi/pull/140) 和 [ThinkRail](https://github.com/JetBrains/thinkrail/pull/1314) 加了一个小功能，点开链接就能跳到源文件的指定行。

---

[全部项目](https://github.com/misswell?tab=repositories) · [misswell@foxmail.com](mailto:misswell@foxmail.com)
