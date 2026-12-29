# 微信线索吸附助手 · Windows 适配版

[下载绿色版 v2026.12.29.2](https://github.com/Jerry-Tang95/wechat-lead-adsorb-site/releases/download/v2026.12.29.2/wechat-lead-adsorb-adapted_v2026.12.29.2.zip)　·　[浏览官网](https://jerry-tang95.github.io/wechat-lead-adsorb-site/)　·　[本版更新和校验值](https://github.com/Jerry-Tang95/wechat-lead-adsorb-site/releases/tag/v2026.12.29.2)　·　[历史版本](https://github.com/Jerry-Tang95/wechat-lead-adsorb-site/releases)

在微信旁边核对线索、查重填表，也可以查看知识库答复和准备话术。**CRM 由你保存，微信由你发送。**

Windows 10 / 11　·　绿色免安装　·　ZIP 约 100.5 MiB　·　2026 年 12 月 29 日更新

> **当前推荐 v2026.12.29.2。** 收到切换微信会话后线索读取变慢的反馈，已撤回 v2026.12.29.4 的推荐，恢复原来的读取逻辑和查重窗口顺序。
>
> 已安装 v2026.12.29.2 的用户无需操作。已安装较高版本的用户需要手动回退。先处理未保存的编辑，退出助手，将上方 ZIP 解压到新目录。若有自定义 `config.json`，请复制到新目录。启动后核对底部版本号和桌面快捷方式。
>
> 此版本不含后续的截图防卡保护。若微信截图时出现卡顿，请先保留编辑并退出助手。

<p align="center">
  <a href="assets/app-main-public.png"><img src="assets/app-main-public.png" width="29%" alt="粘贴模式，逐条核对三条线索"></a>
  <a href="assets/app-auto.png"><img src="assets/app-auto.png" width="29%" alt="自动读取，核对当前聊天和消息原文"></a>
  <a href="assets/app-reply.png"><img src="assets/app-reply.png" width="36%" alt="应答，区分知识库完整答复与获批话术"></a>
</p>

截图使用演示数据，号码已打码。点击任一截图可查看大图。

## 下载与升级

1. 如旧版正在运行，请先退出。下载 [`wechat-lead-adsorb-adapted_v2026.12.29.2.zip`](https://github.com/Jerry-Tang95/wechat-lead-adsorb-site/releases/download/v2026.12.29.2/wechat-lead-adsorb-adapted_v2026.12.29.2.zip)。GitHub 自动生成的 Source code 压缩包只包含官网文件。
2. 完整解压到可写目录，保留 `_internal` 文件夹。双击 `线索吸附助手.exe`，核对窗口底部的版本号。
3. 第一次查重前，确认 `config.json` 中的 CRM 地址，在助手使用的浏览器窗口中登录。有自定义配置的用户请保留旧版配置，并核对快捷方式是否指向新版。
4. 同一 Windows 账号默认沿用 `%LOCALAPPDATA%\WeChatLeadAdsorb\data` 中的映射、偏好和应答配置。详细操作和故障排查手册随 ZIP 提供。

## 三种工作模式

| 模式 | 使用方法 |
|---|---|
| **粘贴模式** · `Alt+1` | 将一批消息粘贴进原文框。用 `Ctrl+↑`、`Ctrl+↓` 切换线索，核对后点「一键查重」。 |
| **自动读取** · `Alt+2` | 进入要处理的微信聊天。手动编辑会锁定当前线索，按 `F5` 解锁并刷新。 |
| **应答** · `Alt+3` | 配置问答服务与账号，输入问题按回车，或在会话可读时按 `Ctrl+Alt+Q`。获批话术可填入微信输入框。 |

- 微信 4.2.1 及以上建议用「粘贴模式」。读取接口不可用时，仍可手动提问。
- 同一批次逐条保留修改。切换模式、切换微信会话或重新识别前，请先处理需要保留的内容。
- 「[记住映射](assets/app-mapping.png)」可以登记群名对应的媒介和建档类型，也可以只登记项目别名。
- 助手只查重当前选中的号码，保留消息原文作为咨询备注，不自动填写 CRM 的微信号字段。
- 应答需要已授权的网页问答服务。请确认账号、目标会话和预览区的对客话术，消息由本人发送。

## v2026.12.29.2 更新

- 勾选「吸附微信」后，点「一键查重」或按 `Ctrl+Enter`，微信和助手留在前面。浏览器会恢复并选中正确的 CRM 标签页，显示在这两个窗口后面。
- 微信保持小窗时，可从露出的区域查看结果。点一下 CRM 就能操作完整页面。切回微信时助手跟着回来。取消吸附后，查重会直接切到 CRM。
- Edge 和 Chrome 在隔离站点共通过 16 个查重场景，模拟微信切换 48 轮通过。仍需手动保存 CRM 记录和发送微信消息。

### 历史版本性能对照

| Windows 11 同机实测中位数 | v2026.12.24.1 | v2026.12.27.1 |
|---|---:|---:|
| EXE 启动到窗口可响应 | 1.28 秒 | 0.60 秒 |
| 微信完整读取一次 | 83.53 ms | 18.00 ms |
| EXE 空闲 3 秒后专用内存 | 52.83 MiB | 43.91 MiB |

两版成品交替测试，各 7 次，微信 4.1.15.56 只读对照 30 轮。完整读取耗时不含等待下一次采集的时间，内存不含微信和浏览器。实际表现会随设备、聊天内容和系统负载变化。

## 校验与排障

在下载目录中运行 PowerShell 命令核对附件。

```powershell
Get-FileHash -Algorithm SHA256 -LiteralPath '.\wechat-lead-adsorb-adapted_v2026.12.29.2.zip'
```

- 文件大小为 105,354,663 字节。
- SHA-256 为 `b6fbbe531553b2322c36e540182212a5ccf8e8dd73b0d0c8724e37ac66d85a55`。
- 遇到问题时可以点「导出诊断报告」。发送给维护人员前请检查内容。请勿将客户资料、账号信息或诊断日志上传到公开 Issue。

## 关于此仓库

本仓库维护 [GitHub Pages 官网](https://jerry-tang95.github.io/wechat-lead-adsorb-site/)、界面截图和 Windows 绿色版下载。产品源码保存在独立的私有仓库，未开源授权。

- `index.html` 为静态页面，GitHub Pages 从 `main` 根目录发布。可直接打开文件进行本地预览。
- [version.json](version.json) 供客户端检查更新，包含版本号、日期、下载直链与更新摘要。
- 每版只在本仓库 Release 上传一份英文 ZIP。官网、客户端更新与产品发布说明共用同一条附件链接。
- `assets/` 保存脱敏实机截图、图标、介绍片及封面。视频演示早期界面，上方截图展示当前版本。
