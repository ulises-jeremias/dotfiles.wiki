In the dotfiles installation process, many necessary scripts are added for each of the applications and modules that we configure. Although these scripts are used for these modules, they can still be used independently.

However, as we add scripts, it becomes more difficult to keep track of all the existing scripts. That is why we added the `dots-scripts` script.

## Usage

```sh
dots-scripts --help # show help
dots-scripts --list # list all available scripts
dots-scripts rofi-run --version # run a script with flags
```

## Scripts list

> This list may not be up to date. You can always check the list of scripts by running `dots-scripts --list`.

- `autostart`: bootstrap for all the important apps on the system init
- `brightness`: control the brightness of the screen using different backends such us `xbacklight`, `brightnessctl`, `blight` or `xrandr`
- `check-network`: check if the network is up
- `checkupdates`: check for updates
- `feh-blur`: blur the background of the current window when using `feh` to set the background
- `git-notify`: notify when a git commit is made
- `microphone`: control the microphone
- `monitor`: print the current monitor name
- `night-mode`: toggle night mode
- `openweathermap-detailed`: print the detailed weather information
- `popup-calendar`: show a calendar in a popup
- `rofi-bluetooth`: show a rofi menu to manage bluetooth devices
- `rofi-randr`: show a rofi menu to manage the screen resolution
- `rofi-run`: show a rofi menu to run commands
- `rofi-xrandr`: show a rofi menu to manage the screen resolution with charts
- `screenshooter`: take a screenshot
- `spotify`: get the current song playing in spotify
- `sysupdate`: update the system
- `toggle`: toggle the state of some applications
- `updates`: check for updates
- `wall-d`: change and restore the wallpaper using different backends such us `feh` or `xwallpaper`
- `weather`: print the current weather information
