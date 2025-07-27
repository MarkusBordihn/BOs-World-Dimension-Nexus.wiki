# Spawn Commands

The spawn command system allows you to control mob spawning behavior within custom dimensions.
You can disable spawning entirely, manage allowed/denied entity lists, and configure spawner blocks.

## Overview

The spawn commands provide comprehensive control over entity spawning in your dimensions:

- **Global Spawn Control**: Disable or enable natural mob spawning entirely
- **Spawner Control**: Disable or enable spawner blocks
- **Allow Lists**: Define which entities can spawn when global spawning is disabled
- **Deny Lists**: Prevent specific entities from spawning
- **Auto-Completion**: Smart entity type suggestions with full resource location support

## Command Structure

All spawn commands follow this pattern:

```
/wdn dimension spawn <dimension> <command> [arguments]
```

## Permission Requirements

- **Permission Level**: Game Master (Level 3)
- Required for all spawn-related commands

## Available Commands

### Disable Natural Mob Spawning

Controls whether natural mob spawning is disabled in the dimension.

#### Get Current Status

```
/wdn dimension spawn <dimension> disableNaturalMobSpawning
```

#### Set Value

```
/wdn dimension spawn <dimension> disableNaturalMobSpawning <true|false>
```

**Examples:**

```
/wdn dimension spawn worlddimensionnexus:my_dimension disableNaturalMobSpawning true
/wdn dimension spawn worlddimensionnexus:my_dimension disableNaturalMobSpawning false
```

### Disable Spawner Blocks

Controls whether spawner blocks are disabled in the dimension.

#### Get Current Status

```
/wdn dimension spawn <dimension> disableSpawnerBlocks
```

#### Set Value

```
/wdn dimension spawn <dimension> disableSpawnerBlocks <true|false>
```

**Examples:**

```
/wdn dimension spawn worlddimensionnexus:my_dimension disableSpawnerBlocks true
/wdn dimension spawn worlddimensionnexus:my_dimension disableSpawnerBlocks false
```

### Allowed Entity Types

Manages the list of entities that are explicitly allowed to spawn, even when global mob spawning is
disabled.

#### List Allowed Entity Types

```
/wdn dimension spawn <dimension> allowedEntityTypes list
```

#### Add Allowed Entity Type

```
/wdn dimension spawn <dimension> allowedEntityTypes add <entity_type>
```

#### Remove Allowed Entity Type

```
/wdn dimension spawn <dimension> allowedEntityTypes remove <entity_type>
```

#### Clear All Allowed Entity Types

```
/wdn dimension spawn <dimension> allowedEntityTypes clear
```

**Examples:**

```
/wdn dimension spawn worlddimensionnexus:my_dimension allowedEntityTypes add minecraft:zombie
/wdn dimension spawn worlddimensionnexus:my_dimension allowedEntityTypes add minecraft:skeleton
/wdn dimension spawn worlddimensionnexus:my_dimension allowedEntityTypes remove minecraft:zombie
/wdn dimension spawn worlddimensionnexus:my_dimension allowedEntityTypes clear
```

### Denied Entity Types

Manages the list of entities that are explicitly denied from spawning.

#### List Denied Entity Types

```
/wdn dimension spawn <dimension> deniedEntityTypes list
```

#### Add Denied Entity Type

```
/wdn dimension spawn <dimension> deniedEntityTypes add <entity_type>
```

#### Remove Denied Entity Type

```
/wdn dimension spawn <dimension> deniedEntityTypes remove <entity_type>
```

#### Clear All Denied Entity Types

```
/wdn dimension spawn <dimension> deniedEntityTypes clear
```

**Examples:**

```
/wdn dimension spawn worlddimensionnexus:my_dimension deniedEntityTypes add minecraft:creeper
/wdn dimension spawn worlddimensionnexus:my_dimension deniedEntityTypes add minecraft:enderman
/wdn dimension spawn worlddimensionnexus:my_dimension deniedEntityTypes remove minecraft:creeper
/wdn dimension spawn worlddimensionnexus:my_dimension deniedEntityTypes clear
```

## Spawn Rules Logic

The spawn rules system follows a specific priority order:

1. **Natural Mob Spawning Disabled**: If `disableNaturalMobSpawning` is true, only entities in the
   allow list can spawn
2. **Deny List**: Entities in the deny list are never allowed to spawn
3. **Allow List**: If an allow list exists and natural spawning is enabled, only listed entities can
   spawn
