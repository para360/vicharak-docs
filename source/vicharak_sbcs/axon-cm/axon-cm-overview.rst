Overview
========

The **Vicharak Axon-Compute Module** is a compact, high-performance  based on the Rockchip RK3588 octa-core processor, featuring an integrated on-board Wi-Fi 6 and Bluetooth 5.2 module. Built in a space-efficient 72 mm x 50 mm form factor with four 120-pin board-to-board (B2B) connectors, it is engineered for edge AI, multimedia, and industrial applications.


Features
--------

The Axon CM  offers a range of hardware features, including:

.. list-table::
   :widths: 15 50
   :header-rows: 1
   :class: feature-table

   * - **Type**
     - **Feature**
   * - Processor
     - Rockchip RK3588 (4x Cortex-A76 @ 2.4 GHz + 4x Cortex-A55 @ 1.8 GHz)
   * - GPU
     - ARM Mali-G610 MP4
   * - NPU
     - Up to 6 TOPS, supports INT4 / INT8 / INT16 / FP16
   * - RAM
     - Up to 32 GB LPDDR5
   * - Storage
     - Up to 128 GB eMMC, SD card slot, NVMe via PCIe
   * - Display
     - | 2 x HDMI 2.1 TX / eDP 1.3 (up to ``8K@60fps``)
       | 2 x DP 1.4a TX (up to ``8K@30Hz``), multiplexed with USB Type-C / DP Alt Mode
       | 2 x MIPI D-PHY 2.0 (up to ``4K@60Hz``)
       | 1 x HDMI 2.0 RX (up to ``4K@60Hz``)
   * - Audio
     - | 4 x I2S (8-lane I2S0/I2S1, 2-lane I2S2/I2S3; supports TX and RX, 16~32-bit resolution)
       | 2 x SPDIF (16-bit data storing)
       | 2 x PDM (up to 8 channels)
       | 1 x DSM PWM
   * - Wireless
     - Integrated on-board Wi-Fi 6 and Bluetooth 5.2
   * - Ethernet
     - 1 x GMAC via RGMII / RMII, 10/100/1000 Mbps (Gigabit)
   * - Camera
     - | 4 x MIPI CSI D-PHY RX (supports stereo and multi-camera input combinations)
       | Integrated ISP 3.0 supporting camera sensors up to 48 MP
   * - PCIe
     - | 1 x PCIe 3.0 [4-lane] (configurable as 1x4, 2x2, 4x1, or 1x2 + 2x1; supports RC and EP, up to 8 Gbps)
       | 3 x PCIe 2.1 [1-lane each] (up to 5 Gbps)
   * - SATA
     - 3 x SATA 3.0 multiplexed with PCIe 2.0
   * - USB
     - | 2 x USB 3.1 multiplexed with DP TX (supports USB Type-C and DP Alt Mode)
       | 2 x USB 2.0 Host
   * - Other Interfaces
     - UART, SPI, I2C, GPIO, CAN, PWM, SARADC
   * - Video Decoder
     - | H.265 / HEVC, H.264 / AVC, VP9 up to ``8K@60fps``
       | Supports MPEG-1, MPEG-2, MPEG-4, H.263, VC-1, VP8, MVC, and AV1
   * - Video Encoder
     - H.264 / AVC, H.265 / HEVC up to ``8K@30fps``
   * - Security
     - ARMv8 Cryptography Extensions
   * - Power
     - | Input: 5V DC
       | Output: 3.3V, 1.8V DC
       | Power Consumption: <= 30W
   * - Operating System
     - Linux (Ubuntu, Debian, Yocto), Android
   * - Operating Temperature
     - 0°C to +80°C (Industrial Grade)

Physical Information
--------------------

.. list-table::
   :header-rows: 1

   * - **Property**
     - **Details**
   * - Length
     - 72 mm
   * - Width
     - 50 mm
   * - Connectors
     - 4 x 120-pin Board-to-Board (B2B), 0.4 mm pitch
   * - Stack Height Options
     - 1.5 mm, 2.0 mm, 2.5 mm, 3.0 mm, 3.5 mm, 4.0 mm
   * - Mounting Holes
     - 4 x M2.5

.. .. image:: ../../_static/images/rk3588-axon/axon-dimension.webp
..    :width: 75%

Axon-CM is designed to cater to a diverse audience, including but not limited to:

**Software Developers:**

- **Leverage**: Octa-core CPU (4x Arm Cortex-A76 @ 2.4 GHz & 4x Arm Cortex-A55 @ 1.8 GHz), up to 32 GB LPDDR5, Linux (Ubuntu, Debian, Yocto) and Android support
- **Ideal For**: Embedded application development, performance optimization, AI-driven software

**Researchers:**

- **Leverage**: RK3588 SoC, 6 TOPS NPU (INT4/8/16, FP16), extensive high-speed I/O
- **Ideal For**: Custom algorithms, computer vision experiments, AI and machine learning prototyping

**Hardware Designers & OEMs:**

- **Leverage**: 4 x 120-pin B2B connectors with flexible stack heights (1.5 mm to 4.0 mm), rich interfaces (PCIe, SATA, CAN, UART, SPI, I2C, PWM, SARADC, GPIOs)
- **Ideal For**: Custom carrier board design, rapid product integration, industrial systems

**Industrial & Edge Implementers:**

- **Leverage**: Industrial-grade operating temperature (0°C to +80°C), Gigabit Ethernet, CAN bus, compact 72 mm x 50 mm footprint
- **Ideal For**: Industrial automation, robotics, edge computing gateways, smart infrastructure

**AI and Machine Learning Enthusiasts:**

- **Leverage**: 6 TOPS NPU, 4x MIPI-CSI camera inputs, integrated ISP 3.0 (up to 48 MP)
- **Ideal For**: Edge AI inference, stereo vision, multi-camera computer vision systems

**Multimedia Professionals:**

- **Leverage**: Dual HDMI 2.1 / eDP 1.3 and dual DP 1.4a outputs, 8K@60fps decoding, 8K@30fps encoding, multi-channel I2S/SPDIF/PDM audio
- **Ideal For**: Digital signage, video streaming appliances, high-resolution multi-display systems

**IoT Implementers:**

- **Leverage**: Integrated on-board Wi-Fi 6 and Bluetooth 5.2, versatile peripheral buses
- **Ideal For**: Connected edge devices, sensor fusion, smart industrial and commercial solutions

**Gaming and Entertainment:**

- **Leverage**: ARM Mali-G610 MP4 GPU
- **Ideal For**: High-resolution media playback, embedded gaming consoles, interactive kiosks

|

.. seealso::

    :ref:`Getting Started with Vicharak Axon-CM <axon-cm-getting-started>`

    :ref:`Downloads section <axon-cm-downloads>`