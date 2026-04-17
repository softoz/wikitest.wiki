### Single board computers

------------------------------------------------------------------------

#### Raspberry Pi A/B/A+/B+/Zero/ZeroW/CM1

| Peripheral | Type | Status | Notes | Unit |
|----|----|----|----|----|
| DMA | DMA controller |<span style="background-color: green"> Supported |  | [[BCM2708|Unit-BCM2708]] |
| GPIO | GPIO controller |<span style="background-color: green"> Supported |  | [[BCM2708|Unit-BCM2708]] |
| SDHCI | eMMC/SD/SDIO host controller |<span style="background-color: green"> Supported | Primary eMMC/SD controller | [[BCM2708|Unit-BCM2708]] |
| SDHOST | eMMC/SD host controller |<span style="background-color: green"> Supported | Secondary eMMC/SD controller | [[BCMSDHOST|Unit-BCMSDHOST]] |
| USB | DWCOTG host controller |<span style="background-color: green"> Supported |  | [[DWCOTG|Unit-DWCOTG]] |
| IRQ | Interrupt controller |<span style="background-color: green"> Supported |  | [[Platform|Unit-Platform]] |
| FIQ | Interrupt controller |<span style="background-color: green"> Supported |  | [[Platform|Unit-Platform]] |
| Timer | System timer |<span style="background-color: orange"> Planned | Used internally by Ultibo core |  |
| ARM Timer | ARM SP804 Timer |<span style="background-color: green"> Supported |  | [[BCM2708|Unit-BCM2708]] |
| UART0 | PL011 UART device |<span style="background-color: green"> Supported |  | [[BCM2708|Unit-BCM2708]] |
| UART1 | Mini (AUX) UART device |<span style="background-color: orange"> Planned |  |  |
| BSC0 | I2C controller |<span style="background-color: green"> Supported |  | [[BCM2708|Unit-BCM2708]] |
| BSC1 | I2C controller |<span style="background-color: green"> Supported |  | [[BCM2708|Unit-BCM2708]] |
| BSC2 | I2C controller |<span style="background-color: green"> Supported | Dedicated to the HDMI interface | [[BCM2708|Unit-BCM2708]] |
| SPI0 | SPI master device |<span style="background-color: green"> Supported |  | [[BCM2708|Unit-BCM2708]] |
| SPI1 | AUX SPI master device |<span style="background-color: orange"> Planned |  |  |
| SPI2 | AUX SPI master device |<span style="background-color: orange"> Planned |  |  |
| PCM/I2S | PCM/I2S audio controller |<span style="background-color: orange"> Planned |  |  |
| SPI Slave | SPI slave device |<span style="background-color: red"> Not planned | Device is faulty |  |
| BSC Slave | I2C slave device |<span style="background-color: green"> Supported |  | [[BCM2708|Unit-BCM2708]] |
| PWM | PWM controller |<span style="background-color: green"> Supported |  | [[BCM2708|Unit-BCM2708]] |
| PWM Audio | PWM audio output |<span style="background-color: orange"> Planned |  |  |
| Random | Random Number Generator |<span style="background-color: green"> Supported |  | [[BCM2708|Unit-BCM2708]] |
| Watchdog | Watchdog Timer |<span style="background-color: green"> Supported |  | [[BCM2708|Unit-BCM2708]] |
| USB OTG | USB On-The-Go mode |<span style="background-color: orange"> Planned | A/A+/Zero/ZeroW/CM1 only |  |
| WiFi | BCM43438 WiFi controller |<span style="background-color: deeppink"> In progress | ZeroW only |  |
| Bluetooth | BCM43438 Bluetooth host |<span style="background-color: orange"> Planned | ZeroW only |  |
| LAN | SMSC LAN9512/14 network |<span style="background-color: green"> Supported | B/B+ only | [[SMSC95XX|Unit-SMSC95XX]] |
| Firmware | Mailbox |<span style="background-color: green"> Supported |  | [[Platform|Unit-Platform]] |
|  | Clock (On/Off/Rate/Min/Max) |<span style="background-color: green"> Supported |  | [[Platform|Unit-Platform]] |
|  | Power (On/Off) |<span style="background-color: green"> Supported |  | [[Platform|Unit-Platform]] |
|  | Voltage (Value/Min/Max) |<span style="background-color: green"> Supported |  | [[Platform|Unit-Platform]] |
|  | Temperature |<span style="background-color: green"> Supported |  | [[Platform|Unit-Platform]] |
| VC4 GPU | Framebuffer |<span style="background-color: green"> Supported |  | [[BCM2708|Unit-BCM2708]] |
|  | DispmanX |<span style="background-color: green"> Supported |  |  |
|  | OpenGLES |<span style="background-color: green"> Supported |  |  |
|  | OpenMAX |<span style="background-color: green"> Supported |  |  |
|  | MMAL |<span style="background-color: green"> Supported |  |  |
|  | OpenVG |<span style="background-color: green"> Supported |  | [[OpenVG|Unit-OpenVG]] |
|  | VCHIQ |<span style="background-color: green"> Supported |  | [[VC4VCHIQ|Unit-VC4VCHIQ]] |
|  | HDMI CEC |<span style="background-color: green"> Supported |  |  |
|  | GENCMD |<span style="background-color: green"> Supported | Firmware information and diagnostics |  |
| LEDs | Power and Activity |<span style="background-color: green"> Supported | Not available on Zero/ZeroW | [[Platform|Unit-Platform]] |

