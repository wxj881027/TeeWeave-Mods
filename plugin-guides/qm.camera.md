# Qm 速度与旁观镜头

镜头随运动方向偏移，高速时逐渐拉远。旁观时可平滑跟随目标，长距离跳转直接重置。

速度镜头、动态视野和旁观平滑分别开关。仅当服务器允许缩放时动态视野生效，与其他缩放插件同时要求不同倍率时保留原版。

镜头 · 脚本版本 2.0.0 · 配套 Windows 构建 `tw-2927b5e56901c86660022bf2`

[下载独立包](https://github.com/wxj881027/TeeWeave-Mods/releases/download/tw-2927b5e56901c86660022bf2/Qm-camera-2.0.0.zip)

## 安装与启用

1. 如果已装旧版，先禁用它。退出客户端，将原脚本和自己改过的文件备份到扫描目录外。
2. 将压缩包里的 `TeeWeave` 文件夹解压到 `TeeWeave.exe` 所在目录。脚本相对路径应为 `TeeWeave/mods/qm.camera.luau`，保留文件名和扩展名。
3. 打开「设置 → TeeWeave」并刷新。按 Ctrl+F 搜索 `qm.camera` 或「Qm 速度与旁观镜头」。若启用了自定义管理页，可切回「内置管理」。
4. 点「启用」。若弹出授权窗口，阅读每项能力和风险，确认后再启用。可选能力能留空，之后可在「权限与数据」里调整。
5. 打开「使用与设置」，按上面的说明试用。

## 权限

- 必需 `camera.control`。每帧调整世界镜头、缩放、倾斜和宽高比。镜头偏移可能影响瞄准判断，停用后恢复。

## 可调参数

在「使用与设置」中调整。参数自动保存，「恢复默认参数」会重置这些选项。

| 分组 | 选项 | 默认值 | 可选范围 | 键 | 另需授权 |
| --- | --- | --- | --- | --- | --- |
| 速度镜头 | 开启速度镜头 | 开 | 开 / 关 | `drift_on` |  |
| 速度镜头 | 镜头响应 | Qm 水平漂移 | Qm 水平漂移 / 匀速前视 | `drift_curve` |  |
| 速度镜头 | 速度死区 | 0 | 0 至 12 | `drift_threshold` |  |
| 速度镜头 | 垂直权重 (%) | 0 | 0 至 140 | `drift_vertical` |  |
| 速度镜头 | 线性提前 (毫秒) | 140 | 10 至 600 | `drift_ahead` |  |
| 速度镜头 | 偏移强度 | 50 | 0 至 200 | `drift_amount` |  |
| 速度镜头 | 平滑程度 | 80 | 0 至 100 | `drift_smooth` |  |
| 速度镜头 | 方向 | 向前看 | 向前看 / 向后拖 | `drift_reverse` |  |
| 速度镜头 | 最大位移 | 180 | 20 至 640 | `drift_max` |  |
| 速度镜头 | 场景 | 游戏和回放 | 游戏和回放 / 仅游戏 / 仅回放 | `drift_when` |  |
| 动态视野 | 开启动态视野 | 开 | 开 / 关 | `fov_on` |  |
| 动态视野 | 强度 | 50 | 0 至 200 | `fov_amount` |  |
| 动态视野 | 平滑程度 | 80 | 0 至 100 | `fov_smooth` |  |
| 动态视野 | 最大缩放 (%) | 250 | 100 至 400 | `fov_limit` |  |
| 动态视野 | 速度来源 | 合速度 | 合速度 / 水平速度 / 垂直速度 | `fov_axis` |  |
| 旁观平滑 | 开启旁观平滑 | 开 | 开 / 关 | `cinema_on` |  |
| 旁观平滑 | 平滑程度 | 80 | 0 至 100 | `cinema_smooth` |  |
| 旁观平滑 | 瞬移阈值 | 950 | 128 至 4000 | `cinema_limit` |  |
| 旁观平滑 | 场景 | 游戏与回放 | 游戏与回放 / 仅回放 / 仅游戏 | `cinema_mode` |  |

## 从旧插件迁移

1. 先在旧版里禁用要替换的脚本，记下按键和自己调整过的参数。退出客户端，将原脚本和自己改过的文件备份到扫描目录外。
2. 同一个 ID 只保留一份脚本。下表中的旧 ID 已并入新插件，升级后请移出旧脚本，避免两份功能同时运行。客户端会提示重叠，不能替你判断哪些旧功能需要保留。
3. 安装新插件后在「设置 → TeeWeave」刷新，找到新插件并启用。逐项检查权限，安装包不授予任何权限。
4. 在「权限与数据」查看旧版。明确选中并确认后才会导入兼容参数。同 ID 升级时，按键绑定和私人数据各自选择。不同 ID 之间只导入列出的兼容参数，不导入按键、私人数据和权限。
5. 回到「使用与设置」核对各组开关，手动打开需要的子功能。已停用的旧插件不要同时开启。以前在 F1 写的绑定可能仍在原版设置里，确认后再决定是否保留。

| 旧插件 | 旧参数 | 新参数 |
| --- | --- | --- |
| `qm.camera-drift` | `curve` | `drift_curve` |
| `qm.camera-drift` | `threshold` | `drift_threshold` |
| `qm.camera-drift` | `vertical` | `drift_vertical` |
| `qm.camera-drift` | `ahead` | `drift_ahead` |
| `qm.camera-drift` | `amount` | `drift_amount` |
| `qm.camera-drift` | `smooth` | `drift_smooth` |
| `qm.camera-drift` | `reverse` | `drift_reverse` |
| `qm.camera-drift` | `max` | `drift_max` |
| `qm.camera-drift` | `when` | `drift_when` |
| `qm.dynamic-fov` | `amount` | `fov_amount` |
| `qm.dynamic-fov` | `smooth` | `fov_smooth` |
| `qm.dynamic-fov` | `limit` | `fov_limit` |
| `qm.dynamic-fov` | `axis` | `fov_axis` |
| `qm.cinema` | `smooth` | `cinema_smooth` |
| `qm.cinema` | `limit` | `cinema_limit` |
| `qm.cinema` | `mode` | `cinema_mode` |

## 停用或移除

在插件页点「禁用」。已发送的消息和已经发生的服务器操作无法撤回。禁用会保留当前版本的授权，要撤销时在「权限与数据」中管理。退出客户端后，移出对应脚本即可卸载，私有存储会保留。

如需打开内置管理页，可在 F1 输入 `tw_settings original`。重新扫描用 `tw_scan`，停用用 `tw_disable qm.camera`。

参考 Qm 的功能线索 `qm_camera_drift;qm_dynamic_fov;qm_cinematic_camera`。本插件按 TeeWeave 接口独立实现，实际行为以此页为准。

脚本 SHA-256 为 `6a6afb41da234311edbe336e18b7de0c964132331a5ef87c886de02681036ca3`。
