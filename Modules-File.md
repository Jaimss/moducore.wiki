Page Updated `v0.0.1`
## `modules.yml` - Modules File
The modules is one of the best things about ModuCore. You can enable/disable each part of the plugin by setting the following to `true` or `false`.
- [`commands`](#commands)
- `chat`
  - [`chat.ping`](#chatping)
  - [`chat.format`](#chatformat)
- `join`
  - [`message`](#joinmessage)
- `quit`
  - [`message`](#quitmessage)
- [`placeholders`](#placeholders)
- [`sign_commands`](#sign_commands)

---

##### Commands Section
Set each to `true`/`false` to enable/disable the plugin from registering the command.
```yml
command:
  # Below are a list of modules for each command. If one is set to false, the command will not be registered.
  gamemode: true
  clear_inventory: true
  dispose: true
  feed: true
  fly: true
  give: true
  heal: true
  help: true
```

---

##### `chat.ping`
```yml
chat:
  ping: true
```
If this is true, a player will be able to be pinged (see the [activator](https://github.com/Jaimss/moducore/wiki/Configuration-File#chatpingactivator) and [format](https://github.com/Jaimss/jcore/wiki/Configuration-File#chatpingformat)).

##### `chat.format`
```yml
chat:
    format: true
```
Set this to false if you want to use another plugin to handle your chat. Some alternatives that I know of are `TruimphChat` and `DeluxeChat` if you are interested in a chat plugin with more features.

---

##### `join.message`
```yml
join:
   message: true
```
Set to false if you want another plugin to handle the join message.

---

##### `quit.message`
```yml
quit:
    message: true
```
Set to false if you want another plugin to handle the quit message.

---

##### `placeholders`
```yml
placeholders: true
```
Set to false if you don't want custom placeholders to work from the [`placeholders.yml`](https://github.com/Jaimss/moducore/wiki/Placeholders-File)

---

##### `sign_commands`
```yml
sign_commands: true
```
Set to false if you don't want sign commands to work from the [`sign_commands.yml`](https://github.com/Jaimss/moducore/wiki/Sign-Commands-File) file.

---

#### Default
```yml
command:
  # Below are a list of modules for each command. If one is set to false, the command will not be registered.
  gamemode: true
  clear_inventory: true
  dispose: true
  feed: true
  fly: true
  give: true
  heal: true
  help: true
chat:
  # Below is different chat functions. If set to false, they will not be active.
  # Chat format is whether or not markdown will be used and if the format from the lang file will be used.
  format: true
  # The chat ping is whether players names will change color and they will be pinged when the activator is sent in chat.
  ping: true
join:
  # Set to false if you want another plugin to handle the login message. You can customize the format in the lang file.
  message: true
quit:
  # Set to false if you want another plugin to handle the quit message. You can customize the format in the lang file.
  message: true
# Should the `placeholders.yml` file be created and be used to create custom placeholders.
placeholders: true
# Should sign commands from the `sign_commands.yml` file work.
sign_commands: true
```
