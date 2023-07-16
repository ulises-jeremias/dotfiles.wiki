Zsh, or Z Shell, is a powerful and feature-rich shell that provides an enhanced command-line experience. It is designed to be highly customizable and offers many advantages over other shells like Bash or Fish. In our dotfiles setup, we have chosen to use Zsh as the default shell for several reasons.

🚀 **Improved User Experience**: Zsh offers many interactive features that enhance productivity and convenience. It provides advanced tab completion, spelling correction, history search, and globbing capabilities, making it easier and faster to work with the command line.

🔧 **Customization Options**: Zsh is highly customizable, allowing you to personalize your shell environment to suit your preferences. With Zsh, you can define custom functions, aliases, and keybindings to streamline your workflow. You can also choose from a wide range of prompt themes and plugins to enhance your shell experience.

💡 **Advanced Scripting Support**: Zsh offers a powerful scripting language with additional features compared to other shells. It supports advanced control structures, associative arrays, and regular expressions, making it a great choice for scripting complex tasks.

🔋 **Extensive Plugin Ecosystem**: Zsh has a vibrant community that has developed numerous plugins and extensions to extend its functionality. You can easily enhance your Zsh environment with plugins for syntax highlighting, auto-suggestions, Git integration, and more. These plugins can greatly improve your productivity and make working in the shell more enjoyable.

🔗 **Seamless Compatibility**: Zsh is fully compatible with most shell scripts written for Bash. You can run your existing Bash scripts without any modifications in Zsh, ensuring a smooth transition. Additionally, Zsh provides better handling of corner cases and edge scenarios compared to other shells.

By using Zsh as the default shell in our dotfiles setup, we aim to provide an optimized and personalized command-line experience. With its extensive features, customization options, and vibrant community support, Zsh empowers you to maximize your productivity and efficiency in the shell environment.

## Customizing Zsh!

Any file in your `<dotfiles_dir>/config/zsh/custom` directory ending with `.zsh` will automatically be sourced when you open a shell. You can use this to add additional aliases, functions, etc.

For example, you can create the file `<dotfiles_dir>/config/zsh/custom/paths.zsh` with the following content:

```sh
# custom bin directory
PATH="$HOME/bin:$HOME/.local/bin:$PATH"

# ld
LD_LIBRARY_PATH="/usr/local/lib:/usr/lib:${LD_LIBRARY_PATH}"

# yarn and fnm
PATH="$(yarn global bin):$PATH"
PATH="$HOME/.fnm:$PATH"
eval "$(fnm env)"

# Golang
GOPATH="$HOME/go"
GOROOT="$HOME/.go"
PATH="$GOPATH/bin:$PATH"

export LD_LIBRARY_PATH PATH GOPATH GOROOT
```

This file will be automatically sourced.

<details>
<summary>Parameters</summary>

It is possible to parameterize the default Zsh configuration with certain environment variables. You just need to create the file `<dotfiles_dir>/config/zsh/custom/zsh-preconfig.zsh` with one of the following variables:

- `ZSH_NO_DEFAULTS`: If set, the default configuration will not be loaded.
- `ZSH_NO_DEFAULT_PROMPT`: If set, the default prompt will not be loaded.

Example file content:

```sh
ZSH_NO_DEFAULT_PROMPT=true
```

This will prevent the default prompt from being loaded, but the default configuration will still be loaded.
</details>

<details>
<summary>Zsh + Antigen</summary>

[Antigen](https://github.com/zsh-users/antigen) is a small set of functions that help you easily manage your shell (Zsh) plugins, called bundles. The concept is pretty much the same as bundles in a typical vim+pathogen setup.

You can easily add Antigen as your plugins manager on your Zsh configuration.

First, execute the following command to download the latest stable version of Antigen into your home directory (check the [installation](https://github.com/zsh-users/antigen#installation) steps for more details):

```sh
curl -L git.io/antigen > ~/.antigen.zsh
```

Then, create the file `<dotfiles_dir>/config/zsh/custom/antigen.zsh` with the following content:

```sh
source "${HOME}"/.antigen.zsh

antigen apply
```

This file will be automatically sourced.
</details>

<details>
<summary>Zsh + Power Level 10k</summary>

You can use [Power Level 10k](https://github.com/romkatv/powerlevel10k) as your Zsh theme by installing it and creating a custom file, e.g., `<dotfiles_dir>/config/zsh/custom/p10k.zsh`, with the following content:

```sh
# Source Power Level 10k 💡
source /usr/share/zsh-theme-powerlevel10k/powerlevel10k.zsh-theme
# 💡

# To customize prompt, run `p10k configure` or edit ~/.p10k.zsh.
[ ! -f ~/.p10k.zsh ] || source ~/.p10k.zsh
```

This file will be automatically sourced.
</details>

<details>
<summary>Zsh + Oh My Zsh</summary>

To customize your dotfiles setup to use Oh My Zsh, you can follow these steps:

1. Install Oh My Zsh by running the following command in your terminal:

```shell
sh -c "$(curl -fsSL https://raw.github.com/ohmyzsh/ohmyzsh/master/tools/install.sh)"
```

2. Once Oh My Zsh is installed, you can create a custom file, e.g., `<dotfiles_dir>/config/zsh/custom/oh-my-zsh.zsh`, with the following content:

```shell
# Load Oh My Zsh
export ZSH="/your/oh-my-zsh/path"

source "$ZSH/oh-my-zsh.sh"
```

Make sure to replace `/your/oh-my-zsh/path` with the actual path to your Oh My Zsh installation directory.

3. Additionally, you can customize your Oh My Zsh configuration by creating or modifying the `.zshrc` file in your home directory. This file will be automatically sourced when you open a shell.

4. Restart your terminal or open a new shell session to apply the changes. Oh My Zsh should now be active, and your customizations will take effect.

With these steps, you can easily integrate Oh My Zsh into your dotfiles setup and take advantage of its powerful features and community-driven plugins and themes.

Feel free to explore the Oh My Zsh documentation and customize your shell experience to suit your needs and preferences. Happy customizing! ✨🚀
```