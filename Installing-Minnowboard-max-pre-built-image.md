###### Downloading
1- Access and select the image for Minnowboard max: https://github.com/solettaproject/meta-soletta/releases/latest

###### Image installation
0- Uncrompress image

1- Put pendrive/sdcard in the computer.

2- Run the following script as root and follow its instructions:

        ./mkefidisk.sh soletta-image-smallos-minnow-64.hddimg

###### Booting Image
1- Put flashed device in the Minnowboard

2- By default, MinnowBoard boots to an EFI shell. If this happens, run the following command:

        bootx64

It is possible to change this behavior. Do the following:

  - Press **F2** during the boot, to open the Setup.
  - *Boot Maintenance Manager* → *Boot Options* → *Change Boot Order*
  - Press Enter to popup the list
  - Highlight *EFI Hard Drive* or *USB Device* and use the `+` key to move it to the top of the list.
  - Press Enter and select *Commit Changes and Exit*
  - Press Esc, select *Reset System* and press Enter

###### Accessing Soletta Development Application
Soletta dev-app service starts automatically in the port 8080 with the boot. Access example:

      http://MINNOW_BOARD_IP:8080/

Minnowboard IP can be found using avahi or running locally ifconfig. To do this run the following:

        avahi-discover

More information can be found: https://github.com/solettaproject/soletta/wiki/MinnowBoard-MAX-Instructions#poky-yoctos-reference-distro

###### About Soletta Dev-App project
https://github.com/solettaproject/soletta-dev-app/wiki