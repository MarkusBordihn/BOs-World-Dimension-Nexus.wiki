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
/wdn autoteleport add once_per_server_join spawn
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
/wdn autoteleport add on_death lobby 0 64 0
/wdn autoteleport add once_per_day events 100 65 200
/wdn autoteleport add on_server_restart safehouse 50 70 -30
```

### Managing Auto-Teleport Rules

#### Remove Auto-Teleport Rule

```bash
/wdn autoteleport remove <trigger>
```

**Description**: Removes an existing auto-teleport rule.

**Parameters**:

- `<trigger>`: The trigger type to remove

**Examples**:

```bash
/wdn autoteleport remove on_death
/wdn autoteleport remove once_per_server_join
```

#### Set Auto-Teleport Position

```bash
/wdn autoteleport set position <trigger> <x> <y> <z>
```

**Description**: Updates the target coordinates for an existing auto-teleport rule.

**Parameters**:

- `<trigger>`: Existing trigger to modify
- `<x> <y> <z>`: New coordinates

**Examples**:

```bash
/wdn autoteleport set position on_death 0 64 0
/wdn autoteleport set position once_per_day 150 80 250
```

#### Set Auto-Teleport Dimension

```bash
/wdn autoteleport set dimension <trigger> <dimension>
```

**Description**: Changes the target dimension for an existing auto-teleport rule.

**Parameters**:

- `<trigger>`: Existing trigger to modify
- `<dimension>`: New target dimension

**Examples**:

```bash
/wdn autoteleport set dimension on_death newlobby
/wdn autoteleport set dimension once_per_server_join spawn
```

#### Enable/Disable Auto-Teleport Rules

```bash
/wdn autoteleport set enabled <trigger> <true|false>
```

**Description**: Temporarily enables or disables an auto-teleport rule without deleting it.

**Parameters**:

- `<trigger>`: Trigger to enable/disable
- `<true|false>`: Enable (true) or disable (false)

**Examples**:

```bash
/wdn autoteleport set enabled on_death false
/wdn autoteleport set enabled once_per_day true
```

### Information Commands

#### List Auto-Teleport Rules

```bash
/wdn autoteleport list
```

**Description**: Shows all configured auto-teleport rules and their current status.

**Example Output**:

```
Auto-teleport rules:
✅ on_death → lobby (0, 64, 0) [ENABLED]
✅ once_per_server_join → spawn [ENABLED]
❌ once_per_day → events (100, 65, 200) [DISABLED]
```

#### Get Auto-Teleport Rule Info

```bash
/wdn autoteleport info <trigger>
```

**Description**: Shows detailed information about a specific auto-teleport rule.

**Examples**:

```bash
/wdn autoteleport info on_death
/wdn autoteleport info once_per_server_join
```

## 🎯 Trigger Types

### Death-Based Triggers

- **`on_death`**: Triggers when a player dies
- **`on_void_death`**: Triggers specifically when a player dies in the void

### Join-Based Triggers

- **`on_server_join`**: Triggers every time a player joins the server
- **`once_per_server_join`**: Triggers only on the first join per server session
- **`on_first_join`**: Triggers only when a player joins the server for the very first time

### Time-Based Triggers

- **`once_per_day`**: Triggers once per real-world day (24 hours)
- **`once_per_hour`**: Triggers once per real-world hour
- **`on_server_restart`**: Triggers when the server starts up

### Event-Based Triggers

- **`on_dimension_enter`**: Triggers when entering any dimension
- **`on_dimension_leave`**: Triggers when leaving any dimension

## 💡 Usage Examples

### Server Lobby System

```bash
# New players go to lobby on first join
/wdn autoteleport add on_first_join lobby

# All players return to lobby when they die
/wdn autoteleport add on_death lobby 0 64 0

# Players go to spawn after server restarts
/wdn autoteleport add on_server_restart spawn
```

### Event Management

```bash
# Daily event teleportation
/wdn autoteleport add once_per_day events 100 65 200

# Special event area for first-time joiners
/wdn autoteleport add on_first_join welcome_area 50 70 50
```

### Safety System

```bash
# Void death protection
/wdn autoteleport add on_void_death safezone

# Server restart recovery
/wdn autoteleport add on_server_restart main_spawn 0 64 0
```

### Temporary Event Setup

```bash
# Add temporary Christmas event teleport
/wdn autoteleport add once_per_day christmas_event 200 80 300

# Disable it after the event
/wdn autoteleport set enabled once_per_day false

# Remove it completely
/wdn autoteleport remove once_per_day
```

## 🛡️ Safety Features

### Automatic Safety Checks

- All auto-teleports use the same safety system as manual teleports
- Safe landing guaranteed (no suffocation, void, or lava teleports)
- Fallback to dimension spawn if target location becomes unsafe

### Rule Validation

- Dimensions must exist before creating auto-teleport rules
- Coordinates are validated for safety
- Disabled rules are preserved but not executed

### Player Protection

- Auto-teleports respect player game modes
- No teleportation during combat (if combat system is present)
- Cooldowns prevent spam teleportation

## 🎮 Best Practices

### For Server Setup

1. **Start Simple**: Begin with basic rules like `on_death` to lobby
2. **Test Thoroughly**: Test all triggers before enabling on live server
3. **Use Coordinates**: Specify exact coordinates for important locations
4. **Plan Fallbacks**: Ensure target dimensions have safe spawn points

### For Events

1. **Temporary Rules**: Use enable/disable instead of add/remove for events
2. **Clear Communication**: Inform players about auto-teleport rules
3. **Safe Locations**: Always test teleport destinations for safety
4. **Backup Plans**: Have manual teleport options available

### Common Setups

```bash
# Basic server setup
/wdn autoteleport add on_first_join lobby
/wdn autoteleport add on_death lobby
/wdn autoteleport add on_server_restart spawn

# Advanced server with events
/wdn autoteleport add on_first_join tutorial
/wdn autoteleport add on_death respawn_area 0 64 0
/wdn autoteleport add once_per_day daily_rewards 100 65 100
/wdn autoteleport add on_void_death emergency_platform 0 100 0
```

## 🚨 Common Issues & Solutions

**"Trigger already exists"**

- Use `/wdn autoteleport remove <trigger>` first, then add the new rule
- Or use `/wdn autoteleport set` commands to modify existing rules

**"Dimension not found"**

- Verify dimension exists: `/wdn dimension list`
- Create the dimension first: `/wdn dimension create <name>`

**"Invalid trigger type"**

- Check available triggers in this documentation
- Use tab completion for valid trigger suggestions

**"Auto-teleport not working"**

- Check if rule is enabled: `/wdn autoteleport list`
- Verify target dimension is loaded
- Check server logs for errors

**"Players teleporting too frequently"**

- Some triggers may fire more often than expected
- Use more specific triggers (e.g., `once_per_server_join` instead of `on_server_join`)
- Consider using cooldown systems

## 🔗 Related Commands

- [`/wdn dimension create`](Commands-Dimension.md#create-basic-dimension) - Create target dimensions
- [`/wdn teleport dimension`](Commands-Teleport.md#teleport-to-dimension) - Manual teleportation
- [`/wdn dimension set spawnpoint`](Commands-Dimension.md#set-spawn-point) - Set safe spawn points
  for auto-teleport targets
