Herein are my sketches, ideas, and plans for the search module.

The problem: When I have all of pyanodon's mods installed, there are upwards of six _thousand_ recipes to search through. The good ol' "iterate over the entire thing every time a letter changes" just won't do it anymore.

There are a few goals with this module:
- Search rate limiting
- Spread out of load over multiple ticks
- Pre-compiled sets of listbox contents for certain queries (might bloat global to HUGE levels...)

I will go over each in turn.

## Seach rate limiting
As it is now, every time you type a letter, it iterates over all 6000 entries in the array. One of the goals of this module is to have logic for only updating search results when the user stops typing for `n` number of ticks. Either that, or you just have them press enter before a search is performed (but that's not as nice).

To implement this, the textfield's `on_gui_text_changed` event will have to tie in to the module, and zero a counter in global somewhere. Then searches are only started when that counter reaches the set threshold.

## Spreading out of load over multiple ticks
As the translation module does, this library will need to spread out the load over multiple ticks for extraneously long searches. For the table we're searching, keep an index of the current position, and have a set amount of checks for each tick (100?). This will be divided by the amount of searches currently being performed, so the mod will always take the same amount of performance (again, similar to the translation module).

This method will also be used for constructing the query subtables, explained next.

## Query subtables
The most complex and convoluted feature of this module will be creating subtables for certain search queries. Basically, we will go down the array of search results, and read the first few characters of each one. The first character will become the key of a subtable in an "optimised search" table, then the next character a subtable of that, and so on.

For example, `Iron ore` would be contained like this:
```LUA
optimised_search = {
  i = {
    r = {
      o = {
        'Iron ore'
      }
    }
  }
}
```
(note that all of the keys are lowercase).

This will allow us to only need to iterate much smaller tables - we should never need to search through all 6000 recipes at once. This saves on runtime search speed, but with the tradeoff of making `global` _even larger_ than it already is, worsening autosave performance. Only with real-world testing will we be able to determine the correct balance between serialisation performance and search performance.

### Potential complications (the bloat)
To make the searching work as ideally as possible, this subtabling would need to not only do the first few characters, but every combination of `n` characters in the string. This will inevitably bloat global to enormous lengths, so I'm not sure if it can be done without murdering save/load performance.

## Conclusion
This will be a complicated, convoluted, and messy module. It will probably take several iterations to get it right, similar to how the translation module just achieved its near-final form after four complete rewrites. However, the results will be worth it.

## Other notes
- During the creation of the optimised search table, there will be a need for an "include this?" function. For Recipe Book, this will tell the module to not include the object in the search table if it is hidden, according to the player's setting.
- The module will need to support and handle mid-search cancellation and restarts, in case the player types again while the search is being performed.
- After the final form is achieved, I will want to make a standalone version so other mod authors can use this code in their mods, without having to use the event module.
- I'm not sure if this will even work with arabic and asian languages - I will have to do some testing...
- Support for alphabetizing the results will also have to be there.