How to | in kakoune | in vis 
-- | -- | -- 
select regex inside current selection | `s` | `:x/regex/`
split the current selection according to the regex entered | `S` | `:y/regex/`
split the current selections on line boundaries | `<a-s>` | `:x ` which is an alias for `:x/.*\n/`
join selected lines | `<a-j>` | `J`
merge contiguous selections together | `<a-m>` |
keep only the nth selection  | `n<space>` |
remove a nth selection | `n<a-space>` |
keep only the selections that contains a match for this regex | `<a-k>` | `:g/regex/`
keep the selections not containing a match | `<a-K>` | `:v/regex/`
