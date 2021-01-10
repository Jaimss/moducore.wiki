Page Updated `v1.0.3`.
## JCore Permissions
- Sections
  - [Admin](#admin-permission)
  - [Chat](#chat-permissions)
  - [Command](#command-permissions)

### Admin Permission
For all plugin permissions, you can give `jcore.admin`. *This is a dangerous permission to give!*

### Chat Permissions
**Permission**                      | **Description**
---                                 | ---
`jcore.chat.*`                      | Gives all of the following chat permissions
`jcore.chat.defaultcolor`           | Let a user set a default chat color.
`jcore.chat.markdown.*`             | Access to all markdown syntax's in chat.
`jcore.chat.markdown.bold`          | Access to **bold**.
`jcore.chat.markdown.italic`        | Access to *italic*. 
`jcore.chat.markdown.strikethrough` | Access to ~strikethrough~.
`jcore.chat.markdown.underline`     | Access to underline.
`jcore.chat.markdown.obfuscated`    | Access to obfuscated.
`jcore.chat.markdown.color`         | Access to color.
`jcore.chat.markdown.hex`           | Access to hex.
`jcore.chat.markdown.gradient`      | Access to gradient.
`jcore.chat.markdown.rainbow`       | Access to rainbow.
`jcore.chat.markdown.actions`       | Access to use actions. This is a dangerous permission to grant, because it can be used to run commands for other players in chat.
`jcore.chat.color.*`         | Access to all default colors.
`jcore.chat.color.purple`    | Access to the default color purple.
`jcore.chat.color.magenta`   | Access to the default color magenta.
`jcore.chat.color.pink`      | Access to the default color pink.
`jcore.chat.color.cyan`      | Access to the default color cyan.
`jcore.chat.color.lightblue` | Access to the default color light blue.
`jcore.chat.color.blue`      | Access to the default color blue.
`jcore.chat.color.lime`      | Access to the default color lime.
`jcore.chat.color.green`     | Access to the default color green.
`jcore.chat.color.red`       | Access to the default color red.
`jcore.chat.color.orange`    | Access to the default color orange.
`jcore.chat.color.yellow`    | Access to the default color yellow.
`jcore.chat.color.brown`     | Access to the default color brown.
`jcore.chat.color.lightgray` | Access to the default color lightgray.
`jcore.chat.color.gray`      | Access to the default color gray.
`jcore.chat.color.black`     | Access to the default color black.
`jcore.chat.color.white`     | Access to the default color white.

### Command Permissions
Commands try to follow the format `jcore.command.name` and `jcore.command.name.others` to perform the command on a target player.
- `jcore.command.*`: All Commands
  - `jcore.command.silent`: Run [silent commands](https://github.com/Jaimss/jcore/wiki/JCore-Commands#silent-commands) with the `-s` extension.
  - `jcore.command.runwithsigns`: Run commands using signs (see [`sign_commands.yml`][scm.yml])
  - `jcore.command.gamemode.*`: Access to all gamemode commands
    - [`jcore.command.gamemode.survival`][gms]
    - [`jcore.command.gamemode.survival.others`][gms]
    - [`jcore.command.gamemode.creative`][gmc]
    - [`jcore.command.gamemode.creative.others`][gmc]
    - [`jcore.command.gamemode.adventure`][gma]
    - [`jcore.command.gamemode.adventure.others`][gma]
    - [`jcore.command.gamemode.spectator`][gmsp]
    - [`jcore.command.gamemode.spectator.others`][gmsp]
  - `jcore.command.nickname.*` Run all nickname commands
    - [`jcore.command.nickname`][nickname]
    - [`jcore.command.nickname.others`][nickname]
  - `jcore.command.unnick.*` Run all nickname commands
    - [`jcore.command.unnick`][unnick]
    - [`jcore.command.unnick.others`][unnick]
  - `jcore.command.repair.*`: Run all repair commands
    - [`jcore.command.repair`][repair]: Repair your own hand
    - [`jcore.command.repair.others`][repair]: Repair another players hand.
  - `jcore.command.repairall.*`: Run all repairall commands
    - [`jcore.command.repairall`][repairall]: Repair your whole inventory.
    - [`jcore.command.repairall.others`][repairall]: Repair another players whole inventory.
  - [`jcore.command.speed.*`][speed]
    - [`jcore.command.flyspeed.*`][flyspeed]
      - [`jcore.command.flyspeed`][flyspeed]
      - [`jcore.command.flyspeed.others`][flyspeed]
    - [`jcore.command.walkspeed.*`][walkspeed]
      - [`jcore.command.walkspeed`][walkspeed]
      - [`jcore.command.walkspeed.others`][walkspeed]
  - [`jcore.command.clear.*`][clear]: Access to all clear commands
    - [`jcore.command.clear`][clear]: `/clear`
    - [`jcore.command.clear.others`][clear]: `/clear [target]`
  - [`jcore.command.dispose`][dispose]: `/dispose`
  - [`jcore.command.feed.*`][feed]: All feed commands
    - [`jcore.command.feed`][feed]: `/feed`
    - [`jcore.command.feed.others`][feed]: `/feed`
  - [`jcore.command.fly.*`][fly]: All fly commands
    - [`jcore.command.fly`][fly]: `/fly`
    - [`jcore.command.fly.others`][fly]: `/fly [target]`
  - [`jcore.command.give.*`][give]: All give commands
    - [`jcore.command.give`][give]: `/give`
    - [`jcore.command.give.others`][give]: `/give [target]`
  - [`jcore.command.heal.*`][heal]: All heal commands
    - [`jcore.command.heal`][heal]: `/heal`
    - [`jcore.command.heal.others`][heal]: `/heal [target]`
  - [`jcore.command.reload`][reload]: Reload all configs.

[scm.yml]: https://github.com/Jaimss/jcore/wiki/Sign-Commands-File/
[gms]: https://github.com/Jaimss/jcore/wiki/JCore-Commands#gms---gamemode-survival
[gmc]: https://github.com/Jaimss/jcore/wiki/JCore-Commands#gmc---gamemode-creative
[gma]: https://github.com/Jaimss/jcore/wiki/JCore-Commands#gma---gamemode-adventure
[gmsp]: https://github.com/Jaimss/jcore/wiki/JCore-Commands#gmsp---gamemode-spectator
[nickname]: https://github.com/Jaimss/jcore/wiki/JCore-Commands#nickname
[unnick]: https://github.com/Jaimss/jcore/wiki/JCore-Commands#unnick
[repair]: https://github.com/Jaimss/jcore/wiki/JCore-Commands#repair
[repairall]: https://github.com/Jaimss/jcore/wiki/JCore-Commands#repairall
[speed]: https://github.com/Jaimss/jcore/wiki/JCore-Commands#speed
[flyspeed]: https://github.com/Jaimss/jcore/wiki/JCore-Commands#flyspeed
[walkspeed]: https://github.com/Jaimss/jcore/wiki/JCore-Commands#walkspeed
[clear]: https://github.com/Jaimss/jcore/wiki/JCore-Commands#clear
[dispose]: https://github.com/Jaimss/jcore/wiki/JCore-Commands#dispose
[feed]: https://github.com/Jaimss/jcore/wiki/JCore-Commands#feed
[fly]: https://github.com/Jaimss/jcore/wiki/JCore-Commands#fly
[give]: https://github.com/Jaimss/jcore/wiki/JCore-Commands#give
[heal]: https://github.com/Jaimss/jcore/wiki/JCore-Commands#heal
[reload]: https://github.com/Jaimss/jcore/wiki/JCore-Commands#jcorereload