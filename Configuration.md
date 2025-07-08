# 🔧 Configuration

World Dimension Nexus can be customized through configuration files and in-game settings to match
your server's specific needs.

## 📁 Configuration Files

The mod creates several configuration files in the `config/worlddimensionnexus/` directory:

### Main Configuration Files

- `dimension-config.json` - Dimension creation and management settings
- `teleport-config.json` - Teleportation behavior and cooldowns
- `portal-config.json` - Portal system configuration
- `auto-teleport-config.json` - Auto-teleport system settings

## ⚙️ Dimension Configuration

### Default Settings

```json
{
  "defaultGameMode": "survival",
  "defaultWorldType": "void",
  "allowCustomNames": true,
  "maxDimensions": 50,
  "enableAutoSave": true,
  "autoSaveInterval": 300
}
```

### Configuration Options

**`defaultGameMode`**

- **Values**: `"survival"`, `"creative"`, `"adventure"`, `"spectator"`
- **Default**: `"survival"`
- **Description**: Default game mode for new dimensions

**`defaultWorldType`**

- **Values**: `"void"`, `"flat"`, `"normal"`, `"skyblock"`
- **Default**: `"void"`
- **Description**: Default world generation type

**`allowCustomNames`**

- **Values**: `true`, `false`
- **Default**: `true`
- **Description**: Allow custom dimension names or use auto-generated names

**`maxDimensions`**

- **Values**: 1-100
- **Default**: 50
- **Description**: Maximum number of custom dimensions allowed

**`enableAutoSave`**

- **Values**: `true`, `false`
- **Default**: `true`
- **Description**: Automatically save dimension data

**`autoSaveInterval`**

- **Values**: 60-3600 (seconds)
- **Default**: 300 (5 minutes)
- **Description**: How often to save dimension data

## 🚀 Teleportation Configuration

### Cooldown Settings

```json
{
  "playerCooldown": 5,
  "moderatorCooldown": 2,
  "adminCooldown": 0,
  "emergencyCooldown": 0,
  "cooldownBypass": ["death", "first_join"]
}
```

### Safety Settings

```json
{
  "enableSafetyChecks": true,
  "maxSearchRadius": 16,
  "allowVoidTeleports": false,
  "requireSolidGround": true,
  "preventSuffocation": true
}
```

### Configuration Options

**Cooldown Settings:**

- `playerCooldown` - Cooldown for regular players (seconds)
- `moderatorCooldown` - Cooldown for moderators (seconds)
- `adminCooldown` - Cooldown for administrators (seconds)
- `emergencyCooldown` - Cooldown for emergency teleports (seconds)
- `cooldownBypass` - Triggers that ignore cooldowns

**Safety Settings:**

- `enableSafetyChecks` - Enable teleportation safety validation
- `maxSearchRadius` - Maximum blocks to search for safe location
- `allowVoidTeleports` - Allow teleporting into void areas
- `requireSolidGround` - Require solid block beneath teleport location
- `preventSuffocation` - Ensure 2 blocks of air space above player

## 🤖 Auto-Teleport Configuration

### Trigger Settings

```json
{
  "enableJoinTeleport": true,
  "enableDeathTeleport": true,
  "enableRespawnTeleport": true,
  "enableFirstJoinTeleport": true,
  "delayJoinTeleport": 1,
  "delayDeathTeleport": 0,
  "delayRespawnTeleport": 1
}
```

### Advanced Settings

```json
{
  "preserveGameMode": true,
  "showTeleportMessages": true,
  "logTeleportEvents": true,
  "maxRulesPerTrigger": 1
}
```

## 🏛️ Portal Configuration

```json
{
  "enablePortals": true,
  "portalActivationDelay": 2,
  "portalCooldown": 5,
  "maxPortalDistance": 1000,
  "allowCrossServerPortals": false
}
```

## 🔐 Permission Configuration

### Permission Levels

```json
{
  "teleportPermission": 2,
  "dimensionInfoPermission": 2,
  "dimensionCreatePermission": 3,
  "dimensionRemovePermission": 4,
  "importExportPermission": 4,
  "debugPermission": 4
}
```

### Permission Mapping

- **Level 0**: Regular players (no mod commands)
- **Level 1**: Trusted players (reserved for future use)
- **Level 2**: Moderators (teleport, view info)
- **Level 3**: Gamemasters (create/modify dimensions)
- **Level 4**: Administrators (all features)

