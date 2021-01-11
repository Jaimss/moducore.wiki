Page Updated `v0.0.1`
## `lang_en-US.yml` - Language File
The Lang File default (as of the version above) is shown below. You can use the [config](https://github.com/Jaimss/moducore/wiki/Configuration-File#lang_file) to change the language.

## Different Language Support
The default is `en-US`, however you can set the [`lang_file`](https://github.com/Jaimss/moducore/wiki/Configuration-File#lang_file) and it will create a new file when you restart the server and you can edit that file to be whatever you want.

#### Default
```yml
# {color_name} will be replaced in all strings with the value of the color specified below.
colors:
  gray: "&8"
  green: "&a"
  red: "&c"
  neutral: "&e"
  accent: "&3"
  name: "&6"
# {prefix_name} will be replaced in all strings with the value of the color specified below
prefix:
  good: "{color_gray}({color_green}!{color_gray}){color_green}"
  bad: "{color_gray}({color_red}!{color_gray}){color_red}"
  neutral: "{color_gray}({color_neutral}!{color_gray}){color_neutral}"
  info: "{color_gray}&l»{color_accent}"
# {permission} will be replaced with the permission node the player needs.
no_permission: "{prefix_bad} You do not have permission! &7({permission})"
no_console_command: "{prefix_bad} This command is not intended for console use. Please run as a player."
invalid_number: "{prefix_bad} Invalid number! Using default if one exists."
target_not_found: "{prefix_bad} No player found matching {color_name}{target}."
chat_format: "{color_name}%moducore_displayname% &8&l»&f "
join_message: "{prefix_good} {color_name}%moducore_displayname% {color_green}has logged in!"
quit_message: "{prefix_bad} {color_name}%moducore_displayname% {color_red}has logged out!"
gamemode:
  changed: "{prefix_good} Your gamemode has been changed to {color_accent}{new}."
  changed_target: "{prefix_good} You changed {color_name}%moducore_displayname%'s {color_green}gamemode from {color_accent}{old} {color_green}to {color_accent}{new}."
repair:
  success: "{prefix_good} Your item has been repaired."
  success_target: "{prefix_good} You have successfully repaired {color_name}%moducore_displayname%'s {color_green}hand."
repair_all:
  success: "{prefix_good} All of your items have been repaired!"
  success_target: "{prefix_good} You repaired all of {color_name}%moducore_displayname%'s {color_green}items."
speed:
  fly_success: "{prefix_good} Your fly speed has been set to {color_accent}{amount}."
  fly_success_target: "{prefix_good} You set {color_name}%moducore_displayname%'s {color_green}fly speed to {color_accent}{amount}."
  walk_success: "{prefix_good} Your walk speed has been set to {color_accent}{amount}."
  walk_success_target: "{prefix_good} You set {color_name}%moducore_displayname%'s {color_green}walk speed to {color_accent}{amount}."
clear:
  success: "{prefix_good} Your inventory has been cleared."
  success_target: "{prefix_good} You have cleared {color_name}%moducore_displayname%'s {color_green}inventory."
feed:
  success: "{prefix_good} You have been fed."
  success_target: "{prefix_good} You have fed {color_name}%moducore_displayname%."
flight:
  enabled: "{prefix_good} Your flight has been {color_accent}enabled!"
  enabled_target: "{prefix_good} You have {color_accent}enabled {color_name}%moducore_displayname%'s {color_green}flight!"
  disabled: "{prefix_good} Your flight has been {color_accent}disabled."
  disabled_target: "{prefix_good} You have {color_accent}disabled {color_name}%moducore_displayname%'s {color_green}flight."
give:
  material_not_found: "{prefix_bad} No material found matching {color_accent}{material}."
  success: "{prefix_good} You have been given {color_accent}x{amount} {material}."
  success_target: "{prefix_good} You have given {color_name}%moducore_displayname% {color_accent}x{amount} {material}."
heal:
  success: "{prefix_good} You have been healed!"
  success_target: "{prefix_good} You have healed {color_name}%moducore_displayname%."
help:
  header: "{color_accent}&lModuCore - Help Menu {color_gray}(Filter: {filter})"
  not_found: "{prefix_bad} No command found matching {color_accent}{name}. {red}Try {color_accent}/help {red} for a list of commands!"
  command_usage: "{prefix_neutral} {usage}"
  command_description: "{prefix_info} {description}"
nickname:
  # A nickname is invalid if it doesn't match the regex set in the config, or it is used by another player.
  invalid: "{prefix_bad} Invalid nickname! Please try again."
  success: "{prefix_good} Your nickname has been set!"
  success_target: "{prefix_good} Successfully set {color_name}%moducore_displayname%'s {color_green}nickname!"
unnick:
  success: "{prefix_good} Your nickname was removed."
  success_target: "{prefix_good} Sucessfully removed {color_name}%moducore_displayname%'s {color_green}nickname!"
reload:
  success: "{prefix_good} Successfully reloaded ModuCore! All changes have taken effect."
```
