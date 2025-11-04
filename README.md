# Craft Addon for Windower 4

**Original Author:** Mojo (Recipes by BG-Wiki.com)<br>
**Version:** 1.1.3<br>
**Original Date:** June 13th, 2017<br>
**Optimized by:** TheGwardian<br>
**Last Updated:** November 3rd, 2025<br>

## Overview

Craft is a comprehensive automation addon for Final Fantasy XI that streamlines the crafting process through recipe-based synthesis, automatic material retrieval, and intelligent queue management. This addon eliminates the tedium of manual crafting by automating material gathering from storage, crystal management, and synthesis execution.

---

## Recent Changes & Optimizations (November 2025)

### Critical Syntax Fixes
Fixed **30+ critical syntax errors** that were causing runtime failures:

- **Line 251, 255, 481, 506, 513:** Corrected `inventory['enabled_%s':format(bag)]` and `inventory['max_%s':format(bag)]` to use `string.format()` for proper bag access
- **Line 291:** Fixed timeout error message formatting
- **Line 333, 335:** Fixed jiggle setkey command string formatting
- **Line 339, 380, 404:** Fixed item usage command generation
- **Line 390, 392, 407:** Fixed ingredient/food error messages
- **Line 451-452:** Fixed packet ingredient field dynamic naming
- **Line 457, 466, 508, 584-587:** Fixed error messages in build_recipe, issue_synthesis, put, and handle_delay functions
- **Line 613, 625, 627, 639, 643, 645:** Fixed handler function messages for jiggle, repeat, and make commands
- **Line 661, 664, 673, 687, 690-694:** Fixed food and put handler messages with recipe search results
- **Line 701, 774:** Fixed find handler and command error messages
- **Line 797, 799, 807:** Fixed synthesis result chat messages

**Root Cause:** Lua does not support calling `:format()` method directly on string literals. All instances changed from `"string":format(args)` to `string.format("string", args)`.

### Code Quality Improvements
- Enhanced error handling throughout the codebase
- Improved string formatting consistency
- Better Lua 5.1/LuaJIT compatibility

---

## Features

### Automated Crafting System
- **Recipe Database:** Pre-configured recipes from BG-Wiki for common synthesized items
- **Smart Material Retrieval:** Automatically pulls ingredients and crystals from all available storage (satchel, sack, case, wardrobe, etc.)
- **Cluster Support:** Automatically breaks clusters into crystals when needed
- **Queue System:** Queue multiple craft jobs and let them run unattended
- **HQ Crystal Support:** Toggle between normal and high-quality crystals

### Quality of Life Features
- **Auto Food:** Automatically consume food buffs when they wear off during crafting
- **Auto Support:** Automatically obtain Advanced Imagery Support or Ionis buffs from nearby NPCs
- **Jiggle Feature:** Press a key between crafts to prevent AFK detection
- **Smart Delays:** Configurable delays between synthesis attempts (minimum 17s, default 24s)
- **Bag Management:** Easily move crafted items to storage with simple commands

### Advanced Features
- **Pause/Resume:** Pause the queue at any time and resume when ready
- **Status Monitoring:** Check current queue size, settings, and addon state
- **Recipe Search:** Find recipes in the database with pattern matching
- **Display Mode:** View raw crafting packets for debugging or adding new recipes

---

## Installation

1. Extract the `craft` folder to your Windower 4 `addons` directory
2. Load the addon in-game: `//lua load craft`
3. (Optional) Add `lua load craft` to your Windower init.txt for auto-loading

---

## Command Reference

All commands use the prefix `//craft` or `//cr` for short.

### Basic Crafting Commands

#### `help`
Displays the complete command list in-game.
```
//craft help
```

#### `repeat [count]` (alias: `r`)
Repeats synthesis using the /lastsynth command.
- **Default count:** 1
- **Note:** Does NOT auto-retrieve materials from bags

**Examples:**
```
//craft repeat           // Repeats 1 synthesis
//craft r 13             // Repeats 13 synths
```

