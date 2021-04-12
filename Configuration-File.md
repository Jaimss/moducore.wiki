Page Updated `v0.0.1`
## `config.yml` - Configuration File
```yml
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