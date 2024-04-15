A list of community-provided patches.

* [`smartcase` and `literal` search options](https://repo.or.cz/vis/gkirilov.git/patch/patch-search-options)  
    A sample setup, where `/` searches for fixed strings, `g/` - for regular expressions:
    ```lua
    vis.events.subscribe(vis.events.INIT, function()
        vis:command'set smartcase on'
        vis:map(vis.modes.NORMAL, '/', function() vis:command'set literal on' vis:feedkeys'<vis-search-forward>' end)
        vis:map(vis.modes.NORMAL, 'g/', function() vis:command'set literal off' vis:feedkeys'<vis-search-forward>' end)
    end)
    ```
* [operator to add cursors on each line of a textobject/motion](https://repo.or.cz/vis/gkirilov.git/patch/patch-lastcol-multisel-operator)  
    It's mapped to `<C-v>` by default, as, at least in some cases, it resembles visual block mode in vim.
* [Allow lua to style the line numbers](https://github.com/fischerling/vis/commit/2d37b375eea7baf0ad27e8fead755924d75eb561.diff)  
    This allows [vis-lspc](https://gitlab.com/muhq/vis-lspc) to subliminally notify about available diagnostics without interfering with highlighted text.
    ![Screenshot of vis-lspc presenting diagnostics and colored line numbers](https://github.com/martanne/vis/assets/1218430/f32a18d4-2c7a-49e8-914d-87afbf294276)

* [add bell notification (beep)](https://github.com/martanne/vis/pull/945) The bell is sounded when there is nothing to undo/redo.
* [experimental mouse support](https://github.com/dther/vis/compare/4d97ccc...dther:vis:mouse-patch-v0.diff)  
   Basic mouse support. Click anywhere to move the cursor, drag to begin visual selection, and scroll with the mouse wheel. See [`README.mouse.md`](https://github.com/dther/vis/blob/mouse-patch-v0/README.mouse.md) for usage, implementation details as well as notes on extension and points of improvement. [Asciinema demo.](https://asciinema.org/a/654200)