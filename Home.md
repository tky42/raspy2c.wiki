# Welcome to raspy2c.

## Project outline

This repository is meant to provide a comprehensive programming interface for common I2C devices. It will grow as necessary, keeping a record of added device support and respective datasheets. The goal is to keep a common syntax for reading/writing from/to the devices and basic configuration tasks.

**As with any direct hardware programming: be mindful about what you are doing. Writing to wrong registers may damage your peripheral device. On the electronics side: again, be careful! Too large currents, too high voltages, static shocks on the bus lines may damage your computer/processor. Consult the datasheets of your devices for ratings; take common precautions.**

## Topics

* [Generic device class](class-I2c_device)
* [Cycles and groups](Cycles-and-groups)
* [List of supported devices so far](List-of-supported-I2C-devices)

