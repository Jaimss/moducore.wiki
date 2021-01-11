Page Updated `v0.0.1`
## `config.yml` - Configuration File
- [Default Configuration as of version this page was updated](#default)
- `chatping`
  - [`activator`](#chatpingactivator)
  - [`format`](#chatpingformat)
- [`lang_file`](#lang_file)
- [`alert_target`](#alert_target)
- `dispose`
  - [`title`](#disposetitle)
  - [`size`](#disposesize)

---

##### `chatping.activator`
```yml
chatping:
  activator: "@%moducore_displayname%"
```
This is what will "activate" the players name to change color in chat.
##### `chatping.format`
```yml
chatping:
  format: "{color_name}@%moducore_displayname%"
```
This is what the format will be once activated. This is what will be replaced into the chat message.

---

##### `lang_file`
```yml
lang_file: "en-US"
```
The language file that will be read. Only updates every restart. This allows you to get language files from the plugin and swap them out as you feel is necessary.

---

##### `alert_target`
```yml
alert_target: true
```
Should target players be alerted when a command is ran on them. True for yes, false for no.

---

##### `dispose.title`
```yml
dispose:
  title: "{color_green}Dispose Items"
```
The title of the `/dispose` menu.

##### `dispose.size`
```yml
dispose:
  size: 4
```
The amount of rows of the `/dispose` menu.

---

#### Default:
```yml
chatping:
  # What activated the 'chat ping'. Defaults to @PlayerName
  activator: "@%moducore_displayname%"
  # What the format will be after the activation. Defaults to {color_name}@PlayerName
  format: "{color_name}@%moducore_displayname%"
# What lang file you want to use. Currently the default is set at en_US and that is what will be generated, no matter what you put here,
# however, if you would like the ability to switch between different lang files you can make some new ones here and choose which one to use
# If you would like to create a lang file, you can submit one to github. Please create an issue at https://github.com/Jaimss/moducore/issues 
# So we can discuss.
# NOTE: This will not be reset with a /moducorereload. You will need to restart the server for this to take effect.
lang_file: "en-US"
# Should the target of commands be alerted about what happened.
# For example, if an admin heals a player, should they be notified that they were healed.
# If you want them notified, leave this as true. if you don't want them notified, set it to false.
alert_target: true
dispose:
  # The title of the /dispose command inventory
  title: "{color_green}Dispose Items"
  # The size of the /dispose command inventory (in rows) (must be 1-6)
  size: 4
```