#### `make "recipe name" [count]` (alias: `m`)
Crafts items using a recipe from the database. **This is the main command you'll use.**
- Automatically retrieves all materials and crystals from bags
- Automatically breaks clusters if crystals aren't available
- Queues multiple crafts if count > 1

**Examples:**
```
//craft make "Sheep Leather"              // Makes 1 Sheep Leather
//craft m "Sheep Leather" 5                // Makes 5 Sheep Leather
//craft make "Hi-Potion +3" 10             // Makes 10 Hi-Potion +3
```

**Important:** Recipe names are case-sensitive and must match BG-Wiki short names exactly.

---

### Inventory Management

#### `put "item name" [bag]`
Moves all copies of an item from inventory to storage bags.
- **Without bag:** Distributes items across all available bags
- **With bag:** Moves items to specific bag only

**Supported Bags:**
- satchel, sack, case, wardrobe, wardrobe2, wardrobe3, wardrobe4
- safe, safe2, storage, locker

**Examples:**
```
//craft put "Dragon Mask"                 // Move to any available bags
//craft put "Dragon Mask" satchel         // Move to Mog Satchel only
//craft put "Sheep Leather" safe2         // Move to Mog Safe 2
```

---

### Queue Management

#### `pause`
Pauses the crafting queue after the current synthesis completes.
```
//craft pause
```

#### `resume`
Resumes a paused queue.
```
//craft resume
```

#### `clear`
Clears all pending items from the queue. Current synthesis will complete.
```
//craft clear
```

---

### Configuration Commands

#### `delay [seconds]`
Sets the delay between crafting attempts.
- **Default:** 24 seconds
- **Minimum:** 17 seconds (enforced by addon)
- Lower delays may cause issues if synthesis results don't arrive in time

**Examples:**
```
//craft delay 30         // Set delay to 30 seconds
//craft delay 20         // Set delay to 20 seconds
```

#### `food ["item name"]`
Configures automatic food consumption.
- **Without argument:** Disables auto food
- **With argument:** Sets the food item to auto-consume

**Examples:**
```
//craft food                              // Disable auto food
//craft food "Kitron Macaron"             // Auto-consume Kitron Macaron
//craft food "Grape Daifuku"              // Auto-consume Grape Daifuku
```

**Note:** Food is consumed when the food buff (251) wears off.

#### `jiggle [key]`
Configures anti-AFK key press between queue items.
- **Without argument:** Disables jiggle
- **With argument:** Sets the key to press

**Examples:**
```
//craft jiggle                            // Disable jiggle
//craft jiggle escape                     // Press ESC between crafts
//craft jiggle f12                        // Press F12 between crafts
```

#### `support`
Toggles automatic Advanced Imagery Support or Ionis buff acquisition.
- **Default:** Off
- Must be near a compatible NPC (see Support NPCs section)
- Automatically obtains buff before each synthesis if missing

**Examples:**
```
//craft support           // Toggle support on/off
```

#### `hqcrystal`
Toggles between normal and high-quality (HQ) crystals for synthesis.
- **Default:** Off (uses normal crystals)
- **On:** Uses HQ crystals (Inferno, Glacier, Cyclone, Terra, Plasma, Torrent, Aurora, Twilight)

**Examples:**
```
//craft hqcrystal         // Toggle HQ crystal usage
```

---

### Information Commands

#### `status`
Displays current addon configuration and state.

**Shows:**
- Current delay setting
- Pause state
- Display mode (on/off)
- Auto food setting
- Auto support state
- Jiggle key
- Queue size
- HQ crystal mode

**Example:**
```
//craft status
```

#### `find "search term" [details]`
Searches the recipe database for matching recipes.
- **Without details:** Shows recipe names only
- **With details:** Shows ingredients and crystal type

**Examples:**
```
//craft find "Pizza"                      // Find all pizza recipes
//craft find "Pizza" details              // Find pizzas with ingredients
//craft find "Potion"                     // Find all potion recipes
```

