# fastfetch-config-generator
Original idea by @amikeals: https://gist.github.com/amikaels/1c426ed87da8e68d129e38e13f5b6b37

This script builds a fastfetch configuration using a gradient sampled from the current wallpaper. It includes functionality to detect the KDE Plasma wallpaper, extract gradient stops, and generate a JSON configuration file.

It includes ASCII art specifically for OpenSUSE Tumbleweed, as that is the distribution that I use but you can easily change that art for what you want yourself by editing lines 178-185 to insert your own logo.

## Examples / screenshots
Example one:

<img width="712" height="462" alt="Screenshot_20261128_142508" src="https://github.com/user-attachments/assets/b0f46e0f-e2ab-47fb-8efc-db64276efe48" />

Based of the KDE 6.8 default wallpaper

Exmple two:

<img width="712" height="461" alt="Screenshot_20261128_142558" src="https://github.com/user-attachments/assets/b99c6df5-9118-4abd-8b7c-79da5b941c3c" />

Based of a wallpaper with predominantly green hues.

## Usage
python3 build-config-auto.py
usage: build-config-auto.py [-h] [--wallpaper WALLPAPER] [--stops STOPS] [--no-detect] out
build-config-auto.py: error: the following arguments are required: out

Where 'WALLPAPER' is the full path to the wallpaper and 'STOPS' is the number of different colors used for the gradient.

Standard usage:
python3 build-config-auto.py ~/.config/fastfetch/config.jsonc

Specify the wallpaper:
python3 build-config-auto.py --wallpaper \<path\>/\<to\>/\<wallpaper-file\> ~/.config/fastfetch/config.jsonc

## Updates
20261202 - Cleaned up the disk section and made it independent of system and removed all references to hard paths and refactored formatting of disk section:

<img width="1011" height="501" alt="Screenshot_20261202_124517" src="https://github.com/user-attachments/assets/bdf0f755-0123-4a99-b301-8df427147f52" />


## DISCLAIMER
opencode was used to help with this script. If you have some moral objections against the use of AI, you are free to move along. This was created for my personal use and published because someone else might find it useful. It is not advertised, monetized, or whatever. Just shared in case someone might find it useful too.
