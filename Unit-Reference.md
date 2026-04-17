Ultibo core includes a range of units which make up the complete API,
some of these are internal to the core and are not intended to be called
by applications, others provide an API which can be used to access
features and functionality from within your application.

Each unit is listed below with a link to the individual documentation
outlining its function and usage.

### Mandatory units

------------------------------------------------------------------------

- [[GlobalConfig|Unit-GlobalConfig]] - Global configuration settings
  and functions
- [[GlobalConst|Unit-GlobalConst]] - Global constants and values
- [[GlobalTypes|Unit-GlobalTypes]] - Global type definitions
- [[GlobalStrings|Unit-GlobalStrings]] - Global string definitions
- [[Platform|Unit-Platform]] -
  Platform common support
- [[HeapManager|Unit-HeapManager]] - Heap (Memory) manager
- [[Threads|Unit-Threads]] -
  Threads, locks and scheduler
- [[Devices|Unit-Devices]] -
  Devices manager
- [[Locale|Unit-Locale]] -
  Locales and code pages
- [[Unicode|Unit-Unicode]] -
  Unicode strings and RTL widestring manager

### Generic units

------------------------------------------------------------------------

- [[ASN.1|Unit-ASN.1]] - Ultibo
  ASN.1 interface unit
- [[Authentication|Unit-Authentication]] - Authentication base
  classes
- [[Big Integer|Unit-Big-Integer]] - Ultibo Big Integer interface unit
- [[Crypto|Unit-Crypto]] -
  Cryptography support module
- [[Font|Unit-Font]] - Font
  manager
- [[Keymap|Unit-Keymap]] -
  Keymap manager
- [[MPEG|Unit-MPEG]] - MPEG
  encoding/decoding support module (Not yet implemented)
- [[Security|Unit-Security]] -
  Security descriptor support module
- [[Shell|Unit-Shell]] - Shell
  manager
- [[SSL|Unit-SSL]] - SSL/TLS
  support module (Not yet implemented)
- [[Syscalls|Unit-Syscalls]] -
  C library support module
- [[Timezone|Unit-Timezone]] -
  Timezone manager
- [[Ultibo|Unit-Ultibo]] -
  Ultibo API / Windows compatibility
- [[UltiboClasses|Unit-UltiboClasses]] - Ultibo API classes
- [[UltiboUtils|Unit-UltiboUtils]] - Ultibo API utilities
- [[VPN|Unit-VPN]] - VPN support
  module (Not yet implemented)
- [[Wiring|Unit-Wiring]] -
  WiringPi API implementation
- [[X.509|Unit-X.509]] - Ultibo
  X.509 interface unit

### Device units

------------------------------------------------------------------------

- [[ATAOE|Unit-ATAOE]] - ATA
  over Ethernet (Not yet implemented)
- [[ATAPI|Unit-ATAPI]] -
  ATA/ATAPI (Not yet implemented)
- [[Audio|Unit-Audio]] - Audio
  device interface / USB audio driver (Not yet implemented)
- [[Bluetooth|Unit-Bluetooth]] - Bluetooth device interface (Not yet
  implemented)
- [[Codec|Unit-Codec]] - Codec
  device interface
- [[Console|Unit-Console]] -
  Console device interface
- [[DAB|Unit-DAB]] - Digital
  Audio Broadcast (DAB) device interface (Not yet implemented)
- [[DeviceTree|Unit-DeviceTree]] - Ultibo Flattened Device Tree (DTB)
  interface
- [[DFU|Unit-DFU]] - Device
  Firmware Update (USB) support module (Not yet implemented)
- [[DMA|Unit-DMA]] - DMA device
  interface
- [[DVB|Unit-DVB]] - Digital
  Video Broadcast (DVB) device interface (Not yet implemented)
- [[Framebuffer|Unit-Framebuffer]] - Framebuffer device interface
- [[GraphicsConsole|Unit-GraphicsConsole]] - Graphics Console
  interface
- [[GPIO|Unit-GPIO]] - GPIO
  device interface
- [[HID|Unit-HID]] - HID device
  interface
- [[I2C|Unit-I2C]] - I2C device
  interface
- [[I2S|Unit-I2S]] - I2S device
  interface (Not yet implemented)
