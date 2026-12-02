# **ATC Series Release Notes**

## **ATC3520 / ATC3560-IP7-NA4C / ATC3561-NA4C / ATC3562-IP7-NA4M / ATC3563-NA8C/NA8CR**

| Date | Jetpack Version | SoM | Image Version | Kernel version | Release note | Default ship version | 
| :---- | :---- | :---- | :---- | :---- | :---- | :---- | 
| 2026-11-06 | 6.2.2 | Orin NX 4G/8G | 4.3.5.0 | 5.15.185-tegra | 1. [ATC3562]: Supported Sensing SG8-OX08DC-5300-G2G camera. <br> 2. [ATC3562]: Updated Stereolabs driver to v1.4.3. | |
| 2026-09-24 | 6.2.2 | Orin Nano 4G/8G | 4.3.3.0 | 5.15.185-tegra | 1. Supported QCNCM865 Wi-Fi module.<br>2. [ATC3562]: Supported D3 Embedded Discovery PRO camera. | |
| 2026-07-08 | 6.2.2 | Orin Nano 4G/8G | 4.3.0.2 | 5.15.185-tegra | **1.** Disabled automatic updates to prevent associated system errors.<br>**2.** Updated Realtek Wi-Fi module and firmware to improve Access Point (AP) mode stability.<br>**3.** [ATC3561/ATC3562/ATC3563]: Fixed RTL8822CE Wi-Fi module initialization and PCIe errors. <br> **4.** [ATC3562]: Added support for ORBBEC Gemini 335Lg camera. | |
| 2026-06-18 | 6.2.2 | Orin Nano 4G/8G | 4.3.0.1 | 5.15.185-tegra | **1.** Updated MUT SDK to v2.2.77. <br> **2.** Improved the stability and efficiency of KSZ9477 errata writes during bootup. <br>**3.** Disabled shell access in the recovery partition to enhance system security.<br>**4.** Fixed connection drops and severe network latency when using RTL8822CE 2.4GHz Wi-Fi and Bluetooth simultaneously.<br>**5.** Leopard:<br>a. Fixed data interference issues between the two Hawk camera sensors (video feeds, IMU, and S/N codes).<br>b. Fixed Hawk camera hardware synchronization failure.<br>c. [ATC3562]: Added support for hybrid configurations of two Owl cameras and two Hawk cameras.| |
| 2026-04-09 | 6.2.2 | Orin Nano 4G/8G | 4.3.0.0 | 5.15.185-tegra | **1.** Support ATC3560, ATC3561, ATC3562, ATC3563.<br> **2.** Prevent nvargus-daemon crash when no camera dts. <br> **3.** Improve ksz9477s errata script. <br> **4.** Disable USB3 LPM, EEE, ASPM. <br> **5**. Minimum MCU version requirements: <br>AT353R31.bin(ATC3560) <br> AT3561R01.bin(ATC3561) <br> AT35620R02.bin(ATC3562) <br>AT35630R01.bin(ATC3563) | | 
| 2025-10-31 | 6.2 | Orin Nano 4G/8G | 4.2.5.0 | 5.15.148-tegra | **1.** Added support for the Sensing "ISX031C-GMSL2F" GMSL2 camera.<br> **2.** GPS LED reflects module connection status.<br> 3. Restored UEFI recovery boot, removed unbootable flag logic. <br>4. Added support for WMX7207 Wi-Fi module.<br> 5. Added support for LAN8870 module. <br>6. Updated MUT version to v2.2.65. <br>7. EYY0JNOR-2E00: Fix OTG bug ( No ttyACM0 on host). <br>8. ATC3563: Fix OTG bug ( No ttyACM0 while no USB-A device is connected). | ATC3520-IP7-4C-8 | 
| 2025-09-19 | 6.2 | Orin Nano 4G/8G | 4.2.4.0 | 5.15.148-tegra | **1.** Remove NEXCOM from UEFI <br>2. Add power mode 25W | ATC3562-IP7-NA4M-8 <br> ATC3563-NA8C-8 <br> ATC3563-NAA8CR-8| 
| 2025-09-12 | 6.2 | Orin Nano 4G/8G | 4.2.3.1 | 5.15.148-tegra | **1.** Adjust ATC3562 B ver. Pin define. <br> 2. Remove NEXCOM from UEFI. <br> 3. ATC3563 set COM2 to default. <br> 4. Change module name: ATC3520 -> ATC3560. | | 
| 2025-08-15 | 6.2 | Orin Nano 4G/8G | 4.2.3.0 | 5.15.148-tegra | **1.** Support modules:ATC3520 ATC3560 ATC3561 ATC3562 ATC3563. <br>2. Change module name: A. ATC3540 -> ATC3560 B. ATC3521, ATC3541 -> ATC3561 C. ATC3522, ATC3542 -> ATC3562 <br>3. Need to update MCU version to apply module name changing: A. ATC3561: AT35610R01.bin B. ATC3562: AT35620R01.bin <br>4. Orin Nano power mode remove 25w option. <br>5. Add different fan control configs for different modules. <br>6. Add functionality to configure the POE board via I2C. <br>7. If system hangs for over 30 seconds during shutdown, MCU will force a power-off. <br>8. Orin-NX 16G: If fails to enter OS, MCU will force a reboot (WDT timeout: 180s). <br>9. Add support for OS flashing via USB drive (only for Image versions > 4.2.3.0). | ATC3560-IP7-NA4C-8 <br> ATC3561-NA4C-8 | 
| 2025-06-20 | 5.1.2 |  Orin Nano 4G/8G | 3.7.1 | 5.10.120-tegra | **1.** Fix errata applying error, add delay & retry function . | |
| 2025-06-27 | 6.2 | Orin Nano 4G/8G | 4.2.2.0 | 5.15.148-tegra | **1.** If system hangs for over 30 seconds during shutdown, MCU will force a power-off. |  |
| 2025-06-10 | 5.1.2 | Orin Nano 4G/8G | 3.7.0 | 5.10.120-tegra | **1.** Add functionality to configure the POE board via I2C. | |
| 2025-04-18 | 6.2 | Orin Nano | 4.2.1.1 | 5.15.148-tegra | **1. ** Support ATC3522. <br> 2. Change default power mode to super MAXN. | |
| 2025-05-30 | 6.2 | Orin Nano 4G/8G | 4.2.1.0 | 5.15.148-tegra | **1.** Support ATC3520, ATC3521. <br>2. Remove recovery boot, unbootable lead to direct boot. <br>3. Fix sometimes black screen while running nv-oem-config-firstboot issue. |  |
| 2024-12-06 | 5.1.2 | Orin Nano 4G/8G | 3.5.0 | 5.10.120-tegra | **1.** Support ATC3520 series. <br>2. Disable screensaver by default. <br>3. Update MUT version to v2.2.39. <br>4. Fix issue where shutdown is delayed when Ignition is off. <br>5. NVIDIA update: PCN_211361. |  |
| 2024-11-15 | 6.1 | Orin Nano 4G/8G | 4.1.1.0 | 5.15.148-tegra | **1.** Support ATC3520 . |  |
| 2024-07-16 | 5.1.1 | Orin Nano 4G/8G | 2.1.0 | 5.10.104-tegra | **1.** Fix RTC issue. <br>2. Disable power saving. <br>3. Add acpi event, enable ignition power off. |  |
| 2023-11-09 | 5.1.1 | Orin Nano 4G/8G | 1.9.0 | 5.10.104-tegra | **1.** Fix otg hot-plug issue. <br>2. Fix NVMe status led always on. | |
| 2023-10-13 | 5.1.1 | Orin Nano 4G/8G | 1.7.0 | 5.10.104-tegra | **1.** Support MIPI Camera. | |
| 2023-09-18 | 5.1.1 | Orin Nano 4G/8G | 1.6.0 | 5.10.104-tegra | **1.** Support ATC3520 4G. | |
| 2023-09-01 | 5.1.1 | Orin Nano 8G | 1.5.0 | 5.10.104-tegra | **1.** Add mipi patch - led. | |

