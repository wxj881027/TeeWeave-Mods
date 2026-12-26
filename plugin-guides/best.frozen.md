# Best 冰层牵引与冻结闪电

用光丝表现与附近冻结格的距离，角色由可移动变为冻结时在冻结点落下闪电。

只绘制光效，不产生拉力。牵引数量和范围决定附近可见的光丝数。闪电可选角色范围和闪光。

世界特效 · 脚本版本 2.0.0 · 配套 Windows 构建 `tw-2927b5e56901c86660022bf2`

[下载独立包](https://github.com/wxj881027/TeeWeave-Mods/releases/download/tw-2927b5e56901c86660022bf2/Best-frozen-2.0.0.zip)

## 安装与启用

1. 如果已装旧版，先禁用它。退出客户端，将原脚本和自己改过的文件备份到扫描目录外。
2. 将压缩包里的 `TeeWeave` 文件夹解压到 `TeeWeave.exe` 所在目录。脚本相对路径应为 `TeeWeave/mods/best.frozen.luau`，保留文件名和扩展名。
3. 打开「设置 → TeeWeave」并刷新。按 Ctrl+F 搜索 `best.frozen` 或「Best 冰层牵引与冻结闪电」。若启用了自定义管理页，可切回「内置管理」。
4. 点「启用」。若弹出授权窗口，阅读每项能力和风险，确认后再启用。可选能力能留空，之后可在「权限与数据」里调整。
5. 打开「使用与设置」，按上面的说明试用。

## 权限

无需额外授权，脚本仍可使用公开游戏数据、绘制和自己的私有存储。

## 可调参数

在「使用与设置」中调整。参数自动保存，「恢复默认参数」会重置这些选项。

| 分组 | 选项 | 默认值 | 可选范围 | 键 | 另需授权 |
| --- | --- | --- | --- | --- | --- |
| 冰层牵引 | 开启冰层牵引 | 开 | 开 / 关 | `ice_on` |  |
| 冰层牵引 | 作用距离 | 184 | 50 至 460 | `ice_range` |  |
| 冰层牵引 | 最多冰丝 | 7 | 1 至 16 | `ice_n` |  |
| 冰层牵引 | 护盾 | 开 | 开 / 关 | `ice_shield` |  |
| 冰层牵引 | 护盾半径 | 30 | 20 至 55 | `ice_radius` |  |
| 冰层牵引 | 线宽 | 2 | 1 至 6 | `ice_width` |  |
| 冰层牵引 | 冰屑 | 3 | 0 至 7 | `ice_chips` |  |
| 冰层牵引 | 不透明度 (%) | 80 | 4 至 100 | `ice_alpha` |  |
| 冰层牵引 | 配色 | 冰蓝 | 薄荷 / 琥珀 / 薰衣草 / 蔷薇 / 冰蓝 / 雪白 | `ice_color` |  |
| 冻结闪电 | 开启冻结闪电 | 开 | 开 / 关 | `strike_on` |  |
| 冻结闪电 | 对象 | 自己 | 自己 / 可见角色 | `strike_scope` |  |
| 冻结闪电 | 高度 | 400 | 100 至 900 | `strike_height` |  |
| 冻结闪电 | 线宽 (%) | 100 | 50 至 200 | `strike_width` |  |
| 冻结闪电 | 分叉数 | 3 | 0 至 8 | `strike_branches` |  |
| 冻结闪电 | 冰霜火花 | 开 | 开 / 关 | `strike_flash` |  |
| 冻结闪电 | 持续毫秒 | 390 | 150 至 1200 | `strike_duration` |  |
| 冻结闪电 | 闪电颜色 | 冰蓝 | 薄荷 / 琥珀 / 薰衣草 / 蔷薇 / 冰蓝 / 雪白 | `strike_color` |  |

## 从旧插件迁移

1. 先在旧版里禁用要替换的脚本，记下按键和自己调整过的参数。退出客户端，将原脚本和自己改过的文件备份到扫描目录外。
2. 同一个 ID 只保留一份脚本。下表中的旧 ID 已并入新插件，升级后请移出旧脚本，避免两份功能同时运行。客户端会提示重叠，不能替你判断哪些旧功能需要保留。
3. 安装新插件后在「设置 → TeeWeave」刷新，找到新插件并启用。逐项检查权限，安装包不授予任何权限。
4. 在「权限与数据」查看旧版。明确选中并确认后才会导入兼容参数。同 ID 升级时，按键绑定和私人数据各自选择。不同 ID 之间只导入列出的兼容参数，不导入按键、私人数据和权限。
5. 回到「使用与设置」核对各组开关，手动打开需要的子功能。已停用的旧插件不要同时开启。以前在 F1 写的绑定可能仍在原版设置里，确认后再决定是否保留。

| 旧插件 | 旧参数 | 新参数 |
| --- | --- | --- |
| `best.freeze-pull` | `range` | `ice_range` |
| `best.freeze-pull` | `n` | `ice_n` |
| `best.freeze-pull` | `shield` | `ice_shield` |
| `best.freeze-pull` | `radius` | `ice_radius` |
| `best.freeze-pull` | `width` | `ice_width` |
| `best.freeze-pull` | `chips` | `ice_chips` |
| `best.freeze-pull` | `alpha` | `ice_alpha` |
| `best.freeze-pull` | `color` | `ice_color` |
| `best.freeze-lightning` | `scope` | `strike_scope` |
| `best.freeze-lightning` | `height` | `strike_height` |
| `best.freeze-lightning` | `width` | `strike_width` |
| `best.freeze-lightning` | `branches` | `strike_branches` |
| `best.freeze-lightning` | `flash` | `strike_flash` |
| `best.freeze-lightning` | `duration` | `strike_duration` |
| `best.freeze-lightning` | `color` | `strike_color` |

## 停用或移除

在插件页点「禁用」。已发送的消息和已经发生的服务器操作无法撤回。禁用会保留当前版本的授权，要撤销时在「权限与数据」中管理。退出客户端后，移出对应脚本即可卸载，私有存储会保留。

如需打开内置管理页，可在 F1 输入 `tw_settings original`。重新扫描用 `tw_scan`，停用用 `tw_disable best.frozen`。

参考 Best 的功能线索 `bc_freeze_pull;bc_freeze_lightning`。本插件按 TeeWeave 接口独立实现，实际行为以此页为准。

脚本 SHA-256 为 `3d93349e9960e9f7cf1e4c5c0b0125dee66c3e9d319b51eaf2b01cae6b35903a`。