- [[iSCSI|Unit-iSCSI]] - iSCSI
  device interface (Not yet implemented)
- [[Joystick|Unit-Joystick]] -
  Joystick and Gamepad interface
- [[Keyboard|Unit-Keyboard]] -
  Keyboard device interface / USB keyboard driver
- [[Logging|Unit-Logging]] -
  Logging device interface
- [[MMC|Unit-MMC]] - MMC/SD/SDIO
  device/host interface
- [[MMCSPI|Unit-MMCSPI]] - MMC
  SPI interface module (Not yet implemented)
- [[Mouse|Unit-Mouse]] - Mouse
  device interface / USB mouse driver
- [[PCI|Unit-PCI]] - PCI/PCIe
  device interface
- [[PS2|Unit-PS2]] - PS2
  Keyboard/Mouse Controller Support
- [[PWM|Unit-PWM]] - PWM device
  interface
- [[RTC|Unit-RTC]] - Real Time
  Clock device interface
- [[SCSI|Unit-SCSI]] - SCSI
  device interface
- [[Serial|Unit-Serial]] -
  Serial device interface
- [[SPI|Unit-SPI]] - SPI device
  interface
- [[Storage|Unit-Storage]] -
  Storage device interface
- [[TFT Framebuffer|Unit-TFT-Framebuffer]] - TFT Framebuffer device
  interface
- [[Touch|Unit-Touch]] - Touch
  device interface
- [[UART|Unit-UART]] - UART
  device interface
- [[USB|Unit-USB]] - USB
  device/driver/host interface
- [[USBCDC|Unit-USBCDC]] - USB
  CDC device interface
- [[USBHID|Unit-USBHID]] - USB
  HID device interface
- [[Video|Unit-Video]] - Video
  device interface / USB video driver (Not yet implemented)
- [[W1|Unit-W1]] - 1-Wire device
  interface (Not yet implemented)

### Hardware units

------------------------------------------------------------------------

- [[AHCI|Unit-AHCI]] - Advanced
  Host Controller Interface (AHCI) (Not yet implemented)
- [[ARMGIC|Unit-ARMGIC]] - ARM
  Generic Interrupt Controller driver module
- [[BCM2708|Unit-BCM2708]] -
  Broadcom BCM2835 SoC driver module
- [[BCM2709|Unit-BCM2709]] -
  Broadcom BCM2836 SoC driver module
- [[BCM2710|Unit-BCM2710]] -
  Broadcom BCM2837 SoC driver module
- [[BCM2711|Unit-BCM2711]] -
  Broadcom BCM2838 SoC driver module
- [[BCM2835|Unit-BCM2835]] -
  Broadcom BCM2835 SoC support module
- [[BCM2836|Unit-BCM2836]] -
  Broadcom BCM2836 SoC support module
- [[BCM2837|Unit-BCM2837]] -
  Broadcom BCM2837 SoC support module
- [[BCM2838|Unit-BCM2838]] -
  Broadcom BCM2838 SoC support module
- [[DWCOTG|Unit-DWCOTG]] -
  Synopsis Designware USB host controller module
- [[EHCI|Unit-EHCI]] - USB EHCI
  host controller module (Not yet implemented)
- [[VC4|Unit-VC4]] - VideoCore IV
  GPU interface module
- [[VC4V3D|Unit-VC4V3D]] -
  VideoCore IV V3D interface unit
- [[VC4VCHIQ|Unit-VC4VCHIQ]] -
  VideoCore IV VCHIQ driver
- [[VersatilePB|Unit-VersatilePB]] - Ultibo Definitions specific to
  the ARM Versatile Platform Baseboard
- [[XHCI|Unit-XHCI]] - USB XHCI
  host controller module (Not yet implemented)

### Network units

------------------------------------------------------------------------

- [[ARP|Unit-ARP]] - ARP
  transport module
- [[DHCP|Unit-DHCP]] - DHCP
  configuration module
- [[DNS|Unit-DNS]] - DNS client
  module
- [[FTP|Unit-FTP]] - FTP client
  and server classes (Not yet implemented)
- [[GlobalSock|Unit-GlobalSock]] - Global socket constants and type
  definitions
- [[HTTP|Unit-HTTP]] - HTTP
  client and server classes
