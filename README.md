# OptiScaler-nvngx

本项目基于 [OptiScaler v0.6.6](https://github.com/cdozdil/OptiScaler)，继续维护以 `nvngx.dll` 直接注入游戏的使用方式，逐步改进主线 OptiScaler 不适配的游戏。当前开发和验证范围是 **DirectX 12 超分**；DX11、Vulkan 和帧生成功能虽然有继承代码，但不在本项目的支持范围内。本项目与原作者无隶属关系。

本仓库**仅提供源码**，不提供编译后的发布包，也不分发从游戏目录取得的 AMD FSR DLL。原项目的版权声明和 MIT 许可见 [LICENSE](LICENSE)。

## 工作方式

OptiScaler 实现游戏所调用的 DLSS 2 / NGX 接口，接收游戏传入的颜色、深度、运动矢量等资源，再交给所选超分后端处理。DX12 下可选择：

| 面板或 INI 标识 | 后端来源 |
| --- | --- |
| `xess` | 动态加载同目录的 `libxess.dll` |
| `fsr31` | 动态加载同目录的 `amd_fidelityfx_upscaler_dx12.dll`，可选算法版本由该 DLL 查询返回；`fsr31` 是保留的旧配置标识 |
| `fsr21`、`fsr22` | 继承自 v0.6.6 的 FSR 2.1.2 和 2.2.1 后端 |
| `dlss` | 在可用时调用原有 DLSS 后端 |

FSR 和 XeSS DLL 可以在运行目录中按**相同文件名**替换，但新版本还须保留所需接口与兼容的数据结构；替换后应在目标游戏验证。文件版本号相同或导出函数存在，都不足以单独证明运行兼容。

## 编译

1. 在 Windows 上安装 Visual Studio 2022，包含 C++ 桌面开发工具及 Windows SDK。
2. 克隆本仓库及子模块：`git clone --recurse-submodules https://github.com/kiko8200/OptiScaler-nvngx.git`。
3. 打开 `OptiScaler.sln`，选择 `Release|x64` 编译。工程通过 `external/FidelityFX-SDK-v1` 的 API 头文件构建；FSR DLL 在运行时加载。
4. 生成的代理文件位于 `x64/Release/nvngx.dll`。

## 使用

1. 备份游戏目录中可能同名的 DLL 和配置文件。将编译得到的 `nvngx.dll` 放到游戏可执行文件所在目录，配置文件保持名为 `nvngx.ini`。
2. 使用 XeSS 时，在同目录放入有权使用的 `libxess.dll`；使用 FSR DLL 后端时，放入有权使用且接口兼容的 `amd_fidelityfx_upscaler_dx12.dll`。这些运行库不由本仓库提供。
3. 在 `nvngx.ini` 的 `[Upscalers]` 中，将 `Dx12Upscaler` 设为 `xess` 或 `fsr31`；保持 `auto` 则沿用程序的自动选择逻辑。游戏内按 **Insert** 打开面板，可查看或切换超分后端及 DLL 返回的 FSR 版本。
4. 若游戏对 `nvngx.dll` 进行签名检查，可参考原项目的 [安装说明](https://github.com/cdozdil/OptiScaler#install-as-nvngxdll) 和仓库中的 `external/nvngx_dlss_sdk/regs`。是否需要该步骤取决于游戏；修改前请备份原设置。

卸载时，先恢复被覆盖的游戏原文件，再删除本项目加入的 `nvngx.dll`、`nvngx.ini` 及运行库；若曾导入签名覆盖注册表项，还需撤销该改动。不要删除游戏原本自带的 FSR 或 XeSS DLL。

## 配置与来源

详细配置项见 [Config.md](Config.md)，已知问题见 [Issues.md](Issues.md)。本项目继承了 OptiScaler v0.6.6 的大量实现；原项目还基于 [CyberFSR2](https://github.com/PotatoOfDoom/CyberFSR2)。感谢原作者及相关项目贡献者。