#### Raspberry Pi 2B/3B/CM3/3B+/3A+/CM3+/Zero2W

| Peripheral | Type | Status | Notes | Unit |
|----|----|----|----|----|
| DMA | DMA controller |<span style="background-color: green"> Supported |  | [[BCM2709|Unit-BCM2709]] / [[BCM2710|Unit-BCM2710]] |
| GPIO | GPIO controller |<span style="background-color: green"> Supported |  | [[BCM2709|Unit-BCM2709]] / [[BCM2710|Unit-BCM2710]] |
| SDHCI | eMMC/SD/SDIO host controller |<span style="background-color: green"> Supported | Primary eMMC/SD controller | [[BCM2709|Unit-BCM2709]] / [[BCM2710|Unit-BCM2710]] |
| SDHOST | eMMC/SD host controller |<span style="background-color: green"> Supported | Secondary eMMC/SD controller | [[BCMSDHOST|Unit-BCMSDHOST]] |
| USB | DWCOTG host controller |<span style="background-color: green"> Supported |  | [[DWCOTG|Unit-DWCOTG]] |
| IRQ | Interrupt controller |<span style="background-color: green"> Supported |  | [[Platform|Unit-Platform]] |
| FIQ | Interrupt controller |<span style="background-color: green"> Supported |  | [[Platform|Unit-Platform]] |
| Timer | System timer | Planned | Used internally by Ultibo core |  |
| ARM Timer | ARM SP804 Timer |<span style="background-color: green"> Supported |  | [[BCM2709|Unit-BCM2709]] / [[BCM2710|Unit-BCM2710]] |
| Local Timer | Local peripheral timer |<span style="background-color: orange"> Planned |  |  |
| Local Mailbox | Inter processor mailboxes |<span style="background-color: orange"> Planned |  |  |
| Generic Timer | ARM generic timer |<span style="background-color: orange"> Planned | Used internally by Ultibo core |  |
| UART0 | PL011 UART device |<span style="background-color: green"> Supported |  | [[BCM2709|Unit-BCM2709]] / [[BCM2710|Unit-BCM2710]] |
| UART1 | Mini (AUX) UART device |<span style="background-color: orange"> Planned |  |  |
| BSC0 | I2C controller |<span style="background-color: green"> Supported |  | [[BCM2709|Unit-BCM2709]] / [[BCM2710|Unit-BCM2710]] |
| BSC1 | I2C controller |<span style="background-color: green"> Supported |  | [[BCM2709|Unit-BCM2709]] / [[BCM2710|Unit-BCM2710]] |
| BSC2 | I2C controller |<span style="background-color: green"> Supported | Dedicated to the HDMI interface | [[BCM2709|Unit-BCM2709]] / [[BCM2710|Unit-BCM2710]] |
| SPI0 | SPI master device |<span style="background-color: green"> Supported |  | [[BCM2709|Unit-BCM2709]] / [[BCM2710|Unit-BCM2710]] |
| SPI1 | AUX SPI master device |<span style="background-color: orange"> Planned |  |  |
| SPI2 | AUX SPI master device |<span style="background-color: orange"> Planned |  |  |
| PCM/I2S | PCM/I2S audio controller |<span style="background-color: orange"> Planned |  |  |
| SPI Slave | SPI slave device |<span style="background-color: red"> Not planned | Device is faulty |  |
| BSC Slave | I2C slave device |<span style="background-color: green"> Supported |  | [[BCM2709|Unit-BCM2709]] / [[BCM2710|Unit-BCM2710]] |
| PWM | PWM controller |<span style="background-color: green"> Supported |  | [[BCM2709|Unit-BCM2709]] / [[BCM2710|Unit-BCM2710]] |
| PWM Audio | PWM audio output | Planned |  |  |
| Random | Random Number Generator |<span style="background-color: green"> Supported |  | [[BCM2709|Unit-BCM2709]] / [[BCM2710|Unit-BCM2710]] |
| Watchdog | Watchdog Timer |<span style="background-color: green"> Supported |  | [[BCM2709|Unit-BCM2709]] / [[BCM2710|Unit-BCM2710]] |
| USB OTG | USB On-The-Go mode |<span style="background-color: orange"> Planned | CM3 only |  |
| WiFi | BCM43438 WiFi controller |<span style="background-color: deeppink"> In progress | 3B/3B+/3A+/Zero2W only |  |
| Bluetooth | BCM43438 Bluetooth host |<span style="background-color: orange"> Planned | 3B/3B+/3A+/Zero2W only |  |
| LAN | SMSC LAN9514 network |<span style="background-color: green"> Supported |  | [[SMSC95XX|Unit-SMSC95XX]] |
|  | Microchip LAN78XX network |<span style="background-color: green"> Supported | 3B+ only | [[LAN78XX|Unit-LAN78XX]] |
| Firmware | Mailbox |<span style="background-color: green"> Supported |  | [[Platform|Unit-Platform]] |
|  | Clock (On/Off/Rate/Min/Max) |<span style="background-color: green"> Supported |  | [[Platform|Unit-Platform]] |
|  | Power (On/Off) |<span style="background-color: green"> Supported |  | [[Platform|Unit-Platform]] |
|  | Voltage (Value/Min/Max) |<span style="background-color: green"> Supported |  | [[Platform|Unit-Platform]] |
|  | Temperature |<span style="background-color: green"> Supported |  | [[Platform|Unit-Platform]] |
|  | Virtual GPIO |<span style="background-color: green"> Supported | 3B/CM3/3B+/3A+/CM3+ only | [[Platform|Unit-Platform]] |
|  | GPIO Expander |<span style="background-color: green"> Supported | 3B/CM3/3B+/3A+/CM3+ only | [[Platform|Unit-Platform]] / [[RPiGPIOExpander|Unit-RPIGPIOEXPANDER]] |
| VC4 GPU | Framebuffer |<span style="background-color: green"> Supported |  | [[BCM2709|Unit-BCM2709]] / [[BCM2710|Unit-BCM2710]] |
|  | DispmanX |<span style="background-color: green"> Supported |  |  |
|  | OpenGLES |<span style="background-color: green"> Supported |  |  |
|  | OpenMAX |<span style="background-color: green"> Supported |  |  |
|  | MMAL |<span style="background-color: green"> Supported |  |  |
|  | OpenVG |<span style="background-color: green"> Supported |  | [[OpenVG|Unit-OpenVG]] |
|  | VCHIQ |<span style="background-color: green"> Supported |  | [[VC4VCHIQ|Unit-VC4VCHIQ]] |
|  | HDMI CEC |<span style="background-color: green"> Supported |  |  |
|  | GENCMD |<span style="background-color: green"> Supported | Firmware information and diagnostics |  |
| LEDs | Power and Activity |<span style="background-color: green"> Supported | Requires RPiGPIOExpander unit for 3B/3B+/3A+ | [[Platform|Unit-Platform]] |

