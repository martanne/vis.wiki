As vis uses the lua programming language for extension, there is no need for a [plugin manager](https://github.com/martanne/vis/issues/331) as for vim: lua provides everything needed.

Writing an extension
--------------------

With recent versions of lua, the function `require('modulename')` can load `modulename.lua` in the vis lua directory (like `~/.config/vis/`).

Then, to write an extension, nothing is required, just write the code on a single lua file.

Installing an extension
-----------------------

To install an extension, download the file in `~/.config/lua/` and add the following to `~/.config/vis/visrc.lua`:

`visrc.lua`:
```lua
require('vis')
require('<name>')

[...]
```

With `<name>` being by the extension file name with the `.lua` extension removed.

It is better to have `require('vis')` before the other require as it ensure that all vis functions are accessible from the extension files.

Available extensions
--------------------

- More to come soon!

If you have written an extension for vis, you can share it on the list above.

- [swiper](https://raw.githubusercontent.com/sshbio/Config/master/vis/.config/vis/swiper.lua) - jump to a line by selecting it with vis-menu.