4. **Default Behavior**: If no specific rules apply, normal Minecraft spawning occurs

### Rule Combinations

| Natural Spawning Disabled | Allow List  | Deny List   | Result                                          |
|---------------------------|-------------|-------------|-------------------------------------------------|
| `false`                   | Empty       | Empty       | All entities spawn normally                     |
| `false`                   | Has entries | Empty       | Only allowed entities spawn                     |
| `false`                   | Empty       | Has entries | All entities except denied ones spawn           |
| `false`                   | Has entries | Has entries | Only allowed entities spawn (deny list ignored) |
| `true`                    | Empty       | Any         | No entities spawn                               |
| `true`                    | Has entries | Any         | Only allowed entities spawn                     |

## Entity Types

When specifying entity types, use the full resource location format:

### Minecraft Entities

```
minecraft:zombie
minecraft:skeleton
minecraft:creeper
minecraft:spider
minecraft:enderman
minecraft:witch
minecraft:villager
minecraft:cow
minecraft:pig
minecraft:sheep
```

### Modded Entities

```
modname:custom_mob
example_mod:special_creature
```

## Use Cases

### Peaceful Creative Dimension

```
/wdn dimension spawn worlddimensionnexus:creative_world disableNaturalMobSpawning true
/wdn dimension spawn worlddimensionnexus:creative_world disableSpawnerBlocks true
```

### Safe Building Dimension (No Hostile Mobs)

```
/wdn dimension spawn worlddimensionnexus:building_world deniedEntityTypes add minecraft:zombie
/wdn dimension spawn worlddimensionnexus:building_world deniedEntityTypes add minecraft:skeleton
/wdn dimension spawn worlddimensionnexus:building_world deniedEntityTypes add minecraft:creeper
/wdn dimension spawn worlddimensionnexus:building_world deniedEntityTypes add minecraft:spider
/wdn dimension spawn worlddimensionnexus:building_world deniedEntityTypes add minecraft:enderman
/wdn dimension spawn worlddimensionnexus:building_world deniedEntityTypes add minecraft:witch
```

### Zombie Apocalypse Dimension (Only Zombies)

```
/wdn dimension spawn worlddimensionnexus:zombie_world disableNaturalMobSpawning true
/wdn dimension spawn worlddimensionnexus:zombie_world allowedEntityTypes add minecraft:zombie
/wdn dimension spawn worlddimensionnexus:zombie_world allowedEntityTypes add minecraft:zombie_villager
```

### Farm Dimension (Only Passive Mobs)

```
/wdn dimension spawn worlddimensionnexus:farm_world disableNaturalMobSpawning true
/wdn dimension spawn worlddimensionnexus:farm_world allowedEntityTypes add minecraft:cow
/wdn dimension spawn worlddimensionnexus:farm_world allowedEntityTypes add minecraft:pig
/wdn dimension spawn worlddimensionnexus:farm_world allowedEntityTypes add minecraft:sheep
/wdn dimension spawn worlddimensionnexus:farm_world allowedEntityTypes add minecraft:chicken
```

## Tips

1. **Use Allow Lists for Restrictive Control**: When you want only specific entities, use
   `disableNaturalMobSpawning true` with an allow list
2. **Use Deny Lists for Permissive Control**: When you want most entities except specific ones, use
   deny
   lists
3. **Test Your Rules**: Use the list commands to verify your spawn rules are configured correctly
4. **Spawner Control**: Remember that `disableSpawnerBlocks` affects spawner blocks independently of
   natural spawning
5. **Resource Locations**: Always use the full `namespace:name` format for entity types

## Related Commands

- [Dimension Management](Commands-Dimension.md) - For creating and managing dimensions
- [Portal Commands](Commands-Portal.md) - For creating portals to dimensions
- [Debug Commands](Commands-Debug.md) - For troubleshooting dimension issues

## Troubleshooting

### Entities Still Spawning Despite Rules

- Check if you're using the correct entity resource location
- Verify the dimension name is correct
- Remember that existing entities won't be removed, only new spawning is affected

### Allow List Not Working

- Ensure `disableNaturalMobSpawning` is set to `true` when using allow lists for restrictive control
- Check that entity names are spelled correctly with proper namespace

### Spawners Still Working

- Use `disableSpawnerBlocks true` specifically for spawner blocks
- This setting is independent of natural mob spawning rules
