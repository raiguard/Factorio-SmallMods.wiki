_WORK IN PROGRESS_

Use the event library by copying it into your mod and requiring it: `local event = require('lualib/event')`.

**IMPORTANT:** Do not use `script.on_event` when using this library! Pass absolutely all events through the library!

Factorio's mod API only allows you to register _one_ handler to a given event. This library allows you to easily register _multiple_ handlers to a given event, allowing you to compartmentalize your code and avoid giant if/else chains.

To adapt existing mods to use the library, simply replace all instances of `script.on_event` with `event.register`, and everything should work. Then you can explore using the other features of the library.

## Function documentation
### event.register(id, handler[, [options](#Conditional-Events)])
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

### event.deregister(id, handler[, [options](#Conditional-Events)])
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
Raises an event as if it was actually called. Literally just a tie-in for script.raise_event, so it behaves identically.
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

## Conditional Events
Most of the time, you will register event handlers in the root scope of the mod. However, there may be occasions when you will want to register an event only at specific times, and deregister it when no longer needed. These are called _Conditional Events_, and while useful, they are normally fairly painful to work with.

The reason is because when registering events conditionally, you must manually re-register the ones that need to be when you save and reload the game. If you don't re-register every event handler that was active when you saved the game on load, that will cause a desync and the mod won't work correctly.

To help alleviate this pain, the event library includes some extra options that you can use with conditional events. Hence, the _options_ table:

**Options table**  
This table has three potential members:
- name :: [string](https://lua-api.factorio.com/latest/Builtin-Types.html#string): A unique name for the handler you're assigning to an event. 
- player_index :: [int](https://lua-api.factorio.com/latest/Builtin-Types.html#int): The player index for whom this conditional event is being registered. Use this when the conditional event applies to a specific player, rather than everyone/everything at once. Requires `name` to also be defined.
- gui_filters :: [string](https://lua-api.factorio.com/latest/Builtin-Types.html#string), [int](https://lua-api.factorio.com/latest/Builtin-Types.html#int), [LuaGuiElement](https://lua-api.factorio.com/latest/LuaGuiElement.html), or array of [string](https://lua-api.factorio.com/latest/Builtin-Types.html#string), [int](https://lua-api.factorio.com/latest/Builtin-Types.html#int), [LuaGuiElement](https://lua-api.factorio.com/latest/LuaGuiElement.html): GUI event filters. Only usable on GUI events (excluding _on_gui_opened_ and _on_gui_closed_).

When registering an event conditionally, provide the `name` option in the table. Then, create an event handler for the `on_load` event and call `event.load_conditional_handlers` in that handler. The library will automatically check its global table to see if the conditional events should be re-registered or not, and will re-register the ones that need to be. This completely removes the necessity for you to write any checking logic yourself: you can just add every conditional event that you need to `load_conditional_handlers()` and it will do the logic for you.

There are two different kinds of conditional events: what I call `global` and `per-player` events. `Global` conditional events apply to all players, and you write your own logic for when they should be registered and deregistered. `Per-player` conditional events apply only to specific players. A great example of this kind of conditional event are GUI events - only players who actually have the GUI open should receive the events.

If you wish to register a conditional event as a per-player event, simply include the `player_index` option in the options table. This does a couple of things: the library will add the player to a `registered_players` table that will be passed in the event table, and it will only deregister the event if all players who registered it have deregistered it. This removes the necessity of adding your own logic to detect when to deregister `per-player` conditional events - just pass the `player_index` argument in the options table and it will all be handled for you.

### GUI Events
You may have noticed that there is one more option you can include: `gui_filters`. These GUI filters are meant to be used with events that deal with GUI elements; in other words, every GUI event save for `on_gui_opened` and `on_gui_closed`.