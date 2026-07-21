# 在 i.MX6ULL（Buildroot）上部署自训练 YOLO NCNN 模型

本文记录一条已经验证成功的部署链路：

```text
Windows 训练 YOLO
    ↓
导出并验证 NCNN 模型
    ↓
Ubuntu 使用 Buildroot 配套工具链交叉编译 NCNN
    ↓
交叉编译 ARM32 推理程序
    ↓
通过 NFS 根文件系统部署到 i.MX6ULL
    ↓
开发板成功加载 model.ncnn.param 和 model.ncnn.bin
```

## 1. 已验证的环境

### 开发板

- 芯片：NXP i.MX6ULL
- CPU：ARM Cortex-A7
- 架构：ARMv7 32 位
- `uname -m` 输出：

```text
armv7l
```

- 根文件系统：Buildroot 生成的 `rootfs_gst`
- 根文件系统通过 NFS 挂载到开发板

> `buildroot-2022.02.10` 是 Buildroot 版本，不是 Linux 内核版本。真正的内核版本可在板端执行 `uname -r` 查看。

### Ubuntu 主机

- Buildroot 目录：

```text
~/linux/buildroot-2022.02.10
```

- Buildroot 配套交叉编译器：

```text
~/linux/buildroot-2022.02.10/output/host/bin/arm-linux-gnueabihf-gcc
~/linux/buildroot-2022.02.10/output/host/bin/arm-linux-gnueabihf-g++
```

- 工具链实际基于：

```text
gcc-linaro-4.9.4-2017.01-x86_64_arm-linux-gnueabihf
```

### 模型文件

Windows 端导出并验证成功的 NCNN 模型目录包含：

```text
model.ncnn.param
model.ncnn.bin
metadata.yaml
model_ncnn.py
```

部署到 i.MX6ULL 时，核心模型文件是：

```text
model.ncnn.param
model.ncnn.bin
```

`metadata.yaml` 可以用于记录类别名称、输入尺寸等信息；`model_ncnn.py` 是电脑端 Python 参考程序，不需要放到板端运行。

---

## 2. 关键原则

### 模型不需要在 Ubuntu 重新转换

Windows 导出的 NCNN `.param` 和 `.bin` 模型是平台无关的数据文件。Ubuntu 上需要编译的是：

1. ARM32 版本的 NCNN 静态库 `libncnn.a`；
2. 加载并运行模型的 ARM32 C++ 程序。

### 不在开发板上安装开发环境

推荐在 Ubuntu 上交叉编译，然后把结果复制到根文件系统。开发板不需要安装：

```text
CMake
GCC/G++
NCNN 源码
Python
PyTorch
Ultralytics
```

使用静态 NCNN 库时，开发板也不需要单独安装 `libncnn.so`。

---

## 3. 确认 Buildroot 交叉编译器

进入 Buildroot 目录：

```bash
cd ~/linux/buildroot-2022.02.10
```

检查工具链：

```bash
ls -l output/host/bin/*gcc* output/host/bin/*g++* 2>/dev/null
```

本环境得到：

```text
output/host/bin/arm-linux-gnueabihf-gcc
output/host/bin/arm-linux-gnueabihf-g++
```

设置环境变量：

```bash
export BR=$HOME/linux/buildroot-2022.02.10
export PATH="$BR/output/host/bin:$PATH"
```

验证：

```bash
which arm-linux-gnueabihf-gcc
which arm-linux-gnueabihf-g++
arm-linux-gnueabihf-g++ --version
arm-linux-gnueabihf-g++ -dumpmachine
arm-linux-gnueabihf-g++ -print-sysroot
```

`which` 应指向 Buildroot 的 `output/host/bin`，而不是 Ubuntu 系统中的其他工具链。

---

## 4. 安装 Ubuntu 主机构建工具

这些工具安装在 Ubuntu 主机上，不是开发板上：

```bash
sudo apt update
sudo apt install -y build-essential cmake git
```

验证：

```bash
make --version
cmake --version
```

---

## 5. 下载 NCNN 源码

```bash
cd ~/linux
git clone https://github.com/Tencent/ncnn.git
cd ncnn
git submodule update --init
```