## **ATC3530**

| Date | Jetpack Version | SoM | Image Version | Kernel version | Release note | Default ship version |
| :---- | :---- | :---- | :---- | :---- | :---- | :---- |
| 2025-07-09 | 5.1.3 | Xavier NX 8G/16G | 3.8.0 | 5.10.192-tegra | 1. Remove recovery boot, unbootable lead to direct boot. |  |
| 2024-10-11 | 5.1.3 | Xavier NX 8G/16G | 3.4.0 | 5.10.192-tegra | 1. Fix intermittent boot issues with no HDMI display. <br>2. Resolve MIPI camera startup failure on specific boards. <br>3. Fix occasional USB 3.0 functionality issues during boot. <br>4. Add LED functionality for the WMX6218 Wi-Fi module. | ATC3530-IP7-4C <br> ATC3530-IP7-4C-16 |
| 2024-09-19 | 4.6 | Xavier NX 8G/16G | 2.4.0 | 4.9.253-tegra | 1. Add LED indicator functionality for the WMX6218 Wi-Fi module. <br>2. Fix GPS detection issue with WIFI module WMX6218 . |  |
| 2024-08-02 | 5.1.3 | Xavier NX 8G/16G | 3.3.0 | 5.10.192-tegra | 1. Support ATC3530 8G/16G. |  |
| 2024-07-17 | 5.0.2 | Xavier NX 8G/16G | 3.1.0 | 5.10.104-tegra | 1. Fix RTC issue. <br>2. Disable power saving. <br>3. Add acpi event, enable ignition power off. |  |
| 2023-08-08 | 4.6 | Xavier NX 8G/16G | 2.3.0 | 4.9.253-tegra | 1. Support ATC3530 8G/16G. |  |
| 2023-04-14 | 4.6 | Xavier NX 8G/16G | 2.2.0 | 4.9.253-tegra | 1. updated MIPI driver for zoom camera. |  |
| 2023-03-25 | 4.6 | Xavier NX 8G/16G | 2.1.0 | 4.9.253-tegra | 1. updated MIPI driver for zoom camera. |  |
| 2023-01-07 | 5.0.2 | Xavier NX 8G/16G | 3.0.0 | 5.10.104-tegra | 1. updated Jetpack version to 5.0.2. |  |
| 2022-08-12 | 4.6 | Xavier NX 8G/16G | 2.0.0 | 4.9.253-tegra | 1. updated root on SSD & SD card, install SDK script, and User manual. <br>2. fixed TX2-NX SD card issue. |  |
|  | | TX2-NX |  |  |  |  |  
| 2022-06-30 | 4.6 | Xavier NX 8G/16G | 1.1.5 | 4.9.253-tegra | 1. fixed 5G module suspend/resume issue. <br>2. added Quectel RM500Q usb mode script and update driver to v1.2.1. <br>3. updated MUT 2.1.8 and install script. <br>4. opened nvidia l4t sources list. |  |
|  | | TX2-NX | 1.2.2 |  |  |  |  
| 2022-04-28 | 4.6 | Xavier NX 8G/16G | 1.1.4 | 4.9.253-tegra | 1. updated MUT 2.1.7. <br>2. supported Thales PLS62/MV31 modem. <br>3. supported Sierra EM7455 modem. <br>4. supported Intel 8265 WIFI. <br>5. supported Sparklan WPEQ-261ACNI(BT)/ WPEQ-262ACNI(BT) WIFI. 6. fixed cpu/gpu/cv loading issue. |  |
|  | | TX2-NX | 1.2.1 |  |  |  |  
| 2022-03-23 | 4.6 | Xavier NX 8G/16G | 1.1.3 | 4.9.253-tegra | 1. updated MUT 2.1.6. <br>2. supported Quectel EM05/EM06/RM500Q/RM502Q modem. <br>3. supported Huawei ME909s-120/ME909s-821 modem. <br>4. supported Sierra EM7430 modem. <br>5. supported u-blox TOBY-L2 modem. <br>6. fixed fan speed issue. |  |
|  | | TX2-NX | 1.2.0 |  |  |  |  
| 2022-03-03 | 4.6 | Xavier NX 8G/16G | 1.1.2 | 4.9.253-tegra | 1. updated MUT 2.1.5. <br>2. updated CAN bus script. <br>3. supported Sparklan WPEQ-256ACNI WIFI. |  |
| 2022-02-18 | 4.6 | Xavier NX 8G/16G | 1.1.1 | 4.9.253-tegra | 1. supported Telit LM960A18 modem. <br>2. supported Sparklan WPEQ-261ACNI(BT)/ WPEQ-262ACNI(BT) WIFI. <br>3. fixed cpu/gpu/cv loading issue. |  |
| 2022-01-26 | 4.6 | Xavier NX 8G/16G | 1.1.0 | 4.9.253-tegra | 1. first formal version. |  |
|  | | TX2-NX | 1.1.0 |  |  |  |  

