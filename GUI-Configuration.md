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
The message displayed at the top of the GUI. Uses [MiniMessage formatting](https://docs.advntr.dev/minimessage/format.html)!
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
      "priority": 1,
      "view_requirements": {
        "requirement_1": {
          "type": "PERMISSION",
          "permission": "test.permission"
        }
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
The name to override the item with. Defaults to the item's normal name if not provided. Uses [MiniMessage formatting](https://docs.advntr.dev/minimessage/format.html)!
> ```json
> "name": "<red>Example Stone"
> ```
#### Lore
A list of lore to override the item with. Defaults to an empty list if not provided. Uses [MiniMessage formatting](https://docs.advntr.dev/minimessage/format.html)!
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
#### Priority
The priority of this item to the defined slots compared to other items. The closer to 0, the higher the priority. Useful in combination with [View Requirements](#view-requirements) to display different items using conditionals. Defaults to 0 if not provided.
> ```json
> "priority": 10
> ```
#### View Requirements
Define when an item is allowed to be displayed using conditionals. All listed requirements must be met in order for the item to be displayed. Useful in combination with [Priority](#priority) to display different items using conditionals. Optionally, [Actions](#actions) can be defined to execute when the requirements have failed or succeeded. See [Requirements](#requirements) for more information on requirements.
> ```json
> "view_requirements": {
>   "requirements": {
>     "click_requirement_1": {
>       "type": "PERMISSION",
>       "permission": "test.permission"
>     }
>   }
>   "deny_actions": {
>     "deny_action_1": {
>       "type": "MESSAGE",
>       "message": ["<red>You do not have permission!"]
>     }
>   },
>   "success_actions": {
>     "success_action_1": {
>       "type": "MESSAGE",
>       "message": ["<green>You do have permission!"]
>     }
>   }
> },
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
#### Click Requirements
Define when an action is allowed to execute using conditionals. All listed requirements must be met in order for the action to be ran. The Click Type must be correct before the requirement will be checked. Optionally, [Actions](#actions) can be defined to execute when the requirements have failed or succeeded. See [Requirements](#requirements) for more information on requirements.
> ```json
> "click_requirements": {
>   "requirements": {
>     "click_requirement_1": {
>       "type": "PERMISSION",
>       "permission": "test.permission"
>     },
>   },
>   "deny_actions": {
>     "deny_action_1": {
>       "type": "MESSAGE",
>       "message": ["<red>You do not have permission!"]
>     }
>   },
>   "success_actions": {
>     "success_action_1": {
>       "type": "MESSAGE",
>       "message": ["<green>You do have permission!"]
>     }
>   }
> },
> ```
#### Additional Options
Additional options are available depending on the type of action used. See [Action Types](#action-types) for each type's additional options.

### Action Types
| Identifier      | Description                         | Options                                                   |
|-----------------|-------------------------------------|-----------------------------------------------------------|
| MESSAGE         | Send a message to the player        | <pre>"message": [<br>  "\<message here\>"<br>]</pre><tr></tr>         |
| COMMAND_CONSOLE | Run a command as the console        | <pre>"commands": [<br>  "\<command\>"<br>]</pre><tr></tr> |
| COMMAND_PLAYER  | Run a command as the player         | <pre>"commands": [<br>  "\<command\>"<br>]</pre><tr></tr> |
| BROADCAST       | Broadcast a message to all players  | <pre>"message": [<br>  "\<message here\>"<br>]</pre><tr></tr>         |
| PLAYSOUND       | Play a sound to the player          | <pre>"sound": "\<sound identifier\>",<br>"volume": "\<float 0.0-1.0\>",<br>"pitch": "\<float 0.0-1.0\>"</pre><tr></tr> |
| OPEN_GUI        | Open a SkiesGUI for the player      | <pre>"id": "\<gui id\>"</pre><tr></tr> |
| CLOSE_GUI       | Close this SkiesGUI for the player  | None |
| GIVE_XP         | Give XP to the player               | <pre>"amount": "\<int\>",<br>"level": "\<true/false\>"</pre><tr></tr> |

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




## Requirements
Requirements are a list of checks that must succeed for a GUI to open, Item to display, or Action to activate, depending on where it's used. A MAP of requirements must be listed that are checked when activated. A list of deny and success actions can then be defined that will activate when any requirement has failed or all have succeeded, respectively. Each entry in the requirements section must have a unique string identifier. See [Requirement Types](#requirement-types) for the types and additonal options. 
> ```json
> "<type>_requirements": {
>   "requirements": {
>     "click_requirement_1": {
>       "type": "PERMISSION",
>       "permission": "test.permission"
>     },
>   },
>   "deny_actions": {
>     "deny_action_1": {
>       "type": "MESSAGE",
>       "message": ["<red>You do not have permission!"]
>     }
>   },
>   "success_actions": {
>     "success_action_1": {
>       "type": "MESSAGE",
>       "message": ["<green>You do have permission!"]
>     }
>   }
> },
> ```
### Requirement
#### Type (required)
The type of action that this entry is. Must be in full capitalization. A list of types can be found in [Action Types](#action-types).
> ```json
> "type": "MESSAGE"
> ```
#### Comparison
The type of comparison that this requirement should do. The usage changes depending on the requirement used. See [Comparison Types](#comparison-types) for more information. Defaults to == (equals) if not provided.
> ```json
> "comparison": "=="
> ```
#### Additional Options
Additional options are available depending on the type of action used. See [Action Types](#action-types) for each type's additional options.

### Deny Actions
A MAP of actions that are performed when any requirement has failed. Each entry needs its unique string identifier. See [Actions](#actions) for more information.
> ```json
> "deny_actions": {
>   "deny_action_1": {
>     "type": "MESSAGE",
>     "message": ["<red>You do not have permission!"]
>   }
> },
> ```
### Success Actions
A MAP of actions that are performed when all requirements has succeeded. Each entry needs its unique string identifier. See [Actions](#actions) for more information.
> ```json
> "success_actions": {
>   "success_action_1": {
>     "type": "MESSAGE",
>     "message": ["<green>You do have permission!"]
>   }
> },
> ```

### Requirement Types
| Identifier      | Description                          | Options                                                                                    |
|-----------------|--------------------------------------|--------------------------------------------------------------------------------------------|
| PERMISSION      | Check if the player has a permission | <pre>"permission": "\<permission.node\>"</pre><tr></tr>                                    |
| ITEM            | Check if the player has an item      | <pre>"item": "\<item identifier\>",<br>"amount": "\<amount\>",<br>"nbt": {}</pre><tr></tr> |

### Comparison Types
| Identifier | PERMISSION                  | ITEM                                    |
|------------|-----------------------------|-----------------------------------------|
| ==         | Has the Permission          | Has exactly `"amount"`                  |
| !=         | Doesn't have the Permission | Does not have exactly `"amount"`        |
| >          |                             | Has greater than `"amount"`             |
| <          |                             | Has less than `"amount"`                |
| >=         |                             | Has greater than or equal to `"amount"` |
| <=         |                             | Has less than or equal to `"amount"`    |