#### Raspberry Pi 4B/400/CM4

| Peripheral | Type | Status | Notes | Unit |
|----|----|----|----|----|
| DMA | DMA controller |<span style="background-color: green"> Supported | Includes DMA 40-bit channel support | [[BCM2711|Unit-BCM2711]] |
| GPIO | GPIO controller |<span style="background-color: green"> Supported |  | [[BCM2711|Unit-BCM2711]] |
| MMC0 | eMMC/SD/SDIO host controller |<span style="background-color: green"> Supported |  | [[BCM2711|Unit-BCM2711]] |
| MMC1 | eMMC/SD host controller |<span style="background-color: green"> Supported |  | [[BCMSDHOST|Unit-BCMSDHOST]] |
| MMC2 | eMMC/SD host controller |<span style="background-color: green"> Supported |  | [[BCM2711|Unit-BCM2711]] |
| USB | DWCOTG host controller |<span style="background-color: green"> Supported | Available on USB-C port only | [[DWCOTG|Unit-DWCOTG]] |
| USB | XHCI host controller |<span style="background-color: deeppink"> In progress |  | [[XHCI|Unit-XHCI]] |
| PCIe | PCIe host controller |<span style="background-color: deeppink"> In progress |  | [[BRCMSTBPCIE|Unit-BRCMSTBPCIE]] |
| IRQ | Interrupt controller |<span style="background-color: green"> Supported |  | [[Platform|Unit-Platform]] |
| FIQ | Interrupt controller |<span style="background-color: green"> Supported |  | [[Platform|Unit-Platform]] |
| IPI | Software interrupt |<span style="background-color: green"> Supported |  | [[Platform|Unit-Platform]] |
| LPAE | Large Physical Address Extension |<span style="background-color: green"> Supported |  | [[Platform|Unit-Platform]] |
| Timer | System timer | Planned | Used internally by Ultibo core |  |
| ARM Timer | ARM SP804 Timer |<span style="background-color: green"> Supported |  | [[BCM2711|Unit-BCM2711]] |
| Local Timer | Local peripheral timer |<span style="background-color: orange"> Planned |  |  |
| Local Mailbox | Inter processor mailboxes |<span style="background-color: orange"> Planned |  |  |
| Generic Timer | ARM generic timer |<span style="background-color: orange"> Planned | Used internally by Ultibo core |  |
| UART0 | PL011 UART device |<span style="background-color: green"> Supported |  | [[BCM2711|Unit-BCM2711]] |
| UART1 | Mini (AUX) UART device |<span style="background-color: orange"> Planned |  |  |
| UART2 | PL011 UART device |<span style="background-color: green"> Supported |  | [[BCM2711|Unit-BCM2711]] |
| UART3 | PL011 UART device |<span style="background-color: green"> Supported |  | [[BCM2711|Unit-BCM2711]] |
| UART4 | PL011 UART device |<span style="background-color: green"> Supported |  | [[BCM2711|Unit-BCM2711]] |
| UART5 | PL011 UART device |<span style="background-color: green"> Supported |  | [[BCM2711|Unit-BCM2711]] |
| I2C0 | I2C controller |<span style="background-color: green"> Supported |  | [[BCM2711|Unit-BCM2711]] |
| I2C1 | I2C controller |<span style="background-color: green"> Supported |  | [[BCM2711|Unit-BCM2711]] |
| I2C2 | I2C controller |<span style="background-color: green"> Supported | Dedicated to the HDMI interface | [[BCM2711|Unit-BCM2711]] |
| I2C3 | I2C controller |<span style="background-color: green"> Supported |  | [[BCM2711|Unit-BCM2711]] |
| I2C4 | I2C controller |<span style="background-color: green"> Supported |  | [[BCM2711|Unit-BCM2711]] |
| I2C5 | I2C controller |<span style="background-color: green"> Supported |  | [[BCM2711|Unit-BCM2711]] |
| I2C6 | I2C controller |<span style="background-color: green"> Supported |  | [[BCM2711|Unit-BCM2711]] |
| I2C7 | I2C controller |<span style="background-color: green"> Supported | Dedicated to the HDMI interface | [[BCM2711|Unit-BCM2711]] |
| SPI0 | SPI master device |<span style="background-color: green"> Supported |  | [[BCM2711|Unit-BCM2711]] |
| SPI1 | AUX SPI master device |<span style="background-color: orange"> Planned |  |  |
| SPI2 | AUX SPI master device |<span style="background-color: orange"> Planned |  |  |
| SPI3 | SPI master device |<span style="background-color: green"> Supported |  | [[BCM2711|Unit-BCM2711]] |
| SPI4 | SPI master device |<span style="background-color: green"> Supported |  | [[BCM2711|Unit-BCM2711]] |
| SPI5 | SPI master device |<span style="background-color: green"> Supported |  | [[BCM2711|Unit-BCM2711]] |
| SPI6 | SPI master device |<span style="background-color: green"> Supported |  | [[BCM2711|Unit-BCM2711]] |
| PCM/I2S | PCM/I2S audio controller |<span style="background-color: orange"> Planned |  |  |
| SPI Slave | SPI slave device |<span style="background-color: orange"> Planned |  |  |
| I2C Slave | I2C slave device |<span style="background-color: green"> Supported |  | [[BCM2711|Unit-BCM2711]] |
| PWM0 | PWM controller |<span style="background-color: green"> Supported |  | [[BCM2711|Unit-BCM2711]] |
| PWM1 | PWM controller |<span style="background-color: green"> Supported |  | [[BCM2711|Unit-BCM2711]] |
| PWM Audio | PWM audio output |<span style="background-color: orange"> Planned |  |  |
| RTC | Real time clock |<span style="background-color: orange"> Planned | Included on CM4 IO board | [[PCF85063|Unit-PCF85063]] |
| Random | Random Number Generator |<span style="background-color: green"> Supported |  | [[BCM2711|Unit-BCM2711]] |
| Watchdog | Watchdog Timer |<span style="background-color: green"> Supported |  | [[BCM2711|Unit-BCM2711]] |
| USB OTG | DWCOTG USB On-The-Go mode |<span style="background-color: orange"> Planned |  | [[DWCOTG|Unit-DWCOTG]] |
| WiFi | BCM43438 WiFi controller |<span style="background-color: deeppink"> In progress |  |  |
| Bluetooth | BCM43438 Bluetooth host |<span style="background-color: orange"> Planned |  |  |
| LAN | Broadcom BCM54213PE |<span style="background-color: green"> Supported |  | [[GENET|Unit-GENET]] |
| Firmware | Mailbox |<span style="background-color: green"> Supported |  | [[Platform|Unit-Platform]] |
|  | Clock (On/Off/Rate/Min/Max) |<span style="background-color: green"> Supported |  | [[Platform|Unit-Platform]] |
|  | Power (On/Off) |<span style="background-color: green"> Supported |  | [[Platform|Unit-Platform]] |
|  | Voltage (Value/Min/Max) |<span style="background-color: green"> Supported |  | [[Platform|Unit-Platform]] |
|  | Temperature |<span style="background-color: green"> Supported |  | [[Platform|Unit-Platform]] |
|  | Virtual GPIO |<span style="background-color: green"> Supported |  | [[Platform|Unit-Platform]] |
|  | GPIO Expander |<span style="background-color: green"> Supported |  | [[Platform|Unit-Platform]] / [[RPiGPIOExpander|Unit-RPIGPIOEXPANDER]] |
| VC6 GPU | Framebuffer |<span style="background-color: green"> Supported | Includes multiple framebuffer support (HDMI/DSI/Composite) | [[BCM2711|Unit-BCM2711]] |
|  | DispmanX |<span style="background-color: green"> Supported |  |  |
|  | OpenGLES |<span style="background-color: orange"> Planned |  |  |
|  | OpenMAX |<span style="background-color: orange"> Planned |  |  |
|  | MMAL |<span style="background-color: orange"> Planned |  |  |
|  | OpenVG |<span style="background-color: orange"> Planned |  | [[OpenVG|Unit-OpenVG]] |
|  | VCHIQ |<span style="background-color: green"> Supported |  | [[VC4VCHIQ|Unit-VC4VCHIQ]] |
|  | HDMI CEC |<span style="background-color: green"> Supported |  |  |
|  | GENCMD |<span style="background-color: green"> Supported | Firmware information and diagnostics |  |
| LEDs | Power and Activity |<span style="background-color: green"> Supported | Requires RPiGPIOExpander unit for 4B/400/CM4 | [[Platform|Unit-Platform]] |