目录中应包含：

```text
CMakeLists.txt
src/
toolchains/
examples/
```

> 当前较新的 NCNN 可能对旧版 GCC 的兼容性有限。本环境使用 GCC 4.9.4；若编译出现 C++ 特性相关错误，应优先选择与该 GCC 兼容的 NCNN 版本，同时确保它能够加载当前导出的模型。

---

## 6. 交叉编译 ARM32 NCNN 静态库

先设置 Buildroot 工具链：

```bash
export BR=$HOME/linux/buildroot-2022.02.10
export PATH="$BR/output/host/bin:$PATH"
```

进入 NCNN 源码目录：

```bash
cd ~/linux/ncnn
rm -rf build-imx6ull
```

确认 NCNN 自带工具链文件存在：

```bash
ls -l toolchains/arm-linux-gnueabihf.toolchain.cmake
```

配置：

```bash
cmake -S . -B build-imx6ull \
  -DCMAKE_TOOLCHAIN_FILE=$HOME/linux/ncnn/toolchains/arm-linux-gnueabihf.toolchain.cmake \
  -DCMAKE_BUILD_TYPE=Release \
  -DCMAKE_INSTALL_PREFIX=$HOME/linux/ncnn-imx6ull \
  -DNCNN_VULKAN=OFF \
  -DNCNN_OPENMP=OFF \
  -DNCNN_SHARED_LIB=OFF \
  -DNCNN_BUILD_TOOLS=OFF \
  -DNCNN_BUILD_EXAMPLES=OFF \
  -DNCNN_BUILD_BENCHMARK=OFF \
  -DNCNN_BUILD_TESTS=OFF
```

参数说明：

| 参数 | 原因 |
|---|---|
| `NCNN_VULKAN=OFF` | i.MX6ULL 不使用 Vulkan 推理 |
| `NCNN_OPENMP=OFF` | i.MX6ULL 为单核 Cortex-A7，关闭可减少依赖和开销 |
| `NCNN_SHARED_LIB=OFF` | 生成静态库，部署时不需要 `libncnn.so` |
| 关闭 tools/examples/tests | 减少编译时间和输出体积 |

编译：

```bash
cmake --build build-imx6ull -j$(nproc)
```

安装：

```bash
cmake --build build-imx6ull --target install
```

检查结果：

```bash
ls -lh ~/linux/ncnn-imx6ull/lib/libncnn.a
ls -l ~/linux/ncnn-imx6ull/include/ncnn/net.h
```

期望目录：

```text
~/linux/ncnn-imx6ull/
├── include/ncnn/
│   ├── net.h
│   ├── mat.h
│   └── ...
└── lib/
    ├── libncnn.a
    └── cmake/ncnn/
```

---

## 7. 创建模型加载测试工程

创建目录：

```bash
mkdir -p ~/linux/yolo_imx6ull
cd ~/linux/yolo_imx6ull
```

把 Windows 导出的模型复制进来：

```bash
cp /你的模型目录/model.ncnn.param .
cp /你的模型目录/model.ncnn.bin .
cp /你的模型目录/metadata.yaml .
```

工程结构：

```text
yolo_imx6ull/
├── CMakeLists.txt
├── main.cpp
├── model.ncnn.param
├── model.ncnn.bin
└── metadata.yaml
```

---

## 8. 模型加载测试代码

`main.cpp`：

```cpp
#include <cstdio>
#include "net.h"

int main(int argc, char** argv)
{
    const char* param_path =
        argc > 1 ? argv[1] : "model.ncnn.param";

    const char* bin_path =
        argc > 2 ? argv[2] : "model.ncnn.bin";

    ncnn::Net net;

    // i.MX6ULL 为单核 Cortex-A7。
    net.opt.num_threads = 1;

    // i.MX6ULL 不使用 Vulkan。
    net.opt.use_vulkan_compute = false;

    // Cortex-A7 不具备 ARMv8.2 FP16 算术指令。
    net.opt.use_fp16_storage = false;
    net.opt.use_fp16_arithmetic = false;
    net.opt.use_fp16_packed = false;

    std::printf("正在加载模型参数：%s\n", param_path);

    int ret = net.load_param(param_path);
    if (ret != 0)
    {
        std::fprintf(stderr, "加载 param 失败，错误码：%d\n", ret);
        return 1;
    }

    std::printf("正在加载模型权重：%s\n", bin_path);

    ret = net.load_model(bin_path);
    if (ret != 0)
    {
        std::fprintf(stderr, "加载 bin 失败，错误码：%d\n", ret);
        return 2;
    }

    std::printf("NCNN 模型加载成功！\n");
    return 0;
}
```

