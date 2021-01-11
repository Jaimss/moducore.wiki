Page Updated `v0.0.1`.
## ModuCore Permissions
- Sections
  - [Admin](#admin-permission)
  - [Chat](#chat-permissions)
  - [Command](#command-permissions)

### Admin Permission
For all plugin permissions, you can give `moducore.admin`. *This is a dangerous permission to give!*

### Chat Permissions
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
- `moducore.command.*`: All Commands
  - `moducore.command.silent`: Run [silent commands](https://github.com/Jaimss/moducore/wiki/ModuCore-Commands#silent-commands) with the `-s` extension.
  - `moducore.command.runwithsigns`: Run commands using signs (see [`sign_commands.yml`][scm.yml])
  - `moducore.command.gamemode.*`: Access to all gamemode commands
    - [`moducore.command.gamemode.survival`][gms]
    - [`moducore.command.gamemode.survival.others`][gms]
    - [`moducore.command.gamemode.creative`][gmc]
    - [`moducore.command.gamemode.creative.others`][gmc]
    - [`moducore.command.gamemode.adventure`][gma]
    - [`moducore.command.gamemode.adventure.others`][gma]
    - [`moducore.command.gamemode.spectator`][gmsp]
    - [`moducore.command.gamemode.spectator.others`][gmsp]
  - `moducore.command.nickname.*` Run all nickname commands
    - [`moducore.command.nickname`][nickname]
    - [`moducore.command.nickname.others`][nickname]
  - `moducore.command.unnick.*` Run all nickname commands
    - [`moducore.command.unnick`][unnick]
    - [`moducore.command.unnick.others`][unnick]
  - `moducore.command.repair.*`: Run all repair commands
    - [`moducore.command.repair`][repair]: Repair your own hand
    - [`moducore.command.repair.others`][repair]: Repair another players hand.
  - `moducore.command.repairall.*`: Run all repairall commands
    - [`moducore.command.repairall`][repairall]: Repair your whole inventory.
    - [`moducore.command.repairall.others`][repairall]: Repair another players whole inventory.
  - [`moducore.command.speed.*`][speed]
    - [`moducore.command.flyspeed.*`][flyspeed]
      - [`moducore.command.flyspeed`][flyspeed]
      - [`moducore.command.flyspeed.others`][flyspeed]
    - [`moducore.command.walkspeed.*`][walkspeed]
      - [`moducore.command.walkspeed`][walkspeed]
      - [`moducore.command.walkspeed.others`][walkspeed]
  - [`moducore.command.clear.*`][clear]: Access to all clear commands
    - [`moducore.command.clear`][clear]: `/clear`
    - [`moducore.command.clear.others`][clear]: `/clear [target]`
  - [`moducore.command.dispose`][dispose]: `/dispose`
  - [`moducore.command.feed.*`][feed]: All feed commands
    - [`moducore.command.feed`][feed]: `/feed`
    - [`moducore.command.feed.others`][feed]: `/feed`
  - [`moducore.command.fly.*`][fly]: All fly commands
    - [`moducore.command.fly`][fly]: `/fly`
    - [`moducore.command.fly.others`][fly]: `/fly [target]`
  - [`moducore.command.give.*`][give]: All give commands
    - [`moducore.command.give`][give]: `/give`
    - [`moducore.command.give.others`][give]: `/give [target]`
  - [`moducore.command.heal.*`][heal]: All heal commands
    - [`moducore.command.heal`][heal]: `/heal`
    - [`moducore.command.heal.others`][heal]: `/heal [target]`
  - [`moducore.command.reload`][reload]: Reload all configs.

[scm.yml]: https://github.com/Jaimss/moducore/wiki/Sign-Commands-File/
[gms]: https://github.com/Jaimss/moducore/wiki/ModuCore-Commands#gms---gamemode-survival
[gmc]: https://github.com/Jaimss/moducore/wiki/ModuCore-Commands#gmc---gamemode-creative
[gma]: https://github.com/Jaimss/moducore/wiki/ModuCore-Commands#gma---gamemode-adventure
[gmsp]: https://github.com/Jaimss/moducore/wiki/ModuCore-Commands#gmsp---gamemode-spectator
[nickname]: https://github.com/Jaimss/moducore/wiki/ModuCore-Commands#nickname
[unnick]: https://github.com/Jaimss/moducore/wiki/ModuCore-Commands#unnick
[repair]: https://github.com/Jaimss/moducore/wiki/ModuCore-Commands#repair
[repairall]: https://github.com/Jaimss/moducore/wiki/ModuCore-Commands#repairall
[speed]: https://github.com/Jaimss/moducore/wiki/ModuCore-Commands#speed
[flyspeed]: https://github.com/Jaimss/moducore/wiki/ModuCore-Commands#flyspeed
[walkspeed]: https://github.com/Jaimss/moducore/wiki/ModuCore-Commands#walkspeed
[clear]: https://github.com/Jaimss/moducore/wiki/ModuCore-Commands#clear
[dispose]: https://github.com/Jaimss/moducore/wiki/ModuCore-Commands#dispose
[feed]: https://github.com/Jaimss/moducore/wiki/ModuCore-Commands#feed
[fly]: https://github.com/Jaimss/moducore/wiki/ModuCore-Commands#fly
[give]: https://github.com/Jaimss/moducore/wiki/ModuCore-Commands#give
[heal]: https://github.com/Jaimss/moducore/wiki/ModuCore-Commands#heal
[reload]: https://github.com/Jaimss/moducore/wiki/ModuCore-Commands#moducorereload
