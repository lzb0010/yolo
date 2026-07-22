# i.MX6ULL 摄像头分辨率与 7 寸 LCD 显示配置

本文记录在 i.MX6ULL + Buildroot + NFS 根文件系统环境中，将 USB 摄像头画面显示到 7 寸 RGB LCD 的完整过程，同时说明如何更换摄像头输入分辨率以及如何将 LCD 配置为 1024×600。

## 1. 当前环境

### Ubuntu 构建主机

```text
Buildroot:  /home/huanyu/linux/buildroot-2022.02.10
NFS rootfs: /home/huanyu/linux/rootfs_gst
Linux tree: /home/huanyu/linux/uboot/alientek_linux
TFTP:       /home/huanyu/linux/tftp
```

### i.MX6ULL 开发板

```text
摄像头设备: /dev/video1
摄像头格式: MJPEG 640×480 @ 30 fps
显示设备:   /dev/fb0
LCD:        7 寸 RGB LCD，1024×600
Framebuffer: RGB565，16 bpp
```

实际视频链路如下：

```text
/dev/video1
  MJPEG 640×480
      ↓ jpegdec
  解码视频帧
      ↓ videoconvert + videoscale
  RGB16 1024×600
      ↓ fbdevsink
  /dev/fb0
```

摄像头分辨率和 LCD 分辨率是两个独立参数：

- 摄像头分辨率由 V4L2 和 GStreamer 的输入 caps 决定。
- LCD 分辨率由设备树中的 LCD 时序决定。
- 两者不一致时使用 `videoscale` 缩放，不要求摄像头必须支持 1024×600。

## 2. 确认摄像头设备及支持的分辨率

开发板执行：

```sh
ls -l /dev/video*
v4l2-ctl --list-devices
v4l2-ctl -d /dev/video1 --list-formats-ext
```

只选择 `--list-formats-ext` 中真实存在的格式、分辨率和帧率。例如摄像头支持 MJPEG 640×480 @ 30 fps 时，输入 caps 为：

```text
image/jpeg,width=640,height=480,framerate=30/1
```

如果要改为摄像头支持的 1280×720 @ 15 fps，只需要改成：

```text
image/jpeg,width=1280,height=720,framerate=15/1
```

不要直接填写摄像头没有报告的分辨率，否则 pipeline 通常会协商失败。

## 3. 检查 GStreamer 插件

开发板执行：

```sh
gst-inspect-1.0 v4l2src
gst-inspect-1.0 jpegdec
gst-inspect-1.0 videoconvert
gst-inspect-1.0 videoscale
gst-inspect-1.0 fbdevsink
gst-inspect-1.0 videotestsrc
```

本项目需要的主要插件为：

| 元素 | 用途 |
|---|---|
| `v4l2src` | 从 `/dev/videoX` 采集图像 |
| `jpegdec` | 解码摄像头输出的 MJPEG |
| `videoconvert` | 转换为 framebuffer 使用的 RGB16 |
| `videoscale` | 将摄像头图像缩放到 LCD 分辨率 |
| `fbdevsink` | 输出到 `/dev/fb0` |
| `videotestsrc` | 生成测试图案，排除摄像头问题 |

如果插件文件存在但 `gst-inspect-1.0` 仍提示找不到，先检查插件路径：

```sh
export GST_PLUGIN_PATH=/usr/lib/gstreamer-1.0:/opt/gstreamer/lib/gstreamer-1.0
export GST_PLUGIN_SYSTEM_PATH_1_0=/usr/lib/gstreamer-1.0:/opt/gstreamer/lib/gstreamer-1.0
rm -f /root/.cache/gstreamer-1.0/registry*.bin
```

然后重新执行 `gst-inspect-1.0`。不要把 `GST_PLUGIN_SYSTEM_PATH_1_0` 只设置成 `/opt/gstreamer/lib/gstreamer-1.0`，否则 `/usr/lib/gstreamer-1.0` 中的插件不会被扫描。

## 4. Buildroot 中启用所需组件

Ubuntu 构建主机执行：

```bash
cd /home/huanyu/linux/buildroot-2022.02.10
make menuconfig
```

确保启用了以下组件：

```text
v4l-utils / v4l2-ctl
gst1-plugins-good / video4linux2 (v4l2src)
gst1-plugins-good / jpeg
gst1-plugins-base / videoconvert
gst1-plugins-base / videoscale
gst1-plugins-base / videotestsrc
gst1-plugins-bad / fbdevsink
```

当前配置中使用过的关键 Buildroot 选项包括：

```text
BR2_PACKAGE_GST1_PLUGINS_BAD=y
BR2_PACKAGE_GST1_PLUGINS_BAD_PLUGIN_FBDEV=y
BR2_PACKAGE_GST1_PLUGINS_BASE_PLUGIN_VIDEOTESTSRC=y
```

重新构建对应软件包后，将生成的插件部署到 NFS 根文件系统的：

