Page Updated `7f40af8`

## Kits File
The kits are stored in the `kits.yml` file. The only thing you should edit is the `cooldown`, `player_commands` and `console_commands`. Leave the `items` alone. They are serialized ItemStacks, and you may mess up the kit if you try to manually edit them. To edit the items, claim the kit, delete it and then create it again with the modified items.

## Command Formats
- `{player}` will be replaced in both player and console commands.
- Console commands do not require a beginning `/`