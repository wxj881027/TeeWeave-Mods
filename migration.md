# 旧版插件迁移清单

适用于构建 `tw-2927b5e56901c86660022bf2`。

1. 先在旧版里禁用要替换的脚本，记下按键和自己调整过的参数。退出客户端，将原脚本和自己改过的文件备份到扫描目录外。
2. 同一个 ID 只保留一份脚本。下表中的旧 ID 已并入新插件，升级后请移出旧脚本，避免两份功能同时运行。客户端会提示重叠，不能替你判断哪些旧功能需要保留。
3. 安装新插件后在「设置 → TeeWeave」刷新，找到新插件并启用。逐项检查权限，安装包不授予任何权限。
4. 在「权限与数据」查看旧版。明确选中并确认后才会导入兼容参数。同 ID 升级时，按键绑定和私人数据各自选择。不同 ID 之间只导入列出的兼容参数，不导入按键、私人数据和权限。
5. 回到「使用与设置」核对各组开关，手动打开需要的子功能。已停用的旧插件不要同时开启。以前在 F1 写的绑定可能仍在原版设置里，确认后再决定是否保留。

## 旧插件去向

表中只列出 ID 变化的插件。保留原 ID 的插件可直接搜索原名称或 ID。

| 旧 ID | 新插件 | 新 ID | 兼容参数数 |
| --- | --- | --- | --- |
| `arghena.mirror` | Arghena 转向、眼神和弹簧动画 | `arghena.animation` | 4 |
| `arghena.eye-blend` | Arghena 转向、眼神和弹簧动画 | `arghena.animation` | 6 |
| `arghena.spring` | Arghena 转向、眼神和弹簧动画 | `arghena.animation` | 3 |
| `arghena.hook-flow` | Arghena 钩索流光与落点 | `arghena.hook` | 6 |
| `arghena.hook-trail` | Arghena 钩索流光与落点 | `arghena.hook` | 9 |
| `arghena.map-hook-glow` | Arghena 钩索流光与落点 | `arghena.hook` | 9 |
| `best.fine-zoom` | Best 镜头按键 | `best.camera` | 3 |
| `best.freeview` | Best 镜头按键 | `best.camera` | 4 |
| `best.freeze-pull` | Best 冰层牵引与冻结闪电 | `best.frozen` | 8 |
| `best.freeze-lightning` | Best 冰层牵引与冻结闪电 | `best.frozen` | 7 |
| `best.hook-effects` | Best 钩索与聚能 | `best.hook` | 14 |
| `best.gathered-energy` | Best 钩索与聚能 | `best.hook` | 5 |
| `best.rocket-glow` | Best 榴弹辉光和爆炸 | `best.rockets` | 4 |
| `best.blast` | Best 榴弹辉光和爆炸 | `best.rockets` | 6 |
| `exora.comet` | Exora 弹丸尾迹与命中特效 | `exora.ammo` | 12 |
| `exora.impacts` | Exora 弹丸尾迹与命中特效 | `exora.ammo` | 12 |
| `exora.teleport` | Exora 传送、检查点和重生特效 | `exora.arrivals` | 10 |
| `exora.checkpoint` | Exora 传送、检查点和重生特效 | `exora.arrivals` | 9 |
| `exora.spawn` | Exora 传送、检查点和重生特效 | `exora.arrivals` | 8 |
| `exora.departure` | Exora 传送、检查点和重生特效 | `exora.arrivals` | 7 |
| `exora.cape` | Exora 披风与围巾 | `exora.cloth` | 16 |
| `exora.scarf` | Exora 披风与围巾 | `exora.cloth` | 16 |
| `exora.jump` | Exora 起跳、落地和步尘 | `exora.motion` | 9 |
| `exora.landing` | Exora 起跳、落地和步尘 | `exora.motion` | 7 |
| `exora.run-dust` | Exora 起跳、落地和步尘 | `exora.motion` | 8 |
| `fog.ao` | Fog 环境光影 | `fog.lighting` | 3 |
| `fog.daylight` | Fog 环境光影 | `fog.lighting` | 5 |
| `fog.wall-shadow` | Fog 环境光影 | `fog.lighting` | 5 |
| `fog.shimmer` | Fog 环境光影 | `fog.lighting` | 5 |
| `fog.lantern` | Fog 环境光影 | `fog.lighting` | 6 |
| `fog.dust` | Fog 扬尘、足印与风线 | `fog.movement` | 7 |
| `fog.steps` | Fog 扬尘、足印与风线 | `fog.movement` | 5 |
| `fog.wind` | Fog 扬尘、足印与风线 | `fog.movement` | 6 |
| `fog.frost` | Fog 角色事件粒子 | `fog.particles` | 6 |
| `fog.sparks` | Fog 角色事件粒子 | `fog.particles` | 6 |
| `fog.ash` | Fog 角色事件粒子 | `fog.particles` | 6 |
| `fog.finish` | Fog 角色事件粒子 | `fog.particles` | 6 |
| `just.shock` | Just 冲击波与震动 | `just.impact` | 7 |
| `just.shake` | Just 冲击波与震动 | `just.impact` | 6 |
| `just.freeze-path` | Just 冻结轨迹和失误热区 | `just.mistakes` | 6 |
| `just.heatmap` | Just 冻结轨迹和失误热区 | `just.mistakes` | 6 |
| `qm.skin-outline` | Qm 皮肤描边、变色和形变 | `qm.appearance` | 4 |
| `qm.hue` | Qm 皮肤描边、变色和形变 | `qm.appearance` | 5 |
| `qm.jelly` | Qm 皮肤描边、变色和形变 | `qm.appearance` | 4 |
| `qm.camera-drift` | Qm 速度与旁观镜头 | `qm.camera` | 9 |
| `qm.dynamic-fov` | Qm 速度与旁观镜头 | `qm.camera` | 4 |
| `qm.cinema` | Qm 速度与旁观镜头 | `qm.camera` | 3 |
| `qm.mute` | Qm 画面和音效过滤 | `qm.focus` | 17 |
| `qm.hitbox` | Qm 碰撞、弹道与爆炸范围 | `qm.geometry` | 8 |
| `qm.trajectory` | Qm 碰撞、弹道与爆炸范围 | `qm.geometry` | 8 |
| `qm.projectile-range` | Qm 碰撞、弹道与爆炸范围 | `qm.geometry` | 5 |
| `qm.auto-switch` | Qm 锤醒响应 | `qm.resume` | 1 |
| `qm.auto-unspec` | Qm 锤醒响应 | `qm.resume` | 1 |
| `qm.weapon-switch` | Qm 换枪与装填动画 | `qm.weapon-motion` | 5 |
| `qm.reload-flip` | Qm 换枪与装填动画 | `qm.weapon-motion` | 4 |
| `qm.regex` | Qm 聊天过滤 | `qm.word-filter` | 2 |
| `qm.entities` | Qm 危险区和调参区着色 | `qm.zones` | 8 |
| `qm.tune-zones` | Qm 危险区和调参区着色 | `qm.zones` | 5 |
| `tater.gun` | Tater 武器与角色外观 | `tater.look` | 2 |
| `tater.hammer-aim` | Tater 武器与角色外观 | `tater.look` | 3 |
| `tater.katana` | Tater 武器与角色外观 | `tater.look` | 2 |
| `tater.rainbow` | Tater 武器与角色外观 | `tater.look` | 6 |
| `tater.tiny` | Tater 武器与角色外观 | `tater.look` | 2 |
| `tater.white-feet` | Tater 武器与角色外观 | `tater.look` | 2 |

## Qm 聊天过滤

原有屏蔽词可按同 ID 的私人数据单独迁移。旧 `qm.regex` 的正则表达式属于另一个插件的私人数据，不会导入。请保留旧文件和存储，在新版「过滤表达式」手动重新填写，点「应用」后打开正则表达式开关。

每项旧参数的新键名见新插件的独立说明。原授权不会迁移，重新检查时只勾选要使用的能力。
