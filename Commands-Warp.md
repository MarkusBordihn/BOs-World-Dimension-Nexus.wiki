# 💻 Warp Commands

This page provides a complete reference for all warp-related commands in the World Dimension Nexus
mod.

## 📋 Command Overview

The `/warp` command is the main entry point for all warp functionality. All commands support tab
completion for easier usage.

## 👤 Player Commands

### 🏗️ Creating Warps

#### 🔒 Create Private Warp

```
/warp create private <name>
/warp create private <name> <description>
```

Creates a private warp at your current location that only you can access.

**📝 Parameters:**

- `name` - The name for your warp (3-16 characters, alphanumeric with underscore/hyphen)
- `description` - Optional description for the warp (max 64 characters)

**💡 Examples:**

```
/warp create private home
/warp create private base My main base location
/warp create private mine Diamond mining area
```

**✅ Requirements:**

- Must be within your private warp limit (default: 5)
- Name must be unique among your private warps
- Name cannot be reserved

#### 🌍 Create Public Warp

```
/warp create public <name>
/warp create public <name> <description>
```

Creates a public warp at your current location that all players can access.

**📝 Parameters:**

- `name` - The name for the warp (must be globally unique)
- `description` - Optional description for the warp

**💡 Examples:**

```
/warp create public spawn
/warp create public market Central marketplace
/warp create public arena PvP fighting arena
```

**✅ Requirements:**

- Must be within your public warp limit (default: 2)
- May require moderator permission (configurable)
- Name must be globally unique (case-insensitive)
- Must be within server's total public warp limit

### 🚀 Using Warps

#### 🔒 List and Use Private Warps

```
/warp private
/warp private <name>
```

Without a name, lists all your private warps. With a name, teleports you to that private warp.

**💡 Examples:**

```
/warp private                # Lists all your private warps
/warp private home          # Teleports to your "home" warp
/warp private base          # Teleports to your "base" warp
```

#### 🌍 List and Use Public Warps

```
/warp public
/warp public <name>
```

Without a name, lists all available public warps. With a name, teleports you to that public warp.

**💡 Examples:**

```
/warp public                # Lists all public warps
/warp public spawn          # Teleports to the "spawn" warp
/warp public market         # Teleports to the "market" warp
```

### 📋 Managing Warps

#### 📊 List All Your Warps

```
/warp list
```

Shows all warps you own, both private and public, organized by type.

#### ℹ️ Warp Information

```
/warp info <name>
```

Shows detailed information about a specific warp you have access to.

**📝 Parameters:**

- `name` - Name of the warp to inspect

**💡 Example:**

```
/warp info home
```

**📊 Output includes:**

- Warp name and type
- Description (if set)
- Dimension
- Exact coordinates

#### 🗑️ Delete Warp

```
/warp delete <name>
```

Deletes one of your warps. The warp is first disabled, then permanently removed after a delay.

**📝 Parameters:**

- `name` - Name of your warp to delete

**💡 Examples:**

```
/warp delete old_base
/warp delete unused_mine
```

**⚠️ Notes:**

- You can only delete your own warps
- Warps are disabled immediately but deleted after a delay (default: 5 minutes)
- This prevents accidental permanent loss

## 👨‍💼 Moderator Commands

These commands require moderator permissions (permission level 2 or higher).

### 🚀 Teleport Players

```
/warp teleport <player> <warp_name>
```

Teleports another player to a specific warp.

**📝 Parameters:**

- `player` - Target player name
- `warp_name` - Name of the warp to teleport to

**💡 Example:**

```
/warp teleport Steve spawn
/warp teleport Alex market
```

**ℹ️ Notes:**

- Respects the target player's teleport cooldown
- Can teleport to any accessible warp
- Useful for helping stuck players or administrative purposes

### ⚡ Administrative Management

#### 📊 List Player Warps

```
/warp admin list <player>
```

Shows all warps owned by a specific player, including disabled ones.

**📝 Parameters:**

- `player` - Player whose warps to list

**💡 Example:**

```
/warp admin list Steve
```

**📊 Output includes:**