#### QEMU Versatile PB

| Peripheral | Type | Status | Notes | Unit |
|----|----|----|----|----|
| DMA | ARM PL080 DMA controller |<span style="background-color: orange"> Planned |  |  |
| GPIO | ARM PL061 GPIO controller |<span style="background-color: red"> Not planned |  |  |
| RTC | ARM PL031 Real time clock |<span style="background-color: green"> Supported |  | [[PL031|Unit-PL031]] |
| IRQ | PL190 Interrupt controller |<span style="background-color: green"> Supported |  | [[Platform|Unit-Platform]] |
| FIQ | PL190 Interrupt controller |<span style="background-color: green"> Supported |  | [[Platform|Unit-Platform]] |
| Timer0 | ARM SP804 Timer |<span style="background-color: orange"> Planned | Used internally by Ultibo core |  |
| Timer1 | ARM SP804 Timer |<span style="background-color: orange"> Planned |  |  |
| Timer2 | ARM SP804 Timer |<span style="background-color: orange"> Planned | Used internally by Ultibo core |  |
| Timer3 | ARM SP804 Timer |<span style="background-color: orange"> Planned |  |  |
| UART0 | ARM PL011 UART device |<span style="background-color: green"> Supported |  | [[PL011|Unit-PL011]] |
| UART1 | ARM PL011 UART device |<span style="background-color: green"> Supported |  | [[PL011|Unit-PL011]] |
| UART2 | ARM PL011 UART device |<span style="background-color: green"> Supported |  | [[PL011|Unit-PL011]] |
| UART3 | ARM PL011 UART device |<span style="background-color: green"> Supported |  | [[PL011|Unit-PL011]] |
| MMC0 | ARM PL180 MMCI controller |<span style="background-color: green"> Supported |  | [[PL18X|Unit-PL18X]] |
| MMC1 | ARM PL180 MMCI controller |<span style="background-color: green"> Supported |  | [[PL18X|Unit-PL18X]] |
| Framebuffer | ARM PL110 LCD controller |<span style="background-color: green"> Supported |  | [[PL110|Unit-PL110]] |
| Keyboard | ARM PL050 PS/2 keyboard |<span style="background-color: green"> Supported |  | [[PL050|Unit-PL050]] |
| Mouse | ARM PL050 PS/2 mouse |<span style="background-color: green"> Supported |  | [[PL050|Unit-PL050]] |
| Audio | ARM PL041 Audio codec |<span style="background-color: orange"> Planned |  |  |
| LAN | SMC LAN91C11 network |<span style="background-color: green"> Supported |  | [[SMC91X|Unit-SMC91X]] |
| USB | OHCI host controller |<span style="background-color: orange"> Planned |  |  |
| PCI | PCI controller |<span style="background-color: orange"> Planned |  |  |
| SCSI | SCSI controller |<span style="background-color: orange"> Planned |  |  |

