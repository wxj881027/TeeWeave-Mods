# Qm 碰撞、弹道与爆炸范围

标出角色碰撞、冻结与死亡采样点、锤击和拾取范围，预览武器弹道、激光反弹、忍者路径和爆炸内外圈。

按需要分别开启碰撞圈、瞄准预览和已发射弹体范围。预览按当前区域调参推算，遇到传送口停止。移动目标、动态开关和特殊服务器可能产生偏差。

几何辅助 · 脚本版本 2.0.0 · 配套 Windows 构建 `tw-2927b5e56901c86660022bf2`

[下载独立包](https://github.com/wxj881027/TeeWeave-Mods/releases/download/tw-2927b5e56901c86660022bf2/Qm-geometry-2.0.0.zip)

## 安装与启用

1. 如果已装旧版，先禁用它。退出客户端，将原脚本和自己改过的文件备份到扫描目录外。
2. 将压缩包里的 `TeeWeave` 文件夹解压到 `TeeWeave.exe` 所在目录。脚本相对路径应为 `TeeWeave/mods/qm.geometry.luau`，保留文件名和扩展名。
3. 打开「设置 → TeeWeave」并刷新。按 Ctrl+F 搜索 `qm.geometry` 或「Qm 碰撞、弹道与爆炸范围」。若启用了自定义管理页，可切回「内置管理」。
4. 点「启用」。若弹出授权窗口，阅读每项能力和风险，确认后再启用。可选能力能留空，之后可在「权限与数据」里调整。
5. 打开「使用与设置」，按上面的说明试用。

## 权限

无需额外授权，脚本仍可使用公开游戏数据、绘制和自己的私有存储。

## 可调参数

在「使用与设置」中调整。参数自动保存，「恢复默认参数」会重置这些选项。

| 分组 | 选项 | 默认值 | 可选范围 | 键 | 另需授权 |
| --- | --- | --- | --- | --- | --- |
| 碰撞范围 | 开启碰撞范围 | 开 | 开 / 关 | `body_on` |  |
| 碰撞范围 | 角色范围 | 自己 | 自己 / 本体和分身 / 同队 / 所有人 | `body_scope` |  |
| 碰撞范围 | 角色几何 | 圆与方框 | 圆与方框 / 只画圆 / 只画方框 / 关 | `body_shape` |  |
| 碰撞范围 | 中心和采样点 | 开 | 开 / 关 | `body_samples` |  |
| 碰撞范围 | 锤击与钩头 | 开 | 开 / 关 | `body_hammer` |  |
| 碰撞范围 | 拾取物 | 开 | 开 / 关 | `body_pickup` |  |
| 碰撞范围 | 不透明度 (%) | 78 | 10 至 100 | `body_alpha` |  |
| 碰撞范围 | 线宽 | 1 | 1 至 4 | `body_width` |  |
| 碰撞范围 | 配色 | 薄荷 | 薄荷 / 琥珀 / 薰衣草 / 蔷薇 / 冰蓝 / 雪白 | `body_color` |  |
| 武器轨迹 | 开启武器轨迹 | 开 | 开 / 关 | `line_on` |  |
| 武器轨迹 | 手枪 | 开 | 开 / 关 | `line_gun` |  |
| 武器轨迹 | 忍者 | 开 | 开 / 关 | `line_ninja` |  |
| 武器轨迹 | 考虑玩家 | 开 | 开 / 关 | `line_tees` |  |
| 武器轨迹 | 线宽 | 2 | 1 至 7 | `line_width` |  |
| 武器轨迹 | 不透明度 (%) | 76 | 5 至 100 | `line_alpha` |  |
| 武器轨迹 | 轨迹 | 实线 | 实线 / 点线 | `line_form` |  |
| 武器轨迹 | 反弹上限 | 5 | 0 至 12 | `line_bounce` |  |
| 武器轨迹 | 配色 | 薄荷 | 薄荷 / 琥珀 / 薰衣草 / 蔷薇 / 冰蓝 / 雪白 | `line_color` |  |
| 弹体和爆炸范围 | 开启弹体和爆炸范围 | 开 | 开 / 关 | `area_on` |  |
| 弹体和爆炸范围 | 榴弹范围 | 内外圈 | 内外圈 / 外圈 / 关 | `area_bomb` |  |
| 弹体和爆炸范围 | 冻结弹 | 开 | 开 / 关 | `area_freeze` |  |
| 弹体和爆炸范围 | 激光范围 | 开 | 开 / 关 | `area_beam` |  |
| 弹体和爆炸范围 | 不透明度 (%) | 75 | 5 至 100 | `area_alpha` |  |
| 弹体和爆炸范围 | 线宽 | 1 | 1 至 4 | `area_width` |  |

## 从旧插件迁移

1. 先在旧版里禁用要替换的脚本，记下按键和自己调整过的参数。退出客户端，将原脚本和自己改过的文件备份到扫描目录外。
2. 同一个 ID 只保留一份脚本。下表中的旧 ID 已并入新插件，升级后请移出旧脚本，避免两份功能同时运行。客户端会提示重叠，不能替你判断哪些旧功能需要保留。
3. 安装新插件后在「设置 → TeeWeave」刷新，找到新插件并启用。逐项检查权限，安装包不授予任何权限。
4. 在「权限与数据」查看旧版。明确选中并确认后才会导入兼容参数。同 ID 升级时，按键绑定和私人数据各自选择。不同 ID 之间只导入列出的兼容参数，不导入按键、私人数据和权限。
5. 回到「使用与设置」核对各组开关，手动打开需要的子功能。已停用的旧插件不要同时开启。以前在 F1 写的绑定可能仍在原版设置里，确认后再决定是否保留。

| 旧插件 | 旧参数 | 新参数 |
| --- | --- | --- |
| `qm.hitbox` | `scope` | `body_scope` |
| `qm.hitbox` | `shape` | `body_shape` |
| `qm.hitbox` | `samples` | `body_samples` |
| `qm.hitbox` | `hammer` | `body_hammer` |
| `qm.hitbox` | `pickup` | `body_pickup` |
| `qm.hitbox` | `alpha` | `body_alpha` |
| `qm.hitbox` | `width` | `body_width` |
| `qm.hitbox` | `color` | `body_color` |
| `qm.trajectory` | `gun` | `line_gun` |
| `qm.trajectory` | `ninja` | `line_ninja` |
| `qm.trajectory` | `tees` | `line_tees` |
| `qm.trajectory` | `width` | `line_width` |
| `qm.trajectory` | `alpha` | `line_alpha` |
| `qm.trajectory` | `form` | `line_form` |
| `qm.trajectory` | `bounce` | `line_bounce` |
| `qm.trajectory` | `color` | `line_color` |
| `qm.projectile-range` | `bomb` | `area_bomb` |
| `qm.projectile-range` | `freeze` | `area_freeze` |
| `qm.projectile-range` | `beam` | `area_beam` |
| `qm.projectile-range` | `alpha` | `area_alpha` |
| `qm.projectile-range` | `width` | `area_width` |

## 停用或移除

在插件页点「禁用」。已发送的消息和已经发生的服务器操作无法撤回。禁用会保留当前版本的授权，要撤销时在「权限与数据」中管理。退出客户端后，移出对应脚本即可卸载，私有存储会保留。

如需打开内置管理页，可在 F1 输入 `tw_settings original`。重新扫描用 `tw_scan`，停用用 `tw_disable qm.geometry`。

参考 Qm 的功能线索 `qm_show_collision_hitbox;qm_weapon_trajectory;qm_hitbox_show_projectiles`。本插件按 TeeWeave 接口独立实现，实际行为以此页为准。

脚本 SHA-256 为 `6c74eae27c6a3e7d188c3c18236d8b548aca7b45c37c0a2ecac8abb6b8c21f08`。