- Warp names and types
- Status (enabled/disabled)
- Partial UUID for identification

#### 🗑️ Delete Warp by UUID

```
/warp admin delete <warp_uuid>
```

Permanently deletes a warp by its UUID, bypassing the normal delay.

**📝 Parameters:**

- `warp_uuid` - The UUID of the warp to delete

**💡 Example:**

```
/warp admin delete 12345678-1234-1234-1234-123456789abc
```

**⚠️ Notes:**

- Use `/warp admin list <player>` to find warp UUIDs
- Immediately removes the warp without delay
- Use with caution - this action cannot be undone

#### 🧹 Cleanup Expired Warps

```
/warp admin cleanup
```

Manually triggers cleanup of all expired warps that are past their deletion delay.

**ℹ️ Notes:**

- Automatically runs on server startup
- Useful for immediate cleanup after configuration changes
- Shows how many warps were removed

## 🔐 Command Permissions

| Command Group             | Permission Level    | Notes                                           |
|---------------------------|---------------------|-------------------------------------------------|
| 🎮 Basic warp usage       | All players         | Creating, using, managing own warps             |
| 🌍 Public warp creation   | All players*        | *May require moderator permission if configured |
| 🚀 Player teleportation   | Moderator (Level 2) | Teleporting other players                       |
| ⚡ Administrative commands | Moderator (Level 2) | Managing all warps, cleanup                     |

## ❌ Error Messages and Solutions

### ❓ Common Error Messages

**❌ "Warp system is disabled on this server."**

- The warp system has been disabled in the configuration
- Contact a server administrator

**❌ "Invalid warp name. Must be 3-16 characters, alphanumeric with underscore/hyphen only."**

- Your warp name doesn't meet the requirements
- Use only letters, numbers, underscores, and hyphens
- Ensure the name is between 3-16 characters

**🚫 "Warp name 'spawn' is reserved and cannot be used."**

- You're trying to use a reserved name
- Choose a different name that isn't in the reserved list

**📊 "You have reached the maximum number of private warps (5)."**

- You've hit your warp limit for that type
- Delete unused warps or ask an administrator to increase the limit

**❌ "Failed to create warp. Name might already be taken."**

- For private warps: You already have a warp with that name
- For public warps: Another player has used that name globally
- Choose a different, unique name

**🔍 "Private warp not found: home"**

- You don't have a private warp with that name
- Use `/warp private` to see your available warps
- Check spelling and capitalization

**⏱️ "Teleport cooldown active. Wait X more seconds."**

- You're trying to teleport too quickly after a previous teleport
- Wait for the cooldown to expire before trying again

**🚫 "You don't have permission to create public warps."**

- Public warp creation requires special permission on this server
- Contact a server administrator for permission

## 🎯 Tab Completion

All warp commands support intelligent tab completion:

- **🏷️ Warp names**: Suggests only warps you have access to
- **👤 Player names**: Suggests online players for admin commands
- **⌨️ Command structure**: Guides you through the command syntax

## 💡 Best Practices

### 📝 Naming Conventions

- Use descriptive names: `mine_diamonds` instead of `m1`
- Keep names short but meaningful
- Use consistent naming patterns for easier management

### 📋 Organization

- Use descriptions to add context: `/warp create private base Main survival base`
- Group related warps with similar prefixes: `farm_wheat`, `farm_carrots`
- Regularly clean up unused warps

### 🎮 Usage Tips

- Check your warp list regularly: `/warp list`
- Use warp info before teleporting to unfamiliar public warps: `/warp info market`
- Respect teleport cooldowns to avoid frustration

## 🔗 Integration with Other Commands

Warp commands work alongside other mod features:

- Can teleport across dimensions (if enabled)
- Respects the same teleport mechanics as other teleportation commands
- Integrates with the permission system for administrative functions

## 📖 Related Commands

- 🚀 [Teleport Commands](Commands-Teleport) - Direct teleportation commands
- 🏠 [Spawn Commands](Commands-Spawn) - Spawn point management
- 🌀 [Portal Commands](Commands-Portal) - Portal-based teleportation
