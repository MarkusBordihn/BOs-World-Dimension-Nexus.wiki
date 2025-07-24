# Spawn Commands

The spawn command system allows you to control mob spawning behavior within custom dimensions. You
can disable spawning entirely, manage allowed/denied mob lists, and configure spawner blocks.

## Overview

The spawn commands provide comprehensive control over entity spawning in your dimensions:

- **Global Spawn Control**: Disable or enable mob spawning entirely
- **Spawner Control**: Disable or enable spawner blocks
- **Allow Lists**: Define which mobs can spawn when global spawning is disabled
- **Deny Lists**: Prevent specific mobs from spawning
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

### Disable Mob Spawn

Controls whether natural mob spawning is disabled in the dimension.

#### Get Current Status

```
/wdn dimension spawn <dimension> disableMobSpawn
```

#### Set Value

```
/wdn dimension spawn <dimension> disableMobSpawn <true|false>
```

**Examples:**

```
/wdn dimension spawn worlddimensionnexus:my_dimension disableMobSpawn true
/wdn dimension spawn worlddimensionnexus:my_dimension disableMobSpawn false
```

### Disable Spawner

Controls whether spawner blocks are disabled in the dimension.

#### Get Current Status

```
/wdn dimension spawn <dimension> disableSpawner
```

#### Set Value

```
/wdn dimension spawn <dimension> disableSpawner <true|false>
```

**Examples:**

```
/wdn dimension spawn worlddimensionnexus:my_dimension disableSpawner true
/wdn dimension spawn worlddimensionnexus:my_dimension disableSpawner false
```

### Allow Mob Spawn

Manages the list of mobs that are explicitly allowed to spawn, even when global mob spawning is
disabled.

#### List Allowed Mobs

```
/wdn dimension spawn <dimension> allowMobSpawn list
```

#### Add Allowed Mob

```
/wdn dimension spawn <dimension> allowMobSpawn add <entity_type>
```

#### Remove Allowed Mob

```
/wdn dimension spawn <dimension> allowMobSpawn remove <entity_type>
```

#### Clear All Allowed Mobs

```
/wdn dimension spawn <dimension> allowMobSpawn clear
```

**Examples:**

```
/wdn dimension spawn worlddimensionnexus:my_dimension allowMobSpawn add minecraft:zombie
/wdn dimension spawn worlddimensionnexus:my_dimension allowMobSpawn add minecraft:skeleton
/wdn dimension spawn worlddimensionnexus:my_dimension allowMobSpawn remove minecraft:zombie
/wdn dimension spawn worlddimensionnexus:my_dimension allowMobSpawn clear
```

### Deny Mob Spawn

Manages the list of mobs that are explicitly denied from spawning.

#### List Denied Mobs

```
/wdn dimension spawn <dimension> denyMobSpawn list
```

#### Add Denied Mob

```
/wdn dimension spawn <dimension> denyMobSpawn add <entity_type>
```

#### Remove Denied Mob

```
/wdn dimension spawn <dimension> denyMobSpawn remove <entity_type>
```

#### Clear All Denied Mobs

```
/wdn dimension spawn <dimension> denyMobSpawn clear
```

**Examples:**

```
/wdn dimension spawn worlddimensionnexus:my_dimension denyMobSpawn add minecraft:creeper
/wdn dimension spawn worlddimensionnexus:my_dimension denyMobSpawn add minecraft:enderman
/wdn dimension spawn worlddimensionnexus:my_dimension denyMobSpawn remove minecraft:creeper
/wdn dimension spawn worlddimensionnexus:my_dimension denyMobSpawn clear
```

## Spawn Rules Logic

The spawn rules system follows a specific priority order:

1. **Global Mob Spawn Disabled**: If `disableMobSpawn` is true, only mobs in the allow list can
   spawn
2. **Deny List**: Mobs in the deny list are never allowed to spawn
3. **Allow List**: If an allow list exists and global spawning is enabled, only listed mobs can
   spawn
4. **Default Behavior**: If no specific rules apply, normal Minecraft spawning occurs

### Rule Combinations

| Global Disabled | Allow List  | Deny List   | Result                                      |
|-----------------|-------------|-------------|---------------------------------------------|
| `false`         | Empty       | Empty       | All mobs spawn normally                     |
| `false`         | Has entries | Empty       | Only allowed mobs spawn                     |
| `false`         | Empty       | Has entries | All mobs except denied ones spawn           |
| `false`         | Has entries | Has entries | Only allowed mobs spawn (deny list ignored) |
| `true`          | Empty       | Any         | No mobs spawn                               |
| `true`          | Has entries | Any         | Only allowed mobs spawn                     |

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
/wdn dimension spawn worlddimensionnexus:creative_world disableMobSpawn true
/wdn dimension spawn worlddimensionnexus:creative_world disableSpawner true
```

### Safe Building Dimension (No Hostile Mobs)

```
/wdn dimension spawn worlddimensionnexus:building_world denyMobSpawn add minecraft:zombie
/wdn dimension spawn worlddimensionnexus:building_world denyMobSpawn add minecraft:skeleton
/wdn dimension spawn worlddimensionnexus:building_world denyMobSpawn add minecraft:creeper
/wdn dimension spawn worlddimensionnexus:building_world denyMobSpawn add minecraft:spider
/wdn dimension spawn worlddimensionnexus:building_world denyMobSpawn add minecraft:enderman
/wdn dimension spawn worlddimensionnexus:building_world denyMobSpawn add minecraft:witch
```

### Zombie Apocalypse Dimension (Only Zombies)

```
/wdn dimension spawn worlddimensionnexus:zombie_world disableMobSpawn true
/wdn dimension spawn worlddimensionnexus:zombie_world allowMobSpawn add minecraft:zombie
/wdn dimension spawn worlddimensionnexus:zombie_world allowMobSpawn add minecraft:zombie_villager
```

### Farm Dimension (Only Passive Mobs)

```
/wdn dimension spawn worlddimensionnexus:farm_world disableMobSpawn true
/wdn dimension spawn worlddimensionnexus:farm_world allowMobSpawn add minecraft:cow
/wdn dimension spawn worlddimensionnexus:farm_world allowMobSpawn add minecraft:pig
/wdn dimension spawn worlddimensionnexus:farm_world allowMobSpawn add minecraft:sheep
/wdn dimension spawn worlddimensionnexus:farm_world allowMobSpawn add minecraft:chicken
```

## Tips

1. **Use Allow Lists for Restrictive Control**: When you want only specific mobs, use
   `disableMobSpawn true` with an allow list
2. **Use Deny Lists for Permissive Control**: When you want most mobs except specific ones, use deny
   lists
3. **Test Your Rules**: Use the list commands to verify your spawn rules are configured correctly
4. **Spawner Control**: Remember that `disableSpawner` affects spawner blocks independently of
   natural spawning
5. **Resource Locations**: Always use the full `namespace:name` format for entity types

## Related Commands

- [Dimension Management](Commands-Dimension.md) - For creating and managing dimensions
- [Portal Commands](Commands-Portal.md) - For creating portals to dimensions
- [Debug Commands](Commands-Debug.md) - For troubleshooting dimension issues

## Troubleshooting

### Mobs Still Spawning Despite Rules

- Check if you're using the correct entity resource location
- Verify the dimension name is correct
- Remember that existing mobs won't be removed, only new spawning is affected

### Allow List Not Working

- Ensure `disableMobSpawn` is set to `true` when using allow lists for restrictive control
- Check that entity names are spelled correctly with proper namespace

### Spawners Still Working

- Use `disableSpawner true` specifically for spawner blocks
- This setting is independent of natural mob spawning rules
