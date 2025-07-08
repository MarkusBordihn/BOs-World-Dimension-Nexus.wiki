# 🐛 Troubleshooting

This guide helps you solve common issues with World Dimension Nexus and provides diagnostic steps
for more complex problems.

## 🚨 Common Issues

### Command Not Found Errors

**❌ Problem**: `/wdn` command not recognized

```
Unknown command. Type "/help" for help.
```

**✅ Solutions**:

1. **Check mod installation**: Verify the mod file is in the `mods` folder
2. **Check server logs**: Look for mod loading errors during startup
3. **Verify mod version**: Ensure compatibility with your Minecraft/NeoForge version
4. **Restart server**: Some installations require a server restart

### Permission Errors

**❌ Problem**: "You don't have permission" messages

```
You don't have permission to use this command.
```

**✅ Solutions**:

1. **Check permission level**: Use `/op <username>` to grant operator status
2. **Verify requirements**: Different commands need different permission levels
    - Level 2: Basic teleportation and info
    - Level 3: Dimension creation
    - Level 4: Advanced features and removal
3. **Server permission plugins**: Check if other permission mods are interfering

### Dimension Creation Failures

**❌ Problem**: Dimension creation fails

```
Failed to create dimension 'mydimension'
```

**✅ Solutions**:

1. **Check naming rules**: Use only lowercase letters, numbers, underscore, hyphen
2. **Verify uniqueness**: Dimension names must be unique
3. **Check disk space**: Ensure adequate storage for new dimensions
4. **Permission level**: Requires gamemaster (level 3) permissions
5. **Server resources**: High memory/CPU usage can cause failures

### Teleportation Issues

**❌ Problem**: Teleportation fails or players get stuck

```
Failed to teleport to dimension 'creative'
```

**✅ Solutions**:

1. **Verify dimension exists**: Use `/wdn dimension list` to check
2. **Check spawn point**: Use `/wdn dimension info <name>` to verify spawn
3. **Set safe spawn**: Use `/wdn dimension set spawnpoint <name> ~ ~ ~`
4. **Check cooldowns**: Wait for cooldown period to expire
5. **Test manually**: Try teleporting yourself first before moving other players

### Auto-Teleport Not Working

**❌ Problem**: Auto-teleport rules don't trigger

```
Players not automatically teleporting on join/death
```

**✅ Solutions**:

1. **Check active rules**: Use `/wdn autoteleport list`
2. **Verify target dimension**: Ensure destination dimension exists
3. **Test triggers**: Test each trigger type individually
4. **Check server logs**: Look for auto-teleport error messages
5. **Configuration issues**: Verify auto-teleport is enabled in config

## 📊 Diagnostic Commands

### System Information

```bash
# List all dimensions
/wdn dimension list

# Get detailed dimension info
/wdn dimension info <name>

# Check auto-teleport rules
/wdn autoteleport list

# Debug information (admin only)
/wdn debug
```

### Testing Procedures

**Test Dimension Creation:**

```bash
/wdn dimension create test void creative
/wdn dimension info test
/wdn teleport dimension test
/wdn dimension remove test
```

**Test Teleportation:**

```bash
/wdn teleport dimension <existing_dimension>
/wdn teleport back
```

**Test Auto-Teleport:**

```bash
/wdn autoteleport add death test_dimension
/wdn autoteleport list
# Test by dying (in creative mode)
/wdn autoteleport remove death
```

## 🔍 Log Analysis

### Important Log Locations

**Server Console**: Real-time output during server operation
**Server Logs**: Usually in `logs/latest.log` or `logs/`
**Mod Logs**: Look for `[worlddimensionnexus]` entries

### Key Log Messages

**Successful mod loading:**

```
[INFO] [worlddimensionnexus] World Dimension Nexus loaded successfully
```

**Dimension creation:**

```
[INFO] [worlddimensionnexus] Created dimension: mydimension
```

**Teleportation events:**

```
[INFO] [worlddimensionnexus] Player 'username' teleported to dimension 'creative'
```

**Error messages:**

```
[ERROR] [worlddimensionnexus] Failed to create dimension: Invalid name
[WARN] [worlddimensionnexus] Unsafe teleport destination, using fallback
```

## ⚠️ Performance Issues

### High Memory Usage

**Symptoms**:

- Server lag during dimension operations
- OutOfMemory errors
- Slow teleportation

**Solutions**:

1. **Increase server RAM**: Allocate more memory to the server
2. **Limit active dimensions**: Unload unused dimensions
3. **Configure unloading**: Enable automatic dimension unloading
4. **Reduce max dimensions**: Lower the maximum dimension limit
5. **Monitor chunk loading**: Check for excessive chunk generation

### Slow Teleportation

**Symptoms**:

