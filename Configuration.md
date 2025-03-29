This Python solution uses 2 different libraries to communicate with the controllers.

- **macOS:** hidapi
- **Linux:** evdev

Therefore the controllers are configured differently for both systems!

# Controller configuration

In the `config` folder you will find examples of predefined controllers. However, you can change/adjust existing configurations and add new ones.

## Python evdev

If you use Python evdev, you can find out the controller configuration very quickly with just one command!

```shell
# get controller configuration
(venv) $ python3 -m evdev.evtest
```

For more details, create a tiny script:

```python
from evdev import InputDevice


# the path can be different
DEVICE_PATH: str = '/dev/input/event8'


if __name__ == "__main__":
    controller = InputDevice(DEVICE_PATH)
    print(controller.capabilities(verbose=True))
```

**evdev template**

```
[Identification]
name = <str>

[Buttons]
# Button assignment
btn_takeoff_value = <int>
btn_landing_value = <int>
btn_photo_value = <int>

[AnalogSticks]
# Analog stick assignment
analog_middle_value = <int>
analog_threshold_value = <int>
analog_left_x_index = <str>
analog_left_y_index = <str>
analog_right_x_index = <str>
analog_right_y_index = <str>

```

## Python hidapi

**hidapi template**

```
[Identification]
vendor = <int>
product = <int>

# Max value from report buffer
report_length = <int>

[Buttons]
# Button assignment
btn_byte_index = <int>
btn_takeoff_value = <int>
btn_landing_value = <int>
btn_photo_value = <int>

[AnalogSticks]
# Analog stick assignment
analog_middle_value = <int>
analog_threshold_value = <int>
analog_left_x_index = <int>
analog_left_y_index = <int>
analog_right_x_index = <int>
analog_right_y_index = <int>
```

# Constants

Inside file `main.py` you can modify following constants:

- **CONTROLLER_CONFIG:** name of configuration file inside directory `config/` (_which controller you use to fly_).
- **SPEED:** integer value between 1 and 100 (_the higher the value, the faster the drone flies_).
- **STREAM:** True to fly with HUD (_video stream on_) or False for no HUD (_video stream off_).
- **WINDOW_NAME:** Title of HUD (_video stream_) window.

> You should not change the values of the constants DELAY and SHUTDOWN. This can cause problems if you don't know 100% what you are changing.