### USB devices

------------------------------------------------------------------------

| Model | Type | Status | Notes | Unit |
|----|----|----|----|----|
| Hub | USB Hub |<span style="background-color: green"> Supported |  | [[USB|Unit-USB]] |
| Storage | USB Storage |<span style="background-color: green"> Supported |  | [[Storage|Unit-Storage]] |
| HID | USB HID |<span style="background-color: green"> Supported |  | [[HID|Unit-HID]] / [[USBHID|Unit-USBHID]] |
| Mouse | USB Mouse |<span style="background-color: green"> Supported | Full HID support | [[Mouse|Unit-Mouse]] / [[HIDMouse|Unit-HIDMOUSE]] |
| Keyboard | USB Keyboard |<span style="background-color: green"> Supported | Full HID support | [[Keyboard|Unit-Keyboard]] / [[HIDKeyboard|Unit-HIDKEYBOARD]] |
| Gamepad | USB Gamepad |<span style="background-color: green"> Supported | Full HID support | [[Joystick|Unit-Joystick]] / [[HIDJoystick|Unit-HIDJOYSTICK]] |
| Joystick | USB Joystick |<span style="background-color: green"> Supported | Full HID support | [[Joystick|Unit-Joystick]] / [[HIDJoystick|Unit-HIDJOYSTICK]] |
| Touchscreen | USB Touchscreen |<span style="background-color: green"> Supported | Full HID support | [[Touch|Unit-Touch]] / [[HIDTouch|Unit-HIDTOUCH]] |
| Audio | USB Audio |<span style="background-color: orange"> Planned |  |  |
| Video | USB Video |<span style="background-color: orange"> Planned |  |  |
| CDCACM | USB CDC Serial |<span style="background-color: green"> Supported | Supports newer Arduino models such as Mega 2560 R3 plus Micro:bit and Raspberry Pi Pico | [[USBCDCACM|Unit-USBCDCACM]] |
| FTDI Serial | USB to Serial |<span style="background-color: green"> Supported | Supports a huge number of USB to serial adapters plus many earlier Arduino models | [[FTDISerial|Unit-FTDISerial]] |
| PL2303 | USB to Serial |<span style="background-color: green"> Supported |  | [[PL2303|Unit-PL2303]] |
| CDC Ethernet | USB CDC Ethernet |<span style="background-color: green"> Supported |  | [[USBCDCEthernet|Unit-USBCDCETHERNET]] |
| RT2800 | USB Wireless |<span style="background-color: orange"> Planned |  |  |
| RTL8188EU | USB Wireless |<span style="background-color: orange"> Planned |  |  |
| RTL8192CU | USB Wireless |<span style="background-color: orange"> Planned |  |  |
| u-blox 7 | GPS receiver |<span style="background-color: blue"> Tested |  | [[USBCDCACM|Unit-USBCDCACM]] |

