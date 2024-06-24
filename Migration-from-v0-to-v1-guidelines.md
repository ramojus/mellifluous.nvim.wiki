This wiki page will be relevant when v1 is released.

## Changes for `color_overrides` option

With [#45](https://github.com/ramojus/mellifluous.nvim/pull/45) color overrides changed from:
```lua
require('mellifluous').setup({
    <colorset_name> = {
        color_overrides = {
            dark = {
                ...
            },
            light = {
                ...
            }
        }
    }
})
```
to:
```lua
require('mellifluous').setup({
    <colorset_name> = {
        color_overrides = {
            dark = {
                bg = <bg_color>, -- some colorset colors might depend on bg
                colors = function(colors)
                    return {
                        ... -- anything from colors can be used and custom shades can also be set here
                    }
                end,
            },
            light = {
                bg = <bg_color>,
                colors = function(colors)
                    return {
                        ...
                    }
                end,
            }
        }
    }
})
```
Global colorset overrides can also be set - just omit <colorset_name> table.

## Rename of `color_set` to `colorset`

With [#46](https://github.com/ramojus/mellifluous.nvim/pull/46) color set was renamed colorset. Config changed from:
```lua
require('mellifluous').setup({
    color_set = <colorset_name>
})
```
to:
```lua
require('mellifluous').setup({
    colorset = <colorset_name>
})
```

## Removal of meliora module

For people who have been using this colorscheme for a long time, config changed from:
```lua
require('meliora').setup({ ... })
```
to:
```lua
require('mellifluous').setup({ ... })
```