Generic class for I2C devices. Provides the basic functionality for communication and configuration. Inherits from `object` to provide compatibility with 2.7.9. Works with 3.4, too; other versions untested - one may be carefully optimistic.

As usual, `__init__(self,**kwargs)` is called upon creating a new instance, where keyword arguments are passed as `kwargs`. Only keywords `kw` defined in the dictionary `self._default` will be set as instance attributes via `setattr(self,kw,kwargs[kw])`. Remaining keywords in `self._default` will initialize the remaining to default values at the end.

`__str(self)__` returns the string representation of the instance as `"<device> at <address>"`.

### Properties and attributes

Four properties are defined: `bus`, `addr`, `dev_type`, and `dev_class`. The first two are set once during initialization and read-only from then on. The other two are read-only all the time.

Additional private attributes are:
* `_dev_type`: a string representing the type of the device
* `_dev_class`: an indicator classifying the device (DEV_MEAS, DEV_SWITCH, DEV_ADC, ...)
* `_valid_addr`: an array of valid addresses for this device

### General communication

The methods `read(self,ctrl=None,nbytes=1)` and `write(self,data=None,ctrl=None)` are generic communication routines for reading from and writing to the device. They are laid out to target a specific register in the device via the pointer `ctrl` (8-bit register address). The `read` function attempts to read `nbytes` bytes of data. `write` sends the data contained in the array `data` (8-bit values). Specifying `None` for all simply prompts the device to transmit (`read`) or 'pings' the device by sending a null-byte (`write`). Both methods rely on the functionality of the `smbus` package.

### Control register handling

The attribute `_ctrl_reg` provides a road map to the device's control register(s) in form of a dictionary. Unless empty, this dictionary has to contain an entry `nbytes` to specify how many bytes are stored in each register. The other entries are tuples `<name>:(<pointer>,<start_bit>,<nbits>,<string representation>,<value interpretation>)`, where `<name>` refers to the configuration name, `<pointer>` is the pointer to the respective register `<start_bit>` marks the first bit of the entry in that register, `<nbits>` is the number of bits for the entry, `<string representation>` gives a brief description of the meaning, and `<value interpretation>` gives a list with the meanings of the possible values. The method `config_info(self)` prints out the control register road map. To define `_ctrl_reg` for a new class, consult the device's datasheet which often contains the necessary information in table form.

A device can be configured using the method `config(self,read=True,**kwargs)`, where the passed keyword arguments are of type `<name>=<value>`. The method writes to the configuration register of the device following the road map entry `self._ctrl_reg[<name>]`. The method `get_config(self,*args)` reads and returns the configuration setting for `args = [<name0>,<name1>,...]` as dictionary `{<name0>:<val0>, <name1>:<val1>, ...}`. Both, `get_config()` and `config()` -- without arguments -- return the full configuration dictionary.

Tracking the configuration: to reduce the amount of bus communication, the device's configurations are tracked in the dictionary `self._config`. Once a value is read or set, it will be updated in this array. Calling `get_config` with `read=False` will not prompt the device, but read from the array (as long as a value is stored).

### Data register handling

The attribute `_data_reg` provides the road map to the data registers of the device, simply as a dictionary `{<reg_name>,(<pointer>,<nbytes>)}`, where `<nbytes>` represents the number of bytes associated with the register pointer. Raw data is read from and written to these registers with the methods `get_raw(self,reg_name)` and `put_raw(self,reg_name)`.

### Classification of devices

Device classification helps with identifying suitable devices for a task. Do far, four device classes are identified in py2C.py
* `DEV_SWITCH`: switches, bus expanders, isolators, etc. Basically any device that can enable and disable branches of the bus network to cut-off or enable access to particular devices.
* `DEV_MEAS`: any measurement device or sensor that is capable of returning a measurement value. These devices should have a `get()` method returning a single value at a time.
* `DEV_ADC`: analog-digital converters with a specific `BIT_DEPTH` and (possibly programmable) full scale `FS`. These devices should have a `get()` method returning a single value at a time.
* `DEV_DAC`: digital-analog converters with a specific `BIT_DEPTH` and (calibrated) full scale `FS`.
... more may follow.