# blackarch-config-x11

The terminal and screen configuration of [blackarch-bootstrap](https://github.com/jhonf-monterog/blackarch-bootstrap), which installs and updates it.
Fork of [BlackArch/blackarch-config-x11](https://github.com/BlackArch/blackarch-config-x11).

## Changes from the original

- `blackarch-max-resolution` is new: it keeps each screen at its highest resolution. `--help` shows its options.
- The keyboard is the Spanish one (`etc/X11/xorg.conf.d/00-keyboard.conf`), and the touchpad has its own file.
- The terminals have the font at size 14 instead of 12 and a window of 180x40. The URLs are opened with the extension of
  urxvt that exists now, and Alt+s searches in what was written.
- `xprofile` no longer starts the programs of VirtualBox nor the wallpaper: their package and Openbox do it.

## License

The changes are under the [MIT license](LICENSE). BlackArch does not say the license of the original files.
