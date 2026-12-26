# Exora 传送、检查点和重生特效

传送入口、出口、检查点和重生位置出现多层光环。死亡时可选灵魂、爱心、像素或闪电。

四个场景分别开关。传送按连续位置和传送格估算，只在入口与出口匹配时绘制。检查点可选计时格或服务器传送检查点，快照之间跨过整格可能漏判。

世界特效 · 脚本版本 2.0.0 · 配套 Windows 构建 `tw-2927b5e56901c86660022bf2`

[下载独立包](https://github.com/wxj881027/TeeWeave-Mods/releases/download/tw-2927b5e56901c86660022bf2/Exora-arrivals-2.0.0.zip)

## 安装与启用

1. 如果已装旧版，先禁用它。退出客户端，将原脚本和自己改过的文件备份到扫描目录外。
2. 将压缩包里的 `TeeWeave` 文件夹解压到 `TeeWeave.exe` 所在目录。脚本相对路径应为 `TeeWeave/mods/exora.arrivals.luau`，保留文件名和扩展名。
3. 打开「设置 → TeeWeave」并刷新。按 Ctrl+F 搜索 `exora.arrivals` 或「Exora 传送、检查点和重生特效」。若启用了自定义管理页，可切回「内置管理」。
4. 点「启用」。若弹出授权窗口，阅读每项能力和风险，确认后再启用。可选能力能留空，之后可在「权限与数据」里调整。
5. 打开「使用与设置」，按上面的说明试用。

## 权限

无需额外授权，脚本仍可使用公开游戏数据、绘制和自己的私有存储。

## 可调参数

在「使用与设置」中调整。参数自动保存，「恢复默认参数」会重置这些选项。

| 分组 | 选项 | 默认值 | 可选范围 | 键 | 另需授权 |
| --- | --- | --- | --- | --- | --- |
| 传送光环 | 开启传送光环 | 开 | 开 / 关 | `portal_on` |  |
| 传送光环 | 生效角色 | 当前控制 | 当前控制 / 本体和分身 | `portal_duo` |  |
| 传送光环 | 位置 | 两端 | 两端 / 仅入口 / 仅出口 | `portal_ends` |  |
| 传送光环 | 最短跃迁距离 | 84 | 40 至 480 | `portal_min` |  |
| 传送光环 | 持续 (ms) | 540 | 100 至 2400 | `portal_life` |  |
| 传送光环 | 半径 | 47 | 12 至 128 | `portal_radius` |  |
| 传送光环 | 光环层数 | 2 | 1 至 4 | `portal_layers` |  |
| 传送光环 | 闪光束 | 10 | 0 至 24 | `portal_rays` |  |
| 传送光环 | 配色 | 薄荷 | 薄荷 / 琥珀 / 薰衣草 / 蔷薇 / 冰蓝 / 雪白 | `portal_color` |  |
| 传送光环 | 色彩变化 | 固定 | 固定 / 随时间 | `portal_rainbow` |  |
| 传送光环 | 不透明度 (%) | 80 | 4 至 100 | `portal_alpha` |  |
| 检查点闪光 | 开启检查点闪光 | 开 | 开 / 关 | `check_on` |  |
| 检查点闪光 | 生效角色 | 当前控制 | 当前控制 / 本体和分身 | `check_duo` |  |
| 检查点闪光 | 触发条件 | 计时格 | 计时格 / 传送检查点 / 两者 | `check_kind` |  |
| 检查点闪光 | 持续 (ms) | 540 | 100 至 2400 | `check_life` |  |
| 检查点闪光 | 半径 | 47 | 12 至 128 | `check_radius` |  |
| 检查点闪光 | 光环层数 | 2 | 1 至 4 | `check_layers` |  |
| 检查点闪光 | 闪光束 | 10 | 0 至 24 | `check_rays` |  |
| 检查点闪光 | 配色 | 薄荷 | 薄荷 / 琥珀 / 薰衣草 / 蔷薇 / 冰蓝 / 雪白 | `check_color` |  |
| 检查点闪光 | 色彩变化 | 固定 | 固定 / 随时间 | `check_rainbow` |  |
| 检查点闪光 | 不透明度 (%) | 80 | 4 至 100 | `check_alpha` |  |
| 重生光环 | 开启重生光环 | 开 | 开 / 关 | `spawn_on` |  |
| 重生光环 | 角色范围 | 自己 | 自己 / 本体和分身 / 所有人 / 其他玩家 | `spawn_scope` |  |
| 重生光环 | 持续 (ms) | 540 | 100 至 2400 | `spawn_life` |  |
| 重生光环 | 半径 | 47 | 12 至 128 | `spawn_radius` |  |
| 重生光环 | 光环层数 | 2 | 1 至 4 | `spawn_layers` |  |
| 重生光环 | 闪光束 | 10 | 0 至 24 | `spawn_rays` |  |
| 重生光环 | 配色 | 薄荷 | 薄荷 / 琥珀 / 薰衣草 / 蔷薇 / 冰蓝 / 雪白 | `spawn_color` |  |
| 重生光环 | 色彩变化 | 固定 | 固定 / 随时间 | `spawn_rainbow` |  |
| 重生光环 | 不透明度 (%) | 80 | 4 至 100 | `spawn_alpha` |  |
| 死亡动画 | 开启死亡动画 | 开 | 开 / 关 | `death_on` |  |
| 死亡动画 | 角色范围 | 自己 | 自己 / 本体和分身 / 所有人 / 其他玩家 | `death_scope` |  |
| 死亡动画 | 外观 | 灵魂 | 灵魂 / 爱心 / 像素 / 闪电 | `death_style` |  |
| 死亡动画 | 持续时间 (ms) | 1000 | 230 至 2800 | `death_life` |  |
| 死亡动画 | 扩散距离 | 68 | 12 至 140 | `death_range` |  |
| 死亡动画 | 数量 | 14 | 3 至 36 | `death_count` |  |
| 死亡动画 | 配色 | 薄荷 | 薄荷 / 琥珀 / 薰衣草 / 蔷薇 / 冰蓝 / 雪白 | `death_color` |  |
| 死亡动画 | 不透明度 (%) | 80 | 4 至 100 | `death_alpha` |  |

## 从旧插件迁移

1. 先在旧版里禁用要替换的脚本，记下按键和自己调整过的参数。退出客户端，将原脚本和自己改过的文件备份到扫描目录外。
2. 同一个 ID 只保留一份脚本。下表中的旧 ID 已并入新插件，升级后请移出旧脚本，避免两份功能同时运行。客户端会提示重叠，不能替你判断哪些旧功能需要保留。
3. 安装新插件后在「设置 → TeeWeave」刷新，找到新插件并启用。逐项检查权限，安装包不授予任何权限。
4. 在「权限与数据」查看旧版。明确选中并确认后才会导入兼容参数。同 ID 升级时，按键绑定和私人数据各自选择。不同 ID 之间只导入列出的兼容参数，不导入按键、私人数据和权限。
5. 回到「使用与设置」核对各组开关，手动打开需要的子功能。已停用的旧插件不要同时开启。以前在 F1 写的绑定可能仍在原版设置里，确认后再决定是否保留。

| 旧插件 | 旧参数 | 新参数 |
| --- | --- | --- |
| `exora.teleport` | `duo` | `portal_duo` |
| `exora.teleport` | `ends` | `portal_ends` |
| `exora.teleport` | `min` | `portal_min` |
| `exora.teleport` | `life` | `portal_life` |
| `exora.teleport` | `radius` | `portal_radius` |
| `exora.teleport` | `layers` | `portal_layers` |
| `exora.teleport` | `rays` | `portal_rays` |
| `exora.teleport` | `color` | `portal_color` |
| `exora.teleport` | `rainbow` | `portal_rainbow` |
| `exora.teleport` | `alpha` | `portal_alpha` |
| `exora.checkpoint` | `duo` | `check_duo` |
| `exora.checkpoint` | `kind` | `check_kind` |
| `exora.checkpoint` | `life` | `check_life` |
| `exora.checkpoint` | `radius` | `check_radius` |
| `exora.checkpoint` | `layers` | `check_layers` |
| `exora.checkpoint` | `rays` | `check_rays` |
| `exora.checkpoint` | `color` | `check_color` |
| `exora.checkpoint` | `rainbow` | `check_rainbow` |
| `exora.checkpoint` | `alpha` | `check_alpha` |
| `exora.spawn` | `scope` | `spawn_scope` |
| `exora.spawn` | `life` | `spawn_life` |
| `exora.spawn` | `radius` | `spawn_radius` |
| `exora.spawn` | `layers` | `spawn_layers` |
| `exora.spawn` | `rays` | `spawn_rays` |
| `exora.spawn` | `color` | `spawn_color` |
| `exora.spawn` | `rainbow` | `spawn_rainbow` |
| `exora.spawn` | `alpha` | `spawn_alpha` |
| `exora.departure` | `scope` | `death_scope` |
| `exora.departure` | `style` | `death_style` |
| `exora.departure` | `life` | `death_life` |
| `exora.departure` | `range` | `death_range` |
| `exora.departure` | `count` | `death_count` |
| `exora.departure` | `color` | `death_color` |
| `exora.departure` | `alpha` | `death_alpha` |

## 停用或移除

在插件页点「禁用」。已发送的消息和已经发生的服务器操作无法撤回。禁用会保留当前版本的授权，要撤销时在「权限与数据」中管理。退出客户端后，移出对应脚本即可卸载，私有存储会保留。

如需打开内置管理页，可在 F1 输入 `tw_settings original`。重新扫描用 `tw_scan`，停用用 `tw_disable exora.arrivals`。

参考 Exora 的功能线索 `xc_teleport_fx;xc_checkpoint_fx;xc_spawn_fx;xc_death_fx`。本插件按 TeeWeave 接口独立实现，实际行为以此页为准。

脚本 SHA-256 为 `9a3267d88f65b408ac8fc5dd8d0470ae511a9b8855f915ab178082ab4aca6f2a`。
