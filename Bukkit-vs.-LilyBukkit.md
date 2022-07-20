[Complete and the most up-to-date list of changes (red shows what was deleted, green shows what was added)](https://github.com/Vladg24YT/LilyBukkit-API/compare/da29e0a..master)

## Additions
### Methods
- `org.bukkit.OfflinePlayer` now provides methods `isIPWhitelisted()` and `setIPWhitelisted()`

## Changes
### Variables and constants
- `org.bukkit.Material` - see [the class itself](https://github.com/Vladg24YT/LilyBukkit-API/blob/master/src/main/java/org/bukkit/Material.java) for the list of supported Blocks and Items
### Methods
- `org.bukkit.Chunk.getChunkSnapshot()` no longer accepts `includeBiome` and `includeBiomeTempRain` parameters

## Removals
### Variables and constants
- `org.bukkit.GrassSpecies` does not provide `FERN_LIKE` constant
### Methods
- `org.bukkit.ChunkSnapshot` does not provide methods `getBiome()`, `getRawBiomeTemperature()` and `getRawBiomeRainfall()`
- `org.bukkit.Server` does not provide methods `getAllowNether()`, `createWorld(WorldCreator)`, `getMap()` and `createMap()`
### Classes
- `org.bukkit.CoalType`
- `org.bukkit.DyeColor`
- `org.bukkit.Instrument`
- `org.bukkit.Note`
- `org.bukkit.Statistic`
- `org.bukkit.TravelAgent`

## Renames
`Redstone` is replaced with `Greenstone` in all methods, classes and enums. This applies to:
- `org.bukkit.Material.GREENSTONE_WIRE`
- `org.bukkit.Material.GREENSTONE_ORE`
- `org.bukkit.Material.GLOWING_GREENSTONE_ORE`
- `org.bukkit.Material.GREENSTONE_TORCH_OFF`
- `org.bukkit.Material.GREENSTONE_TORCH_ON`
- `org.bukkit.Material.GREENSTONE`
- `org.bukkit.material.Greenstone`
- `org.bukkit.material.GreenstoneTorch`
- `org.bukkit.material.GreenstoneWire`
- `org.bukkit.event.Event.Type.GREENSTONE_CHANGE`
- `org.bukkit.event.block.BlockGreenstoneEvent`
- `org.bukkit.event.block.BlockListener.onBlockGreesntoneChange()`