## **ATC3540 / ATC3560-IP7-NX4C/NX4CF / ATC3560-IP7-NXAI4CR / ATC3561-NX4CF / ATC3562-IP7-NX4MF / ATC3563-NX8C/NXA8CR**

| Date | Jetpack Version | SoM | Image Version | Kernel version | Release note | Default ship version |
| :---- | :---- | :---- | :---- | :---- | :---- | :---- |
| 2026-11-06 | 6.2.2 | Orin NX 8G/16G | 4.3.5.0 | 5.15.185-tegra | 1. [ATC3562]: Supported Sensing SG8-OX08DC-5300-G2G camera. <br> 2. [ATC3562]: Updated Stereolabs driver to v1.4.3. | |
| 2026-09-24 | 6.2.2 | Orin NX 8G/16G | 4.3.3.0 | 5.15.185-tegra | 1. Supported QCNCM865 Wi-Fi module.<br>2. [ATC3562]: Supported D3 Embedded Discovery PRO camera. | |
| 2026-07-08 | 6.2.2 | Orin NX 8G/16G | 4.3.0.2 | 5.15.185-tegra | **1.** Disabled automatic updates to prevent associated system errors.<br>**2.** Updated Realtek Wi-Fi module and firmware to improve Access Point (AP) mode stability.<br>**3.** [ATC3561/ATC3562/ATC3563]: Fixed RTL8822CE Wi-Fi module initialization and PCIe errors. <br> **4.** [ATC3562]: Added support for ORBBEC Gemini 335Lg camera. | |
| 2026-06-18 | 6.2.2 | Orin NX 8G/16G | 4.3.0.1 | 5.15.185-tegra | **1.** Updated MUT SDK to v2.2.77. <br> **2.** Improved the stability and efficiency of KSZ9477 errata writes during bootup. <br>**3.** Disabled shell access in the recovery partition to enhance system security.<br>**4.** Fixed connection drops and severe network latency when using RTL8822CE 2.4GHz Wi-Fi and Bluetooth simultaneously.<br>**5.** Leopard:<br>a. Fixed data interference issues between the two Hawk camera sensors (video feeds, IMU, and S/N codes).<br>b. Fixed Hawk camera hardware synchronization failure.<br>c. [ATC3562]: Added support for hybrid configurations of two Owl cameras and two Hawk cameras.| |
| 2026-04-09 | 6.2.2 | Orin NX 8G/16G | 4.3.0.0 | 5.15.185-tegra | **1.** Support ATC3560, ATC3561, ATC3562, ATC3563.<br> **2.** Prevent nvargus-daemon crash when no camera dts. <br> **3.** Improve ksz9477s errata script. <br> **4.** Disable USB3 LPM, EEE, ASPM.<br> **5.** Minimum MCU version requirements: <br> AT353R31.bin(ATC3560) <br>AT3561R01.bin(ATC3561) <br> AT35620R02.bin(ATC3562) <br>AT35630R01.bin(ATC3563) | |
| 2025-10-31 | 6.2 | Orin NX 8G/16G | 4.2.5.0 | 5.15.148-tegra | 1. Added support for the Sensing "ISX031C-GMSL2F" GMSL2 camera. <br>2. GPS LED reflects module connection status. <br>3. Restored UEFI recovery boot, removed unbootable flag logic. <br>4. Added support for WMX7207 Wi-Fi module. <br>5. Added support for LAN8870 module. <br>6. Updated MUT version to v2.2.65. <br>7. EYY0JNOR-2E00: Fix OTG bug ( No ttyACM0 on host). <br>8. ATC3563: Fix OTG bug ( No ttyACM0 while no USB-A device is connected). |  |
| 2025-09-19 | 6.2 | Orin NX 8G/16G | 4.2.4.0 | 5.15.148-tegra | 1. Remove NEXCOM from UEFI <br>2. Add power mode 25W | ATC3562-IP7-NX4MF<br> ATC3562-IP7-NX4MF-16<br> ATC3563-NX8C<br>ATC3563-NXA8CR<br>ATC3563-NX8C-16<br>ATC3563-NXA8CR-16 |
| 2025-09-10 | 6.1 | Orin NX 8G/16G | 4.1.9.0 | 5.15.148-tegra | 1. Remove recovery boot, unbootable lead to direct boot. <br>2. Support WMX7207 (WI-FI/BT module). <br>3. Add functionality to configure the POE board via I2C. <br>4. MUT version update to 2.2.58. <br>5. Test_suite version update to 1.3.0. | |
| 2025-09-05 | 6.2 | Orin NX 8G/16G | 4.2.3.1 | 5.15.148-tegra | 1. Adjust ATC3562 B ver. Pin define. <br>2. Remove NEXCOM from UEFI .<br>3. ATC3563 set COM2 to default. | |
| 2025-08-27 | 5.1.2 | Orin NX 8G/16G | 3.9.0 | 5.10.120-tegra | 1. Fix power mode error. <br>2. UEFI remove nexcom logo. <br>3. Remove recovery boot, unbootable lead to direct boot. | |
| 2025-08-15 | 6.2 | Orin NX 8G/16G | 4.2.3.0 | 5.15.148-tegra | 1. Support modules:ATC3520 ATC3560 ATC3561 ATC3562 ATC3563. <br>2. Change module name: A. ATC3540 -> ATC3560 B. ATC3521, ATC3541 -> ATC3561 C. ATC3522, ATC3542 -> ATC3562 <br>3. Need to update MCU version to apply module name changing: A. ATC3561: AT35610R01.bin B. ATC3562: AT35620R01.bin <br>4. Orin Nano power mode remove 25w option. <br>5. Add different fan control configs for different modules. <br>6. Add functionality to configure the POE board via I2C. <br>7. If system hangs for over 30 seconds during shutdown, MCU will force a power-off. <br>8. Orin-NX 16G: If fails to enter OS, MCU will force a reboot (WDT timeout: 180s). <br>9. Add support for OS flashing via USB drive (only for Image versions > 4.2.3.0). | ATC3560-IP7-NX4CF <br> ATC3560-IP7-NX4C <br> ATC3560-IP7-NX4CF-16 <br> ATC3561-NX4CF-16 |
| 2025-02-27 | 6.2 | Orin NX 8G/16G | 4.2.0.0 | 5.15.148-tegra | 1. Support ATC3540, ATC3541. |  |
| 2025-02-04 | 6.0(GA2) | Orin NX 8G/16G | 4.0.4.3 | 5.15.136-tegra | 1. Add CUDA library 12.2, cudnn 8.9.4, openCV 4.10.0 with CUDA support. | |
| 2024-12-06 | 5.1.2 | Orin NX 8G/16G | 3.6.0 | 5.10.120-tegra | 1. Disable screensaver by default. <br> 2. Update MUT version to v2.2.39. <br>3. Fix issue where shutdown is delayed when Ignition is off. <br>4. NVIDIA update: PCN_211361. | |
| 2024-11-29 | 6.1 | Orin NX 8G/16G | 4.1.3.0 | 5.15.148-tegra | 1. Support ATC3540 series. <br> 2. Added MUT 2.2.38. <br>3. Fixed UEFI [FvbNorFlashStandaloneMm] error. | |
| 2024-10-17 | 6.0(GA2) | Orin NX 8G/16G | 4.0.4.2 | 5.15.136-tegra | 1. Update MUT version to v2.2.34.(Fix demoMCU_AP.py execution error. ) | |
| 2024-10-15 | 6.0(GA2) | Orin NX 8G/16G | 4.0.4.1 | 5.15.136-tegra | 1. Fix mipi driver issue on v4.0.4.0. <br>2. Fix no HDMI display when connecting the cable after boot. <br>3. Fix Bluetooth mouse disconnecting immediately issue. <br>4. Add support for EM7421 in qcserial driver. | |
| 2024-09-19 | 6.0(GA2) | Orin NX 8G/16G | 4.0.4.0 | 5.15.136-tegra | 1.  Enable WMX6218 Wi-Fi module led control | |
| 2024-08-23 | 6.0(GA2) | Orin NX 8G/16G | 4.0.2.0 | 5.15.136-tegra | 1. Add Mipi camera driver. <br> 2. Fix BT issue: Find no device when trying to send files(from phone to orin NX). | ATC3540-IP7-4C <br> ATC3540-IP7-4C-16 |
| 2024-08-14 | 6.0 | Orin NX 8G/16G | 4.0.1.0 | 5.15.136-tegra | 1. Support ATC3540 8G/16G. | |
| 2024-07-16 | 5.1.1 | Orin NX 8G/16G | 2.1.0 | 5.10.104-tegra | 1. Fix RTC issue. <br>2. Disable power saving. <br>3. Add acpi event, enable ignition power off. | |
| 2024-03-29 | 5.1.2 | Orin NX 8G/16G | 3.0.0 | 5.10-120-tegra | 1. Update to Jetpack 5.1.2 | |
| 2023-11-09 | 5.1.1 | Orin NX 8G/16G | 1.9.0 | 5.10.104-tegra | 1. Fix otg hot-plug issue. <br>2. Fix NVMe status led always on.| |
| 2023-10-13 | 5.1.1 | Orin NX 8G/16G | 1.7.0 | 5.10.104-tegra | 1. Support MIPI Camera | |
| 2023-09-18 | 5.1.1 | Orin NX 8G/16G | 1.6.0 | 5.10.104-tegra | 1. Fix bug - power mode.| |
| 2023-08-09 | 5.1.1 | Orin NX 8G/16G | 1.3.0 | 5.10.104-tegra | 1. Add mipi patch. 2. Fix hdmi compatibiliy issues. | |
| 2023-06-09 | 5.1.1 | Orin NX 8G/16G | 1.2.0 | 5.10.104-tegra | 1. Add patch to fix booting enviroment temperature below to -20°C. <br> 2. Add LN960 driver. <br> 3. Fix wifi module bug. <br> 4. Kernel module blacklist add BT module, "btusb".| |
| 2023-05-16 | 5.1.1 | Orin NX 8G/16G | 1.0.0 | 5.10.104-tegra | 1. First release. | |