- [[ICMP|Unit-ICMP]] - ICMP
  protocol module
- [[ICMPv6|Unit-ICMPv6]] -
  ICMPv6 protocol module (Not yet implemented)
- [[IGMP|Unit-IGMP]] - IGMP
  protocol module (Not yet implemented)
- [[IMAP4|Unit-IMAP4]] - IMAP4
  client and server classes
- [[IP|Unit-IP]] - IPv4 transport
  module
- [[IPHlpAPI|Unit-IPHlpAPI]] -
  IP Helper API
- [[IPv6|Unit-IPv6]] - IPv6
  transport module (Not yet implemented)
- [[LDAP|Unit-LDAP]] - LDAP
  protocol module (Not yet implemented)
- [[Loopback|Unit-Loopback]] -
  Loopback adapter module
- [[Network|Unit-Network]] -
  Network device interface / Adapter manager
- [[POP3|Unit-POP3]] - POP3
  client and server classes
- [[Protocol|Unit-Protocol]] -
  Protocol manager
- [[RAW|Unit-RAW]] - RAW protocol
  module
- [[Services|Unit-Services]] -
  Network services (NTP/SysLog/Telnet) classes
- [[SIP|Unit-SIP]] - SIP client
  and server classes (Not yet implemented)
- [[SMTP|Unit-SMTP]] - SMTP
  client and server classes
- [[Sockets|Unit-Sockets]] -
  Sockets interface
- [[TCP|Unit-TCP]] - TCP protocol
  module
- [[Transport|Unit-Transport]] - Transport manager
- [[UDP|Unit-UDP]] - UDP protocol
  module
- [[WiFi|Unit-WiFi]] - WiFi
  (WPA) transport module (Not yet implemented)
- [[Winsock|Unit-Winsock]] -
  Winsock 1.1 interface
- [[Winsock2|Unit-Winsock2]] -
  Winsock 2.0 interface
- [[XMPP|Unit-XMPP]] - XMPP
  client and server classes (Not yet implemented)

### Filesystem units

------------------------------------------------------------------------

- [[CDFS|Unit-CDFS]] - CD
  (ISO9660/Joliet) filesystem module
- [[CIFS|Unit-CIFS]] - Common
  Internet File System (CIFS) filesystem module (Not yet implemented)
- [[EXTFS|Unit-EXTFS]] -
  EXT2/3/4 filesystem module (Not yet implemented)
- [[FATFS|Unit-FATFS]] -
  FAT12/16/32 filesystem module
- [[Filesystem|Unit-Filesystem]] - Filesystem manager
- [[NFS|Unit-NFS]] - Network File
  System (NFS) filesystem module (Not yet implemented)
- [[NTFS|Unit-NTFS]] - NTFS
  filesystem module
- [[NTFSClass|Unit-NTFSClass]] - NTFS classes
- [[NTFSConst|Unit-NTFSConst]] - NTFS constants
- [[NTFSTypes|Unit-NTFSTypes]] - NTFS type definitions
- [[NTFSUtils|Unit-NTFSUtils]] - NTFS utility functions
- [[VirtualDisk|Unit-VirtualDisk]] - Virtual disk filesystem module

### Driver units

------------------------------------------------------------------------

- [[AF16x2LCD|Unit-AF16x2LCD]] - Console device driver for Adafruit
  RGB 16x2 LCD
- [[BCMSDHOST|Unit-BCMSDHOST]] - Broadcom BCM27XX SDHOST driver
- [[DS1307|Unit-DS1307]] -
  Real time clock (RTC) device for Maxim DS1307 and similar
- [[FT5x06Touch|Unit-FT5x06Touch]] - EDT FocalTech FT5x06 I2C
  touchscreen driver
- [[FTDISerial|Unit-FTDISerial]] - FTDI USB to Serial converter
  driver
- [[GENET|Unit-GENET]] -
  Broadcom GENET gigabit ethernet driver
- [[GoodixTouch|Unit-GoodixTouch]] - Goodix I2C touchscreen driver
- [[HD44780|Unit-HD44780]] -
  LCD controller driver for Hitachi HD44780
- [[HIDKEYBOARD|Unit-HIDKEYBOARD]] - Generic HID keyboard consumer
- [[HIDMOUSE|Unit-HIDMOUSE]] -
  Generic HID mouse consumer