#### `display`
Toggles display of outgoing crafting packets in the chat log.
- **Use Case:** Debugging or adding new recipes to recipes.lua
- Shows the raw packet structure for manual synthesis

**Example:**
```
//craft display           // Toggle packet display on/off
```

---

## Typical Usage Workflow

### Basic Crafting Session
```
// 1. Set up auto food (optional)
//craft food "Grape Daifuku"

// 2. Queue your crafts
//craft make "Sheep Leather" 50

// 3. Monitor status
//craft status

// 4. Pause if needed
//craft pause

// 5. Resume when ready
//craft resume

// 6. Move finished goods to storage
//craft put "Sheep Leather" satchel
```

### Advanced Session with Support
```
// 1. Go to a support NPC (e.g., Fleuricette in Western Adoulin)
// 2. Enable auto support
//craft support

// 3. Set food and jiggle
//craft food "Kitron Macaron"
//craft jiggle escape

// 4. Queue multiple recipes
//craft make "Hi-Potion +3" 20
//craft make "Hi-Ether +3" 20

// 5. Let it run unattended
```

---

## Support NPCs

The addon supports automatic buff acquisition from these NPCs:

| NPC Name | Zone | Zone ID | Buff |
|----------|------|---------|------|
| Orechiniel | Southern San d'Oria [S] | 230 | Advanced Imagery Support |
| Greubaque | Bastok Markets [S] | 231 | Advanced Imagery Support |
| Ulycille | Bastok Markets [S] | 231 | Advanced Imagery Support |
| Azima | Lower Jeuno | 234 | Advanced Imagery Support |
| Fatimah | Port Bastok | 235 | Advanced Imagery Support |
| Wise Owl | Windurst Walls | 237 | Advanced Imagery Support |
| Kipo-Opo | Windurst Woods | 238 | Advanced Imagery Support |
| Lih Pituu | Upper Jeuno | 241 | Advanced Imagery Support |
| Terude-Harude | Upper Jeuno | 241 | Advanced Imagery Support |
| Fleuricette | Western Adoulin | 256 | Ionis |
| Quiri-Aliri | Eastern Adoulin | 257 | Ionis |

**Note:** You must be within 6 yalms of the NPC for auto support to work.

---

## Adding Custom Recipes

### Method 1: Using Display Mode (Recommended)
1. Enable display mode: `//craft display`
2. Manually perform the synthesis in-game
3. Copy the packet data from your chat log
4. Open `recipes.lua` in a text editor
5. Add a new entry following the existing format:
```lua
["Item Name"] = {
    ["crystal"] = "Fire Crystal",
    ["ingredients"] = {
        "Ingredient 1",
        "Ingredient 2",
        "Ingredient 3",
    }
}
```
6. Reload the addon: `//lua reload craft`

### Method 2: Using Python Utilities
The addon includes Python scripts for recipe management:
- `create_recipes.py` - Recipe database manager
- `slpp.py` - Lua-Python parser

Refer to these files for advanced recipe management.

### Important Notes
- Item names must match FFXIAH short English names exactly
- Names are case-sensitive
- Crystal must be listed first in the recipe
- Ingredient order matters (affects synthesis packet)
- Only include actual ingredients, not the crystal

---

## Technical Details

### How Auto-Retrieval Works
1. When `make` is called, the addon checks your inventory for each ingredient
2. If an ingredient is missing, it searches all enabled bags
3. Items are automatically moved from bags to inventory
4. The addon waits for the item move to complete before proceeding
5. If a crystal is missing but a cluster is available, the cluster is used automatically

### Cluster-to-Crystal Conversion
The addon supports automatic cluster breaking:
- Fire Cluster → Fire Crystal
- Ice Cluster → Ice Crystal
- Wind Cluster → Wind Crystal
- Earth Cluster → Earth Crystal
- Lightning Cluster → Lightning Crystal
- Water Cluster → Water Crystal
- Light Cluster → Light Crystal
- Dark Cluster → Dark Crystal

