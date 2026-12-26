# Just 冻结轨迹和失误热区

入水时保留之前的移动路径、起跳位置和出钩线。把反复冻结或死亡的位置叠加成热区。

两种视图独立开关。路径遇传送或切换角色时断开，热区可选择记录冻结、死亡或两者。只在当前会话保留，换图后清空。

几何辅助 · 脚本版本 2.0.0 · 配套 Windows 构建 `tw-2927b5e56901c86660022bf2`

[下载独立包](https://github.com/wxj881027/TeeWeave-Mods/releases/download/tw-2927b5e56901c86660022bf2/Just-mistakes-2.0.0.zip)

## 安装与启用

1. 如果已装旧版，先禁用它。退出客户端，将原脚本和自己改过的文件备份到扫描目录外。
2. 将压缩包里的 `TeeWeave` 文件夹解压到 `TeeWeave.exe` 所在目录。脚本相对路径应为 `TeeWeave/mods/just.mistakes.luau`，保留文件名和扩展名。
3. 打开「设置 → TeeWeave」并刷新。按 Ctrl+F 搜索 `just.mistakes` 或「Just 冻结轨迹和失误热区」。若启用了自定义管理页，可切回「内置管理」。
4. 点「启用」。若弹出授权窗口，阅读每项能力和风险，确认后再启用。可选能力能留空，之后可在「权限与数据」里调整。
5. 打开「使用与设置」，按上面的说明试用。

## 权限

无需额外授权，脚本仍可使用公开游戏数据、绘制和自己的私有存储。

## 可调参数

在「使用与设置」中调整。参数自动保存，「恢复默认参数」会重置这些选项。

| 分组 | 选项 | 默认值 | 可选范围 | 键 | 另需授权 |
| --- | --- | --- | --- | --- | --- |
| 冻结前的轨迹 | 开启冻结前的轨迹 | 开 | 开 / 关 | `path_on` |  |
| 冻结前的轨迹 | 回看时间 (毫秒) | 1500 | 300 至 4000 | `path_past` |  |
| 冻结前的轨迹 | 残留时间 (毫秒) | 2600 | 500 至 10000 | `path_live` |  |
| 冻结前的轨迹 | 路径宽度 | 3 | 1 至 8 | `path_width` |  |
| 冻结前的轨迹 | 起跳标记 | 开 | 开 / 关 | `path_jump` |  |
| 冻结前的轨迹 | 出钩线 | 最后一次 | 最后一次 / 全程采样 / 关 | `path_hook` |  |
| 冻结前的轨迹 | 配色 | 薄荷 | 薄荷 / 琥珀 / 薰衣草 / 蔷薇 / 冰蓝 / 雪白 | `path_color` |  |
| 失误热区 | 开启失误热区 | 开 | 开 / 关 | `heat_on` |  |
| 失误热区 | 记录条件 | 冻结和死亡 | 冻结和死亡 / 只冻结 / 只死亡 | `heat_events` |  |
| 失误热区 | 扩散半径 (格) | 1 | 0 至 3 | `heat_radius` |  |
| 失误热区 | 最深色次数 | 5 | 1 至 20 | `heat_saturation` |  |
| 失误热区 | 最大不透明度 (%) | 63 | 10 至 100 | `heat_alpha` |  |
| 失误热区 | 半衰期 (秒，0 为不衰减) | 0 | 0 至 900 | `heat_decay` |  |
| 失误热区 | 形状 | 格子 | 格子 / 圆环 | `heat_style` |  |

## 从旧插件迁移

1. 先在旧版里禁用要替换的脚本，记下按键和自己调整过的参数。退出客户端，将原脚本和自己改过的文件备份到扫描目录外。
2. 同一个 ID 只保留一份脚本。下表中的旧 ID 已并入新插件，升级后请移出旧脚本，避免两份功能同时运行。客户端会提示重叠，不能替你判断哪些旧功能需要保留。
3. 安装新插件后在「设置 → TeeWeave」刷新，找到新插件并启用。逐项检查权限，安装包不授予任何权限。
4. 在「权限与数据」查看旧版。明确选中并确认后才会导入兼容参数。同 ID 升级时，按键绑定和私人数据各自选择。不同 ID 之间只导入列出的兼容参数，不导入按键、私人数据和权限。
5. 回到「使用与设置」核对各组开关，手动打开需要的子功能。已停用的旧插件不要同时开启。以前在 F1 写的绑定可能仍在原版设置里，确认后再决定是否保留。

| 旧插件 | 旧参数 | 新参数 |
| --- | --- | --- |
| `just.freeze-path` | `past` | `path_past` |
| `just.freeze-path` | `live` | `path_live` |
| `just.freeze-path` | `width` | `path_width` |
| `just.freeze-path` | `jump` | `path_jump` |
| `just.freeze-path` | `hook` | `path_hook` |
| `just.freeze-path` | `color` | `path_color` |
| `just.heatmap` | `events` | `heat_events` |
| `just.heatmap` | `radius` | `heat_radius` |
| `just.heatmap` | `saturation` | `heat_saturation` |
| `just.heatmap` | `alpha` | `heat_alpha` |
| `just.heatmap` | `decay` | `heat_decay` |
| `just.heatmap` | `style` | `heat_style` |

## 停用或移除

在插件页点「禁用」。已发送的消息和已经发生的服务器操作无法撤回。禁用会保留当前版本的授权，要撤销时在「权限与数据」中管理。退出客户端后，移出对应脚本即可卸载，私有存储会保留。

如需打开内置管理页，可在 F1 输入 `tw_settings original`。重新扫描用 `tw_scan`，停用用 `tw_disable just.mistakes`。

参考 Just 的功能线索 `jc_freeze_trajectory;jc_freeze_heatmap`。本插件按 TeeWeave 接口独立实现，实际行为以此页为准。

脚本 SHA-256 为 `29ab1584e9f11b7488916f9cce8c92c735d874e73b4207233560dafef8741b38`。