- [[HIDTOUCH|Unit-HIDTOUCH]] -
  Generic HID touch consumer
- [[HIDJOYSTICK|Unit-HIDJOYSTICK]] - Generic HID joystick consumer
- [[HX8357D|Unit-HX8357D]] -
  Framebuffer device driver for Himax HX8357D TFT LCD controller
- [[HyperPixel|Unit-HyperPixel]] - Pimoroni HyperPixel TFT display
  driver
- [[I2CGPIO|Unit-I2CGPIO]] -
  GPIO based software I2C driver
- [[I2CLCD|Unit-I2CLCD]] -
  Generic I2C LCD driver
- [[ILI9340|Unit-ILI9340]] -
  Framebuffer device driver for ILITEK ILI9340 TFT LCD controller
- [[IPSTFT19|Unit-IPSTFT19]] -
  Framebuffer device driver for Adafruit IPSTFT19 1.9" TFT LCD
- [[LAN78XX|Unit-LAN78XX]] -
  USB Ethernet driver for Microchip LAN78XX
- [[MCP230XX|Unit-MCP230XX]] -
  GPIO device driver for Microchip MCP230XX I/O expander
- [[PCF857X|Unit-PCF857X]] -
  NXP PCF857X I/O expander driver
- [[PiTFT28|Unit-PiTFT28]] -
  Framebuffer device driver for Adafruit PiTFT 2.8" LCD
- [[PiTFT35|Unit-PiTFT35]] -
  Framebuffer device driver for Adafruit PiTFT 3.5" LCD
- [[PL011|Unit-PL011]] - ARM
  PrimeCell PL011 UART driver
- [[PL031|Unit-PL031]] - ARM
  PrimeCell PL031 Real Time Clock driver
- [[PL050|Unit-PL050]] - ARM
  PrimeCell PL050 PS2 Keyboard/Mouse Interface driver
- [[PL110|Unit-PL110]] - ARM
  PrimeCell PL110 Color LCD Controller driver
- [[PL18X|Unit-PL18X]] - ARM
  PrimeCell PL180/181 Multimedia Card Interface driver
- [[PL2303|Unit-PL2303]] -
  Prolific PL2303 USB to Serial converter driver
- [[RPIFT5406|Unit-RPIFT5406]] - Touch device driver for Raspberry Pi
  FT5406
- [[RPIGPIOEXPANDER|Unit-RPIGPIOEXPANDER]] - Raspberry Pi firmware
  GPIO Expander driver
- [[RPISENSEHAT|Unit-RPISENSEHAT]] - Raspberry Pi Sense HAT driver
- [[RT2X00LIB|Unit-RT2X00LIB]] - Ralink RT2x00 Wireless support
  library (Not yet completed)
- [[RT2X00USB|Unit-RT2X00USB]] - Ralink RT2x00 USB Wireless support
  library (Not yet completed)
- [[RT2800LIB|Unit-RT2800LIB]] - Ralink RT2800 Wireless support
  library (Not yet completed)
- [[RT2800USB|Unit-RT2800USB]] - Ralink RT2800 USB Wireless driver
  (Not yet completed)
- [[RTL8188EU|Unit-RTL8188EU]] - Realtek 8188EU USB Wireless driver
  (Not yet completed)
- [[RTL8192CU|Unit-RTL8192CU]] - Realtek 8192CU USB Wireless driver
  (Not yet completed)
- [[RTLWIFI|Unit-RTLWIFI]] -
  Realtek 8xxx Wireless support library (Not yet completed)
- [[SMC91X|Unit-SMC91X]] -
  SMSC 91C9x/91C1xx Ethernet driver
- [[SMSC95XX|Unit-SMSC95XX]] -
  SMSC95XX USB network driver
- [[ST77XX|Unit-ST77XX]] -
  Framebuffer device driver for Sitronix ST77XX TFT LCD controller
- [[STMPE|Unit-STMPE]] - GPIO
  and touch device driver for ST Microelectronics STMPE
- [[USBCDCACM|Unit-USBCDCACM]] - USB CDC (Communications Device
  Class) ACM driver
- [[USBCDCETHERNET|Unit-USBCDCETHERNET]] - USB CDC (Communications
  Device Class) Ethernet driver
