Use the event library by copying it into your mod and requiring it: `local event = require('lualib/event')`.

**IMPORTANT:** Do not use `script.on_event` when using this library! Pass absolutely all events through the library!

Factorio's mod API only allows you to register _one_ handler to a given event. This library allows you to easily register _multiple_ handlers to a given event, allowing you to compartmentalize your code and avoid giant if/else chains.

To adapt existing mods to use the library, simply replace all instances of `script.on_event` with `event.register`, and everything should work. Then you can explore using the other features of the library.

## Function documentation
### event.register(id, handler[, [options](#options)])
Registers the handler for the given event(s).
#### Parameters
- id :: [defines.events](https://lua-api.factorio.com/latest/defines.html#defines.events), [int](https://lua-api.factorio.com/latest/Builtin-Types.html#int), [string](https://lua-api.factorio.com/latest/Builtin-Types.html#string), or array of [defines.events](https://lua-api.factorio.com/latest/defines.html#defines.events), [int](https://lua-api.factorio.com/latest/Builtin-Types.html#int), [string](https://lua-api.factorio.com/latest/Builtin-Types.html#string): The event ID(s) to invoke the handler on.
- handler :: function: The handler to run. Receives an event table [as defined in the Factorio documentation](https://lua-api.factorio.com/latest/events.html).
#### Returns
- event :: event: An instance of the library to allow for function call chaining.
#### Usage
```
-- register an event to run on every tick
event.register(defines.events.on_tick, function(e) game.print(game.tick) end)
-- Register something for Nth tick using negative numbers:
event.register(-10, function(e) game.print('Every 10 ticks') end)
-- Conditionally register an event for all players
event.register(defines.events.on_built_entity, function(e) game.print('You built something!') end, 'print_when_built')
-- Conditionally register an event for a specific player
event.register(defines.events.on_built_entity, player_built_entity, 'player_built_entity', player_index)
-- Function call chaining
event.register(event1, handler1).register(event2, handler2)
```

### event.deregister(id, handler[, options])

### event.raise(id, table)

### event.set_filters(id, filters)

### event.generate_id(name)

## Types
### Options