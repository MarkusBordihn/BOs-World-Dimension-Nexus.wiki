# 🤖 Auto-Teleport System

The Auto-Teleport System allows you to automatically move players between dimensions based on
specific triggers and timing conditions.

## 🎯 What is Auto-Teleport?

Auto-teleport creates automatic rules that trigger when certain events happen to players or based on
time intervals.
Instead of manually teleporting players, the system does it automatically based on conditions you
set up.

### Common Use Cases

- **Server Restart Recovery**: Teleport players to safe areas after server restarts
- **Daily Events**: Move players to special areas on a daily basis
- **Death Recovery**: Players teleport to a safe area when they die
- **Regular Teleportation**: Continuous teleportation for specific areas

## 🚀 Setting Up Auto-Teleport Rules

### Basic Rule Creation

Create a simple auto-teleport rule:

```bash
# Players go to lobby once per server join
/wdn autoteleport add once_per_server_join lobby

# Players go to spawn when they die
/wdn autoteleport add on_death spawn

# Always teleport players to specific dimension
/wdn autoteleport add always safezone
```

### Advanced Rule Creation

Create rules with specific coordinates:

```bash
# Teleport to specific location in lobby once per server join
/wdn autoteleport add once_per_server_join lobby 0 64 0

# Death teleport to safe house coordinates
/wdn autoteleport add on_death safehouse 100 65 200

# Daily teleport to event area
/wdn autoteleport add once_per_day events 50 64 50
```

## 🎯 Available Triggers

### Once After Server Restart

- **When it activates**: Once after the server has been restarted
- **Use cases**: Recovery systems, server maintenance handling
- **Example**:

```bash
/wdn autoteleport add once_after_server_restart lobby
```

### Once Per Server Join

- **When it activates**: Once each time a player joins the server
- **Use cases**: Lobby systems, spawn areas, welcome zones
- **Example**:

```bash
/wdn autoteleport add once_per_server_join lobby
```

### Once Per Day

- **When it activates**: Once per calendar day
- **Use cases**: Daily events, special areas, time-based content
- **Example**:

```bash
/wdn autoteleport add once_per_day daily_event
```

### Once Per Week

- **When it activates**: Once per week
- **Use cases**: Weekly events, periodic teleportation
- **Example**:

```bash
/wdn autoteleport add once_per_week weekly_challenge
```

### Once Per Month

- **When it activates**: Once per month
- **Use cases**: Monthly events, rare teleportation
- **Example**:

```bash
/wdn autoteleport add once_per_month monthly_special
```

### On Death

- **When it activates**: When a player dies
- **Use cases**: Death recovery, punishment systems, safe zones
- **Example**:

```bash
/wdn autoteleport add on_death safezone
```

### Always

- **When it activates**: Continuously active
- **Use cases**: Forced teleportation areas, restricted zones
- **Example**:

```bash
/wdn autoteleport add always restricted_area
```

## 📋 Managing Auto-Teleport Rules

### Viewing Current Rules

See all active auto-teleport rules:

```bash
/wdn autoteleport list
```

This shows:

- **Trigger type** (once_after_server_restart, once_per_server_join, once_per_day, once_per_week,
  once_per_month, on_death, always)
- **Target dimension**
- **Coordinates** (if specified)
- **Number of times triggered**

### Removing Rules

Remove a specific auto-teleport rule:

```bash
# Remove the server join trigger rule
/wdn autoteleport remove once_per_server_join

# Remove the death trigger rule
/wdn autoteleport remove on_death
```

### Clearing All Rules

Remove all auto-teleport rules at once:

```bash
/wdn autoteleport clear
```

⚠️ **Warning**: This removes ALL auto-teleport rules permanently!

## 🏗️ Common Server Setups

### Lobby Server Setup

Perfect for servers with multiple game modes:

```bash
# Create lobby dimension
/wdn dimension create lobby flat creative
/wdn dimension set spawnpoint lobby 0 64 0

# Set up auto-teleport rules
/wdn autoteleport add once_per_server_join lobby
/wdn autoteleport add on_death lobby
/wdn autoteleport add once_after_server_restart lobby
```

### Event Server Setup

For servers with regular events:

```bash
# Create event dimension
/wdn dimension create events normal adventure
/wdn dimension set spawnpoint events 0 64 0

# Create main world
/wdn dimension create mainworld normal survival
/wdn dimension set spawnpoint mainworld 0 64 0

# Daily event teleportation
/wdn autoteleport add once_per_day events

# Regular players go to main world when joining
/wdn autoteleport add once_per_server_join mainworld
```

### Hardcore Server Setup

For challenging survival servers:

```bash
# Create hardcore survival world
/wdn dimension create hardcore normal survival
/wdn dimension set spawnpoint hardcore 0 64 0

# Create spectator area for dead players
/wdn dimension create graveyard void spectator
/wdn dimension set spawnpoint graveyard 0 100 0

# Death sends to spectator area
/wdn autoteleport add on_death graveyard
```

### Recovery Server Setup

For servers that need restart recovery:

```bash
# Create main world
/wdn dimension create mainworld normal survival
/wdn dimension set spawnpoint mainworld 0 64 0

# Create safe recovery area
/wdn dimension create recovery flat creative
/wdn dimension set spawnpoint recovery 0 64 0

# After server restart, move everyone to recovery area
/wdn autoteleport add once_after_server_restart recovery
```

## ⚙️ Coordinate Handling

### Using Current Position

When setting up rules from your current location:

```bash
# Stand where you want players to teleport
/wdn autoteleport add once_per_server_join lobby ~ ~ ~
```

### Using Specific Coordinates

For precise control:

```bash
# Exact spawn platform coordinates
/wdn autoteleport add once_per_server_join lobby 0 64 0

# Multiple spawn points for different triggers
/wdn autoteleport add on_death safezone 100 65 200
/wdn autoteleport add once_per_day events 50 64 50
```
