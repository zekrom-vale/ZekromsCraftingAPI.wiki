## Multicraft
### Crafting config
#### Due to the way the script works you can use an array or object at the root `/`
* `/Unique Identifier`: `String` Defines the **ID** for the recipe (To compensate for the lacking JSON-patch system)
* `"/input"`: `Array` Defines **paramaters** for the crafting `input`
	* `"/input/*/name"`: `String` The `item name` to check for
		* `"/input/*/count"`: `Int` The **amount** to check for
		* `"/input/*/names"`: `Array of String` Defines the possible `items` to use
		* `"/input/*/damage"`: `Number` How much to **damage the item** instead of consuming it (Positive numbers round up negative numbers round down) | `Default(null)`
		* `"/input/*/consume"`: `Bool` Defines whether to **consume the item** or not | `Default(false)`
* `"/output"`: `Array` Defines **paramaters** for the crafting `output`
	* `"/output/*/name"`: `String` The `item name` to give
		* `"/output/*/count"`: `String` The **amount** to give
	* `"/output/*/pool"`: `String` Defines the `pool` to generate
		* `"/output/*/level"`: `Int` The `pool level` to generate | `Default(0)`
* `"/delay"`: `Int` **Time** for the **item to craft** times the dt must be an integer | `Default(0)`
* `"/shaped"`: `Bool` Only runs in the **order given** instead of shapeless | `Default(false)`
* `"/level"`: `Int` Defines the minimum crafting `level` required to craft | `Default(1)`
##### Using an object (Recommended)
```
{
`Unique Identifier`:{
	"input":[
		{"name":`String`,"count":`Int` <,"damage":`Number`> <,"consume":`Bool`>},
		{},//Empty slot only for shaped
		{"names":`Array of String`,"count":`Int` <,"damage":`Number`> <,"consume":`Bool`>}
	],
	"output":[
		{"name":`String`,"count":`Int`},
		{"pool":`String` <,"level": `Int`>}
	]
	<,"delay":`Int`>
	<,"shaped":`Bool`>
	<,"level":`Int`>
}...}
```
---
##### Using an array
```
[{
	"input":[
		{"name":`String`,"count":`Int` <,"damage":`Number`> <,"consume":`Bool`>},
		{},//Empty slot only for shaped
		{"names":`Array of String`,"count":`Int` <,"damage":`Number`> <,"consume":`Bool`>}
	],
	"output":[
		{"name":`String`,"count":`Int`},
		{"pool":`String` <,"level": `Int`>}
	]
	<,"delay":`Int`>
	<,"shaped":`Bool`>
	<,"level":`Int`>
}...]
```