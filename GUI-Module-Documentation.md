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

```LUA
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

```LUA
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

### Template formatting
A GUI template consists of a bunch of nested tables. Each table takes on the format of the LuaGuiElement you are creating, and must have all of the required fields for that element:
```LUA
{type='sprite-button', style='tool_button', sprite='utility/trash'}
```
This code would be a valid template as-is. However, just adding a single sprite button to the root GUI is... not very useful. Thus, the `children` table:
```LUA
{type='frame', style='dialog_frame', children={
  {type='sprite-button', style='tool_button', sprite='utility/trash'}
}}
```
The GUI module will add all templates contained in the `children` table as children of that element. Each child can have a children table of its own, and tables are recursively navigated to produce the output.

#### Element templates
There may be times when you have certain elements that you use a _lot_ in several places. For example, a common element used in lots of places may be a close button:
```LUA
{type='sprite-button', style='close_button', sprite='utility/close_white', hovered_sprite='utility/close_black', clicked_sprite='utility/close_black'}
```
There are a lot of parameters here that we would have to copy/paste everywhere we want to use the button. This is where element templates come in. You can replace all of the above code with this:
```LUA
{template='close_button'}
```
To add an element template to be usable like this, use the `gui.add_templates()` function in the root of your script file. To reproduce the above example, do this:
```LUA
gui.add_templates{
  close_button = {type='sprite-button', style='close_button', sprite='utility/close_white', hovered_sprite='utility/close_black', clicked_sprite='utility/close_black'}
}
```
You can access subtables within the module's template registry by using `.`:
```LUA
gui.add_templates{
  buttons = {
    close = {type='sprite-button', style='close_button', sprite='utility/close_white', hovered_sprite='utility/close_black', clicked_sprite='utility/close_black'}
  }
}

{template='buttons.close'}
```
Alternatively:
```LUA
gui.add_templates('buttons', {
  close = {type='sprite-button', style='close_button', sprite='utility/close_white', hovered_sprite='utility/close_black', clicked_sprite='utility/close_black'}
})

{template='buttons.close'}
```

#### Style overrides
The experienced modder will often define GUI styles in the data stage to manipulate how certain things will look. However, there are times when you wish to modify styles at runtime. These can be done with style overrides:
```LUA
{type='sprite-button', style={name='tool_button', padding=4, margin=0}, sprite='utility/trash'}
```
The `name` parameter defines what data stage style it will use, and is completely optional. The rest of the parameters that you stick in the table will be applied one at a time. The parameters you can use are listed in the LuaStyle documentation.

#### Element modifications
Similar to style overrides, you can perform runtime modifications on the element itself. These modifications are given in the `mods` subtable:
```LUA
{type='sprite-button', style='red_icon_button', sprite='utility/trash', mods={enabled=false}}
```
The list of possible functions is listed in the LuaGuiElement documentation.

#### Output table
The `gui.create()` function will return a table of elements that you can define when creating the template. To save an element to the output table, use the `save_as` parameter:
```LUA
{template='close_button', save_as='close_button'}
```
(you could even include the `save_as` in the element template if you wished)

This will save the close button to the `close_button` parameter in the output table.

Here is a more complex example:
```LUA
local output = gui.create('demo', e.player_index,
{type='frame', style='dialog_frame', save_as='window', children={
  {type='flow', direction='horizontal', children={
    {type='label', style='frame_title', caption='Foo'},
    {template='pushers.horizontal'},
    {template='close_button', save_as='close_button'}
  }}
}})
```LUA
(once again, you could include the save_as in the close_button template if you wished)

`output` will look like this:
```LUA
{
  window = LuaGuiElement,
  close_button = LuaGuiElement
}
```
Right now you can only put them in the root of the table, but a future update will allow you to create subtables using `.`.