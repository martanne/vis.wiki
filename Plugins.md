A [Lua based editor extension API](http://martanne.github.io/vis/doc/) is provided 
for in-process plugin development.

## Installing a Plugin

Plugins are loaded using [`require(name)`](https://www.lua.org/manual/5.3/manual.html#pdf-require)
from your [`visrc.lua` configuration file](https://github.com/martanne/vis/blob/master/lua/visrc.lua),
leveraging the standard Lua module system. The used runtime paths can be displayed using
`:help "Lua paths"`, the lookup order is also [documented in the manual page](http://martanne.github.io/vis/man/vis.1.html#FILES).

```lua
-- load standard vis runtime files, must be done before anything else
require('vis')
-- load plugin called `<name>` (notice the omission of the `.lua` file extension)
require('<name>')

-- the remainder of your visrc.lua configuration file
```

## Existing Plugins

A few standard plugins [are included in the main repository](https://github.com/martanne/vis/tree/master/lua/plugins).

Below is a list of externally developed plugins, the quality of which may vary:

 * [vis-autoclose](https://codeberg.org/luxanna/vis-autoclose) - automatically close/remove brackets
 * [vis-backspace](https://github.com/milhnl/vis-backspace) - remove backspaces with alignment to tabwidth, like vim's softtabstop
 * [vis-backup](https://github.com/roguh/vis-backup) - make backups of current files before saving
 * [vis-build](https://gitlab.com/muhq/vis-build) - asynchronously run (build) commands
 * [vis-bytepos](https://github.com/seifferth/vis-bytepos) - display the cursor's byte offset when pressing `gi`
 * [vis-colorizer](https://github.com/thimc/vis-colorizer) - highlight hex colors inline
 * [vis-commentary](https://github.com/lutobler/vis-commentary) - automatic block comments for most languages
 * [vis-complete-line](https://repo.or.cz/vis-complete-line.git) - `<C-e>`, `<C-y>`, and `<C-x><C-l>`, like in vim
 * [vis-copypasta](https://github.com/roguh/vis-copypasta) - `C-c` and `C-v` to copy and paste with `Ctrl-C` and `Ctrl-v`
 * [vis-cscope](https://git.sr.ht/~emg/vis-cscope) - cscope support similar to vim's
 * [vis-ctags](https://github.com/kupospelov/vis-ctags) - add basic ctags support
 * [vis-cursors](https://github.com/erf/vis-cursors) - remember last cursor position per file
 * [vis-dict](https://codefloe.com/mcepl/vis-dict) -  dictd(8) client for vis
 * [vis-dvorak](https://git.disroot.org/oink/vis-dvorak) - Remaps existing keybindings of vi-related keys to fit the Dvorak keyboard layout
 * [vis-editorconfig](https://github.com/vktec/vis-editorconfig) - automatically parse and apply `.editorconfig` files
 * [vis-editorconfig-options](https://github.com/milhnl/vis-editorconfig-options) - .editorconfig support without external dependencies
 * [vis-eval](https://github.com/seifferth/vis-eval) - evaluate markdown code blocks without leaving the text editor
 * [vis-exchange](https://repo.or.cz/vis-exchange.git) - operator for swapping a pair of ranges
 * [vis-fenced-insert](https://repo.or.cz/vis-fenced-insert.git) - insert mode as that of traditional vi
 * [vis-filetype-settings](https://github.com/jocap/vis-filetype-settings) - set options automatically depending on filetype
 * [vis-format](https://github.com/milhnl/vis-format) - format file or range using external tool
 * [vis-fzf-mru](https://github.com/peaceant/vis-fzf-mru) - open recently used files with fzf
 * [vis-fzf-open](https://codefloe.com/mcepl/vis-fzf-open/) - open files with fzf
 * [vis-fugitive](https://codefloe.com/mcepl/vis-fugitive) - vis bindings for git commands (the name is a bit aspirational)
 * [vis-go](https://gitlab.com/timoha/vis-go) - [Go](https://golang.org) development plugin
 * [vis-goto-file](https://repo.or.cz/vis-goto-file.git) - `gf` and `<C-w>f`, similar to vim's
 * [vis-gpg](https://github.com/rnpnr/vis-gpg) - edit [GPG](https://gnupg.org/) files seamlessly and in place.
 * [vis-ins-completion](https://github.com/jpaulogg/vis-ins-completion) - basic vim-like insert mode completion.
 * [vis-inotify](https://gitlab.com/muhq/vis-inotify) - watch files using inotifywait
 * [vis-highlight](https://github.com/erf/vis-highlight) - highlight multiple Lua patterns with optional style
 * [vis-jump](https://codefloe.com/mcepl/vis-jump) - `gx` jump to the external link (with custom processor, if required)
 * [vis-lint](https://github.com/rnpnr/vis-lint) - lint or fix the current file and display the output in the message window.
 * [vis-lockfiles](https://gitlab.com/muhq/vis-lockfiles) - detect concurrent edits using lock files
 * [vis-lspc](https://gitlab.com/muhq/vis-lspc) - language server protocol client
 * [vis-modelines](https://github.com/lutobler/vis-modelines) - basic support for Vim modelines
 * [vis-motsel](https://repo.or.cz/vis-motsel.git) - create selections from motions
 * [vis-open-file-under-cursor](https://codefloe.com/mcepl/vis-open-file-under-cursor) - open file at primary cursor location
 * [vis-open_rej](https://codefloe.com/mcepl/vis-open_rej) - open the .rej file if present for the currently opened file
 * [vis-options-backport](https://github.com/milhnl/vis-options-backport) - make vis options available in lua for vis <=0.8
 * [vis-orgmode](https://codefloe.com/mcepl/vis-orgmode) - tools helping work with [org-mode](https://orgmode.org/manual/) documents
 * [vis-outdated](https://github.com/erf/vis-outdated) - keep up-to-date with a list of git repos
 * [vis-pairs](https://repo.or.cz/vis-pairs.git) - textobjects and motions for delimited blocks
 * [vis-par](https://codefloe.com/mcepl/vis-par) ­- Reformatting paragraphs in vis(1) (uses par(1) for the real work)
 * [vis-parkour](https://repo.or.cz/vis-parkour.git) - structured editing for Lisps
 * [vis-plug](https://github.com/erf/vis-plug) - a minimal plugin (and theme) manager for vis
 * [vis-quickfix](https://repo.or.cz/vis-quickfix.git) - most of vim's QuickFix commands
 * [vis-session](https://codefloe.com/mcepl/vis-session/) - saves and restores some session variables on exit/restart of vis
 * [vis-shebang](https://github.com/e-zk/vis-shebang) - set syntax based on file [shebang](https://en.wikipedia.org/wiki/Shebang_(Unix))
 * [vis-smart-backspace](https://github.com/ingolemo/vis-smart-backspace) - delete spaces at start of lines, like vim's softtabstop
 * [vis-smart-numbers](https://git.disroot.org/oink/vis-smart-numbers) - Set relative line numbers in normal mode, and regular line numbers in insert mode.
 * [vis-sneak](https://github.com/erf/vis-sneak) - jump to a location specified by two characters 
 * [vis-snippets](https://codefloe.com/mcepl/vis-snippets) - expand VS Code-like JSON snippets 
 * [vis-spellcheck](https://gitlab.com/muhq/vis-spellcheck) - syntax aware spellchecking
 * [vis-super-shellout](https://github.com/seifferth/vis-super-shellout) - an alternative way to insert output from arbitrary shell commands
 * [vis-surround](https://repo.or.cz/vis-surround.git) - operators for adding/changing/deleting block delimiters
 * [vis-tables](https://www.thyssentishman.com/git/ptt/log.html) - an editor agnostic plain text table formatter with bindings for vis
 * [vis-tabulator](https://codeberg.org/luxanna/vis-tabulator) - add/remove tabulators at the beginning of each line in the selection
 * [vis-todo](https://github.com/seifferth/vis-todo) - jump to next occurrence of 'TODO' when pressing `gt`
 * [vis-title](https://github.com/erf/vis-title) - set terminal title to current file
 * [vis-tmux-repl](https://github.com/maciejjan/vis-tmux-repl) - send text from vis to another tmux pane (e.g. a read-eval-print loop)
 * [vis-toggler](https://repo.or.cz/vis-toggler.git) - improved `<C-a>`/`<C-x>`, `~`, `g~`, `gu`, and `gU`
 * [vis-treesitter](https://codeberg.org/runitclean/vis-treesitter) - Add basic tree-sitter support.
 * [vis-ultisnips](https://github.com/machinedgod/vis-ultisnips) - snippet plugin. Supports both SnipMate and UltiSnips, however has limited support for latter.
 * [vis-tasks](https://github.com/mpolitzer/vis-tasks) - a simple todo list manager
 * [vis-yank-highlight](https://codefloe.com/mcepl/vis-yank-highlight) - Make the yanked region apparent!

If you have written an extension for vis, you can share it on the list above.

## vis-plugins

The [https://erf.github.io/vis-plugins](https://erf.github.io/vis-plugins/) is a web page with a more interactive view of vis plugins and themes. 

You are welcome to contribute with PR's to [vis-plugins](https://github.com/erf/vis-plugins)