* implemented (basic daq); tested;

## iNemo inertial module: 3D accelerometer, 3D gyroscope, 3D magnetometer (STMicroelectronics)

* [Datasheet](http://www.st.com/content/ccc/resource/technical/document/datasheet/1e/3f/2a/d6/25/eb/48/46/DM00103319.pdf/files/DM00103319.pdf/jcr:content/translations/en.DM00103319.pdf)
* Two I2C devices in one package: accelerometer/gyroscope and magnetometer
* Addresses: `0x6a`,`0x6b` (ACC/GYR); `0x1c`,`0x1e` (MAG)
* Plenty features (interrupts; inactivity sensing; etc.)
* Temperature sensor in ACC/GYR device

Two device classes are implemented: `LSM9DS1_MAG` for the magnetometer and `LSM9DS1_ACC` or accelerometer/gyroscope.

### LSM9DS1_MAG
* see `.config_info()` for an overview of configurations; consult [datasheet](http://www.st.com/content/ccc/resource/technical/document/datasheet/1e/3f/2a/d6/25/eb/48/46/DM00103319.pdf/files/DM00103319.pdf/jcr:content/translations/en.DM00103319.pdf) (Section 8) for more details.
* the `.cycle` list can contain values 0..2 (aka `.AX_X`, `.AX_Y`,`.AX_Z`) to cycle through magnetic field measurements along the x, y, and z-axis of the sensor.

### LSM9DS1_ACC
* see `.config_info()` for an overview of configurations; consult [datasheet](http://www.st.com/content/ccc/resource/technical/document/datasheet/1e/3f/2a/d6/25/eb/48/46/DM00103319.pdf/files/DM00103319.pdf/jcr:content/translations/en.DM00103319.pdf) (Section 7) for more details.
* the `.cycle` list can contain values 0..2, 10..12, 20 to encode a list of measurements: 0..2 (aka `.AX_X` aso) selects a direction of measurement; 0 (`.GYR`), 10 (`.ACC`) are added to the direction selection to select gyroscope or accelerometer; 20 (`.TMP`) selects the on-chip thermometer. Example: `lsm.cycle = [lsm.ACC+lsm.AX_X, lsm.GYR+lsm.AX_Z]` (or `[10,2]`) will toggle between measurements of the x-axis acceleration and the z-axis angular rate when calling `lsm.get()`.
* Methods `.get_gyro(axis)`, `.get_acc(axis)` and `.get_temp()` return the respective measurements (`axis in (0,1,2,)`).

There are many many details about measurement, acquisition, filtering to be explored.



