Use the translation module by requiring it: `local translation = require('lualib/translation')`

**DEPENDENCIES**:
- `event`

## Set up a translation
The module does not set up data for you - it takes the data you give it and translates it, then gives you the result when it's done. So you must set up the translation data table yourself.

The format is an array, with each member being a table with `localised` and `internal` fields:

```
{
  {internal='iron-ore', localised={'item-name.iron-ore'}},
  {internal='copper-ore', localised={'item-name.copper-ore'}},
  ...
}
```

What data you put in and where you get it is completely up to you. What's important is that `internal` will be the key you will use to access that translation, so make sure that it makes sense to you.

## Run a translation
You will need to run translations for a player during `on_init` and `on_player_joined_game`. To do that, you use the `translation.start()` function.


_TO BE CONTINUED_