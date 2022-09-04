This module shows volume and mute state for Pulseaudio. It uses the specified sink in the config if available, and uses the default sink if it is not available or provided.

This module is a wrapper around the [`internal/pulseaudio`](https://github.com/polybar/polybar/wiki/Module:-pulseaudio) and it comes with two different flavours: `pulseaudio` and `pulseaudio-bar`.

- `[module/pulseaudio]` is a simple wrapper around the [`internal/pulseaudio`](https://github.com/polybar/polybar/wiki/Module:-pulseaudio) module that shows the volume and mute state of the default sink.

| Muted                                                                                                            | 75 %                                                                                                          | 100 %                                                                                                          |
| :--------------------------------------------------------------------------------------------------------------- | :------------------------------------------------------------------------------------------------------------ | :------------------------------------------------------------------------------------------------------------- |
| ![](https://raw.githubusercontent.com/wiki/ulises-jeremias/dotfiles/images/polybar/modules/pulseaudio-muted.jpg) | ![](https://raw.githubusercontent.com/wiki/ulises-jeremias/dotfiles/images/polybar/modules/pulseaudio-75.jpg) | ![](https://raw.githubusercontent.com/wiki/ulises-jeremias/dotfiles/images/polybar/modules/pulseaudio-100.jpg) |

- `[module/pulseaudio-bar]` is a simple wrapper around `pulseaudio` that shows the volume and mute state of the default sink as a bar.

| Muted                                                                                                            | 75 %                                                                                                              | 100 %                                                                                                              |
| :--------------------------------------------------------------------------------------------------------------- | :---------------------------------------------------------------------------------------------------------------- | :----------------------------------------------------------------------------------------------------------------- |
| ![](https://raw.githubusercontent.com/wiki/ulises-jeremias/dotfiles/images/polybar/modules/pulseaudio-muted.jpg) | ![](https://raw.githubusercontent.com/wiki/ulises-jeremias/dotfiles/images/polybar/modules/pulseaudio-bar-75.jpg) | ![](https://raw.githubusercontent.com/wiki/ulises-jeremias/dotfiles/images/polybar/modules/pulseaudio-bar-100.jpg) |
