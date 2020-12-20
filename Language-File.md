Page Updated `v1.0.1-SNAPSHOT`
## `lang.yml` - Language File
The Lang File default (as of the version above) is shown below. You can use the [config](https://github.com/Jaimss/jcore/wiki/Configuration-File#lang_file) to change the language.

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
no_permission: "{prefix_bad} You do not have permission!"
no_console_command: "{prefix_bad} This command is not intended for console use. Please run as a player."
invalid_number: "{prefix_bad} Invalid number! Using default if one exists."
target_not_found: "{prefix_bad} No player found matching {color_name}%jcore_displayname%."
chat_format: "{color_name}%jcore_displayname% &8&l»&f "
join_message: "{prefix_good} {color_name}%jcore_displayname% {color_green}has logged in!"
quit_message: "{prefix_bad} {color_name}%jcore_displayname% {color_red}has logged out!"
gamemode:
  changed: "{prefix_good} Your gamemode has been changed to {color_accent}{new}."
  changed_target: "{prefix_good} You changed {color_name}%jcore_displayname%'s {color_green}gamemode from {color_accent}{old} {green}to {color_accent}{new}."
clear:
  success: "{prefix_good} Your inventory has been cleared."
  success_target: "{prefix_good} You have cleared {color_name}%jcore_displayname%'s {color_green}inventory."
feed:
  success: "{prefix_good} You have been fed."
  success_target: "{prefix_good} You have fed {color_name}%jcore_displayname%."
flight:
  enabled: "{prefix_good} Your flight has been {color_accent}enabled!"
  enabled_target: "{prefix_good} You have {color_accent}enabled {color_name}%jcore_displayname%'s {color_green}flight!"
  disabled: "{prefix_good} Your flight has been {color_accent}disabled."
  disabled_target: "{prefix_good} You have {color_accent}disabled {color_name}%jcore_displayname%'s {color_green}flight."
give:
  material_not_found: "{prefix_bad} No material found matching {color_accent}{material}."
  success: "{prefix_good} You have been given {color_accent}x{amount} {material}."
  success_target: "{prefix_good} You have given {color_name}%jcore_displayname% {color_accent}x{amount} {material}."
heal:
  success: "{prefix_good} You have been healed!"
  success_target: "{prefix_good} You have healed {color_name}%jcore_displayname%."
help:
  header: "{accent}&lJCore - Help Menu {color_gray}(Filter: {filter})"
  not_found: "{prefix_bad} No command found matching {color_accent}{name}. {red}Try {color_accent}/help {red} for a list of commands!"
  command_usage: "{prefix_neutral} {usage}"
  command_description: "{prefix_info} {description}"
reload:
  success: "{prefix_good} Successfully reloaded JCore! All changes have taken effect."
```