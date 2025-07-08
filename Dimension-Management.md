# 🌍 Dimension Management

Dimension Management is the core feature of World Dimension Nexus, allowing you to create,
configure, and manage multiple worlds on your server.

## 🎯 What are Dimensions?

In World Dimension Nexus, dimensions are separate worlds that players can travel between. Each
dimension can have:

- **Unique world generation** (void, flat, normal terrain, skyblock)
- **Custom game modes** (survival, creative, adventure, spectator)
- **Individual spawn points** and settings
- **Separate player inventories** (optional)

## 🏗️ Creating Dimensions

### Basic Dimension Creation

The simplest way to create a dimension:

```bash
/wdn dimension create mydimension
```

This creates a void dimension with survival mode as default.

### Advanced Dimension Creation

Create dimensions with specific settings:

```bash
# Creative building world
/wdn dimension create creative void creative

# Survival world with normal terrain
/wdn dimension create survival normal survival

# Flat world for minigames
/wdn dimension create minigames flat adventure

# Skyblock challenge world
/wdn dimension create skyblock skyblock survival
```

## 🌎 World Generation Types

### Void Worlds

- **Best for**: Creative building, custom structures, minigames
- **Features**: Empty world with just air blocks
- **Usage**: `void`

```bash
/wdn dimension create build void creative
```

### Flat Worlds

- **Best for**: Building, testing, minigames
- **Features**: Flat terrain with customizable layers
- **Usage**: `flat`

```bash
/wdn dimension create arena flat adventure
```

### Normal Worlds

- **Best for**: Traditional survival gameplay
- **Features**: Standard Minecraft terrain generation
- **Usage**: `normal`

```bash
/wdn dimension create survival normal survival
```

### Skyblock Worlds

- **Best for**: Skyblock challenges and gameplay
- **Features**: Floating islands in void
- **Usage**: `skyblock`

```bash
/wdn dimension create challenge skyblock survival
```

## ⚙️ Configuring Dimensions

### Setting Spawn Points

Set where players appear when entering the dimension:

```bash
# Use your current location
/wdn dimension set spawnpoint mydimension ~ ~ ~

# Use specific coordinates
/wdn dimension set spawnpoint mydimension 100 64 200
```

**💡 Pro Tips for Spawn Points:**

- Choose safe locations (not in lava, void, or dangerous areas)
- Ensure the area is well-lit to prevent mob spawning
- Consider building a spawn platform or structure
- Y-coordinate 64 is often a good default height

### Setting Game Modes

Configure the default game mode for a dimension:

```bash
# Creative mode for building worlds
/wdn dimension set gametype creative creative

# Survival for challenge worlds
/wdn dimension set gametype survival survival

# Adventure for custom maps
/wdn dimension set gametype adventure adventure

# Spectator for observation areas
/wdn dimension set gametype spectator spectator
```

## 📊 Managing Dimensions

### Viewing Dimensions

List all available dimensions:

```bash
/wdn dimension list
```

Get detailed information about a specific dimension:

```bash
/wdn dimension info mydimension
```

This shows:

- Dimension name and type
- Current game mode
- Spawn point coordinates
- Player count
- Creation date

### Removing Dimensions

⚠️ **Warning**: Removing dimensions is permanent and cannot be undone!

```bash
/wdn dimension remove mydimension
```

**Before removing a dimension:**

1. Ensure no players are currently in the dimension
2. Back up any important builds using the export feature
3. Confirm you really want to delete it permanently

## 🎮 Game Mode Management

### Per-Dimension Game Modes

Each dimension can have its own default game mode:

```bash
# Creative building dimension
/wdn dimension create creative void creative
/wdn dimension set gametype creative creative

# Survival challenge dimension  
/wdn dimension create hardcore normal survival
/wdn dimension set gametype hardcore survival

# Adventure map dimension
/wdn dimension create adventure flat adventure
/wdn dimension set gametype adventure adventure
```

### Game Mode Inheritance

When players enter a dimension:

1. Their game mode changes to the dimension's default
2. Previous game mode is remembered for when they leave
3. Admins can override this behavior via configuration

## 🏷️ Dimension Naming Best Practices

### Good Dimension Names

- `creative` - Clear purpose
- `survival_world` - Descriptive
- `minigame_arena` - Specific use case
- `lobby` - Simple and clear

### Avoid These Names

- `world1` - Not descriptive
- `My Amazing World!!!` - Contains spaces and special characters
- `TestWorld` - Uses uppercase (names are case-sensitive)

### Naming Rules

- Only lowercase letters, numbers, underscores, and hyphens
- No spaces or special characters
- Must be unique across the server
- Keep names short but descriptive

## 🔄 Common Dimension Setups

### Multi-World Server Setup

```bash
# Main lobby/hub
/wdn dimension create lobby flat creative
/wdn dimension set spawnpoint lobby 0 64 0
/wdn autoteleport add join lobby

# Creative building world
/wdn dimension create creative void creative
/wdn dimension set spawnpoint creative 0 64 0

# Survival world
/wdn dimension create survival normal survival
/wdn dimension set spawnpoint survival 0 64 0

# Minigame arena
/wdn dimension create arena flat adventure
/wdn dimension set spawnpoint arena 0 64 0
```

### Specialized Server Setups

**Creative Server:**

```bash
/wdn dimension create plots flat creative
/wdn dimension create showcase void creative
/wdn dimension create testing void creative
```

**Survival Server:**

```bash
/wdn dimension create world normal survival
/wdn dimension create nether normal survival
/wdn dimension create resource flat survival
```

**Minigame Server:**

```bash
/wdn dimension create lobby flat adventure
/wdn dimension create skywars void adventure
/wdn dimension create bedwars flat adventure
/wdn dimension create parkour void adventure
```

## 🚨 Troubleshooting

### Common Issues

**❌ "Dimension already exists"**

- Choose a different name
- Check existing dimensions with `/wdn dimension list`

**❌ "Failed to create dimension"**

- Ensure you have gamemaster permissions (level 3+)
- Check that the dimension name follows naming rules

**❌ "Dimension not found"**

- Verify the dimension name (case-sensitive)
- Use `/wdn dimension list` to see available dimensions

**❌ "Spawn point too dangerous"**

- Choose coordinates on solid ground
- Avoid lava, void, or hostile areas
- Ensure the area is properly lit

### Performance Considerations

- **Too many dimensions**: Having 20+ dimensions may impact server performance
- **Large dimensions**: Normal terrain generation uses more resources than void worlds
- **Player distribution**: Spread players across dimensions to balance load

## 🔗 Related Topics

- [🚀 Teleportation System](Teleportation-System.md) - Moving between dimensions
- [📂 Import & Export](Import-Export.md) - Backing up and sharing dimensions
- [🤖 Auto-Teleport System](Auto-Teleport-System.md) - Automatic dimension switching
- [🏗️ Examples](Examples-Creative-World.md) - Step-by-step tutorials

---

**💡 Pro Tip**: Start with 2-3 dimensions and expand gradually. This helps you learn the system and
keeps server performance optimal!