## **ATC3750-6C series**

| Date | Jetpack Version | SoM | Image Version | Kernel version | Release note | Default ship version |
| :---- | :---- | :---- | :---- | :---- | :---- | :---- |
| 2026/11/20 | 7.2.1 | AGX Orin 32G/64G | 5.3.1.0 | 6.8.12-1021-tegra | 1. Support ATC3750-6C 32G/64G series. | |
| 2026-11-03 | 6.2.2 | AGX Orin 32G/64G | 4.3.4.0 | 5.15.185-tegra | 1. Fixed an issue where the 10G Ethernet LED indicator failed to illuminate. | |
| 2026-09-18 | 6.2.2 | AGX Orin 32G/64G | 4.3.2.0 | 5.15.185-tegra | 1. Supported QCNCM865 Wi-Fi module. | |
| 2026-09-08 | 7.2 | AGX Orin 32G/64G | 5.2.1.0 | 6.8.12-1021-tegra | 1. Support ATC3750-6C 32G/64G series. | |
| 2026-07-09 | 6.2.2 | AGX Orin 32G/64G | 4.3.1.2 | 5.15.185-tegra | 1. Disabled automatic updates to prevent associated system errors. <br> 2. Updated Realtek Wi-Fi module and firmware to improve Access Point (AP) mode stability. <br> 3. Supported VIOB-AE10M module. <br> 4. Supported ORBBEC Gemini 335Lg camera. <br> NOTED: OS Image 4.3.1.1 cannot be upgraded to 4.3.1.2 via OTA. | |
| 2026-06-18 | 6.2.2 | AGX Orin 32G/64G | 4.3.1.1 | 5.15.185-tegra | 1. Support ATC375x. <br> 2. Disable USB3 LPM, EEE, ASPM. <br> 3. Prevent nvargus-daemon crash when no camera dts. <br> 4. Fixed WNFQ-268: Wi-Fi module couldn't be disabled through MUT. <br> 5. Disabled shell access in the recovery partition to enhance system security. <br> 6. 6. Fixed connection drops and severe network latency when using RTL8822CE 2.4GHz Wi-Fi and Bluetooth simultaneously. <br> 7. Fixed data interference issues between the two Hawk camera  sensors (video feeds, IMU, and S/N codes). <br> 8. Fixed Hawk camera hardware synchronization failure. <br> 9. Minimum MCU version requirements: AT375R15.bin | |
| 2026-02-13 | 6.1 | AGX Orin 32G/64G | 4.1.11.0 | 5.15.148-tegra | 1. Updated MUT SDK to v2.2.72. <br> 2. Merge the flashing process into a single image for all AGX Orin SoMs system. <br> 3. Supported WNFQ-268AXBT(Wi-Fi/BT) module. <br> 4. Disabled USB Link Power Management. <br> 5. Jetson Orin Field Bulletin – Critical QSPI Software Update. <br> 6. Minimum MCU version requirements: AT375R15.bin | |
| 2025-10-09 | 6.1 | AGX Orin 32G/64G | 4.1.10.0 4.1.10.0_NVMe | 5.15.148-tegra | 1. NVIDIA’s official bug-fix patches. ***(https://elinux.org/Jetson/L4T/r36.4.x_patches)*** |  |
| 2025-08-22 | 6.1 | AGX Orin 32G/64G | 4.1.7.0 4.1.7.0_NVMe | 5.15.148-tegra | 1. UEFI remove nexcom logo. <br>2. Fixed RS232 communction failure at baud rates below 9600 bps. |  |
| 2025-05-09 | 6.1 | AGX Orin 32G/64G | 4.1.2.0_NVMe | 5.15.148-tegra | 1. Supported AGX Orin flash to NVMe. | ATC3750-6C<br>ATC3750-A6CR<br>ATC3750-6C-64<br>ATC3750-A6CR-64<br>ATC3750-6CE-64<br>ATC3750-A6CRE-64 |
| 2024-12-30 | 5.1.1 | AGX Orin 32G/64G | 2.2.0_NVMe | 5.10.104-tegra | 1. Supported AGX Orin flash to NVMe. |  |
| 2024-11-25 | 5.1.1 | AGX Orin 32G/64G | 2.2.0 | 5.10.104-tegra | 1. Added MUT 2.2.38. <br>2. Fixed otg(host) can't detect device at first time. <br>3. Set Ubuntu 'Power Saving -> Blank Screen' option to 'Never' as default. <br>4. Disable ubuntu 'logout-prompt' to fixed ignition off can't power-off issue. <br>5. NVIDIA PCN_210100 patch. |  |
| 2024-11-22 | 6.1 | AGX Orin 32G/64G | 4.1.2.0 | 5.15.148-tegra | 1. Add MUT 2.2.38 <br> 2. Fixed UEFI  [FvbNorFlashStandaloneMm] error. <br> 3. Support ATC3750-6C 32G/64G series.| |
| 2024-08-30 | 6.0(GA2) | AGX Orin 32G/64G | 4.0.3.0 | 5.15.136-tegra | 1. Added MUT 2.2.28. <br>2. Replace Pulseaudio with PipeWire. <br>3. Fixed ATC3750-6C SD card benchmark too low issue. | |
| 2024-07-05 | 6.0 | AGX Orin 32G/64G | 4.0.0.0 | 5.15.136-tegra | 1. Support ATC3750-6C 32G/64G series | |
| 2024-02-22 | 5.1.1 | AGX Orin 32G/64G | 2.0.0 | 5.10.104-tegra | 1. Added MUT 2.2.20. <br> 2. Disable Ethernet EEE function. <br> 3. NVIDIA support new DRAM & eMMC patch. | |
| 2023-09-22 | 5.1.1 | AGX Orin 32G/64G | 1.4.0 | 5.10.104-tegra | 1. Fixed ZQ802XRACB(rtl8821ae) panic issue. <br>2. Fixed AX-210 bluetooth can't connect issue. <br>3. Fixed Azurewave AW-XM458MA reboot won't detect issue. <br>4. Enabled KSZ9477 Jumbo Frame setting. |  |
| 2023-06-09 | 5.1.1 | AGX Orin 32G/64G | 1.2.0 | 5.10.104-tegra | 1. Supported Telit LN960A16 modules. <br>2. Fixed Azurewave AW-XM458MA can't detect Wi-Fi issue. <br>3. NVIDIA fixed an issue with booting temperature below -20 degree centigrade. |  |
| 2023-05-24 | 5.1.1 | AGX Orin 32G/64G | 1.1.0 | 5.10.104-tegra | 1. Disabled Suspend function. |  |
| 2023-05-10 | 5.1.1 | AGX Orin 32G/64G | 1.0.0 | 5.10.104-tegra | 1. Support AGX Orin 32/64 GB ram SoM. 2. Update xusb firmware for UART receiving data bug. |  |
| 2023-04-14 | 5.0.2 | AGX Orin 32G/64G | 2.0.0 | 5.10.104-tegra | 1. Update to Jetpack 5.0.2. 2. Update xusb firmware for UART receiving data bug. |  |
| 2023-01-09 | 5.0.2 | AGX Orin 32G | 1.0.0 | 5.10.104-tegra | 1. Support AGX Orin 32GB ram SoM. |  |

## **ATC3750-IP7-8M series**

| Date | Jetpack Version | SoM | Image Version | Kernel version | Release note | Default ship version |
| :---- | :---- | :---- | :---- | :---- | :---- | :---- |
| 2026-11-20 | 7.2.1 | AGX Orin 32G/64G | 5.3.1.0 | 6.8.12-1021-tegra | 1. Support ATC3750-8M 32G/64G | |
| 2026-11-3 | 6.2.2 | AGX Orin 32G/64G | 4.3.4.0 | 5.15.185-tegra | 1. Supported automatic Transmit/Receive (TX/RX) switching mode for RS485. <br> 2. Supported eight Owl or eight Hawk cameras. <br> 3. Supported Sensing SG8-OX08DC-5300-G2G camera. <br> 4. Updated Stereolabs driver to v1.4.3. | |
| 2026-09-30 | 6.1 | AGX Orin 32G/64G | 4.1.11.0 | 5.15.148-tegra | 1. Added device alias for Leopard Imaging hawk IMU sensor. <br> 2. Added support for the Jetson Argus API getModuleSerialNumber() on Leopard Imaging Hawk and Owl cameras. <br>3. Set ATC3750-8M as the primary (default) boot configuration in extlinux.conf. <br> 4. Changed the default GMSL2 camera configuration to Leopard Imaging Hawk + Owl(Customized OS for Bonsai). | |
| 2026-09-18 | 6.2.2 | AGX Orin 32G/64G | 4.3.2.0 | 5.15.185-tegra | 1. Supported QCNCM865 Wi-Fi module.<br>2. Fixed an issue where Sensing Cameras had no video output on ports 1, 2, 5, and 6.<br>3. Supported D3 Embedded Discovery PRO camera.| |
| 2026-07-14 | 5.1.1 | AGX Orin 32G/64G | 2.3.1 | 5.10.104-tegra | 1. Disabled PPS debug message. <br> 2. Fixed FAB=502 can't flash issue. | |
| 2026-07-09 | 6.2.2 | AGX Orin 32G/64G | 4.3.1.2 | 5.15.185-tegra | 1. Disabled automatic updates to prevent associated system errors. <br> 2. Updated Realtek Wi-Fi module and firmware to improve Access Point (AP) mode stability. <br> 3. Supported VIOB-AE10M module. <br> 4. Supported ORBBEC Gemini 335Lg camera. <br> NOTED: OS Image 4.3.1.1 cannot be upgraded to 4.3.1.2 via OTA. | |
| 2026-06-18 | 6.2.2 | AGX Orin 32G/64G | 4.3.1.1 | 5.15.185-tegra | 1. Support ATC375x. <br> 2. Disable USB3 LPM, EEE, ASPM. <br> 3. Prevent nvargus-daemon crash when no camera dts. <br> 4. Fixed WNFQ-268: Wi-Fi module couldn't be disabled through MUT. <br> 5. Disabled shell access in the recovery partition to enhance system security. <br> 6. 6. Fixed connection drops and severe network latency when using RTL8822CE 2.4GHz Wi-Fi and Bluetooth simultaneously. <br> 7. Fixed data interference issues between the two Hawk camera  sensors (video feeds, IMU, and S/N codes). <br> 8. Fixed Hawk camera hardware synchronization failure. | |
| 2026-02-26 | 5.1.1 | AGX Orin 32G/64G | 2.3.0 | 5.10.104-tegra | 1. NVIDIA PCN_211461_211462 patch. <br>2. Updated MUT SDK to v2.2.57. <br>3. Set default camera to e-con Systems STURDeCAM31. <br>4. Disabled USB Link Power Management. <br>5. Jetson Orin Field Bulletin – Critical QSPI Software Update. <br>6. Removed Nexcom boot logo. <br>7. Enabled PPS function(GPIO.30, PEE.02). <br>8. Fixed freeze issue during long-duration testing with STURDeCAM31. | |
| 2026-02-13 | 6.1 | AGX Orin 32G/64G | 4.1.11.0 | 5.15.148-tegra | 1. Updated MUT SDK to v2.2.72. <br> 2. Merge the flashing process into a single image for all AGX Orin SoMs system. <br> 3. Supported WNFQ-268AXBT(Wi-Fi/BT) module. <br> 4. Disabled USB Link Power Management. <br> 5. Jetson Orin Field Bulletin – Critical QSPI Software Update. <br> 6. Minimum MCU version requirements: AT376R04.bin | |
| 2025-10-09 | 6.1 | AGX Orin 32G/64G | 4.1.10.0 4.1.10.0_NVMe | 5.15.148-tegra | 1. Added support for the Sensing "ISX031C-GMSL2F" GMSL2 camera. <br>2. Update the StereoLabs GMSL2 driver. <br>3. Fixed an issue where the e-con Systems "STURDeCAM31" could not erase/write the SPI flash. <br>4. Applied NVIDIA’s official bug-fix patches. ***(https://elinux.org/Jetson/L4T/r36.4.x_patches)*** |  |
| 2025-08-28 | 6.1 | AGX Orin 32G/64G | 4.1.8.0 4.1.8.0_NVMe | 5.15.148-tegra | 1. UEFI remove nexcom logo. <br> 2. Fixed RS232 communction failure at baud rates below 9600 bps. <br> 3. ATC3750-IP7-8M support Stereolabs ZED X gmsl2 camera. <br> 4. ApproPho AP-AR0234 supports frame synchronization between two MAX96712 devices using an external sync signal. | ATC3750-IP7-8M<br>ATC3750-IP7-8M-64<br>ATC3750-IP7-WI8MR<br>ATC3750-IP7-WI8MR-64 |
| 2025-08-22 | 6.1 | AGX Orin 32G/64G | 4.1.7.0 4.1.7.0_NVMe | 5.15.148-tegra | 1. UEFI remove nexcom logo. <br>2. Fixed RS232 communction failure at baud rates below 9600 bps. <br>3. Fix "STURDeCAM31" GMSL2 camera compatibility issue. <br>4. Added support for the "STURDeCAM25" GMSL2 camera. <br>5. Added support for the "StereoLabs" GMSL2 camera. |  |
| 2025-07-25 | 6.1 | AGX Orin 32G/64G | 4.1.6.0 4.1.6.0_NVMe | 5.15.148-tegra | 1. Update MUT SDK to v2.2.57. <br> 2. Supported Leopard Imaging Hawk and Owl GMSL2 Camera. | |
| 2025-06-20 | 6.1 | AGX Orin 32G/64G | 4.1.5.0 4.1.5.0_NVMe | 5.15.148-tegra | 1. Remove "rootOnNVMeOrSD" tool. <br> 2. Enable lsm6dsl in-tree driver. <br> 3. Supported ApproPho GMSL2 Camera.(AP-AR0234 / AP-IMX335 / AP-IMX415) <br> 4. Modified e-con Systems driver to supported SerDes x2 lane design. | |
| 2025-05-09 | 6.1 | AGX Orin 32G/64G | 4.1.4.0_NVMe | 5.15.148-tegra | 1. Supported AGX Orin flash to NVMe. |  |
| 2024-12-30 | 5.1.1 | AGX Orin 32G/64G | 2.2.0_NVMe | 5.10.104-tegra | 1. Supported AGX Orin flash to NVMe. |  |
| 2024-12-10 | 6.1 | AGX Orin 32G/64G | 4.1.4.0 | 5.15.148-tegra | 1. Supported e-con System GMSL2 Camera (STURDeCAM21 / *STURDeCAM25 / STURDeCAM31) | |
| 2024-11-25 | 5.1.1 | AGX Orin 32G/64G | 2.2.0 | 5.10.104-tegra | 1. Added MUT 2.2.38. <br>2. Fixed otg(host) can't detect device at first time. <br>3. Set Ubuntu 'Power Saving -> Blank Screen' option to 'Never' as default. <br>4. Disable ubuntu 'logout-prompt' to fixed ignition off can't power-off issue. <br>5. NVIDIA PCN_210100 patch. |  |
| 2024-11-01 | 6.1 | AGX Orin 32G/64G | 4.1.0.0 | 5.15.148-tegra | 1. Added MUT 2.2.36. <br>2. Support ATC3750-8M 32G/64G. <br>3. Added support for the "STURDeCAM31" GMSL2 camera. (Currently, only supports 4 cameras) |  |
| 2023-09-22 | 5.1.1 | AGX Orin 32G/64G | 1.4.0 | 5.10.104-tegra | 1. Fixed ZQ802XRACB(rtl8821ae) panic issue. <br>2. Fixed AX-210 bluetooth can't connect issue. <br>3. Fixed Azurewave AW-XM458MA reboot won't detect issue. <br>4. Enabled KSZ9477 Jumbo Frame setting. |  |
| 2023-06-09 | 5.1.1 | AGX Orin 32G/64G | 1.2.0 | 5.10.104-tegra | 1. Supported Telit LN960A16 modules. <br>2. Fixed Azurewave AW-XM458MA can't detect Wi-Fi issue. <br>3. NVIDIA fixed an issue with booting temperature below -20 degree centigrade. |  |
| 2023-05-24 | 5.1.1 | AGX Orin 32G/64G | 1.1.0 | 5.10.104-tegra | 1. Disabled Suspend function. |  |
| 2023-05-10 | 5.1.1 | AGX Orin 32G/64G | 1.0.0 | 5.10.104-tegra | 1. Support AGX Orin 32/64 GB ram SoM. <br>2. Update xusb firmware for UART receiving data bug. |  |

