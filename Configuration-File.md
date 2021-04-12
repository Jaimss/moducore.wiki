Page Updated `7f40af8`
## `config.yml` - Configuration File
```yml
chatping:
  # What activates the 'chat ping'. Defaults to @PlayerName
  activator: "@%moducore_displayname%"
  # What the format will be after the activation. Defaults to {color_name}@PlayerName
  format: "{color_name}@%moducore_displayname%"
home:
  # The name of the default home. This is the name if no home name is provided to the command.
  default_name: "default"
  # The time in seconds that a player has to type `undo`, cancelling the sethome they just did.
  undo_timeout: 10
# What lang file you want to use. Currently the default is set at en_US and that is what will be generated, no matter what you put here,
# however, if you would like the ability to switch between different lang files you can make some new ones here and choose which one to use
# If you would like to create a lang file, you can submit one to github. Please create an issue at https://github.com/Jaimss/moducore/issues 
# So we can discuss.
# NOTE: This will not be reset with a /moducorereload. You will need to restart the server for this to take effect.
lang_file: "en-US"
# Should the target of commands be alerted about what happened.
# For example, if an admin heals a player, should they be notified that they were healed.
# If you want them notified, leave this as true. if you don't want them notified, set it to false.
# NOTE: You can append `-s` or `--silent` at any point to any command and the target player will not be notified.
# If you use `-s` or `--silent` on a command which has no target, it will be ignored.
alert_target: true
time:
  # The abbreviated name of different time periods. Used in things like the uptime to shorten how long it is.
  # You can also change the color of the number and the abbreviation provided below.
  abbreviations:
    year: "yr"
    month: "mo"
    week: "w"
    day: "d"
    hour: "h"
    minute: "m"
    second: "s"
  # This is the color of the number in a time string. For example 3m 22s, the 3 and 22 would be this color. Hex allowed.
  number_color: "&f"
  # This is the color of the abbreviation in a time string. For example 3m 22s, the m and s would be this color. Hex allowed.
  abbreviation_color: "&7"
dispose:
  # The title of the /dispose command inventory
  title: "{color_green}Dispose Items"
  # The size of the /dispose command inventory (in rows) (must be 1-6)
  size: 4
economy:
  # Singular form of hte currency of your economy.
  currency_singular: "dollar"
  # The plural form of whatever currency your economy is.
  currency_plural: "dollars"
  # The symbol of your server's currency.
  currency_symbol: "$"
randomtp:
  # Set the maximum distance from 0,0 in the X direction.
  max_x: 1000.0
  # Set the maximum distance from 0,0 in the Z direction.
  max_z: 1000.0
# Should players teleport to spawn automatically on join
spawn_on_join: false
cooldown:
  # The cooldown in seconds for a player to warp.
  warp: 2
  # The cooldown in seconds for a player to go to spawn.
  spawn: 2
  # The cooldown in seconds for a player to teleport to their home.
  home: 2
  # the cooldown in seconds before a tpa goes through
  tpa: 2
  # The time in seconds before a teleport request expires.
  teleport_request_expire: 120
lockdown:
  # The group the server is available to. moducore.lockdown.join.<group> to join a specific group. set to "none" to have no lockdown
  group: "none"
# The list of kits a player gets when they join for the first time
join_kits: []
```