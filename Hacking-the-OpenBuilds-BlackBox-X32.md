<img src="https://cdn11.bigcommerce.com/s-itwgldve/images/stencil/1280x1280/products/4942/9457/BlackBox_X32_Main_Image__32133.1668116234.png?c=2?imbypass=on" width="50%"/>

***

Unimpressed with GrblHAL, maybe you want to run a version of Grbl you used on another ESP32 based controller such as [Grbl_Esp32](https://github.com/synman/Grbl_Esp32), or maybe you want to get all that you can out of your new controller by using the latest and greatest Grbl firmware out there ([FluidNC](https://github.com/synman/FluidNC))?

Before proceeding, I highly recommend you make a base (as-built) backup of your BlackBox X32.  You can follow the procedure documented here to do so:  https://openbuilds.com/threads/blackbox-x32-manually-backup-your-stock-firmware.19874/

## FluidNC

Installing FluidNC is very easy and well documented.  Head over to the FluidNC [Releases](https://github.com/bdring/FluidNC/releases) page and download a distribution that matches your host computer (Windows == win64, Linux == posix).  I recommend grabbing the latest and greatest release.

Follow the [full install guide](http://wiki.fluidnc.com/en/installation) and then come back here for uploading and setting up your base config.yaml.

### Base config.yaml for the OpenBuilds BlackBox X32
```
board: OpenBuilds BlackBox X32
name: BlackBox_X32_XYYZ-DOOR
meta: Handcrafted by Shell M Shrader
stepping:
  engine: RMT
  idle_ms: 255
  pulse_us: 2
  dir_delay_us: 1
  disable_delay_us: 0

axes:
  shared_stepper_disable_pin: gpio.17:low
  x:
    steps_per_mm: 200.000
    max_rate_mm_per_min: 1000.000
    acceleration_mm_per_sec2: 100.000
    max_travel_mm: 300.000
    soft_limits: false
    homing:
      cycle: 2
      feed_mm_per_min: 100.000
      seek_mm_per_min: 500.000
      settle_ms: 500
      seek_scaler: 1.100
      feed_scaler: 1.100

    motor0:
      limit_neg_pin: gpio.35
      limit_pos_pin: NO_PIN
      limit_all_pin: NO_PIN
      hard_limits: false
      pulloff_mm: 1.000
      standard_stepper:
        step_pin: gpio.12
        direction_pin: gpio.14

  y:
    steps_per_mm: 200.000
    max_rate_mm_per_min: 1000.000
    acceleration_mm_per_sec2: 100.000
    max_travel_mm: 300.000
    soft_limits: false
    homing:
      cycle: 2
      feed_mm_per_min: 100.000
      seek_mm_per_min: 500.000
      settle_ms: 500
      seek_scaler: 1.100
      feed_scaler: 1.100

    motor0:
      limit_neg_pin: gpio.34
      limit_pos_pin: NO_PIN
      limit_all_pin: NO_PIN
      hard_limits: false
      pulloff_mm: 1.000
      standard_stepper:
        step_pin: gpio.27
        direction_pin: gpio.26

    motor1:
      standard_stepper:
        step_pin: gpio.33
        direction_pin: gpio.32

  z:
    steps_per_mm: 200.000
    max_rate_mm_per_min: 300.000
    acceleration_mm_per_sec2: 100.000
    max_travel_mm: 50.000
    soft_limits: false
    homing:
      cycle: 1
      feed_mm_per_min: 100.000
      seek_mm_per_min: 200.000
      settle_ms: 500
      seek_scaler: 1.100
      feed_scaler: 1.100

    motor0:
      limit_neg_pin: gpio.39
      limit_pos_pin: NO_PIN
      limit_all_pin: NO_PIN
      hard_limits: false
      pulloff_mm: 1.000
      standard_stepper:
        step_pin: gpio.15
        direction_pin: gpio.2

spi:
  miso_pin: gpio.19
  mosi_pin: gpio.23
  sck_pin: gpio.18

sdcard:
  card_detect_pin: NO_PIN
  cs_pin: gpio.5

probe:
  pin: gpio.22:low
  check_mode_start: true

control:
  safety_door_pin: gpio.16:pu

macros:
  startup_line0:
  startup_line1:
  macro0:
  macro1:
  macro2:
  macro3:

start:
  must_home: false

coolant:
  mist_pin: gpio.21
  delay_ms: 0

PWM:
  pwm_hz: 5000
  output_pin: gpio.25
  enable_pin: gpio.13
  direction_pin: gpio.4
  disable_with_s0: false
  s0_with_disable: true
  spinup_ms: 30000
  spindown_ms: 10000
  tool_num: 0
  speed_map: 0=0.000% 1000=100.000%
```

#### Uploading config.yaml

<img width="50%" alt="Screenshot 2022-12-22 at 12 26 23 PM" src="https://user-images.githubusercontent.com/1299716/209193275-9cc22968-2e66-4782-a36f-468534cedff0.png">


<img width="50%" alt="Screenshot 2022-12-22 at 12 33 46 PM" src="https://user-images.githubusercontent.com/1299716/209193335-85d7123d-49d6-4caa-a79a-9adc2bf362a3.png">


TODO:  add examples / variations / etc for specific Blackbox X32 settings


***

## Grbl_Esp32

I've created a set of machine files for [Grbl_Esp32](https://github.com/synman/Grbl_Esp32/tree/main/firmware) you can flash on your BlackBox X32.  Once you have it installed, you are able to apply OTA firmware updates directly from the WebUI moving forward -- even if you want to jump to FluidNC.

### How to Install
Grab the [machine file](https://github.com/synman/Grbl_Esp32/tree/main/firmware) that matches your setup.  If your setup isn't listed, create a [discussion](https://github.com/synman/Octoprint-Bettergrblsupport/discussions) and I'll do my best to accommodate your request.

Follow the FluidNC installation guide documented above.  This will give us a nice clean spiffs partition for us to install Grbl_Esp32 on via an OTA.  Once the install is done, open the WebUI and use the Firmware OTA update option in ESP3D:

<img width="50%" alt="Screenshot 2022-12-22 at 12 26 23 PM" src="https://user-images.githubusercontent.com/1299716/209191858-7ee12790-5d96-42bb-a1b1-3c307cfc4192.png">

Select the machine file you downloaded for your configuration and wait for the installation to complete.

Lastly, it is a good idea to install the Grbl_Esp32 WebUI instead of the FluidNC one.  To do so, grab the Grbl_Esp32 [index.html.gz](https://github.com/synman/Grbl_Esp32/tree/main/Grbl_Esp32/data) archive and upload it via the spiffs file upload option in ESP3D:

<img width="50%" alt="Screenshot 2022-12-22 at 12 26 23 PM" src="https://user-images.githubusercontent.com/1299716/209193275-9cc22968-2e66-4782-a36f-468534cedff0.png">


<img width="50%" alt="Screenshot 2022-12-22 at 12 33 46 PM" src="https://user-images.githubusercontent.com/1299716/209193335-85d7123d-49d6-4caa-a79a-9adc2bf362a3.png">



