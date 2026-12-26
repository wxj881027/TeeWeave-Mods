# Fog 环境光影

把墙角遮蔽、昼夜调色、贴墙阴影、地形微光和随身灯组合成地图光影。保留聊天和 HUD。

五组效果分别启用，随身灯默认关闭。昼夜按游戏内计时循环，也能固定时刻。读取本机小时需单独授权，未授权时回退到固定时刻。需要减少开销时可关闭墙角遮蔽或降低随身灯精度。

地图 · 脚本版本 2.0.0 · 配套 Windows 构建 `tw-2927b5e56901c86660022bf2`

[下载独立包](https://github.com/wxj881027/TeeWeave-Mods/releases/download/tw-2927b5e56901c86660022bf2/Fog-lighting-2.0.0.zip)

## 安装与启用

1. 如果已装旧版，先禁用它。退出客户端，将原脚本和自己改过的文件备份到扫描目录外。
2. 将压缩包里的 `TeeWeave` 文件夹解压到 `TeeWeave.exe` 所在目录。脚本相对路径应为 `TeeWeave/mods/fog.lighting.luau`，保留文件名和扩展名。
3. 打开「设置 → TeeWeave」并刷新。按 Ctrl+F 搜索 `fog.lighting` 或「Fog 环境光影」。若启用了自定义管理页，可切回「内置管理」。
4. 点「启用」。若弹出授权窗口，阅读每项能力和风险，确认后再启用。可选能力能留空，之后可在「权限与数据」里调整。
5. 打开「使用与设置」，按上面的说明试用。

## 权限

- 按功能 `clock.local`。只读取本机当前小时数（0 至 23），用于按时段调色。

## 可调参数

在「使用与设置」中调整。参数自动保存，「恢复默认参数」会重置这些选项。

| 分组 | 选项 | 默认值 | 可选范围 | 键 | 另需授权 |
| --- | --- | --- | --- | --- | --- |
| 墙角遮蔽 | 开启墙角遮蔽 | 开 | 开 / 关 | `ao_on` |  |
| 墙角遮蔽 | 阴影宽度 | 9 | 2 至 16 | `ao_width` |  |
| 墙角遮蔽 | 暗度 (%) | 42 | 5 至 82 | `ao_strength` |  |
| 墙角遮蔽 | 色调 | 冷灰 | 冷灰 / 暖褐 / 墨黑 | `ao_tint` |  |
| 昼夜调色 | 开启昼夜调色 | 开 | 开 / 关 | `sun_on` |  |
| 昼夜调色 | 时间来源 | 模拟循环 | 模拟循环 / 固定时间 / 本机时间 | `sun_drive` |  |
| 昼夜调色 | 初始或固定时刻 | 17 | 0 至 23 | `sun_hour` |  |
| 昼夜调色 | 模拟一天 (秒) | 480 | 30 至 4200 | `sun_period` |  |
| 昼夜调色 | 调色强度 (%) | 86 | 0 至 160 | `sun_amount` |  |
| 昼夜调色 | 晨昏暖色 | 开 | 开 / 关 | `sun_glow` |  |
| 贴墙阴影 | 开启贴墙阴影 | 开 | 开 / 关 | `shadow_on` |  |
| 贴墙阴影 | 角色范围 | 自己 | 自己 / 本体和分身 / 所有人 / 其他玩家 | `shadow_scope` |  |
| 贴墙阴影 | 投影距离 | 86 | 24 至 200 | `shadow_reach` |  |
| 贴墙阴影 | 阴影颜色 | 墨黑 | 墨黑 / 靛蓝 / 深棕 | `shadow_tone` |  |
| 贴墙阴影 | 不透明度 (%) | 60 | 5 至 100 | `shadow_alpha` |  |
| 贴墙阴影 | 投影表面 | 地面和墙 | 地面 / 地面和墙 / 加天花板 | `shadow_walls` |  |
| 冰面与死亡格微光 | 开启冰面与死亡格微光 | 开 | 开 / 关 | `mist_on` |  |
| 冰面与死亡格微光 | 地形 | 两种 | 两种 / 仅冰面 / 仅死亡格 | `mist_type` |  |
| 冰面与死亡格微光 | 最多地块 | 76 | 4 至 180 | `mist_count` |  |
| 冰面与死亡格微光 | 上升高度 | 33 | 8 至 90 | `mist_height` |  |
| 冰面与死亡格微光 | 漂浮速度 (%) | 100 | 10 至 220 | `mist_rate` |  |
| 冰面与死亡格微光 | 不透明度 (%) | 80 | 4 至 100 | `mist_alpha` |  |
| 随身灯 | 开启随身灯 | 关 | 开 / 关 | `lamp_on` |  |
| 随身灯 | 照亮半径 | 218 | 80 至 650 | `lamp_radius` |  |
| 随身灯 | 过渡宽度 | 110 | 20 至 380 | `lamp_fade` |  |
| 随身灯 | 外围暗度 (%) | 67 | 5 至 90 | `lamp_shade` |  |
| 随身灯 | 夜色 | 靛蓝 | 靛蓝 / 深黑 / 墨绿 / 褐暖 | `lamp_tone` |  |
| 随身灯 | 光心 | 跟随角色 | 跟随角色 / 向瞄准方向 | `lamp_focus` |  |
| 随身灯 | 过渡精度 | 中 | 低 / 中 / 高 | `lamp_quality` |  |

## 从旧插件迁移

1. 先在旧版里禁用要替换的脚本，记下按键和自己调整过的参数。退出客户端，将原脚本和自己改过的文件备份到扫描目录外。
2. 同一个 ID 只保留一份脚本。下表中的旧 ID 已并入新插件，升级后请移出旧脚本，避免两份功能同时运行。客户端会提示重叠，不能替你判断哪些旧功能需要保留。
3. 安装新插件后在「设置 → TeeWeave」刷新，找到新插件并启用。逐项检查权限，安装包不授予任何权限。
4. 在「权限与数据」查看旧版。明确选中并确认后才会导入兼容参数。同 ID 升级时，按键绑定和私人数据各自选择。不同 ID 之间只导入列出的兼容参数，不导入按键、私人数据和权限。
5. 回到「使用与设置」核对各组开关，手动打开需要的子功能。已停用的旧插件不要同时开启。以前在 F1 写的绑定可能仍在原版设置里，确认后再决定是否保留。

| 旧插件 | 旧参数 | 新参数 |
| --- | --- | --- |
| `fog.ao` | `width` | `ao_width` |
| `fog.ao` | `strength` | `ao_strength` |
| `fog.ao` | `tint` | `ao_tint` |
| `fog.daylight` | `drive` | `sun_drive` |
| `fog.daylight` | `hour` | `sun_hour` |
| `fog.daylight` | `period` | `sun_period` |
| `fog.daylight` | `amount` | `sun_amount` |
| `fog.daylight` | `glow` | `sun_glow` |
| `fog.wall-shadow` | `scope` | `shadow_scope` |
| `fog.wall-shadow` | `reach` | `shadow_reach` |
| `fog.wall-shadow` | `tone` | `shadow_tone` |
| `fog.wall-shadow` | `alpha` | `shadow_alpha` |
| `fog.wall-shadow` | `walls` | `shadow_walls` |
| `fog.shimmer` | `type` | `mist_type` |
| `fog.shimmer` | `count` | `mist_count` |
| `fog.shimmer` | `height` | `mist_height` |
| `fog.shimmer` | `rate` | `mist_rate` |
| `fog.shimmer` | `alpha` | `mist_alpha` |
| `fog.lantern` | `radius` | `lamp_radius` |
| `fog.lantern` | `fade` | `lamp_fade` |
| `fog.lantern` | `shade` | `lamp_shade` |
| `fog.lantern` | `tone` | `lamp_tone` |
| `fog.lantern` | `focus` | `lamp_focus` |
| `fog.lantern` | `quality` | `lamp_quality` |

## 停用或移除

在插件页点「禁用」。已发送的消息和已经发生的服务器操作无法撤回。禁用会保留当前版本的授权，要撤销时在「权限与数据」中管理。退出客户端后，移出对应脚本即可卸载，私有存储会保留。

如需打开内置管理页，可在 F1 输入 `tw_settings original`。重新扫描用 `tw_scan`，停用用 `tw_disable fog.lighting`。

参考 Fog 的功能线索 `fog_ao;fog_daycycle;fog_wall_shadows;fog_freeze_shimmer;fog_flashlight`。本插件按 TeeWeave 接口独立实现，实际行为以此页为准。

脚本 SHA-256 为 `8efb2bee95e69e503b93e3cc9636b0c1487dfe36dfac9487c768e0f22c5e82a6`。
