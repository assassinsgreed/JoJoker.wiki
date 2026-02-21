This section covers the various files and modifications needed to integrate a new joker.

# Design Reminder
Remember: Jokers should generally be simplistic in nature and not have dependencies on other jokers or cards. A good rule of thumb is to align with [LocalThunk's joker design guidelines](https://www.reddit.com/r/balatro/comments/1czo9g0/guidelines_for_joker_design/).

Additionally, you may also wish to reference [Pokermon](https://github.com/InertSteak/Pokermon) for inspiration.

# Implementing a New Joker
This section covers the files to change, best practices, and more. It references **Soft & Wet**'s implementation frequently to serve as an example.

## Joker Definition
### Joker definition
All joker definitions are stored under the `./jokers` directory. It's recommended to organize jokers by their type (stand, user, effect) and the part they belong to (ex. `stands_jojolion.lua` to make them easier to maintain.

Remember, it may be easiest to validate a joker is working as expected by writing Balatest tests for it (see Writing Unit Tests).

At a minimum, jokers should supply the following data, but more can be configured. It's recommended to look at Pokermon, as well as these resources for [code snippets](https://github.com/nh6574/VanillaRemade/wiki) and [context definitions](https://github.com/Steamodded/smods/wiki/Calculate-Functions#contexts) as an example of what's possible.

Soft & Wet is used as an example:

```lua
local soft_and_wet = {
    name = "soft_and_wet", -- The snake_case name used when loading sprites, localization, and JokerDisplay
    pos = { x = 0, y = 0 }, -- Index in spritesheet
    rarity = 2, -- 0 = Common, 1 = Uncommon, 2 = Rare, 3 = Legendary
    cost = 4, -- Gold cost
    jtype = "Stand", -- Joker type (Stand, User, Effect). Used for some card effects, and also for filtering out values disabled in config.lua
    jclass = "Close Range", -- Optional Joker class (Close Range, Long Range, Automatic
    part = "jojolion", -- Part the Joker is from. See config.lua for valid values
    blueprint_compat = false, -- Whether the joker is compatible with blueprint
    config = { extra = { mult = 0, mult_mod = 8 } }, -- Configuration for how the joker behaves (in this case, starts with 0 mult but increases by 8)
    loc_vars = function(self, info_queue, center) -- Variables exposed to the calculate function below
     -- Extra logic can be performed here
     return {vars = {center.ability.extra.mult, center.ability.extra.mult_mod}}
   end,
    calculate = function(self, card, context) -- Code for how the joker works
        local m_count = 0

        -- Apply mult
        if context.cardarea == G.jokers and context.before and not context.blueprint then
            local enhanced = {}
            local mult_centers = {
                [G.P_CENTERS.m_mult] = true,
                [G.P_CENTERS.m_wild] = true,
                [G.P_CENTERS.m_bonus] = true,
                [G.P_CENTERS.m_stone] = true,
                [G.P_CENTERS.m_steel] = true,
                [G.P_CENTERS.m_glass] = true,
                [G.P_CENTERS.m_gold] = true,
                [G.P_CENTERS.m_lucky] = true,
            }
            for k,v in ipairs(context.scoring_hand) do
                if v.config.center ~= G.P_CENTERS.c_base and not v.debuff and not v.vampired then
                    enhanced[#enhanced+1] = v
                    v.vampired = true
                    
                    if mult_centers[v.config.center] then
                        m_count = m_count + 1
                    end
                    v:set_ability(G.P_CENTERS.c_base, nil, true)
                    G.E_MANAGER:add_event(Event({
                        func = function()
                            v.vampired = nil
                            return true
                        end
                    }))
                end
            end

            if #enhanced > 0 and m_count > 0 then
                card.ability.extra.mult = card.ability.extra.mult + card.ability.extra.mult_mod * m_count
            end
            sendDebugMessage("Soft & Wet removed " .. #enhanced .. " enhancements. Mult is now " .. card.ability.extra.mult)
        end

        -- Sound effect
        if context.cardarea == G.jokers and context.scoring_hand then
            if context.joker_main then
                return {
                    message = localize{type = 'variable', key = 'a_mult', vars = {card.ability.extra.mult}},
                    colour = G.C.MULT,
                    mult_mod = card.ability.extra.mult
                }
            end
        end
    end
}
```

Each joker file must include a return statement including all jokers that you want to have enabled in game.

```lua
return {
    name = "Jojolion Stands Jokers",
    list = { soft_and_wet },
}
```

### Joker localization
Localization strings for jokers are found in `./localization/{locale key}.lua`. All strings **must** be put under the `descriptions > Joker` objects (casing and organization are important), under a key named `j_jojoker_{joker lookup key}` (ex. `j_jojoker_soft_and_wet`).

Both the joker's name and description can be configured. Note that any variables exposed via the joker description's `loc_vars` key can be referenced by index here. In Soft & Wet's case, `#1#` represents the first var (current mult) and `#2#` represents the second (mult modifier).

```lua
descriptions = {
        Joker = {
            j_jojoker_soft_and_wet = {
                name = "Soft & Wet",
                text = {
                    "Removes scoring card enhancements.",
                    "Gain {C:mult}+#2#{} mult for each.",
                    "{C:inactive}(Currently {C:mult}+#1#{C:inactive} Mult)"
                }
            }
        },
```

#### Localized Names
Jojoker supports a config setting to use localized names (wherever it is possible, such as stands and some characters). To support this, define a new entry in localization files like the following. Both the name and description must be provided (even if the description doesn't change).

```lua
j_jojoker_crazy_diamond = {
    name = "Crazy Diamond",
    text = {
        "Each scored {C:diamonds}Diamond{} card",
        "gives {C:mult}+#1#{}.",
   }
},
j_jojoker_crazy_diamond_alt = { -- Same key, with _alt appended
    name = "Shining Diamond",   -- Localized name
    text = {  -- (Most likely) same description
        "Each scored {C:diamonds}Diamond{} card",
        "gives {C:mult}+#1#{}.",
    }
},
```

Then, in the joker definition's `loc_vars`, return the key based on the config setting:

```lua
loc_vars = function(self, info_queue, center)
return {
    vars = {center.ability.extra.mult},
    key = jojoker_config.use_localized_names and self.key..'_alt' or self.key
}
```

### Joker Order
We can define the order jokers are shown in the collection view by modifying the `./functions/joker_order.lua` file, by referencing the joker key:

```lua
jojoker.joker_order = {
    -- Others

    -- Part 8: Jojolion
    "soft_and_wet",
    -- Others
}
```

The order should always be first by class (Character, Effect, Stands, then Other), then ordered alphabetically within each class. The joker's part is not used in sorting. For example, Wamuu in Characters should appear before Higashikata House in Effects. This makes the collection easier to reference.

## JokerDisplay
We should strive to have JokerDisplay implementations for all new jokers that benefit from having it. These can be configured in `./jokerdisplay`. It is recommended to have a file for each Jojo's part, to make it easier to maintain.

Jokers are defined with the `j_jojoker_{joker key}` format (ex. `j_jojoker_soft_and_wet`) and are configured similarly to the localization strings:

```lua
jd_def["j_jojoker_soft_and_wet"] = {
    text = {
        { text = "+", colour = G.C.MULT },
        { ref_table = "card.ability.extra", ref_value = "mult", retrigger_type = "mult",  colour = G.C.MULT },
    }
}
```

## Card Art
All card art is collected under the `./assets/` directory. Each file is explained in detail below.

```
assets
  \- 1x
      \- templates
          \- effects
          \- stands
              \- your_stand_joker.aseprite
          \- users
      \- AtlasJokers_{part}.png
   \- 2x
```

### 1x and 2x Directories
The 1x (mobile) and 2x (PC/console) directories contain the same folder structure, but at different resolutions. 1x sprites are 71px by 95px and 2x sprites are 142px by 190px.

### Templates
Aseprite templates for each joker type (stand, user, effect) are provided in the `./templates` directory. Subdirectories exist for each of these types and it is recommended to save a *.aseprite file for each joker in the respective subdirectory so it's easier to maintain in the future.

Each joker template has 4 layers:
- **Joker_Foreground** - For any joker art that should overlay all other parts of the card (this should only be used for legendary jokers)
- **Frame and Joker Label** - For the card frame and the type label
- **Joker_Background** - For any joker art that should be "within" the card art (i.e. not overlaying the frame and label)
- **Background ** - UI art for the card background (background art, bezels, decals, etc.)

### AtlasJoker_* files
Balatro loads joker art from large atlas files. We organize these based on the Jojo's part the joker belongs to (ex. `AtlasJoker_jojolion`). Data is attached to the joker that dictates which atlas to load from and which sprite index to load (detailed below).

### Configuring New Atlases
If a new Atlas file is needed, be sure to configure `jokersprites.lua` to reference it.

```lua
local joker_basic_atlases = {"jojolion"} -- Add the new part name here
```

These atlases are loaded into the game via 2 functions in `./functions/joker_sprite_load.lua`:
- **joker_load_atlas** - Defines the filename prefix to find
- ** joker_get_atlas_string** - Computes the full atlas name based on the joker's sprite data

### Configuring Jokers to load art data
All new jokers need to be added to the `JokerSprites` collection in `joker_sprite_load.lua`. This defines the joker by it's common key, the atlas to load from, and the position within the atlas to load:

```lua
JokerSprites = {
    lookup = {}, -- Currently unused
    list = {
        {name = "soft_and_wet", base = {pos = {x = 0, y = 0}}, part_atlas = "jojolion" },
    }
}
```

## Testing
All new jokers **must** have Balatest tests written for them (see Writing Unit Tests). This will also make development much easier!

If a new test file is created, be sure to update `jojoker.lua` to load it. Note the second paranethesis; this is important so the test definitions are invoked and made accessible to Balatest when the game runs.

```lua
-- Load tests
if Balatest then
    SMODS.load_file('tests/jokers/golden_wind_tests.lua')()
end
```
