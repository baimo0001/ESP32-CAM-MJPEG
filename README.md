# ESP32-CAM 图传

在 AI-Thinker ESP32-CAM（OV2640、带 PSRAM）上运行的局域网图传固件。它通过 FreeRTOS 为多个客户端提供 MJPEG 视频流，也支持抓取单张 JPEG。默认分辨率是 VGA（640 × 480）。

## 编译和烧录

1. 在 Arduino IDE 的「附加开发板管理器网址」添加 [Espressif 官方开发板索引](https://espressif.github.io/arduino-esp32/package_esp32_index.json)，然后在开发板管理器安装 **esp32 by Espressif Systems**。选择 Arduino-ESP32 **2.0.11**。本项目也在 **2.0.2** 上通过编译验证。安装步骤见 [Espressif 安装文档](https://docs.espressif.com/projects/arduino-esp32/en/latest/installing.html)。
2. 在 `esp32_camera_mjpeg_multiclient` 文件夹内复制 [Wi-Fi 配置模板](esp32_camera_mjpeg_multiclient/home_wifi_multi.example.h)，把副本命名为 `home_wifi_multi.h`，填写 `SSID1` 和 `PWD1`。设备连接 2.4 GHz Wi-Fi，本地配置文件由 Git 忽略。
3. 打开 [Arduino 草图](esp32_camera_mjpeg_multiclient/esp32_camera_mjpeg_multiclient.ino)，开发板选择 **AI Thinker ESP32-CAM**（`esp32:esp32:esp32cam`），选择串口并上传。若使用外接 USB 转串口模块，按开发板的烧录方式让 GPIO0 在复位时接地，上传完成后断开 GPIO0 与地的连接并复位。
4. 以 `115200` 波特率打开串口监视器。设备连上 Wi-Fi 后会打印图传地址。电脑或手机接入同一局域网后即可访问。

| 用途 | 地址 |
| --- | --- |
| MJPEG 视频流，可用 VLC 打开 | `http://<设备 IP>/mjpeg/1` |
| 单张 JPEG | `http://<设备 IP>/jpg` |

图传接口使用 HTTP，适用于受信任的局域网。

## 版权与许可证

| 文件 | 上游来源 | 随附许可证 |
| --- | --- | --- |
| `esp32_camera_mjpeg_multiclient.ino` | Anatoli Arkhipenko 的 [esp32-cam-mjpeg-multiclient](https://github.com/arkhipenko/esp32-cam-mjpeg-multiclient/tree/5a8610c7d9f9db71554daf0744c66988f81126ee)，默认板型改为 AI-Thinker，Wi-Fi 配置从本地文件读取 | [BSD 3-Clause](LICENSE) |
| `OV2640.cpp`、`OV2640.h` | S. Kevin Hester-Chow 的 [Micro-RTSP](https://github.com/geeksville/Micro-RTSP/tree/c0b1a1cc5d2465ac77b8caf0ba3c522b0607880f) | [MIT](LICENSES/Micro-RTSP-MIT.txt) |
| `camera_pins.h` | Espressif 的 [Arduino-ESP32 CameraWebServer 引脚表](https://github.com/espressif/arduino-esp32/blob/7b5cd47d07353747aa4b92bb9ac212d18371da20/libraries/ESP32/examples/Camera/CameraWebServer/camera_pins.h)。这几款板的引脚定义也收录于 Espressif 随附 LGPL 2.1 的 [后续版本](https://github.com/espressif/arduino-esp32/blob/5443d7ca933ccee850f75db6d5ce11c5ae57d09a/libraries/ESP32/examples/Camera/CameraWebServer/camera_pins.h)。 | [LGPL 2.1](LICENSES/Arduino-ESP32-LGPL-2.1.md) |

本项目新增的配置模板和说明沿用 BSD 3-Clause。Arkhipenko 的上游项目致谢 [《$9 RTSP Video Streamer Using the ESP32-CAM Board》](https://www.instructables.com/id/9-RTSP-Video-Streamer-Using-the-ESP32-CAM-Board/)。

编译依赖由开发板管理器安装的 [Arduino-ESP32](https://github.com/espressif/arduino-esp32)，相机驱动来自 [esp32-camera](https://github.com/espressif/esp32-camera)。仓库随附草图、相机封装、板型引脚表及对应许可。
