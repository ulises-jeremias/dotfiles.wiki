We **don't** install the Openbox Window Manager when installing your dotfiles. In case you want to use it, you will need to install it by yourself. You can check the installation instructions for your OS [here](http://openbox.org/wiki/Openbox:Download)

As you may know, all `openbox` configurations are located at `~/.config/openbox`, which is a symlink to the directory `<dotfiles_dir>/custom-config/openbox`. You are completely free to configure it as you wish. In case you have problems or want to go back, you can see the default configuration in `<dotfiles_dir>/default-config/openbox`.

## Openbox Configuration

These dotfiles are fully compatible with the Openbox Configuration apps. You can use them instead of doing it by hand.
To do so, you need to install the `obconf` package.

When running it you should see a window as follows:

![](https://raw.githubusercontent.com/wiki/ulises-jeremias/dotfiles/images/obconf.jpg)

In there you can configure anything related to the window manager Openbox.
