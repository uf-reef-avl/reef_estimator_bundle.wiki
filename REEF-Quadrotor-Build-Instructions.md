REEF Quadrotor Build Documentation
The following document serves as a guide for assembling and configuring a quadrotor for running software developed at the REEF such as REEF Estimator and REEF Controller.

Gather and purchase materials:

* Additional parts:
   * 3D-printed mounts for RGBD camera, flight controller board, and sonar.
   * [Include photos and link to inventor file downloads.]
   * 2.4GHz Transmitter and PPM receiver – we used Futaba T7C (Amazon) and FrSky TFR4 (HobbyKing). Another option is Turnigy Evolution w/TGY-iA6C (HobbyKing).
   * Soldering and wiring tools as well as a multimeter will be required.

1. Construct an XT60 battery extension cable with an inline 5V/5A UBEC to power the flight controller and 18AWG hook up wire to power the boost converter for microcomputer power. 
   1. Solder ~4” long 18AWG wires to the positive and negative terminals of a female XT60 connector
   1. Solder ~12” long 18AWG wires to the positive and negative terminals of the same female XT60 connector
   1. Solder the loose ends of the  5V/5A UBEC to the positive and negative terminals of the same female XT60 connector -    there should now be three wires coming out of each terminal
   1. Apply heat shrink to the entire connection
   1. On the other end of the 4” wires, solder a male XT60 connector and apply heat shrink. 
   1. Screw the other end of the 12” wires into the input side of the boost converter
   1. Screw a pigtail into the output side of the boost converter

      ![](https://github.com/uf-reef-avl/reef_estimator_bundle/blob/master/docs/imgs/Boost%20Converter%20Configured)

1. _This step may or may not be required depending on if the original leads fit the female connectors of the ESCs._  Remove the original connectors from the leads (cut to approx. 9”) of all four motors and solder the purchased male bullet connectors in their place. Then apply heat shrink all the way over the smooth, cylindrical portion of the connector. 

1. Remove female XT60 connectors from all 4 ESCs and solder the power connections to the bottom plate of the S500 frame.

      ![](https://github.com/uf-reef-avl/reef_estimator_bundle/blob/master/docs/imgs/SoldertoPDB)

1. Solder a female XT60 connector directly into the input power holes on the bottom plate.

      ![](https://github.com/uf-reef-avl/reef_estimator_bundle/blob/master/docs/imgs/XT60%20in%20PDB)

1. With the ESC PWM wires (red, white, and black wire set) pulled through to the center of the bottom plate, attach all 4 legs (top of plate) and landing gear (bottom of plate) with screws through the bottom of the landing gear. 

      ![](https://github.com/uf-reef-avl/reef_estimator_bundle/blob/master/docs/imgs/20190612_114404.jpg) ![](https://github.com/uf-reef-avl/reef_estimator_bundle/blob/master/docs/imgs/20190612_114416.jpg)

1. Screw all 4 motors into the frame. Pull the motor wires down through one of the holes in the leg.

      ![](https://github.com/uf-reef-avl/reef_estimator_bundle/blob/master/docs/imgs/20190624_110949.jpg)

1. Connect the motors and the ESC leads together in any order. Pull the set of wires taut so that the extra slack can be looped back and forth then zip tie in place.

      ![](https://github.com/uf-reef-avl/reef_estimator_bundle/blob/master/docs/imgs/Motor%20Connections)

1. _This step may or may not be necessary depending on if the quad requires a camera._ Screw the RGBD camera mount onto the front of the S500 bottom plate (using the slits) and slide the camera into the mount. Attach the sonar sensor to its mount and attach it, facing downwards, to the bottom of the RGBD camera. Plug in a 4-pin sonar wire and hot glue it in place. 

1. Thread a battery strap (not pictured) through the holes in the bottom plate, then screw the Flip32 flight controller board into the 3D-printed mount. Then cut and apply vibration absorption strips (approx. ½” wide) to the edges of the longer sides of the bottom of the mount. Use the strips to stick the flight controller down to the center of the S500 bottom plate, so that the USB connector points towards the XT60 connector.

      ![](https://github.com/uf-reef-avl/reef_estimator_bundle/blob/master/docs/imgs/20190624_110256.jpg)

1. Cut the end off of the red wire from the ESC PWM cables and apply electrical tape to cover the exposed end of the red wire.

      ![](https://github.com/uf-reef-avl/reef_estimator_bundle/blob/master/docs/imgs/Red%20Wire%20Cut%20ESCs.png)

1. Use the guide at http://docs.rosflight.org/en/latest/user-guide/hardware-setup/ to connect ESCs, receiver, 4-pin sonar wire, and 5V UBEC power to the flight controller and configure it with the ROSFlight firmware. Leave a 1’ micro USB cable plugged into the flight controller. 

      ![](https://github.com/uf-reef-avl/reef_estimator_bundle/blob/master/docs/imgs/Wiring_Diagram.png)

1. Attach the boost converter to the front of the frame above the camera using Velcro. Plug a battery into the pigtail at this time and use a multimeter to measure the voltage output of the converter while using a small flathead screwdriver to adjust the potentiometer until it reads 12V.

      ![](https://github.com/uf-reef-avl/reef_estimator_bundle/blob/master/docs/imgs/20190624_111156.jpg)

1. Screw the S500 top plate into the top of the arms.

      ![](https://github.com/uf-reef-avl/reef_estimator_bundle/blob/master/docs/imgs/20190624_111239.jpg)
                            
1. Using Velcro, attach the microcomputer to the top of the plate. Then plug in its power connector, flight controller USB cable, and RGBD camera USB cable.

      ![](https://github.com/uf-reef-avl/reef_estimator_bundle/blob/master/docs/imgs/20190624_111306.jpg)

1. Calibrate the ESCs at this point.
   1. See Post build Configuration page on how to do this.

1. Attach standard (silver) propeller adapters to motors 1 and 3 (top right and bottom left), and reverse-threaded (black) CW propeller adapters to motors 2 and 4 (top left and bottom right). Then attach corresponding propellers and perform a manual flight test in attitude control mode (see ROSFlight docs) with just the flight controller.

      ![](https://github.com/uf-reef-avl/reef_estimator_bundle/blob/master/docs/imgs/Props%20Attached.png)

Post Build Configurations

1. Once you’ve competed assembling the quadrooter, install Ubuntu 16.04 and ROS Kinetic in the onboard microcomputer (we have only tested our code on the Ubuntu 16.04 ROS Kinetic). 
1. Install git using sudo apt-get install git
1. Clone the ROSFlight repo using the following commands
   1. `mkdir -p catkin_ws/src`
   1. `cd catkin_ws/src`
   1. `catkin_init_workspace`
   1. `git clone https://github.com/rosflight/rosflight`
   1. `cd rosflight`
   1. `git submodule update --init --recursive`
   1. `cd ../..`
   1. `catkin_make`
   1. `source devel/setup.bash`

1. After installation, it is extremely important to calibrate and configure the ROSFlight board. To do these steps you need to work on the onboard microcomputer. Follow the instructions on the Post Build Configuration page of this wiki  to calibrate the ESC, IMU and configure a few parameters.

1. After this, you should be able to arm the quadcopter.  Check the pre-flight checklist to make sure everything is working.

1. SSH into the onboard computer and run ROSFlight using the command (should have `roscore` running. Terminator is used extensively in our lab):
	`rosrun rosflight rosflight_io`

1. Fly the quadrotor and trim the RC transmitter. ROSFlight has documentation on the trims being used as a feedforward term. Once you’ve set the trims on the transmitter run:
	`rosservice call /calibrate_rc_trim`

1. Take a look at all the parameters available on ROSFlight. You can make changes to them as needed. 
		
