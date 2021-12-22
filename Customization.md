There is no need to fork this repository in order to customize it. Everything can be customized by leveraging the `custom-config` directory. You are encouraged to maintain a separate github repository of configurations for your own dotfiles.

The custom-config directory is intended to be the central location for all of your customizations. It is recommended that you maintain a github repository of your configurations. You may add the contents to the `custom-config` like so;

```sh
$ cd <dotfiles_dir>/custom-config
$ git init
$ git remote add origin git@github.com:your-username/your-custom-config-repo.git
$ git pull origin master
```

If you updated the updated the directory `<dotfiles_dir>/custom-config` you will need to apply those changes:

- To apply configuration files from scratch after the installation process you should only run the installation command
  with the same flags you did before but with `--nodeps` to avoid installing all dependencies again.

- In some cases there are directories that already have their own `./install` script. You will need to execute only that
  installation script if the changes are on those directories.

- **In case you want to ensure that your customizations are applied to all your dotfiles you should run the script `<dotfiles_dir>/install`.** This will automatically run the installation process for all the dotfiles in your dotfiles directory.

### Examples

![i3 with alacritty](https://raw.githubusercontent.com/ulises-jeremias/dotfiles/master/static/nvim.png)

![Apps finder](https://raw.githubusercontent.com/ulises-jeremias/dotfiles/master/static/screenshot-launchpad.png)

![Apps finder](https://raw.githubusercontent.com/ulises-jeremias/dotfiles/master/static/screenshot-spotlight-dark.png)

![Apps finder](https://raw.githubusercontent.com/ulises-jeremias/dotfiles/master/static/screenshot-nord-two-lines.png)