### I2C devices

------------------------------------------------------------------------

| Model | Type | Status | Notes | Unit |
|----|----|----|----|----|
| DS1307 | Real time clock |<span style="background-color: green"> Supported | Includes 1307/1337/1338/1339/1340/1388/3231 | [[DS1307|Unit-DS1307]] |
| MCP23008/MCP23017 | I/O expander |<span style="background-color: green"> Supported |  | [[MCP230XX|Unit-MCP230XX]] |
| STMPE | I/O expander |<span style="background-color: green"> Supported | Includes 610/801/811/1601/1801/2401 | [[STMPE|Unit-STMPE]] |
| STMPE | Touch controller |<span style="background-color: green"> Supported | Includes 610/811 | [[STMPE|Unit-STMPE]] |
| PCF8574 | I/O expander |<span style="background-color: green"> Supported |  | [[PCF857X|Unit-PCF857X]] |
| PCF85063 | Real time clock |<span style="background-color: orange"> Planned | Includes PCF85063A/PCF85063TP | [[PCF85063|Unit-PCF85063]] |
| FT5x06 | Touch controller |<span style="background-color: green"> Supported | Includes FT5206/FT5306/FT5406/FT5506/FT6236 | [[FT5x06Touch|Unit-FT5x06Touch]] |
| GT9xx | Touch controller |<span style="background-color: green"> Supported | Includes GT911/GT912/GT927/GT928/GT967/GT1151... | [[GoodixTouch|Unit-GoodixTouch]] |

