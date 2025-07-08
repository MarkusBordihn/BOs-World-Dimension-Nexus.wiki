# ⚡ Quick Start Guide

## 🎯 Your First 5 Minutes with World Dimension Nexus

This guide will get you up and running with the basic features in just a few minutes!

## 🌍 Step 1: Check What's Available

First, let's see what dimensions currently exist on your server:

```
/wdn dimension list
```

This shows all loaded dimensions, including vanilla ones (Overworld, Nether, End) and any custom
dimensions.

## 🏗️ Step 2: Create Your First Custom Dimension

Let's create a simple creative world:

```
/wdn dimension create creative void creative
```

This command:

- Creates a dimension named "creative"
- Uses "void" world generation (empty world)
- Sets game mode to "creative"

### Available World Types:

- `void` - Empty world with just air
- `flat` - Flat world (like superflat)
- `normal` - Standard overworld generation
- `skyblock` - Skyblock-style generation

## 🚀 Step 3: Travel to Your New Dimension

Teleport to your newly created dimension:

```
/wdn teleport dimension creative
```

You'll be transported to the spawn point of your creative world!

## 🏠 Step 4: Set a Better Spawn Point

Once you're in the dimension, find a good location and set it as the spawn point:

```
/wdn dimension set spawnpoint creative ~ ~ ~
```

The `~ ~ ~` uses your current coordinates as the spawn point.

## 🔄 Step 5: Go Back to Where You Came From

Use the handy back teleport feature:

```
/wdn teleport back
```

This takes you back to your previous location before the teleport!

## 🎮 Step 6: Set Up Auto-Teleport (Optional)

Want players to automatically go to creative world when they die? Set up an auto-teleport rule:

```
/wdn autoteleport add death creative
```

Now whenever a player dies, they'll automatically be teleported to the creative dimension.

## 📋 Quick Command Cheat Sheet

Here are the most commonly used commands:

### Dimension Management

```bash
# List all dimensions
/wdn dimension list

# Create new dimension
/wdn dimension create <name> [type] [gamemode]

# Get dimension info
/wdn dimension info <name>

# Remove dimension (be careful!)
/wdn dimension remove <name>
```

### Teleportation

```bash
# Teleport to dimension
/wdn teleport dimension <name>

# Teleport another player
/wdn teleport dimension <name> <player>

# Go back to previous location
/wdn teleport back
```

### Configuration

```bash
# Set spawn point
/wdn dimension set spawnpoint <name> <x> <y> <z>

# Set game mode for dimension
/wdn dimension set gametype <name> <gamemode>
```

## 🎯 Common Use Cases

### Creative Building World

```bash
/wdn dimension create build void creative
/wdn dimension set spawnpoint build ~ ~ ~
```

### Survival World

```bash
/wdn dimension create survival normal survival
/wdn dimension set spawnpoint survival ~ ~ ~
```

### Minigame Arena

```bash
/wdn dimension create arena flat adventure
/wdn dimension set spawnpoint arena ~ ~ ~
```

### Lobby/Hub World

```bash
/wdn dimension create lobby flat creative
/wdn autoteleport add join lobby
```

## 🔐 Permission Levels

Different commands require different permission levels:

- **Level 2 (Moderator)**: Basic teleportation and dimension info
- **Level 3 (Gamemaster)**: Create dimensions, set spawn points
- **Level 4 (Admin)**: Remove dimensions, advanced configuration

## 🆘 Quick Troubleshooting

**❌ "You don't have permission"**

- Check your permission level with `/op <username>` or server permissions

**❌ "Dimension not found"**

- Use `/wdn dimension list` to see available dimensions
- Check spelling of dimension names (case-sensitive)

**❌ "Failed to create dimension"**

- Ensure you have gamemaster permissions (level 3+)
- Check if dimension name already exists

## 🎉 What's Next?

Now that you know the basics:

1. 📚 Learn more about [🌍 Dimension Management](Dimension-Management.md)
2. 🔧 Explore [📂 Import & Export](Import-Export.md) for existing worlds
3. 🤖 Set up advanced [🤖 Auto-Teleport System](Auto-Teleport-System.md)
4. 🏛️ Create [🏛️ Portal System](Portal-System.md) for seamless travel

---

**💡 Pro Tip**: Start small! Create one or two dimensions first, then expand your server's world
system as you become more comfortable with the commands.
