Welcome to the Exclusion wiki!
```
options:
    2: &x&E&F&3&2&8&9
    1: &6&lExclusion &r>>

command /filter <text> <text>:
	permission: Exclusion.filter
	trigger:
		if arg-1 is "add":
			add arg-2 to {filter::*}
			send "&7added %arg-2% to content filter"
		if arg-1 is "remove":
			remove arg-2 from {filter::*}
			send "&7Removed %arg-2% from the content filter"

on tab complete of "/filter":
	set tab completions for position 1 to "add" and "remove"
	set tab completions for position 2 to "%{filter::*}%"
```