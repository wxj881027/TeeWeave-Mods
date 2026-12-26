# Exora 起跳、落地和步尘

起跳时弹出光环或星火，落地按坠落速度展开冲击环，跑过地面时扬起烟尘。

三种动作独立开关。可为不同动作分别选角色、配色和持续时间。轻微落差不触发落地光环，跑动速度和间距决定扬尘频率。

世界特效 · 脚本版本 2.0.0 · 配套 Windows 构建 `tw-2927b5e56901c86660022bf2`

[下载独立包](https://github.com/wxj881027/TeeWeave-Mods/releases/download/tw-2927b5e56901c86660022bf2/Exora-motion-2.0.0.zip)

## 安装与启用

1. 如果已装旧版，先禁用它。退出客户端，将原脚本和自己改过的文件备份到扫描目录外。
2. 将压缩包里的 `TeeWeave` 文件夹解压到 `TeeWeave.exe` 所在目录。脚本相对路径应为 `TeeWeave/mods/exora.motion.luau`，保留文件名和扩展名。
3. 打开「设置 → TeeWeave」并刷新。按 Ctrl+F 搜索 `exora.motion` 或「Exora 起跳、落地和步尘」。若启用了自定义管理页，可切回「内置管理」。
4. 点「启用」。若弹出授权窗口，阅读每项能力和风险，确认后再启用。可选能力能留空，之后可在「权限与数据」里调整。
5. 打开「使用与设置」，按上面的说明试用。

## 权限

无需额外授权，脚本仍可使用公开游戏数据、绘制和自己的私有存储。

## 可调参数

在「使用与设置」中调整。参数自动保存，「恢复默认参数」会重置这些选项。

| 分组 | 选项 | 默认值 | 可选范围 | 键 | 另需授权 |
| --- | --- | --- | --- | --- | --- |
| 起跳特效 | 开启起跳特效 | 开 | 开 / 关 | `jump_on` |  |
| 起跳特效 | 角色范围 | 自己 | 自己 / 本体和分身 / 所有人 / 其他玩家 | `jump_scope` |  |
| 起跳特效 | 配色 | 薄荷 | 薄荷 / 琥珀 / 薰衣草 / 蔷薇 / 冰蓝 / 雪白 | `jump_color` |  |
| 起跳特效 | 半径 | 40 | 12 至 108 | `jump_radius` |  |
| 起跳特效 | 持续 (ms) | 430 | 95 至 1600 | `jump_life` |  |
| 起跳特效 | 上升高度 | 6 | 0 至 40 | `jump_rise` |  |
| 起跳特效 | 不透明度 (%) | 80 | 4 至 100 | `jump_alpha` |  |
| 起跳特效 | 二段跳 | 开 | 开 / 关 | `jump_air` |  |
| 起跳特效 | 样式 | 星形 | 光环 / 火花 / 星形 | `jump_shape` |  |
| 起跳特效 | 粒子数 | 11 | 3 至 28 | `jump_count` |  |
| 落地光环 | 开启落地光环 | 开 | 开 / 关 | `land_on` |  |
| 落地光环 | 角色范围 | 自己 | 自己 / 本体和分身 / 所有人 / 其他玩家 | `land_scope` |  |
| 落地光环 | 配色 | 薄荷 | 薄荷 / 琥珀 / 薰衣草 / 蔷薇 / 冰蓝 / 雪白 | `land_color` |  |
| 落地光环 | 半径 | 40 | 12 至 108 | `land_radius` |  |
| 落地光环 | 持续 (ms) | 430 | 95 至 1600 | `land_life` |  |
| 落地光环 | 上升高度 | 6 | 0 至 40 | `land_rise` |  |
| 落地光环 | 不透明度 (%) | 80 | 4 至 100 | `land_alpha` |  |
| 落地光环 | 最低下落速度 | 4 | 1 至 24 | `land_speed` |  |
| 跑动扬尘 | 开启跑动扬尘 | 开 | 开 / 关 | `run_on` |  |
| 跑动扬尘 | 角色范围 | 自己 | 自己 / 本体和分身 / 所有人 / 其他玩家 | `run_scope` |  |
| 跑动扬尘 | 配色 | 薄荷 | 薄荷 / 琥珀 / 薰衣草 / 蔷薇 / 冰蓝 / 雪白 | `run_color` |  |
| 跑动扬尘 | 最小速度 | 3 | 1 至 24 | `run_speed` |  |
| 跑动扬尘 | 间隔距离 | 14 | 4 至 64 | `run_spacing` |  |
| 跑动扬尘 | 持续 (ms) | 440 | 100 至 1800 | `run_life` |  |
| 跑动扬尘 | 每步颗粒数 | 3 | 1 至 12 | `run_particles` |  |
| 跑动扬尘 | 尘团大小 | 10 | 2 至 22 | `run_size` |  |
| 跑动扬尘 | 不透明度 (%) | 80 | 4 至 100 | `run_alpha` |  |

## 从旧插件迁移

1. 先在旧版里禁用要替换的脚本，记下按键和自己调整过的参数。退出客户端，将原脚本和自己改过的文件备份到扫描目录外。
2. 同一个 ID 只保留一份脚本。下表中的旧 ID 已并入新插件，升级后请移出旧脚本，避免两份功能同时运行。客户端会提示重叠，不能替你判断哪些旧功能需要保留。
3. 安装新插件后在「设置 → TeeWeave」刷新，找到新插件并启用。逐项检查权限，安装包不授予任何权限。
4. 在「权限与数据」查看旧版。明确选中并确认后才会导入兼容参数。同 ID 升级时，按键绑定和私人数据各自选择。不同 ID 之间只导入列出的兼容参数，不导入按键、私人数据和权限。
5. 回到「使用与设置」核对各组开关，手动打开需要的子功能。已停用的旧插件不要同时开启。以前在 F1 写的绑定可能仍在原版设置里，确认后再决定是否保留。

| 旧插件 | 旧参数 | 新参数 |
| --- | --- | --- |
| `exora.jump` | `scope` | `jump_scope` |
| `exora.jump` | `color` | `jump_color` |
| `exora.jump` | `radius` | `jump_radius` |
| `exora.jump` | `life` | `jump_life` |
| `exora.jump` | `rise` | `jump_rise` |
| `exora.jump` | `alpha` | `jump_alpha` |
| `exora.jump` | `air` | `jump_air` |
| `exora.jump` | `shape` | `jump_shape` |
| `exora.jump` | `count` | `jump_count` |
| `exora.landing` | `scope` | `land_scope` |
| `exora.landing` | `color` | `land_color` |
| `exora.landing` | `radius` | `land_radius` |
| `exora.landing` | `life` | `land_life` |
| `exora.landing` | `rise` | `land_rise` |
| `exora.landing` | `alpha` | `land_alpha` |
| `exora.landing` | `speed` | `land_speed` |
| `exora.run-dust` | `scope` | `run_scope` |
| `exora.run-dust` | `color` | `run_color` |
| `exora.run-dust` | `speed` | `run_speed` |
| `exora.run-dust` | `spacing` | `run_spacing` |
| `exora.run-dust` | `life` | `run_life` |
| `exora.run-dust` | `particles` | `run_particles` |
| `exora.run-dust` | `size` | `run_size` |
| `exora.run-dust` | `alpha` | `run_alpha` |

## 停用或移除

在插件页点「禁用」。已发送的消息和已经发生的服务器操作无法撤回。禁用会保留当前版本的授权，要撤销时在「权限与数据」中管理。退出客户端后，移出对应脚本即可卸载，私有存储会保留。

如需打开内置管理页，可在 F1 输入 `tw_settings original`。重新扫描用 `tw_scan`，停用用 `tw_disable exora.motion`。

参考 Exora 的功能线索 `xc_jump_fx;xc_land_fx;xc_run_dust`。本插件按 TeeWeave 接口独立实现，实际行为以此页为准。

脚本 SHA-256 为 `0c7bb62be40879e332ae52f2d930df0d1ec0214c55625cee65dd817ca4e4d8ac`。
