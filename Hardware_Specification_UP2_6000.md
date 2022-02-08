# Datasheet
* [Quick reference](https://up-board.org/wp-content/uploads/2021/04/UP-Squared-6000-Datasheet-v4.pdf)
* [Connector Specification]()
* [2D/3D Drawings](https://downloads.up-community.org/download/up-squared-6000-board-drawing/)
* [Block diagram]()
* [Power Tree]()

# SoC
* [Intel Celeron N6210](https://www.intel.com/content/www/us/en/products/sku/214754/intel-celeron-processor-n6210-1-5m-cache-up-to-2-60-ghz/specifications.html)
* [Intel Pentium J6426](https://www.intel.com/content/www/us/en/products/sku/207903/intel-pentium-processor-j6426-1-5m-cache-up-to-3-00-ghz/specifications.html)
* [Intel Atom x6413E](https://ark.intel.com/content/www/us/en/ark/products/207908/intel-atom-x6413e-processor-1-5m-cache-up-to-3-00-ghz.html)
* [Intel Atom x6425RE](https://ark.intel.com/content/www/us/en/ark/products/207899/intel-atom-x6425re-processor-1-5m-cache-1-90-ghz.html)



# Memory
* 2GB/4GB/8GB LPDDR4

# Graphics
* Intel® UHD Graphics

# Video Output
* 1 Full HDMI 2.0b – 4K (3840x2160) @ 30 hz
* 1 DisplayPort 1.2 – 4K (4096x2160) @ 60 hz
* eDP display – 4K (4096x2160) @ 60 hz

# Storage
* 32GB eMMC / 64GB eMMC and Optional:via 1x SATA with power connection / 1x NVMe M.2 2280

# Network
* 2x GbE via (1x Intel.WGI211AT ,1x Intel.I225-V) (for Intel® Celeron® N6210, Intel® Pentium® J6426 SKUs);
  2x GbE via (1x Intel.WGI210IT ,1x Intel.I225-IT) (for Intel Atom® x6413E, Intel Atom® x6425RE SKUs)

# USB
* 2x USB 3.2 Gen2 Type A (STACK connector)

# SATA
* Full-size SATA3 port (SATA 6Gb/s)

# Audio
* HDMI Audio x 1, DP Audio x 1, Soundwire Codec for Audio Out/Mic In/, I2S

# Expansion Slot 
* 1x M.2 2242/2280 M Key (supports NMVe SSD)
* 1x M.2 2230 E Key
* 1x M.2 3042/3052 B Key

# Digital I/O
The UP Squared 6000 has connectors for GPIO/peripherals:
* HAT connector: pin-compatible with Raspberry Pi Pin position


# HAT Connector
Each of the HAT pins has a dual function, a standard GPIO in/out mode, and a function mode.

On the board start, all the pin are set in function mode by default but that can be changed within the bios menu
see [40-pin multi-function I/O header]()

* 28 GPIO-capable pins
* 2 I2C ports:
  * mode supported Standard, Fast, Fast Plus, High Speed)
* SPI0:
  * max speed 25MHZ
  * 2 Chip enable
  *supported modes 0 and 2
* SPI1:
  * max speed 25MHZ
  * 3 Chip enable
  * supported modes 0 and 2
* UART1
  * max baud rate 3Mbaud
  * hardware flow control
* 3 PWM output (not currently supported due to limitation on Intel PWM driver for WHL-U SoC)
* 1 i2s port (not currently supported due to lack of I2S drivers from Intel for WHL-U SoC)


# RTC
* Present

# FPGA 
Intel® MAX® 5 CPLD 
* https://www.intel.com/content/www/us/en/products/programmable/cpld/max-v.html

# Board Dimension
* 101.6 mm × 101.6 mm

# Power Supply Specifications
* 12V wide range with lockable connector, validated PSU: [https://up-shop.org/up-squared-pro-psu-72w.html]

## Related links
* [UP2 6000 Pinout]()
* [UP2 6000 Main page](https://up-board.org/up-squared-6000/)
* [UP2 6000 Shop page](https://up-shop.org/ups6000series.html)

