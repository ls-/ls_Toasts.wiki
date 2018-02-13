Every skin is defined by a table that contains skin's name, ID of a skin that should be used as a template and references to the toast's regions and their properties.

# The Basics

Here's an example of a skin table with all the possible entries.

```Lua
local skinTable = {
  name = "skinName",
  template = "anotherSkinID",
  border = {...},
  title = {...},
  text = {...},
  bonus = {...},
  dragon = {...},
  icon = {...},
  icon_border = {...},
  icon_highlight = {...},
  icon_text_1 = {...},
  icon_text_2 = {...},
  skull = {...},
  slot = {...},
  bg = {...},
  },
}
```

The only mandatory field is `name`. `template`, if not defined or another skin's ID is invalid, will be set to "default", which means that the default skin will be used as the template. Other entries, if not defined, will be copied from the template skin table.

# The Details

## name

- `string`, _required_

```Lua
name = "skinName"
```

## template

The ID of a skin that should be used as a template. Defaults to "default"

- `string`, _optional_

```Lua
template = "anotherSkinID"
```

## border

- `table`, _optional_
  - **color** - `table`, _optional_
    - The default colour
  - **offset** - `number`, _optional_
    - Indicates how far the border is offset from or inset in the toast
  - **size** - `number`, _optional_
    - The size
  - **texture** - `string`, `table`, _optional_
    - The texture. A string will be passed to `:SetTexture` method, a table will be unpacked and passed to `:SetColorTexture` method

```Lua
-- defaults
border = {
  color = {1, 1, 1},
  offset = -6,
  size = 16,
  texture = "Interface\\AddOns\\ls_Toasts\\assets\\toast-border",
}
```

## title

The upper text

- `table`, _optional_
  - **color** - `table`, _optional_
    - The default colour
  - **flags** - `string`, _optional_
    - Font flags that will be passed to `:SetFont` method as the third argument
  - **shadow** - `boolean`, _optional_
    - Toggles the text shadow

```Lua
-- defaults
title = {
    color = {1, 0.82, 0},
    flags = "",
    shadow = true,
}
```

## text

The lower text

- `table`, _optional_
  - **color** - `table`, _optional_
    - The default colour
  - **flags** - `string`, _optional_
    - Font flags that will be passed to `:SetFont` method as the third argument
  - **shadow** - `boolean`, _optional_
    - Toggles the text shadow

```Lua
-- defaults
text = {
    color = {1, 1, 1},
    flags = "",
    shadow = true,
}
```

## bonus

The texture that is used as the bonus completion indicator in scenarios

- `table`, _optional_
  - **hidden** - `boolean`, _optional_
    - If true, the texture will be permanently hidden

```Lua
-- defaults
bonus = {
    hidden = false,
}
```

## dragon

The texture that is used as the legendary item indicator

- `table`, _optional_
  - **hidden** - `boolean`, _optional_
    - If true, the texture will be permanently hidden

```Lua
-- defaults
dragon = {
    hidden = false,
}
```

## icon

- `table`, _optional_
  - **tex_coords** - `table`, _optional_
    - Arguments passed to `:SetTexCoord` method

```Lua
-- defaults
icon = {
    tex_coords = {4 / 64, 60 / 64, 4 / 64, 60 / 64},
}
```

## icon_border

- `table`, _optional_
  - **color** - `table`, _optional_
    - The default colour
  - **offset** - `number`, _optional_
    - Indicates how far the border is offset from or inset in the icon
  - **size** - `number`, _optional_
    - The size
  - **texture** - `string`, `table`, _optional_
    - The texture. A string will be passed to `:SetTexture` method, a table will be unpacked and passed to `:SetColorTexture` method

```Lua
-- defaults
icon_border = {
  color = {1, 1, 1},
  offset = -4,
  size = 16,
  texture = "Interface\\AddOns\\ls_Toasts\\assets\\icon-border",
}
```

## icon_highlight

The texture that is used as the quest item indicator

- `table`, _optional_
  - **hidden** - `boolean`, _optional_
    - If true, the texture will be permanently hidden
  - **tex_coords** - `table`, _optional_
    - Arguments passed to `:SetTexCoord` method
  - **texture** - `string`, `table`, _optional_
    - The texture. A string will be passed to `:SetTexture` method, a table will be unpacked and passed to `:SetColorTexture` method

```Lua
-- defaults
icon_highlight = {
    hidden = false,
    tex_coords = {4 / 64, 60 / 64, 4 / 64, 60 / 64},
    texture = "Interface\\ContainerFrame\\UI-Icon-QuestBorder",
}
```

## icon_text_1

The icon's lower text

- `table`, _optional_
  - **color** - `table`, _optional_
    - The default colour
  - **flags** - `string`, _optional_
    - Font flags that will be passed to `:SetFont` method as the third argument
  - **shadow** - `boolean`, _optional_
    - Toggles the text shadow

```Lua
-- defaults
icon_text_1 = {
    color = {1, 1, 1},
    flags = "THINOUTLINE",
    shadow = false,
}
```

## icon_text_2

The icon's upper text

- `table`, _optional_
  - **color** - `table`, _optional_
    - The default colour
  - **flags** - `string`, _optional_
    - Font flags that will be passed to `:SetFont` method as the third argument
  - **shadow** - `boolean`, _optional_
    - Toggles the text shadow

```Lua
-- defaults
icon_text_2 = {
    color = {1, 1, 1},
    flags = "THINOUTLINE",
    shadow = false,
}
```

