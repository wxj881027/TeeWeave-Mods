# Arghena 转向、眼神和弹簧动画

让身体贴图按瞄准或移动方向转身，表情切换时先闭眼再睁开。可开启移动时的弹簧形变。

转向可选本体、分身和其他玩家，眼神跟随快照里的表情。弹簧效果只作用于受控角色，与 Qm 的果冻形变二选一。

外观 · 脚本版本 2.0.0 · 配套 Windows 构建 `tw-2927b5e56901c86660022bf2`

[下载独立包](https://github.com/wxj881027/TeeWeave-Mods/releases/download/tw-2927b5e56901c86660022bf2/Arghena-animation-2.0.0.zip)

## 安装与启用

1. 如果已装旧版，先禁用它。退出客户端，将原脚本和自己改过的文件备份到扫描目录外。
2. 将压缩包里的 `TeeWeave` 文件夹解压到 `TeeWeave.exe` 所在目录。脚本相对路径应为 `TeeWeave/mods/arghena.animation.luau`，保留文件名和扩展名。
3. 打开「设置 → TeeWeave」并刷新。按 Ctrl+F 搜索 `arghena.animation` 或「Arghena 转向、眼神和弹簧动画」。若启用了自定义管理页，可切回「内置管理」。
4. 点「启用」。若弹出授权窗口，阅读每项能力和风险，确认后再启用。可选能力能留空，之后可在「权限与数据」里调整。
5. 打开「使用与设置」，按上面的说明试用。

## 权限

- 必需 `render.style`。临时改变角色、武器和钩的外观、大小、位置与可见性，仅对本地画面生效。

## 可调参数

在「使用与设置」中调整。参数自动保存，「恢复默认参数」会重置这些选项。

| 分组 | 选项 | 默认值 | 可选范围 | 键 | 另需授权 |
| --- | --- | --- | --- | --- | --- |
| 贴图转向 | 开启贴图转向 | 开 | 开 / 关 | `mirror_on` |  |
| 贴图转向 | 本体 | 开 | 开 / 关 | `mirror_main` |  |
| 贴图转向 | 分身 | 开 | 开 / 关 | `mirror_dummy` |  |
| 贴图转向 | 其他角色 | 关 | 开 / 关 | `mirror_others` |  |
| 贴图转向 | 方向来源 | 瞄准 | 瞄准 / 移动 | `mirror_source` |  |
| 眼神切换 | 开启眼神切换 | 开 | 开 / 关 | `eyes_on` |  |
| 眼神切换 | 生效角色 | 本体和分身 | 当前控制 / 本体和分身 | `eyes_duo` |  |
| 眼神切换 | 过渡时长 (ms) | 180 | 40 至 1200 | `eyes_duration` |  |
| 眼神切换 | 闭合阶段 (%) | 38 | 5 至 85 | `eyes_close` |  |
| 眼神切换 | 停留阶段 (%) | 16 | 0 至 80 | `eyes_stay` |  |
| 眼神切换 | 闭眼幅度 (%) | 100 | 0 至 100 | `eyes_strength` |  |
| 眼神切换 | 眨眼状态幅度 (%) | 60 | 0 至 100 | `eyes_blink` |  |
| 弹簧角色 | 开启弹簧角色 | 关 | 开 / 关 | `spring_on` |  |
| 弹簧角色 | 形变幅度 (%) | 100 | 0 至 250 | `spring_strength` |  |
| 弹簧角色 | 弹簧强度 (%) | 100 | 10 至 300 | `spring_spring` |  |
| 弹簧角色 | 回正阻尼 (%) | 100 | 10 至 300 | `spring_recover` |  |

## 从旧插件迁移

1. 先在旧版里禁用要替换的脚本，记下按键和自己调整过的参数。退出客户端，将原脚本和自己改过的文件备份到扫描目录外。
2. 同一个 ID 只保留一份脚本。下表中的旧 ID 已并入新插件，升级后请移出旧脚本，避免两份功能同时运行。客户端会提示重叠，不能替你判断哪些旧功能需要保留。
3. 安装新插件后在「设置 → TeeWeave」刷新，找到新插件并启用。逐项检查权限，安装包不授予任何权限。
4. 在「权限与数据」查看旧版。明确选中并确认后才会导入兼容参数。同 ID 升级时，按键绑定和私人数据各自选择。不同 ID 之间只导入列出的兼容参数，不导入按键、私人数据和权限。
5. 回到「使用与设置」核对各组开关，手动打开需要的子功能。已停用的旧插件不要同时开启。以前在 F1 写的绑定可能仍在原版设置里，确认后再决定是否保留。

| 旧插件 | 旧参数 | 新参数 |
| --- | --- | --- |
| `arghena.mirror` | `main` | `mirror_main` |
| `arghena.mirror` | `dummy` | `mirror_dummy` |
| `arghena.mirror` | `others` | `mirror_others` |
| `arghena.mirror` | `source` | `mirror_source` |
| `arghena.eye-blend` | `duo` | `eyes_duo` |
| `arghena.eye-blend` | `duration` | `eyes_duration` |
| `arghena.eye-blend` | `close` | `eyes_close` |
| `arghena.eye-blend` | `stay` | `eyes_stay` |
| `arghena.eye-blend` | `strength` | `eyes_strength` |
| `arghena.eye-blend` | `blink` | `eyes_blink` |
| `arghena.spring` | `strength` | `spring_strength` |
| `arghena.spring` | `spring` | `spring_spring` |
| `arghena.spring` | `recover` | `spring_recover` |

## 停用或移除

在插件页点「禁用」。已发送的消息和已经发生的服务器操作无法撤回。禁用会保留当前版本的授权，要撤销时在「权限与数据」中管理。退出客户端后，移出对应脚本即可卸载，私有存储会保留。

如需打开内置管理页，可在 F1 输入 `tw_settings original`。重新扫描用 `tw_scan`，停用用 `tw_disable arghena.animation`。

参考 Arghena 的功能线索 `dummy_skin_rotate_with_direction;tc_local_eye_anim;tc_jelly_tee_elasticity`。本插件按 TeeWeave 接口独立实现，实际行为以此页为准。

脚本 SHA-256 为 `663cb6acd57817eb1a6ff337c1dba02e66dadcc93b509acf65777e7c0a0d60cc`。
