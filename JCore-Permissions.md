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
