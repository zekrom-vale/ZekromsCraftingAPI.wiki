# Using functions in your lua file
Use `require /Path` to plug into the functions of each .lua file

## ZekromsContainerUtil.lua
### `bool` Zcontainer.consumeAt(`item descriptor` item , `Array of 2 Int` range)
Consumes the given `item` within the `range` given.  Returns `true` if successful and `false` otherwise.

### `Bool or Object` Zcontainer.putAt(`item descriptor` item, `Array of 2 Int` range)
Trys to insert the `item` within the given `range` returns the `item descriptor` of the overflow or `true` if there is no overflow.

## ZekromsItemUtil.lua
### `bool` Zitem.damage(`item descriptor` item [,`Array of Int` range])
Damages the `item` and removes it if the durabilityHit is grater than or equal to the durability in the given range or `self.input`.  Returns `false` if it fails, and `true` otherwise.  Add `item.damage` to change the factor just like in the Crafting config at `"/input/*/damage"`

## ZekromsUtil.lua
### `String` Zutil.sbName()
Returns the `item name` or `object name` as well as the `object ID` for logging purposes.

### `Table or Object` Zutil.deepcopy(`Table or Object`)
Returns a copy of the `Object` or `Table` based off of http://lua-users.org/wiki/CopyTable
