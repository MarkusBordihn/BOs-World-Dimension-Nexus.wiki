# 🌍 Dimension Commands

This page provides a complete reference for all dimension-related commands in World Dimension Nexus.
All commands start with `/wdn dimension`.

## 🔐 Permission Requirements

- **Level 2 (Moderator)** 🛡️: `list`, `info`
- **Level 3 (Gamemaster)** ⚔️: `create`, `set`
- **Level 4 (Admin)** 👑: `remove`, `import`
- **Level 4 (Owner)** 👑: `export`

## 📝 Command Reference

### Basic Information Commands

#### List All Dimensions

```bash
/wdn dimension list
```

**Description**: Shows all available dimensions on the server, including vanilla and custom
dimensions.

**Permission**: Level 2 (Moderator)

#### Get Dimension Information

```bash
/wdn dimension info <dimension_name>
```

**Description**: Displays detailed information about a specific dimension.

**Parameters**:

- `<dimension_name>`: Name of the dimension to inspect

**Permission**: Level 2 (Moderator)

### Dimension Creation

#### Create Basic Dimension

```bash
/wdn dimension create <name>
```

**Description**: Creates a new dimension with default settings (void generation, survival mode).

**Parameters**:

- `<name>`: Unique name for the dimension (lowercase, numbers, underscore, hyphen only)

**Permission**: Level 3 (Gamemaster)

#### Create Dimension with Type

```bash
/wdn dimension create <name> <type>
```

**Description**: Creates a new dimension with specified world generation type.

**Parameters**:

- `<name>`: Unique name for the dimension
- `<type>`: World generation type (`void`, `flat`, `normal`, `skyblock`)

**Permission**: Level 3 (Gamemaster)

#### Create Dimension with Type and Game Mode

```bash
/wdn dimension create <name> <type> <gametype>
```

**Description**: Creates a new dimension with specified world generation type and game mode.

**Parameters**:

- `<name>`: Unique name for the dimension
- `<type>`: World generation type (`void`, `flat`, `normal`, `skyblock`)
- `<gametype>`: Game mode (`survival`, `creative`, `adventure`, `spectator`)

**Permission**: Level 3 (Gamemaster)

**Examples**:

```bash
/wdn dimension create creative void creative
/wdn dimension create survival normal survival
/wdn dimension create minigames flat adventure
```

### Dimension Management

#### Set Spawn Point

```bash
/wdn dimension set spawnpoint <dimension_name> <x> <y> <z>
```

**Description**: Sets the spawn point for a dimension to specific coordinates.

**Parameters**:

- `<dimension_name>`: Target dimension name
- `<x> <y> <z>`: Coordinates for the spawn point

**Permission**: Level 3 (Gamemaster)

**Examples**:

```bash
/wdn dimension set spawnpoint lobby 0 65 0
/wdn dimension set spawnpoint creative 100 64 200
```

#### Set Game Type

```bash
/wdn dimension set gametype <dimension_name> <gametype>
```

**Description**: Changes the game mode for a dimension.

**Parameters**:

- `<dimension_name>`: Target dimension name
- `<gametype>`: Game mode (`survival`, `creative`, `adventure`, `spectator`)

**Permission**: Level 3 (Gamemaster)

**Examples**:

```bash
/wdn dimension set gametype creative creative
/wdn dimension set gametype minigames adventure
```

### Import/Export Operations

#### Export Dimension

```bash
/wdn dimension export <dimension>
```

**Description**: Exports a dimension to a .wdn file for backup or sharing.

**Parameters**:

- `<dimension>`: Dimension to export (supports vanilla dimensions like `minecraft:overworld`)

**Permission**: Level 4 (Owner)

**Examples**:

```bash
/wdn dimension export creative
/wdn dimension export minecraft:overworld
/wdn dimension export minecraft:nether
```

#### Import Dimension

```bash
/wdn dimension import <file>
```

**Description**: Imports a dimension from a .wdn file using the original name.

**Parameters**:

- `<file>`: Name of the .wdn file in the exports directory

**Permission**: Level 4 (Admin)

#### Import Dimension with Custom Name

```bash
/wdn dimension import <file> <name>
```

**Description**: Imports a dimension from a .wdn file with a new name.

**Parameters**:

- `<file>`: Name of the .wdn file in the exports directory
- `<name>`: New name for the imported dimension

**Permission**: Level 4 (Admin)

#### Import Dimension with Custom Name and Type

```bash
/wdn dimension import <file> <name> <type>
```

**Description**: Imports a dimension with a new name and different generation type.

**Parameters**:

- `<file>`: Name of the .wdn file in the exports directory
- `<name>`: New name for the imported dimension
- `<type>`: World generation type (`void`, `flat`, `normal`, `skyblock`)

**Permission**: Level 4 (Admin)

**Examples**:

```bash
/wdn dimension import lobby_backup.wdn
/wdn dimension import creative_template.wdn my_creative
/wdn dimension import minigames_backup.wdn tournament_arena flat
```

### Dimension Removal

#### Remove Dimension

```bash
/wdn dimension remove <dimension_name>
```

**Description**: Permanently removes a custom dimension. **This action cannot be undone!**

**Parameters**:

- `<dimension_name>`: Name of the dimension to remove

**Permission**: Level 4 (Admin)

**⚠️ Warning**: Always export dimensions before removing them for backup purposes.

## 💡 Usage Examples

### Basic Server Setup

```bash
# Create main worlds
/wdn dimension create lobby flat adventure
/wdn dimension create creative void creative
/wdn dimension create survival normal survival

# Set spawn points
/wdn dimension set spawnpoint lobby 0 65 0
/wdn dimension set spawnpoint creative 0 64 0

# Check dimension info
/wdn dimension info lobby
```

### Import/Export Workflow

```bash
# Export for backup
/wdn dimension export creative
/wdn dimension export lobby

# Import pre-built dimension
/wdn dimension import lobby_dimension.wdn
/wdn dimension import fishing_dimension.wdn water_world

# Import with modifications
/wdn dimension import template.wdn my_world flat
```

## ⚠️ Important Notes

- **Naming rules**: Use only lowercase letters, numbers, underscore, and hyphen
- **Unique names**: Each dimension must have a unique name
- **Export location**: Files are saved in `world/exports/` directory
- **Server restart**: Import operations may require server restart for full functionality
- **Backup first**: Always export before making major changes or removing dimensions

## 🔗 Related Commands

- [Teleport Commands](Commands-Teleport.md) - Moving between dimensions
- [Auto-Teleport Commands](Commands-Auto-Teleport.md) - Automated dimension switching
- [Import & Export Guide](Import-Export.md) - Detailed backup procedures
