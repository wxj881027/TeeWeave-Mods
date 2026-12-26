# Exora 披风与围巾

用同一套布料模拟绘制披风和围巾。两件饰品分别响应角色转向、跳跃、钩索和风力。

默认显示披风，可单独开启围巾。两件饰品各可调整作用范围、剪裁、材质和风力，每件最多模拟 12 个角色。换图、传送或长时间离屏后重新展开。

外观 · 脚本版本 2.0.0 · 配套 Windows 构建 `tw-2927b5e56901c86660022bf2`

[下载独立包](https://github.com/wxj881027/TeeWeave-Mods/releases/download/tw-2927b5e56901c86660022bf2/Exora-cloth-2.0.0.zip)

## 安装与启用

1. 如果已装旧版，先禁用它。退出客户端，将原脚本和自己改过的文件备份到扫描目录外。
2. 将压缩包里的 `TeeWeave` 文件夹解压到 `TeeWeave.exe` 所在目录。脚本相对路径应为 `TeeWeave/mods/exora.cloth.luau`，保留文件名和扩展名。
3. 打开「设置 → TeeWeave」并刷新。按 Ctrl+F 搜索 `exora.cloth` 或「Exora 披风与围巾」。若启用了自定义管理页，可切回「内置管理」。
4. 点「启用」。若弹出授权窗口，阅读每项能力和风险，确认后再启用。可选能力能留空，之后可在「权限与数据」里调整。
5. 打开「使用与设置」，按上面的说明试用。

## 权限

无需额外授权，脚本仍可使用公开游戏数据、绘制和自己的私有存储。

## 可调参数

在「使用与设置」中调整。参数自动保存，「恢复默认参数」会重置这些选项。

| 分组 | 选项 | 默认值 | 可选范围 | 键 | 另需授权 |
| --- | --- | --- | --- | --- | --- |
| 披风 | 开启披风 | 开 | 开 / 关 | `cape_on` |  |
| 披风 | 剪裁 | 经典 | 经典 / 尖角 / 破边 / 王室毛领 | `cape_shape` |  |
| 披风 | 图案 | 渐变 | 纯色 / 横条 / 渐变 | `cape_pattern` |  |
| 披风 | 材质 | 布料 | 能量 / 霓虹 / 布料 | `cape_look` |  |
| 披风 | 边饰 | 滚边 | 无 / 滚边 / 绒毛 | `cape_trim` |  |
| 披风 | 内衬 | 深色 | 深色 / 薄荷 / 琥珀 / 薰衣草 / 蔷薇 / 冰蓝 / 雪白 | `cape_inner` |  |
| 披风 | 角色范围 | 自己 | 自己 / 本体和分身 / 所有人 / 其他玩家 | `cape_scope` |  |
| 披风 | 颜色来源 | 配色 | 配色 / 彩虹 / 皮肤 | `cape_dye` |  |
| 披风 | 主色 | 蔷薇 | 薄荷 / 琥珀 / 薰衣草 / 蔷薇 / 冰蓝 / 雪白 | `cape_color` |  |
| 披风 | 滚边色 | 雪白 | 薄荷 / 琥珀 / 薰衣草 / 蔷薇 / 冰蓝 / 雪白 | `cape_edge` |  |
| 披风 | 长度 (%) | 100 | 40 至 200 | `cape_length` |  |
| 披风 | 宽度 (%) | 100 | 50 至 180 | `cape_width` |  |
| 披风 | 风力 (%) | 94 | 0 至 200 | `cape_wind` |  |
| 披风 | 速度和钩索响应 (%) | 85 | 0 至 200 | `cape_react` |  |
| 披风 | 流光 | 开 | 开 / 关 | `cape_wave` |  |
| 披风 | 高速火星 | 开 | 开 / 关 | `cape_sparks` |  |
| 披风 | 不透明度 (%) | 80 | 4 至 100 | `cape_alpha` |  |
| 围巾 | 开启围巾 | 关 | 开 / 关 | `wrap_on` |  |
| 围巾 | 围巾尾数 | 双尾 | 单尾 / 双尾 | `wrap_tails` |  |
| 围巾 | 针织条纹 | 开 | 关 / 开 | `wrap_pattern` |  |
| 围巾 | 材质 | 针织 | 能量 / 霓虹 / 针织 | `wrap_look` |  |
| 围巾 | 边饰 | 无 | 无 / 滚边 | `wrap_trim` |  |
| 围巾 | 流苏 | 开 | 开 / 关 | `wrap_fringe` |  |
| 围巾 | 角色范围 | 自己 | 自己 / 本体和分身 / 所有人 / 其他玩家 | `wrap_scope` |  |
| 围巾 | 颜色来源 | 配色 | 配色 / 彩虹 / 皮肤 | `wrap_dye` |  |
| 围巾 | 主色 | 蔷薇 | 薄荷 / 琥珀 / 薰衣草 / 蔷薇 / 冰蓝 / 雪白 | `wrap_color` |  |
| 围巾 | 滚边色 | 雪白 | 薄荷 / 琥珀 / 薰衣草 / 蔷薇 / 冰蓝 / 雪白 | `wrap_edge` |  |
| 围巾 | 长度 (%) | 100 | 40 至 200 | `wrap_length` |  |
| 围巾 | 宽度 (%) | 100 | 50 至 180 | `wrap_width` |  |
| 围巾 | 风力 (%) | 94 | 0 至 200 | `wrap_wind` |  |
| 围巾 | 速度和钩索响应 (%) | 85 | 0 至 200 | `wrap_react` |  |
| 围巾 | 流光 | 开 | 开 / 关 | `wrap_wave` |  |
| 围巾 | 高速火星 | 开 | 开 / 关 | `wrap_sparks` |  |
| 围巾 | 不透明度 (%) | 80 | 4 至 100 | `wrap_alpha` |  |

## 从旧插件迁移

1. 先在旧版里禁用要替换的脚本，记下按键和自己调整过的参数。退出客户端，将原脚本和自己改过的文件备份到扫描目录外。
2. 同一个 ID 只保留一份脚本。下表中的旧 ID 已并入新插件，升级后请移出旧脚本，避免两份功能同时运行。客户端会提示重叠，不能替你判断哪些旧功能需要保留。
3. 安装新插件后在「设置 → TeeWeave」刷新，找到新插件并启用。逐项检查权限，安装包不授予任何权限。
4. 在「权限与数据」查看旧版。明确选中并确认后才会导入兼容参数。同 ID 升级时，按键绑定和私人数据各自选择。不同 ID 之间只导入列出的兼容参数，不导入按键、私人数据和权限。
5. 回到「使用与设置」核对各组开关，手动打开需要的子功能。已停用的旧插件不要同时开启。以前在 F1 写的绑定可能仍在原版设置里，确认后再决定是否保留。

| 旧插件 | 旧参数 | 新参数 |
| --- | --- | --- |
| `exora.cape` | `shape` | `cape_shape` |
| `exora.cape` | `pattern` | `cape_pattern` |
| `exora.cape` | `look` | `cape_look` |
| `exora.cape` | `trim` | `cape_trim` |
| `exora.cape` | `inner` | `cape_inner` |
| `exora.cape` | `scope` | `cape_scope` |
| `exora.cape` | `dye` | `cape_dye` |
| `exora.cape` | `color` | `cape_color` |
| `exora.cape` | `edge` | `cape_edge` |
| `exora.cape` | `length` | `cape_length` |
| `exora.cape` | `width` | `cape_width` |
| `exora.cape` | `wind` | `cape_wind` |
| `exora.cape` | `react` | `cape_react` |
| `exora.cape` | `wave` | `cape_wave` |
| `exora.cape` | `sparks` | `cape_sparks` |
| `exora.cape` | `alpha` | `cape_alpha` |
| `exora.scarf` | `tails` | `wrap_tails` |
| `exora.scarf` | `pattern` | `wrap_pattern` |
| `exora.scarf` | `look` | `wrap_look` |
| `exora.scarf` | `trim` | `wrap_trim` |
| `exora.scarf` | `fringe` | `wrap_fringe` |
| `exora.scarf` | `scope` | `wrap_scope` |
| `exora.scarf` | `dye` | `wrap_dye` |
| `exora.scarf` | `color` | `wrap_color` |
| `exora.scarf` | `edge` | `wrap_edge` |
| `exora.scarf` | `length` | `wrap_length` |
| `exora.scarf` | `width` | `wrap_width` |
| `exora.scarf` | `wind` | `wrap_wind` |
| `exora.scarf` | `react` | `wrap_react` |
| `exora.scarf` | `wave` | `wrap_wave` |
| `exora.scarf` | `sparks` | `wrap_sparks` |
| `exora.scarf` | `alpha` | `wrap_alpha` |

## 停用或移除

在插件页点「禁用」。已发送的消息和已经发生的服务器操作无法撤回。禁用会保留当前版本的授权，要撤销时在「权限与数据」中管理。退出客户端后，移出对应脚本即可卸载，私有存储会保留。

如需打开内置管理页，可在 F1 输入 `tw_settings original`。重新扫描用 `tw_scan`，停用用 `tw_disable exora.cloth`。

参考 Exora 的功能线索 `xc_cape;xc_scarf`。本插件按 TeeWeave 接口独立实现，实际行为以此页为准。

脚本 SHA-256 为 `f3e95f4411ef33c614b8f62c8a841503e309930f63949bc141b679099828185b`。