- Long delays during teleportation
- Players timing out during teleports
- Server freezing briefly

**Solutions**:

1. **Check server performance**: Monitor CPU and memory usage
2. **Reduce concurrent teleports**: Lower max concurrent teleport limit
3. **Optimize spawn areas**: Ensure spawn areas are pre-generated
4. **Check network**: Verify network connection stability
5. **Update server**: Ensure latest server and mod versions

## 🔧 File System Issues

### Missing Configuration Files

**Problem**: Configuration files not generated

**Solutions**:

1. **Server restart**: Restart server to trigger file generation
2. **Check permissions**: Ensure server can write to config directory
3. **Manual creation**: Create missing directories manually
4. **Clean installation**: Remove and reinstall the mod

### Corrupted World Data

**Problem**: Dimensions fail to load or behave strangely

**Solutions**:

1. **Backup first**: Always backup before attempting fixes
2. **Check disk space**: Ensure adequate storage
3. **Repair world**: Use Minecraft's built-in repair tools
4. **Restore from backup**: Use export/import to restore clean version
5. **Recreate dimension**: Remove and recreate if severely corrupted

## 🔌 Mod Compatibility

### Other Dimension Mods

**Potential conflicts** with:

- Mystcraft
- RFTools Dimensions
- Compact Machines
- The Twilight Forest

**Solutions**:

1. **Test individually**: Install mods one at a time to identify conflicts
2. **Check compatibility**: Review mod documentation for known issues
3. **Update mods**: Ensure all mods are latest versions
4. **Contact developers**: Report compatibility issues to mod authors

### Server Software Compatibility

**Tested with**:

- ✅ NeoForge (recommended)
- ✅ Forge (supported)
- ✅ Fabric (supported)
- ❌ Bukkit/Spigot/Paper (not compatible)

## 🛠️ Advanced Troubleshooting

### Debug Mode

Enable debug logging for detailed information:

1. **Edit configuration**: Enable debug logging in config files
2. **Restart server**: Apply configuration changes
3. **Reproduce issue**: Perform the problematic action
4. **Analyze logs**: Review detailed debug output
5. **Disable debug**: Turn off debug mode after troubleshooting

### Network Issues

**For multiplayer servers**:

1. **Check port forwarding**: Ensure server port is accessible
2. **Firewall settings**: Verify firewall allows server traffic
3. **ISP blocking**: Some ISPs block game server ports
4. **DDoS protection**: Check if protection services are interfering

### Database Corruption

**Symptoms**:

- Dimension list shows incorrect information
- Teleport history not working
- Auto-teleport rules disappearing

**Solutions**:

1. **Backup data**: Export all working dimensions
2. **Clear cache**: Delete cache files and restart
3. **Regenerate data**: Remove dimension data files (they'll be recreated)
4. **Restore from backup**: Import clean dimension exports

## 📞 Getting Help

### Before Asking for Help

1. **Check this guide**: Review all relevant sections
2. **Search existing issues**: Look for similar problems online
3. **Test with minimal setup**: Try with only this mod installed
4. **Gather information**: Collect logs, configuration files, and error messages

### Information to Provide

When asking for help, include:

- **Minecraft version**
- **Mod loader and version** (NeoForge/Forge/Fabric)
- **Mod version**
- **Server or single-player**
- **Complete error logs**
- **Steps to reproduce** the issue
- **Configuration files** (if modified)
- **Other installed mods**

### Where to Get Help

- **GitHub Issues**: Official bug reports and feature requests
- **Discord Communities**: Real-time help from other users
- **Minecraft Forums**: Comprehensive mod discussions
- **Server Communities**: Help specific to your server setup

## 🔄 Recovery Procedures

### Dimension Recovery

If dimensions become corrupted:

```bash
# 1. Export working dimensions
/wdn dimension export working_dimension

# 2. Remove problematic dimension
/wdn dimension remove corrupted_dimension

# 3. Reimport from backup
/wdn dimension import backup_file.wdn new_dimension_name
```

### Complete Reset

If everything breaks:

1. **Backup player data**: Copy player files
2. **Export working dimensions**: Save what you can
3. **Remove mod**: Delete mod file and config
4. **Clean installation**: Fresh mod installation
5. **Restore data**: Import backed up dimensions

## 🔗 Related Documentation

- [🔧 Configuration](Configuration.md) - Configuration options and settings
- [📦 Installation](Installation.md) - Proper installation procedures
- [📋 Commands Overview](Commands-Overview.md) - Complete command reference
- [🌍 Dimension Management](Dimension-Management.md) - Dimension creation and management

---

**💡 Pro Tip**: Keep regular backups of your dimensions using the export feature.
It's much easier to restore from a backup than to troubleshoot corrupted data!
