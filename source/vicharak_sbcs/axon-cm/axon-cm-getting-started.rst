.. _axon-cm-getting-started:

Getting Started
###############

For Axon CM, Vicharak has provided all the necessary accessories and
information to get started with the board. This section will guide you through
the initial setup process and provide you with the necessary information to get
started with Axon CM.

.. TODO: Modify this for Axon

What's in the box?
==================

1. **Axon CM**
    - Compute Module optimized for high-performance computing and AI.
    - Powered by Rockchip RK3588 SoC (octa-core CPU: quad-core Cortex-A76 and quad-core Cortex-A55).
    - 8GB/16GB/32GB LPDDR4x RAM, 32GB eMMC storage, 30-pin GPIO header.
    - Pre-installed with Ubuntu 22.04 (Jammy).
    - RTL8852BS Module having WiFi on SDIO and Bluetooth on UART.

Getting Started with Development
=========================

Verify the power LED
--------------------

Upon connecting the power cable, the activation of the **Red LED** serves as an
immediate visual indicator of the board's power status. This LED signifies that
the Axon CM is receiving power, and its illumination provides users with a
tangible confirmation of the successful power connection.

.. .. image:: ../../_static/images/rk3588-axon/axon-power-led.webp
..     :width: 50%

Verify the status LED
---------------------

The activation of the **white LED**, marked by a blinking pattern, signifies
the completion of the booting process. This visual cue assures users that the
Axon CM has successfully booted from its storage medium and is ready for further
configuration.

.. .. image:: ../../_static/images/rk3588-axon/axon-leds.webp
..     :width: 50%

.. warning::
   |
   | Please ensure you wait for the system to complete its reboot.
   | This is necessary because the system requires configuration adjustments
   | before you proceed to the next step. Taking the time to allow the system to
   | finish restarting ensures that it is fully set up for the subsequent tasks.

Available Boot Modes
====================

According to User Carrier board, Axon-CM can boot from SD-Card, USB, NVMe etc.

.. TODO: Add Axon SD card boot doc

Booting from SD card
--------------------
To boot from SD card, please follow below document.

    :doc:`../axon/axon-sdcard-boot`

.. TODO: Add suppoprt for Axon 

How to access your Axon CM through Carrier board ?
=================================
User can access it using **HDMI**, **Type-C Display** and **TTY To USB UART** Module debugger as well.

After making the carrier board, you can refer to the :ref:`axon-how-to-access` section for detailed setup instructions.

.. note::
    If you want to access the **serial console**,
    Skip to the :ref:`Serial Console <axon-serial-console>` section.

    If you want to access the **Axon CM using SSH**,
    Skip to the :ref:`SSH <axon-ssh>` section.

.. TODO: Add axon start guide


Axon CM Boot modes
=================
.. TODO: Add axon-maskrom-mode document
.. list-table::
   :widths: 20 40
   :header-rows: 1

   * - **Boot Mode**
     - **Description**
   * - Normal Mode
     - Normal boot mode is the default boot mode. In this mode, the board boots
       from the `eMMC` or `SD-card`. Each partition loads in order and enters
       the system normally.
   * - Loader Mode
     - Loader mode is used to upgrade the `bootloader`. In this mode, the
       bootloader will wait for the host command for `firmware upgrade`.
       On success, the board boots from the `eMMC` or `SD-card`,
       and the board enters the system normally.
   * - Maskrom Mode
     - | Maskrom mode is used to `repair` the board. In a situation where the
         bootloader is damaged, the board can enter the maskrom mode.
         In general, there is no need to enter `Maskrom` mode.
         In this mode, the bootrom code waits for the host to transmit the
         bootloader code through the USB-C port, load and run it.

.. seealso::

    :ref:`axon-cm-downloads`
