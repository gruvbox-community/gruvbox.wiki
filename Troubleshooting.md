### Troubleshooting
#### 1. Effect of gruvbox_256palette.sh gets reset on Alt-Tab

That's known issue with Ubuntu GTK-themes and//or VTE-based terminals. Refer [†][1] for more details. Known affected terms are Gnome Terminal, Terminator and Lilyterm and probably more VTE-based. Though, with Lilyterm option 'Dim text when inactive' set off, everything works fine. There is **no** known solution//workaround to fix this. If you're disappointed with such behavior, please report issues to terminal developers, there no thing I can currently do with that.

   [1]: https://github.com/morhetz/gruvbox/issues/13#issuecomment-30063099

#### 2. Cannot set contrast

If you are setting the value of `g:gruvbox_contrast_dark` or `g:gruvbox_contrast_light` and do not see any change try
setting the contrast before `colorscheme gruvbox` in your configuration.

#### 3. True colors look off

First, ensure your terminal supports true colors.
You can find some terminals that support true color and read about testing for true colors [here](https://gist.github.com/XVilka/8346728).

Next, try setting your `TERM` environment variable to `xterm-256color`.
You may have to set `t_8f` and `t_8b` as appropriately if you cannot permanently set `TERM` to this value, such as in tmux.
See `:help xterm-true-color` for more information.

If colors still look off, try testing with a minimal configuration containing only gruvbox and `:set termguicolors`.
A plugin may be overriding highlighting or other settings.

#### 3. Colors look off in tmux

Completely close all instances of tmux and set the following in `.tmux.conf`:

```sh
set -g default-terminal "tmux-256color"
set-option -ga terminal-overrides ",tmux-256color:Tc,xterm-256color:Tc"
```

Try launching tmux with `TERM=xterm-256color tmux` so the `TERM` environment variable is set properly before entering tmux.

If you are using true colors, make sure you follow the true color instructions above.
Test true colors in your shell outside of Vim both in tmux and outside of tmux to ensure that true colors work outside of Vim.

Make sure you are using at least tmux 2.6 for true colors.
You can check the version of tmux using the command `tmux -V`.