```text
/home/huanyu/linux/rootfs_gst/usr/lib/gstreamer-1.0/
```

## 5. 临时测试摄像头显示

开发板上先解除 framebuffer blank 并打开背光：

```sh
echo 0 > /sys/class/graphics/fb0/blank
echo 0 > /sys/class/backlight/backlight/bl_power
echo 7 > /sys/class/backlight/backlight/brightness
```

使用当前摄像头的 MJPEG 640×480 @ 30 fps 输入，并缩放到 LCD 的 1024×600：

```sh
gst-launch-1.0 -v \
  v4l2src device=/dev/video1 \
  ! image/jpeg,width=640,height=480,framerate=30/1 \
  ! jpegdec \
  ! videoconvert \
  ! videoscale \
  ! video/x-raw,width=1024,height=600,format=RGB16 \
  ! fbdevsink device=/dev/fb0 sync=false
```

更换摄像头输入分辨率时，只修改 `v4l2src` 后面的 caps。例如改为摄像头支持的 1280×720 @ 15 fps：

```sh
gst-launch-1.0 -v \
  v4l2src device=/dev/video1 \
  ! image/jpeg,width=1280,height=720,framerate=15/1 \
  ! jpegdec \
  ! videoconvert \
  ! videoscale \
  ! video/x-raw,width=1024,height=600,format=RGB16 \
  ! fbdevsink device=/dev/fb0 sync=false
```

LCD 输出仍保持 1024×600。

## 6. 使用自动显示脚本

NFS 根文件系统中的脚本位置：

```text
/home/huanyu/linux/rootfs_gst/usr/bin/camera-display
```

开发板运行：

```sh
camera-display
```

脚本会：

1. 优先使用 `/dev/video1`，必要时回退到 `/dev/video0`；
2. 读取 `/sys/class/graphics/fb0/virtual_size`；
3. 根据摄像头格式选择 MJPEG 或 raw pipeline；
4. 将摄像头图像转换并缩放到当前 framebuffer 尺寸；
5. 输出到 `/dev/fb0`。

如果要在脚本中固定新的摄像头输入分辨率，修改输入 caps 中的：

```text
width=...
height=...
framerate=.../1
```

修改后先用 `v4l2-ctl -d /dev/video1 --list-formats-ext` 确认该组合确实受支持。

## 7. 将 7 寸 LCD 设备树改为 1024×600

设备树源文件：

```text
/home/huanyu/linux/uboot/alientek_linux/arch/arm/boot/dts/imx6ull-alientek-emmc.dts
```

原配置为 800×480、32 bpp、33 MHz，与实际 1024×600 屏幕不匹配。错误的 LCD 时序可能表现为画面分块、半屏花屏、图像错位或颜色异常。

修改 `&lcdif` 中的显示参数：

```dts
&lcdif {
    pinctrl-names = "default";
    pinctrl-0 = <&pinctrl_lcdif_dat
                 &pinctrl_lcdif_ctrl>;
    display = <&display0>;
    status = "okay";

    display0: display {
        bits-per-pixel = <16>;
        bus-width = <24>;
        backlight = <&backlight>;

        display-timings {
            native-mode = <&timing0>;

            timing0: timing0 {
                clock-frequency = <51000000>;
                hactive = <1024>;
                vactive = <600>;
                hfront-porch = <160>;
                hback-porch = <140>;
                hsync-len = <20>;
                vfront-porch = <12>;
                vback-porch = <20>;
                vsync-len = <3>;
                hsync-active = <0>;
                vsync-active = <0>;
                de-active = <1>;
                pixelclk-active = <0>;
            };
        };
    };
};
```

这些参数来自同一内核工程中的 7 寸 1024×600 参考设备树：

```text
arch/arm/boot/dts/imx6ull-14x14-emmc-7-1024x600-c.dts
```

## 8. 备份、编译和部署 DTB

先备份设备树和当前 TFTP DTB：

```bash
cd /home/huanyu/linux/uboot/alientek_linux

cp -p arch/arm/boot/dts/imx6ull-alientek-emmc.dts \
  arch/arm/boot/dts/imx6ull-alientek-emmc.dts.before-lcd-1024x600

cp -p /home/huanyu/linux/tftp/imx6ull-alientek-emmc.dtb \
  /home/huanyu/linux/tftp/imx6ull-alientek-emmc.dtb.before-lcd-1024x600
```

使用 Buildroot 交叉编译器编译：

```bash
cd /home/huanyu/linux/uboot/alientek_linux

make ARCH=arm \
  CROSS_COMPILE=/home/huanyu/linux/buildroot-2022.02.10/output/host/bin/arm-linux-gnueabihf- \
  imx6ull-alientek-emmc.dtb
```

输出文件：

```text
arch/arm/boot/dts/imx6ull-alientek-emmc.dtb
```

部署到 TFTP：

