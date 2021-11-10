# Zsh

Any file in your `<dotfiles_dir>/custom-config` directory ending with `.sh` will automatically be sourced when you open a shell. You can use this to add additional alias, functions, etc.

For example, you can create the file `<dotfiles_dir>/custom-config/zsh/paths.sh` with the following content.

```sh
# custom exports

export LD_LIBRARY_PATH=/usr/local/lib
export PATH="$(yarn global bin):$HOME/bin:$HOME/.local/bin:$PATH"

export NVM_DIR="$HOME/.config"
[ -s "$NVM_DIR/nvm.sh" ] && \. "$NVM_DIR/nvm.sh"  # This loads nvm
[ -s "$NVM_DIR/zsh_completion" ] && \. "$NVM_DIR/zsh_completion"  # This loads nvm zsh_completion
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
