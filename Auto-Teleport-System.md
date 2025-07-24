# 🤖 Auto-Teleport System

The Auto-Teleport System lets you move players between worlds automatically, based on simple rules
you set. This guide is written for everyone, including young players and people new to Minecraft
servers.

## 🎯 What is Auto-Teleport?

Auto-teleport means players are moved to different worlds or places without typing commands. You set
up rules, and the system does the rest!

### Common Uses

- **Safe spawn after server restart** - Bring players to a safe lobby when server restarts

- **Daily events** - Move players to special areas every day automatically

- **Death recovery** - Send players to a safe place when they die

- **Regular teleportation** - Move players to certain areas when they join

## 🚀 How to Set Up Auto-Teleport Rules

### Simple Rule Examples

```bash
# Send players to lobby when they join the server
/wdn autoteleport add once_per_server_join world_dimension_nexus:lobby_dimension

# Send players to spawn when they die
/wdn autoteleport add on_death world_dimension_nexus:spawn_dimension

# Always send players to a safe zone (continuously active)
/wdn autoteleport add always world_dimension_nexus:safezone_dimension
```

### Advanced Rule Examples (with coordinates)

```bash
# Send players to a specific spot in the lobby when they join
/wdn autoteleport add once_per_server_join world_dimension_nexus:lobby_dimension 0 64 0

# Send players to a safe house when they die
/wdn autoteleport add on_death world_dimension_nexus:safehouse_dimension 100 65 200

# Daily event teleport to specific coordinates
/wdn autoteleport add once_per_day world_dimension_nexus:events_dimension 50 64 50
```

## 🎯 Triggers (When Auto-Teleport Happens)

- **once_after_server_restart**: Moves players after the server restarts

- **once_per_server_join**: Moves players every time they join the server

- **once_per_day**: Moves players once per day automatically

- **once_per_week**: Moves players once per week automatically

- **once_per_month**: Moves players once per month automatically

- **on_death**: Moves players when they die

- **always**: Keeps moving players to a place continuously

## 📋 Managing Auto-Teleport Rules

### See All Rules

```bash
# List all auto-teleport rules
/wdn autoteleport list
```

Shows all your auto-teleport rules, including:

- Trigger type
- Target world
- Coordinates (if set)
- How many times triggered

### Remove a Rule

```bash
# Remove a specific auto-teleport rule
/wdn autoteleport remove once_per_server_join

# Remove another rule
/wdn autoteleport remove on_death
```

### Remove All Rules

```bash
# Remove all auto-teleport rules (use with caution)
/wdn autoteleport clear
```

⚠️ **Warning**: This deletes ALL auto-teleport rules!

## 🏗️ Example Server Setups

### Lobby Server

```bash
# Create a lobby dimension for your server hub
/wdn dimension create lobby_dimension flat creative

# Set the spawn point for the lobby
/wdn dimension set spawnpoint world_dimension_nexus:lobby_dimension 0 64 0

# Automatically teleport players to the lobby when they join
/wdn autoteleport add once_per_server_join world_dimension_nexus:lobby_dimension

# Send players to the lobby when they die
/wdn autoteleport add on_death world_dimension_nexus:lobby_dimension

# Send players to the lobby after server restart
/wdn autoteleport add once_after_server_restart world_dimension_nexus:lobby_dimension
```

### Event Server

```bash
# Create an events dimension for special activities
/wdn dimension create events_dimension normal adventure

# Set the spawn point for the events dimension
/wdn dimension set spawnpoint world_dimension_nexus:events_dimension 0 64 0

# Create a main world for regular gameplay
/wdn dimension create mainworld_dimension normal survival

# Set the spawn point for the main world
/wdn dimension set spawnpoint world_dimension_nexus:mainworld_dimension 0 64 0

# Automatically teleport players to the events dimension once per day
/wdn autoteleport add once_per_day world_dimension_nexus:events_dimension

# Automatically teleport players to the main world when they join
/wdn autoteleport add once_per_server_join world_dimension_nexus:mainworld_dimension
```

### Hardcore Server

```bash
# Create a hardcore dimension for challenging gameplay
/wdn dimension create hardcore_dimension normal survival

# Set the spawn point for the hardcore dimension
/wdn dimension set spawnpoint world_dimension_nexus:hardcore_dimension 0 64 0

# Create a graveyard dimension for dead players
/wdn dimension create graveyard_dimension void spectator

# Set the spawn point for the graveyard
/wdn dimension set spawnpoint world_dimension_nexus:graveyard_dimension 0 100 0

# Send players to the graveyard when they die
/wdn autoteleport add on_death world_dimension_nexus:graveyard_dimension
```

### Recovery Server

```bash
# Create a main world for regular gameplay
/wdn dimension create mainworld_dimension normal survival

# Set the spawn point for the main world
/wdn dimension set spawnpoint world_dimension_nexus:mainworld_dimension 0 64 0

# Create a recovery dimension for safe respawn
/wdn dimension create recovery_dimension flat creative

# Set the spawn point for the recovery dimension
/wdn dimension set spawnpoint world_dimension_nexus:recovery_dimension 0 64 0

# Send players to the recovery dimension after server restart
/wdn autoteleport add once_after_server_restart world_dimension_nexus:recovery_dimension
```

## ⚙️ Coordinates

- Use your current position:

  `/wdn autoteleport add once_per_server_join world_dimension_nexus:lobby_dimension ~ ~ ~`  #
  Teleport to your current position

- Use specific coordinates:

  `/wdn autoteleport add once_per_server_join world_dimension_nexus:lobby_dimension 0 64 0`  #
  Teleport to a specific location

## 💡 Tips

- You can mix and match rules for your server needs

- Always test your rules to make sure they work as expected

- Ask for help if you get stuck—auto-teleport is for everyone!

- Use descriptive dimension names to make commands easier to understand
