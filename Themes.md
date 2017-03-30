Themes are defined in terms of Lua files, you might want to checkout the
[included default themes](https://github.com/martanne/vis/tree/master/lua/themes)
for a set of available styles.

# Style Syntax

The used style syntax was inherited from Scintilla, but only the following subset of its
[attributes (see "Styles and Styling" section)](https://foicica.com/scintillua/api.html#lexer)
are supported:

 * `fore: $color` and `back: $color` fore and background color respectively.

   Can refer to a fixed set of colors (`black`, `red`, `green`, `yellow`, `blue`, `magenta`,
   `cyan`, `white`), the terminal `default` color or a 24bit color specified in hex
   `#RRGGBB` which depending on terminal capabilities will be approximated by the closest
   color form the 256 color palette.

 * `reverse`
 * `[not]bold`
 * `[not]italics`
 * `[not]underlined`
 * `[not]blink`

# Community Themes

A list of community provided color themes. Feel free to reference your own!

 * [papercolor](https://raw.githubusercontent.com/jceb/dotfiles/master/config/vis/themes/papercolor.lua), [screenshot](https://raw.githubusercontent.com/jceb/dotfiles/master/config/vis/themes/papercolor_vis_vim_side_by_side.png)
 * [seti](https://raw.githubusercontent.com/erf/vis-theme-seti/master/seti.lua), [screenshot](https://raw.githubusercontent.com/erf/vis-theme-seti/master/screenshot.png)
 * [TODO: theme name](link-to-theme), [TODO: screenshot](link-to-screenshot)