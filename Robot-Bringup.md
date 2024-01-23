See the [Computer Setup](https://github.com/Team9567/2024_crescendo/wiki/Computer-Setup) page for where to get the software used to perform these steps.

# Load Firmware onto Power Distribution Hub (PDH)

First Time Setup (brand new PDH)

* Power the robot off
* Plug into the USB C port on the Rev Robotics PDH
* Scan for devices
* Install firmware

Subsequent setups (updating to a new release)

* Power the robot on
* Plug into the PDH or any other configured device on the CAN bus
* Scan for devices
* Install firmware

# Load Firmware onto Spark MAX or Spark Flex motor controllers

First Time Setup (Brand new motor controllers)

* Power the robot off
* One at a time, on each motor controller:
  * Plug into the USB C port
  * Scan for devices
  * Install firmware
  * Set CAN ID for the motor controller corresponding to the value for that motor as indicated in Mr. Ahner's robot motor datasheet

Subsequent setups (updating to a new release)

* Power the robot on
* Plug into the PDH, or any other configured device on the CAN bus
* Scan for devices
* For each motor controller on the CAN bus
  * Update firmware if available
  * Use the CAN device identification button to cause the LED to blink on the motor controller you're trying to configure
  * Double check, because mistakes in assigning CAN IDs are a known cause of clinical insanity and/or depression
  * Set CAN ID for the motor controller corresponding to the value for that motor as indicated in Mr. Ahner's robot motor datasheet

# Set up RoboRIO v1

https://docs.wpilib.org/en/stable/docs/zero-to-robot/step-3/imaging-your-roborio.html

First Time Setup (Brand new RoboRIO v1)

* It is unknown whether any special first time setup is required

Subsequent setups (Updating to new releases)

* Open the RoboRIO imaging tool
* Set the Team Number
* Select `Format Target` and click `Reformat`
* Select `Update Firmware`, and click `Update`

# Set up RoboRIO v2

https://docs.wpilib.org/en/stable/docs/zero-to-robot/step-3/roborio2-imaging.html

First Time Setup (Brand new RoboRIO v2)

* Remove the MicroSD card from the RoboRIO
* Transport it to the laptop
* Insert it into the laptop's card reader
* Flash it using balena etcher (TODO: how to locate/select firmware to write to balena etcher)
* Use the Roborio imaging tool to update the team number, and click `Apply`
* The `Format Target` and `Update Firmware` steps do not apply to this model

# Set up FRC Radio Device

First Time Setup (Brand new Radio)

* Wire up the radio to take power from the barrel connector
  * There's a two pin wire that plugs into a low voltage port on the PDH to supply this power, talk to the build team if there are any doubts
* Plug the laptop ethernet into the radio's ethernet port closest to the barrel connector
* Install firmware onto the radio
* Configure the radio settings
* Restore the radio's intended power source, if necessary

Subsequent Setups (Updating)

I believe firmware updates and radio configuration can be performed from the second ethernet slot in any subsequent setups.  Please correct this documentation if this proves untrue.

If a new release of the firmware is available, be sure to use the firmware installation button before configuring.

# Troubleshooting

* If the RevRobotics tool is having difficulty configuring devices over the CAN bus, turn off the robot, and plug the USB C cable into each CAN device one at a time
* When configuring/updating the radio, when in doubt, power it via the barrel connector (there's a low voltage power port on the PDH you can run the power from) and plug your laptop into the ethernet port next to the barrel connector
* When configuring the radio or connecting to the roborio, disable any extraneous network connections on your laptop
* If the laptop has gone to sleep previously in this boot session, and you're running into problems, try rebooting the laptop
