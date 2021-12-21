Any file in your `<dotfiles_dir>/custom-config` directory ending with `.sh` will automatically be sourced when you open a shell. You can use this to add additional alias, functions, etc.

For example, you can create the file `<dotfiles_dir>/custom-config/zsh/paths.sh` with the following content.

```sh
# custom exports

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

## Zsh + Power Level 10k

You can use [Power Level 10k](https://github.com/romkatv/powerlevel10k) as your zsh theme installing it and creating a file at your `custom-config`, e.g. `<dotfiles_dir>/custom-config/zsh/p10k.sh`, with the following content:

```sh
# Source Power Level 10k <<1
source /usr/share/zsh-theme-powerlevel10k/powerlevel10k.zsh-theme
# >>1

# To customize prompt, run `p10k configure` or edit ~/.p10k.zsh.
[ ! -f ~/.p10k.zsh ] || source ~/.p10k.zsh
```

This file will be automatically sourced.

## Zsh + Oh My Zsh

TODO
