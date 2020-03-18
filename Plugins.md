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

### Plugin Conventions

Consider keeping your plugin in a git repo with the name `vis-<name>`.

Consider naming your main script `init.lua`, so we are able to `require` the containing directory.

Consider cloning or linking your plugin folder to `.config/vis/plugins`, so from `visrc.lua` you'd call `require 'plugins/my_plugin`.

### Existing Plugins

A few standard plugins [are included in the main repository](https://github.com/martanne/vis/tree/master/lua/plugins).

Below is a list of externally developed plugins, the quality of which may vary:

 * [vis-cursors](https://github.com/erf/vis-cursors) - remember last cursor position per file
 * [vis-backup](https://github.com/hucal/vis-backup) - make backups of current files before saving
 * [vis-fzf-open](https://github.com/guillaumecherel/vis-fzf-open) - open files with fzf
 * [vis-ctags](https://github.com/kupospelov/vis-ctags) - add basic ctags support
 * [vis-editorconfig](https://github.com/vktec/vis-editorconfig) - automatically parse and apply `.editorconfig` files
 * [vis-commentary](https://github.com/lutobler/vis-commentary) - automatic block comments for most languages
 * [vis-modelines](https://github.com/lutobler/vis-modelines) - basic support for Vim modelines
 * [vis-surround](https://repo.or.cz/vis-surround.git) - operators for adding/changing/deleting block delimiters
 * [vis-pairs](https://repo.or.cz/vis-pairs.git) - textobjects and motions for delimited blocks
 * [vis-title](https://github.com/erf/vis-title) - set terminal title to current file
 * [vis-filetype-settings](https://github.com/jocap/vis-filetype-settings) - set options automatically depending on filetype
 * [vis-fenced-insert](https://repo.or.cz/vis-fenced-insert.git) - insert mode as that of traditional vi
 * [parkour](https://repo.or.cz/parkour.git) - a simple Paredit
 * [vis-super-shellout](https://github.com/seifferth/vis-super-shellout) - an alternative way to insert output from arbitrary shell commands
 * [vis-go](https://gitlab.com/timoha/vis-go) - [Go](https://golang.org) development plugin
 * [vis-fzf-mru](https://github.com/peaceant/vis-fzf-mru) - open recently used files with fzf
 * [vis-quickfix](https://repo.or.cz/vis-quickfix.git) - most of vim's QuickFix commands
 * [vis-goto-file](https://repo.or.cz/vis-goto-file.git) - `gf` and `<C-w>f`, similar to vim's
 * [vis-jump](https://gitlab.com/mcepl/vis-jump) - `gx` jump to the external link (with custom processor, if required), like in the vim’s netrw.
 * [vis-toggler](https://repo.or.cz/vis-toggler.git) - improved `<C-a>`/`<C-x>`, `~`, `g~`, `gu`, and `gU`
 * [vis-motsel](https://repo.or.cz/vis-motsel.git) - create selections from motions
 * [vis-smart-backspace](https://github.com/ingolemo/vis-smart-backspace) - delete spaces at start of lines, like vim's softtabstop
 * [vis-plug](https://github.com/erf/vis-plug) - an experimental minimal plugin manager for vis

If you have written an extension for vis, you can share it on the list above.
