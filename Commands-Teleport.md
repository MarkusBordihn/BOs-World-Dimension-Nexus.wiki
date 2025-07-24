# 🚀 Teleport Commands

This page provides a complete reference for all teleportation commands in World Dimension Nexus. All
commands start with `/wdn teleport`.

## 🔐 Permission Requirements

- **Level 2 (Moderator)** 🛡️: All teleport commands (self-teleportation and teleporting others)

## 📝 Command Reference

### Basic Teleportation

#### Teleport to Dimension

```bash
/wdn teleport dimension <dimension_name>
```

**Description**: Teleports yourself to the spawn point of the specified dimension.

**Parameters**:

- `<dimension_name>`: Full resource location of the target dimension (namespace:path format)

**Permission**: Level 2 (Moderator)

**💡 Tip**: Use Tab completion to see all available dimensions with their full namespaces.

**Examples**:

```bash
# Teleport yourself to a custom creative dimension
/wdn teleport dimension world_dimension_nexus:creative_dimension

# Teleport yourself to a custom survival dimension
/wdn teleport dimension world_dimension_nexus:survival_dimension

# Teleport yourself to a custom lobby dimension
/wdn teleport dimension world_dimension_nexus:lobby_dimension

# Teleport yourself to Minecraft's nether dimension
/wdn teleport dimension minecraft:the_nether

# Teleport yourself to Minecraft's end dimension
/wdn teleport dimension minecraft:the_end
```

**What happens**:

- You're instantly transported to the dimension's spawn point
- Your previous location is saved for the `/wdn teleport back` command
- Game mode may change based on dimension settings
- Safe landing is guaranteed (no suffocation or void teleports)

#### Teleport Another Player to Dimension

```bash
/wdn teleport dimension <dimension_name> <player>
```

**Description**: Teleports another player to the specified dimension.

**Parameters**:

- `<dimension_name>`: Full resource location of the target dimension (namespace:path format)
- `<player>`: Username of the player to teleport

**Permission**: Level 2 (Moderator)

**Examples**:

```bash
# Teleport another player to a custom creative dimension
/wdn teleport dimension world_dimension_nexus:creative_dimension Steve

# Teleport another player to a custom lobby dimension
/wdn teleport dimension world_dimension_nexus:lobby_dimension Alex

# Teleport a player to a custom survival dimension
/wdn teleport dimension world_dimension_nexus:survival_dimension Jordan

# Teleport a player to the vanilla overworld
/wdn teleport dimension minecraft:overworld Casey
```

**What happens**:

- The target player is transported to the dimension
- Both you and the target player receive confirmation messages
- The target player's previous location is saved for them

### Return/Back Commands

#### Teleport Back (Self)

```bash
/wdn teleport back
```

**Description**: Returns you to your previous location before the last teleport.

**Permission**: Level 2 (Moderator)

**Examples**:

```bash
# Return to your previous location
/wdn teleport back
```

**What happens**:

- You return to the exact position you were at before your last teleport
- Works across dimensions
- Only remembers the most recent teleport location

#### Teleport Player Back

```bash
/wdn teleport back <player>
```

**Description**: Returns another player to their previous location.

**Parameters**:

- `<player>`: Username of the player to send back

**Permission**: Level 2 (Moderator)

**Examples**:

```bash
# Return another player to their previous location
/wdn teleport back Steve

# Return another player to their previous location
/wdn teleport back Alex
```

### Quick Access Commands

#### Teleport to Overworld

```bash
/wdn teleport overworld
/wdn teleport overworld <player>
```

**Description**: Quick teleport to the main overworld dimension (minecraft:overworld).

**Examples**:

```bash
# Teleport yourself to the overworld
/wdn teleport overworld

# Teleport another player to the overworld
/wdn teleport overworld Casey
```

### Teleport History

#### View Teleport History

```bash
/wdn teleport history
/wdn teleport history <player>
```

**Description**: Shows recent teleportation history.

**Examples**:

```bash
# View your own teleport history
/wdn teleport history

# View another player's teleport history (moderator only)
/wdn teleport history Steve
```

## 🎯 Dimension Name Format

### Resource Location Format

All dimension names must use the full **resource location** format: `namespace:path`

**Examples of valid dimension names**:

