First of all let's start with basics. Pick your favorite plugin manager: [Pathogen](https://github.com/tpope/vim-pathogen), [Vundle](https://github.com/gmarik/vundle), [NeoBundle](https://github.com/Shougo/neobundle.vim) or [vim-plug](https://github.com/junegunn/vim-plug), just to name a few. Pathogen is the oldest, simplest, and most featureless. Vundle is very popular and I've used it for a long time before. If you're using some of [Shougo's plugins](https://github.com/Shougo), you should probably pick NeoBundle. Last but not least is vim-plug, which I've recently switched to.

- Pathogen
  + `git clone https://github.com/morhetz/gruvbox.git ~/.vim/bundle/gruvbox`  
- Vundle
  + Add `Bundle 'morhetz/gruvbox'` to your .vimrc and run `:BundleInstall`
- NeoBundle
  + Add `NeoBundle 'morhetz/gruvbox'` to your .vimrc and run `:NeoBundleInstall`
- vim-plug
  + Add `Plug 'morhetz/gruvbox'` to your .vimrc and run `:PlugInstall`

Then add the line `colorscheme gruvbox` to your .vimrc file, and restart vim.

If you're using GUI version of vim that should be enough. Otherwise let me guide through the hell of [terminal specific issues](https://github.com/morhetz/gruvbox/wiki/Terminal-specific).

Refer [Usage page](https://github.com/morhetz/gruvbox/wiki/Usage) on dark and light themes switching and and cursor inversions.