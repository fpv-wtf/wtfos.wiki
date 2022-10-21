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
    - Run install wftos
    - Install Packages
        - MSP OSD

5. Plug FC into usb, check that OSD is configured in BF:
    - https://github.com/fpv-wtf/msp-osd#flight-controller-setup
    - TLDR: 
        - Configure the following in BF CLI:
            - `set osd_displayport_device = MSP`
            - `set displayport_msp_serial = <ConfiguratorUART - 1>`
              - if your MSP UART is 1 you would set 0 here, if it is 2, you would set 1 here, etc.
            - `set vcd_video_system = PAL`
    - Set up your OSD in betaflight, just like you would do for analog.

6. Confirm that everything is working:
    1. Turn on goggles (without them being plugged in via USB)
    2. Turn on air unit (as always, make sure it has a fan blowing over it while on the bench or it will eventually overheat.)
    3. In a moment, the betaflight OSD should appear.

7. Repeat steps 5-8 for all air units/flight controllers with which you want to use MSP-OSD.

### Ardupilot and iNav fonts
You can find Ardupilot and iNav fonts compiled by SNEAKY_FPV [here](https://drive.google.com/drive/folders/1buxrXqhU46AxE3fwaFDsMb97IiGLVa95).

### Setup on other flight controller firmware:
* [iNav](https://github.com/fpv-wtf/msp-osd#inav)

### Troubleshooting 
[See here](https://github.com/fpv-wtf/margerine/wiki/Troubleshooting)