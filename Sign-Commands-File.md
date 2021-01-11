Page Updated `v0.0.1`
## `sign_commands.yml` - Sign Commands File
You can use the sign commands file to create custom sign commands. See the default below for information.

#### How to use:
Commands under `player_commands` will be ran by the player who clicked. Commands under `console_commands` will be ran by the console.

```yml
player_commands:
    entry: "command"
```
For the example above, you would label a sign with the first line being `[Entry]` to run the `command`. Entries ***are*** case insensitive.

#### Default
```yml
# In the following section, you will be able to specify commands that should be run when signs are clicked.
# If the first line of the sign is [path], /command will be run. See the format below
# sign_commands:
#    path: "command"
# These are commands that will be run by the player, and will be permission checked appropriately for the command.
player_commands:
  Dispose: "dispose"
# These are commands which will be ran by the console. PlaceholderAPI placeholders work for getting the name of the player who clicked the sign.
# Players will get the effects of the sign as long as the have permission to run sign commands.
console_commands:
  Heal: "heal %moducore_displayname%"
```
