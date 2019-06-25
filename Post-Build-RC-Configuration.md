# ROSFlight Autopilot Setup

Directions for installing the autopilot are found here:
* http://docs.rosflight.org/en/latest/user-guide/autopilot-setup/

Videos of what the CleanFlight screen should look like are found here: 
* https://youtu.be/wYQMh8PzO4Y
* https://youtu.be/3hDq4sa9oHQ

Here is a picture showing how the boot pin is to be shorted prior to connecting the flight controller to you rcomputer to flash it: 
![Shorting the boot pins prior to connecting micro USB.](https://github.com/uf-reef-avl/reef_estimator_bundle/blob/master/docs/imgs/boot_pin_no_usb.jpg)

A good connection is indicated by a blue light:
![](https://raw.githubusercontent.com/uf-reef-avl/reef_estimator_bundle/master/docs/imgs/boot_pin_usb.jpg.jpg)

# RC Configuration

* Called "binding the RC".
* Ensure the firmware is loaded onto flight controller before beginning. If it is not, reference this link http://docs.rosflight.org/en/latest/user-guide/autopilot-setup/

1. Ensure RC adapter is connected to flight controller and is connected to the correct pins according to the hardware diagram.
![Hardware Wiring Diagram](https://github.com/uf-reef-avl/reef_estimator_bundle/blob/master/docs/imgs/Wiring_Diagram.png)
1. Power on the flight controller via a battery and connect it to the computer via MicroUSB.
   1. The RC adapter should blink red and green when not binded.
1. Unplug the RC adapter from the flight controller.
1. Make sure that the RC controller you wish to bind is turned on. Make sure any other controllers are off to ensure you are binding to the desired controller.
1. Press and hold the small link button (will need a pen, tweezers, or something similar) while reconnecting the wires to the flight controller.
   1. Light goes to solid green when it is receiving a signal.

# Calibrating IMUs and ESCs

* **IMPORTANT**: Prior to starting, **ensure** that all propellers are **removed**. 

1. Connect the battery but ensure power to the motors is turned off.
   1. Should be powering the flight controller and not motors.
1. Open four windows in terminator.
1. Execute `sudo apt-get install ros-kinetic-rosflight*`.
   1. This obtains all the packages needed for the drone.
1. Enter password when prompted.
1. Execute `roscore` (execute in its own window).
1. Execute `rosrun rosflight rosflight_io` (execute in its own window).
   1. Make sure rosflight shows that RC override is active and all parameters received.
   1. May show a few error lines, these are okay as long as the above is displayed.
1. Execute `rosservice call /calibrate_imu`.
   1. Should return true.
1. Execute `rosservice call /param_write`.
1. Execute `rosservice call /param_set MIXER 0`.
1. Execute `rosservice call /param_set ARM_SPIN_MOTORS 0`.
1. Arm the autopilot.
   1. Left joystick on RC transmitter to bottom right and hold.
   1. Check that the value returns as “autopilot armed”.
1. On RC transmitter increase throttle to maximum (left joystick all the way up).
1. Plug in the battery to the motors - there should be a sound.
1. On RC transmitter bring the throttle all the way down - there should be a different sound.
1. Disarm the autopilot.
1. Execute `rosservice call /param_set ARM_SPIN_MOTORS 1`.
1. Execute `rosservice call /param_set MIXER (Enter mixer number here)`.
   1. Mixer number is `7` for the hexrotors and `2` for the quadrotors.
   1.If Mixer number is still unknown, use this link http://docs.rosflight.org/en/latest/user-guide/hardware-setup/
1. Execute `rosservice call /param_write`.
1. Unplug and replug the battery pack. Arm the autopilot.
1. Gently caress each motor to ensure they are spinning in the correct direction.

# Additional Configuration Instructions

#### Viewing and Adjusting RC Endpoint Values
* Can be a fix to an inability to arm the RC.
* Can be used to double check that the RC transmitter produces roll, pitch, yaw, and             throttle values in keeping with expectation.
* To see RC motor control values, execute `rostopic echo /rc_raw`.
   * RC values should always fall between 1000 and 2000. To arm, throttle should be at 1000 and yaw at 2000. If the values are slightly out of bounds, they can be adjusted to get within bounds. 

To adjust:
1. On the RC transmitter press and hold mode.
1. Scroll down using the wheel to select endpoints (e.points).
1. Select channel 3 (for throttle).
   1. Channel order = AETR (Aileron, Elevator, Throttle, Rudder).
1. Adjust the endpoints using the scroll wheel, referencing terminator for values.

#### Changing Aircraft Model on RC Transmitter
* Each quadrotor has its own trim values.
* The transmitters can save multiple “models,” thereby storing the trim settings for multiple         quads.

1. On the RC transmitter press and hold mode.
1. Select MODEL (first option) by pressing the wheel.
1. Scroll the wheel until you get to the model that you want.
1. Press and hold the wheel. The transmitter will beep and ask “SURE?”.
1. Press the wheel again. The new model should now be selected.
1. Press end twice to return to the main screen.

#### Changing Aircraft Model Name on RC Transmitter
* Can change the names of the stored aircraft models on each transmitter from the default.
* Maximum of 6 characters.

1. On the RC transmitter press and hold mode.
1. Select MODEL (first option) by pressing the wheel.
1. If you are not already on the model you want to rename, follow the directions above for “Changing Aircraft Model on RC Transmitter”.
1. Use the bottom right button to move down to the bottom line titled “NAME”.
1. Use the right-hand buttons to move back and forth between letters.
1. Highlight the letter you want to change, then use the scroll wheel to scroll through the alphabet until you get the letter you want.
1. After the name reads as desired, press end twice.








