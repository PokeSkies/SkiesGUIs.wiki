This guide explains creating and editing GUIs

# GUI:
These options define the GUI used and what settings are applied to it
```json
{
  "title": "<dark_gray>Example GUI",
  "size": 3,
  "items": {}
}
```

### Title (required)
### Size (required)
### Items (required)
# Items
Items define what the GUI contains and how they behave when interacting with them. The `items` section is a MAP node, meaning each entry needs its unique string identifier.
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
### Display
These options will change how the item looks in the GUI
#### Item (required)
#### Slots (defaulted to none)
#### Count (defaults to 1)
#### Name (defaults to Item name)
#### Lore (defaults to Item lore)
#### NBT (defaults to Item NBT)
### Actions
Actions are performed when interacting with item in some way (clicking and dropping). 