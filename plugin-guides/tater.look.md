# Tater 武器与角色外观

按角色调整武器贴图、锤子位置、冻结时的武士刀、武器与钩的颜色、角色大小和脚部颜色。

前三项默认开启，变色、迷你角色和纯色脚部默认关闭。冻结武士刀优先于手枪贴图。武器变色优先于手枪色，纯色脚部优先于角色变色。碰撞范围不变。

外观 · 脚本版本 2.0.0 · 配套 Windows 构建 `tw-2927b5e56901c86660022bf2`

[下载独立包](https://github.com/wxj881027/TeeWeave-Mods/releases/download/tw-2927b5e56901c86660022bf2/Tater-look-2.0.0.zip)

## 安装与启用

1. 如果已装旧版，先禁用它。退出客户端，将原脚本和自己改过的文件备份到扫描目录外。
2. 将压缩包里的 `TeeWeave` 文件夹解压到 `TeeWeave.exe` 所在目录。脚本相对路径应为 `TeeWeave/mods/tater.look.luau`，保留文件名和扩展名。
3. 打开「设置 → TeeWeave」并刷新。按 Ctrl+F 搜索 `tater.look` 或「Tater 武器与角色外观」。若启用了自定义管理页，可切回「内置管理」。
4. 点「启用」。若弹出授权窗口，阅读每项能力和风险，确认后再启用。可选能力能留空，之后可在「权限与数据」里调整。
5. 打开「使用与设置」，按上面的说明试用。

## 权限

- 必需 `render.style`。临时改变角色、武器和钩的外观、大小、位置与可见性，仅对本地画面生效。

## 可调参数

在「使用与设置」中调整。参数自动保存，「恢复默认参数」会重置这些选项。

| 分组 | 选项 | 默认值 | 可选范围 | 键 | 另需授权 |
| --- | --- | --- | --- | --- | --- |
| 统一手枪外观 | 开启统一手枪外观 | 开 | 开 / 关 | `gun_on` |  |
| 统一手枪外观 | 角色范围 | 所有人 | 自己 / 本体和分身 / 所有人 / 其他玩家 | `gun_scope` |  |
| 统一手枪外观 | 类型着色 | 开 | 开 / 关 | `gun_tint` |  |
| 锤子跟随瞄准 | 开启锤子跟随瞄准 | 开 | 开 / 关 | `hammer_on` |  |
| 锤子跟随瞄准 | 角色范围 | 自己 | 自己 / 本体和分身 / 所有人 / 其他玩家 | `hammer_scope` |  |
| 锤子跟随瞄准 | 距角色中心 | 32 | 8 至 64 | `hammer_distance` |  |
| 锤子跟随瞄准 | 挥锤时 | 显示原动作 | 显示原动作 / 始终跟随 | `hammer_keep` |  |
| 冻结武士刀 | 开启冻结武士刀 | 开 | 开 / 关 | `blade_on` |  |
| 冻结武士刀 | 角色范围 | 所有人 | 自己 / 本体和分身 / 所有人 / 其他玩家 | `blade_scope` |  |
| 冻结武士刀 | 闪光 | 保留 | 保留 / 关闭 | `blade_spark` |  |
| 武器与钩变色 | 开启武器与钩变色 | 关 | 开 / 关 | `cycle_on` |  |
| 武器与钩变色 | 角色范围 | 自己 | 自己 / 本体和分身 / 所有人 / 其他玩家 | `cycle_scope` |  |
| 武器与钩变色 | 钩链和钩头 | 开 | 开 / 关 | `cycle_hook` |  |
| 武器与钩变色 | 武器 | 开 | 开 / 关 | `cycle_weapon` |  |
| 武器与钩变色 | 角色 | 关 | 开 / 关 | `cycle_tee` |  |
| 武器与钩变色 | 变色模式 | 彩虹 | 彩虹 / 脉动 / 暗色 / 随机 | `cycle_mode` |  |
| 武器与钩变色 | 速度 (%) | 100 | 0 至 500 | `cycle_speed` |  |
| 迷你角色 | 开启迷你角色 | 关 | 开 / 关 | `tiny_on` |  |
| 迷你角色 | 角色范围 | 所有人 | 自己 / 本体和分身 / 所有人 / 其他玩家 | `tiny_scope` |  |
| 迷你角色 | 角色大小 (%) | 62 | 20 至 100 | `tiny_size` |  |
| 纯色脚部 | 开启纯色脚部 | 关 | 开 / 关 | `feet_on` |  |
| 纯色脚部 | 角色范围 | 所有人 | 自己 / 本体和分身 / 所有人 / 其他玩家 | `feet_scope` |  |
| 纯色脚部 | 亮度 (%) | 100 | 15 至 100 | `feet_shade` |  |

## 从旧插件迁移

1. 先在旧版里禁用要替换的脚本，记下按键和自己调整过的参数。退出客户端，将原脚本和自己改过的文件备份到扫描目录外。
2. 同一个 ID 只保留一份脚本。下表中的旧 ID 已并入新插件，升级后请移出旧脚本，避免两份功能同时运行。客户端会提示重叠，不能替你判断哪些旧功能需要保留。
3. 安装新插件后在「设置 → TeeWeave」刷新，找到新插件并启用。逐项检查权限，安装包不授予任何权限。
4. 在「权限与数据」查看旧版。明确选中并确认后才会导入兼容参数。同 ID 升级时，按键绑定和私人数据各自选择。不同 ID 之间只导入列出的兼容参数，不导入按键、私人数据和权限。
5. 回到「使用与设置」核对各组开关，手动打开需要的子功能。已停用的旧插件不要同时开启。以前在 F1 写的绑定可能仍在原版设置里，确认后再决定是否保留。

| 旧插件 | 旧参数 | 新参数 |
| --- | --- | --- |
| `tater.gun` | `scope` | `gun_scope` |
| `tater.gun` | `tint` | `gun_tint` |
| `tater.hammer-aim` | `scope` | `hammer_scope` |
| `tater.hammer-aim` | `distance` | `hammer_distance` |
| `tater.hammer-aim` | `keep` | `hammer_keep` |
| `tater.katana` | `scope` | `blade_scope` |
| `tater.katana` | `spark` | `blade_spark` |
| `tater.rainbow` | `scope` | `cycle_scope` |
| `tater.rainbow` | `hook` | `cycle_hook` |
| `tater.rainbow` | `weapon` | `cycle_weapon` |
| `tater.rainbow` | `tee` | `cycle_tee` |
| `tater.rainbow` | `mode` | `cycle_mode` |
| `tater.rainbow` | `speed` | `cycle_speed` |
| `tater.tiny` | `scope` | `tiny_scope` |
| `tater.tiny` | `size` | `tiny_size` |
| `tater.white-feet` | `scope` | `feet_scope` |
| `tater.white-feet` | `shade` | `feet_shade` |

## 停用或移除

在插件页点「禁用」。已发送的消息和已经发生的服务器操作无法撤回。禁用会保留当前版本的授权，要撤销时在「权限与数据」中管理。退出客户端后，移出对应脚本即可卸载，私有存储会保留。

如需打开内置管理页，可在 F1 输入 `tw_settings original`。重新扫描用 `tw_scan`，停用用 `tw_disable tater.look`。

参考 Tater 的功能线索 `tc_render_weapons_as_gun;tc_hammer_rotates_with_cursor;tc_frozen_katana;tc_rainbow_tees;tc_tiny_tees;tc_white_feet`。本插件按 TeeWeave 接口独立实现，实际行为以此页为准。

脚本 SHA-256 为 `ef094a940f9bfefb4f94dbd4659347b2c4d5bc74b79a5f9bd5122d864605c250`。
