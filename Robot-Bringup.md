See the [Computer Setup](https://github.com/Team9567/2024_crescendo/wiki/Computer-Setup) page for where to get the software used to perform these steps.

# Load Firmware onto Power Distribution Hub (PDH)

## First Time Setup (brand new PDH)

With robot power off, plug into the USB C port on the Rev Robotics PDH, scan for devices, and install firmware.

## Subsequent setups (updating to a new release)

With robot powered on, plug into the PDH, or any other configured device on the CAN bus, scan for devices, and install firmware.

# Load Firmware onto Spark MAX or Spark Flex motor controllers

## First Time Setup (Brand new motor controllers)

With robot power off, plug into the USB C port on each motor controller, scan for devices, and install firmware.

Set CAN ID for the motor controller corresponding to the value for that motor as indicated in Mr. Ahner's robot motor datasheet.

## Subsequent setups (updating to a new release)

With robot powered on, plug into the PDH, or any other configured device on the CAN bus, scan for devices, and update firmware if available.

Use the CAN device identification button to cause the LED to blink on the motor controller you're trying to configure.  Double check, because mistakes in assigning CAN IDs are a known cause of clinical insanity and/or depression.

Set CAN ID for the motor controller corresponding to the value for that motor as indicated in Mr. Ahner's robot motor datasheet.

# Set up RoboRIO v1

https://docs.wpilib.org/en/stable/docs/zero-to-robot/step-3/imaging-your-roborio.html

## First Time Setup (Brand new RoboRIO v1)

It is unknown whether any special first time setup is required.

## Subsequent setups (Updating to new releases)

Use the RoboRIO imaging tool to

1. Set the Team Number
2. Select `Format Target` and click `Reformat`
3. Select `Update Firmware`, and click `Update`

# Set up RoboRIO v2

https://docs.wpilib.org/en/stable/docs/zero-to-robot/step-3/roborio2-imaging.html

## First Time Setup (Brand new RoboRIO v2)

Remove the MicroSD card from the RoboRIO, transport it to the laptop, insert it into the laptop's card reader, and flash it using balena etcher.

Then use the Roborio imaging tool to update the team number, and click `Apply`.  The `Format Target` and `Update Firmware` steps do not apply to this model.

# Set up FRC Radio Device

## First Time Setup (Brand new Radio)

Install firmware onto the radio.  Ideally this is performed with the radio powered off the barrel connector, as the firmware installation must be performed with the laptop connected with an ethernet cable to the radio, plugged into the ethernet port closest to the barrel connector.

## Subsequent Setups (Updating)

I believe firmware updates and radio configuration can be performed from the second ethernet slot in any subsequent setups.  Please correct this documentation if this proves untrue.

If a new release of the firmware is available, be sure to use the firmware installation button before configuring.

# Troubleshooting

* If the RevRobotics tool is having difficulty configuring devices over the CAN bus, turn off the robot, and plug the USB C cable into each CAN device one at a time
* When configuring/updating the radio, when in doubt, power it via the barrel connector (there's a low voltage power port on the PDH you can run the power from) and plug your laptop into the ethernet port next to the barrel connector
* When configuring the radio or connecting to the roborio, disable any extraneous network connections on your laptop
* If the laptop has gone to sleep previously in this boot session, and you're running into problems, try rebooting the laptop
