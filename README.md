# OptiScaler-nvngx

本仓库只发布 `main` 主线源码。项目基于 [OptiScaler](https://github.com/cdozdil/OptiScaler) v0.6.6，继续维护基于 `nvngx.dll` 的注入方式，重点是 DX12 超分及主线不适配的游戏。本项目与原作者无隶属关系。原项目的说明保留在 [UPSTREAM_README.md](UPSTREAM_README.md)，版权和 MIT 许可见 [LICENSE](LICENSE)。

此仓库不包含 DF 特殊构建版、编译产物或发布包，也不包含从游戏目录取得的 FSR DLL。

## 构建

使用 `git clone --recurse-submodules` 获取源码和依赖，再用 Visual Studio 2022 构建 `OptiScaler.sln` 的 `Release|x64`。工程使用 `external/FidelityFX-SDK-v1` 中的 FFX API 头文件；运行时动态加载名为 `amd_fidelityfx_upscaler_dx12.dll` 的 FSR DLL，以及 `libxess.dll`。要使用 FSR，请自行取得有权使用、接口兼容的 DLL。更换 DLL 后需要在目标游戏中验证兼容性。

目前只针对 DX12 超分路径进行开发和验证。继承自 0.6.6 的 DX11、Vulkan 和帧生成功能不在支持范围内。
