https://github.com/mawww/kakoune/wiki/Normal-mode-commands

How to | in kakoune | in vis 
-- | -- | -- 
select regex inside current selection | `s` | `:x/regex/`
split the current selection according to the regex entered | `S` | `:y/regex/`
split the current selections on line boundaries | `<a-s>` | `:x ` which is an alias for `:x/.*\n/`
merge contiguous selections together | `<a-_>` |
keep only the nth selection  | `n<space>` | `:g n`
remove the nth selection | `n<a-space>` | `:v n`
keep only the selections that contains a match for this regex | `<a-k>` | `:g/regex/`
keep the selections not containing a match | `<a-K>` | `:v/regex/`
save the current selections to the register | `Z` | `s`
restore the selections from the register | `z` | `S`
union selections and register | `<a-z>u` | `\|`
intersect selections and register |`<a-z>i` | `&`
subtract register from selections | | `\`
complement selections | | `!`
pairwise combine selections from register with existing ones (union, intersect, leftmost, rightmost, longest, shortest) | `<a-z>u`, `<a-z>i`, `<a-z><`, `<a-z>>`, `<a-z>+`, `<a-z>-` | `z\|`, `z&`, `z<`, `z>`, `z+`, `z-`
pairwise combine the current selections to the register (same operations apply) | `<a-Z>{op}` | (save original selections `s`, perform operation with register `"{reg}{op}`, update register `"{reg}s`, restore original selections `S`)
flip selections cursor and anchor | `<a-;>` | `o`
select entire buffer | `%` | `:,` or `vae`
replace range by stdout of command | `\|` | `:<`
send range to stdin of command | `<a-\>` | `:>`