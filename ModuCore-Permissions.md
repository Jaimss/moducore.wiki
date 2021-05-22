Page Updated `0.6.4`.
## ModuCore Permissions
- Sections
  - [Admin](#admin-permission)
  - [Chat](#chat-permissions)
  - [Command](#command-permissions)

I try to update this page as frequently as possible, however I can't always get to it. If you use LuckPerms, all available ModuCore permissions will be up to date for your specific version of ModuCore via tab completions when using LuckPerms.

### Admin Permission
For all plugin permissions, you can give `moducore.admin`. *This is a dangerous permission to give!*

### Chat Permissions
Default colors refer to the `/chatcolor` command.
**Permission**                      | **Description**
---                                 | ---
`moducore.chat.*`                      | Gives all of the following chat permissions
`moducore.chat.defaultcolor`           | Let a user set a default chat color.
`moducore.chat.markdown.*`             | Access to all markdown syntax's in chat.
`moducore.chat.markdown.bold`          | Access to **bold**.
`moducore.chat.markdown.italic`        | Access to *italic*. 
`moducore.chat.markdown.strikethrough` | Access to ~strikethrough~.
`moducore.chat.markdown.underline`     | Access to underline.
`moducore.chat.markdown.obfuscated`    | Access to obfuscated.
`moducore.chat.markdown.color`         | Access to color.
`moducore.chat.markdown.hex`           | Access to hex.
`moducore.chat.markdown.gradient`      | Access to gradient.
`moducore.chat.markdown.rainbow`       | Access to rainbow.
`moducore.chat.markdown.actions`       | Access to use actions. This is a dangerous permission to grant, because it can be used to run commands for other players in chat.
`moducore.chat.color.*`         | Access to all default colors.
`moducore.chat.color.purple`    | Access to the default color purple.
`moducore.chat.color.magenta`   | Access to the default color magenta.
`moducore.chat.color.pink`      | Access to the default color pink.
`moducore.chat.color.cyan`      | Access to the default color cyan.
`moducore.chat.color.lightblue` | Access to the default color light blue.
`moducore.chat.color.blue`      | Access to the default color blue.
`moducore.chat.color.lime`      | Access to the default color lime.
`moducore.chat.color.green`     | Access to the default color green.
`moducore.chat.color.red`       | Access to the default color red.
`moducore.chat.color.orange`    | Access to the default color orange.
`moducore.chat.color.yellow`    | Access to the default color yellow.
`moducore.chat.color.brown`     | Access to the default color brown.
`moducore.chat.color.lightgray` | Access to the default color lightgray.
`moducore.chat.color.gray`      | Access to the default color gray.
`moducore.chat.color.black`     | Access to the default color black.
`moducore.chat.color.white`     | Access to the default color white.

### Command Permissions
Commands try to follow the format `moducore.command.name` and `moducore.command.name.others` to perform the command on a target player.
* `moducore.command.silent`
* `moducore.command.runwithsigns`
* `moducore.command.cooldown.bypass`
* `moducore.command.balance`
* `moducore.command.balance.others`
* `moducore.command.economy`
* `moducore.command.pay`
* `moducore.command.gamemode.survival`
* `moducore.command.gamemode.creative`
* `moducore.command.gamemode.adventure`
* `moducore.command.gamemode.spectator`
* `moducore.command.gamemode.survival.others`
* `moducore.command.gamemode.creative.others`
* `moducore.command.gamemode.adventure.others`
* `moducore.command.gamemode.spectator.others`
* `moducore.command.nickname`
* `moducore.command.nickname.others`
* `moducore.command.nickname.format.color`
* `moducore.command.unnick`
* `moducore.command.unnick.others`
* `moducore.command.socialspy`
* `moducore.command.privatemessage`
* `moducore.command.more`
* `moducore.command.near`
* `moducore.command.top`
* `moducore.command.repair`
* `moducore.command.repair.others`
* `moducore.command.repairall`
* `moducore.command.rapairall.others`
* `moducore.command.setspawn`
* `moducore.command.spawn`
* `moducore.command.spawn_others`
* `moducore.command.flyspeed`
* `moducore.command.flyspeed.others`
* `moducore.command.walkspeed`
* `moducore.command.walkspeed.others`
* `moducore.command.teleport`
* `moducore.command.teleport_player_to_player`
* `moducore.command.teleport_here`
* `moducore.command.teleport_pos`
* `moducore.command.random_teleport`
* `moducore.command.random_teleport.others`
* `moducore.command.teleportrequest.bypasscooldown`
* `moducore.command.teleportrequest.teleportrequest`
* `moducore.command.teleportrequest.teleportaccept`
* `moducore.command.teleportrequest.teleportdeny`
* `moducore.warp.<name>`
  * `<name>` is the name of the warp
* `moducore.warp.<name>.others`
  * `<name>` is the name of the warp
* `moducore.command.setwarp`
* `moducore.command.delwarp`
* `moducore.command.broadcast`
* `moducore.command.clear`
* `moducore.command.clear.others`
* `moducore.command.chatcolor`
* `moducore.command.craft`
* `moducore.command.dispose`
* `moducore.command.enderchest`
* `moducore.command.enderchest.others`
* `moducore.command.enderchest.others.modify`
* `moducore.command.feed`
* `moducore.command.feed.others`
* `moducore.command.fly`
* `moducore.command.fly.others`
* `moducore.command.give`
* `moducore.command.give.others`
* `moducore.command.hat`
* `moducore.command.heal`
* `moducore.command.heal.others`
* `moducore.command.invsee`
* `moducore.command.hologram`
* `moducore.command.sethome.<amount>`
  * `<amount>` is the amount of homes, up to 100.
* `moducore.command.homes`
* `moducore.command.homes.others`
* `moducore.command.home`
* `moducore.command.home.others`
* `moducore.command.delhome`
* `moducore.command.delhome.others`
* `moducore.command.rename`
* `moducore.command.rename.withformatsandcolor`
* `moducore.command.setlore`
* `moducore.command.setlore.withformatsandcolor`
* `moducore.command.createkit`
* `moducore.command.deletekit`
* `moducore.command.kit.<kitname>`
* `moducore.command.kit.others.<kitname>`
* `moducore.kit.bypasscooldown.<kitname>`
* `moducore.command.lockdown`
* `moducore.lockdown.join.<group>`
* `moducore.command.ping`
* `moducore.command.ping.others`
* `moducore.command.dump`
* `moducore.command.reload`
* `moducore.command.time`
* `moducore.command.weather`
* `moducore.command.ptime`
* `moducore.command.pweather`