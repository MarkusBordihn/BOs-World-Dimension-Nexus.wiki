# 📍 Warp System

The Warp System allows players to create and manage teleportation points (warps) for quick travel
across dimensions and locations. This system supports both private warps (accessible only by the
creator) and public warps (accessible by all players).

## 📋 Overview

The Warp System is a comprehensive teleportation management feature that enhances player mobility
and convenience. It provides:

- 🔒 **Private Warps**: Personal teleportation points accessible only by their creator
- 🌍 **Public Warps**: Shared teleportation points accessible by all players
- ✅ **Name Validation**: Ensures warp names meet requirements and aren't reserved
- ⏱️ **Cooldown System**: Prevents spam teleportation
- 🗑️ **Delayed Deletion**: Temporarily disables warps before permanent removal
- 🌌 **Cross-Dimension Support**: Teleport between different dimensions (configurable)

## 🔑 Warp Types

The system supports two distinct types of warps, each designed for different use cases and access
levels.

### 🔒 Private Warps

- Only accessible by the warp creator
- Each player can have multiple private warps (configurable limit)
- Perfect for personal bases, mining locations, or favorite spots
- Names only need to be unique within the player's own warps

### 🌍 Public Warps

- Accessible by all players on the server
- Names must be globally unique (case-insensitive)
- May require special permissions to create (configurable)
- Ideal for community areas, shops, or server landmarks

## 💻 Commands

The warp system provides an intuitive command interface for all warp operations. For detailed
command information, see [Commands-Warp](Commands-Warp).

### 🎮 Basic Commands

- `/warp create private <name> [description]` - Create a private warp
- `/warp create public <name> [description]` - Create a public warp
- `/warp private [name]` - List private warps or teleport to a specific one
- `/warp public [name]` - List public warps or teleport to a specific one
- `/warp delete <name>` - Delete your own warp
- `/warp list` - List all your warps
- `/warp info <name>` - Show detailed information about a warp

### ⚡ Administrative Commands

Administrative commands provide server moderators with tools to manage warps system-wide.

- `/warp admin list <player>` - List all warps of a specific player
- `/warp admin delete <uuid>` - Delete a warp by UUID
- `/warp admin cleanup` - Remove all expired warps
- `/warp teleport <player> <warp>` - Teleport another player to a warp

## ⚙️ Configuration

The Warp System offers extensive configuration options to adapt to different server needs and player
counts. All settings are managed through the `warp.cfg` file. For complete configuration details,
see [Configuration](Configuration).

### 🔧 Key Configuration Options

#### 🎛️ System Settings

Core system functionality and cross-dimension behavior settings.

- `WarpSystem:Enable` - Enable/disable the entire warp system
- `WarpPermissions:AllowCrossDimensionWarps` - Allow teleportation between dimensions
- `WarpPermissions:RequirePermissionForPublicWarps` - Require moderator permission for public warps

#### 📊 Limits

Player and server-wide warp quantity restrictions to maintain server performance and balance.

- `WarpLimits:MaxPrivateWarpsPerPlayer` - Maximum private warps per player (default: 5)
- `WarpLimits:MaxPublicWarpsPerPlayer` - Maximum public warps per player (default: 2)
- `WarpLimits:MaxTotalPublicWarps` - Maximum total public warps on server (default: 50)

#### ⏰ Timing

Time-based settings that control teleportation behavior and deletion processes.

- `WarpTiming:TeleportCooldownMillis` - Cooldown between teleports (default: 3000ms)
- `WarpTiming:DeletionDelayMillis` - Delay before permanent deletion (default: 300000ms / 5 minutes)

#### 📝 Name Restrictions

Settings that govern warp naming conventions and length requirements.

- `WarpNames:MinNameLength` - Minimum warp name length (default: 3)
- `WarpNames:MaxNameLength` - Maximum warp name length (default: 16)
- `WarpNames:MaxDescriptionLength` - Maximum description length (default: 64)
- `WarpNames:ReservedNames` - Comma-separated list of reserved names

## 📛 Name Requirements

The system enforces specific naming rules to ensure consistency and prevent conflicts with important
server locations.

### ✅ Valid Names

- Must be 3-16 characters long
- Only alphanumeric characters, underscores, and hyphens allowed
- Cannot be a reserved name (spawn, home, admin, etc.)
- Case-insensitive uniqueness for public warps

### 🚫 Reserved Names

