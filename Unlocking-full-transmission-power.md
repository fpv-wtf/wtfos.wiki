### Enable 700mW or 1200mW output power for the DJI FPV System

#### The Quick way
Install the `fcc-unlock` package to your Airunits and Goggles either by using the configurator, or by downloading the ipk from [[here]](https://github.com/d3vl/wtfos-auto-naco) and following [[these]](https://github.com/fpv-wtf/wtfos/wiki/Installing-third-party-packages#installation) instructions to install.

#### The Manual Way

These instructions **do not** require rooting and are here only for reference purposes. The increased power output only applies when using an Air Unit or Vista, **not** for the DJI FPV drone. 

<img align="right" width="300" alt="Air Unit/Vista drive root" src="https://user-images.githubusercontent.com/457157/171968427-93c77019-1bad-49ac-ae93-64050b6daf8e.png">
First, to enable up to 700mW output:

* Download [naco.txt](https://github.com/fpv-wtf/margerine/files/8836197/naco.txt)
* In case of Air Unit, insert SD Card
* Power Up Air Unit/Vista
* Connect Air Unit/Vista to PC via USB
* Wait for Air Unit/Vista drive to appear on PC
* Place naco.txt downloaded earlier into the root of the Air Unit/Vista drive
* Restart Air Unit/Vista

<img align="right" width="300" alt="Goggles SD card root" src="https://user-images.githubusercontent.com/457157/171968438-89ec4a19-d243-4338-953b-f246a3cb78cb.png">
Then, to further enable up to 1200mW output:

* Download [naco_pwr.txt](https://github.com/fpv-wtf/margerine/files/8836209/naco_pwr.txt)
* Place SD card in Goggles
* Power up Goggles
* Connect Goggles to PC via USB
* Wait for Goggles SD card to appear on PC
* Place naco_pwr.txt downloaded earlier into the root of the Goggles SD card
* Restart Goggles

Please make sure you're following any local laws when it comes to the appropriate output power.