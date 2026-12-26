# Best 钩索与聚能

为钩索和抓取点设置风格，按持续抓钩时间蓄力。钩中玩家时可显示套索、脉冲和向自身聚拢的光点。

钩索特效可按角色范围生效。聚能只跟随受控角色，收钩后可扩散消散。两种效果可单独启用。

世界特效 · 脚本版本 2.0.0 · 配套 Windows 构建 `tw-2927b5e56901c86660022bf2`

[下载独立包](https://github.com/wxj881027/TeeWeave-Mods/releases/download/tw-2927b5e56901c86660022bf2/Best-hook-2.0.0.zip)

## 安装与启用

1. 如果已装旧版，先禁用它。退出客户端，将原脚本和自己改过的文件备份到扫描目录外。
2. 将压缩包里的 `TeeWeave` 文件夹解压到 `TeeWeave.exe` 所在目录。脚本相对路径应为 `TeeWeave/mods/best.hook.luau`，保留文件名和扩展名。
3. 打开「设置 → TeeWeave」并刷新。按 Ctrl+F 搜索 `best.hook` 或「Best 钩索与聚能」。若启用了自定义管理页，可切回「内置管理」。
4. 点「启用」。若弹出授权窗口，阅读每项能力和风险，确认后再启用。可选能力能留空，之后可在「权限与数据」里调整。
5. 打开「使用与设置」，按上面的说明试用。

## 权限

无需额外授权，脚本仍可使用公开游戏数据、绘制和自己的私有存储。

## 可调参数

在「使用与设置」中调整。参数自动保存，「恢复默认参数」会重置这些选项。

| 分组 | 选项 | 默认值 | 可选范围 | 键 | 另需授权 |
| --- | --- | --- | --- | --- | --- |
| 钩索特效 | 开启钩索特效 | 开 | 开 / 关 | `chain_on` |  |
| 钩索特效 | 风格 | 旋风 | 旋风 / 黑洞 / 法阵 / 火焰 / 怪脸 / 彩带 / 雷电 / 触手 | `chain_style` |  |
| 钩索特效 | 钩索 | 开 | 开 / 关 | `chain_rope` |  |
| 钩索特效 | 抓取点 | 开 | 开 / 关 | `chain_tip` |  |
| 钩索特效 | 钩中玩家 | 套索 | 关 / 套索 / 套索与四角 | `chain_lasso` |  |
| 钩索特效 | 蓄力时间 (毫秒) | 1200 | 200 至 4000 | `chain_charge` |  |
| 钩索特效 | 抓取点大小 (%) | 100 | 20 至 250 | `chain_size` |  |
| 钩索特效 | 线宽 (%) | 100 | 25 至 300 | `chain_width` |  |
| 钩索特效 | 动画速度 (%) | 100 | 20 至 300 | `chain_speed` |  |
| 钩索特效 | 扭动幅度 (%) | 100 | 0 至 200 | `chain_wave` |  |
| 钩索特效 | 碎屑数量 | 11 | 0 至 32 | `chain_bits` |  |
| 钩索特效 | 细节 | 开 | 开 / 关 | `chain_detail` |  |
| 钩索特效 | 抓取冲击环 | 开 | 开 / 关 | `chain_burst` |  |
| 钩索特效 | 配色 | 薄荷 | 薄荷 / 琥珀 / 薰衣草 / 蔷薇 / 冰蓝 / 雪白 | `chain_color` |  |
| 钩索特效 | 角色范围 | 自己 | 自己 / 本体和分身 / 所有人 / 其他玩家 | `chain_scope` |  |
| 钩中聚能 | 开启钩中聚能 | 开 | 开 / 关 | `charge_on` |  |
| 钩中聚能 | 能量微粒 | 28 | 6 至 100 | `charge_count` |  |
| 钩中聚能 | 光环 | 开 | 开 / 关 | `charge_aura` |  |
| 钩中聚能 | 释放爆发 | 开 | 开 / 关 | `charge_burst` |  |
| 钩中聚能 | 速度 (%) | 100 | 15 至 300 | `charge_rate` |  |
| 钩中聚能 | 配色 | 薄荷 | 薄荷 / 琥珀 / 薰衣草 / 蔷薇 / 冰蓝 / 雪白 | `charge_color` |  |

## 从旧插件迁移

1. 先在旧版里禁用要替换的脚本，记下按键和自己调整过的参数。退出客户端，将原脚本和自己改过的文件备份到扫描目录外。
2. 同一个 ID 只保留一份脚本。下表中的旧 ID 已并入新插件，升级后请移出旧脚本，避免两份功能同时运行。客户端会提示重叠，不能替你判断哪些旧功能需要保留。
3. 安装新插件后在「设置 → TeeWeave」刷新，找到新插件并启用。逐项检查权限，安装包不授予任何权限。
4. 在「权限与数据」查看旧版。明确选中并确认后才会导入兼容参数。同 ID 升级时，按键绑定和私人数据各自选择。不同 ID 之间只导入列出的兼容参数，不导入按键、私人数据和权限。
5. 回到「使用与设置」核对各组开关，手动打开需要的子功能。已停用的旧插件不要同时开启。以前在 F1 写的绑定可能仍在原版设置里，确认后再决定是否保留。

| 旧插件 | 旧参数 | 新参数 |
| --- | --- | --- |
| `best.hook-effects` | `style` | `chain_style` |
| `best.hook-effects` | `rope` | `chain_rope` |
| `best.hook-effects` | `tip` | `chain_tip` |
| `best.hook-effects` | `lasso` | `chain_lasso` |
| `best.hook-effects` | `charge` | `chain_charge` |
| `best.hook-effects` | `size` | `chain_size` |
| `best.hook-effects` | `width` | `chain_width` |
| `best.hook-effects` | `speed` | `chain_speed` |
| `best.hook-effects` | `wave` | `chain_wave` |
| `best.hook-effects` | `bits` | `chain_bits` |
| `best.hook-effects` | `detail` | `chain_detail` |
| `best.hook-effects` | `burst` | `chain_burst` |
| `best.hook-effects` | `color` | `chain_color` |
| `best.hook-effects` | `scope` | `chain_scope` |
| `best.gathered-energy` | `count` | `charge_count` |
| `best.gathered-energy` | `aura` | `charge_aura` |
| `best.gathered-energy` | `burst` | `charge_burst` |
| `best.gathered-energy` | `rate` | `charge_rate` |
| `best.gathered-energy` | `color` | `charge_color` |

## 停用或移除

在插件页点「禁用」。已发送的消息和已经发生的服务器操作无法撤回。禁用会保留当前版本的授权，要撤销时在「权限与数据」中管理。退出客户端后，移出对应脚本即可卸载，私有存储会保留。

如需打开内置管理页，可在 F1 输入 `tw_settings original`。重新扫描用 `tw_scan`，停用用 `tw_disable best.hook`。

参考 Best 的功能线索 `bc_hook_rope;bc_gathered_energy`。本插件按 TeeWeave 接口独立实现，实际行为以此页为准。

脚本 SHA-256 为 `e2d026e8e1b34ad9d0663f56ee1a58ace0fa281d71cae312923bccffd282db75`。
