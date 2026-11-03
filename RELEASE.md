# mtb-pdl-cat2 peripheral driver library v2.22.0

See the [README.md](./README.md) and the
[PDL API reference manual](https://infineon.github.io/mtb-pdl-cat2/pdl_api_reference_manual/html/index.html)
for a complete description of the Peripheral driver library.

## What's included?

### New Features
- Updated the SCB driver to support configuration of the I2C low-phase oversampling value.

### Updated drivers
- [SCB 4.80](https://infineon.github.io/mtb-pdl-cat2/pdl_api_reference_manual/html/group__group__scb.html)

### New drivers

### Updated personalities
- Updated the SPI personalities to check the SCLK pin availability for the SPI Slave mode.
- Added the 49.152 MHz frequency option to the IMO personality for devices with a 49.152 MHz or 24.576 MHz maximum CPU frequency. The HFCLK and SYSCLK personalities now accept source frequencies up to 49.152 MHz (previously 48 MHz); the HFCLK DRC still limits the HFCLK frequency to the maximum CPU frequency of the device.
- Limited the maximum EXTCLK frequency to 48 MHz for devices with a 49.152 MHz or 24.576 MHz maximum CPU frequency.

## Defect fixes
- Fixed the SysTick reload value DRC warning condition for SYSCLK.
- Fixed the HFCLK DRC message that displayed the maximum allowed frequency in Hz instead of MHz.
- Fixed the EZI2C slave tSU-DAT timing after clock stretching by configuring the default I2C low-phase oversampling value. 
- Fixed the SPI personalities: the SPI Slave mode on an SCB without a routable SCLK pin now reports a clear DRC error, and the MOSI, MISO and TX trigger output connections no longer use the opposite signal availability.

See the Changelog section of each driver in [PDL API reference](https://infineon.github.io/mtb-pdl-cat2/pdl_api_reference_manual/html/modules.html) for all fixes and updates.

## Supported software and tools

This version of PDL was validated for compatibility with the following software and tools:

| Software and tools                                                            | Version      |
| :---                                                                          | :----        |
| ModusToolbox&trade;                                                           |  3.9.0       |
| [Infineon Core Library](https://github.com/Infineon/core-lib)                 |  1.8.0       |
| [Device Database](https://github.com/Infineon/device-db)                      |  4.41.0      |
| CMSIS-Core(M)                                                                 |  6.1.0       |
| GCC compiler                                                                  |  14.2.1      |
| IAR compiler                                                                  |  9.50.2      |
| Arm&reg; compiler 6                                                           |  6.22.0      |

## More information

- [Peripheral driver library README.md](./README.md)

- [Peripheral driver library API reference manual](https://infineon.github.io/mtb-pdl-cat2/pdl_api_reference_manual/html/index.html)

- [ModusToolbox&trade; Software Environment, Quick Start Guide, Documentation, and Videos](https://www.infineon.com/cms/en/design-support/tools/sdk/modustoolbox-software)

- [ModusToolbox&trade; Device Configurator Tool Guide](https://documentation.infineon.com/html/modustoolbox-software/en/latest/tool-guide/ModusToolbox_Device_Configurator_User_Guide.html)

- [AN79953 - Getting started with PSOC&trade; 4](https://www.infineon.com/dgdl/Infineon-AN79953_Getting_Started_with_PSoC_4-ApplicationNotes-v21_00-EN.pdf?fileId=8ac78c8c7cdc391c017d07271fd64bc1&utm_source=cypress&utm_medium=referral&utm_campaign=202110_globe_en_all_integration-an_vanitylink)

- [PSOC&trade; 4 technical reference manuals](https://documentation.infineon.com/psoc4/docs/hup1702048028817)

- [PSOC&trade; 4 datasheets](https://documentation.infineon.com/psoc4/docs/qqs1702048028479)

- [PMG1 device family](https://www.infineon.com/cms/en/product/universal-serial-bus-usb-power-delivery-controller/usb-c-and-power-delivery/ez-pd-pmg1-portfolio-high-voltage-mcus-usb-c-power-delivery/?utm_source=cypress&utm_medium=referral&utm_campaign=202110_globe_en_all_integration-product_families)

- [CCGxF_CFP device family](https://www.infineon.com/products/universal-serial-bus/usb-c-power-delivery-controllers)

---
© Infineon Technologies AG or an affiliate of Infineon Technologies AG, 2020-2026.
