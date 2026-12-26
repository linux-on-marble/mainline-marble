# Hardware support

Xiaomi POCO F5 and Redmi Note 12 Turbo use the Marble board and Qualcomm SM7475.
RAM and storage capacities vary by model. The tables cover user-visible features and the underlying controllers, PHYs
and support blocks.
“Unverified” means no functional result is established. “Not implemented” means
that board or driver integration is missing.

## Processor, memory and system fabric

| Component | Linux support | Status and limitations |
| --- | --- | --- |
| CPU cores | One Cortex-X2, three Cortex-A710, four Cortex-A510 | Working |
| CPU frequency scaling | Qualcomm EPSS/cpufreq-hw, three policies | Working |
| CPU idle and system suspend | PSCI | Suspend and power-button wakeup work; idle power needs improvement |
| Interrupt controller | ARM GICv3 and ITS | Working |
| System timer | ARM architected timer | Working |
| Memory | LPDDR5, firmware-supplied memory map | Working; 8/12/16 GiB variants exist |
| Shared memory | Qualcomm SMEM | Working |
| Hardware locks | Qualcomm hardware spinlocks | Working |
| DMA address translation | ARM SMMU, Qualcomm GPU SMMU | Working for active devices |
| Interconnects | Qualcomm RPMh BCM voter, SM8450 NoCs, EPSS L3 | Working |
| System clocks | GCC, RPMh clocks, AOSS, RPMh power domains | Working; unused-resource power collapse remains incomplete |
| Display clocks | DISPCC and DSI PLL | Working |
| GPU clocks | GPUCC and GMU | Working |
| Camera clocks | CAMCC | Working |
| Video clocks | VIDEOCC | Working |
| GPIO and pin control | SM8450/SM8475 TLMM and SPMI GPIO | Working |
| Peripheral buses | GENI/QUP I²C, SPI and UART; SPMI | Working for connected peripherals |
| QCE crypto accelerator | Qualcomm QCE | Driver disabled by its kernel BROKEN dependency; CPU cryptography remains available |

## Storage and USB

| Component | Linux support | Status and limitations |
| --- | --- | --- |
| Internal storage | UFS 3.1, Qualcomm UFS host | Working |
| Storage PHY | Qualcomm QMP UFS, SM8475 configuration | Working |
| UFS reset | TLMM UFS reset GPIO | Working |
| USB controller | Qualcomm DWC3 | Working; the device exposes USB 2.0 |
| USB PHY | Synopsys eUSB2 | Working |
| USB repeater | NXP PTN3222 | Working |
| USB-C connector and role switching | PMIC GLINK, Type-C | Working |
| USB networking | RNDIS in initramfs; NCM in userspace | Working |
| USB mass storage | U-Boot UMS | Working |
| USB host/OTG | DWC3 host mode | Working |
| USB audio accessories | USB Audio Class | Unverified |
| Root filesystem encryption | dm-crypt | Working |
| MicroSD slot | — | Not present |
| DisplayPort output | — | Not present |

UFS exposes several LUNs. The Linux installation uses LUN 0 with 4096-byte logical
sectors. See [installation](installation.md) for supported storage layouts.

## Display, graphics and input

| Component | Linux support | Status and limitations |
| --- | --- | --- |
| Display controller | Qualcomm DPU/DRM MSM | Working |
| DSI host and PHY | SM8450 host, SM8475 4 nm PHY | Working |
| Display compression | DSC | Working |
| Panel and backlight | Xiaomi M16T AMOLED, 1080 × 2400 | Working |
| GPU | Adreno 725, DRM MSM, Freedreno/Turnip | Working |
| GPU management | GMU | Working |
| Touchscreen | Goodix GT9916S, Berlin SPI | Working |
| Power and volume buttons | PMIC PON and GPIO keys | Working |
| Haptics | PM8350B HAP520, input force feedback | Working |
| Side fingerprint reader | — | Not implemented |

## Wireless and modem

| Component | Linux support | Status and limitations |
| --- | --- | --- |
| Wi-Fi | WCN6855 hw2.1, ath11k PCIe | Working with degraded signal and throughput, including at 5 GHz |
| Wi-Fi transport | PCIe1, SM8475 QMP Gen3 x1 PHY, MHI | Working |
| Wireless power | WCN6855 PMU regulators and enable GPIOs | Working |
| Bluetooth | WCN6855, Qualcomm UART HCI, BlueZ | Working |
| Bluetooth audio | A2DP | Working |
| Modem processor | Qualcomm MPSS remoteproc | Working |
| Modem services | QRTR, QMI, ModemManager | Working |
| Packet accelerator | Qualcomm IPA 5.1, RMNET/QMAP | Working |
| SIM slot 1 | QMI UIM | Working |
| SIM slot 2 | QMI UIM | Disabled by device policy |
| SMS | ModemManager | Working |
| Mobile data | IPA and NetworkManager | Working; use SIM slot 1 |
| GNSS | QMI LOC and modem GNSS engine | Working with Android-framework client registration |
| Assisted GNSS | XTRA orbit data | Not working |
| NFC | NXP NCI I2C, Linux NFC interface | Integrated; controller initialization and tag reading are unverified |

