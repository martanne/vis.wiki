How to | in kakoune | in vis 
-- | -- | -- 
select regex inside current selection | `s` | `:x/regex/`
split the current selection according to the regex entered | `S` | `:y/regex/`
split the current selections on line boundaries | `<a-s>` | `:x ` which is an alias for `:x/.*\n/`
merge contiguous selections together | `<a-m>` |
keep only the nth selection  | `n<space>` | `:g n`
remove the nth selection | `n<a-space>` | `:v n`
keep only the selections that contains a match for this regex | `<a-k>` | `:g/regex/`
keep the selections not containing a match | `<a-K>` | `:v/regex/`
save the current selections to the register | `Z` | 
append the current selections to the register | `<a-Z>` | 
restore the selections from the register | `z` | 
add the selections from the register to the existing ones | `<a-z>` | 
