# GBARunner3 Border Generator

This Google Colab notebook automates the creation of custom, hardware-compliant 8-bit indexed `.bmp` borders for GBARunner3 running on Nintendo DS and 3DS flashcarts.

You can see examples of generated borders inside the `examples` folder of this repository:

| | |
| :---: | :---: |
| ![Border 1](examples/border1.bmp) | ![Border 2](examples/border2.bmp) |

## What it does

* Resizes and crops any background image to the native Nintendo DS resolution (256x192).
* Creates a transparent mask for the 240x160 GBA gameplay screen.
* Adds a dark brown rounded frame around the gameplay area.
* Centers and scales a custom GBA logo in the bottom margin.
* Converts the output to an 8-bit indexed BMP (P-Mode), which is required by GBARunner3 to prevent crashes.

## How to use

1. Open the `gbarunner_border_gen.ipynb` file in Google Colab.
2. Run Step 1 to load the environment and functions.
3. Run Step 2 and upload your background image and a transparent GBA logo when prompted.
4. Run Step 3 to see a preview of the generated image and automatically download the `border.bmp` file.

## Where to place the file on the SD card

Rename the downloaded file to exactly `border.bmp` and place it in the standard GBARunner3 directory on your flashcart's SD card:

`SD Root` -> `_gba` -> `border.bmp`