### SPI devices

------------------------------------------------------------------------

| Model | Type | Status | Notes | Unit |
|----|----|----|----|----|
| ILI9340 | TFT display |<span style="background-color: green"> Supported |  | [[ILI9340|Unit-ILI9340]] |
| ILI9486 | TFT display |<span style="background-color: green"> Supported |  | [[ILI9486|Unit-ILI9486]] |
| HX8357D | TFT display |<span style="background-color: green"> Supported |  | [[HX8357D|Unit-HX8357D]] |
| PCD8544 | LCD controller |<span style="background-color: blue"> Tested | Example provided by Ronald Daleske |  |
| ST77XX | TFT display |<span style="background-color: green"> Supported |  | [[ST77XX|Unit-ST77XX]] |
| STMPE | I/O expander |<span style="background-color: green"> Supported | Includes 610/801/811/1601/1801/2401 | [[STMPE|Unit-STMPE]] |
| STMPE | Touch controller |<span style="background-color: green"> Supported | Includes 610/811 | [[STMPE|Unit-STMPE]] |
| dsPIC | Microcontroller |<span style="background-color: blue"> Tested | Tested by Jim Kueneman |  |

### Other devices

------------------------------------------------------------------------

| Model | Type | Status | Notes | Unit |
|----|----|----|----|----|
| HD44780 | LCD controller |<span style="background-color: green"> Supported | Use with GPIO or I/O expander | [[HD44780|Unit-HD44780]] |
| RPiFT5406 | Touch controller |<span style="background-color: green"> Supported |  | [[RPIFT5406|Unit-RPIFT5406]] |