`CMakeLists.txt`：

```cmake
cmake_minimum_required(VERSION 3.10)

project(yolo_imx6ull LANGUAGES CXX)

set(CMAKE_CXX_STANDARD 11)
set(CMAKE_CXX_STANDARD_REQUIRED ON)

find_package(ncnn REQUIRED)

add_executable(yolo_load
    main.cpp
)

target_link_libraries(yolo_load
    PRIVATE
    ncnn
)

# 降低板端缺少匹配版本 libstdc++/libgcc 的风险。
target_link_options(yolo_load
    PRIVATE
    -static-libstdc++
    -static-libgcc
)
```

> 如果旧版 CMake 不认识 `target_link_options`，可改成：
>
> ```cmake
> set(CMAKE_EXE_LINKER_FLAGS "${CMAKE_EXE_LINKER_FLAGS} -static-libstdc++ -static-libgcc")
> ```

---

## 9. 交叉编译模型加载程序

设置环境：

```bash
export BR=$HOME/linux/buildroot-2022.02.10
export PATH="$BR/output/host/bin:$PATH"
```

进入工程目录并清理旧缓存：

```bash
cd ~/linux/yolo_imx6ull
rm -rf build
```

配置：

```bash
cmake -S . -B build \
  -DCMAKE_TOOLCHAIN_FILE=$HOME/linux/ncnn/toolchains/arm-linux-gnueabihf.toolchain.cmake \
  -Dncnn_DIR=$HOME/linux/ncnn-imx6ull/lib/cmake/ncnn \
  -DCMAKE_BUILD_TYPE=Release
```

编译：

```bash
cmake --build build -j$(nproc)
```

生成文件：

```text
~/linux/yolo_imx6ull/build/yolo_load
```

检查架构：

```bash
file build/yolo_load
```

正确结果应包含：

```text
ELF 32-bit LSB executable
ARM
EABI5
hard-float ABI
```

不能是：

```text
x86-64
aarch64
```

检查动态加载器：

```bash
readelf -l build/yolo_load | grep interpreter
```

检查动态依赖：

```bash
arm-linux-gnueabihf-readelf -d build/yolo_load | grep NEEDED
```

如果没有 `libncnn.so`，说明 NCNN 已静态链接进程序。

---

## 10. 部署到 NFS 根文件系统

假设根文件系统路径为：

```text
~/linux/rootfs_gst
```

可根据实际位置修改：

```bash
export ROOTFS=$HOME/linux/rootfs_gst
```

创建目录：

```bash
sudo mkdir -p "$ROOTFS/root/yolo"
```

复制程序和模型：

```bash
sudo cp build/yolo_load \
  model.ncnn.param \
  model.ncnn.bin \
  metadata.yaml \
  "$ROOTFS/root/yolo/"
```

添加执行权限：

```bash
sudo chmod +x "$ROOTFS/root/yolo/yolo_load"
```

检查：

```bash
ls -lh "$ROOTFS/root/yolo"
```

由于开发板使用该 NFS 根文件系统，文件应直接出现在板端：

```text
/root/yolo/
```

---

## 11. 在 i.MX6ULL 上运行

开发板终端执行：

```bash
cd /root/yolo
ls -lh
chmod +x yolo_load
./yolo_load model.ncnn.param model.ncnn.bin
```

验证成功时输出：

```text
正在加载模型参数：model.ncnn.param
正在加载模型权重：model.ncnn.bin
NCNN 模型加载成功！
```

这说明以下部分均已正常：

