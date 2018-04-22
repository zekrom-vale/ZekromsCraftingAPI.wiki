### Setting up trigger or modes for crafting to your interface config (Click to craft)
* `"/gui/`yourButton`/callback"`: "trigger" Defines that the button runs trigger() to start crafting
* `"/gui/`yourButton2`/callback"`: "mode" Defines that the button runs mode() to switch modes
* `"/scriptWidgetCallbacks"`: [<"trigger"><,"mode">] Defines the functions that can be called
* `"/scripts/-"`: "/scripts/ZekTrigger.lua" Defines the script the functions are in
```
{
"gui":{
	...
	"yourButton":{
		"type":"button",
		...
		"callback":"trigger"
	},
	"yourButton2":{
		"type":"button",
		...
		"callback":"mode"
	},
	...
},
"scriptWidgetCallbacks":[<"trigger"><,"mode">],
"scripts":["/scripts/ZekTrigger.lua"]
}
```