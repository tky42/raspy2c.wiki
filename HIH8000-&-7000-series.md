implemented; tested (8120,7120)

## 14-bit HumidIcon(TM) Humidity/Temperature sensors (Honeywell)

### HIH8000er series

* ["Datasheet"](https://sensing.honeywell.com/hih8000-datasheet-009075-7-en.pdf)
* Temperature accuracy: 0.5degC
* Rel. humidity accuracy 2.0%
* variants with different packages and optional filters

### HIH7000er series

* ["Datasheet"](https://sensing.honeywell.com/honeywell-sensing-humidicon-hih7000-series-product-sheet-009074-6-en.pdf)
* Temperature accuracy: 0.5degC
* Rel. humidity accuracy 3.0%
* variants with different packages and optional filters

Had to find programming advice on the internet ("datasheets" not very helpful here). Simple 4-pin design; single address (`0x27`); used [TCA9548A](TCA9548A) bus expander to individually address multiple HIH sensors.

### Methods

* `.request_measurement()`: Triggers a new measurement.
* `.get_data()`: Returns a tuple `(humidity,temperature,status)`, corresponding to the last requested measurement.
* `.get()`: Returns a the temperature if `self.get_temp == 1`, otherwise humidity. Use the `.cycle` attribute to cycle through a list of humidity (0) and temperature (1) measurements. See [Cycles and groups](Cycles-and-groups)
* `.set_focus()`: see [Cycles and groups](Cycles-and-groups)