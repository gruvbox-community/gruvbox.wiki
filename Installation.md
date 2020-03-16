# General

First of all let's start with basics. Pick your favorite plugin manager: [Pathogen](https://github.com/tpope/vim-pathogen), [Vundle](https://github.com/gmarik/vundle), [NeoBundle](https://github.com/Shougo/neobundle.vim) or [vim-plug](https://github.com/junegunn/vim-plug), just to name a few. Pathogen is the oldest, simplest, and most featureless. Vundle is very popular and I've used it for a long time before. If you're using some of [Shougo's plugins](https://github.com/Shougo), you should probably pick NeoBundle. Last but not least is vim-plug, which I've recently switched to.

- Pathogen
  + `git clone https://github.com/gruvbox-community/gruvbox.git ~/.vim/bundle/gruvbox`  
- Vundle
  + Add `Plugin 'gruvbox-community/gruvbox'` to your .vimrc and run `:PluginInstall`
- NeoBundle
  + Add `NeoBundle 'gruvbox-community/gruvbox'` to your .vimrc and run `:NeoBundleInstall`
- vim-plug
  + Add `Plug 'gruvbox-community/gruvbox'` to your .vimrc and run `:PlugInstall`
- Vim-8
  + `git clone https://github.com/gruvbox-community/gruvbox.git ~/.vim/pack/default/start/gruvbox`


Then add the line `colorscheme gruvbox` to your .vimrc file, and restart vim.

If you're using GUI version of vim that should be enough. Otherwise let me guide you through the hell of [terminal specific issues](https://github.com/gruvbox-community/gruvbox/wiki/Terminal-specific).

Refer [Usage page](https://github.com/gruvbox-community/gruvbox/wiki/Usage) on dark and light themes switching and cursor inversions.

# Arch Linux / Manjaro Linux

The vim and vim-airline gruvbox color schemes are available from the AUR as [vim-gruvbox-community](https://aur.archlinux.org/packages/vim-gruvbox-community/) and [vim-airline-gruvbox-git](https://aur.archlinux.org/packages/vim-airline-gruvbox-git/), respectively.
