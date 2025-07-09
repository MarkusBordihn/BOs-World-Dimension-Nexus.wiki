# 🤖 Auto-Teleport Commands

This page provides a complete reference for all auto-teleport commands in World Dimension Nexus.
Auto-teleport creates automatic rules that trigger teleportation based on specific events. All
commands start with `/wdn autoteleport`.

## 🔐 Permission Requirements

- **Level 2 (Moderator)** 🛡️: All auto-teleport commands

## 📝 Command Reference

### Creating Auto-Teleport Rules

#### Add Auto-Teleport to Spawn

```bash
/wdn autoteleport add <trigger> <dimension>
```

**Description**: Creates an auto-teleport rule that sends players to the spawn point of a dimension
when the trigger occurs.

**Parameters**:

- `<trigger>`: When the teleportation should happen (see trigger types below)
- `<dimension>`: Target dimension name

**Examples**:

```bash
/wdn autoteleport add on_death lobby
/wdn autoteleport add on_first_join spawn
/wdn autoteleport add on_server_restart safezone
```

#### Add Auto-Teleport to Specific Location

```bash
/wdn autoteleport add <trigger> <dimension> <x> <y> <z>
```

**Description**: Creates an auto-teleport rule that sends players to specific coordinates when the
trigger occurs.

**Parameters**:

- `<trigger>`: When the teleportation should happen
- `<dimension>`: Target dimension name
- `<x> <y> <z>`: Exact coordinates to teleport to

**Examples**:

```bash
/wdn autoteleport add on_death lobby 0 65 0
/wdn autoteleport add on_first_join creative 100 64 200
```

### Managing Auto-Teleport Rules

#### Remove Auto-Teleport Rule

```bash
/wdn autoteleport remove <trigger>
```

**Description**: Removes an existing auto-teleport rule for the specified trigger.

**Examples**:

```bash
/wdn autoteleport remove on_death
/wdn autoteleport remove on_first_join
```

#### List Auto-Teleport Rules

```bash
/wdn autoteleport list
```

**Description**: Shows all currently configured auto-teleport rules.

#### Clear All Auto-Teleport Rules

```bash
/wdn autoteleport clear
```

**Description**: Removes all auto-teleport rules. Use with caution!

### Advanced Configuration

#### Set Position for Existing Rule

```bash
/wdn autoteleport set position <trigger> <x> <y> <z>
```

**Description**: Updates the teleport position for an existing auto-teleport rule.

**Examples**:

```bash
/wdn autoteleport set position on_death 0 70 0
/wdn autoteleport set position on_first_join 50 64 -100
```

#### Set Countdown Timer

```bash
/wdn autoteleport set countdown <trigger> <seconds>
```

**Description**: Sets a countdown delay (0-60 seconds) before the auto-teleport triggers.

**Parameters**:

- `<seconds>`: Delay in seconds (0-60)

**Examples**:

```bash
/wdn autoteleport set countdown on_death 5
/wdn autoteleport set countdown on_first_join 3
```

#### Set Movement Detection

```bash
/wdn autoteleport set movement_detection <trigger> <true|false>
```

**Description**: Enables or disables movement detection for the trigger. When enabled, player
movement can cancel the teleport countdown.

**Examples**:

```bash
/wdn autoteleport set movement_detection on_death true
/wdn autoteleport set movement_detection on_first_join false
```

## 🎯 Trigger Types

Available triggers for auto-teleport rules:

- **`on_death`** - When a player dies
- **`on_first_join`** - When a player joins the server for the first time
- **`on_server_restart`** - When the server restarts and players reconnect
- **`on_respawn`** - When a player respawns after death

## 💡 Usage Examples

### Basic Server Setup

```bash
# New players start in lobby
/wdn autoteleport add on_first_join lobby

# Players return to lobby when they die
/wdn autoteleport add on_death lobby

# Players return to lobby after server restarts
/wdn autoteleport add on_server_restart lobby
```

### Advanced Setup with Coordinates

```bash
# Specific spawn location in lobby
/wdn autoteleport add on_first_join lobby 0 65 0

# Death teleport with 5-second countdown
/wdn autoteleport add on_death safezone 10 64 10
/wdn autoteleport set countdown on_death 5
/wdn autoteleport set movement_detection on_death true
```

### Managing Rules

```bash
# View current rules
/wdn autoteleport list

# Remove specific rule
/wdn autoteleport remove on_death

# Update position for existing rule
/wdn autoteleport set position on_first_join 100 70 -50

# Clear all rules (emergency reset)
/wdn autoteleport clear
```

## ⚠️ Important Notes

- **Trigger uniqueness**: Each trigger can only have one auto-teleport rule
- **Dimension validation**: Target dimensions must exist before creating rules
- **Movement detection**: Prevents teleport if player moves during countdown
- **Countdown limits**: Maximum 60 seconds delay allowed
- **Permission inheritance**: Players need teleport permissions for auto-teleport to work

## 🔗 Related Commands

- [Teleport Commands](Commands-Teleport.md) - Manual teleportation
- [Dimension Commands](Commands-Dimension.md) - Managing dimensions
- [Auto-Teleport System](Auto-Teleport-System.md) - Detailed system guide