```bash
cp arch/arm/boot/dts/imx6ull-alientek-emmc.dtb \
  /home/huanyu/linux/tftp/imx6ull-alientek-emmc.dtb

chmod 664 /home/huanyu/linux/tftp/imx6ull-alientek-emmc.dtb
```

确认编译结果和 TFTP 文件完全相同：

```bash
sha256sum \
  arch/arm/boot/dts/imx6ull-alientek-emmc.dtb \
  /home/huanyu/linux/tftp/imx6ull-alientek-emmc.dtb
```

两个 SHA-256 必须一致。

## 9. 重启后验证 LCD 参数

开发板重新通过 TFTP 加载 DTB 并启动后执行：

```sh
cat /sys/class/graphics/fb0/virtual_size
cat /sys/class/graphics/fb0/bits_per_pixel
cat /sys/class/graphics/fb0/stride
cat /sys/class/graphics/fb0/modes 2>/dev/null
```

1024×600、RGB565 的预期值为：

```text
1024,600
16
2048
```

其中 stride 的计算为：

```text
1024 pixels × 2 bytes/pixel = 2048 bytes
```

如果重启后仍显示 800×480，通常说明 U-Boot 没有加载刚部署的 DTB，需要检查 U-Boot 的 TFTP 文件名、服务器地址和启动命令。

## 10. 用测试图案排除摄像头问题

先停止正在写 `/dev/fb0` 的其他程序，然后运行：

```sh
gst-launch-1.0 -v \
  videotestsrc pattern=smpte \
  ! videoconvert \
  ! video/x-raw,width=1024,height=600,format=RGB16 \
  ! fbdevsink device=/dev/fb0 sync=false
```

判断方法：

- 测试图案正常、摄像头画面异常：重点检查摄像头格式、解码和输入 caps。
- 测试图案也分块或花屏：重点检查设备树时序、像素格式、RGB 数据线和屏幕排线。
- 背光亮但完全没有图像：检查 `/dev/fb0`、LCDIF、blank 状态和 framebuffer 写入。
- 屏幕完全不亮：检查背光节点、PWM、供电和使能信号。

## 11. 常见错误

### `no element "v4l2src"`

检查文件：

```sh
ls -l /usr/lib/gstreamer-1.0/libgstvideo4linux2.so
```

如果文件存在，修正 GStreamer 插件路径并删除 registry 缓存：

```sh
export GST_PLUGIN_PATH=/usr/lib/gstreamer-1.0:/opt/gstreamer/lib/gstreamer-1.0
export GST_PLUGIN_SYSTEM_PATH_1_0=/usr/lib/gstreamer-1.0:/opt/gstreamer/lib/gstreamer-1.0
rm -f /root/.cache/gstreamer-1.0/registry*.bin
gst-inspect-1.0 v4l2src
```

### `no element "videoconvert"`

确认 Buildroot 已启用并重新构建 `gst1-plugins-base`，然后检查：

```sh
ls -l /usr/lib/gstreamer-1.0/libgstvideoconvert.so
gst-inspect-1.0 videoconvert
```

### Pipeline 协商失败

先检查摄像头真实能力：

```sh
v4l2-ctl -d /dev/video1 --list-formats-ext
```

确保格式、分辨率和帧率三者组合完全匹配。MJPEG 使用 `image/jpeg` 和 `jpegdec`；YUYV 等 raw 格式通常使用 `video/x-raw`，不能错误地接 `jpegdec`。

### 屏幕半边花屏或图像分块

依次检查：

1. `virtual_size` 是否为 `1024,600`；
2. `bits_per_pixel` 是否为 `16`；
3. `stride` 是否为 `2048`；
4. DTB 是否确实来自本次编译；
5. U-Boot 是否加载了 TFTP 中的新 DTB；
6. `videotestsrc` 是否同样异常；
7. 设备树 LCD 时序是否与屏幕规格书一致。

## 12. 回滚方法

如果新时序不能正常工作，可以恢复备份：

```bash
cp /home/huanyu/linux/tftp/imx6ull-alientek-emmc.dtb.before-lcd-1024x600 \
  /home/huanyu/linux/tftp/imx6ull-alientek-emmc.dtb
```

然后重新启动开发板。

## 13. 最终检查清单

```text
[ ] v4l2-ctl 能识别 /dev/video1
[ ] 已确认摄像头支持所选格式、分辨率和帧率
[ ] v4l2src/jpegdec/videoconvert/videoscale/fbdevsink 均可被发现
[ ] GStreamer 插件路径同时包含 /usr/lib/gstreamer-1.0
[ ] LCD 设备树为 1024×600、16 bpp、51 MHz
[ ] 新 DTB 已编译并复制到 TFTP
[ ] 编译 DTB 与 TFTP DTB 的 SHA-256 一致
[ ] 重启后 virtual_size 为 1024,600
[ ] 重启后 bits_per_pixel 为 16
[ ] 重启后 stride 为 2048
[ ] videotestsrc 测试图案正常
[ ] camera-display 能显示摄像头画面
```
