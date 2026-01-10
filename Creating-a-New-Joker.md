This section covers the various files and modifications needed to integrate a new joker.

# Design Reminder
Remember: Jokers should generally be simplistic in nature and not have dependencies on other jokers or cards. A good rule of thumb is to align with [LocalThunk's joker design guidelines](https://www.reddit.com/r/balatro/comments/1czo9g0/guidelines_for_joker_design/).

Additionally, you may also wish to reference [Pokermon](https://github.com/InertSteak/Pokermon) for inspiration.

# Implementing a New Joker
This section covers the files to change, best practices, and more. It references **Soft & Wet**'s implementation frequently to serve as an example.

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
The 1x (collection view) and 2x (in-game) directories contain the same folder structure, but at different resolutions. 1x sprites are 71px by 95px and 2x sprites are 142px by 190px.

### Templates
Aseprite templates for each joker type (stand, user, effect) are provided in the `./templates` directory. Subdirectories exist for each of these types and it is recommended to save a *.aseprite file for each joker in the respective subdirectory so it's easier to maintain in the future.

Each joker template has 4 layers:
- **Joker_Foreground** - For any joker art that should overlay all other parts of the card
- **Frame and Joker Label** - For the card frame and the type label
- ** Joker_Background** - For any joker art that should be "within" the card art (i.e. not overlaying the frame and label)
- ** Background ** - UI art for the card background (background art, bezels, decals, etc.)

*** AtlasJoker files
Balatro loads joker art from large atlas files. We organize these based on the Jojo's part the joker belongs to (ex. `AtlasJoker_jojolion`). Data is attached to the joker that dictates which atlas to load from and which sprite index to load (detailed below).

### Configuring New Atlases
If a new Atlas file is needed, be sure to configure `jokersprites.lua` to reference it.

```lua
local joker_basic_atlases = {"jojolion"} -- Add the new part name here
```

**TODO: Document joker_sprite_load.lua **

These atlases are loaded into the game via 2 functions in `./functions/joker_sprite_load.lua`:
- **joker_load_atlas** - Defines the filename prefix to find
- ** joker_get_atlas_string** - Computes the full atlas name based on the joker's sprite data