## skull

The texture that is used as the heroic difficulty indicator

- `table`, _optional_
  - **hidden** - `boolean`, _optional_
    - If true, the texture will be permanently hidden

```Lua
-- defaults
skull = {
    hidden = false,
}
```

## slot

The small frames that are used to display additional rewards

- `table`, _optional_
  - **mask** - `string`, _optional_
    - The mask applied to the slot's icon
  - **tex_coords** - `table`, _optional_
    - Arguments passed to `:SetTexCoord` method of the slot's icon
  - **texture** - `string`, _optional_
    - The border texture

```Lua
-- defaults
slot = {
    mask = "Interface\\CHARACTERFRAME\\TempPortraitAlphaMaskSmall",
    tex_coords = {28 / 128, 100 / 128, 28 / 128, 100 / 128},
    texture = "Interface\\AddOns\\ls_Toasts\\assets\\slot-border",
},
```

## bg

The background texture

- `table`, _optional_
  - **alliance** - `table`, _optional_
    - **texture** - `string`, `table`, _optional_
      - The texture. A string will be passed to `:SetTexture` method, a table will be unpacked and passed to `:SetColorTexture` method
  - **archaeology** - `table`, _optional_
    - **texture** - `string`, `table`, _optional_
      - The texture. A string will be passed to `:SetTexture` method, a table will be unpacked and passed to `:SetColorTexture` method
  - **collection** - `table`, _optional_
    - **texture** - `string`, `table`, _optional_
      - The texture. A string will be passed to `:SetTexture` method, a table will be unpacked and passed to `:SetColorTexture` method
  - **default** - `table`, _optional_
    - **texture** - `string`, `table`, _optional_
      - The texture. A string will be passed to `:SetTexture` method, a table will be unpacked and passed to `:SetColorTexture` method
  - **dungeon** - `table`, _optional_
    - **texture** - `string`, `table`, _optional_
      - The texture. A string will be passed to `:SetTexture` method, a table will be unpacked and passed to `:SetColorTexture` method
  - **horde** - `table`, _optional_
    - **texture** - `string`, `table`, _optional_
      - The texture. A string will be passed to `:SetTexture` method, a table will be unpacked and passed to `:SetColorTexture` method
  - **legendary** - `table`, _optional_
    - **texture** - `string`, `table`, _optional_
      - The texture. A string will be passed to `:SetTexture` method, a table will be unpacked and passed to `:SetColorTexture` method
  - **legion** - `table`, _optional_
    - **texture** - `string`, `table`, _optional_
      - The texture. A string will be passed to `:SetTexture` method, a table will be unpacked and passed to `:SetColorTexture` method
  - **recipe** - `table`, _optional_
    - **texture** - `string`, `table`, _optional_
      - The texture. A string will be passed to `:SetTexture` method, a table will be unpacked and passed to `:SetColorTexture` method
  - **store** - `table`, _optional_
    - **texture** - `string`, `table`, _optional_
      - The texture. A string will be passed to `:SetTexture` method, a table will be unpacked and passed to `:SetColorTexture` method
  - **transmog** - `table`, _optional_
    - **texture** - `string`, `table`, _optional_
      - The texture. A string will be passed to `:SetTexture` method, a table will be unpacked and passed to `:SetColorTexture` method
  - **upgrade** - `table`, _optional_
    - **texture** - `string`, `table`, _optional_
      - The texture. A string will be passed to `:SetTexture` method, a table will be unpacked and passed to `:SetColorTexture` method
  - **worldquest** - `table`, _optional_
    - **texture** - `string`, `table`, _optional_
      - The texture. A string will be passed to `:SetTexture` method, a table will be unpacked and passed to `:SetColorTexture` method

```Lua
-- defaults
bg = {
    alliance = {
        texture = "Interface\\AddOns\\ls_Toasts\\assets\\toast-bg-alliance",
    },
    archaeology = {
        texture = "Interface\\AddOns\\ls_Toasts\\assets\\toast-bg-archaeology",
    },
    collection = {
        texture = "Interface\\AddOns\\ls_Toasts\\assets\\toast-bg-collection",
    },
    default = {
        texture = "Interface\\AddOns\\ls_Toasts\\assets\\toast-bg-default",
    },
    dungeon = {
        texture = "Interface\\AddOns\\ls_Toasts\\assets\\toast-bg-dungeon",
    },
    horde = {
        texture = "Interface\\AddOns\\ls_Toasts\\assets\\toast-bg-horde",
    },
    legendary = {
        texture = "Interface\\AddOns\\ls_Toasts\\assets\\toast-bg-legendary",
    },
    legion = {
        texture = "Interface\\AddOns\\ls_Toasts\\assets\\toast-bg-legion",
    },
    recipe = {
        texture = "Interface\\AddOns\\ls_Toasts\\assets\\toast-bg-recipe",
    },
    store = {
        texture = "Interface\\AddOns\\ls_Toasts\\assets\\toast-bg-store",
    },
    transmog = {
        texture = "Interface\\AddOns\\ls_Toasts\\assets\\toast-bg-transmog",
    },
    upgrade = {
        texture = "Interface\\AddOns\\ls_Toasts\\assets\\toast-bg-upgrade",
    },
    worldquest = {
        texture = "Interface\\AddOns\\ls_Toasts\\assets\\toast-bg-worldquest",
    },
}
```