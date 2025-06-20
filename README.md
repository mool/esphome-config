# esphome-config

This repository contains my personal ESPHome configuration files for various
devices and sensors used in my home automation setup.

## opentherm

This configuration is to control my BAXI Luna Duo-Tec+ boiler using the [DIYLESS
OpenTherm shield](https://diyless.com/product/esp8266-thermostat-shield).

### Boiler configuration

To make this work, you have to configure the following parameters in the Boiler:

- `P03`: Set it to `5` (If you have a water storage tank connected to the boiler)
- `P67`: Set it to `2` (This will configure the boiler to use the standar OpenTherm
  communication protocol).

  This parameter is hidden, to be able to modify it, first you will need to set
  `P22` to `22`, then you will be able to see the `P67` parameter in the menu.

#### Extra settings

This is not needed to be able to control the boiler. If you want to enable the
Anti-legionella routine you can configure:

- `P23`: Set it to 65 (this is the max DHW tempererature limit, 60 by default)
- `P21`: Set it to 65 (between 55-67 is enable, it means run the cycle up to 65 °C)