## 📊 Performance Configuration

### Memory Settings

```json
{
  "maxChunkLoadRadius": 10,
  "unloadEmptyDimensions": true,
  "dimensionUnloadDelay": 600,
  "maxConcurrentTeleports": 10
}
```

### Cache Settings

```json
{
  "enableDimensionCache": true,
  "cacheExpirationTime": 300,
  "maxCacheSize": 100,
  "preloadDimensions": ["lobby", "spawn"]
}
```

## 🎯 Common Configuration Scenarios

### High-Traffic Server

For servers with many players:

```json
{
  "playerCooldown": 10,
  "maxConcurrentTeleports": 5,
  "unloadEmptyDimensions": true,
  "dimensionUnloadDelay": 300
}
```

### Creative Building Server

For creative-focused servers:

```json
{
  "defaultGameMode": "creative",
  "defaultWorldType": "void",
  "playerCooldown": 2,
  "enableSafetyChecks": false
}
```

### Minigame Server

For minigame and event servers:

```json
{
  "defaultGameMode": "adventure",
  "defaultWorldType": "flat",
  "playerCooldown": 1,
  "enableJoinTeleport": true,
  "delayJoinTeleport": 0
}
```

### Hardcore Survival Server

For challenging survival gameplay:

```json
{
  "defaultGameMode": "survival",
  "playerCooldown": 30,
  "enableDeathTeleport": false,
  "requireSolidGround": true
}
```

## 🔄 Applying Configuration Changes

### Reload Configuration

Most configuration changes require a server restart, but some can be reloaded:

```bash
# Reload teleport settings (if supported)
/wdn debug reload config

# Full server restart (recommended)
/stop
# Start server again
```

### Configuration Validation

The mod validates configuration on startup:

- **Invalid values** are replaced with defaults
- **Warning messages** appear in server console
- **Error logs** show configuration issues

## 🛠️ Advanced Configuration

### Custom World Types

Add custom world generation types by:

1. **Creating datapack** with custom dimension types
2. **Registering** in the configuration
3. **Using** in dimension creation commands

### Integration Settings

For integration with other mods:

```json
{
  "enableModIntegration": true,
  "compatibilityMode": "auto",
  "customPermissionProvider": "none"
}
```

### Debug Configuration

For troubleshooting and development:

```json
{
  "enableDebugLogging": false,
  "logTeleportDetails": false,
  "showPerformanceMetrics": false,
  "dumpConfigOnStartup": false
}
```

## 📝 Configuration Best Practices

### Performance Optimization

1. **Set appropriate cooldowns** to prevent spam
2. **Enable dimension unloading** for memory efficiency
3. **Limit concurrent teleports** on high-traffic servers
4. **Cache frequently used dimensions**

### Security Considerations

1. **Set proper permission levels** for different commands
2. **Disable dangerous features** if not needed
3. **Enable logging** for audit trails
4. **Restrict import/export** to trusted administrators

### User Experience

1. **Keep cooldowns reasonable** - not too long to be annoying
2. **Enable safety checks** to prevent player frustration
3. **Show helpful messages** during teleportation
4. **Preserve game modes** when appropriate

## 🔧 Configuration Templates

### Template: Lobby Server

```json
{
  "dimension-config.json": {
    "defaultGameMode": "adventure",
    "defaultWorldType": "flat",
    "maxDimensions": 20
  },
  "teleport-config.json": {
    "playerCooldown": 3,
    "enableSafetyChecks": true
  },
  "auto-teleport-config.json": {
    "enableJoinTeleport": true,
    "delayJoinTeleport": 1,
    "showTeleportMessages": true
  }
}
```

### Template: Creative Server

```json
{
  "dimension-config.json": {
    "defaultGameMode": "creative",
    "defaultWorldType": "void",
    "maxDimensions": 100
  },
  "teleport-config.json": {
    "playerCooldown": 1,
    "enableSafetyChecks": false
  }
}
```

## 🔗 Related Documentation

- [📦 Installation](Installation.md) - Setting up the mod
- [🔐 Permissions](Permissions.md) - Permission system details
- [🐛 Troubleshooting](Troubleshooting.md) - Solving configuration issues
- [📋 Commands Overview](Commands-Overview.md) - Available commands

---

**💡 Pro Tip**: Start with default configuration and gradually adjust settings based on your server's
specific needs and player feedback!
