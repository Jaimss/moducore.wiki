Page Updated `7f40af8`
## ModuCore Commands
See the [permissions page](https://github.com/Jaimss/moducore/wiki/ModuCore-Permissions) for more detailed permissions, but commands generally follow the format `moducore.command.name` or `moducore.command.name.others` to perform the command on other players.

### Silent Commands
You can add `-s` to any commands usage in order to send the messages silently. This requires the silent permission.

### Usage
For the "usages" below, `[arg]` means it is optional `<arg>` means required.

### Bypass Cooldown
You can add `-bc` or `--bypass-cooldown` to any command that has some sort of cooldown and it will bypass it. This requires the bypass cooldown permission.

### `mc` Prefix
All Commands can be prefixed by `mc` if needed. For example `/fly` and `/mcfly` will work.

- Economy
  - [balance](#balance)
  - [eco](#eco)
  - [pay](#pay)
- [Holograms](#holograms)
- Home
  - [delhome](#delhome)
  - [home](#home)
  - [homes](#homes)
  - [sethome](#sethome)
- Item Commands
  - [rename](#rename)
  - [setlore](#setlore)
- Kits
  - [kit](#kit)
  - [createkit](#createkit)
  - [deletekit](#deletekit)
- Lockdown
  - [lockdown](#lockdown)
- Gamemode
  - [gma](#gma---gamemode-adventure)
  - [gmc](#gmc---gamemode-creative)
  - [gms](#gms---gamemode-survival)
  - [gmsp](#gmsp---gamemode-spectator)
- Nickname
  - [nickname](#nickname)
  - [unnick](#unnick)
- Repair
  - [repair](#repair)
  - [repairall](#repairall)
- Spawn
  - [spawn](#spawn)
  - [setspawn](#setspawn)
- Speed
  - [flyspeed](#flyspeed)
  - [speed](#speed)
  - [walkspeed](#walkspeed)
- Teleport
  - [randomteleport](#randomteleport)
  - [teleport](#teleport)
  - [teleporthere](#teleporthere)
  - [teleportplayertoplayer](#teleportplayertoplayer)
  - [teleportposition](#teleportposition)
  - [tpa](#tpa)
  - [tpaccept](#tpaccept)
  - [tpdeny](#tpdeny)
  - [tpcancel](#tpcancel)
- Warp
  - [deletewarp](#delwarp)
  - [setwarp](#setwarp)
  - [warp](#warp)
- [broadcast](#broadcast)
- [clear](#clear)
- [dispose](#dispose)
- [feed](#feed)
- [fly](#fly)
- [give](#give)
- [heal](#heal)
- [help](#help)
- [moducoredump](#moducoredump)
- [ping](#ping)
- [sudo](#sudo)
- [tps](#tps)
- [time](#time)
- [weather](#weather)
- [ptime](#ptime)
- [pweather](#pweather)
- [moducorereload](#moducorereload)

---

##### `balance`
- Aliases
  - money
  - bal
- Usage: `/balance [target]`
- Description: Check your balance or a target players.

##### `eco`
- Aliases
  - economy
- Usage: `/eco <set|give|take> <amount> <target>`
- Description: Manage the money for other players.

##### `pay`
- Aliases
  - None
- Usage: `/pay <target> <amount>`
- Description: Pay a player an amount of money.

---

##### `gma` - Gamemode Adventure
- Aliases
  - `gamemodeadventure`
- Usage: `/gma [target]`
- Description: Set yourself or a target player to adventure.

##### `gmc` - Gamemode Creative
- Aliases
  - `gamemodecreative`
- Usage: `/gmc [target]`
- Description: Set yourself or a target player to creative.

##### `gms` - Gamemode Survival
- Aliases
  - `gamemodesurvival`
- Usage: `/gms [target]`
- Description: Set yourself or a target player to survival.

##### `gmsp` - Gamemode Spectator
- Aliases
  - `gamemodespectator`
- Usage: `/gmsp [target]`
- Description: Set yourself or a target player to spectator.

---

##### Holograms
For the commands below, note that all line/page numbers are 0 indexed, meaning the counting starts from 0. In situations where the argument is `[lines]`, you can provide multiple by using `\n`. All changes to lines are applied to the page you can see.
- `/holo create <name> [lines]`
- `/holo delete <name>`
- `/holo addline <name> <line>`
- `/holo setline <name> <line number> <content>`
- `/holo insertline <name> <line number> <content>`
- `/holo deleteline <name> <line number>`
- `/holo addpage <name> [lines]`
- `/holo setpage <name> <page number> [lines]`
- `/holo insertpage <name> <page number> [lines]`
- `/holo deletepage <name> <page number> [lines]`
- `/holo nextpage <name> [target]`
- `/holo previouspage <name> [target]`

---

##### `delhome`
- Aliases
  - None
- Usage: `/delhome <name> [target]
- Description: Delete your home or another players.

##### `home`
- Aliases
  - None
- Usage: `/home [name] [target]`
- Description: Teleport to a home or another players home. If you choose another player, the name argument is required.

##### `homes`
- Aliases
  - None
- Usage: `/homes [target]`
- Description: Check your homes or another players.

##### `sethome`
- Aliases
  - None
- Usage: `/sethome [name]`
- Description: Set a home with a specific name.

---

##### `rename`
- Aliases
  - None
- Usage: `/rename <name>`
- Description: Rename an item.

##### `setlore`
- Aliases
  - None
- Usage: `/setlore <lore (new lines separated by \n)>`
- Description: Set the lore of an item.

---

##### `kit`
- Aliases
  - None
- Usage: `/kit <name>`
- Description: Claim a kit

##### `createkit`
- Aliases
  - None
- Usage: `/createkit <name> <cooldown in seconds>`
- Description: Create a Kit consisting of the items in your inventory.

##### `deletekit`
- Aliases
  - None
- Usage: `/deletekit <name>`
- Description: Delete a kit

---

##### `lockdown`
- Aliases
  - None
- Usage: `/lockdown <group|none>`
- Description: Lock the server down to a specific group. `moducore.lockdown.join.<group>` is required to join when a server is locked down. You can use "none" to turn off the lockdown.

---

##### `nickname`
- Aliases
  - nick
- Usage: `/nick <name> [target]`
- Description: Set a nickname for yourself or another player.

##### `unnick`
- Aliases
  - None
- Usage: `/unnick [target]`
- Description: Remove your nickname or another players.

---

##### `repair`
- Aliases
  - None
- Usage: `/repair [target]`
- Description: Repair the item in your hand or a target players.

##### `repairall`
- Aliases
  - None
- Usage: `/repairall [target]`
- Description: Repair all the items in your inventory or a target players.

---

##### `spawn`
- Aliases
  - None
- Usage: `/spawn [target]`
- Description: Send yourself to spawn or another player.

##### `setspawn`
- Aliases
  - None
- Usage: `/setspawn`
- Description: Set spawn to your current location.

---

##### `flyspeed`
- Aliases
  - None
- Usage: `/flyspeed <speed> [target]`
- Description: Set your flight speed or another players. Amount is 1-10.

##### `speed`
- Aliases
  - None
- Usage: `/speed <speed> [target]`
- Description: Set your speed. Will change fly if you are flying, walk if you are walking.

##### `walkspeed`
- Aliases
  - None
- Usage: `/walkspeed <speed> [target]`
- Description: Set your walk speed or another players. Amount is 1-10.

---

##### `randomteleport`
- Aliases
  - rtp
- Usage: `/randomteleport [target]`
- Description: Teleport yourself or a target randomly.

##### `teleport`
- Aliases
  - tp
- Usage: `/teleport <target>`
- Description: Teleport to a target player

##### `teleporthere`
- Aliases
  - tphere
- Usage: `/teleporthere <target>`
- Description: Teleport someone to you.

##### `teleportplayertoplayer`
- Aliases
  - tp2p
- Usage: `/teleportplayer2player <player> <target>`
- Description: Teleport player to the target.

##### `teleportposition`
- Aliases
  - tppos
- Usage: `/teleportposition <x> <y> <z> [world]`
- Description: Teleport to a position in a world.

##### `tpa`
- Aliases
  - tpr
  - teleportrequest
- Usage: `/tpa <target>`
- Description: Request to teleport to a player.

##### `tpaccept`
- Aliases: None
- Usage: `/tpaccept`
- Description: Accept a teleport request.

##### `tpdeny`
- Aliases: None
- Usage: `/tpdeny`
- Description: Deny a teleport request.

##### `tpcancel`
- Aliases: None
- Usage: `/tpcancel`
- Description: Cancel an outgoing teleport request

---

##### `delwarp`
- Aliases
  - deletewarp
- Usage: `/delwarp <name>`
- Description: Delete a warp

##### `setwarp`
- Aliases
  - None
- Usage: `/setwarp <name>`
- Description: Set a warp

##### `warp`
- Aliases
  - None
- Usage: `/warp <name> [target]`
- Description: Warp yourself or another player to a warp.

---

##### `broadcast`
- Aliases
  - None
- Usage: `/broadcast <message>`
- Description: Broadcast a message. Supports markdown and hex.

---

##### `clear`
- Aliases
  - `clearinventory`
  - `ci`
- Usage: `/clear [target]`
- Description: Clear yourself or a target player's inventory.

---

##### `dispose`
- Aliases
  - `trash`
  - `disposal`
- Usage: `/dispose`
- Description: Throw items away into a dispose inventory.

---

##### `feed`
- Aliases
  - None
- Usage: `/feed [target]`
- Description: Feed yourself or a target player.

---

##### `fly`
- Aliases
  - None
- Usage: `/fly [target]`
- Description: Enable/disable fly for yourself/another player.

---

##### `give`
- Aliases
  - `giveitem`
  - `i`
- Usage: `/give <item> [amount] [target]`
- Description: Give yourself or a target player x amount of an item.

---

##### `heal`
- Aliases
  - None
- Usage: `/heal [target]`
- Description: Heal yourself or a target player.

---

##### `help`
- Aliases
  - None
- Usage: `/help [filter]`
- Description: Show a help menu.

---

##### `moducoredump`
- Aliases
  - None
- Usage: `/moducoredump [--no-player-data] [--with-comments]`
- Description: Dump information about the server to a pastebin. You may be asked to do this if you ask for help. The two flags above can be used to hide player data & add the comments to the files.

---

##### `ping`
- Aliases
  - None
- Usage: `/ping [target]`
- Description: Check your ping or another players.

---

##### `moducorereload`
- Aliases
  - None
- Usage: `/moducorereload`
- Description: Reload ModuCore.

---

##### `sudo`
- Aliases
  - None
- Usage: `/sudo <target> <command>`
- Description: Make a player run a command

---

##### `tps`
- Aliases
  - None
- Usage: `/tps`
- Description: Check the servers TPS 

---

##### `time`
- Aliases
  - None
- Usage: `/time <morning|day|afternoon|sunset|night|midnight|<number>>`
- Description: Set the server time. Provide a preset or a number.

---

##### `weather`
- Aliases
  - None
- Usage: `/weather <day|sun|storm|rain>`
- Description: Set the weather.

---

##### `ptime`
- Aliases
  - None
- Usage: `/ptime <reset|morning|day|afternoon|sunset|night|midnight|<number>>`
- Description: Set your personal time. Provide a preset or a number.

---

##### `pweather`
- Aliases
  - None
- Usage: `/weather <reset|day|sun|storm|rain>`
- Description: Set your personal weather.