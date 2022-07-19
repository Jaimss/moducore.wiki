Page Updated `v0.8.0`
## `config.yml` - Configuration File
```yml
# The acceptable values are "json" and "mysql".
storage_type: "json"
mysql:
  # This is the mysql server address.
  address: "localhost"
  # This is the mysql port. If you haven't changed it the default is probably correct.
  port: 3306
  # The name of your mysql user.
  username: "root"
  # The password of your mysql user.
  password: "password"
  # The databse for moducore's files.
  database: "moducore"
  # Set to true if you want to use ssl.
  use_ssl: false
chatping:
  # What activates the 'chat ping'. Defaults to @PlayerName
  activator: "@%moducore_displayname%"
  # What the format will be after the activation. Defaults to {color_name}@PlayerName
  format: "{color_name}@%moducore_displayname%"
  sound:
    # The sound to make if a user has chat pings toggled on.
    # Defaults to ENTITY_EXPERIENCE_ORB_PICKUP
    # A list of sounds can be found here: https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/Sound.html
    name: "ENTITY_EXPERIENCE_ORB_PICKUP"
    pitch: 1.0
    volume: 1.0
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
  number_color: "<white>"
  # This is the color of the abbreviation in a time string. For example 3m 22s, the m and s would be this color. Hex allowed.
  abbreviation_color: "<gray>"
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
  # The default world for players to teleport in. If this is set to "", the default,
  # It will use the world the player is in
  default_world: ""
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
# A list of death messages. One is selected randomly!
death_messages:
- "{color_gray}[{color_red}â˜ {color_gray}] {color_name}%moducore_displayname% {color_red}has perished!"
- "{color_gray}[{color_red}â˜ {color_gray}] {color_name}%moducore_displayname%'s {color_red}life has suddenly ended!"
- "{color_gray}[{color_red}â˜ {color_gray}] {color_name}%moducore_displayname% {color_red}has met their maker!"
- "{color_gray}[{color_red}â˜ {color_gray}] {color_name}%moducore_displayname% {color_red}has bit the dust!"
- "{color_gray}[{color_red}â˜ {color_gray}] {color_name}%moducore_displayname% {color_red}ceases to be alive!"
broadcast:
  # The time in seconds in between each broadcast. Defaults to 5 minutes
  interval: 300
  # A list of messages to be broadcast every interval. Supports markdown and hovering as well as new lines (\n)
  messages:
    - "<rainbow>Check out <hover:show_text:'<gradient:red:gold>Click Me!'>https://jaims.dev!"
cooldownbypass:
  # Set to false to disable the requirement of `-bc` to bypass cooldowns. When this is true, players with
  # permission must use `-bc` to bypass the cooldown. When this is false, anyone with bypass permission will bypass the teleport cooldown / delay.
  require_argment: false
nickname:
  # Valid regex for nicknames. Color/formatting will only be allowed if the permissions are correct
  # for unlimited length, change {3,16} below to +
  # {3,16} is {min,max} length. See https://regexr.com for help with regex.
  # {3,} is any length greater than 3
  # Regex checks occur on "plain text", without color codes formatting, etc.
  # If you need aditional help, join https://discord.jaims.dev
  regex: "[a-zA-Z0-9_]{3,}"
command:
  join:
    # Commands to run AS THE PLAYER every time they join, including first join.
    player: []
    # Commands to run AS THE CONSOLE every time a player joins, including first join.
    # PlaceholderAPI Placeholders will be parsed with the player who joined as the target
    # eg. if Jaimss joins, %moducore_displayname%
    console: []
  first_join:
    # Commands run AS THE PLAYER only on first join.
    player: []
    # Commands run AS THE CONSOLE only on first join.
    # Useful for setting a balance on first join with /eco set {amount} %moducore_displayname% -s
    # PlaceholderAPI Placeholders will work for the player joining
    console: []
discord:
  # the time in minutes it takes for a discord link code to expire
  link_code_expire_time: 5
```