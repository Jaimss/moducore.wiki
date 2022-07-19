Page Updated `v0.8.0`
## `lang_en-US.yml` - Language File
The Lang File default (as of the version above) is shown below. You can use the [config](https://github.com/Jaimss/moducore/wiki/Configuration-File#lang_file) to change the language.

## Different Language Support
The default is `en-US`, however you can set the [`lang_file`](https://github.com/Jaimss/moducore/wiki/Configuration-File#lang_file) and it will create a new file when you restart the server and you can edit that file to be whatever you want.

#### Default
```yml
# {color_whatever} will be replaced in all strings where `whatever: "blah"` exists below
# This means you can add your own "css" variables if you like and have custom color palletes defined.
# SUPPORTS HEX for 1.16+
colors:
  white: "<white>"
  light_gray: "<gray>"
  gray: "<dark_gray>"
  green: "<green>"
  red: "<red>"
  neutral: "<yellow>"
  accent: "<dark_aqua>"
  name: "<gold>"
# {prefix_name} will be replaced in all strings with the value of the color specified below.
# Similar to above you can have custom prefixes defined that you can use anywhere in the Lang File.
prefix:
  good: "{color_gray}({color_green}!{color_gray}){color_green}"
  bad: "{color_gray}({color_red}!{color_gray}){color_red}"
  neutral: "{color_gray}({color_neutral}!{color_gray}){color_neutral}"
  info: "{color_gray}<bold>Â»{color_accent}"
# The default message sent when someone moves before the teleportation timer.
teleportation_cancelled: "{prefix_bad} Teleportation cancelled because you moved!"
# {permission} will be replaced with the permission node the player needs.
no_permission: "{prefix_bad} You do not have permission! {color_light_gray}({permission})"
# Sent to console when they cant run the command they are trying to.
no_console_command: "{prefix_bad} This command is not intended for console use. Please run as a player."
# If a player provides a numerical argument, but it isn't a valid number. For example `/give oak_wood eleven`
# instead of `/give oak_wood 11`
invalid_number: "{prefix_bad} Invalid number! Using default if one exists."
# sent if the number needs to be positive, but its not
non_positive_number: "{prefix_bad} Invalid number! Must be positive!"
# sent to a player if the target of their command is unable to be found.
target_not_found: "{prefix_bad} No player found matching {color_name}{target}."
# The header of the usage message when a command is used wrong.
command_invalid_usage: "<aqua><bold>ModuCore {color_light_gray}- {color_red}Invalid Usage"
# Use this to set the chat format. ModuCore is focused more on big picture things, so if you are looking for a much
# Bigger chat plugin with more support for different formats, channels, etc, I suggest you disable the chat module and check out another
# Chat based plugin
chat_format: "<hover:show_text:'{prefix_neutral} Rank: %luckperms_primary_group_name%<br>{prefix_neutral} Name: %moducore_displayname%<br>{prefix_neutral} Balance: %moducore_balance_formatted%'>%luckperms_prefix% {color_name}%moducore_displayname% {color_gray}<bold>Â»</hover><reset> "
# The message that will be sent when players join the server.
join_message: "{prefix_good} {color_name}%moducore_displayname% {color_green}has logged in!"
# The message that will be sent when players leave the server.
quit_message: "{prefix_bad} {color_name}%moducore_displayname% {color_red}has logged out!"
economy:
  balance: "{prefix_good} {color_name}%moducore_displayname%'s {color_green}balance is {color_accent}{balance}."
  insufficient_funds: "{prefix_bad} Insufficient Funds!"
  # sent to the person who paid
  pay: "{prefix_good} Sent {color_accent}{amount} {color_green}to {color_name}%moducore_displayname%."
  # sent to the person who recieved
  paid: "{prefix_good} Recieved {color_accent}{amount} {color_green}from {color_name}%moducore_displayname%."
  set: "{prefix_good} Set {color_name}%moducore_displayname%'s {color_green}balance to {color_accent}{amount}."
  set_target: "{prefix_good} Your balance has been set to {color_accent}{amount}."
  take: "{prefix_good} Took {color_accent}{amount} {color_green}from {color_name}%moducore_displayname%'s {color_green}balance."
  take_target: "{prefix_bad} {color_accent}{amount} {color_red}has been taken from your balance."
  give: "{prefix_good} Gave {color_accent}{amount} {color_green}to {color_name}%moducore_displayname%."
  give_target: "{prefix_good} {color_accent}{amount} {color_green}has been added to your balance."
gamemode:
  # Sent to the player whose gamemode was changed.
  changed: "{prefix_good} Your gamemode has been changed to {color_accent}{new}."
  # Sent to the sender if the target is not the same as the sender
  changed_target: "{prefix_good} You changed {color_name}%moducore_displayname%'s {color_green}gamemode from {color_accent}{old} {color_green}to {color_accent}{new}."
repair:
  success: "{prefix_good} Your item has been repaired."
  success_target: "{prefix_good} You have successfully repaired {color_name}%moducore_displayname%'s {color_green}hand."
repair_all:
  success: "{prefix_good} All of your items have been repaired!"
  success_target: "{prefix_good} You repaired all of {color_name}%moducore_displayname%'s {color_green}items."
spawn:
  set: "{prefix_good} Set spawn to your current location."
  teleport: "{prefix_good} Teleporting to spawn in {color_accent}{cooldown} seconds..."
  teleported: "{prefix_good} Teleported to spawn!"
  teleported_target: "{prefix_good} Teleported {color_name}%moducore_displayname% {color_green}to spawn."
speed:
  fly_success: "{prefix_good} Your fly speed has been set to {color_accent}{amount}."
  fly_success_target: "{prefix_good} You set {color_name}%moducore_displayname%'s {color_green}fly speed to {color_accent}{amount}."
  walk_success: "{prefix_good} Your walk speed has been set to {color_accent}{amount}."
  walk_success_target: "{prefix_good} You set {color_name}%moducore_displayname%'s {color_green}walk speed to {color_accent}{amount}."
teleport:
  general:
    # Sent to a player when they teleport to someone.
    success: "{prefix_good} You teleported to {color_name}%moducore_displayname%."
    # Sent to a player when someone teleports to them.
    success_target: "{prefix_good} {color_name}%moducore_displayname% {color_green}has teleported to you."
  tp_to_player:
    # Sent to someone who teleports a player to another player. player is who was teleported, target is who was teleported to
    success: "{prefix_good} Successfully teleported {color_name}{player} {color_green}to {color_name}{target}."
    # Sent to a player when they are teleported to another player.
    teleport: "{prefix_good} You have been teleported to {color_name}%moducore_displayname%."
    # Sent to a player when a player is teleported to them.
    teleport_to_you: "{prefix_good} {color_name}%moducore_displayname% {color_green}has been teleported to you."
  here:
    success: "{prefix_good} You teleported {color_name}%moducore_displayname% {color_green}to you."
    success_target: "{prefix_good} You have been teleported to {color_name}%moducore_displayname%."
  position:
    # You can include {world} for the world name.
    success: "{prefix_good} You have been teleported to {color_accent}{x}, {y}, {z}."
    success_target: "{prefix_good} You have teleported {color_name}%moducore_displayname% {color_green}to {color_accent}{x}, {y}, {z}."
  tpr:
    already_sent_to_player: "{prefix_bad} You already sent a request to this player!"
    no_pending_requests: "{prefix_bad} You do not have any pending teleport requests!"
    request_accepted: "{prefix_good} Your teleport request to %moducore_displayname% has been accepted, teleporting in {color_accent}{cooldown} {color_green}seconds..."
    request_accepted_target: "{prefix_good} Successfully accepted {color_name}%moducore_displayname%'s {color_green}teleport request!"
    request_cancelled: "{prefix_good} Successfully cancelled your request to {color_name}%moducore_displayname%."
    request_denied: "{prefix_bad} Your teleport request to %moducore_displayname% has been denied."
    request_denied_target: "{prefix_good} Successfully denied %moducore_displayname%'s request!"
    request_sent: "<hover:show_text:'{color_green}Click to Cancel'><click:suggest_command:/tpcancel>{prefix_good}Sent a teleport request to {color_name}%moducore_displayname%. {color_green}Type {color_accent}/tpcancel {color_green}or click here to cancel!"
    request_received: "{prefix_good} {color_name}%moducore_displayname% {color_green}is requesting to teleport to you.Type (or click)<click:suggest_command:/tpaccept>{color_accent}/tpaccept</click> {color_green}to accept or<click:suggest_command:/tpdeny>{color_accent}/tpdeny</click> {color_green}to deny."
warp:
  not_found: "{prefix_good} Warp not found with name {color_accent}{name}."
  set: "{prefix_good} Set warp {color_accent}{name}."
  delete: "{prefix_good} Successfully deleted {name}."
  teleporting: "{prefix_good} Teleporting to {color_accent}{name} {color_green}in {color_accent}{cooldown} seconds."
  teleported: "{prefix_good} Teleported to {color_accent}{name}."
  teleported_target: "{prefix_good} Teleported {color_name}%moducore_displayname% {color_green} to {color_accent}{name}."
chatcolor:
  success: "{prefix_good} Successfully set your chat color to {color}this!"
  removed: "{prefix_good} Successfully removed your chatcolor!"
  custom_prompt: "{prefix_neutral} Your next message will be your chatcolor..."
chatping:
  self:
    enabled: "{prefix_neutral} Set your chat pings to {color_green}enabled."
    disabled: "{prefix_neutral} Set your chat pings to {color_red}disabled."
  target:
    enabled: "{prefix_neutral} Set %moducore_displayname%'s chat pings to {color_green}enabled."
    disabled: "{prefix_neutral} Set %moducore_displayname%'s chat pings to {color_red}disabled."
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
hat:
  remove_helmet: "{prefix_bad} Please remove your helmet before setting your hat!"
  success: "{prefix_good} Successfully set your hat to this item!"
heal:
  success: "{prefix_good} You have been healed!"
  success_target: "{prefix_good} You have healed {color_name}%moducore_displayname%."
help:
  header: "{color_accent}<bold>ModuCore - Help Menu {color_gray}(Filter: {filter})"
  invalid_page: "{prefix_bad} Invalid Page!"
  not_found: "{prefix_bad} No command found matching {color_accent}{name}. {color_red}Try {color_accent}/help {color_red} for a list of commands!"
  # {description} is replaced with the format from below
  command_usage: "<hover:show_text:'{color_neutral}{description}'>{prefix_neutral} {usage}"
hologram:
  # Sent when you teleport a hologram to your location.
  tphere: "{prefix_good} Teleported the hologram to your location!"
  info:
    # Sent to the player when they request the hologram info
    header: "<hover:show_text:'{color_accent}Name: {name}<br>{color_accent}Pages: {pages}'>Hologram Info:"
    page_title_format: "<hover:show_text:'{color_accent}Lines: {lines}'>Page {index}:"
    line_format: "<click:suggest_command:/holo setline {name} {index} {line}>{color_accent}({index}) {color_gray}- {line}"
  # Sent when the hologram name you specify is unable to be found.
  not_found: "{prefix_bad} No hologram found with name {color_accent}{name}."
  create:
    # Sent when a hologram is successfully created.
    success: "{prefix_good} Successfully created a hologram with name {color_accent}{name}."
    # Sent if you try to create a hologram that already exists.
    failure_two_holograms_with_same_name: "{prefix_bad} You can not create two holograms with the same name!"
  delete:
    # Sent if you successfully delete a hologram.
    success: "{prefix_good} Successfully deleted hologram with name {color_accent}{name}."
  # Sent if you are not viewing the hologram when you try to modify it
  # This is a thing because modifying the lines of a hologram modifies the page you are looking at, so if you aren't
  # looking at a page, it won't work!
  not_looking_at_any_pages: "{prefix_bad} You can not perform this operation because you are not viewing any pages of this hologram."
  # Sent if the line/page index is too big or too small relative to the lines/pages size.
  index_out_of_bounds: "{prefix_bad} You can not perform this action on the specified index, as it is less than 0 or exceeds the size."
  line:
    success: "{prefix_good} Successfully modified the lines of this hologram!"
  page:
    switch_success: "{prefix_good} Successfully switched pages for you or your target."
    mod_success: "{prefix_good} Successfully modified the pages of this hologram!"
home:
  not_found: "{prefix_bad} No home found by the name {color_accent}{name}. {color_gray}(Names are case-sensitive.)"
  teleporting: "{prefix_good} Teleporting to your home {color_gray}({name}) {color_green}in {color_accent}{cooldown} seconds..."
  set_success: "{prefix_good} Successfully set a home named {color_accent}{name}! {color_green}If this was a mistake type {color_accent}undo {color_green}in chat in the next {color_accent}{time}s {color_green}to cancel it!"
  set_failure: "{prefix_bad} You already have too many homes."
  homes: "{prefix_neutral} {color_name}%moducore_displayname%'s {color_neutral}Homes: {homes}"
  delhome_success: "{prefix_good} Successfully deleted a home named {color_accent}{name}."
  home_success: "{prefix_good} Successfully teleported to home with name {color_accent}{name}!"
  home_success_target: "{prefix_good} Successfully teleported to {color_name}%moducore_displayname%'s {color_green}home with name {color_accent}{name}."
  delhome_success_target: "{prefix_good} Successfully deleted {color_name}%moducore_displayname%'s {color_green}home named {color_accent}{name}."
  set_undone: "{prefix_good} Successfully undid the home creation."
invalid_item: "{prefix_bad} Please hold a different item in your hand!"
item_modification_success: "{prefix_good} Successfully modified your item!"
kits:
  available: "{prefix_neutral} Available Kits: {kits}"
  already_exists: "{prefix_bad} A kit with this name already exists!"
  # {amount} for the items amoumt, {cooldown} for the cooldown length, {name} for the kit name
  created: "{prefix_good} Successfully created a kit named {color_accent}{name} {color_green}with a {color_accent}{cooldown} cooldown."
  deleted: "{prefix_good} Successfully deleted a kit named {color_accent}{name}."
  cooldown: "{prefix_bad} You are still on cooldown for this kit for {color_accent}{time}!"
  claimed: "{prefix_good} Successfully claimed {color_accent}{name}!"
  claimed_target: "{prefix_good} Successfully claimed {color_accent}{name} {color_green}for {color_name}%moducore_displayname%."
  not_found: "{prefix_bad} No kit found named {color_accent}{name}!"
lockdown:
  set: "{prefix_good} Successfully locked down the server to users with the {color_accent}moducore.lockdown.join.{group} {color_green}permission."
  removed: "{prefix_good} Successfully removed the lockdown."
  # {group} will be replaced with the group name
  cant_join: "{prefix_bad} This server is currently locked! Please join later!"
  status:
    locked: "{prefix_neutral} This server is currently locked with group: {color_accent}{group}."
    unlocked: "{prefix_neutral} This server is currently unlocked. Anyone can join!"
ping:
  your_ping: "{prefix_neutral} Your ping is {color_accent}{ping}ms."
  target_ping: "{prefix_neutral} {color_name}%moducore_displayname%'s {color_neutral}ping is {color_accent}{ping}ms."
nickname:
  # A nickname is invalid if it doesn't match the regex set in the config, or it is used by another player.
  invalid: "{prefix_bad} Invalid nickname! Please try again."
  success: "{prefix_good} Your nickname has been set!"
  success_target: "{prefix_good} Successfully set {color_name}%moducore_displayname%'s {color_green}nickname!"
unnick:
  success: "{prefix_good} Your nickname was removed."
  success_target: "{prefix_good} Sucessfully removed {color_name}%moducore_displayname%'s {color_green}nickname!"
pms:
  reply:
    # Sent when you have no one to reply to
    not_found: "{prefix_bad} You do not have any messages to reply to!"
    # When the person you are replying to has gone offline
    offline: "{prefix_bad} This player is no longer online!"
  format:
    received: "<click:suggest_command:/msg %moducore_plain_displayname%>{color_gray}({color_neutral}%moducore_displayname% {color_gray}-> {color_neutral}you{color_gray}) {color_white}{message}"
    sent: "<click:suggest_command:/msg %moducore_plain_displayname%>{color_gray}({color_neutral}you {color_gray}-> {color_neutral}%moducore_displayname%{color_gray}) {color_white}{message}"
    socialspy: "{color_red}[SPY] {color_gray}({color_neutral}{sender} {color_gray}-> {color_neutral}{target}{color_gray}) {color_white}{message}"
  socialspy:
    enabled: "{prefix_good} Enabled Social Spy!"
    disabled: "{prefix_bad} Disabled Social Spy!"
sudo: "{prefix_good} Forcing {color_name}%moducore_displayname% {color_green}to run {color_accent}{command}."
reload:
  success: "{prefix_good} Successfully reloaded ModuCore! All changes have taken effect."
more:
  success: "{prefix_good} Successfully stacked this to {color_accent}x{amount}!"
near:
  success: "{prefix_neutral} {color_name}%moducore_displayname% {color_neutral}is {color_accent}{distance} {color_neutral}blocks away."
  failure: "{prefix_bad} No other players were found near you!"
tps: "{prefix_neutral} Server TPS: {tps}"
top:
  success: "{prefix_good} Successfully teleported you to the highest block!"
time:
  success: "{prefix_good} Successfully set the time to {color_accent}{time}."
weather:
  success: "{prefix_good} Successfully set the weather to {color_accent}{weather}."
ptime:
  reset: "{prefix_good} Successfully reset your time to the server's time!"
  success: "{prefix_good} Successfully set your time to {color_accent}{time}."
pweather:
  reset: "{prefix_good} Successfully reset your weather to the server's weather!"
  success: "{prefix_good} Successfully set your weather to {color_accent}{weather}."
discord:
  # Discord Invite command message.
  # NOTE: Many discord messages are in a separate lang file inside the discord folder.
  invite: "{prefix_neutral} Discord Invite Link: {color_accent}{link}"
  # Discord Link Code Message.
  # NOTE: Many discord messages are in a separate lang file inside the discord folder.
  link_code: "{prefix_neutral} Join the discord server at {color_accent}{link}{color_neutral}, then run {color_accent}/link {code}{color_neutral}. {color_red}Do NOT share this code!"
```
