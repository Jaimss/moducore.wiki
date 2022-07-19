Page Updated `v0.8.0`.
## Placeholders
ModuCore provides some placeholders to you through [PlaceholderAPI](https://www.spigotmc.org/resources/placeholderapi.6245/).

## For use with MVDW PlaceholderAPI
Please use the format `{placholderapi_moducoreplaceholder}` where `moducoreplaceholder` is the placeholder found below without the `%%`

### Important:
**Do NOT get this confused with the custom `placeholders.yml` file. These are placeholders provided by ModuCore automatically.**

### Provided Placeholders
Placeholder | Description
--- | ---
`%moducore_displayname%` | The player's displayname ([MiniMessage](https://github.com/Jaimss/moducore/wiki/MiniMessage) style. ModuCore will format this properly)
`%moducore_legacy_displayname%` | The player's displayname (Legacy color codes for plugins that don't support MiniMessage yet)
`%moducore_plain_displayname%` | The player's displayname (No color codes or formatting, just the name)
`%moducore_online_since%` | How long the player has been online.
`%moducore_balance%` | The players raw balance
`%moducore_balance_formatted%` | A formatted string with their balance
`%moducore_economy_currency_symbol%` | The currency symbol defined in your config.
`%moducore_uptime%` | The time since the server started.
`%moducore_tps%` | The average TPS of the server over the last 15 minutes.
