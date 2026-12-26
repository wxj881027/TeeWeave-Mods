# Qm 皮肤描边、变色和形变

给皮肤原轮廓描边，为身体与脚部循环着色，角色加速或撞击时产生果冻形变。

默认只描边。描边宽度单位为 0.1 世界像素，颜色与形变仅本机可见。形变会与 Arghena「转向、眼神和弹簧动画」中的弹簧效果竞争同一缩放值，建议两者只开一个。

外观 · 脚本版本 2.0.0 · 配套 Windows 构建 `tw-2927b5e56901c86660022bf2`

[下载独立包](https://github.com/wxj881027/TeeWeave-Mods/releases/download/tw-2927b5e56901c86660022bf2/Qm-appearance-2.0.0.zip)

## 安装与启用

1. 如果已装旧版，先禁用它。退出客户端，将原脚本和自己改过的文件备份到扫描目录外。
2. 将压缩包里的 `TeeWeave` 文件夹解压到 `TeeWeave.exe` 所在目录。脚本相对路径应为 `TeeWeave/mods/qm.appearance.luau`，保留文件名和扩展名。
3. 打开「设置 → TeeWeave」并刷新。按 Ctrl+F 搜索 `qm.appearance` 或「Qm 皮肤描边、变色和形变」。若启用了自定义管理页，可切回「内置管理」。
4. 点「启用」。若弹出授权窗口，阅读每项能力和风险，确认后再启用。可选能力能留空，之后可在「权限与数据」里调整。
5. 打开「使用与设置」，按上面的说明试用。

## 权限

- 必需 `render.style`。临时改变角色、武器和钩的外观、大小、位置与可见性，仅对本地画面生效。

## 可调参数

在「使用与设置」中调整。参数自动保存，「恢复默认参数」会重置这些选项。

| 分组 | 选项 | 默认值 | 可选范围 | 键 | 另需授权 |
| --- | --- | --- | --- | --- | --- |
| 皮肤描边 | 开启皮肤描边 | 开 | 开 / 关 | `edge_on` |  |
| 皮肤描边 | 生效范围 | 本体和分身 | 自己 / 本体和分身 / 所有人 / 其他玩家 | `edge_scope` |  |
| 皮肤描边 | 线宽 (十分之一像素) | 25 | 2 至 120 | `edge_width` |  |
| 皮肤描边 | 边线颜色 | 雪白 | 薄荷 / 琥珀 / 薰衣草 / 蔷薇 / 冰蓝 / 雪白 / 墨黑 | `edge_color` |  |
| 皮肤描边 | 不透明度 (%) | 80 | 4 至 100 | `edge_alpha` |  |
| 色相循环 | 开启色相循环 | 关 | 开 / 关 | `tint_on` |  |
| 色相循环 | 角色范围 | 自己 | 自己 / 本体和分身 / 所有人 / 其他玩家 | `tint_scope` |  |
| 色相循环 | 色相每秒度数 | 72 | 0 至 360 | `tint_speed` |  |
| 色相循环 | 脚部相位 | 32 | 0 至 360 | `tint_offset` |  |
| 色相循环 | 作用部位 | 全身 | 全身 / 身体 / 脚 | `tint_part` |  |
| 色相循环 | 不同角色 | 同步 | 同步 / 错开 | `tint_phase` |  |
| 果冻形变 | 开启果冻形变 | 关 | 开 / 关 | `jelly_on` |  |
| 果冻形变 | 角色范围 | 自己 | 自己 / 本体和分身 / 所有人 / 其他玩家 | `jelly_scope` |  |
| 果冻形变 | 变形强度 (%) | 50 | 0 至 100 | `jelly_strength` |  |
| 果冻形变 | 弹性持续 (ms) | 300 | 60 至 1200 | `jelly_duration` |  |
| 果冻形变 | 回弹次数 | 2 | 1 至 4 | `jelly_wiggle` |  |

## 从旧插件迁移

1. 先在旧版里禁用要替换的脚本，记下按键和自己调整过的参数。退出客户端，将原脚本和自己改过的文件备份到扫描目录外。
2. 同一个 ID 只保留一份脚本。下表中的旧 ID 已并入新插件，升级后请移出旧脚本，避免两份功能同时运行。客户端会提示重叠，不能替你判断哪些旧功能需要保留。
3. 安装新插件后在「设置 → TeeWeave」刷新，找到新插件并启用。逐项检查权限，安装包不授予任何权限。
4. 在「权限与数据」查看旧版。明确选中并确认后才会导入兼容参数。同 ID 升级时，按键绑定和私人数据各自选择。不同 ID 之间只导入列出的兼容参数，不导入按键、私人数据和权限。
5. 回到「使用与设置」核对各组开关，手动打开需要的子功能。已停用的旧插件不要同时开启。以前在 F1 写的绑定可能仍在原版设置里，确认后再决定是否保留。

| 旧插件 | 旧参数 | 新参数 |
| --- | --- | --- |
| `qm.skin-outline` | `scope` | `edge_scope` |
| `qm.skin-outline` | `width` | `edge_width` |
| `qm.skin-outline` | `color` | `edge_color` |
| `qm.skin-outline` | `alpha` | `edge_alpha` |
| `qm.hue` | `scope` | `tint_scope` |
| `qm.hue` | `speed` | `tint_speed` |
| `qm.hue` | `offset` | `tint_offset` |
| `qm.hue` | `part` | `tint_part` |
| `qm.hue` | `phase` | `tint_phase` |
| `qm.jelly` | `scope` | `jelly_scope` |
| `qm.jelly` | `strength` | `jelly_strength` |
| `qm.jelly` | `duration` | `jelly_duration` |
| `qm.jelly` | `wiggle` | `jelly_wiggle` |

## 停用或移除

在插件页点「禁用」。已发送的消息和已经发生的服务器操作无法撤回。禁用会保留当前版本的授权，要撤销时在「权限与数据」中管理。退出客户端后，移出对应脚本即可卸载，私有存储会保留。

如需打开内置管理页，可在 F1 输入 `tw_settings original`。重新扫描用 `tw_scan`，停用用 `tw_disable qm.appearance`。

参考 Qm 的功能线索 `qm_skin_outline_local;qm_cycle_tee_hue;qm_jelly_tee`。本插件按 TeeWeave 接口独立实现，实际行为以此页为准。

脚本 SHA-256 为 `574918694dcdfc2888153bdafab4e4c1ed70da4fc1210aa03967514353189de2`。
