# Just 冲击波与震动

锤击、爆炸或高速撞墙时画出扩散的冲击波和余烬，附近撞击可以带动镜头短暂震动。

冲击波和镜头分别设置触发来源。镜头震动默认关闭，开启前需授权镜头控制。距离越远震动越轻，旁观时不震动。

世界特效 · 脚本版本 2.0.0 · 配套 Windows 构建 `tw-2927b5e56901c86660022bf2`

[下载独立包](https://github.com/wxj881027/TeeWeave-Mods/releases/download/tw-2927b5e56901c86660022bf2/Just-impact-2.0.0.zip)

## 安装与启用

1. 如果已装旧版，先禁用它。退出客户端，将原脚本和自己改过的文件备份到扫描目录外。
2. 将压缩包里的 `TeeWeave` 文件夹解压到 `TeeWeave.exe` 所在目录。脚本相对路径应为 `TeeWeave/mods/just.impact.luau`，保留文件名和扩展名。
3. 打开「设置 → TeeWeave」并刷新。按 Ctrl+F 搜索 `just.impact` 或「Just 冲击波与震动」。若启用了自定义管理页，可切回「内置管理」。
4. 点「启用」。若弹出授权窗口，阅读每项能力和风险，确认后再启用。可选能力能留空，之后可在「权限与数据」里调整。
5. 打开「使用与设置」，按上面的说明试用。

## 权限

- 按功能 `camera.control`。每帧调整世界镜头、缩放、倾斜和宽高比。镜头偏移可能影响瞄准判断，停用后恢复。

## 可调参数

在「使用与设置」中调整。参数自动保存，「恢复默认参数」会重置这些选项。

| 分组 | 选项 | 默认值 | 可选范围 | 键 | 另需授权 |
| --- | --- | --- | --- | --- | --- |
| 冲击波 | 开启冲击波 | 开 | 开 / 关 | `wave_on` |  |
| 冲击波 | 锤击 | 开 | 开 / 关 | `wave_hammer` |  |
| 冲击波 | 爆炸 | 开 | 开 / 关 | `wave_explosion` |  |
| 冲击波 | 自己撞墙 | 开 | 开 / 关 | `wave_wall` |  |
| 冲击波 | 冲击波大小 (%) | 100 | 20 至 200 | `wave_power` |  |
| 冲击波 | 余烬数量 | 12 | 0 至 36 | `wave_embers` |  |
| 冲击波 | 不透明度 (%) | 80 | 4 至 100 | `wave_alpha` |  |
| 冲击波 | 配色 | 薄荷 | 薄荷 / 琥珀 / 薰衣草 / 蔷薇 / 冰蓝 / 雪白 | `wave_color` |  |
| 镜头震动 | 开启镜头震动 | 关 | 开 / 关 | `shake_on` | `camera.control` |
| 镜头震动 | 爆炸 | 开 | 开 / 关 | `shake_explosion` | `camera.control` |
| 镜头震动 | 锤击 | 开 | 开 / 关 | `shake_hammer` | `camera.control` |
| 镜头震动 | 撞墙 | 开 | 开 / 关 | `shake_wall` | `camera.control` |
| 镜头震动 | 强度 (%) | 60 | 1 至 200 | `shake_power` | `camera.control` |
| 镜头震动 | 影响距离 | 570 | 80 至 1800 | `shake_radius` | `camera.control` |
| 镜头震动 | 衰减 (毫秒) | 280 | 60 至 600 | `shake_length` | `camera.control` |

## 从旧插件迁移

1. 先在旧版里禁用要替换的脚本，记下按键和自己调整过的参数。退出客户端，将原脚本和自己改过的文件备份到扫描目录外。
2. 同一个 ID 只保留一份脚本。下表中的旧 ID 已并入新插件，升级后请移出旧脚本，避免两份功能同时运行。客户端会提示重叠，不能替你判断哪些旧功能需要保留。
3. 安装新插件后在「设置 → TeeWeave」刷新，找到新插件并启用。逐项检查权限，安装包不授予任何权限。
4. 在「权限与数据」查看旧版。明确选中并确认后才会导入兼容参数。同 ID 升级时，按键绑定和私人数据各自选择。不同 ID 之间只导入列出的兼容参数，不导入按键、私人数据和权限。
5. 回到「使用与设置」核对各组开关，手动打开需要的子功能。已停用的旧插件不要同时开启。以前在 F1 写的绑定可能仍在原版设置里，确认后再决定是否保留。

| 旧插件 | 旧参数 | 新参数 |
| --- | --- | --- |
| `just.shock` | `hammer` | `wave_hammer` |
| `just.shock` | `explosion` | `wave_explosion` |
| `just.shock` | `wall` | `wave_wall` |
| `just.shock` | `power` | `wave_power` |
| `just.shock` | `embers` | `wave_embers` |
| `just.shock` | `alpha` | `wave_alpha` |
| `just.shock` | `color` | `wave_color` |
| `just.shake` | `explosion` | `shake_explosion` |
| `just.shake` | `hammer` | `shake_hammer` |
| `just.shake` | `wall` | `shake_wall` |
| `just.shake` | `power` | `shake_power` |
| `just.shake` | `radius` | `shake_radius` |
| `just.shake` | `length` | `shake_length` |

## 停用或移除

在插件页点「禁用」。已发送的消息和已经发生的服务器操作无法撤回。禁用会保留当前版本的授权，要撤销时在「权限与数据」中管理。退出客户端后，移出对应脚本即可卸载，私有存储会保留。

如需打开内置管理页，可在 F1 输入 `tw_settings original`。重新扫描用 `tw_scan`，停用用 `tw_disable just.impact`。

参考 Just 的功能线索 `jc_shockwave_fx;jc_micro_shake`。本插件按 TeeWeave 接口独立实现，实际行为以此页为准。

脚本 SHA-256 为 `8e9ff4c6b3259e2d4e605724d6e6efd1ff6811a832f396b517e99379f06a8cf4`。
