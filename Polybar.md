In this section you can find everything related to the customization of polybar.

- [Parameters](#parameters)
  - [Some Parameters](#some-parameters)
- [Modules](#modules)
- [Custom Bars & Modules](#custom-bars--modules)
  - [Examples](#examples)
    - [Custom Module Example](#custom-module-example)
    - [Custom Bar Example](#custom-bar-example)

## Parameters

The polybar configuration is **parameterizable**. For this you can modify the parameters of the file `<dotfiles_dir>/custom-config/Xresources.d/polybar`. In case you have problems with this, you can check the default values in `<dotfiles_dir>/default-config/Xresources.d/polybar`.

There are a lot of parameters on that file that makes it possible to customize the different bars to make your own setup based on all existing tools that these dotfiles provides.

### Some Parameters

- **`polybar.polybars`**

  Defines which bars to execute, e.g: 
  
  ```ini
  polybar.polybars:  polybar-top,polybar-bottom
  ```

- **`polybar.modules.<module_variable>`**

  All modules arguments will be defined with the preffix **`polybar.modules`**. These variables will be loaded using `xrdb`.

- **`polybar.radius`**

  Defines polybars radius. Defined as **`5.0`** by default.

- **`polybar.modules.laptop.battery`** and **`polybar.modules.laptop.adapter`**

  Defines arguments for module batter. Use `ls -1 /sys/class/power_supply/` to set values.

- **`polybar.modules.wifi.iface`**

  Wifi interface to scan wifi networks used by `module/eth`.

- **`polybar.modules.eth.iface`**

  Ethernet interface used by `module/wlan-description`.

- **`polybar.modules.backlight.card`**

  Used by backlight modules to change correct brightness. Use `ls -1 /sys/class/backlight/` to look for correct values.

- **`polybar.<bar>.background`**

  Used to set the background color for a bar `<bar> = top | bottom`. Defined as **`#00000000`** by default.

- **`polybar.<bar>.left`**, **`polybar.<bar>.center`** and **`polybar.<bar>.right`**

  Used to define which modules to show in the bar `<bar> = top | bottom`. e.g:

  ```ini
  polybar.top.right: pkg night-mode bluetooth networkmanager-dmenu
  ```

- **`polybar.<bar>.width`**, **`polybar.<bar>.height`**, **`polybar.<bar>.offset.y`** and **`polybar.<bar>.offset.x`**

  Used to define bar dimensions and position.

- **`polybar.<bar>.border.top.size`**, **`polybar.<bar>.border.bottom.size`**, **`polybar.<bar>.border.right.size`** and **`polybar.<bar>.border.left.size`**

  Used to define border sizes.

## Modules

## Custom Bars & Modules

You can also add modules and polybars in the files `<dotfiles_dir>/custom-config/polybar/modules/custom.conf` and `<dotfiles_dir>/custom-config/polybar/polybars/custom.conf`, respectively.

For the parameterization of modules, you can use all those that are defined on `<dotfiles_dir>/config/polybar/modules.conf` and `<dotfiles_dir>/config/polybar/polybars/*`.

### Examples

#### Custom Module Example

Example of custom modules defined at `<dotfiles_dir>/custom-config/polybar/modules/custom.conf` using existing module `module/spotify`:

```ini
[module/custom-spotify]
inherit = module/spotify
interval = 5

[module/i3-with-icons]
inherit = module/i3

ws-icon-0 = 1;
ws-icon-1 = 2;
ws-icon-2 = 3;
ws-icon-3 = 4;
ws-icon-4 = 5;
ws-icon-5 = 6;
ws-icon-6 = 7;
ws-icon-7 = 8;

; modified labels using icon
label-focused = %index% %icon%
label-unfocused = %index% %icon%
label-visible = %index% %icon%
```

#### Custom Bar Example

Example of custom bar defined at `<dotfiles_dir>/custom-config/polybar/polybars/custom.conf` using existing bar `bar/polybar-top`:

```ini
[bar/i3-polybar-top]
inherit = bar/polybar-top

wm-restack = i3
override-redirect = true
```
