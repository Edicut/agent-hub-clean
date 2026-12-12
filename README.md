# Agent Hub Clean

一个在 Windows 上管理智能体、项目和创作流程的桌面工作台。首次使用从空白工作区开始，连接你自己的客户端和平台账号。

**[下载安装包 · Windows x64 · v0.3.2](https://github.com/Edicut/agent-hub-clean/releases/download/v0.3.2/AgentHubClean-Setup-0.3.2.exe)**　[查看全部发行版本](https://github.com/Edicut/agent-hub-clean/releases)

## 第一次打开

1. 安装并启动 **Agent Hub Clean**。需要 Windows x64 和 Microsoft Edge WebView2 Runtime。
2. 首屏进入「连接器」。选择本机已安装并登录的 Codex 或 Claude Code，确认程序后再检查登录状态。暂时没有客户端时可以跳过。
3. 需要创作平台时，在同一页选择平台，在官方窗口登录自己的账号。无需把登录信息交给其他人。以后可随时从左栏「连接器」进入。

## 能做什么

- 统一查看工作记录、任务进度和审核事项，管理项目、灵感与资料。
- 在工作台内打开 AI 小镇，使用浅色、深色或定时主题，分别设置透明效果和界面动效。
- 管理视频、预览成片、导入流量数据并查看作品复盘。视频导出等功能需要本机配置相应工具。
- 在发布前核对作品、目标账号、文案和声明。多平台发布为测试功能，点击最终确认可能执行真实上传和投稿。平台授权、验证和审核要求由各平台决定。结果不明确时请先核对，避免重复投稿。

## 数据与版本

纯净版有独立的本机数据目录，安装包不包含制作人的对话、账号、登录状态、素材、工程或发布历史。升级既有纯净版时会保留你自己的本机数据。智能体和平台服务需要各自的账号与相应权限。

此仓库仅用于分发纯净版。安装器尚未进行发行商数字签名，请从本仓库的发行页下载，核对 SHA-256。若文件不匹配，请勿运行。

```powershell
Get-FileHash -Algorithm SHA256 -LiteralPath '.\AgentHubClean-Setup-0.3.2.exe'
```

[校验文件](https://github.com/Edicut/agent-hub-clean/releases/download/v0.3.2/AgentHubClean-Setup-0.3.2.exe.sha256)
