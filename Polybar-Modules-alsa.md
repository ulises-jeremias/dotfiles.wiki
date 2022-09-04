This module shows volume and mute state for ALSA mixers.
Most of the module functionality should work as long as you are using an alsa backend.

**Do not use this module if you are using pulseaudio ❗️**

If you use `pulseaudio` use the
[`internal/pulseaudio`](https://github.com/polybar/polybar/wiki/Module:-pulseaudio) wrapper we have at [Polybar Modules: pulseaudio](Polybar-Modules:-pulseaudio)
module instead, even if it uses alsa as the backend.
There are a number of issues when alsa is used to control the volume in a pulseaudio server.

- `[module/alsa]`

| Muted                                                                                                      | 45 %                                                                                                    | 75 %                                                                                                    | 100 %                                                                                                    |
| :--------------------------------------------------------------------------------------------------------- | :------------------------------------------------------------------------------------------------------ | :------------------------------------------------------------------------------------------------------ | :------------------------------------------------------------------------------------------------------- |
| ![](https://raw.githubusercontent.com/wiki/ulises-jeremias/dotfiles/images/polybar/modules/alsa-muted.jpg) | ![](https://raw.githubusercontent.com/wiki/ulises-jeremias/dotfiles/images/polybar/modules/alsa-45.jpg) | ![](https://raw.githubusercontent.com/wiki/ulises-jeremias/dotfiles/images/polybar/modules/alsa-75.jpg) | ![](https://raw.githubusercontent.com/wiki/ulises-jeremias/dotfiles/images/polybar/modules/alsa-100.jpg) |

> Usage

| Bind             | Event                |
| ---------------- | -------------------- |
| mouse left click | toggle mute          |
| scroll up        | volume + 5% for each |
| scroll down      | volume - 5% for each |
