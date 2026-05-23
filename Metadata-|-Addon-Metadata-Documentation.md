This is the documentation for all the variables in `metadata.json`.
## name
**String**<br>
Displayed name for your add-on.

## description
**String**<br>
Description for your add-on.

## authors
**Array of String Arrays**<br>
Contributors for your add-on. Each element of the variable is a String Array. Each String Array contains the contributor's name, and the contributor's role.
```json
"authors": [
	["NicklySuffer", "Artist/Animator"],
	["WolfKylis", "Character Design"]
],
```
↓
```
NicklySuffer - Artist/Animator
WolfKylis - Character Design
```

## color
**String**<br>
Hexadecimal value of the background color of the add-on, prefixed with a `#`.