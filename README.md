# 黑夜君临遗物工作台（Windows 桌面版）

面向 PC Steam《艾尔登法环：黑夜君临》的本地离线遗物查看、筛选、智能配装、Lv.1 / Lv.15 属性对比与资料图鉴桌面客户端。

- **自动读取本地存档**：安装打开即可自动识别本机 Steam 存档目录（也支持手动选择任意 `.sl2` 备份文件）。
- **纯本地离线处理**：所有存档解析、筛选与配装求解均在本机完成，无需登录、不上传存档、无遥测追踪。
- **核心功能**：遗物仓库多维检索与冗余清理、手动配装与 Lv.1 / Lv.15 属性对比、智能求解配装（支持全局负面过滤与历史查询复用）、原生/本地预设管理、夜晚 Boss 推理与资料图鉴。

---

## 下载与安装

1. 前往 **[Releases](https://github.com/chrislincp/nightreign-relic-planner-releases/releases)** 页面，下载最新版本的 Windows 安装包（`nightreign-relic-planner-*-windows-x64-setup.exe`）。
2. 双击安装包按提示完成安装（支持 Windows 10 / 11 64 位，系统通常已自带 WebView2 运行时）。
3. 后续发布新版本时，可直接在 Releases 下载新版覆盖安装（若版本已启用内置更新检查，也可按客户端提示校验签名后升级）。

### 安装时弹出「Windows 已保护你的电脑」怎么办？

本项目为个人免费同人工具，未购买商业 Windows 代码签名证书，因此首次运行安装包时，Windows Defender SmartScreen 会提示「未知发布者」，属于正常现象：

1. 在弹窗中点击 **「更多信息」**；
2. 点击下方的 **「仍要运行」** 即可正常安装。

### 如何核对安装包完整性（推荐）

每个版本均附带 `SHA256SUMS` 校验文件。安装前可在安装包所在目录打开 PowerShell，执行以下命令核对文件哈希：

```powershell
Get-FileHash .\nightreign-relic-planner-*-windows-x64-setup.exe -Algorithm SHA256
```

将输出的 `Hash` 值（不区分大小写）与 Release 页面中 `SHA256SUMS` 的对应条目核对，完全一致即可确认安装包完整、未被篡改。

---

## 存档使用与安全说明

1. **查看与配装默认只读**：启动后自动读取本地 Steam 存档（通常位于 `%APPDATA%\Nightreign\<SteamID>\NR0000.sl2`），仅在内存中解析，不会自动改写你的游戏原存档。
2. **修改或写回预设前的注意事项**：
   - 如需将配装保存为游戏原生预设并写回/导出 `.sl2`，请先**完整退出游戏**，避免与正在运行的游戏或 Steam 云存档产生冲突；
   - 写回前请务必确认保留了原始存档备份，建议首次使用时先备份一份 `NR0000.sl2` 到独立目录。
3. **版本兼容保护**：当前面向 PC Steam `App 1.03.3 / Regulation 1.03.5` 实测；若后续游戏更新导致存档结构变化，客户端会自动降级为只读保护，不会强行写入未知格式。

---

## 声明与致谢

- 本工具为非官方免费玩家同人工具，与 FromSoftware、Bandai Namco 无关；游戏内词条文本、角色/Boss 名称与数值版权归原版权方所有。
- 本软件包含的第三方开源组件许可声明已随安装包一并附带。
- 反馈问题或建议请在本仓库的 **[Issues](https://github.com/chrislincp/nightreign-relic-planner-releases/issues)** 中提交（请勿上传个人原始 `.sl2` 存档或 SteamID）。
