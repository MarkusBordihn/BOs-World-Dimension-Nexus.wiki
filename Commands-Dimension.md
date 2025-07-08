# 🌍 Dimension Commands

This page provides a complete reference for all dimension-related commands in World Dimension Nexus.
All commands start with `/wdn dimension`.

## 🔐 Permission Requirements

- **Level 2 (Moderator)** 🛡️: `list`, `info`
- **Level 3 (Gamemaster)** ⚔️: `create`, `set`
- **Level 4 (Admin)** 👑: `remove`, `import`
- **Level 5 (Owner)** 👑: `export`

## 📝 Command Reference

### Basic Information Commands

#### List All Dimensions

```bash
/wdn dimension list
```

**Description**: Shows all available dimensions on the server, including vanilla and custom
dimensions.

**Permission**: Level 2 (Moderator)

**Example Output**:

```
Available dimensions:
- minecraft:overworld (vanilla)
- minecraft:nether (vanilla)
- minecraft:the_end (vanilla)
- creative (custom - void)
- survival (custom - normal)
```

#### Get Dimension Information

```bash
/wdn dimension info <dimension_name>
```

**Description**: Displays detailed information about a specific dimension.

**Parameters**:

- `<dimension_name>`: Name of the dimension to inspect

**Permission**: Level 2 (Moderator)

**Example**:

```bash
/wdn dimension info creative
```

### Dimension Creation Commands

#### Create Basic Dimension

```bash
/wdn dimension create <name>
```

**Description**: Creates a new dimension with default settings (void generation, survival mode).

**Parameters**:

- `<name>`: Unique name for the new dimension (lowercase, no spaces)

**Permission**: Level 3 (Gamemaster)

**Example**:

```bash
/wdn dimension create mydimension
```

#### Create Dimension with Type

```bash
/wdn dimension create <name> <type>
```

**Description**: Creates a new dimension with a specific world generation type.

**Parameters**:

- `<name>`: Unique name for the new dimension
- `<type>`: World generation type

**Available Types**:

- `void` - Empty world with just air
- `flat` - Flat world generation (like superflat)
- `normal` - Standard overworld terrain generation
- `skyblock` - Skyblock-style generation

**Permission**: Level 3 (Gamemaster)

**Example**:

```bash
/wdn dimension create creative void
/wdn dimension create survival normal
```

#### Create Dimension with Type and Game Mode

```bash
/wdn dimension create <name> <type> <gamemode>
```

**Description**: Creates a new dimension with specific world type and default game mode.

**Parameters**:

- `<name>`: Unique name for the new dimension
- `<type>`: World generation type (see above)
- `<gamemode>`: Default game mode for the dimension

**Available Game Modes**:

- `survival` - Standard survival gameplay
- `creative` - Creative building mode
- `adventure` - Adventure mode (limited block interaction)
- `spectator` - Spectator mode (fly through blocks)

**Permission**: Level 3 (Gamemaster)

**Example**:

```bash
/wdn dimension create creative void creative
/wdn dimension create minigames flat adventure
```

### Dimension Configuration Commands

#### Set Spawn Point

```bash
/wdn dimension set spawnpoint <dimension_name> <x> <y> <z>
```

**Description**: Sets the spawn point for a specific dimension.

**Parameters**:

- `<dimension_name>`: Name of the dimension
- `<x> <y> <z>`: Coordinates for the new spawn point

**Permission**: Level 3 (Gamemaster)

**Example**:

```bash
/wdn dimension set spawnpoint creative 0 64 0
```

#### Set Default Game Mode

```bash
/wdn dimension set gametype <dimension_name> <gamemode>
```

**Description**: Changes the default game mode for a dimension.

**Parameters**:

- `<dimension_name>`: Name of the dimension
- `<gamemode>`: New default game mode (survival, creative, adventure, spectator)

**Permission**: Level 3 (Gamemaster)

**Example**:

```bash
/wdn dimension set gametype creative creative
/wdn dimension set gametype survival survival
```

### Advanced Management Commands

#### Remove Dimension

```bash
/wdn dimension remove <dimension_name>
```

**Description**: ⚠️ **Permanently removes a dimension and all its data!** This action cannot be
undone.

**Parameters**:

- `<dimension_name>`: Name of the dimension to remove

**Permission**: Level 4 (Admin)

**Warning**: This will delete all player builds and data in the dimension!

**Example**:

```bash
/wdn dimension remove olddimension
```

#### Export Dimension

```bash
/wdn dimension export <dimension>
```

**Description**: Exports a dimension to a file for backup or transfer.

**Parameters**:

- `<dimension>`: Dimension to export (can be vanilla or custom)

**Permission**: Level 5 (Owner)

**Examples**:

```bash
/wdn dimension export creative
/wdn dimension export minecraft:overworld
```

#### Import Dimension

```bash
# Import with original name
/wdn dimension import <filename>

# Import with new name
/wdn dimension import <filename> <new_name>

# Import with new name and type
/wdn dimension import <filename> <new_name> <type>
```

**Description**: Imports a previously exported dimension file.

**Parameters**:

- `<filename>`: Name of the export file (without .wdn extension)
- `<new_name>`: (Optional) New name for the imported dimension
- `<type>`: (Optional) Override the world generation type

**Permission**: Level 4 (Admin)

**Examples**:

```bash
/wdn dimension import backup_creative_2025-01-15
/wdn dimension import backup_world newworld
/wdn dimension import old_survival newsurv normal
```

## 💡 Tips & Best Practices

### Naming Conventions

- Use lowercase letters only
- No spaces (use underscores instead)
- Keep names short but descriptive
- Examples: `creative`, `minigames`, `survival_world`

### World Types Guide

- **Void**: Perfect for creative building, custom structures, minigames
- **Flat**: Ideal for building projects, events, showcases
- **Normal**: Standard survival experience with natural terrain
- **Skyblock**: Challenge survival mode with limited resources

### Safety Considerations

- Always export important dimensions before making changes
- Test new dimensions before inviting players
- Use descriptive names to avoid confusion
- Set appropriate spawn points before opening to players

## 🚨 Common Issues

**"Dimension already exists"**

- Choose a different name or remove the existing dimension first

**"Invalid dimension type"**

- Use only: void, flat, normal, skyblock

**"Permission denied"**

- Check your permission level with your server administrator

**"Failed to create dimension"**

- Check server logs for detailed error messages
- Ensure sufficient disk space and memory
