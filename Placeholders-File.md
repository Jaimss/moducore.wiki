Page Updated `v0.0.1`
## `placeholders.yml` - Placeholders File
The placeholders file allows you to set custom placeholders. To do so, simply add an entry to the `placeholders` section of the config like so:
```yml
placeholders:
    new_placeholder: "something"
    other_placeholder: "%some_really_long_placeholder_from_papi%"
```
You can now use `%moducore_new_placeholder` and `%moducore_other_placeholder%` and they will return the values from the `placeholders.yml` that you set.

### Important
**Do NOT get this confused with the placeholders already provided by moducore (found [here](https://github.com/Jaimss/moducore/wiki/Placeholders))**
