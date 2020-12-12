# Creating new images

## Creating a splash Screen

Prerequisites: Some form of linux command line such as WSL or a bash/sh prompt A graphics program such as GIMP (Gnu Image Manipulation Program) xxd (available from your package manager, in Debian-based systems sudo apt install xxd)

Create (or load) an image

Resize (or crop) it to width 240 height 304 (the LCD is 320x240, rotated 90 degrees so 240x320, with 16 pixels deducted for the top line)

If you want to add text, do it after the next step so the text looks as clear as possible.

Change the image to an optimized 256 colours (8 bit) or 16 colours (4 bit) palette. Consider also greyscale 8 bits, it can make a so-so image look brilliant. As mentioned, any text you wish to overlay should be added now.

In Gimp this is is done by choosing from the menu Image >> Mode >> Indexed

![https://github.com/Acetolyne/portapack-carnage/blob/master/wiki/img/images1.png](https://github.com/Acetolyne/portapack-carnage/blob/master/wiki/img/images1.png)

On the Indexed popup page choose the following options

Maximum number of colors : 16

Color dithering: Floyd-Steinberg ( normal )

Then click Convert

![https://github.com/Acetolyne/portapack-carnage/blob/master/wiki/img/images2.png](https://github.com/Acetolyne/portapack-carnage/blob/master/wiki/img/images2.png)

Export the image as Windows bitmap, RLE (run length encoded) if possible. RLE means that any colours the same get merged into one making the filesize much smaller. Save it as splash.bmp to a directory such as ~/Pictures

To accomplish this click on File >> Export As

![https://github.com/Acetolyne/portapack-carnage/blob/master/wiki/img/images3.png](https://github.com/Acetolyne/portapack-carnage/blob/master/wiki/img/images3.png)

Name the file splash.bmp (It is important to use this name or the update will fail)

Click Export

On the next popup window choose the following options

![https://github.com/Acetolyne/portapack-carnage/blob/master/wiki/img/images3.png](https://github.com/Acetolyne/portapack-carnage/blob/master/wiki/img/images3.png)

Then click Export

Open a terminal window

Change directory to where the image was saved (for example ~/Pictures):

`cd ~/Pictures`

Convert the image to a c++ header file:

`xxd -i splash.bmp bmp_splash.hpp`

Make a backup of the existing splash screen Change directory to the path to where you downloaded the Mayhem source eg ~/src/portapack_carnage

`cd ~/src/portapack_carnage`

`mv firmware/application/bitmaps/bmp_splash.hpp firmware/application/bitmaps/bmp_splash.hpp.backup`

Copy the new splash screen to here

`cp ~/Pictures/bmp_splash.hpp firmware/application/bitmaps/bmp_splash.hpp`

Finally, rebuild the source and flash the HackRF One and PortaPack.

## Converting images already created

Someone asked whether it would be possible to just load a .PNG or .JPG image into the device.

A quick solution to this would be to use the ImageMagick convert function which would take an image, resize it to fit the screen and change the filetype to a 4 bit RLE .BMP image in one step, meaning you just create a suitable image, save it as a .JPG or .PNG (or whatever type you prefer).

If the file is already the correct resolution:

convert filename.jpg -type Palette -compress RLE -colors 16 BMP3:splash.bmp

`xxd -i splash.bmp bmp_splash.hpp`

If the file needs resizing to fit:

convert -resize 240x304 filename.jpg -type Palette -compress RLE -colors 16 BMP3:splash.bmp

`xxd -i splash.bmp bmp_splash.hpp`

Note that the -resize 240x304 part of the line will not necessarily resize the new image to exactly 240x304px, it will keep the aspect ratio so that one of the sides will be correct and the other one will scale properly.

## Creating new icon images

For converting back and forth between the image and source you can use xxd. In a Windows environment you can use this command in the Linux Subsystem installing one of the versions available (i.e. Ubuntu).
From .bmp to .hpp

`xxd -i input_image.bmp output.hpp`
From .hpp to .bmp

`xxd -r -p input.hpp output_image.bmp`
Firmware icons

There is a special file that contains all the firmware icons firmware\application\bitmap.hpp but this file should not be edited directly, instead, new icons should be created in firmware\graphics and then run firmware\tools\make_bitmap.py <DIRECTORY> to create bitmap.hpp.

For operating that Python3 script, Pillow library is required: pip install pillow

From bash, the command that creates and moves the bitmap file is:

`python3 make_bitmap.py ../graphics/ && mv bitmap.hpp ../application/bitmap.hpp`
Online editor

The current icons were designed on [Piskelapp](https://www.piskelapp.com/). To create or update icons, the current sources ([16x16](https://www.piskelapp.com/p/agxzfnBpc2tlbC1hcHByEwsSBlBpc2tlbBiAgKC9vPncCww/view) or [8x8](https://www.piskelapp.com/p/agxzfnBpc2tlbC1hcHByEwsSBlBpc2tlbBiAgKC9vPncCww/view)) can be used.