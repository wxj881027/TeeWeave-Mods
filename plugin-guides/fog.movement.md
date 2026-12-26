# Fog 扬尘、足印与风线

起跳、落地或急停时扬尘，跑步交替留下左右足印，高速移动时沿运动反方向拉出风线。

三组效果仅跟随当前角色。脚下没有实心地面时不留足印。可分别调整触发速度、粒子、间距和配色。

世界特效 · 脚本版本 2.0.0 · 配套 Windows 构建 `tw-2927b5e56901c86660022bf2`

[下载独立包](https://github.com/wxj881027/TeeWeave-Mods/releases/download/tw-2927b5e56901c86660022bf2/Fog-movement-2.0.0.zip)

## 安装与启用

1. 如果已装旧版，先禁用它。退出客户端，将原脚本和自己改过的文件备份到扫描目录外。
2. 将压缩包里的 `TeeWeave` 文件夹解压到 `TeeWeave.exe` 所在目录。脚本相对路径应为 `TeeWeave/mods/fog.movement.luau`，保留文件名和扩展名。
3. 打开「设置 → TeeWeave」并刷新。按 Ctrl+F 搜索 `fog.movement` 或「Fog 扬尘、足印与风线」。若启用了自定义管理页，可切回「内置管理」。
4. 点「启用」。若弹出授权窗口，阅读每项能力和风险，确认后再启用。可选能力能留空，之后可在「权限与数据」里调整。
5. 打开「使用与设置」，按上面的说明试用。

## 权限

无需额外授权，脚本仍可使用公开游戏数据、绘制和自己的私有存储。

## 可调参数

在「使用与设置」中调整。参数自动保存，「恢复默认参数」会重置这些选项。

| 分组 | 选项 | 默认值 | 可选范围 | 键 | 另需授权 |
| --- | --- | --- | --- | --- | --- |
| 起跳和急停扬尘 | 开启起跳和急停扬尘 | 开 | 开 / 关 | `dust_on` |  |
| 起跳和急停扬尘 | 扬尘数量 | 12 | 3 至 32 | `dust_dust` |  |
| 起跳和急停扬尘 | 起跳 | 开 | 开 / 关 | `dust_jump` |  |
| 起跳和急停扬尘 | 落地 | 开 | 开 / 关 | `dust_land` |  |
| 起跳和急停扬尘 | 急停与换向 | 开 | 开 / 关 | `dust_brake` |  |
| 起跳和急停扬尘 | 颗粒大小 | 8 | 2 至 20 | `dust_size` |  |
| 起跳和急停扬尘 | 不透明度 (%) | 80 | 4 至 100 | `dust_alpha` |  |
| 起跳和急停扬尘 | 配色 | 雪白 | 薄荷 / 琥珀 / 薰衣草 / 蔷薇 / 冰蓝 / 雪白 | `dust_color` |  |
| 足印 | 开启足印 | 开 | 开 / 关 | `steps_on` |  |
| 足印 | 步距 | 34 | 15 至 80 | `steps_gap` |  |
| 足印 | 保留时间 (毫秒) | 1700 | 250 至 8000 | `steps_life` |  |
| 足印 | 足迹形状 | 鞋印 | 鞋印 / 爪印 / 水迹 | `steps_style` |  |
| 足印 | 不透明度 (%) | 80 | 4 至 100 | `steps_alpha` |  |
| 足印 | 配色 | 薄荷 | 薄荷 / 琥珀 / 薰衣草 / 蔷薇 / 冰蓝 / 雪白 | `steps_color` |  |
| 高速风线 | 开启高速风线 | 开 | 开 / 关 | `wind_on` |  |
| 高速风线 | 触发速度 | 11 | 1 至 64 | `wind_threshold` |  |
| 高速风线 | 风线数 | 14 | 3 至 42 | `wind_count` |  |
| 高速风线 | 长度上限 | 160 | 24 至 380 | `wind_reach` |  |
| 高速风线 | 扩散半径 | 52 | 15 至 140 | `wind_spread` |  |
| 高速风线 | 不透明度 (%) | 80 | 4 至 100 | `wind_alpha` |  |
| 高速风线 | 配色 | 雪白 | 薄荷 / 琥珀 / 薰衣草 / 蔷薇 / 冰蓝 / 雪白 | `wind_color` |  |

## 从旧插件迁移

1. 先在旧版里禁用要替换的脚本，记下按键和自己调整过的参数。退出客户端，将原脚本和自己改过的文件备份到扫描目录外。
2. 同一个 ID 只保留一份脚本。下表中的旧 ID 已并入新插件，升级后请移出旧脚本，避免两份功能同时运行。客户端会提示重叠，不能替你判断哪些旧功能需要保留。
3. 安装新插件后在「设置 → TeeWeave」刷新，找到新插件并启用。逐项检查权限，安装包不授予任何权限。
4. 在「权限与数据」查看旧版。明确选中并确认后才会导入兼容参数。同 ID 升级时，按键绑定和私人数据各自选择。不同 ID 之间只导入列出的兼容参数，不导入按键、私人数据和权限。
5. 回到「使用与设置」核对各组开关，手动打开需要的子功能。已停用的旧插件不要同时开启。以前在 F1 写的绑定可能仍在原版设置里，确认后再决定是否保留。

| 旧插件 | 旧参数 | 新参数 |
| --- | --- | --- |
| `fog.dust` | `dust` | `dust_dust` |
| `fog.dust` | `jump` | `dust_jump` |
| `fog.dust` | `land` | `dust_land` |
| `fog.dust` | `brake` | `dust_brake` |
| `fog.dust` | `size` | `dust_size` |
| `fog.dust` | `alpha` | `dust_alpha` |
| `fog.dust` | `color` | `dust_color` |
| `fog.steps` | `gap` | `steps_gap` |
| `fog.steps` | `life` | `steps_life` |
| `fog.steps` | `style` | `steps_style` |
| `fog.steps` | `alpha` | `steps_alpha` |
| `fog.steps` | `color` | `steps_color` |
| `fog.wind` | `threshold` | `wind_threshold` |
| `fog.wind` | `count` | `wind_count` |
| `fog.wind` | `reach` | `wind_reach` |
| `fog.wind` | `spread` | `wind_spread` |
| `fog.wind` | `alpha` | `wind_alpha` |
| `fog.wind` | `color` | `wind_color` |

## 停用或移除

在插件页点「禁用」。已发送的消息和已经发生的服务器操作无法撤回。禁用会保留当前版本的授权，要撤销时在「权限与数据」中管理。退出客户端后，移出对应脚本即可卸载，私有存储会保留。

如需打开内置管理页，可在 F1 输入 `tw_settings original`。重新扫描用 `tw_scan`，停用用 `tw_disable fog.movement`。

参考 Fog 的功能线索 `fog_fun_dust;fog_fun_footprints;fog_fun_wind`。本插件按 TeeWeave 接口独立实现，实际行为以此页为准。

脚本 SHA-256 为 `07344a49812cc34066cd40fb09fd54e744eddf2ed40f56c46af7ee66285860d2`。
