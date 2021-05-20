## Errors
This page is a helpful place to come if you are getting an error. All of the default errors that ModuCore will spit out when something is wrong are documented here as well as a few common things that people do wrong.

Table of Contents
- [`broadcast_list_empty`](#broadcast_list_empty)
- [`default_rtp_world_invalid`](#default_rtp_world_invalid)
- [`kit_player_command_failed`](#kit_player_command_failed)
- [`kit_console_command_failed`](#kit_console_command_failed)

---

##### `broadcast_list_empty`
Your broadcast message list is empty but your auto broadcaster is still enabled.

**Steps to Resolve:**
*You only need to do one of the following.*
- disable `auto_broadcast` in the `modules.yml`
- add messages to the `broadcast.messages` setting in the `config.yml`

---

##### `default_rtp_world_invalid`
The default RTP world in your config.yml (randomtp.default_world) is not a valid world. Until this is resolved, the player's world will be used as a fallback.

**Steps to Resolve:**
- edit your config.yml and change the default world to a valid world name on your server OR `""` for no default world.

---

##### `kit_player_command_failed`
Sent when a player command for a kit isn't successful. This shouldn't ever happen. If it does, please make a bug report.

---

##### `kit_console_command_failed`
Sent when a console command fails for a player. This shouldn't ever happen. If it does, please make a bug report.

---