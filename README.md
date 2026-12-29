<p align="center"><img src="assets/ghostty-logo.png" alt="Ghostty logo" width="128"></p>

# ghostty-config

My personal configuration for [Ghostty](https://ghostty.org), the terminal emulator, running on FreeBSD with XFCE.

## What's inside

- `config.ghostty`: main configuration (font, window, keybindings).
- `themes/batman`: custom dark theme with a black background, gray text and yellow accents.

## Requirements

- Ghostty 1.2 or newer (uses `config.ghostty` as the config file name).
- Comic Shanns Mono Nerd Font. On FreeBSD:

    pkg install nerd-fonts-comicshannsmono

## Installation

Back up your current config first, then clone this repo into Ghostty's config directory:

    mv ~/.config/ghostty ~/.config/ghostty.bak
    git clone https://github.com/Tinix/ghostty-config.git ~/.config/ghostty

Close every Ghostty window and open it again to load the new config.

## Credits

Ghostty is created by Mitchell Hashimoto and the Ghostty contributors.
Ghostty, its name and its logo belong to their authors.
Ghostty is released under the MIT License: https://github.com/ghostty-org/ghostty/blob/main/LICENSE

Copyright (c) 2024 Mitchell Hashimoto, Ghostty contributors.

This repository only contains personal configuration files for Ghostty.
It is not affiliated with or endorsed by the Ghostty project.

## License

The configuration files in this repository are released under the BSD 2-Clause License. See LICENSE.