### Add-on boards

------------------------------------------------------------------------

| Model | Type | Status | Notes | Unit |
|----|----|----|----|----|
| Adafuit 1.9" IPS TFT | TFT display |<span style="background-color: green"> Supported | Uses ST77XX | [[IPSTFT19|Unit-IPSTFT19]] |
| Adafuit 2.8" Pi TFT | TFT display |<span style="background-color: green"> Supported | Uses ILI9340 / STMPE / FT5x06 | [[PiTFT28|Unit-PiTFT28]] |
| Adafuit 3.5" Pi TFT | TFT display |<span style="background-color: green"> Supported | Uses HX8357D / STMPE | [[PiTFT35|Unit-PiTFT35]] |
| Adafruit 16x2 LCD | LCD display |<span style="background-color: green"> Supported | Uses HD44780 / MCP23008 | [[AF16x2LCD|Unit-AF16x2LCD]] |
| Generic I2C LCD | LCD display |<span style="background-color: green"> Supported | Uses HD44780 / PCF8574 | [[I2CLCD|Unit-I2CLCD]] |
| Pimoroni HyperPixel | TFT display |<span style="background-color: green"> Supported | Square, Round and Rectangular displays supported including touch. | [[HyperPixel|Unit-HyperPixel]] |
| Waveshare 3.5" LCD (A) | TFT display |<span style="background-color: green"> Supported | Uses ILI9486 | [[LCDA35|Unit-LCDA35]] |

### Accessories

------------------------------------------------------------------------

| Model | Type | Status | Notes | Unit |
|----|----|----|----|----|
| Raspberry Pi Camera Module v1 & v2 | Add-on board |<span style="background-color: green"> Supported |  |  |
| Raspberry Pi Camera Module v1 & v2 (NoIR) | Add-on board |<span style="background-color: green"> Supported |  |  |
| Raspberry Pi Sense HAT | Add-on board |<span style="background-color: deeppink"> In progress | LED matrix and joystick supported, Sensors in progress | [[RPISENSEHAT|Unit-RPISENSEHAT]] |
| Raspberry Pi 7″ Touchscreen Display | Touchscreen |<span style="background-color: green"> Supported | Uses framebuffer driver from BCM2708/9/10 | [[RPIFT5406|Unit-RPIFT5406]] |

### Legend

------------------------------------------------------------------------

| Status      | Meaning                                                  |
|-------------|----------------------------------------------------------|
|<span style="background-color: green"> Supported   | Implemented and fully tested.                            |
|<span style="background-color: deeppink"> In progress | Support for this device is in progress.                  |
|<span style="background-color: orange"> Planned     | Support for this device is planned for a future release. |
|<span style="background-color: red"> Not planned | There are no current plans to support this device.       |
|<span style="background-color: blue"> Tested      | Confirmed to work with existing drivers.                 |
