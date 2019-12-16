Use the event library by copying it into your mod and requiring it: `local event = require('lualib/event')`.

**IMPORTANT:** Do not use `script.on_event` when using this library! Pass absolutely all events through the library!

Factorio's mod API only allows you to register _one_ handler to a given event. This library allows you to easily register _multiple_ handlers to a given event, allowing you to compartmentalize your code and avoid giant if/else chains.

To adapt existing mods to use the library, simply replace all instances of `script.on_event` with `event.register`, and everything should work. Then you can explore using the other features of the library.

## Function documentation
### event.register(id, handler[, [options](#Options-table)])
Registers the handler for the given event(s).
#### Parameters
- id :: [defines.events](https://lua-api.factorio.com/latest/defines.html#defines.events), [int](https://lua-api.factorio.com/latest/Builtin-Types.html#int), [string](https://lua-api.factorio.com/latest/Builtin-Types.html#string), or array of [defines.events](https://lua-api.factorio.com/latest/defines.html#defines.events), [int](https://lua-api.factorio.com/latest/Builtin-Types.html#int), [string](https://lua-api.factorio.com/latest/Builtin-Types.html#string): The event ID(s) to invoke the handler on.
- handler :: function: The handler to run. Receives an event table [as defined in the Factorio documentation](https://lua-api.factorio.com/latest/events.html).
- options :: table (optional): Additional options.
#### Returns
- event :: event: An instance of the library to allow for function call chaining.
#### Usage
```
-- Register an event to run on every tick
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

### event.deregister(id, handler[, [options](#Options-table)])
Deregisters the handler from the given event(s). Only useful for conditional events.
#### Parameters
- id :: [defines.events](https://lua-api.factorio.com/latest/defines.html#defines.events), [int](https://lua-api.factorio.com/latest/Builtin-Types.html#int), [string](https://lua-api.factorio.com/latest/Builtin-Types.html#string), or array of [defines.events](https://lua-api.factorio.com/latest/defines.html#defines.events), [int](https://lua-api.factorio.com/latest/Builtin-Types.html#int), [string](https://lua-api.factorio.com/latest/Builtin-Types.html#string): The event ID(s) to deregister the handler from.
- handler :: function: The handler to deregister.
- options :: [table](https://lua-api.factorio.com/latest/Builtin-Types.html#table) (optional): Additional options.
#### Returns
- event :: event: An instance of the library to allow for function call chaining.
#### Usage
```
-- Deregister a conditional event from all players.
event.register(defines.events.on_built_entity, print_when_built, {name='print_when_built'})
-- Deregister a conditional event from a specific player.
event.register(defines.events.on_built_entity, player_built_entity, {name='player_built_entity', player_index=player_index})
-- Function call chaining
event.deregister(event1, handler1, options1).register(event2, handler2, options2)
```

### event.raise(id, table)
#### Parameters
- id :: [defines.events](https://lua-api.factorio.com/latest/defines.html#defines.events), [int](https://lua-api.factorio.com/latest/Builtin-Types.html#int), [string](https://lua-api.factorio.com/latest/Builtin-Types.html#string): ID of the event to raise.
- table :: [table](https://lua-api.factorio.com/latest/Builtin-Types.html#table): Table with extra data. This table will be passed to the event handlers.
#### Returns
- event :: event: An instance of the library to allow for function call chaining.
#### Usage
```
-- Raise an event as if it were really called
event.raise(defines.events.on_built_entity, {player_index=1, created_entity=my_entity, stack=my_stack})
-- Function call chaining
event.raise(id1, table1).raise(id2, table2)
```
### event.set_filters(id, filters)
Sets the event filters for the specified event(s).
#### Parameters
- id :: [defines.events](https://lua-api.factorio.com/latest/defines.html#defines.events), [int](https://lua-api.factorio.com/latest/Builtin-Types.html#int), [string](https://lua-api.factorio.com/latest/Builtin-Types.html#string): The event ID(s) to apply the filters to.
- filters :: [table](https://lua-api.factorio.com/latest/Builtin-Types.html#table): Table of filters or _nil_ to clear the filters.
#### Returns
- event :: event: An instance of the library to allow for function call chaining.
#### Usage
```
-- Set the filters for an event
event.set_filters(defines.events.on_built_entity, {{filter='ghost_name', name='demo-entity-1'}, {filter='ghost'}})
-- Function call chaining
event.set_filters(event1, filters1).set_filters(event2, filters2)
```

### event.generate_id(name)
Generates or retrieves a previously generated event ID for the given name. These event IDs are unique, and can be used to raise custom events.
#### Parameters
- name :: [string](https://lua-api.factorio.com/latest/Builtin-Types.html#string): Name of the event ID to generate or retrieve.
#### Returns
- id :: [int](https://lua-api.factorio.com/latest/Builtin-Types.html#int): The event ID.
#### Usage
```
-- Generate a new event ID, or retrieve it if it has already been made
local custom_event = event.generate_id('example')
-- Listen to the event ID
event.register(custom_event, function(e) game.print('Custom event!') end)
-- Raise the custom event
event.raise(custom_event, {whatever_you_want, ...})
```

### event.load_conditional_handlers(data)
For use in on_load: re-registers provided conditional handlers if they were registered when the game was saved.
#### Parameters
- data :: dictionary [string](https://lua-api.factorio.com/latest/Builtin-Types.html#string)-> function: The handlers to re-register. Key is the handler's name that you provided in [options](#Options), value is the handler itself.
#### Returns
- event :: event: An instance of the library to allow for function call chaining.
#### Usage
```
-- Re-register conditional events in on_load:
event.load_conditional_handlers{print_when_buiilt=print_when_built_handler, player_built_entity-player_built_entity_handler}
-- Function call chaining
event.load_conditional_handlers(handlers1).load_conditional_handlers(handlers2)
```

### event.is_registered(name)
Checks to see if the given conditional event is registered or not.
#### Parameters
- name :: [string](https://lua-api.factorio.com/latest/Builtin-Types.html#string): The name of the conditional event to check.
#### Returns
- is_registered :: [boolean][https://lua-api.factorio.com/latest/Builtin-Types.html#boolean): Whether or not the conditional event is registered.
#### Usage
```
-- Check if a conditional event is registered
if event.is_registered('player_built_entity') then game.print('someone registered that event!') end
```

## Options table
