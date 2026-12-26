# Fog 角色事件粒子

冻结时长出冰棱，解冻时滴水。钩索命中产生火花，死亡时扬起余烬，终点或生日事件落下纸花。

按场景分别设置数量、颜色和透明度。钩子命中可单独关闭闪光，纸花可以排除生日事件。多人同屏时可限制角色范围。

世界特效 · 脚本版本 2.0.0 · 配套 Windows 构建 `tw-2927b5e56901c86660022bf2`

[下载独立包](https://github.com/wxj881027/TeeWeave-Mods/releases/download/tw-2927b5e56901c86660022bf2/Fog-particles-2.0.0.zip)

## 安装与启用

1. 如果已装旧版，先禁用它。退出客户端，将原脚本和自己改过的文件备份到扫描目录外。
2. 将压缩包里的 `TeeWeave` 文件夹解压到 `TeeWeave.exe` 所在目录。脚本相对路径应为 `TeeWeave/mods/fog.particles.luau`，保留文件名和扩展名。
3. 打开「设置 → TeeWeave」并刷新。按 Ctrl+F 搜索 `fog.particles` 或「Fog 角色事件粒子」。若启用了自定义管理页，可切回「内置管理」。
4. 点「启用」。若弹出授权窗口，阅读每项能力和风险，确认后再启用。可选能力能留空，之后可在「权限与数据」里调整。
5. 打开「使用与设置」，按上面的说明试用。

## 权限

无需额外授权，脚本仍可使用公开游戏数据、绘制和自己的私有存储。

## 可调参数

在「使用与设置」中调整。参数自动保存，「恢复默认参数」会重置这些选项。

| 分组 | 选项 | 默认值 | 可选范围 | 键 | 另需授权 |
| --- | --- | --- | --- | --- | --- |
| 冰棱和水滴 | 开启冰棱和水滴 | 开 | 开 / 关 | `frost_on` |  |
| 冰棱和水滴 | 角色范围 | 自己 | 自己 / 本体和分身 / 所有人 / 其他玩家 | `frost_scope` |  |
| 冰棱和水滴 | 冰棱数 | 11 | 4 至 21 | `frost_shards` |  |
| 冰棱和水滴 | 融水数量 | 10 | 0 至 24 | `frost_drops` |  |
| 冰棱和水滴 | 冰棱长度 | 9 | 3 至 20 | `frost_length` |  |
| 冰棱和水滴 | 不透明度 (%) | 80 | 4 至 100 | `frost_alpha` |  |
| 冰棱和水滴 | 配色 | 冰蓝 | 薄荷 / 琥珀 / 薰衣草 / 蔷薇 / 冰蓝 / 雪白 | `frost_color` |  |
| 钩子火花 | 开启钩子火花 | 开 | 开 / 关 | `spark_on` |  |
| 钩子火花 | 角色范围 | 自己 | 自己 / 本体和分身 / 所有人 / 其他玩家 | `spark_scope` |  |
| 钩子火花 | 火花数量 | 16 | 0 至 42 | `spark_count` |  |
| 钩子火花 | 命中闪光 | 开 | 开 / 关 | `spark_flash` |  |
| 钩子火花 | 初速度 | 155 | 30 至 400 | `spark_power` |  |
| 钩子火花 | 不透明度 (%) | 80 | 4 至 100 | `spark_alpha` |  |
| 钩子火花 | 配色 | 薄荷 | 薄荷 / 琥珀 / 薰衣草 / 蔷薇 / 冰蓝 / 雪白 | `spark_color` |  |
| 死亡余烬 | 开启死亡余烬 | 开 | 开 / 关 | `ash_on` |  |
| 死亡余烬 | 事件范围 | 所有人 | 自己 / 所有人 | `ash_scope` |  |
| 死亡余烬 | 每次碎屑数 | 32 | 4 至 84 | `ash_count` |  |
| 死亡余烬 | 横向风力 | 18 | -80 至 80 | `ash_wind` |  |
| 死亡余烬 | 火星 | 开 | 开 / 关 | `ash_ember` |  |
| 死亡余烬 | 不透明度 (%) | 80 | 4 至 100 | `ash_alpha` |  |
| 死亡余烬 | 配色 | 薄荷 | 薄荷 / 琥珀 / 薰衣草 / 蔷薇 / 冰蓝 / 雪白 | `ash_color` |  |
| 终点纸花 | 开启终点纸花 | 开 | 开 / 关 | `party_on` |  |
| 终点纸花 | 纸片数量 | 52 | 6 至 100 | `party_count` |  |
| 终点纸花 | 抛射速度 | 220 | 80 至 400 | `party_speed` |  |
| 终点纸花 | 包含生日 | 开 | 开 / 关 | `party_party` |  |
| 终点纸花 | 颜色 | 灰白 | 灰白 / 彩色 / 单色 | `party_style` |  |
| 终点纸花 | 不透明度 (%) | 80 | 4 至 100 | `party_alpha` |  |
| 终点纸花 | 配色 | 薄荷 | 薄荷 / 琥珀 / 薰衣草 / 蔷薇 / 冰蓝 / 雪白 | `party_color` |  |

## 从旧插件迁移

1. 先在旧版里禁用要替换的脚本，记下按键和自己调整过的参数。退出客户端，将原脚本和自己改过的文件备份到扫描目录外。
2. 同一个 ID 只保留一份脚本。下表中的旧 ID 已并入新插件，升级后请移出旧脚本，避免两份功能同时运行。客户端会提示重叠，不能替你判断哪些旧功能需要保留。
3. 安装新插件后在「设置 → TeeWeave」刷新，找到新插件并启用。逐项检查权限，安装包不授予任何权限。
4. 在「权限与数据」查看旧版。明确选中并确认后才会导入兼容参数。同 ID 升级时，按键绑定和私人数据各自选择。不同 ID 之间只导入列出的兼容参数，不导入按键、私人数据和权限。
5. 回到「使用与设置」核对各组开关，手动打开需要的子功能。已停用的旧插件不要同时开启。以前在 F1 写的绑定可能仍在原版设置里，确认后再决定是否保留。

| 旧插件 | 旧参数 | 新参数 |
| --- | --- | --- |
| `fog.frost` | `scope` | `frost_scope` |
| `fog.frost` | `shards` | `frost_shards` |
| `fog.frost` | `drops` | `frost_drops` |
| `fog.frost` | `length` | `frost_length` |
| `fog.frost` | `alpha` | `frost_alpha` |
| `fog.frost` | `color` | `frost_color` |
| `fog.sparks` | `scope` | `spark_scope` |
| `fog.sparks` | `count` | `spark_count` |
| `fog.sparks` | `flash` | `spark_flash` |
| `fog.sparks` | `power` | `spark_power` |
| `fog.sparks` | `alpha` | `spark_alpha` |
| `fog.sparks` | `color` | `spark_color` |
| `fog.ash` | `scope` | `ash_scope` |
| `fog.ash` | `count` | `ash_count` |
| `fog.ash` | `wind` | `ash_wind` |
| `fog.ash` | `ember` | `ash_ember` |
| `fog.ash` | `alpha` | `ash_alpha` |
| `fog.ash` | `color` | `ash_color` |
| `fog.finish` | `count` | `party_count` |
| `fog.finish` | `speed` | `party_speed` |
| `fog.finish` | `party` | `party_party` |
| `fog.finish` | `style` | `party_style` |
| `fog.finish` | `alpha` | `party_alpha` |
| `fog.finish` | `color` | `party_color` |

## 停用或移除

在插件页点「禁用」。已发送的消息和已经发生的服务器操作无法撤回。禁用会保留当前版本的授权，要撤销时在「权限与数据」中管理。退出客户端后，移出对应脚本即可卸载，私有存储会保留。

如需打开内置管理页，可在 F1 输入 `tw_settings original`。重新扫描用 `tw_scan`，停用用 `tw_disable fog.particles`。

参考 Fog 的功能线索 `fog_fun_frost;fog_fun_hook_sparks;fog_fun_death_ash;fog_fun_finish`。本插件按 TeeWeave 接口独立实现，实际行为以此页为准。

脚本 SHA-256 为 `ccb3330ea5063b42339a4cf676beeb759cb9d2555b0a14b7e4f4471ae2f88113`。
