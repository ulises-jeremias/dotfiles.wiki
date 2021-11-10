We **don't** install the [Xfce4](https://xfce.org/) Window Manager when installing your dotfiles. In case you want to use it, you will need to install it by yourself. You can check the installation instructions for your OS [here](https://xfce.org/download)

As you may know, all `xfce4` configurations are located at `~/.config/xfce4`, which is a symlink to the directory `<dotfiles_dir>/custom-config/xfce4`. You are completely free to configure it as you wish. In case you have problems or want to go back, you can see the default configuration in `<dotfiles_dir>/default-config/xfce4`.

As mentioned in the [section above](#window-managers), the installed dotfiles are backed by some xfce4 by default, so you will be able to use them without any additional configuration.

All the customization you apply to XFCE4 will be applied globally to all the installed dotfiles and affect
for good to all the Window Managers you have installed.

In case you want to customize anything related with XFCE4 or any other tool in general, you can use `xfce4-settings-manager` to change the common configuration for all the dotfiles.

You can locate the Settings Manager using the jgmenu as follows:

![](https://raw.githubusercontent.com/wiki/ulises-jeremias/dotfiles/images/settings-manager-open.gif)

It will open a window similar to the following:

![](https://raw.githubusercontent.com/wiki/ulises-jeremias/dotfiles/images/settings.jpg)

In there you can customize the keyboard shortcuts, mouse and touchpad, default applications
such us browser, terminal emulator and file manager.

Also power manager settings, common appearence, among others.
