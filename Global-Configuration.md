# Global Configuration (`global.yml`)

The `global.yml` file holds settings that apply to the entire plugin. It's located at `plugins/Oh_the_dungeons_youll_go/global.yml`.

> You can also edit all of these settings through the in-game GUI with `/otd`.

## General Settings

| Setting | Type | Default | Description |
| :--- | :--- | :--- | :--- |
| `furniture` | Boolean | `true` | Generate furniture (crafting tables, furniture...) inside dungeons. |
| `preciousBlocks` | Boolean | `true` | Generate precious blocks (gold blocks, diamond blocks...) inside dungeons. |
| `rogueSpawners` | Boolean | `true` | Generate mob spawners in Roguelike dungeons |
| `disableAPI` | Boolean | `false` | Disable the plugin's developer API |
| `noMobChanges` | Boolean | `false` | Prevent the plugin from making any changes to mobs |

## Dice Settings

Settings for the [[Dice]] item.

| Setting | Type | Default | Description |
| :--- | :--- | :--- | :--- |
| `rollCoolDownInSecond` | Integer | `11` | Cooldown in seconds |
| `rollRange` | Integer | `15` | Radius where the Roll result is broadcasted for players |
| `diceUUID` | String | — | UUID for the dice item's skull |
| `diceTexture` | String | — | Base64 texture string for the dice skull |
