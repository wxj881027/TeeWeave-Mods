# TeeWeave Mods

[全部玩家插件](#插件与下载) · [可选示例](#可选插件和开发示例) · [客户端源码](https://github.com/wxj881027/TeeWeave) · [中文入门](https://wxj881027.github.io/TeeWeave-Docs/)

配套 Windows 构建 `tw-2927b5e56901c86660022bf2`。共 142 个独立 Luau 插件。首次安装默认关闭。这里只提供插件和使用说明，不包含客户端。

## 安装

1. [下载总包](https://github.com/wxj881027/TeeWeave-Mods/releases/download/tw-2927b5e56901c86660022bf2/TeeWeave-Plugins.zip)，或在下方直接下载一个独立包。也可从 mods 文件夹只取所需的 .luau 文件。
2. 老用户请先阅读[迁移清单](migration.md)。退出客户端，将原脚本和自己改过的文件备份到扫描目录外。
3. 将压缩包内的 TeeWeave 文件夹解压到 `TeeWeave.exe` 所在目录。例如安装双击复读后，应能看到 `TeeWeave/mods/qm.repeat.luau`。同一个 ID 只保留一份。
4. 打开「设置 → TeeWeave」，点「刷新」。按 Ctrl+F 搜索名称、原配置或 ID。点「启用」并核对授权窗口。不需要的可选权限可以留空。已安装自定义管理页时可切回「内置管理」。
5. 在「使用与设置」调整参数、绑定按键或填写内容。以 Qm 双击复读为例，授予绑定和公开聊天权限，给「双击复读」指定空闲键。收到可复读的公开消息后，在一秒内按下、松开、再按下。长按不会复读。
6. 建议先在本地服逐个试用。已发送的聊天、换服和服务器操作无法撤回。练习时服务器时间仍在流逝，必要时可在 F1 输入 `tw_practice_exit` 强制退出本地练习。

## 更新与移除

启用新版前请检查[迁移清单](migration.md)，停用被整合的旧插件，避免重复执行。兼容参数只在确认后导入，按键绑定和私人数据只允许同 ID 单独选择。新版本的权限需要重新确认。

在「权限与数据」管理或撤销授权。禁用会停止运行。要卸载时，先退出客户端，再移走对应脚本。移出脚本不会清空旧存储。

## 关于来源

名称前缀表示参考客户端。这里的脚本通过 TeeWeave 接口独立实现，功能、参数与原项目可能不同。脚本可以读取公开游戏数据和自己的私有存储。公开聊天、操作角色、修改镜头等额外能力请按需授权。

## 在客户端里使用

下图是开发客户端中已完成 F8 绑定的双击复读。左侧搜索和筛选，右侧查看说明、调整参数或撤销权限。测试目录中还安装了验证用插件，列表总数与玩家总包不同。

![双击复读的使用说明、按键和参数](previews/qm.repeat.png)

## 插件与下载

下载本仓库后双击 index.html 可离线检索。点击表中的名称查看用法、参数和权限，也可打开 [CSV 清单](catalog.csv)。

| 插件 | 分类 | 功能 | 单独安装 |
| --- | --- | --- | --- |
| [AClient 材质着色](plugin-guides/aclient.finish.md) | 外观 | 基于角色原色计算粉彩、亮漆、金属、霓虹和哑光效果。亮漆和金属可随运动产生扫光。 | [ZIP](https://github.com/wxj881027/TeeWeave-Mods/releases/download/tw-2927b5e56901c86660022bf2/AClient-finish-1.1.0.zip) |
| [Arghena 弹性尾饰和耳朵](plugin-guides/arghena.accessory.md) | 外观 | 用分段约束模拟摆动惯性、重力和转身。可切换单尾、双耳或双翼，冻结时收紧发光。 | [ZIP](https://github.com/wxj881027/TeeWeave-Mods/releases/download/tw-2927b5e56901c86660022bf2/Arghena-accessory-1.1.0.zip) |
| [Arghena 转向、眼神和弹簧动画](plugin-guides/arghena.animation.md) | 外观 | 让身体贴图按瞄准或移动方向转身，表情切换时先闭眼再睁开。可开启移动时的弹簧形变。 | [ZIP](https://github.com/wxj881027/TeeWeave-Mods/releases/download/tw-2927b5e56901c86660022bf2/Arghena-animation-2.0.0.zip) |
| [Arghena 本地防刷屏](plugin-guides/arghena.auto-shield.md) | 聊天工具 | 根据短时间的连续发言、提及、入队后发言和频繁改名累计分数。达到阈值时限时隐藏公开聊天，可选隐藏表情。 | [ZIP](https://github.com/wxj881027/TeeWeave-Mods/releases/download/tw-2927b5e56901c86660022bf2/Arghena-auto-shield-1.1.0.zip) |
| [Arghena 练习定点移动](plugin-guides/arghena.blink.md) | 练习与保护 | 按住时在地图上预览目标。松开后向已有服务器练习队请求移动至该位置。 | [ZIP](https://github.com/wxj881027/TeeWeave-Mods/releases/download/tw-2927b5e56901c86660022bf2/Arghena-blink-1.1.0.zip) |
| [Arghena 准星轨迹](plugin-guides/arghena.cursor-trail.md) | 世界特效 | 在地图中沿准星路径画出渐细的彩带，按采样时间或累计长度截断。 | [ZIP](https://github.com/wxj881027/TeeWeave-Mods/releases/download/tw-2927b5e56901c86660022bf2/Arghena-cursor-trail-1.1.0.zip) |
| [Arghena 双人枪线与榴弹落点](plugin-guides/arghena.duo-path.md) | 几何辅助 | 同时预览本体和分身的激光反弹、霰弹枪拉力方向及榴弹弹道，独立追踪已射出的榴弹。 | [ZIP](https://github.com/wxj881027/TeeWeave-Mods/releases/download/tw-2927b5e56901c86660022bf2/Arghena-duo-path-1.1.0.zip) |
| [Arghena 蓄力转枪与连转](plugin-guides/arghena.flourish.md) | 外观 | 长按开火让锤子或普通手枪逐渐加速旋转，也可以用独立动作键逐圈加速。松手后收尾。 | [ZIP](https://github.com/wxj881027/TeeWeave-Mods/releases/download/tw-2927b5e56901c86660022bf2/Arghena-flourish-1.1.0.zip) |
| [Arghena 流光轮廓](plugin-guides/arghena.flow-edge.md) | 外观 | 本体和分身的皮肤边缘在两色之间过渡，可追随角色原色、呼吸和扫光。 | [ZIP](https://github.com/wxj881027/TeeWeave-Mods/releases/download/tw-2927b5e56901c86660022bf2/Arghena-flow-edge-1.1.0.zip) |
| [Arghena 地图碰撞网格](plugin-guides/arghena.grid.md) | 地图 | 按 32 个世界单位对齐瓷砖，支持粗分区、范围半径和边界线。 | [ZIP](https://github.com/wxj881027/TeeWeave-Mods/releases/download/tw-2927b5e56901c86660022bf2/Arghena-grid-1.1.0.zip) |
| [Arghena 钩索流光与落点](plugin-guides/arghena.hook.md) | 世界特效 | 沿钩链移动高亮，在钩头后留下渐隐轨迹。瞄准或实际钩中时照亮落点周围的格子或角色。 | [ZIP](https://github.com/wxj881027/TeeWeave-Mods/releases/download/tw-2927b5e56901c86660022bf2/Arghena-hook-2.0.0.zip) |
| [Arghena 驻足星环](plugin-guides/arghena.idle-aura.md) | 世界特效 | 角色停下后逐渐浮现粒子环，移动后淡出。按游戏时间推进，切换控制角色后重新计时。 | [ZIP](https://github.com/wxj881027/TeeWeave-Mods/releases/download/tw-2927b5e56901c86660022bf2/Arghena-idle-aura-1.1.0.zip) |
| [Arghena 换肤即时预览](plugin-guides/arghena.instant-skin.md) | 外观 | 更换本地 0.6 皮肤后，在服务器返回新外观之前先套用已安装的皮肤，同时在角色处扬起烟雾。 | [ZIP](https://github.com/wxj881027/TeeWeave-Mods/releases/download/tw-2927b5e56901c86660022bf2/Arghena-instant-skin-1.1.0.zip) |
| [Arghena 枪口弹道拖尾](plugin-guides/arghena.muzzle-trail.md) | 世界特效 | 按快照与调参区的抛物线重建手枪、散弹枪弹丸尾迹。 | [ZIP](https://github.com/wxj881027/TeeWeave-Mods/releases/download/tw-2927b5e56901c86660022bf2/Arghena-muzzle-trail-1.1.0.zip) |
| [Arghena 分身独立操作](plugin-guides/arghena.partner.md) | 输入控制 | 用独立按键控制未选中的角色移动、跳跃、开火和出钩。可按动作选择同步，也可以锁定瞄准方向。 | [ZIP](https://github.com/wxj881027/TeeWeave-Mods/releases/download/tw-2927b5e56901c86660022bf2/Arghena-partner-1.1.0.zip) |
| [Arghena 快速组队](plugin-guides/arghena.quick-team.md) | 组队与社交 | 按键加入当前队或第一个空队。可带分身，确认入队后再申请锁队。 | [ZIP](https://github.com/wxj881027/TeeWeave-Mods/releases/download/tw-2927b5e56901c86660022bf2/Arghena-quick-team-1.1.0.zip) |
| [Arghena 练习落点自救](plugin-guides/arghena.rescue.md) | 练习与保护 | 练习中冻结后从附近可达的地面寻找落点。找不到地面时，可在上方留出下落空间。 | [ZIP](https://github.com/wxj881027/TeeWeave-Mods/releases/download/tw-2927b5e56901c86660022bf2/Arghena-rescue-1.1.0.zip) |
| [Arghena 地图浮现](plugin-guides/arghena.reveal.md) | 地图 | 进图或重新启用时，角色附近的实体格从中心向外依次浮起、亮边和淡出。 | [ZIP](https://github.com/wxj881027/TeeWeave-Mods/releases/download/tw-2927b5e56901c86660022bf2/Arghena-reveal-1.1.0.zip) |
| [Best 二段跳光环](plugin-guides/best.air-jump.md) | 世界特效 | 检测空中跳跃位的上升沿，脚下的光环向外扩散并淡出。 | [ZIP](https://github.com/wxj881027/TeeWeave-Mods/releases/download/tw-2927b5e56901c86660022bf2/Best-air-jump-1.1.0.zip) |
| [Best 镜头按键](plugin-guides/best.camera.md) | 镜头 | 用按键细调世界相机缩放，旁观时按方向键平移。松开方向键保留偏移，回到角色时复原。 | [ZIP](https://github.com/wxj881027/TeeWeave-Mods/releases/download/tw-2927b5e56901c86660022bf2/Best-camera-2.0.0.zip) |
| [Best 水晶光束](plugin-guides/best.crystal.md) | 世界特效 | 沿激光和散弹枪光束切分交错的水晶棱面，支持色相滚动。 | [ZIP](https://github.com/wxj881027/TeeWeave-Mods/releases/download/tw-2927b5e56901c86660022bf2/Best-crystal-1.1.0.zip) |
| [Best 准星残影](plugin-guides/best.cursor.md) | 世界特效 | 在世界中保留当前武器准星的多帧残影，按时间逐个淡出。 | [ZIP](https://github.com/wxj881027/TeeWeave-Mods/releases/download/tw-2927b5e56901c86660022bf2/Best-cursor-1.1.0.zip) |
| [Best 保留短按](plugin-guides/best.debounce.md) | 输入控制 | 当一次按下和松开发生在同一对输入采样之间时，将动作补入下一次采样。长按仍由玩家控制。 | [ZIP](https://github.com/wxj881027/TeeWeave-Mods/releases/download/tw-2927b5e56901c86660022bf2/Best-debounce-1.1.0.zip) |
| [Best 角色流光](plugin-guides/best.enchantment.md) | 外观 | 在角色和持有武器的位置绘制移动光纹。皮肤与武器可分别开启，只影响本地画面。 | [ZIP](https://github.com/wxj881027/TeeWeave-Mods/releases/download/tw-2927b5e56901c86660022bf2/Best-enchantment-1.1.0.zip) |
| [Best 限制远处绘制](plugin-guides/best.fps-fog.md) | 画面与声音 | 只提交镜头周围的原版角色、物件、粒子或瓦片。按地图格数或当前视野比例控制范围，缩放不变。 | [ZIP](https://github.com/wxj881027/TeeWeave-Mods/releases/download/tw-2927b5e56901c86660022bf2/Best-fps-fog-1.1.0.zip) |
| [Best 冰冻外观](plugin-guides/best.frozen-skin.md) | 外观 | 冻结时临时使用当前已加载的一套外观，解冻后立即恢复。 | [ZIP](https://github.com/wxj881027/TeeWeave-Mods/releases/download/tw-2927b5e56901c86660022bf2/Best-frozen-skin-1.1.0.zip) |
| [Best 冰层牵引与冻结闪电](plugin-guides/best.frozen.md) | 世界特效 | 用光丝表现与附近冻结格的距离，角色由可移动变为冻结时在冻结点落下闪电。 | [ZIP](https://github.com/wxj881027/TeeWeave-Mods/releases/download/tw-2927b5e56901c86660022bf2/Best-frozen-2.0.0.zip) |
| [Best 锤击弧光](plugin-guides/best.hammer-slash.md) | 世界特效 | 抡锤时按角色瞄准方向画一段有宽度变化的弧光。 | [ZIP](https://github.com/wxj881027/TeeWeave-Mods/releases/download/tw-2927b5e56901c86660022bf2/Best-hammer-slash-1.1.0.zip) |
| [Best 长按自杀](plugin-guides/best.hold-kill.md) | 练习与保护 | 按住专用动作键达到设定时间才请求一次自杀。提前松开、切人、死亡或失去焦点时取消。 | [ZIP](https://github.com/wxj881027/TeeWeave-Mods/releases/download/tw-2927b5e56901c86660022bf2/Best-hold-kill-1.1.0.zip) |
| [Best 钩索与聚能](plugin-guides/best.hook.md) | 世界特效 | 为钩索和抓取点设置风格，按持续抓钩时间蓄力。钩中玩家时可显示套索、脉冲和向自身聚拢的光点。 | [ZIP](https://github.com/wxj881027/TeeWeave-Mods/releases/download/tw-2927b5e56901c86660022bf2/Best-hook-2.0.0.zip) |
| [Best 原版渲染减负](plugin-guides/best.optimizer.md) | 画面与声音 | 可分别跳过原版粒子绘制、地图四边形和高细节图层。提供按帧耗时自动启停的模式。 | [ZIP](https://github.com/wxj881027/TeeWeave-Mods/releases/download/tw-2927b5e56901c86660022bf2/Best-optimizer-1.1.0.zip) |
| [Best 按地图进度投票](plugin-guides/best.progress-vote.md) | 游戏工具 | 分批从起点和终点计算两张距离图。正在跑图且达到设定进度时，才按选择参与换图投票。 | [ZIP](https://github.com/wxj881027/TeeWeave-Mods/releases/download/tw-2927b5e56901c86660022bf2/Best-progress-vote-1.1.0.zip) |
| [Best 只听自己](plugin-guides/best.quiet.md) | 画面与声音 | 过滤其他玩家的钩索附着、锤击和二段跳，保留本体和分身的声音。 | [ZIP](https://github.com/wxj881027/TeeWeave-Mods/releases/download/tw-2927b5e56901c86660022bf2/Best-quiet-1.1.0.zip) |
| [Best 榴弹辉光和爆炸](plugin-guides/best.rockets.md) | 世界特效 | 给飞行中的榴弹叠加可变色辉光，在爆炸点绘制冲击环、闪光和烟灰。可选镜头震动。 | [ZIP](https://github.com/wxj881027/TeeWeave-Mods/releases/download/tw-2927b5e56901c86660022bf2/Best-rockets-2.0.0.zip) |
| [Best 死亡碎裂](plugin-guides/best.shatter.md) | 世界特效 | 把当前皮肤的身体和双脚拆成 13 片，碎片弹开、碰撞、旋转并消散。 | [ZIP](https://github.com/wxj881027/TeeWeave-Mods/releases/download/tw-2927b5e56901c86660022bf2/Best-shatter-1.1.0.zip) |
| [Best Snap Tap](plugin-guides/best.snap-tap.md) | 输入控制 | 左右同时按下时优先最后按下的方向，释放后恢复仍然按住的方向。 | [ZIP](https://github.com/wxj881027/TeeWeave-Mods/releases/download/tw-2927b5e56901c86660022bf2/Best-snap-tap-1.1.0.zip) |
| [Best 动态倾斜镜头](plugin-guides/best.tilt.md) | 镜头 | 随本地角色横向速度平滑倾斜世界，静止时回正。准星跟随投影，HUD 保持水平。 | [ZIP](https://github.com/wxj881027/TeeWeave-Mods/releases/download/tw-2927b5e56901c86660022bf2/Best-tilt-1.1.0.zip) |
| [Best 天气](plugin-guides/best.weather.md) | 世界特效 | 用世界坐标生成雪、斜雨、萤火或浮尘，视角移动时保留景深。 | [ZIP](https://github.com/wxj881027/TeeWeave-Mods/releases/download/tw-2927b5e56901c86660022bf2/Best-weather-1.1.0.zip) |
| [Entity 进服连接分身](plugin-guides/entity.auto-dummy.md) | 游戏工具 | 进入可操作状态后尝试连接一次分身，只连接当前服务器。手动断开后不自动重连。 | [ZIP](https://github.com/wxj881027/TeeWeave-Mods/releases/download/tw-2927b5e56901c86660022bf2/Entity-auto-dummy-1.1.0.zip) |
| [Entity 跟随指定玩家入队](plugin-guides/entity.follow-team.md) | 组队与社交 | 指定的在线玩家加入非公共队伍后，请求加入同一队。手动离队后等对方再次换队。 | [ZIP](https://github.com/wxj881027/TeeWeave-Mods/releases/download/tw-2927b5e56901c86660022bf2/Entity-follow-team-1.1.0.zip) |
| [Entity 冻结自杀](plugin-guides/entity.freeze-kill.md) | 练习与保护 | 持续冻结后代你请求自杀。默认要求已起跑、角色静止且视野内没有队友。可能丢失整场进度。 | [ZIP](https://github.com/wxj881027/TeeWeave-Mods/releases/download/tw-2927b5e56901c86660022bf2/Entity-freeze-kill-1.1.0.zip) |
| [Entity 指定玩家进服私聊](plugin-guides/entity.join-whisper.md) | 聊天工具 | 在指定名字的玩家加入当前服务器时发送一条自定义私聊。 | [ZIP](https://github.com/wxj881027/TeeWeave-Mods/releases/download/tw-2927b5e56901c86660022bf2/Entity-join-whisper-1.1.0.zip) |
| [Entity 物理球](plugin-guides/entity.physics-balls.md) | 世界特效 | 本地模拟会反弹、相撞、受角色推动的球。地图死亡格可清除球，不改变玩家物理。 | [ZIP](https://github.com/wxj881027/TeeWeave-Mods/releases/download/tw-2927b5e56901c86660022bf2/Entity-physics-balls-1.1.0.zip) |
| [Entity 横纵灵敏度](plugin-guides/entity.sensitivity.md) | 输入控制 | 分开调整游戏内横向、纵向鼠标倍率。支持为本体和分身设置不同倍率。 | [ZIP](https://github.com/wxj881027/TeeWeave-Mods/releases/download/tw-2927b5e56901c86660022bf2/Entity-sensitivity-1.1.0.zip) |
| [Entity 缩放跟随](plugin-guides/entity.zoom-follow.md) | 镜头 | 缩放时调整动态镜头的跟随距离，让角色在画面中的相对偏移更稳定。 | [ZIP](https://github.com/wxj881027/TeeWeave-Mods/releases/download/tw-2927b5e56901c86660022bf2/Entity-zoom-follow-1.1.0.zip) |
| [Exora 薄雾与天光](plugin-guides/exora.ambience.md) | 世界特效 | 随时段在世界里投下斜光，低处积雾，雾团错速飘动。可单独调整光束与雾层。 | [ZIP](https://github.com/wxj881027/TeeWeave-Mods/releases/download/tw-2927b5e56901c86660022bf2/Exora-ambience-1.1.0.zip) |
| [Exora 弹丸尾迹与命中特效](plugin-guides/exora.ammo.md) | 世界特效 | 根据弹丸起点、速度和曲率计算尾迹，在墙面附近的弹丸和激光终点绘制弹孔、闪光和反弹火星。 | [ZIP](https://github.com/wxj881027/TeeWeave-Mods/releases/download/tw-2927b5e56901c86660022bf2/Exora-ammo-2.0.0.zip) |
| [Exora 传送、检查点和重生特效](plugin-guides/exora.arrivals.md) | 世界特效 | 传送入口、出口、检查点和重生位置出现多层光环。死亡时可选灵魂、爱心、像素或闪电。 | [ZIP](https://github.com/wxj881027/TeeWeave-Mods/releases/download/tw-2927b5e56901c86660022bf2/Exora-arrivals-2.0.0.zip) |
| [Exora 披风与围巾](plugin-guides/exora.cloth.md) | 外观 | 用同一套布料模拟绘制披风和围巾。两件饰品分别响应角色转向、跳跃、钩索和风力。 | [ZIP](https://github.com/wxj881027/TeeWeave-Mods/releases/download/tw-2927b5e56901c86660022bf2/Exora-cloth-2.0.0.zip) |
| [Exora 上次死亡落点](plugin-guides/exora.death-marker.md) | 几何辅助 | 在世界内标出上次死亡地点的十字与脉冲光环。主身和分身分别记录。 | [ZIP](https://github.com/wxj881027/TeeWeave-Mods/releases/download/tw-2927b5e56901c86660022bf2/Exora-death-marker-1.1.0.zip) |
| [Exora 起跳、落地和步尘](plugin-guides/exora.motion.md) | 世界特效 | 起跳时弹出光环或星火，落地按坠落速度展开冲击环，跑过地面时扬起烟尘。 | [ZIP](https://github.com/wxj881027/TeeWeave-Mods/releases/download/tw-2927b5e56901c86660022bf2/Exora-motion-2.0.0.zip) |
| [Exora 拾取物光晕](plugin-guides/exora.pickups.md) | 世界特效 | 按种类给爱心、护甲、武器和忍者道具增加呼吸光与上升星点。 | [ZIP](https://github.com/wxj881027/TeeWeave-Mods/releases/download/tw-2927b5e56901c86660022bf2/Exora-pickups-1.1.0.zip) |
| [Fog 环境光影](plugin-guides/fog.lighting.md) | 地图 | 把墙角遮蔽、昼夜调色、贴墙阴影、地形微光和随身灯组合成地图光影。保留聊天和 HUD。 | [ZIP](https://github.com/wxj881027/TeeWeave-Mods/releases/download/tw-2927b5e56901c86660022bf2/Fog-lighting-2.0.0.zip) |
| [Fog 扬尘、足印与风线](plugin-guides/fog.movement.md) | 世界特效 | 起跳、落地或急停时扬尘，跑步交替留下左右足印，高速移动时沿运动反方向拉出风线。 | [ZIP](https://github.com/wxj881027/TeeWeave-Mods/releases/download/tw-2927b5e56901c86660022bf2/Fog-movement-2.0.0.zip) |
| [Fog 角色事件粒子](plugin-guides/fog.particles.md) | 世界特效 | 冻结时长出冰棱，解冻时滴水。钩索命中产生火花，死亡时扬起余烬，终点或生日事件落下纸花。 | [ZIP](https://github.com/wxj881027/TeeWeave-Mods/releases/download/tw-2927b5e56901c86660022bf2/Fog-particles-2.0.0.zip) |
| [Fusion 黑霜碎晶](plugin-guides/fusion.black-frost.md) | 世界特效 | 深色晶片在身边交错公转，快速移动时向后偏移。可设置常驻或只在冻结时出现。 | [ZIP](https://github.com/wxj881027/TeeWeave-Mods/releases/download/tw-2927b5e56901c86660022bf2/Fusion-black-frost-1.1.0.zip) |
| [Fusion 日蚀羽翼](plugin-guides/fusion.eclipse.md) | 世界特效 | 身后展开分层羽翼，沿光环升起火星。运动时羽片随速度收拢，光环带有跟随延迟。 | [ZIP](https://github.com/wxj881027/TeeWeave-Mods/releases/download/tw-2927b5e56901c86660022bf2/Fusion-eclipse-1.1.0.zip) |
| [Fusion 皮肤光谱](plugin-guides/fusion.gradient.md) | 外观 | 用两端颜色给身体贴图染色，可同步脚部色彩和身后光晕。 | [ZIP](https://github.com/wxj881027/TeeWeave-Mods/releases/download/tw-2927b5e56901c86660022bf2/Fusion-gradient-1.1.0.zip) |
| [Fusion 果冻飞宠](plugin-guides/fusion.pixie.md) | 世界特效 | 一只会扇翅的小精灵绕身飞行，遇墙反弹。与其他角色接触会被弹开，收缩后恢复。 | [ZIP](https://github.com/wxj881027/TeeWeave-Mods/releases/download/tw-2927b5e56901c86660022bf2/Fusion-pixie-1.1.0.zip) |
| [Fusion 随动触须](plugin-guides/fusion.tentacles.md) | 世界特效 | 触须在静止时缓慢摆动，移动时向身后聚拢，出钩时其中一根延伸到钩尖。 | [ZIP](https://github.com/wxj881027/TeeWeave-Mods/releases/download/tw-2927b5e56901c86660022bf2/Fusion-tentacles-1.1.0.zip) |
| [Fusion 视野入场动画](plugin-guides/fusion.tile-entry.md) | 地图 | 镜头移动或缩放时，对刚进入视野的实体格做淡入、错码或拼合动画。 | [ZIP](https://github.com/wxj881027/TeeWeave-Mods/releases/download/tw-2927b5e56901c86660022bf2/Fusion-tile-entry-1.1.0.zip) |
| [Fusion 指向格描边](plugin-guides/fusion.under-cursor.md) | 几何辅助 | 给准星指向的地图格加边框。可以只标实体、特别标出危险格、填充或加柔光。 | [ZIP](https://github.com/wxj881027/TeeWeave-Mods/releases/download/tw-2927b5e56901c86660022bf2/Fusion-under-cursor-1.1.0.zip) |
| [GClient 选择性隐藏枪口闪光](plugin-guides/gclient.muzzle.md) | 画面与声音 | 只关闭指定玩家和武器的枪口精灵，保留弹丸、锤击和其他原版特效。 | [ZIP](https://github.com/wxj881027/TeeWeave-Mods/releases/download/tw-2927b5e56901c86660022bf2/GClient-muzzle-1.1.0.zip) |
| [Just 冲击波与震动](plugin-guides/just.impact.md) | 世界特效 | 锤击、爆炸或高速撞墙时画出扩散的冲击波和余烬，附近撞击可以带动镜头短暂震动。 | [ZIP](https://github.com/wxj881027/TeeWeave-Mods/releases/download/tw-2927b5e56901c86660022bf2/Just-impact-2.0.0.zip) |
| [Just 冻结轨迹和失误热区](plugin-guides/just.mistakes.md) | 几何辅助 | 入水时保留之前的移动路径、起跳位置和出钩线。把反复冻结或死亡的位置叠加成热区。 | [ZIP](https://github.com/wxj881027/TeeWeave-Mods/releases/download/tw-2927b5e56901c86660022bf2/Just-mistakes-2.0.0.zip) |
| [Just 传送门涡旋](plugin-guides/just.portals.md) | 世界特效 | 角色附近的传送入口、出口、检查点和终点显现旋转光环与上升的微粒。 | [ZIP](https://github.com/wxj881027/TeeWeave-Mods/releases/download/tw-2927b5e56901c86660022bf2/Just-portals-1.1.0.zip) |
| [Just 弹性钩绳](plugin-guides/just.rope.md) | 世界特效 | 用固定步长的 Verlet 约束模拟绳索松弛、甩动、抓紧与松钩回弹，角色和钩尖仍走原版物理。 | [ZIP](https://github.com/wxj881027/TeeWeave-Mods/releases/download/tw-2927b5e56901c86660022bf2/Just-rope-1.1.0.zip) |
| [Just 开关与门的连线](plugin-guides/just.switch-lines.md) | 几何辅助 | 按编号匹配开关与门、激光和其他机关。开启与关闭使用两种颜色，光点从开关流向目标。 | [ZIP](https://github.com/wxj881027/TeeWeave-Mods/releases/download/tw-2927b5e56901c86660022bf2/Just-switch-lines-1.1.0.zip) |
| [Qm 自动接受组队邀请](plugin-guides/qm.accept-invite.md) | 组队与社交 | 收到有效的服务器邀请时请求加入该队。默认只在公共队时接受。 | [ZIP](https://github.com/wxj881027/TeeWeave-Mods/releases/download/tw-2927b5e56901c86660022bf2/Qm-accept-invite-1.1.0.zip) |
| [Qm 皮肤描边、变色和形变](plugin-guides/qm.appearance.md) | 外观 | 给皮肤原轮廓描边，为身体与脚部循环着色，角色加速或撞击时产生果冻形变。 | [ZIP](https://github.com/wxj881027/TeeWeave-Mods/releases/download/tw-2927b5e56901c86660022bf2/Qm-appearance-2.0.0.zip) |
| [Qm 游戏宽高比](plugin-guides/qm.aspect.md) | 镜头 | 把地图、角色和几何辅助按选定比例映射到当前窗口。可用预设、百分比或精确分数。 | [ZIP](https://github.com/wxj881027/TeeWeave-Mods/releases/download/tw-2927b5e56901c86660022bf2/Qm-aspect-1.1.0.zip) |
| [Qm 自动锁队](plugin-guides/qm.auto-lock.md) | 组队与社交 | 加入有效队伍后计时，对同一个队伍只锁一次。离队、换队和断开会取消待处理请求。 | [ZIP](https://github.com/wxj881027/TeeWeave-Mods/releases/download/tw-2927b5e56901c86660022bf2/Qm-auto-lock-1.1.0.zip) |
| [Qm 暂离与屏蔽回复](plugin-guides/qm.auto-reply.md) | 聊天工具 | 公开聊天提及自己时，私聊回复屏蔽的玩家或在切到后台时说明暂离。 | [ZIP](https://github.com/wxj881027/TeeWeave-Mods/releases/download/tw-2927b5e56901c86660022bf2/Qm-auto-reply-1.1.0.zip) |
| [Qm 准星范围](plugin-guides/qm.bounds.md) | 输入控制 | 把游戏中的相对鼠标移动限制在画面矩形或正方形内。可缩小范围。 | [ZIP](https://github.com/wxj881027/TeeWeave-Mods/releases/download/tw-2927b5e56901c86660022bf2/Qm-bounds-1.1.0.zip) |
| [Qm 速度与旁观镜头](plugin-guides/qm.camera.md) | 镜头 | 镜头随运动方向偏移，高速时逐渐拉远。旁观时可平滑跟随目标，长距离跳转直接重置。 | [ZIP](https://github.com/wxj881027/TeeWeave-Mods/releases/download/tw-2927b5e56901c86660022bf2/Qm-camera-2.0.0.zip) |
| [Qm 聊天记录归档](plugin-guides/qm.chat-log.md) | 游戏工具 | 按本地日期保存已显示的玩家消息。默认只存公开聊天，队聊和私聊需要独立授权并打开开关。 | [ZIP](https://github.com/wxj881027/TeeWeave-Mods/releases/download/tw-2927b5e56901c86660022bf2/Qm-chat-log-1.1.0.zip) |
| [Qm 检查点指引](plugin-guides/qm.checkpoint-guide.md) | 几何辅助 | 搜索附近未取得的传送检查点，在地图上画出可通行的折线路径。靠近回传格时改变线色。 | [ZIP](https://github.com/wxj881027/TeeWeave-Mods/releases/download/tw-2927b5e56901c86660022bf2/Qm-checkpoint-guide-1.1.0.zip) |
| [Qm 分身上锤](plugin-guides/qm.deepfly.md) | 输入控制 | DF 跟随受控角色开火，HDF 单独按键触发分身锤，不写入原有绑定。 | [ZIP](https://github.com/wxj881027/TeeWeave-Mods/releases/download/tw-2927b5e56901c86660022bf2/Qm-deepfly-1.1.0.zip) |
| [Qm 分频道聊天草稿](plugin-guides/qm.drafts.md) | 聊天工具 | 用 Esc 收起聊天时，在客户端内存中按本体、分身、公聊和队聊分别保留草稿。 | [ZIP](https://github.com/wxj881027/TeeWeave-Mods/releases/download/tw-2927b5e56901c86660022bf2/Qm-drafts-1.1.0.zip) |
| [Qm 分身距离线](plugin-guides/qm.dummy-link.md) | 几何辅助 | 在主身和分身之间画线，两个连接不在同一片可见区域时改用各自的快照。 | [ZIP](https://github.com/wxj881027/TeeWeave-Mods/releases/download/tw-2927b5e56901c86660022bf2/Qm-dummy-link-1.1.0.zip) |
| [Qm 双人练习救援](plugin-guides/qm.duo-rescue.md) | 练习与保护 | 仅在服务器明确标记的两人练习队中，两人持续冻结后各请求一次 /r。队中有其他玩家时暂停。 | [ZIP](https://github.com/wxj881027/TeeWeave-Mods/releases/download/tw-2927b5e56901c86660022bf2/Qm-duo-rescue-1.1.0.zip) |
| [Qm 表情弹道](plugin-guides/qm.emote-shot.md) | 世界特效 | 把游戏中出现的表情沿瞄准方向发射出去，带重力、旋转、淡出、阴影和可选碰撞。 | [ZIP](https://github.com/wxj881027/TeeWeave-Mods/releases/download/tw-2927b5e56901c86660022bf2/Qm-emote-shot-1.1.0.zip) |
| [Qm 画面和音效过滤](plugin-guides/qm.focus.md) | 画面与声音 | 分别隐藏跳跃、冻结、锤击等原版特效，按类别静音武器、角色和地图音效。 | [ZIP](https://github.com/wxj881027/TeeWeave-Mods/releases/download/tw-2927b5e56901c86660022bf2/Qm-focus-2.0.0.zip) |
| [Qm 跨服跟随](plugin-guides/qm.follow.md) | 组队与社交 | 持续跟随选定玩家到公开服，换服会中断本局并断开分身。查不到唯一目标、满服或密码服时等待。 | [ZIP](https://github.com/wxj881027/TeeWeave-Mods/releases/download/tw-2927b5e56901c86660022bf2/Qm-follow-1.1.0.zip) |
| [Qm 冻结通知动作](plugin-guides/qm.freeze-chat.md) | 聊天工具 | 进入冻结时按概率发送自定义公开消息或游戏表情。每次连续冻结最多一次。 | [ZIP](https://github.com/wxj881027/TeeWeave-Mods/releases/download/tw-2927b5e56901c86660022bf2/Qm-freeze-chat-1.1.0.zip) |
| [Qm 碰撞、弹道与爆炸范围](plugin-guides/qm.geometry.md) | 几何辅助 | 标出角色碰撞、冻结与死亡采样点、锤击和拾取范围，预览武器弹道、激光反弹、忍者路径和爆炸内外圈。 | [ZIP](https://github.com/wxj881027/TeeWeave-Mods/releases/download/tw-2927b5e56901c86660022bf2/Qm-geometry-2.0.0.zip) |
| [Qm Gores 落水求救](plugin-guides/qm.gores-rescue.md) | 聊天工具 | 受控角色连续冻结后，向最近的未冻队友私聊一次。每次落水只选择一次接收人。 | [ZIP](https://github.com/wxj881027/TeeWeave-Mods/releases/download/tw-2927b5e56901c86660022bf2/Qm-gores-rescue-1.1.0.zip) |
| [Qm Gores 切锤](plugin-guides/qm.gores.md) | 输入控制 | 开火时切锤，松开后恢复手枪或原先的武器。手动切换优先。 | [ZIP](https://github.com/wxj881027/TeeWeave-Mods/releases/download/tw-2927b5e56901c86660022bf2/Qm-gores-1.1.0.zip) |
| [Qm 好友进服问候](plugin-guides/qm.greet.md) | 聊天工具 | 只对进入同服的新好友发送问候，跳过初始名单和自己的分身。 | [ZIP](https://github.com/wxj881027/TeeWeave-Mods/releases/download/tw-2927b5e56901c86660022bf2/Qm-greet-1.1.0.zip) |
| [Qm 访客统一外观](plugin-guides/qm.guest-skins.md) | 外观 | 仅在当前主世界中把非好友换为同一个本地皮肤。可选择保留好友或同队玩家的外观。 | [ZIP](https://github.com/wxj881027/TeeWeave-Mods/releases/download/tw-2927b5e56901c86660022bf2/Qm-guest-skins-1.1.0.zip) |
| [Qm 锤击换肤](plugin-guides/qm.hammer-skin.md) | 外观 | 锤中另一名可见玩家后，在本地借用对方已加载的皮肤。离开、切图或停用时复原。 | [ZIP](https://github.com/wxj881027/TeeWeave-Mods/releases/download/tw-2927b5e56901c86660022bf2/Qm-hammer-skin-1.1.0.zip) |
| [Qm 受击随机表情](plugin-guides/qm.hit-emote.md) | 组队与社交 | 检测到其他玩家锤击，或附近同时出现爆炸和受伤事件时，在游戏里发送随机表情。 | [ZIP](https://github.com/wxj881027/TeeWeave-Mods/releases/download/tw-2927b5e56901c86660022bf2/Qm-hit-emote-1.1.0.zip) |
| [Qm 钩线落点](plugin-guides/qm.hook-guide.md) | 几何辅助 | 沿瞄准方向查询钩墙、禁钩墙、钩传送门与可交互角色，分别着色。 | [ZIP](https://github.com/wxj881027/TeeWeave-Mods/releases/download/tw-2927b5e56901c86660022bf2/Qm-hook-guide-1.1.0.zip) |
| [Qm 地图画笔](plugin-guides/qm.ink.md) | 游戏工具 | 直接在地图背景画路线、擦除整笔或撤销。可用插件私有空间按地图内容自动存取。 | [ZIP](https://github.com/wxj881027/TeeWeave-Mods/releases/download/tw-2927b5e56901c86660022bf2/Qm-ink-1.1.0.zip) |
| [Qm 关键词自动回复](plugin-guides/qm.keyword.md) | 聊天工具 | 收到指定的公开关键词后私聊回复。按完整消息、前缀或字面量包含匹配，不处理私信、服务器消息和自己的发言。 | [ZIP](https://github.com/wxj881027/TeeWeave-Mods/releases/download/tw-2927b5e56901c86660022bf2/Qm-keyword-1.1.0.zip) |
| [Qm 起跑防误杀](plugin-guides/qm.kill-guard.md) | 练习与保护 | 起跑后可拦截 kill。连续确认只计算不同时刻的按压，换图或切换角色后重置。 | [ZIP](https://github.com/wxj881027/TeeWeave-Mods/releases/download/tw-2927b5e56901c86660022bf2/Qm-kill-guard-1.1.0.zip) |
| [Qm 脉冲激光](plugin-guides/qm.laser.md) | 世界特效 | 给当前连接快照中的激光加发光边缘、明亮内芯和可选的圆头。 | [ZIP](https://github.com/wxj881027/TeeWeave-Mods/releases/download/tw-2927b5e56901c86660022bf2/Qm-laser-1.1.0.zip) |
| [Qm 地图投票](plugin-guides/qm.map-vote.md) | 游戏工具 | 跑图达到指定时间后参与换图投票，跳过已知的自己、好友和队友。 | [ZIP](https://github.com/wxj881027/TeeWeave-Mods/releases/download/tw-2927b5e56901c86660022bf2/Qm-map-vote-1.1.0.zip) |
| [Qm 只看相关聊天](plugin-guides/qm.mentions.md) | 聊天工具 | 隐藏其他玩家没有提到自己的公开消息。可同时保留分身、好友或额外称呼。 | [ZIP](https://github.com/wxj881027/TeeWeave-Mods/releases/download/tw-2927b5e56901c86660022bf2/Qm-mentions-1.1.0.zip) |
| [Qm 动态机关实体](plugin-guides/qm.moving.md) | 地图 | 在实体层中还原带机关标记的移动四边形。冻结、解冻、死亡、停止和可钩性分色，跟随原图的包络和视差。 | [ZIP](https://github.com/wxj881027/TeeWeave-Mods/releases/download/tw-2927b5e56901c86660022bf2/Qm-moving-1.1.0.zip) |
| [Qm 立体背景粒子](plugin-guides/qm.particles-3d.md) | 世界特效 | 在地图背景前投影旋转线框。八种造型可单独使用或混合，支持景深、排斥、互撞、微光、拖尾和闪烁。 | [ZIP](https://github.com/wxj881027/TeeWeave-Mods/releases/download/tw-2927b5e56901c86660022bf2/Qm-particles-3d-1.1.0.zip) |
| [Qm 暂停角色淡化](plugin-guides/qm.pause-fade.md) | 外观 | 按暂停角色的中心和四角采样地图，降低危险区域内暂停角色的原有不透明度。 | [ZIP](https://github.com/wxj881027/TeeWeave-Mods/releases/download/tw-2927b5e56901c86660022bf2/Qm-pause-fade-1.1.0.zip) |
| [Qm 跟随宠物](plugin-guides/qm.pet.md) | 世界特效 | 跟随角色的悬浮宠物，有弹性、惯性和可选的墙面碰撞。可随角色改变眼神和表情。 | [ZIP](https://github.com/wxj881027/TeeWeave-Mods/releases/download/tw-2927b5e56901c86660022bf2/Qm-pet-1.1.0.zip) |
| [Qm 本地练习](plugin-guides/qm.practice.md) | 练习与保护 | 在隔离的练习世界控制角色、双人换手、试武器、存点、回点或向瞄准方向移动。真实服务器时间继续。 | [ZIP](https://github.com/wxj881027/TeeWeave-Mods/releases/download/tw-2927b5e56901c86660022bf2/Qm-practice-1.1.0.zip) |
| [Qm 恰分邀请](plugin-guides/qm.qiafen.md) | 聊天工具 | 匹配公开聊天中的完整恰分邀请后，用选定的本体或分身私聊回复。可额外授权临时给名字加「恰」。 | [ZIP](https://github.com/wxj881027/TeeWeave-Mods/releases/download/tw-2927b5e56901c86660022bf2/Qm-qiafen-1.1.0.zip) |
| [Qm 练习录制与双人幽灵](plugin-guides/qm.recorder.md) | 练习与保护 | 按键录制本体和分身的位置、武器、钩线与冻结，暂停后可续录，保存后在同一地图用半透明角色回看。 | [ZIP](https://github.com/wxj881027/TeeWeave-Mods/releases/download/tw-2927b5e56901c86660022bf2/Qm-recorder-1.1.0.zip) |
| [Qm 双击复读](plugin-guides/qm.repeat.md) | 聊天工具 | 在设定时间内按两次绑定键，复读最近一条公开聊天。跳过私聊、队聊、命令和过期内容。 | [ZIP](https://github.com/wxj881027/TeeWeave-Mods/releases/download/tw-2927b5e56901c86660022bf2/Qm-repeat-1.1.0.zip) |
| [Qm 锤醒响应](plugin-guides/qm.resume.md) | 游戏工具 | 共用一次锤醒判断，按需收起聊天、切到被救的分身或退出旁观。三种响应独立授权。 | [ZIP](https://github.com/wxj881027/TeeWeave-Mods/releases/download/tw-2927b5e56901c86660022bf2/Qm-resume-2.0.0.zip) |
| [Qm 加速带反穿指引](plugin-guides/qm.reverse.md) | 几何辅助 | 合并连续同向加速格，沿反穿方向画箭头。用当前轴向速度和分区调参估计沿通道通过的可能性。 | [ZIP](https://github.com/wxj881027/TeeWeave-Mods/releases/download/tw-2927b5e56901c86660022bf2/Qm-reverse-1.1.0.zip) |
| [Qm 对手过滤](plugin-guides/qm.rivals.md) | 聊天工具 | 按私有名单或已标为对手的玩家过滤公开聊天。可选将这些玩家换为本地默认皮肤。 | [ZIP](https://github.com/wxj881027/TeeWeave-Mods/releases/download/tw-2927b5e56901c86660022bf2/Qm-rivals-1.1.0.zip) |
| [Qm 换肤过渡](plugin-guides/qm.skin-transition.md) | 外观 | 观察服务器公布的皮肤名称和配色变化，为本地显示的角色加上淡入、弹性缩放或闪色过渡。 | [ZIP](https://github.com/wxj881027/TeeWeave-Mods/releases/download/tw-2927b5e56901c86660022bf2/Qm-skin-transition-1.1.0.zip) |
| [Qm 本体和分身皮肤轮换](plugin-guides/qm.skins.md) | 外观 | 本体和分身分别维护轮换顺序。可按玩家名字借用当前皮肤，或者额外授权使用本地皮肤库。 | [ZIP](https://github.com/wxj881027/TeeWeave-Mods/releases/download/tw-2927b5e56901c86660022bf2/Qm-skins-1.1.0.zip) |
| [Qm 出生选枪](plugin-guides/qm.spawn-weapon.md) | 输入控制 | 首次出生或确认死亡重生时选择已有武器。切换角色、手动换枪或按住开火会终止这次请求。 | [ZIP](https://github.com/wxj881027/TeeWeave-Mods/releases/download/tw-2927b5e56901c86660022bf2/Qm-spawn-weapon-1.1.0.zip) |
| [Qm 双人分队](plugin-guides/qm.split.md) | 组队与社交 | 按键让本体和分身分入两个空闲队，再按一次请求恢复之前的队伍。 | [ZIP](https://github.com/wxj881027/TeeWeave-Mods/releases/download/tw-2927b5e56901c86660022bf2/Qm-split-1.1.0.zip) |
| [Qm 风格拖尾](plugin-guides/qm.stylized-trail.md) | 世界特效 | 按移动距离排布漫画笔锋、魔法双带、像素格、极光、墨迹、烈焰、星尘或黑闪，支持多角色。 | [ZIP](https://github.com/wxj881027/TeeWeave-Mods/releases/download/tw-2927b5e56901c86660022bf2/Qm-stylized-trail-1.1.0.zip) |
| [Qm 实体层动态轮廓](plugin-guides/qm.surfaces.md) | 地图 | 按实体类别拼合外沿，支持圆角、延伸地图边缘、渐变辉光和沿墙脉冲，底色和边框可分别自定义。 | [ZIP](https://github.com/wxj881027/TeeWeave-Mods/releases/download/tw-2927b5e56901c86660022bf2/Qm-surfaces-1.1.0.zip) |
| [Qm 队伍光晕](plugin-guides/qm.team-glow.md) | 世界特效 | 根据 DDTeam 队伍编号为角色绘制不同颜色的渐隐光晕，可单独设置零队。 | [ZIP](https://github.com/wxj881027/TeeWeave-Mods/releases/download/tw-2927b5e56901c86660022bf2/Qm-team-glow-1.1.0.zip) |
| [Qm 水中卡锤高亮](plugin-guides/qm.water-hammer.md) | 外观 | 冻结时按住锤或钩会给角色染色。其他玩家只使用已经收到的近几帧队友输入。 | [ZIP](https://github.com/wxj881027/TeeWeave-Mods/releases/download/tw-2927b5e56901c86660022bf2/Qm-water-hammer-1.1.0.zip) |
| [Qm 换枪与装填动画](plugin-guides/qm.weapon-motion.md) | 外观 | 切换武器时滑入并旋转，霰弹、榴弹和激光开火后按概率翻转。两种动画重叠时合并位移和角度。 | [ZIP](https://github.com/wxj881027/TeeWeave-Mods/releases/download/tw-2927b5e56901c86660022bf2/Qm-weapon-motion-2.0.0.zip) |
| [Qm 聊天过滤](plugin-guides/qm.word-filter.md) | 聊天工具 | 在本地筛选其他玩家的公开聊天。按字面词表隐藏或遮盖内容，也能用正则表达式隐藏或仅保留命中的整条消息。 | [ZIP](https://github.com/wxj881027/TeeWeave-Mods/releases/download/tw-2927b5e56901c86660022bf2/Qm-word-filter-2.0.0.zip) |
| [Qm 危险区和调参区着色](plugin-guides/qm.zones.md) | 地图 | 按类别标记死亡、冻结、传送、停止器与开关，按编号给调参区着色或描边。 | [ZIP](https://github.com/wxj881027/TeeWeave-Mods/releases/download/tw-2927b5e56901c86660022bf2/Qm-zones-2.0.0.zip) |
| [Rushie 45 度瞄准](plugin-guides/rushie.angles.md) | 输入控制 | 按下指定动作后将出手方向对齐到最近的角度，保留原鼠标距离。 | [ZIP](https://github.com/wxj881027/TeeWeave-Mods/releases/download/tw-2927b5e56901c86660022bf2/Rushie-angles-1.1.0.zip) |
| [Rushie 武器音量](plugin-guides/rushie.gun-volume.md) | 画面与声音 | 单独调低开火和命中音量，保留界面和聊天提示。 | [ZIP](https://github.com/wxj881027/TeeWeave-Mods/releases/download/tw-2927b5e56901c86660022bf2/Rushie-gun-volume-1.1.0.zip) |
| [Rushie 钩键带锤](plugin-guides/rushie.hook-fly.md) | 输入控制 | 出钩同时让分身锤向受控角色。使用实际钩动作，兼容玩家改键。 | [ZIP](https://github.com/wxj881027/TeeWeave-Mods/releases/download/tw-2927b5e56901c86660022bf2/Rushie-hook-fly-1.1.0.zip) |
| [Rushie 隐藏冻结雪花](plugin-guides/rushie.no-flakes.md) | 画面与声音 | 只取消选定角色周围的冻结雪花，保留冰冻状态和其他特效。 | [ZIP](https://github.com/wxj881027/TeeWeave-Mods/releases/download/tw-2927b5e56901c86660022bf2/Rushie-no-flakes-1.1.0.zip) |
| [Rushie 低灵敏度切换](plugin-guides/rushie.precision.md) | 输入控制 | 按下动作键后降低鼠标移动倍率，可以按住或切换使用。 | [ZIP](https://github.com/wxj881027/TeeWeave-Mods/releases/download/tw-2927b5e56901c86660022bf2/Rushie-precision-1.1.0.zip) |
| [Tater 终点临时改名](plugin-guides/tater.finish-name.md) | 游戏工具 | 本体或分身接近终点时，临时切换到玩家自己填写的公开名字。仅支持 0.6。 | [ZIP](https://github.com/wxj881027/TeeWeave-Mods/releases/download/tw-2927b5e56901c86660022bf2/Tater-finish-name-1.1.0.zip) |
| [Tater 随身旗帜](plugin-guides/tater.flag.md) | 外观 | 在角色身后绘制随速度飘动的本地旗帜，支持红、蓝两队和按跑图队伍着色。 | [ZIP](https://github.com/wxj881027/TeeWeave-Mods/releases/download/tw-2927b5e56901c86660022bf2/Tater-flag-1.1.0.zip) |
| [Tater 快照残影](plugin-guides/tater.ghost.md) | 几何辅助 | 将服务器快照位置与当前渲染位置叠放，可使用圆圈或已加载皮肤。可选择强调服务器位置。 | [ZIP](https://github.com/wxj881027/TeeWeave-Mods/releases/download/tw-2927b5e56901c86660022bf2/Tater-ghost-1.1.0.zip) |
| [Tater 武器与角色外观](plugin-guides/tater.look.md) | 外观 | 按角色调整武器贴图、锤子位置、冻结时的武士刀、武器与钩的颜色、角色大小和脚部颜色。 | [ZIP](https://github.com/wxj881027/TeeWeave-Mods/releases/download/tw-2927b5e56901c86660022bf2/Tater-look-2.0.0.zip) |
| [Tater 地图边界描线](plugin-guides/tater.outline.md) | 地图 | 给实体墙、禁钩墙、冻结、解冻、死亡和传送区域描外轮廓，自动拼接相邻格子。 | [ZIP](https://github.com/wxj881027/TeeWeave-Mods/releases/download/tw-2927b5e56901c86660022bf2/Tater-outline-1.1.0.zip) |
| [Tater 角色拖尾](plugin-guides/tater.trail.md) | 世界特效 | 按固定时间间隔记录角色轨迹，支持渐隐、收尖、跟随角色颜色、速度分色和随机色。 | [ZIP](https://github.com/wxj881027/TeeWeave-Mods/releases/download/tw-2927b5e56901c86660022bf2/Tater-trail-1.1.0.zip) |
| [Tater 排球外观](plugin-guides/tater.volleyball.md) | 外观 | 在排球地图将冻结角色换成随速度旋转的分色排球，可选全部地图开启。 | [ZIP](https://github.com/wxj881027/TeeWeave-Mods/releases/download/tw-2927b5e56901c86660022bf2/Tater-volleyball-1.1.0.zip) |
| [Waesta 边缘平衡](plugin-guides/waesta.balance.md) | 输入控制 | 按住时在附近寻找平台左右边缘，用水平输入减速并靠近设定的站位偏移。 | [ZIP](https://github.com/wxj881027/TeeWeave-Mods/releases/download/tw-2927b5e56901c86660022bf2/Waesta-balance-1.1.0.zip) |
| [Waesta 急停与反甩](plugin-guides/waesta.brake.md) | 输入控制 | 按住动作键并松开方向时，根据地面和空中加速度反向制动。可切换到只处理高速横向甩出的模式。 | [ZIP](https://github.com/wxj881027/TeeWeave-Mods/releases/download/tw-2927b5e56901c86660022bf2/Waesta-brake-1.1.0.zip) |
| [Waesta 按住连发](plugin-guides/waesta.fire.md) | 输入控制 | 按住自定义动作键持续开火，或按设定的 Tick 间隔重复按下。松开、换图或失焦停止。 | [ZIP](https://github.com/wxj881027/TeeWeave-Mods/releases/download/tw-2927b5e56901c86660022bf2/Waesta-fire-1.1.0.zip) |
| [Waesta 近身锤击](plugin-guides/waesta.hammer.md) | 输入控制 | 按住时，对当前朝向可锤到的队友请求锤击。默认只对冻结角色生效，可选自动朝向。 | [ZIP](https://github.com/wxj881027/TeeWeave-Mods/releases/download/tw-2927b5e56901c86660022bf2/Waesta-hammer-1.1.0.zip) |
| [Waesta 挂钩悬停](plugin-guides/waesta.hang.md) | 输入控制 | 按住动作键记录高度。下落时向上方可钩墙面出钩，上升到目标高度时松钩。可选固定挂住。 | [ZIP](https://github.com/wxj881027/TeeWeave-Mods/releases/download/tw-2927b5e56901c86660022bf2/Waesta-hang-1.1.0.zip) |
| [Waesta 落地连跳](plugin-guides/waesta.jump.md) | 输入控制 | 按住动作键时落地发出一次跳跃，提供静止和水平速度条件。 | [ZIP](https://github.com/wxj881027/TeeWeave-Mods/releases/download/tw-2927b5e56901c86660022bf2/Waesta-jump-1.1.0.zip) |
| [Waesta 移动路径预览](plugin-guides/waesta.path.md) | 几何辅助 | 用独立角色核心预演接下来几步，落地处和冻结、死亡、传送、加速格有不同几何标记。也可以看其他玩家维持当前方向的估算路径。 | [ZIP](https://github.com/wxj881027/TeeWeave-Mods/releases/download/tw-2927b5e56901c86660022bf2/Waesta-path-1.1.0.zip) |
| [Waesta 持续重钩](plugin-guides/waesta.rehook.md) | 输入控制 | 按住动作键并持续按钩，在钩索自动断开后短暂松钩，随后重试原方向或附近可钩墙面。 | [ZIP](https://github.com/wxj881027/TeeWeave-Mods/releases/download/tw-2927b5e56901c86660022bf2/Waesta-rehook-1.1.0.zip) |
| [Waesta 冻结与死亡格避险](plugin-guides/waesta.safety.md) | 输入控制 | 按住动作键时对比短程路径，危险时才尝试刹车、反向、跳跃或收钩。可选仅标记危险点。 | [ZIP](https://github.com/wxj881027/TeeWeave-Mods/releases/download/tw-2927b5e56901c86660022bf2/Waesta-safety-1.1.0.zip) |

## 可选插件和开发示例

玩家总包只含上面的玩法、工具和世界特效。以下 7 个选装脚本可[整包下载](https://github.com/wxj881027/TeeWeave-Mods/releases/download/tw-2927b5e56901c86660022bf2/TeeWeave-Examples.zip)，也可单独安装。已预装的同名脚本无需重复安装。

| 插件 | 用途 | 另需启用 | 独立包 |
| --- | --- | --- | --- |
| [插件中心](optional/plugin-guides/mod.center.md) | 用双栏面板浏览插件、筛选状态、切换开关并调整效果参数。 | 无 | [ZIP](https://github.com/wxj881027/TeeWeave-Mods/releases/download/tw-2927b5e56901c86660022bf2/TeeWeave-mod.center-1.1.0.zip) |
| [练习存点星芒](optional/plugin-guides/example.practice-feedback.md) | 在本地练习中手动存点成功时，从视野中心散开一圈星芒，四个存点槽各有自己的颜色。 | qm.practice | [ZIP](https://github.com/wxj881027/TeeWeave-Mods/releases/download/tw-2927b5e56901c86660022bf2/TeeWeave-example.practice-feedback-1.0.0.zip) |
| [公开聊天气泡](optional/plugin-guides/example.bubbles.md) | 将收到的公开聊天显示在发言者头顶。只在本机绘制。 | 无 | [ZIP](https://github.com/wxj881027/TeeWeave-Mods/releases/download/tw-2927b5e56901c86660022bf2/TeeWeave-example.bubbles-1.1.0.zip) |
| [星屑拖尾](optional/plugin-guides/example.comet.md) | 移动时洒下带碰撞的星屑，可以改变粒子密度、配色与速度。 | 无 | [ZIP](https://github.com/wxj881027/TeeWeave-Mods/releases/download/tw-2927b5e56901c86660022bf2/TeeWeave-example.comet-1.1.0.zip) |
| [分身小窗](optional/plugin-guides/mini.view.md) | 通过圆角小窗查看另一个角色周围的地图和玩家。 | 无 | [ZIP](https://github.com/wxj881027/TeeWeave-Mods/releases/download/tw-2927b5e56901c86660022bf2/TeeWeave-mini.view-1.1.0.zip) |
| [掉水计数服务](optional/plugin-guides/freeze.stats.md) | 分别统计本体和分身进入冻结的次数，供其他插件读取。 | 无 | [ZIP](https://github.com/wxj881027/TeeWeave-Mods/releases/download/tw-2927b5e56901c86660022bf2/TeeWeave-freeze.stats-1.1.0.zip) |
| [掉水计数 HUD](optional/plugin-guides/freeze.hud.md) | 在画面上显示当前控制角色的掉水次数。 | freeze.stats | [ZIP](https://github.com/wxj881027/TeeWeave-Mods/releases/download/tw-2927b5e56901c86660022bf2/TeeWeave-freeze.hud-1.1.0.zip) |

### 原生开发示例

这两个源码包需要自行编译，均不随脚本包安装。DLL 拥有进程权限。

- [计数器和 Luau 调用示例](native/native-example/README.md) · [源码包](https://github.com/wxj881027/TeeWeave-Mods/releases/download/tw-2927b5e56901c86660022bf2/TeeWeave-native-example-source.zip)
- [分块地图渲染器](native/map-example/README.md) · [源码包](https://github.com/wxj881027/TeeWeave-Mods/releases/download/tw-2927b5e56901c86660022bf2/TeeWeave-map-example-source.zip)
