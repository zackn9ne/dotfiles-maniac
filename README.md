# dotfiles-maniac

zackn9ne's dotfiles. Configs live in this repo and get symlinked into `~`, so
editing either side edits the same file.

## Setup

Requires `git` and [GNU Stow](https://www.gnu.org/software/stow/)
(`sudo apt install stow`, `sudo dnf install stow`, `brew install stow`).

```sh
git clone https://github.com/zackn9ne/dotfiles-maniac.git ~/dotfiles-maniac
cd ~/dotfiles-maniac

stow -n -v tmux vim   # dry run: shows what will be linked, changes nothing
stow -v tmux vim      # create the links

# nvim isn't laid out for stow, so link the folder directly
mkdir -p ~/.config
ln -s ~/dotfiles-maniac/nvim ~/.config/nvim
```

Result:

```
~/.tmux.conf        -> dotfiles-maniac/tmux/.tmux.conf
~/color-chequer.sh  -> dotfiles-maniac/tmux/color-chequer.sh
~/.vimrc            -> dotfiles-maniac/vim/.vimrc
~/.config/nvim      -> ~/dotfiles-maniac/nvim
```

If stow reports a conflict, a real file is already in the way. Move it aside
(e.g. `mv ~/.tmux.conf ~/.tmux.conf.bak`) and run stow again.

First launch of vim / nvim downloads plugins (vim-plug, lazy.nvim), so be online.

## Reloading tmux

Inside tmux: `C-b r`. From any shell:

```sh
tmux source-file ~/.tmux.conf
```

Commenting a line out and re-sourcing won't clear an option that is already
set; unset it on the running server (e.g. `tmux set -gu window-style`) or
restart tmux.

## Undo

```sh
cd ~/dotfiles-maniac && stow -D tmux vim
rm ~/.config/nvim
```
