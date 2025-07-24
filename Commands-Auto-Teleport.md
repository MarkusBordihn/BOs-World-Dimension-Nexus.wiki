# 🤖 Auto-Teleport Commands

This page explains all auto-teleport commands in World Dimension Nexus. The guide is written for
everyone, including young players and people new to Minecraft servers.

## 🔐 Permission Requirements

- **Level 2 (Moderator)** 🛡️: You need this level for all auto-teleport commands

## 📝 Command Reference

### Add Auto-Teleport Rule

```bash
/wdn autoteleport add <trigger> <dimension>
/wdn autoteleport add <trigger> <dimension> <x> <y> <z>
```

**What it does:**

- Moves players to a world or location when something happens (the trigger)

**Parameters:**

- `<trigger>`: When the teleport should happen (see list below)
- `<dimension>`: Name of the world to send players to
- `<x> <y> <z>`: (Optional) Exact coordinates to send players to

**Examples:**

```bash
# Send players to the lobby when they die
/wdn autoteleport add on_death world_dimension_nexus:lobby_dimension

# Send players to the spawn dimension when they join
/wdn autoteleport add once_per_server_join world_dimension_nexus:spawn_dimension

# Send players to a specific spot in the lobby when they die
/wdn autoteleport add on_death world_dimension_nexus:lobby_dimension 0 65 0

# Send players to a specific spot in the creative dimension when they join
/wdn autoteleport add once_per_server_join world_dimension_nexus:creative_dimension 100 64 200
```

### Remove Auto-Teleport Rule

```bash
/wdn autoteleport remove <trigger>
```

**What it does:**

- Deletes the auto-teleport rule for the chosen trigger

**Examples:**

```bash
# Remove the death teleport rule
/wdn autoteleport remove on_death

# Remove the server join rule
/wdn autoteleport remove once_per_server_join
```

### List Auto-Teleport Rules

```bash
/wdn autoteleport list
```

**What it does:**

- Shows all current auto-teleport rules

### Clear All Auto-Teleport Rules

```bash
/wdn autoteleport clear
```

**What it does:**

- Deletes all auto-teleport rules. Use with caution!

### Advanced Settings

#### Change Position for a Rule

```bash
/wdn autoteleport set position <trigger> <x> <y> <z>
```

**What it does:**

- Updates the teleport location for an existing rule

**Examples:**

```bash
# Change the position for the death teleport rule
/wdn autoteleport set position on_death 50 70 -25

# Update the server join teleport location
/wdn autoteleport set position once_per_server_join 0 65 0
```

#### Set Countdown Timer

```bash
/wdn autoteleport set countdown <trigger> <seconds>
```

**What it does:**

- Adds a delay (0-60 seconds) before teleport happens

**Examples:**

```bash
# Add a 5 second countdown before teleporting on death
/wdn autoteleport set countdown on_death 5

# Add a 3 second countdown for server join teleport
/wdn autoteleport set countdown once_per_server_join 3
```

#### Set Movement Detection

```bash
/wdn autoteleport set movement_detection <trigger> <true|false>
```

**What it does:**

- If true, moving cancels the teleport countdown

**Examples:**

```bash
# Cancel teleport if player moves before countdown ends
/wdn autoteleport set movement_detection on_death true

# Don't cancel teleport if player moves
/wdn autoteleport set movement_detection on_death false
```

## 🎯 Trigger Types

- **`once_after_server_restart`**: When the server restarts and players reconnect
- **`once_per_server_join`**: Each time a player joins the server
- **`once_per_day`**: Once per day
- **`once_per_week`**: Once per week
- **`once_per_month`**: Once per month
- **`on_death`**: When a player dies
- **`always`**: Always active (continuously teleports players)

## 💡 Usage Examples

### Basic Setup

```bash
# Send players to the lobby when they join
/wdn autoteleport add once_per_server_join world_dimension_nexus:lobby_dimension

# Send players to the lobby when they die
/wdn autoteleport add on_death world_dimension_nexus:lobby_dimension

# Send players to the lobby after server restart
/wdn autoteleport add once_after_server_restart world_dimension_nexus:lobby_dimension
```

### Advanced Setup

```bash
# Send players to a specific spot in the lobby when they join
/wdn autoteleport add once_per_server_join world_dimension_nexus:lobby_dimension 0 65 0

# Send players to a safezone when they die
/wdn autoteleport add on_death world_dimension_nexus:safezone_dimension 10 64 10

# Add a 5 second countdown before teleporting on death
/wdn autoteleport set countdown on_death 5

# Cancel teleport if player moves before countdown ends
/wdn autoteleport set movement_detection on_death true
```

### Managing Rules

```bash
# List all auto-teleport rules
/wdn autoteleport list

# Remove the death teleport rule
/wdn autoteleport remove on_death

# Change the position for the server join rule
/wdn autoteleport set position once_per_server_join 100 70 -50

# Remove all auto-teleport rules (use with caution)
/wdn autoteleport clear
```

## ⚠️ Important Notes

- Each trigger can only have one rule
- The world must exist before you create a rule
- Movement detection stops teleport if you move during countdown
- Maximum countdown is 60 seconds
- You need teleport permissions for auto-teleport to work

## 🔗 Related Commands

- [Teleport Commands](Commands-Teleport.md) - Manual teleportation
- [Dimension Commands](Commands-Dimension.md) - Managing worlds
- [Auto-Teleport System](Auto-Teleport-System.md) - How auto-teleport works