Wi-Fi signal strength and throughput are known problems. Factory WLAN MAC address
provisioning is not implemented; the connection address can differ from the
factory address. Successful association does not establish normal RF performance.

## Audio

| Component | Linux support | Status and limitations |
| --- | --- | --- |
| Audio DSP | ADSP and AudioReach APM | Working |
| Audio transport | GPR, LPASS clocks and shared-memory audio | Working |
| Speaker interface | Tertiary TDM0 | Working |
| Speaker amplifiers | Two AW88263S, aw88261 driver | Working; digital-supply provider is not identified in DT |
| Stereo speakers | Top and bottom amplifiers | Working |
| Earpiece | Top amplifier in Receiver mode, GPIO52 output switch | Working |
| Codec | WCD9385 | Working |
| Codec transport | SoundWire RX/TX, LPASS RX/TX macros | Partial; RX bus clash and codec parity errors |
| Main microphone | WCD9385 ADC1 and LPASS TX decimators | Working |
| Additional built-in microphone | WCD9385 ADC4 | Unverified |
| 3.5 mm headphone output | WCD9385 RX codec DMA | Unverified |
| 3.5 mm headset microphone | WCD9385 ADC2 | Unverified |
| Handset calls | Hostless AudioReach voice graphs and ALSA UCM | Working |
| Speakerphone calls | Amplifier Voice routing | Unverified |

Internal audio uses ALSA UCM and supports the existing audio server. HiFi provides
media playback and capture; Voice Call provides the telephony policy endpoints.
The amplifier DVDD connections remain unresolved board-description requirements.

## Cameras and video

| Component | Linux support | Status and limitations |
| --- | --- | --- |
| Camera subsystem | Qualcomm Titan 680 CAMSS | Working |
| Camera control | Qualcomm CCI, two controllers | Working |
| Main camera | OV64B40, C-PHY | Working at 4624 × 3472 RAW10 |
| Ultrawide camera | IMX355, D-PHY | Working |
| Camera supplies | PM8008J and board regulators | Working |
| Camera processing | libcamera simple pipeline and software ISP | Working |
| Main-camera lens control | GT9764 with the DW9768 V4L2 driver | Integrated; lens movement and focus range are unverified |
| Main-camera OIS | — | Not implemented |
| Front camera | Samsung S5K3P9, four-lane D-PHY | Working at 2304 × 1728 RAW10 |
| Macro camera | GalaxyCore GC02M1, one-lane D-PHY | Working at 1600 × 1200 RAW10 |
| Rear flash | PM8350C flash LED, channels 1 and 4 | Unverified |
| Video processor | Qualcomm VPU2, Iris V4L2 | Working |
| Hardware video decoding | Iris | Working |
| Hardware video encoding | Iris | Working |

Hardware codec availability does not imply that every camera or media application
uses it. GStreamer can provide the hardware codec pipeline. Camera capture remains
limited by the sensor modes, ISP configuration and camera application support. The
standard libcamera package supports capture; optional sensor helpers are
described in [development](development.md).

## Sensors and auxiliary processors

| Component | Linux support | Status and limitations |
| --- | --- | --- |
| Sensor DSP | SLPI remoteproc | Working |
| Sensor transport | FastRPC, HexagonRPC, SSC | Working |
| Accelerometer | SLPI sensor stack | Working |
| Gyroscope | SLPI sensor stack | Working |
| Magnetometer | SLPI sensor stack | Working; heading calibration is incomplete |
| Ambient light | SLPI sensor stack | Working |
| Proximity | SLPI sensor stack | Working |
| Compute DSP | CDSP remoteproc and FastRPC | Firmware and capability queries work; application workloads are unverified |
| Remote processor messaging | GLINK, RPMSG and subsystem restart services | Working |
| Remote filesystem | RMTFS and TQFTP | Working |
| Infrared transmitter | SPI13, ir-spi | Driver integrated; transmission is unverified |

## Power, charging and thermal monitoring

| Component | Linux support | Status and limitations |
| --- | --- | --- |
| PMIC access | Qualcomm SPMI | Working |
| Power management ICs | PMK8350, PM8350, PM8350B, PM8350C, PMR735A, PM8450 | Working for enabled functions |
| Regulators | RPMh regulators, PM8008 and board GPIO regulators | Working; amplifier DVDD wiring is unresolved |
| Battery monitoring | ADSP battery manager, PMIC GLINK | Capacity, current and power reporting work |
| Charging | PMIC charger and battery-manager interface | Working; full charging-mode coverage is unverified |
| SoC temperature | TSENS | Working |
| PMIC temperature | PMIC thermal alarms and ADC7 | Working |
| Board temperature | Eight ADC7 thermistor inputs | Available |
| RTC | PMK8350 | Working; firmware owns time setting |
| Suspend and wakeup | PSCI and PMIC/GPIO wake sources | Working; power-button wakeup supported |
| Deep idle power | Clocks, regulators and power domains | Unused resources remain enabled; idle consumption needs improvement |
