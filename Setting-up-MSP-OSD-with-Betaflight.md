### Prerequisites
1. Install DJI Assistant V2 for FPV
    - This will install the drivers so Windows knows how to interact with the devices when they are plugged in via USB. After running the installer, you don't need to actually run DJI Assistant unless you need to upgrade your firmware to the supported version.

### Steps
0. Activate your devices with DJI FPV Assistant 2 if you haven't done so already.
1. Plug in goggles to USB, power on
2. Navigate to https://fpv.wtf
    - Click Root, follow prompts.
    - Run install wftos, follow prompts.
    - Install packages
        - MSP OSD
2. Turn off Custom OSD in DJI menus to avoid duplicate elements
     
3. Plug in air unit/lite to USB, power on
4. Navigate to https://fpv.wtf
    - Click Root, follow prompts.
    - Run install wftos, follow prompts.
    - Install packages
        - MSP OSD

5. Plug FC into usb, check that OSD is configured in BF:
    - Follow the FC specific setup instructions here https://github.com/fpv-wtf/msp-osd#flight-controller-setup

6. Confirm that everything is working:
    1. Turn on goggles (without them being plugged in via USB)
    2. Turn on air unit (as always, make sure it has a fan blowing over it while on the bench or it will eventually overheat.)
    3. In a moment, the betaflight OSD should appear.

7. Repeat steps 5-8 for all air units/flight controllers with which you want to use MSP-OSD.

### Troubleshooting 
[See here](https://github.com/fpv-wtf/wtfos/wiki/Troubleshooting)