Page Updated `v0.8.0`
## `modules.yml` - Modules File
The modules is one of the best things about ModuCore. You can enable/disable each part of the plugin by setting the following to `true` or `false`.

### Default
```yml
command:
  # True /discord should be an enabled command.
  # This is separate from the discord bot module because you may want the discord link
  # available even without using a discord bot.
  # The /link command is set up to enable and disable with the disocrd bot.
  discord: false
  # Set to false to disable all of the /gm commands
  gamemode: true
  # Set to false to disable the home related commands.
  homes: true
  # Set to false to disable the /nick and /unnick commands
  nickname: true
  # set to false to disable /near
  near: true
  # set to false to disable the /repair and /repairall command
  repair: true
  # Set to false to disable all speed commands, /flyspeed, /speed, /walkspeed
  speed: true
  # Set this to false if you want to disable all commands relating to /teleport
  teleport: true
  # This is very similar to the other teleport commands, it has just been set separately since there are often whole
  # plugins made for randomly teleporting, you may want to only disable this teleport command.
  random_teleport: true
  # Set to false to disable the /clearinventory command
  clear_inventory: true
  # Set to false to disable the /dispose command
  dispose: true
  # Set to false to disable /top
  top: true
  # set to false to disable the /more command
  more: true
  # Set to false to disable the /feed command
  feed: true
  # disable to remove messages, socialspy, and replies
  private_messages: true
  # Set to false to disable the /fly command
  fly: true
  # Set to false to disable the /give command
  give: true
  # Set to false to disable the /heal command
  heal: true
  # Set to false to disable /ping
  ping: true
  # Set to false to disable the broadcast command
  broadcast: true
  # Set to false to disable the /help command. Can be useful if you want a custom help menu or something.
  help: true
  # Set to false to disable /tps
  tps: true
  # set to false to disable /time
  time: true
  # set to false to disable /ptime
  ptime: true
  # set to false to disable /weather
  weather: true
  # set to false to disable /pweather
  pweather: true
  # set to false to disable invsee
  invsee: true
  # set to false to disable the /sudo command
  sudo: true
  # set to false to disable commands that let you add lore to an item
  lore: true
  # set to false to disable the rename command
  rename: true
  # Set this to false to disable /chatcolor and the chatcolor gui
  chatcolor: true
  # Set this to false to disable /chatpingtoggle
  # NOTE: Any user specific chat ping settings will not be updated by changing this value.
  chatpingtoggle: true
  # set this to false to disable /hat
  hat: true
  # set to false to disable the ender chest command
  enderchest: true
  # set to false to disable the craft/workbench command
  craft: true
# Setting this to false will disable all warps on the server.
warps: true
# set to false to disable kits
kits: true
# Set to false to disable all lockdown features & commands
lockdown: true
# This goes closely with the commands. It will disable the /spawn and /setspawn command as well as teleporing players to spawn
# when they join the server.
spawn: true
# Set to false if you would like your own plugin to handle the chat.
# If you want support for the features like markdown chat, I suggest you checkout TriumphChat
# A plugin by the author of the library I used for markdown chat.
chat: true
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
# Set this to false if you want to disable ModuCore reigstering the economy. You can use this to allow another plugin
# to handle the storage and backend of the economy.
economy: true
# Set this to false to disable all the discord bot features.
discordbot: false
# set this to false to disable holograms. the api will still work properly
holograms: true
# Set to false to disable random death messages
death_messages: true
# Should ModuCore manage automatically broadcasting messages (defined in config)
auto_broadcast: true
# Should join commands be executed? Settings this to false has the same effect of leaving an empty
# List in the join commands in the config.
# This setting is broad and includes join commands and first join commands for the console and player
join_commands: true
```