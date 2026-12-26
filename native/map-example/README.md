# 分块地图渲染器

此示例用于 TeeWeave Windows x64 `tw-2927b5e56901c86660022bf2`。需要该客户端的完整 SDK、MSVC 和 CMake。将此文件夹放入 SDK 根目录，与 include 同层，在 SDK 根目录运行下面的命令。

```bat
cmake-windows.cmd -S map-example -B build-map-example -A x64
cmake-windows.cmd --build build-map-example --config Release
```

从 `build-map-example/Release/` 取 `tw_map_example.dll` 和 manifest.ini。放入客户端下的 `TeeWeave/mods/map-example/`，在设置页刷新。

原生 DLL 拥有进程权限。核对来源、风险及 DLL 摘要后自行决定是否信任并启用。仅停用无法撤回已执行的操作。

在「依赖与替换」选择 tw.tiles 接管地图绘制，切回原版可恢复。这是演示用的简化地图渲染器，不保证完整还原地图美术或提高帧率。
