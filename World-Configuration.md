# World Configuration

Each world has its own configuration file at `plugins/Oh_the_dungeons_youll_go/worlds/<world_name>.yml`. These files control which dungeon types spawn in that world and how they behave.

> You can also edit all of these settings through the in-game GUI with `/otd`.

---

## Roguelike Dungeons (`roguelike`)

| Setting | Type | Default | Description |
| :--- | :--- | :--- | :--- |
| `biomeExclusions` | List | `[]` | Biomes where this dungeon should **not** generate. |
| `doNaturalSpawn` | Boolean | `false` | Whether these dungeons generate automatically in new chunks. |
| `encase` | Boolean | `true` | Defines if the dungeon should be surrounded / encased with solid blocks. |
| `generous` | Boolean | `true` | More "generous" loot generation |
| `looting` | Double | `0.0` | Loot multiplier. Increasing this will give you more / better loot. |
| `lowerLimit` | Integer | `60` | Minimum Y-level for generation |
| `upperLimit` | Integer | `100` | Maximum Y-level for  generation |
| `random` | Boolean | `false` | Randomize some dungeon features |
| `builtinLoot` | Boolean | `true` | Use the plugin's built-in loot tables. Set to `false` to **only** use custom loot. |

### Themes (`roguelike.themes`)

Toggle individual themes for Roguelike dungeons:

| Theme | Default |
| :--- | :--- |
| `forest` | `true` |
| `house` | `true` |
| `desert` | `true` |
| `bunker` | `true` |
| `jungle` | `true` |
| `swamp` | `true` |
| `mountain` | `true` |
| `mesa` | `true` |
| `ice` | `true` |
| `ruin` | `true` |
| `rare` | `true` |

### Custom Loot (`roguelike.loots`)

You can add custom loot items to Roguelike dungeons. Each entry has:

| Property | Type | Description |
| :--- | :--- | :--- |
| `itemStackString` | String | Serialized Bukkit ItemStack (will be changed soon) |
| `weight` | Integer | How likely this item is to appear. Higher = more common. |
| `min` | Integer | Minimum stack size. |
| `max` | Integer | Maximum stack size. |
| `level` | Integer | Dungeon level this loot appears on. Each "floor" in a roguelike dungeon is a "level". |

**Example:**
```yaml
loots:
  - itemStackString: |
      item:
        ==: org.bukkit.inventory.ItemStack
        type: DIAMOND_SWORD
    weight: 10
    min: 1
    max: 1
    level: 1
    each: false
```

---

## Doomlike Dungeons (`doomlike`)

| Setting | Type | Default | Description |
| :--- | :--- | :--- | :--- |
| `biomeExclusions` | List | `[]` | Biomes where this dungeon should **not** generate. |
| `doNaturalSpawn` | Boolean | `false` | Enable automatic generation in new chunks. |
| `builtinLoot` | Boolean | `true` |  Use the plugin's built-in loot tables. Set to `false` to **only** use custom loot. |
| `easyFind` | Boolean | `true` | Makes deungeon easier to find |
| `singleEntrance` | Boolean | `true` | Limits the dungeon to a single entrance. |
| `thinSpawners` | Boolean | `true` | Reduce the number of mob spawners. |
| `difficulty` | Enum | `NORM` | Difficulty level: `NONE`, `BABY`, `NOOB`, `NORM`, `HARD`, `NUTS`. |

### Custom Loot (`doomlike.loots`)

| Property | Type | Description |
| :--- | :--- | :--- |
| `itemStackString` | String | Serialized Bukkit ItemStack (will be changed soon) |
| `chance` | Double | Chance for this item to appear (0.0 – 1.0). |
| `min` | Integer | Minimum stack size. |
| `max` | Integer | Maximum stack size. |

---

## Battle Towers (`battletower`)

| Setting | Type | Default | Description |
| :--- | :--- | :--- | :--- |
| `biomeExclusions` | List | `[]` | Biomes where this dungeon should **not** generate.  |
| `doNaturalSpawn` | Boolean | `false` | Enable automatic generation in new chunks. |
| `builtinLoot` | Boolean | `true` | Use the plugin's built-in loot tables. Set to `false` to **only** use custom loot. |
| `chest` | Enum | `BOX` | Chest type used at top / bottom of the tower: `BOX` (= Shulker Box) or `CHEST`. |

### Custom Loot (`battletower.loots`)

| Property | Type | Description |
| :--- | :--- | :--- |
| `itemStackString` | String | Serialized Bukkit ItemStack (will be changed soon) |
| `chance` | Double | Chance for this item to appear (0.0 – 1.0). |
| `min` | Integer | Minimum stack size. |
| `max` | Integer | Maximum stack size. |

---

## Smoofy Dungeons (`smoofydungeon`)

| Setting | Type | Default | Description |
| :--- | :--- | :--- | :--- |
| `biomeExclusions` | List | `[]` | Biomes where this dungeon should **not** generate.  |
| `doNaturalSpawn` | Boolean | `false` | Enables if dungeons should automatically spawn |
| `builtinLoot` | Boolean | `true` | Use built-in loot tables. |

---

## World Parameters

If you're using a non-vanilla world (custom terrain generators, etc.) and see issues like dungeons generating at wrong heights, you may need to adjust these values:

| Setting | Description | Vanilla Default |
| :--- | :--- | :--- |
| `bottom` | The lowest Y-level where dungeons should generate. | `5` |
| `sealevel` | Sea level of your world | `63` |

> **Recommendation:** `sealevel - bottom` should be at least **50**
