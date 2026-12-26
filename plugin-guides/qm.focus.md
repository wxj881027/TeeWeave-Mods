# Qm 画面和音效过滤

分别隐藏跳跃、冻结、锤击等原版特效，按类别静音武器、角色和地图音效。

画面和声音分别授权。默认隐藏列出的特效，声音默认保留。只想关枪声时，授权声音并将手枪切到静音。停用后恢复原版。

画面与声音 · 脚本版本 2.0.0 · 配套 Windows 构建 `tw-2927b5e56901c86660022bf2`

[下载独立包](https://github.com/wxj881027/TeeWeave-Mods/releases/download/tw-2927b5e56901c86660022bf2/Qm-focus-2.0.0.zip)

## 安装与启用

1. 如果已装旧版，先禁用它。退出客户端，将原脚本和自己改过的文件备份到扫描目录外。
2. 将压缩包里的 `TeeWeave` 文件夹解压到 `TeeWeave.exe` 所在目录。脚本相对路径应为 `TeeWeave/mods/qm.focus.luau`，保留文件名和扩展名。
3. 打开「设置 → TeeWeave」并刷新。按 Ctrl+F 搜索 `qm.focus` 或「Qm 画面和音效过滤」。若启用了自定义管理页，可切回「内置管理」。
4. 点「启用」。若弹出授权窗口，阅读每项能力和风险，确认后再启用。可选能力能留空，之后可在「权限与数据」里调整。
5. 打开「使用与设置」，按上面的说明试用。

## 权限

- 按功能 `render.filter`。可隐藏原版特效和装饰，或缩小角色、物件、粒子和地图的绘制范围。只影响本机画面。
- 按功能 `sound.filter`。降低音量或静音指定的游戏音效分组，无法录音。

## 可调参数

在「使用与设置」中调整。参数自动保存，「恢复默认参数」会重置这些选项。

| 分组 | 选项 | 默认值 | 可选范围 | 键 | 另需授权 |
| --- | --- | --- | --- | --- | --- |
| 画面特效 | 空中跳跃 | 隐藏 | 隐藏 / 保留 | `jump` | `render.filter` |
| 画面特效 | 死亡粒子 | 隐藏 | 隐藏 / 保留 | `death` | `render.filter` |
| 画面特效 | 爆炸粒子 | 隐藏 | 隐藏 / 保留 | `explosion` | `render.filter` |
| 画面特效 | 冻结雪花 | 隐藏 | 隐藏 / 保留 | `freeze` | `render.filter` |
| 画面特效 | 锤击粒子 | 隐藏 | 隐藏 / 保留 | `hammer` | `render.filter` |
| 画面特效 | 枪口闪光 | 隐藏 | 隐藏 / 保留 | `muzzle` | `render.filter` |
| 角色音效 | 跳跃音效 | 保留 | 静音 / 保留 | `jump_sound` | `sound.filter` |
| 角色音效 | 死亡音效 | 保留 | 静音 / 保留 | `death_sound` | `sound.filter` |
| 角色音效 | 锤击音效 | 保留 | 静音 / 保留 | `hammer_sound` | `sound.filter` |
| 武器和道具 | 手枪 | 保留 | 静音 / 保留 | `gun` | `sound.filter` |
| 武器和道具 | 霰弹枪 | 保留 | 静音 / 保留 | `shotgun` | `sound.filter` |
| 武器和道具 | 榴弹 | 保留 | 静音 / 保留 | `grenade` | `sound.filter` |
| 武器和道具 | 激光 | 保留 | 静音 / 保留 | `laser` | `sound.filter` |
| 武器和道具 | 忍者 | 保留 | 静音 / 保留 | `ninja` | `sound.filter` |
| 武器和道具 | 切换武器 | 保留 | 静音 / 保留 | `switch` | `sound.filter` |
| 武器和道具 | 空弹 | 保留 | 静音 / 保留 | `noammo` | `sound.filter` |
| 钩索和环境 | 钩索 | 保留 | 静音 / 保留 | `hook` | `sound.filter` |
| 钩索和环境 | 落地与打滑 | 保留 | 静音 / 保留 | `move` | `sound.filter` |
| 钩索和环境 | 受伤 | 保留 | 静音 / 保留 | `pain` | `sound.filter` |
| 钩索和环境 | 复活 | 保留 | 静音 / 保留 | `spawn` | `sound.filter` |
| 钩索和环境 | 拾取与刷新 | 保留 | 静音 / 保留 | `pickup` | `sound.filter` |
| 钩索和环境 | 夺旗 | 保留 | 静音 / 保留 | `flag` | `sound.filter` |
| 钩索和环境 | 地图环境音 | 保留 | 静音 / 保留 | `map` | `sound.filter` |

## 从旧插件迁移

1. 先在旧版里禁用要替换的脚本，记下按键和自己调整过的参数。退出客户端，将原脚本和自己改过的文件备份到扫描目录外。
2. 同一个 ID 只保留一份脚本。下表中的旧 ID 已并入新插件，升级后请移出旧脚本，避免两份功能同时运行。客户端会提示重叠，不能替你判断哪些旧功能需要保留。
3. 安装新插件后在「设置 → TeeWeave」刷新，找到新插件并启用。逐项检查权限，安装包不授予任何权限。
4. 在「权限与数据」查看旧版。明确选中并确认后才会导入兼容参数。同 ID 升级时，按键绑定和私人数据各自选择。不同 ID 之间只导入列出的兼容参数，不导入按键、私人数据和权限。
5. 回到「使用与设置」核对各组开关，手动打开需要的子功能。已停用的旧插件不要同时开启。以前在 F1 写的绑定可能仍在原版设置里，确认后再决定是否保留。

| 旧插件 | 旧参数 | 新参数 |
| --- | --- | --- |
| `qm.mute` | `gun` | `gun` |
| `qm.mute` | `shotgun` | `shotgun` |
| `qm.mute` | `hammer` | `hammer_sound` |
| `qm.mute` | `grenade` | `grenade` |
| `qm.mute` | `laser` | `laser` |
| `qm.mute` | `ninja` | `ninja` |
| `qm.mute` | `switch` | `switch` |
| `qm.mute` | `noammo` | `noammo` |
| `qm.mute` | `hook` | `hook` |
| `qm.mute` | `move` | `move` |
| `qm.mute` | `jump` | `jump_sound` |
| `qm.mute` | `pain` | `pain` |
| `qm.mute` | `death` | `death_sound` |
| `qm.mute` | `spawn` | `spawn` |
| `qm.mute` | `pickup` | `pickup` |
| `qm.mute` | `flag` | `flag` |
| `qm.mute` | `map` | `map` |

## 停用或移除

在插件页点「禁用」。已发送的消息和已经发生的服务器操作无法撤回。禁用会保留当前版本的授权，要撤销时在「权限与数据」中管理。退出客户端后，移出对应脚本即可卸载，私有存储会保留。

如需打开内置管理页，可在 F1 输入 `tw_settings original`。重新扫描用 `tw_scan`，停用用 `tw_disable qm.focus`。

参考 Qm 的功能线索 `qm_focus_mode;cl_snd_mute_weapon`。本插件按 TeeWeave 接口独立实现，实际行为以此页为准。

脚本 SHA-256 为 `dac8682cddffab9983b80775577ee302fa36188f99298bbb88206e195b52726f`。