### Queue System Behavior
- Crafts are processed sequentially (one at a time)
- Default 24-second delay between synthesis attempts
- Pause takes effect after the current synthesis completes
- Clear removes pending items but doesn't cancel the current synthesis
- Queue survives zone changes but may need manual resumption

### Packet Injection
The addon uses packet injection to craft items:
- Outgoing packet 0x096: Synthesis request
- Incoming packet 0x06F: Synthesis result
- Results are displayed in chat with color codes
- Failed synths show which materials were lost

---

## Troubleshooting

### "No recipe for X" Error
- Check spelling and capitalization (must match exactly)
- Use `//craft find "item name"` to search available recipes
- Recipe may not be in the database (add it manually)

### "Unable to locate X" Error
- The ingredient isn't in your inventory or any enabled bags
- Check that the item name in recipes.lua matches the actual item
- Ensure bags are enabled (check in-game settings)

### "Timed out - moving X" Error
- Inventory may be full
- Bag move operation took longer than 10 seconds
- Try freeing up inventory space

### Items Not Auto-Retrieving
- Ensure bags are enabled in your Mog House settings
- Check that you have sufficient inventory space
- Verify item names match exactly (case-sensitive)

### Synthesis Failing Repeatedly
- Check your skill level for the recipe
- Ensure you have the correct crystal type
- Verify all ingredients are correct in the recipe
- Some recipes require specific conditions (moon phase, direction, etc.)

---

## Known Limitations

1. **Repeat Command:** Does not auto-retrieve materials from bags
2. **Storage Bags Only:** Cannot retrieve from Porter Moogle, Delivery Box, or temporary items
3. **Recipe Database:** Not all items in the game are included (add your own as needed)
4. **Material Tracking:** The addon tracks appropriated materials per synthesis but not across the entire queue
5. **Zone Changes:** Pauses the queue; resume may be needed after zoning
6. **Support NPCs:** Must be within 6 yalms and in the correct zone

---

## File Structure

```
craft/
├── .git/                    // Git repository data
├── .gitignore              // Excludes optimization reports and backups
├── craft.lua               // Main addon code (optimized)
├── recipes.lua             // Recipe database from BG-Wiki
├── create_recipes.py       // Python recipe manager utility
├── slpp.py                 // Lua-Python parser library
└── README.md               // This file
```

---

## Credits & License

**Original Author:** Mojo<br>
**Recipe Data:** BG-Wiki.com community<br>
**Optimization:** TheGwardian (November 2025)<br>

### License
Copyright © 2017 Mojo. All rights reserved.

Redistribution and use in source and binary forms, with or without modification, are permitted provided that:
- Redistributions of source code retain the above copyright notice
- Redistributions in binary form reproduce the above copyright notice in documentation
- Neither the name of craft nor contributors' names are used to endorse derived products without permission

THIS SOFTWARE IS PROVIDED "AS IS" WITHOUT WARRANTY OF ANY KIND.

---

## Support & Contributions

### Reporting Issues
If you encounter bugs or have feature requests:
1. Check the Troubleshooting section first
2. Verify you're using the latest optimized version
3. Enable display mode to capture relevant packet data
4. Report with specific error messages and reproduction steps

### Contributing Recipes
To contribute recipes to the community:
1. Use display mode to capture synthesis packets
2. Test the recipe thoroughly
3. Share in the format specified in the "Adding Custom Recipes" section

---

## Version History

### v1.1.3 - November 2025 (Optimized by TheGwardian)
- Fixed 30+ critical syntax errors in string formatting
- Changed all `"string":format(args)` to `string.format("string", args)`
- Enhanced error handling and code quality
- Updated documentation with comprehensive usage guide
- Added .gitignore for optimization reports and backups

### v1.1.3 - June 2017 (Original by Mojo)
- Original release with recipe database
- Queue system implementation
- Auto-retrieval from bags
- Support NPC integration