The following names are reserved and cannot be used for warps:
`spawn`, `home`, `admin`, `moderator`, `server`, `lobby`, `hub`, `world`, `dimension`, `portal`,
`teleport`, `warp`, `help`, `info`, `list`, `create`, `delete`, `remove`, `set`, `get`

## 🗑️ Deletion System

The warp deletion system implements a two-stage process designed to prevent abuse and provide
recovery options for accidental deletions.

When a warp is deleted, it follows a two-stage process:

1. **⏸️ Immediate Disabling**: The warp becomes inaccessible but remains in storage
2. **🗑️ Delayed Removal**: After the configured delay (default: 5 minutes), the warp is permanently
   deleted

This system prevents abuse where players might use warps as quick save/load mechanisms and provides
a grace period for accidental deletions.

## 📚 Usage Examples

These examples demonstrate common warp operations for both new and experienced users.

### 🏠 Creating Your First Private Warp

```
/warp create private home My main base
```

### 🏪 Creating a Public Warp (if you have permission)

```
/warp create public marketplace Central trading area
```

### 🚀 Teleporting to Warps

```
/warp private home
/warp public marketplace
```

### 📋 Managing Your Warps

```
/warp list                    # Show all your warps
/warp info home              # Show details about a specific warp
/warp delete old_base        # Delete a warp you no longer need
```

## 💡 Best Practices

Guidelines for optimal warp system usage by both players and server administrators.

### 👤 For Players

- Use descriptive names for your warps
- Add descriptions to help remember what each warp is for
- Clean up unused warps to stay within your limit
- Respect the teleport cooldown to avoid spam

### 👨‍💼 For Server Administrators

- Set appropriate limits based on your server size and player count
- Consider requiring permissions for public warps to maintain quality
- Regularly clean up expired warps using `/warp admin cleanup`
- Monitor public warp usage and remove inappropriate ones if needed

## 🔧 Troubleshooting

Common issues and their solutions for both players and administrators.

### ❓ Common Issues

**❌ "Warp name already taken"**

- For private warps: You already have a warp with that name
- For public warps: Another player has already used that name globally
- Solution: Choose a different name

**📊 "You have reached the maximum number of warps"**

- You've hit your warp limit for that type
- Solution: Delete unused warps or ask an administrator to increase limits

**⏱️ "Teleport cooldown active"**

- You're trying to teleport too quickly after a previous teleport
- Solution: Wait for the cooldown to expire (default: 3 seconds)

**⚠️ "Failed to create warp. Name might already be taken."**

- The name is either taken, reserved, or invalid
- Solution: Check name requirements and try a different name

### 👨‍💼 For Administrators

**🚫 Players can't create public warps**

- Check if `RequirePermissionForPublicWarps` is enabled
- Ensure players have the required permission level

**🌌 Cross-dimension warps not working**

- Verify `AllowCrossDimensionWarps` is set to `true`
- Check if the target dimension exists and is accessible

**📊 Too many public warps**

- Check `MaxTotalPublicWarps` setting
- Use `/warp admin cleanup` to remove expired warps
- Consider increasing the limit or removing unused public warps

## 🔗 Integration with Other Systems

The Warp System is designed to work seamlessly with other World Dimension Nexus features and
Minecraft's core systems.

The Warp System integrates seamlessly with:

- 🚀 **Teleportation System**: Uses the same underlying teleport mechanics
- 🔐 **Permission System**: Respects server permission levels for administrative commands
- 🌍 **Dimension Management**: Supports teleportation across custom dimensions

## 🔬 Technical Details

Information about the system's internal workings for administrators and advanced users.

### 💾 Data Storage

- Warps are stored using Minecraft's saved data system
- Each warp includes: UUID, name, description, owner, position, rotation, type, and timestamps
- Automatic cleanup of expired warps on server startup

### ⚡ Performance

- Efficient filtering and searching using Java streams
- Case-insensitive name comparisons for better user experience
- Configurable cooldowns to prevent server strain

### 🔒 Security

- Players can only delete their own warps (unless they're moderators)
- Reserved name system prevents conflicts with important server locations
- Delayed deletion system prevents abuse

## 📖 Related Documentation

Links to additional documentation that complements the warp system.

- 💻 [Commands-Warp](Commands-Warp) - Complete command reference
- ⚙️ [Configuration](Configuration) - Detailed configuration options
- 🚀 [Teleportation-System](Teleportation-System) - Underlying teleport mechanics
- 🔧 [Troubleshooting](Troubleshooting) - General troubleshooting guide
