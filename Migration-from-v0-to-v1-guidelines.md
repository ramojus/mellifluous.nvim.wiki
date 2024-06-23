This wiki page will be relevant when v1 is released, or for people with unstable config

## Color overrides

With [#45](https://github.com/ramojus/mellifluous.nvim/pull/45) color overrides changed from:
```lua
require('mellfiluous').setup({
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
require('mellfiluous').setup({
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

## Rename color_set to colorset
With [#46](https://github.com/ramojus/mellifluous.nvim/pull/46) color set was renamed colorset. Config changed from:
```lua
require('mellfiluous').setup({
    color_set = <colorset_name>
})
```
to:
```lua
require('mellfiluous').setup({
    colorset = <colorset_name>
})
```