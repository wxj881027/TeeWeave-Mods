# 计数器和 Luau 调用示例

此示例用于 TeeWeave Windows x64 `tw-2927b5e56901c86660022bf2`。需要该客户端的完整 SDK、MSVC 和 CMake。将此文件夹放入 SDK 根目录，与 include 同层，在 SDK 根目录运行下面的命令。

```bat
cmake-windows.cmd -S native-example -B build-native-example -A x64
cmake-windows.cmd --build build-native-example --config Release
```

从 `build-native-example/Release/` 取 `TwCounter.dll` 和 manifest.ini。放入客户端下的 `TeeWeave/mods/native-example/`，在设置页刷新。

原生 DLL 拥有进程权限。核对来源、风险及 DLL 摘要后自行决定是否信任并启用。仅停用无法撤回已执行的操作。

再把 use_counter.luau 单独放入 TeeWeave/mods/。它依赖 counter，会在会话重置时调用计数服务，并核对事件返回值。
