# Arghena 钩索流光与落点

沿钩链移动高亮，在钩头后留下渐隐轨迹。瞄准或实际钩中时照亮落点周围的格子或角色。

钩链、拖尾和落点分别开关。拖尾长度按 60 Hz 采样。可设置落点仅在抓住时出现，瞄准时的预览依据当前角色和地图推算。

世界特效 · 脚本版本 2.0.0 · 配套 Windows 构建 `tw-2927b5e56901c86660022bf2`

[下载独立包](https://github.com/wxj881027/TeeWeave-Mods/releases/download/tw-2927b5e56901c86660022bf2/Arghena-hook-2.0.0.zip)

## 安装与启用

1. 如果已装旧版，先禁用它。退出客户端，将原脚本和自己改过的文件备份到扫描目录外。
2. 将压缩包里的 `TeeWeave` 文件夹解压到 `TeeWeave.exe` 所在目录。脚本相对路径应为 `TeeWeave/mods/arghena.hook.luau`，保留文件名和扩展名。
3. 打开「设置 → TeeWeave」并刷新。按 Ctrl+F 搜索 `arghena.hook` 或「Arghena 钩索流光与落点」。若启用了自定义管理页，可切回「内置管理」。
4. 点「启用」。若弹出授权窗口，阅读每项能力和风险，确认后再启用。可选能力能留空，之后可在「权限与数据」里调整。
5. 打开「使用与设置」，按上面的说明试用。

## 权限

无需额外授权，脚本仍可使用公开游戏数据、绘制和自己的私有存储。

## 可调参数

在「使用与设置」中调整。参数自动保存，「恢复默认参数」会重置这些选项。

| 分组 | 选项 | 默认值 | 可选范围 | 键 | 另需授权 |
| --- | --- | --- | --- | --- | --- |
| 钩链流光 | 开启钩链流光 | 开 | 开 / 关 | `flow_on` |  |
| 钩链流光 | 速度 (%) | 100 | 10 至 400 | `flow_rate` |  |
| 钩链流光 | 方向 | 向外 | 向外 / 向内 | `flow_mode` |  |
| 钩链流光 | 显示对象 | 主身和分身 | 当前 / 主身和分身 / 所有人 | `flow_scope` |  |
| 钩链流光 | 光带间距 | 38 | 14 至 96 | `flow_spacing` |  |
| 钩链流光 | 光带宽度 | 4 | 1 至 14 | `flow_width` |  |
| 钩链流光 | 亮度 (%) | 90 | 0 至 100 | `flow_opacity` |  |
| 钩头拖尾 | 开启钩头拖尾 | 开 | 开 / 关 | `trail_on` |  |
| 钩头拖尾 | 范围 | 自己 | 自己 / 所有人 | `trail_others` |  |
| 钩头拖尾 | 宽度 | 8 | 1 至 32 | `trail_width` |  |
| 钩头拖尾 | 轨迹长度 | 18 | 5 至 150 | `trail_length` |  |
| 钩头拖尾 | 不透明度 (%) | 80 | 0 至 100 | `trail_opacity` |  |
| 钩头拖尾 | 渐隐 | 开 | 开 / 关 | `trail_fade` |  |
| 钩头拖尾 | 收尖 | 开 | 开 / 关 | `trail_taper` |  |
| 钩头拖尾 | 颜色来源 | 固定色 | 固定色 / 按玩家 / 彩虹 | `trail_mode` |  |
| 钩头拖尾 | 配色 | 薄荷 | 薄荷 / 琥珀 / 薰衣草 / 蔷薇 / 冰蓝 / 雪白 | `trail_color` |  |
| 钩头拖尾 | 收钩后保留（秒） | 0 | 0 至 30 | `trail_linger` |  |
| 落钩辉光 | 开启落钩辉光 | 开 | 开 / 关 | `glint_on` |  |
| 落钩辉光 | 生效条件 | 瞄准和钩中 | 瞄准和钩中 / 只看钩中 / 只看瞄准 | `glint_when` |  |
| 落钩辉光 | 角色目标 | 开 | 开 / 关 | `glint_target` |  |
| 落钩辉光 | 平移时间 (ms) | 85 | 0 至 500 | `glint_smooth` |  |
| 落钩辉光 | 松开淡出 (ms) | 230 | 0 至 1000 | `glint_fade` |  |
| 落钩辉光 | 辉光宽度 | 9 | 1 至 24 | `glint_glow` |  |
| 落钩辉光 | 边缘形状 | 整格 | 整格 / 涟漪 / 短弧 | `glint_outline` |  |
| 落钩辉光 | 流转速度 (%) | 100 | 0 至 300 | `glint_speed` |  |
| 落钩辉光 | 不透明度 (%) | 82 | 5 至 100 | `glint_alpha` |  |
| 落钩辉光 | 配色 | 薄荷 | 薄荷 / 琥珀 / 薰衣草 / 蔷薇 / 冰蓝 / 雪白 | `glint_color` |  |

## 从旧插件迁移

1. 先在旧版里禁用要替换的脚本，记下按键和自己调整过的参数。退出客户端，将原脚本和自己改过的文件备份到扫描目录外。
2. 同一个 ID 只保留一份脚本。下表中的旧 ID 已并入新插件，升级后请移出旧脚本，避免两份功能同时运行。客户端会提示重叠，不能替你判断哪些旧功能需要保留。
3. 安装新插件后在「设置 → TeeWeave」刷新，找到新插件并启用。逐项检查权限，安装包不授予任何权限。
4. 在「权限与数据」查看旧版。明确选中并确认后才会导入兼容参数。同 ID 升级时，按键绑定和私人数据各自选择。不同 ID 之间只导入列出的兼容参数，不导入按键、私人数据和权限。
5. 回到「使用与设置」核对各组开关，手动打开需要的子功能。已停用的旧插件不要同时开启。以前在 F1 写的绑定可能仍在原版设置里，确认后再决定是否保留。

| 旧插件 | 旧参数 | 新参数 |
| --- | --- | --- |
| `arghena.hook-flow` | `rate` | `flow_rate` |
| `arghena.hook-flow` | `mode` | `flow_mode` |
| `arghena.hook-flow` | `scope` | `flow_scope` |
| `arghena.hook-flow` | `spacing` | `flow_spacing` |
| `arghena.hook-flow` | `width` | `flow_width` |
| `arghena.hook-flow` | `opacity` | `flow_opacity` |
| `arghena.hook-trail` | `others` | `trail_others` |
| `arghena.hook-trail` | `width` | `trail_width` |
| `arghena.hook-trail` | `length` | `trail_length` |
| `arghena.hook-trail` | `opacity` | `trail_opacity` |
| `arghena.hook-trail` | `fade` | `trail_fade` |
| `arghena.hook-trail` | `taper` | `trail_taper` |
| `arghena.hook-trail` | `mode` | `trail_mode` |
| `arghena.hook-trail` | `color` | `trail_color` |
| `arghena.hook-trail` | `linger` | `trail_linger` |
| `arghena.map-hook-glow` | `when` | `glint_when` |
| `arghena.map-hook-glow` | `target` | `glint_target` |
| `arghena.map-hook-glow` | `smooth` | `glint_smooth` |
| `arghena.map-hook-glow` | `fade` | `glint_fade` |
| `arghena.map-hook-glow` | `glow` | `glint_glow` |
| `arghena.map-hook-glow` | `outline` | `glint_outline` |
| `arghena.map-hook-glow` | `speed` | `glint_speed` |
| `arghena.map-hook-glow` | `alpha` | `glint_alpha` |
| `arghena.map-hook-glow` | `color` | `glint_color` |

## 停用或移除

在插件页点「禁用」。已发送的消息和已经发生的服务器操作无法撤回。禁用会保留当前版本的授权，要撤销时在「权限与数据」中管理。退出客户端后，移出对应脚本即可卸载，私有存储会保留。

如需打开内置管理页，可在 F1 输入 `tw_settings original`。重新扫描用 `tw_scan`，停用用 `tw_disable arghena.hook`。

参考 Arghena 的功能线索 `tc_hook_flow;tc_hook_trail;tc_map_hook_glow`。本插件按 TeeWeave 接口独立实现，实际行为以此页为准。

脚本 SHA-256 为 `4732cea5355fe3ae01a1c08a3bfc93a2f081668ceeaf871deaba89c77371a93a`。
