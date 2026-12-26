# Exora 弹丸尾迹与命中特效

根据弹丸起点、速度和曲率计算尾迹，在墙面附近的弹丸和激光终点绘制弹孔、闪光和反弹火星。

按武器选择尾迹，发射闪光、弹孔和火星另调。仅依据可见快照和静态墙面估算，遮挡、延迟和快速转弯可能导致偏差。轨迹和弹孔各保留最多 96 个。

世界特效 · 脚本版本 2.0.0 · 配套 Windows 构建 `tw-2927b5e56901c86660022bf2`

[下载独立包](https://github.com/wxj881027/TeeWeave-Mods/releases/download/tw-2927b5e56901c86660022bf2/Exora-ammo-2.0.0.zip)

## 安装与启用

1. 如果已装旧版，先禁用它。退出客户端，将原脚本和自己改过的文件备份到扫描目录外。
2. 将压缩包里的 `TeeWeave` 文件夹解压到 `TeeWeave.exe` 所在目录。脚本相对路径应为 `TeeWeave/mods/exora.ammo.luau`，保留文件名和扩展名。
3. 打开「设置 → TeeWeave」并刷新。按 Ctrl+F 搜索 `exora.ammo` 或「Exora 弹丸尾迹与命中特效」。若启用了自定义管理页，可切回「内置管理」。
4. 点「启用」。若弹出授权窗口，阅读每项能力和风险，确认后再启用。可选能力能留空，之后可在「权限与数据」里调整。
5. 打开「使用与设置」，按上面的说明试用。

## 权限

无需额外授权，脚本仍可使用公开游戏数据、绘制和自己的私有存储。

## 可调参数

在「使用与设置」中调整。参数自动保存，「恢复默认参数」会重置这些选项。

| 分组 | 选项 | 默认值 | 可选范围 | 键 | 另需授权 |
| --- | --- | --- | --- | --- | --- |
| 弹丸尾迹 | 开启弹丸尾迹 | 开 | 开 / 关 | `trail_on` |  |
| 弹丸尾迹 | 射手范围 | 所有人 | 自己 / 本体和分身 / 所有人 / 其他玩家 | `trail_scope` |  |
| 弹丸尾迹 | 限定范围时未知射手 | 跳过 | 显示 / 跳过 | `trail_unknown` |  |
| 弹丸尾迹 | 颜色来源 | 按武器 | 按武器 / 自选 / 彩虹 | `trail_tint` |  |
| 弹丸尾迹 | 配色 | 薄荷 | 薄荷 / 琥珀 / 薰衣草 / 蔷薇 / 冰蓝 / 雪白 | `trail_color` |  |
| 弹丸尾迹 | 不透明度 (%) | 80 | 4 至 100 | `trail_alpha` |  |
| 弹丸尾迹 | 手枪 | 开 | 开 / 关 | `trail_gun` |  |
| 弹丸尾迹 | 霰弹 | 开 | 开 / 关 | `trail_shotgun` |  |
| 弹丸尾迹 | 榴弹 | 开 | 开 / 关 | `trail_grenade` |  |
| 弹丸尾迹 | 尾迹时长 (ms) | 86 | 0 至 340 | `trail_life` |  |
| 弹丸尾迹 | 起点宽度 | 6 | 1 至 18 | `trail_width` |  |
| 弹丸尾迹 | 头部光晕 | 21 | 0 至 60 | `trail_radius` |  |
| 弹丸尾迹 | 弧线细分 | 8 | 2 至 16 | `trail_segments` |  |
| 命中特效 | 开启命中特效 | 开 | 开 / 关 | `impact_on` |  |
| 命中特效 | 射手范围 | 所有人 | 自己 / 本体和分身 / 所有人 / 其他玩家 | `impact_scope` |  |
| 命中特效 | 限定范围时未知射手 | 跳过 | 显示 / 跳过 | `impact_unknown` |  |
| 命中特效 | 颜色来源 | 按武器 | 按武器 / 自选 / 彩虹 | `impact_tint` |  |
| 命中特效 | 配色 | 薄荷 | 薄荷 / 琥珀 / 薰衣草 / 蔷薇 / 冰蓝 / 雪白 | `impact_color` |  |
| 命中特效 | 不透明度 (%) | 80 | 4 至 100 | `impact_alpha` |  |
| 命中特效 | 弹孔 | 冷却 | 深色 / 冷却 / 命中色 / 关闭 | `impact_style` |  |
| 命中特效 | 弹孔保留秒数 | 5 | 1 至 30 | `impact_seconds` |  |
| 命中特效 | 大小 (%) | 100 | 25 至 260 | `impact_size` |  |
| 命中特效 | 闪光 (%) | 78 | 0 至 130 | `impact_flash` |  |
| 命中特效 | 射击起点 | 开 | 开 / 关 | `impact_muzzle` |  |
| 命中特效 | 火星数 | 6 | 0 至 18 | `impact_sparks` |  |
| 命中特效 | 来源 | 全部 | 全部 / 只看弹丸 / 只看激光 | `impact_weapon` |  |

## 从旧插件迁移

1. 先在旧版里禁用要替换的脚本，记下按键和自己调整过的参数。退出客户端，将原脚本和自己改过的文件备份到扫描目录外。
2. 同一个 ID 只保留一份脚本。下表中的旧 ID 已并入新插件，升级后请移出旧脚本，避免两份功能同时运行。客户端会提示重叠，不能替你判断哪些旧功能需要保留。
3. 安装新插件后在「设置 → TeeWeave」刷新，找到新插件并启用。逐项检查权限，安装包不授予任何权限。
4. 在「权限与数据」查看旧版。明确选中并确认后才会导入兼容参数。同 ID 升级时，按键绑定和私人数据各自选择。不同 ID 之间只导入列出的兼容参数，不导入按键、私人数据和权限。
5. 回到「使用与设置」核对各组开关，手动打开需要的子功能。已停用的旧插件不要同时开启。以前在 F1 写的绑定可能仍在原版设置里，确认后再决定是否保留。

| 旧插件 | 旧参数 | 新参数 |
| --- | --- | --- |
| `exora.comet` | `scope` | `trail_scope` |
| `exora.comet` | `unknown` | `trail_unknown` |
| `exora.comet` | `tint` | `trail_tint` |
| `exora.comet` | `color` | `trail_color` |
| `exora.comet` | `alpha` | `trail_alpha` |
| `exora.comet` | `gun` | `trail_gun` |
| `exora.comet` | `shotgun` | `trail_shotgun` |
| `exora.comet` | `grenade` | `trail_grenade` |
| `exora.comet` | `life` | `trail_life` |
| `exora.comet` | `width` | `trail_width` |
| `exora.comet` | `radius` | `trail_radius` |
| `exora.comet` | `segments` | `trail_segments` |
| `exora.impacts` | `scope` | `impact_scope` |
| `exora.impacts` | `unknown` | `impact_unknown` |
| `exora.impacts` | `tint` | `impact_tint` |
| `exora.impacts` | `color` | `impact_color` |
| `exora.impacts` | `alpha` | `impact_alpha` |
| `exora.impacts` | `style` | `impact_style` |
| `exora.impacts` | `seconds` | `impact_seconds` |
| `exora.impacts` | `size` | `impact_size` |
| `exora.impacts` | `flash` | `impact_flash` |
| `exora.impacts` | `muzzle` | `impact_muzzle` |
| `exora.impacts` | `sparks` | `impact_sparks` |
| `exora.impacts` | `weapon` | `impact_weapon` |

## 停用或移除

在插件页点「禁用」。已发送的消息和已经发生的服务器操作无法撤回。禁用会保留当前版本的授权，要撤销时在「权限与数据」中管理。退出客户端后，移出对应脚本即可卸载，私有存储会保留。

如需打开内置管理页，可在 F1 输入 `tw_settings original`。重新扫描用 `tw_scan`，停用用 `tw_disable exora.ammo`。

参考 Exora 的功能线索 `xc_projectile_trail;xc_impact_holes`。本插件按 TeeWeave 接口独立实现，实际行为以此页为准。

脚本 SHA-256 为 `df481d18882a55f91e75686ebb455b21d446f555f2a411c35aa9c705970b3c00`。
