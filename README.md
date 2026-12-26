# 校园网助手 · BIT-Web

为北京理工大学 BIT-Web 用户制作的非官方 Windows 桌面工具。连接 BIT-Web 时定期检查认证状态，确认未登录后尝试用本人的校园网上网账号登录。

**[下载 Windows 10 / 11 x64 版](https://github.com/lys12304529-hash/BIT-Web-Assistant/releases/download/v1.1.0/BIT-Web-Assistant-v1.1.0-win-x64.zip)** · [查看发布记录](https://github.com/lys12304529-hash/BIT-Web-Assistant/releases)

## 初次使用

1. 下载上面的 ZIP 并完整解压，双击 `BIT-Web.exe`。请使用 Release 中带有 `win-x64` 的文件，GitHub 自动生成的 Source code 不包含可运行程序。
2. 连接可信的 BIT-Web，打开「账号设置」，保存自己的校园网上网账号和密码。
3. 点击「开启自动检测」。默认间隔 90 秒，可输入 10 到 86400 之间的整数秒并保存。
4. 如需每次登录 Windows 自动开始检测，单独打开「登录 Windows 后自启」。首次运行时两个开关均关闭。

## 日常使用

- 「立即检测」仅查询状态。已在线时无法据此判断新密码是否正确。
- 关闭窗口后可从系统托盘重新打开助手。退出界面后检测仍可运行。
- 「关闭自动检测」只停止当前检测。自启开关只影响下次登录 Windows。
- 离开 BIT-Web 后仅检查本机网络名称。其他校区、不同网络名或认证参数可能不适用。

## 隐私与使用限制

仅在可信校园网络和个人电脑上使用，遵守学校网络规定。当前适配的认证入口使用 HTTP，网络名称可能被仿冒。程序未签名，请核实下载来源，勿关闭系统安全防护。

账号名保存在本机，密码通过 Windows 当前用户加密保存。登录时组件会临时写入含明文密码的 `session.json`，正常结束后删除，异常中断可能残留。请勿分享个人数据目录或含有凭据的截图。

## 卸载

关闭自启和自动检测，从托盘退出助手，删除解压目录与 `%LOCALAPPDATA%\BIT-Web-Assistant-v1`。后者包含本机保存的账号及设置。

## 组件与源码

登录组件来自 [Mmx233/BitSrunLoginGo v1.6.8](https://github.com/Mmx233/BitSrunLoginGo/releases/tag/v1.6.8)。发行包内附上游许可证、对应源码及本助手源码与构建脚本，详见 ZIP 中的 `使用说明.txt` 和 `Source` 目录。
