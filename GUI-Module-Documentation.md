_WORK IN PROGRESS_

Use the GUI module by requiring it: `local gui = require('lualib/gui')`

[Click to view usage examples](https://github.com/raiguard/Factorio-SmallMods/blob/master/RaiLuaLib/tests/gui/control.lua)

## Function documentation
### gui.create(parent, name, player_index, [template](#Template-format))
Creates a GUI from the given template.
#### Parameters
- parent :: [LuaGuiElement](https://lua-api.factorio.com/latest/LuaGuiElement.html): Element that the GUI will be placed in.
- name :: [string](https://lua-api.factorio.com/latest/Builtin-Types.html#string): Unique name for this GUI.
- player_index :: [int](https://lua-api.factorio.com/latest/Builtin-Types.html#int): The player's index that this GUI belongs to.
- template :: [GuiTemplate](#Template-format): The template.
#### Returns
- output :: table: The output table as defined by the template.

### gui.destroy(root, name, player_index)
Destroys the given GUI.
#### Parameters
- root:: [LuaGuiElement](https://lua-api.factorio.com/latest/LuaGuiElement.html): Base element for the GUI, that will be destroyed.
- name :: [string](https://lua-api.factorio.com/latest/Builtin-Types.html#string): The GUI's name.
- player_index :: [int](https://lua-api.factorio.com/latest/Builtin-Types.html#int): The player's index to whom the GUI belongs.

### gui.add_templates([name,] templates)
Adds the given templates to the templates table under the given name, or to the root table if `name` was not specified.
#### Parameters
- name :: [string](https://lua-api.factorio.com/latest/Builtin-Types.html#string) (optional): The name under which the templates will be stored.
- templates :: table: The [templates](#Template-format).

### gui.add_handlers(name, templates)
Adds the given handlers to the handlers table under the given name.
#### Parameters
- name :: [string](https://lua-api.factorio.com/latest/Builtin-Types.html#string) (optional): The name under which the handlers will be stored. This name **must** match the name of the GUI that the handlers belong to.
- handlers :: table: The [handlers](#Handler-format).

## Template format
Now for the meat and potatoes of this module: GUI templates. The templates greatly ease the process of making complex GUI structures.

### Why GUI templates?
Have a look at this GUI code:

```
local window = parent.add{type='frame', style='dialog_frame', direction='vertical}
local titlebar_flow = window.add{type='flow', direction='horizontal'}
titlebar_flow.style.vertical_align = 'center
titlebar_flow.add{type='label', style='frame_title', caption='Settings'}
titlebar_flow.add{type='empty-widget'}.style.horizontally_stretchable = true
local close_button = titlebar_flow.add{type='sprite-button', style='close_button', sprite='utility/close_white', hovered_sprite='utility/close_black', clicked_sprite='utility/close_black}
event.on_gui_click(function(e) game.print('close!') end, {gui_filters=close_button.index})
local content_pane = window.add{type='frame', style='window_content_frame_packed', direction='vertical'}
local content_scroll = content_pane.add{type='scroll-pane', style='scroll_pane_under_subheader'}
local content_table = content_scroll.add{type='table'}
```

This works fine, but isn't very navigable or easily maintained. For every single element that you want to add chidren to or register an event for, you need to create a local object for it. This gets very repetitive and monolithic with lots of elements.

Now let's look at the same example using a GUI template:

```
{type='frame', style='dialog_frame', save_as='window', children={
  {type='flow', style={vertical_align='center'}, direction='horizontal', children={
    {type='label', style='frame_title', caption='Settings},
    {type='empty-widget', style={horizontally_stretchable=true}},
    {template='close_button', handlers='close_button', save_as=true}
  }},
  {type='frame', style='window_content_frame_packed', children={
    {type='scroll-pane', style='scroll_pane_under_subheader', children={
      {type='table', save_as='content_table'}
    }}
  }}
}}
```

You tell me which one is easier to read, and easier to mess with?

### The format
A GUI template consists of a bunch of nested tables.