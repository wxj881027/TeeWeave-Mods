# Rushie 钩键带锤

出钩同时让分身锤向受控角色。使用实际钩动作，兼容玩家改键。

连接分身后按住出钩键。

输入控制 · 脚本版本 1.1.0 · 配套 Windows 构建 `tw-2927b5e56901c86660022bf2`

[下载独立包](https://github.com/wxj881027/TeeWeave-Mods/releases/download/tw-2927b5e56901c86660022bf2/Rushie-hook-fly-1.1.0.zip)

## 安装与启用

1. 如果已装旧版，先禁用它。退出客户端，将原脚本和自己改过的文件备份到扫描目录外。
2. 将压缩包里的 `TeeWeave` 文件夹解压到 `TeeWeave.exe` 所在目录。脚本相对路径应为 `TeeWeave/mods/rushie.hook-fly.luau`，保留文件名和扩展名。
3. 打开「设置 → TeeWeave」并刷新。按 Ctrl+F 搜索 `rushie.hook-fly` 或「Rushie 钩键带锤」。若启用了自定义管理页，可切回「内置管理」。
4. 点「启用」。若弹出授权窗口，阅读每项能力和风险，确认后再启用。可选能力能留空，之后可在「权限与数据」里调整。
5. 打开「使用与设置」，按上面的说明试用。

## 权限

- 必需 `game.input`。在游戏操作期间读取按键和绑定动作。
- 必需 `game.dummy`。主动切换当前控制的角色，或让分身按游戏原有节奏上锤。

## 停用或移除

在插件页点「禁用」。已发送的消息和已经发生的服务器操作无法撤回。禁用会保留当前版本的授权，要撤销时在「权限与数据」中管理。退出客户端后，移出对应脚本即可卸载，私有存储会保留。

如需打开内置管理页，可在 F1 输入 `tw_settings original`。重新扫描用 `tw_scan`，停用用 `tw_disable rushie.hook-fly`。

参考 Rushie 的功能线索 `rc_deep_fly_on_rmb`。本插件按 TeeWeave 接口独立实现，实际行为以此页为准。

脚本 SHA-256 为 `d39b56d6a9ff681385a1a50248071761bca10c5a67bc3abff80c3812a168b2a0`。
