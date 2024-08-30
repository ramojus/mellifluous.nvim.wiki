This wiki page will be relevant when v1 is released.

## Changes for `color_overrides` option ([#45](https://github.com/ramojus/mellifluous.nvim/pull/45))
`color_overrides` changed from:
```lua
require('mellifluous').setup({
    <colorset_name> = {
        color_overrides = {
            dark = {
                <new_colors>
            },
            light = {
                <new_colors>
            }
        }
    }
})
```
To:
```lua
require('mellifluous').setup({
    <colorset_name> = {
        color_overrides = {
            dark = {
                bg = function(bg) -- some colorset colors might depend on bg
                    return <new_bg>
                end,
                colors = function(colors)
                    return {
                        <new_colors> -- check "Available colors" section in Readme for colors that can be used and overriden
                    }
                end,
            },
            light = {
                bg = function(bg)
                    return <new_bg>
                end,
                colors = function(colors)
                    return {
                        <new_colors>
                    }
                end,
            }
        }
    }
})
```
Global colorset overrides can also be set - just omit <colorset_name> table.

## Rename of `color_set` to `colorset` ([#46](https://github.com/ramojus/mellifluous.nvim/pull/46))

Color set was renamed colorset. Config changed from:
```lua
require('mellifluous').setup({
    color_set = <colorset_name>
})
```
To:
```lua
require('mellifluous').setup({
    colorset = <colorset_name>
})
```

## Changes in config for styles ([#57](https://github.com/ramojus/mellifluous.nvim/pull/57))

Configurable styles changed from:
```lua
require('mellifluous').setup({
    styles = {
        comments = { italic = true },
        conditionals = {},
        folds = {},
        loops = {},
        functions = {},
        keywords = {},
        strings = {},
        variables = {},
        numbers = {},
        booleans = {},
        properties = {},
        types = {},
        operators = {},
        markup = {
            headings = { bold = true },
        },
    },
})

```
To:
```lua
require('mellifluous').setup({
    styles = {
        main_keywords = {},
        other_keywords = {},
        types = {},
        operators = {},
        strings = {},
        functions = {},
        constants = {},
        comments = { italic = true },
        markup = {
            headings = { bold = true },
        },
        folds = {},
    },
})
```

## Removal of `bg_contrast` option for mellifluous colorset ([#60](https://github.com/ramojus/mellifluous.nvim/pull/60))
This was done in favor of using the new color overrides that allow overriding background before the shades are applied. Config changed from:
```lua
require('mellifluous').setup({
    mellifluous = {
        bg_contrast = <"medium"/"soft"/"hard">
    },
})
```
To:
```lua
require('mellifluous').setup({
    mellifluous = {
        color_overrides = {
            dark = {
                bg = function(bg)
                    -- return bg:darkened(2) -- hard contrast
                    -- return bg -- medium contrast
                    -- return bg:lightened(2) -- soft contrast
                end,
            },
            light = {
                bg = function(bg)
                    -- return bg:lightened(2) -- hard contrast
                    -- return bg -- medium contrast
                    -- return bg:darkened(2) -- soft contrast
                end,
            },
        },
    },
})
```

## Removal of meliora module

For long time users, config changed from:
```lua
require('meliora').setup({ ... })
```
To:
```lua
require('mellifluous').setup({ ... })
```

## Deprecation of `config.neutral` ([#59](https://github.com/ramojus/mellifluous.nvim/pull/59))

Again, for long time users, global option `neutral` was deprecated in favor of colorset specific config. Config changed from:
```lua
require('mellifluous').setup({
    neutral = <true/false>
})
```
To:
```lua
require('mellifluous').setup({
    mellifluous = {
        neutral = <true/false>
    }
})
```