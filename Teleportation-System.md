# 🚀 Teleportation System

The teleportation system in World Dimension Nexus provides seamless travel between dimensions with
safety features, cooldowns, and history tracking.

## 🎯 Basic Teleportation

### Teleporting Yourself

Travel to any dimension instantly:

```bash
# Teleport to a specific dimension
/wdn teleport dimension creative

# Go back to your previous location
/wdn teleport back
```

### Teleporting Other Players

Moderators can teleport other players:

```bash
# Send a player to a dimension
/wdn teleport dimension survival PlayerName

# Bring a player back to their previous location
/wdn teleport back PlayerName
```

## 🛡️ Safety Features

### Safe Landing

The teleportation system includes several safety mechanisms:

- **Ground Detection**: Always lands on solid blocks
- **Void Protection**: Prevents teleporting into the void
- **Suffocation Prevention**: Ensures 2 blocks of air space above landing spot
- **Lava/Fire Protection**: Avoids dangerous blocks

### Fallback Mechanisms

If the target location is unsafe:

1. **Nearby Safe Spot**: Searches for safe locations within 16 blocks
2. **Dimension Spawn**: Falls back to dimension's spawn point
3. **World Spawn**: Ultimate fallback to main world spawn

## ⏰ Cooldown System

### Default Cooldowns

Teleportation has built-in cooldowns to prevent spam:

- **Regular Players**: 5 seconds between teleports
- **Moderators**: 2 seconds between teleports
- **Admins**: No cooldown

### Cooldown Messages

Players see helpful messages during cooldowns:

```
You must wait 3 more seconds before teleporting again.
```

### Bypassing Cooldowns

Administrators can configure or bypass cooldowns:

- Emergency teleports ignore cooldowns
- Certain triggers (like death) bypass cooldowns
- Server operators can modify cooldown times

## 📚 Teleport History

### Back Command

The system remembers your last location:

```bash
/wdn teleport back
```

### History Tracking

The system tracks:

- **Previous dimension**
- **Exact coordinates**
- **Timestamp** of last teleport
- **Reason** for teleport (command, auto-teleport, etc.)

### Multiple Back Steps

Currently supports one level of "back" - your immediate previous location. Future versions may
support multiple history levels.

## 🎮 Game Mode Handling

### Automatic Game Mode Switching

When teleporting between dimensions:

1. **Save Current Mode**: Your current game mode is remembered
2. **Apply Dimension Mode**: Switch to the target dimension's default game mode
3. **Restore on Return**: When using `/wdn teleport back`, your previous game mode is restored

### Example Flow

```bash
# You're in survival mode in the overworld
/wdn teleport dimension creative
# Now in creative mode in creative dimension

/wdn teleport back
# Back in overworld, restored to survival mode
```

### Game Mode Persistence

Game modes are tracked per dimension:

- Each dimension remembers your last game mode there
- Switching between dimensions maintains appropriate modes
- Administrators can override this behavior

## 🌐 Cross-Dimension Features

### Inventory Management

**Current Behavior**: Inventory is shared across all dimensions

**Planned Features**:

- Per-dimension inventories
- Selective inventory sharing
- Inventory templates for specific dimensions

### Experience and Stats

Player data that persists across dimensions:

- **Experience points and levels**
- **Achievements and advancements**
- **Statistics and scoreboards**
- **Team memberships**

## 🔧 Advanced Teleportation

### Coordinate-Specific Teleports

While not directly available via commands, the system supports teleporting to specific coordinates
through:

- Auto-teleport rules with coordinates
- Portal systems (future feature)
- API calls for developers

### Batch Teleportation

Teleport multiple players at once:

```bash
# Using selectors (if you have the permissions)
/wdn teleport dimension creative @a[team=builders]
```

### Emergency Teleportation

For stuck players or emergency situations:

- **No cooldown**: Emergency teleports bypass cooldowns
- **Force teleport**: Overrides safety checks if necessary
- **Admin override**: Higher permission levels can force teleports

## 📊 Teleport Analytics

### Tracking Information

The system logs:

- Number of teleports per player
- Most used dimensions
- Failed teleport attempts
- Performance metrics

### Usage Statistics

Administrators can review:

- Popular dimensions
- Teleport patterns
- Server performance impact
- Player movement trends

## ⚠️ Error Handling

### Common Teleport Failures

**❌ "Dimension not found"**

```
Error: Could not find dimension 'creatve'
Suggestion: Did you mean 'creative'?
```

**❌ "Unsafe destination"**

```
Error: Destination is not safe. Teleporting to dimension spawn instead.
```

**❌ "Permission denied"**

```
Error: You don't have permission to teleport to this dimension.
```

**❌ "Cooldown active"**

```
Error: You must wait 3 more seconds before teleporting.
```

### Troubleshooting Tips

1. **Check dimension names**: Use `/wdn dimension list` to verify names
2. **Verify permissions**: Ensure you have moderator level (2+)
3. **Wait for cooldown**: Respect the cooldown timer
4. **Report stuck situations**: Contact administrators if repeatedly failing

## 🎯 Best Practices

### For Players

- **Use `/wdn teleport back`** frequently to return to important locations
- **Wait for cooldowns** instead of spamming commands
- **Check dimension names** with tab completion
- **Report issues** if teleports fail repeatedly

### For Administrators

- **Set appropriate spawn points** for all dimensions
- **Monitor teleport logs** for issues
- **Configure cooldowns** based on server needs
- **Test new dimensions** before opening to players

### For Server Performance

- **Limit rapid teleportation** with appropriate cooldowns
- **Monitor chunk loading** across multiple dimensions
- **Balance player distribution** across dimensions
- **Regular cleanup** of unused dimensions

## 🔮 Future Features

### Planned Enhancements

- **Teleport requests**: Players can request teleports to other players
- **Teleport invitations**: Invite players to your dimension
- **Waypoints system**: Save and name favorite locations
- **Portal integration**: Physical portals for teleportation
- **Multi-step history**: Go back multiple teleports

### API Integration

For developers:

- **Custom teleport triggers**
- **Plugin integration**
- **Event handling**
- **Custom safety checks**

## 🔗 Related Documentation

- [🌍 Dimension Management](Dimension-Management.md) - Creating and managing destinations
- [🤖 Auto-Teleport System](Auto-Teleport-System.md) - Automated teleportation rules
- [🏛️ Portal System](Portal-System.md) - Physical teleportation methods
- [🔐 Permissions](Permissions.md) - Access control and security

---

**💡 Pro Tip**: Use the back command frequently!
It's one of the most useful features for quick navigation between your current work areas.
