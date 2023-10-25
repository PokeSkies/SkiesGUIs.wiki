The guide explains configuring the main `config.json` file for SkiesGUIs
> ```json
> {
>   "debug": false,
>   "economy": "IMPACTOR"
> }
> ```
# Config Options
### Debug
Toggles the debugging status to make finding mistakes easier. Actual errors with GUIs will still be displayed even if false. This is not recommended to leave enabled as it will display a lot of information. Can also be toggled using the command `/guis debug`.
>```json
> "debug": false
>```
### Economy
Controls the economy integration used for SkiesGUIs. Economy integrations are used for Currency requirements and actions. The mod will still load even if an integration is not found, but Currency requirements and actions will not function.
>```json
> "economy": "IMPACTOR"
>```
#### Economy Types
The following are the different types of Economy Integrations supported.
| Identifier | Mod                                           |
|------------|-----------------------------------------------|
| IMPACTOR   | [Impactor](https://modrinth.com/mod/impactor) |
| PEBBLES    | Pebbles Economy                               |