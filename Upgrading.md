Page Updated `v0.8.0`

## Upgrading from v0.7.x to v0.8.x+
***BREAKING CHANGES***

Moving from Markdown message formats to MiniMessage formats will cause some slight issues in your language file.

### Required
Move hover, click, etc. events to the MiniMessage style

`[...](hover:...)` => `<hover:show_text:'...'>...`

`[...](click:...)` => `<click:{action}:...>...`


For more information on the MiniMessage style and actions, see [https://docs.adventure.kyori.net/minimessage/format.html](https://docs.adventure.kyori.net/minimessage/format.html)

### Suggested
Change legacy codes like `&l` and `&3` to the adventure format.

`&l` => `<bold>`

`&4` => `<dark_red>

*This should be easy using the `{color_...}` variables in the lang file.*

For more information on the MiniMessage style and actions, see [https://docs.adventure.kyori.net/minimessage/format.html](https://docs.adventure.kyori.net/minimessage/format.html)