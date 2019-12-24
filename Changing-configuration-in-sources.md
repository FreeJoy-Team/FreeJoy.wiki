If you dont want to use graphical utility for some reason there is a way to set device configuration in source files. 

Device configuration is described in main.h file and it is loaded to the device at the first startup (or after chip erase).

## Advanced settings block

### .firmware version
**Do not change** this value, it is needed for proper device work.

### .device_name[]
This is how your device will be identificated. Maximum length is **20** bytes.

### .button_debounce_ms
Minimum time after button press when new button press can be detected. Recommended value is from 100ms to 300 ms. 

### .toggle_press_time_ms
Logical button will be pressed during this period at toggle switch state change. 

### .encoder_press_time_ms
Logical button will be pressed during this period at encoder step.

### .exchange_period_ms
Time between two sequential USB packets from device to PC.

## Pins block

Pins numeration starts from **A0** pin and ends at **PC15** pin. Total 30 pins of device can be used.

Pins **A0-A7** (**pins[0]-pins[7]**) can be set to **AXIS_ANALOG**, **BUTTON_GND**, **BUTTON_VCC**, **BUTTON_ROW**, **BUTTON_COLUMN** modes.

All other pins can be set only to **BUTTON_GND**, **BUTTON_VCC**, **BUTTON_ROW**, **BUTTON_COLUMN** modes.

## Axes block

### .axis_config.calib_min
Calibration value for axis minimum 

### .axis_config.calib_center

Calibration value for axis center

### .axis_config.calib_max

Calibration value for axis maximum

### .axis_config.autocalib

Autocalibration anabled/disabled (1/0)

### .axis_config.curve_shape[i] 

10 Y values of curve points from 0% to 100%, where 0% is minimum calibrated value and 100% is maximum calibrated value 

### .axis_config.filter 

Filter level. Available values from 0 to 3

## Buttons block
null

## Applying configuration
**For successful configuration make full chip erase before flash programming!**