- [[USBKEYBOARD|Unit-USBKEYBOARD]] - Legacy USB Keyboard driver
- [[USBMOUSE|Unit-USBMOUSE]] -
  Legacy USB Mouse driver
- [[USBSTORAGE|Unit-USBSTORAGE]] - USB Mass Storage driver

### Code page units

------------------------------------------------------------------------

- [[CP1250ANSI|Unit-CP1250ANSI]] - CP1250 ANSI Code page (Central
  Europe)
- [[CP1251ANSI|Unit-CP1251ANSI]] - CP1251 ANSI Code page (Cyrillic)
- [[CP1253ANSI|Unit-CP1253ANSI]] - CP1253 ANSI Code page (Greek)
- [[CP1254ANSI|Unit-CP1254ANSI]] - CP1254 ANSI Code page (Turkish)
- [[CP1255ANSI|Unit-CP1255ANSI]] - CP1255 ANSI Code page (Hebrew)
- [[CP1256ANSI|Unit-CP1256ANSI]] - CP1256 ANSI Code page (Arabic)
- [[CP1257ANSI|Unit-CP1257ANSI]] - CP1257 ANSI Code page (Baltic)
- [[CP1258ANSI|Unit-CP1258ANSI]] - CP1258 ANSI Code page (Vietnam)
- [[CP874ANSI|Unit-CP874ANSI]] - CP874 ANSI Code page (Thai)
- [[CP720OEM|Unit-CP720OEM]] -
  CP720 OEM Code page (Arabic)
- [[CP737OEM|Unit-CP737OEM]] -
  CP737 OEM Code page (Greek)
- [[CP775OEM|Unit-CP775OEM]] -
  CP775 OEM Code page (Baltic)
- [[CP850OEM|Unit-CP850OEM]] -
  CP850 OEM Code page (Latin I)
- [[CP852OEM|Unit-CP852OEM]] -
  CP852 OEM Code page (Latin II)
- [[CP857OEM|Unit-CP857OEM]] -
  CP857 OEM Code page (Turkish)
- [[CP862OEM|Unit-CP862OEM]] -
  CP862 OEM Code page (Hebrew)
- [[CP866OEM|Unit-CP866OEM]] -
  CP866 OEM Code page (Russian)

### Font units

------------------------------------------------------------------------

- [[Default8x9|Unit-Default8x9]] - Default 8x9 Console font
- [[Default8x16|Unit-Default8x16]] - Default 8x16 Console font
- [[Latin1-8x8|Unit-Latin1-8x8]] - Latin-1 (8x8) Console font
- [[Latin1-8x10|Unit-Latin1-8x10]] - Latin-1 (8x10) Console font
- [[Latin1-8x12|Unit-Latin1-8x12]] - Latin-1 (8x12) Console font
- [[Latin1-8x14|Unit-Latin1-8x14]] - Latin-1 (8x14) Console font
- [[Sun-12x22|Unit-Sun-12x22]] - Sun (12x22) Console font

### Keymap units

------------------------------------------------------------------------

- [[Keymap-DE|Unit-Keymap-DE]] - German (DE) Keyboard layout
- [[Keymap-ES|Unit-Keymap-ES]] - Spanish(ES) Keyboard layout
- [[Keymap-FR|Unit-Keymap-FR]] - French (FR) Keyboard layout
- [[Keymap-UK|Unit-Keymap-UK]] - UK English (UK) Keyboard layout
- [[Keymap-US|Unit-Keymap-US]] - US English (US) Keyboard layout
- [[Keymap-US-Intl|Unit-Keymap-US-Intl]] - US International (US-INTL)
  Keyboard layout

### Extra units

------------------------------------------------------------------------

- [[ConsoleShell|Unit-ConsoleShell]] - Console shell classes
- [[QEMUVersatilePB|Unit-QEMUVersatilePB]] - QEMU VersatilePB include
  module
- [[RaspberryPi|Unit-RaspberryPi]] - Raspberry Pi (A, B, A+, B+,
  Zero) include module
