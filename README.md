# fastfetch-config-generator
This script builds a fastfetch configuration using a gradient sampled from the current wallpaper. It includes functionality to detect the KDE Plasma wallpaper, extract gradient stops, and generate a JSON configuration file.

It includes ASCII art specifically for OpenSUSE Tumbleweed, as that is the distribution that I use but you can easily change that art for what you want yourself by editing lines 178-185 to insert your own logo.

## Examples / screenshots
Example one:
<img width="763" height="469" alt="Screenshot_20261128_141719" src="https://github.com/user-attachments/assets/1715392c-5f24-4afc-bf5f-89507c6b900c" />

Based of the KDE 6.8 default wallpaper

Exmple two:
<img width="844" height="461" alt="Screenshot_20261128_141827" src="https://github.com/user-attachments/assets/3eaefc92-3b8f-4757-b959-b5f939312ec8" />

Based of a wallpaper with predominantly green hues.

## Usage
python3 build-config-auto.py
usage: build-config-auto.py [-h] [--wallpaper WALLPAPER] [--stops STOPS] [--no-detect] out
build-config-auto.py: error: the following arguments are required: out

Where 'WALLPAPER' is the full path to the wallpaper and 'STOPS' is the number of different colors used for the gradient.

Standard usage:
python3 build-config-auto.py ~/.config/fastfetch/config.jsonc

Specify the wallpaper:
python3 build-config-auto.py --wallpaper <path>/<to>/<wallpaper-file> ~/.config/fastfetch/config.jsonc