- `world_dimension_nexus:creative_dimension` - Custom creative world
- `world_dimension_nexus:lobby_dimension` - Custom lobby
- `world_dimension_nexus:survival_dimension` - Custom survival world
- `minecraft:overworld` - Vanilla overworld
- `minecraft:the_nether` - Vanilla nether
- `minecraft:the_end` - Vanilla end

**❌ Invalid examples** (these will NOT work):

- `creative_dimension` (missing namespace)
- `lobby_dimension` (missing namespace)
- `survival_dimension` (missing namespace)

### Finding Available Dimensions

Use these commands to discover available dimensions:

```bash
# List all dimensions with their full names
/wdn dimension list

# Get detailed information about a specific dimension
/wdn dimension info world_dimension_nexus:my_dimension
```

## 🛡️ Safety Features

### Automatic Safe Landing

The teleport system includes several safety mechanisms:

- **Ground Detection**: Always lands on solid blocks
- **Void Protection**: Prevents teleporting into the void
- **Suffocation Prevention**: Ensures 2 blocks of air space above landing spot
- **Dangerous Block Avoidance**: Avoids lava, fire, and other harmful blocks

### Fallback System

If the target location is unsafe, the system uses this priority order:

1. **Nearby Safe Spot**: Searches for safe locations within 16 blocks
2. **Dimension Spawn**: Falls back to the dimension's spawn point
3. **World Spawn**: Ultimate fallback to the main world spawn

### Teleport History

- Each player's last teleport location is automatically saved
- History persists across server restarts
- Only the most recent location is stored per player

## ⏰ Cooldown System

### Default Cooldowns

- **Moderators**: No cooldown (instant teleportation)
- **Regular Players**: Configurable cooldown (if permissions are modified)

### Bypass Conditions

- Operators automatically bypass all cooldowns
- Emergency situations (like being stuck) may bypass cooldowns
- Administrative teleports bypass cooldowns

## 💡 Usage Examples

### Quick Dimension Switching

```bash
# Go to creative world for building
/wdn teleport dimension world_dimension_nexus:creative_dimension

# Return to where you were
/wdn teleport back

# Check survival world
/wdn teleport dimension world_dimension_nexus:survival_dimension

# Back to creative
/wdn teleport back
```

### Player Management

```bash
# Bring a player to the creative dimension
/wdn teleport dimension world_dimension_nexus:creative_dimension Steve

# Send them back
/wdn teleport back Steve

# Send multiple players to an event dimension
/wdn teleport dimension world_dimension_nexus:events_dimension Alex
/wdn teleport dimension world_dimension_nexus:events_dimension Jordan
/wdn teleport dimension world_dimension_nexus:events_dimension Casey
```

### Emergency Situations

```bash
# Player stuck in void - teleport them to safety
/wdn teleport dimension world_dimension_nexus:lobby_dimension StuckPlayer

# Return player who teleported accidentally
/wdn teleport back ConfusedPlayer

# Quick escape to overworld
/wdn teleport overworld
```

## 🎯 Best Practices

### For Server Administrators

- Always test teleportation to new dimensions before allowing player access
- Set appropriate spawn points in dimensions before using teleport commands
- Use descriptive dimension names for easier command usage
- Keep track of player teleportations during events

### For Moderators

- Use Tab completion to avoid typos in dimension names
- Always use the full namespace:path format for dimension names
- Ask players before teleporting them (unless emergency)
- Use `/wdn dimension list` to see available destinations
- Remember that `/wdn teleport back` only works for the most recent teleport

### Safety Tips

- Never teleport players to dangerous or unfinished areas
- Check that spawn points are safe before teleporting others
- Use `/wdn dimension info` to verify dimension details
- Test new teleport destinations yourself first

## 🚨 Common Issues & Solutions

**"Failed to teleport to dimension"**

- Verify the dimension exists: `/wdn dimension list`
- Check if dimension is properly loaded
- Ensure you're using the full namespace:path format (e.g., `world_dimension_nexus:my_dimension`)
- Use Tab completion to get the correct dimension name

**"Dimension may not exist or be loaded"**

- The dimension might not be created yet
- Use `/wdn dimension create` to create missing dimensions
- Check for typos in dimension names
- Make sure you're including the full namespace (not just the dimension name)

**"Player not found"**

- Ensure the player is online
- Check spelling of the player's username
- Player names are case-sensitive

**"Invalid dimension name format"**

- Use the full `namespace:path` format
- Example: `world_dimension_nexus:lobby_dimension` instead of just `lobby_dimension`
- Use Tab completion to see available options