```text
Buildroot 工具链
ARM32 hard-float ABI
NCNN 静态库
C++ 运行环境
模型 param/bin 文件
NFS 根文件系统部署
```

---

## 12. 开发板是否需要配置 NCNN 环境

使用静态库后，开发板不需要安装 NCNN。板端只需：

```text
/root/yolo/
├── yolo_load
├── model.ncnn.param
├── model.ncnn.bin
└── metadata.yaml
```

开发板本身需要具备与 Buildroot 工具链匹配的基础 C 运行库和动态加载器，这些已包含在配套根文件系统中。

可在 Ubuntu 检查程序依赖：

```bash
arm-linux-gnueabihf-readelf -d build/yolo_load | grep NEEDED
```

如果板端有 `ldd`，也可以执行：

```bash
ldd /root/yolo/yolo_load
```

---

## 13. 常见问题

### 13.1 CMake 找不到工具链文件

错误：

```text
Could not find toolchain file
```

确认文件存在：

```bash
ls -l ~/linux/ncnn/toolchains/arm-linux-gnueabihf.toolchain.cmake
```

每次更换工具链或 CMake 参数后，删除旧构建目录：

```bash
rm -rf build-imx6ull
```

### 13.2 CMake 找不到 Make

错误：

```text
CMAKE_MAKE_PROGRAM is not set
```

安装：

```bash
sudo apt install -y build-essential
```

### 13.3 板端提示 `Permission denied`

```bash
chmod +x /root/yolo/yolo_load
```

### 13.4 文件存在但执行时提示 `not found`

一般是动态加载器或 ABI 不匹配，而不是程序真的不存在。

Ubuntu 检查：

```bash
readelf -l build/yolo_load | grep interpreter
```

板端检查对应加载器是否存在：

```bash
ls -l /lib/ld-linux*
```

### 13.5 提示 `libncnn.so` 找不到

说明程序链接的是动态 NCNN。重新编译 NCNN 时确保：

```bash
-DNCNN_SHARED_LIB=OFF
```

并确认链接的是：

```text
libncnn.a
```

### 13.6 提示 `Illegal instruction`

确认程序和 NCNN 都使用 ARMv7 hard-float 工具链编译，并关闭：

```text
ARMv8.2 FP16
Vulkan
dot-product 指令
```

模型加载程序中关闭 FP16：

```cpp
net.opt.use_fp16_storage = false;
net.opt.use_fp16_arithmetic = false;
net.opt.use_fp16_packed = false;
```

### 13.7 模型文件加载失败

检查文件是否损坏：

Ubuntu：

```bash
md5sum model.ncnn.param model.ncnn.bin
```

开发板：

```bash
md5sum /root/yolo/model.ncnn.param /root/yolo/model.ncnn.bin
```

两边应一致。

---

## 14. 当前完成状态与下一步

目前完成的是：

```text
自训练 YOLO 模型导出为 NCNN
Windows 验证 NCNN 模型
Ubuntu 交叉编译 ARM32 NCNN
Ubuntu 交叉编译模型加载程序
i.MX6ULL 成功加载模型
```

“模型加载成功”还不等于完成目标检测。下一步需要实现：

1. 从图片、摄像头或共享内存读取图像；
2. letterbox 缩放；
3. BGR/RGB 转换与归一化；
4. 调用 NCNN `Extractor` 执行推理；
5. 按模型输出结构解码检测框；
6. 置信度过滤与 NMS；
7. 显示、保存或传输检测结果。

完整推理代码必须与实际 YOLO 版本、任务类型、类别数量、输入输出节点和导出方式匹配。

---

## 15. 建议的仓库结构

```text
imx6ull-yolo-ncnn-deploy/
├── README.md
├── CMakeLists.txt
├── src/
│   └── main.cpp
└── model/
    ├── README.md
    ├── model.ncnn.param     # 建议按需上传
    ├── model.ncnn.bin       # 权重较大或私有时不要公开
    └── metadata.yaml
```

如果模型属于私有训练成果，不建议将 `.bin` 权重上传到公开仓库。可以只提交程序和说明，并在 `model/README.md` 中说明模型文件应放置的位置。
