gruvbox comes in two modes, dark and light. To toggle between them just set background to an appropriate value:

	set background=dark    " Setting dark mode
	set background=light   " Setting light mode

If you have [tpope's vim-unimpaired](https://github.com/tpope/vim-unimpaired) installed, you could easily switch with `cob` mapping.

Since gruvbox inverts cursor color, it could be awkward to determine current position, when the search is highlighted. To get single cursor color while searching, map these gruvbox functions same way:

	nnoremap <silent> <Leader><Space> :call gruvbox#hls_toggle()<CR>
	inoremap <silent> <Leader><Space> <ESC>:call gruvbox#hls_toggle()<CR>a
	vnoremap <silent> <Leader><Space> <ESC>:call gruvbox#hls_toggle()<CR>gv
 
	nnoremap <silent> <CR> :call gruvbox#hls_hide()<CR><CR>
  
	nnoremap * :let @/ = ""<CR>:call gruvbox#hls_show()<CR>*
	nnoremap / :let @/ = ""<CR>:call gruvbox#hls_show()<CR>/
	nnoremap ? :let @/ = ""<CR>:call gruvbox#hls_show()<CR>?

So you'll get `g:gruvbox_hls_cursor` (orange by default) cursor color when highlight search is on and inverted one otherwise. With such mappings you could also toggle search highlight on and off with <Leader><Space> and hide it with Enter.