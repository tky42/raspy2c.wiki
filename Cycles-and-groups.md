Groups and cycles are two meta-schemes commonly used in raspy2c.py.

### Cycles

Some devices of the `DEV_MEAS` and `DEV_ADC` (@@ would make sense for `DEC_DAC`, too) class may have an attribute `cycle`, which is a list of measurement instructions or `None`. If `cycle != None`, the `get()` method will return the value that corresponds to the measurement instruction given by `cycle[0]` and then advance the cycle with `cycle.append(cycle.pop(0))`. 

E.g. for an ADC ADS1015, a cycle would be defined as list of MUX settings, like `ads1015.cycle = [0b100, 0b101, 0b110, 0b111]` for measuring the voltage at pins A0-3 to GND. A full readout of all conversions is then achieved with `[ads1015.get() for i in range(4)]`. This allows for a compact implementation of automated acquisition or logging of multiple signals from one or more devices.

### Groups

Some devices may have an attribute `group`, which holds a dictionary with fields `'switch'`, `'channels'`, and `'me'`. At the same time, the device also should have a `set_focus()` method. The idea would be that the device is located in the bus network behind the switch `group['switch']` (device class `DEV_SWITCH`). 

This is useful if multiple devices have the same I2C address (e.g. the Honeywell HIH7000/8000 series sensors come with a preset address `0x27`, only changeable by Honeywell upon request). In this case, the list output channels of the switch that hold any of the devices in this group would be stored in each devices `group['channels']`, while `group['me']` contains the individual device's channels numbers. When calling the `set_focus()` method of one of the devices, the switch settings will be changed to disable all channels in the group except for `group['me']` before attempting communication with the device.