- [[RaspberryPi2|Unit-RaspberryPi2]] - Raspberry Pi 2B include module
- [[RaspberryPi3|Unit-RaspberryPi3]] - Raspberry Pi 3B include module
- [[RaspberryPi4|Unit-RaspberryPi4]] - Raspberry Pi 4 include module
- [[RemoteShell|Unit-RemoteShell]] - Remote shell (Telnet/SSH)
  classes
- [[ShellFilesystem|Unit-ShellFilesystem]] - Filesystem shell
  commands
- [[ShellNetwork|Unit-ShellNetwork]] - Network shell commands
- [[ShellUpdate|Unit-ShellUpdate]] - HTTP update shell commands
- [[ShellUSB|Unit-ShellUSB]] -
  USB shell extension unit
- [[WebStatus|Unit-WebStatus]] - HTTP status/information classes
- [[WiringI2C|Unit-WiringI2C]] - WiringPiI2C API implementation
- [[WiringSerial|Unit-WiringSerial]] - WiringPiSerial API
  implementation
- [[WiringSPI|Unit-WiringSPI]] - WiringPiSPI API implementation

### Boot units

------------------------------------------------------------------------

- [[BootRPi|Unit-BootRPi]] -
  Raspberry Pi (A, B, A+, B+, Zero) boot module
- [[BootRPi2|Unit-BootRPi2]] -
  Raspberry Pi 2B boot module
- [[BootRPi3|Unit-BootRPi3]] -
  Raspberry Pi 3B boot module
- [[BootRPi4|Unit-BootRPi4]] -
  Raspberry Pi 4 boot module
- [[BootPCx86|Unit-BootPCx86]] - PC x86 boot module (Not yet
  implemented)
- [[BootPCx86-64|Unit-BootPCx86-64]] - PC x86_64 boot module (Not yet
  implemented)
- [[BootQEMUVPB|Unit-BootQEMUVPB]] - QEMU VersatilePB boot module

### Platform units

------------------------------------------------------------------------

- [[PlatformRPi|Unit-PlatformRPi]] - Raspberry Pi (A, B, A+, B+,
  Zero) platform module
- [[PlatformRPi2|Unit-PlatformRPi2]] - Raspberry Pi 2B platform
  module
- [[PlatformRPi3|Unit-PlatformRPi3]] - Raspberry Pi 3B platform
  module
- [[PlatformRPi4|Unit-PlatformRPi4]] - Raspberry Pi 4 platform module
- [[PlatformPC|Unit-PlatformPC]] - PC platform module (Not yet
  implemented)
- [[PlatformQEMUVPB|Unit-PlatformQEMUVPB]] - QEMU VersatilePB
  platform module

### Architecture units

------------------------------------------------------------------------

- [[PlatformAARCH64|Unit-PlatformAARCH64]] - AARCH64 (ARM64)
  processor module
- [[PlatformARM|Unit-PlatformARM]] - ARM processor module
- [[PlatformARMv6|Unit-PlatformARMv6]] - ARMv6 processor module
- [[PlatformARMv7|Unit-PlatformARMv7]] - ARMv7 processor module
- [[PlatformARMv7L|Unit-PlatformARMv7L]] - ARMv7 LPAE processor
  module
- [[PlatformARMv8|Unit-PlatformARMv8]] - ARMv8 processor module
- [[Platformx86|Unit-Platformx86]] - Intel x86 processor module (Not
  yet implemented)
- [[Platformx86-64|Unit-Platformx86-64]] - Intel x86_64 processor
  module (Not yet implemented)
- [[PlatformMIPS|Unit-PlatformMIPS]] - MIPS processor module (Not yet
  implemented)
- [[PlatformMIPS32|Unit-PlatformMIPS32]] - MIPS32 processor module
  (Not yet implemented)

### Ultibounits package

------------------------------------------------------------------------

- [[DispmanX|Unit-DispmanX]] -
  Ultibo DispmanX interface unit
- [[EGL|Unit-EGL]] - Ultibo EGL
  interface unit
- [[OpenVG|Unit-OpenVG]] -
  Ultibo OpenVG interface unit
- [[uBitmap|Unit-uBitmap]] -
  Ultibo Bitmap utility unit
- [[uScreenshot|Unit-uScreenshot]] - Ultibo Screenshot utility unit
- [[VGShapes|Unit-VGShapes]] -
  Ultibo VGShapes library unit
