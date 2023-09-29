This guide explains creating and editing GUIs

# GUI Options
These options define the GUI used and what settings are applied to it
> ```json
> {
>   "title": "<dark_gray>Example GUI",
>   "size": 3,
>   "items": {}
> }
> ```

### Title (required)
The message displayed at the top of the GUI.
> ```json
> "title": "<dark_gray>Example Title"
> ```
### Size (required)
The number of rows the GUI should contain. Integer value between `1` and `6`.
> ```json
> "size": 3
> ```
### Items (required)
A MAP of items to display. Each entry needs its unique string identifier. See the [Items](#items) section below.
> ```json
> "items": {}
> ```

# Item Options
Items define what the GUI contains and how they behave when interacting with them. 
```json
{
  "title": "<dark_gray>Example GUI",
  "size": 3,
  "items": {
    "item_1": {
      "item": "minecraft:diamond_sword",
      "slots": [0],
      "count": 1,
      "name": "<blue><b>Example Sword",
      "lore": ["<gray><italic>Example lore!"],
      "nbt": {
        "Enchantments": [
          {
            "lvl": 3,
            "id": "minecraft:unbreaking"
          }
        ],
        "HideFlags": 1
      },
      "actions": {
        "action_1": {
          "type": "COMMAND_CONSOLE",
          "click": "ALL",
          "commands": ["give %player% diamond_sword 1"]
        },
        "action_2": {
          "type": "MESSAGE",
          "click": "ALL",
          "message": ["<blue>You have received the Example Sword!"]
        }
      }
    }
  }
}
```
## Display Options
These options will change how the item looks in the GUI
#### Item (required)
An item identifier (combination of `modid:itemid`). This can be any item, vanilla or modded. Unknown item stacks will default to `minecraft:air`.
> ```json
> "item": "minecraft:stone"
> ```
#### Slots
A list of slots that this item will be inserted into. This value should be between `0` and the (`size` * 9) - 1. EX: if `"size: 3"`, then between `0` and `26`. Defaults to an empty list if not provided.
> ```json
> "slots": [0, 1, 7, 8]
> ```
#### Amount
The amount of this item that should be displayed in each slot. Defaults to 1 if not provided.
> ```json
> "amount": 10
> ```
#### Name
The name to override the item with. Defaults to the item's normal name if not provided.
> ```json
> "name": "<red>Example Stone"
> ```
#### Lore
A list of lore to override the item with. Defaults to an empty list if not provided.
> ```json
> "lore": [
>   "<gray>Example Line 1",
>   "<gray>Example Line 2"
> ]
> ```
#### NBT
An NBT Compound that is set onto the item. This follows the same formatting as applying NBT to an item via `/give`. No additional NBT is applied if not provided.
> ```json
> "nbt": {
>   "Enchantments": [
>     {
>       "lvl": 3,
>       "id": "minecraft:unbreaking"
>     }
>   ],
>   "HideFlags": 1
> }
> ```
## Actions
A MAP of actions that are performed when interacting with an item in some way (clicking and dropping). Each entry needs its unique string identifier.
> ```json
> "actions": {
>   "action_1": {
>     "type": "COMMAND_CONSOLE",
>     "click": "ALL",
>     "commands": ["give %player% diamond_sword 1"]
>   },
>   "action_2": {
>     "type": "MESSAGE",
>     "click": "ALL",
>     "message": ["<blue>You have received the Example Sword!"]
>   }
> }
> ```
#### Type (required)
The type of action that this entry is. Must be in full capitalization. A list of types can be found in [Action Types](#action-types).
> ```json
> "type": "MESSAGE"
> ```
#### Click
The type of click that is required for this action to execute. Must be in full capitalization. A list of types can be found in [Click Types](#click-types). Defaults to ALL if not provided.
> ```json
> "click": "ALL"
> ```
#### Additional Options
Additional options are available depending on the type of action used. See [Action Types](#action-types) for each type's additional options.

### Action Types
| Identifier      | Description                  | Options                                                   |
|-----------------|------------------------------|-----------------------------------------------------------|
| MESSAGE         | Send a message to the player | <pre>"message": "\<message here\>"</pre><tr></tr>         |
| COMMAND_CONSOLE | Run a command as the console | <pre>"commands": [<br>  "\<command\>"<br>]</pre><tr></tr> |
| COMMAND_PLAYER  | Run a command as the player  | <pre>"commands": [<br>  "\<command\>"<br>]</pre><tr></tr> |
### Click Types
| Identifier        | Left Click | Shift Left Click | Right Click | Shift Right Click | Middle Click | Throw (Q) |
|-------------------|------------|------------------|-------------|-------------------|--------------|-----------|
| ANY               | &#x2611;   | &#x2611;         | &#x2611;    | &#x2611;          | &#x2611;     | &#x2611;  |
| LEFT_CLICK        | &#x2611;   | &#x2610;         | &#x2610;    | &#x2610;          | &#x2610;     | &#x2610;  |
| SHIFT_LEFT_CLICK  | &#x2610;   | &#x2611;         | &#x2610;    | &#x2610;          | &#x2610;     | &#x2610;  |
| ANY_LEFT_CLICK    | &#x2611;   | &#x2611;         | &#x2610;    | &#x2610;          | &#x2610;     | &#x2610;  |
| RIGHT_CLICK       | &#x2610;   | &#x2610;         | &#x2611;    | &#x2610;          | &#x2610;     | &#x2610;  |
| SHIFT_RIGHT_CLICK | &#x2610;   | &#x2610;         | &#x2610;    | &#x2611;          | &#x2610;     | &#x2610;  |
| ANY_RIGHT_CLICK   | &#x2610;   | &#x2610;         | &#x2611;    | &#x2611;          | &#x2610;     | &#x2610;  |
| ANY_CLICK         | &#x2611;   | &#x2611;         | &#x2611;    | &#x2611;          | &#x2610;     | &#x2610;  |
| ANY_MAIN_CLICK    | &#x2611;   | &#x2610;         | &#x2611;    | &#x2610;          | &#x2610;     | &#x2610;  |
| ANY_SHIFT_CLICK   | &#x2610;   | &#x2611;         | &#x2610;    | &#x2611;          | &#x2610;     | &#x2610;  |
| MIDDLE_CLICK      | &#x2610;   | &#x2610;         | &#x2610;    | &#x2610;          | &#x2611;     | &#x2610;  |
| THROW             | &#x2610;   | &#x2610;         | &#x2610;    | &#x2610;          | &#x2610;     | &#x2611;  |

#### 