This is a custom module created around the [`internal/script`](https://github.com/polybar/polybar/wiki/Module:-script) module.

This module shows the state of the bluetooth. It uses the script `dots-scripts rofi-bluetooth` to get the state and listen for changes.

```sh
$ dots-scripts rofi-bluetooth --status | cut -d " " -f 1
```

|                                                      On                                                      |                                                      Off                                                      |
| :----------------------------------------------------------------------------------------------------------: | :-----------------------------------------------------------------------------------------------------------: |
| ![](https://raw.githubusercontent.com/wiki/ulises-jeremias/dotfiles/images/polybar/modules/bluetooth-on.jpg) | ![](https://raw.githubusercontent.com/wiki/ulises-jeremias/dotfiles/images/polybar/modules/bluetooth-off.jpg) |

## Rofi Bluetooth

![](https://raw.githubusercontent.com/wiki/ulises-jeremias/dotfiles/images/polybar/modules/rofi-bluetooth.gif)
