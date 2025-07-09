# 🐛 Troubleshooting

This guide helps you solve common issues with World Dimension Nexus.

## 🚨 Common Issues

### Command Not Found

**❌ Problem**: `/wdn` command not recognized

**✅ Solutions**:

- **Check mod installation** - Verify mod file is in `mods` folder
- **Check server logs** - Look for loading errors during startup
- **Verify mod version** - Ensure Minecraft/NeoForge compatibility
- **Restart server** - Some installations require restart

### Permission Errors

**❌ Problem**: "You don't have permission" messages

**✅ Solutions**:

- **Grant operator status**: `/op <username>`
- **Check permission levels**:
    - Level 2: Teleportation and info
    - Level 3: Dimension creation
    - Level 4: Advanced features and removal
- **Permission plugins** - Check for conflicts with other mods

### Dimension Creation Failures

**❌ Problem**: Dimension creation fails

**✅ Solutions**:

- **Check naming rules** - Use lowercase letters, numbers, underscore, hyphen only
- **Verify uniqueness** - Dimension names must be unique
- **Check disk space** - Ensure sufficient storage available
- **Server resources** - Verify adequate memory allocation

### Teleportation Issues

**❌ Problem**: Players can't teleport or get stuck

**✅ Solutions**:

- **Check spawn points** - Ensure valid spawn locations set
- **Safety checks** - Verify teleport destination is safe
- **Cooldown issues** - Wait for cooldown period to expire
- **Check coordinates** - Ensure target location exists

### Import/Export Problems

**❌ Problem**: Import fails or export doesn't work

**✅ Solutions**:

- **File location** - Ensure files are in `world/exports/` directory
- **File format** - Use only `.wdn` files for import
- **File corruption** - Verify file integrity and size
- **Restart required** - Full server restart needed after import

## 🔍 Diagnostic Steps

### Check Mod Status

```bash
# Verify mod is loaded
/wdn version

# Check dimension list
/wdn dimension list

# Test basic functionality
/wdn dimension info
```

### Server Logs

Common log entries to look for:

```
[INFO] Loading World Dimension Nexus...
[ERROR] Failed to load dimension: <reason>
[WARN] Invalid dimension configuration
```

### Configuration Issues

- **Check config files** in `config/worlddimensionnexus/`
- **Verify JSON syntax** - Use online JSON validators
- **Reset to defaults** - Delete config files to regenerate
- **Permission settings** - Check if permission levels are correct

## ⚡ Performance Issues

### Server Lag

**Symptoms**: Slow teleportation, delayed dimension loading

**Solutions**:

- **Reduce max dimensions** in configuration
- **Enable dimension unloading** for unused worlds
- **Increase server memory** allocation
- **Monitor concurrent teleports** limit

### Memory Problems

**Symptoms**: OutOfMemory errors, server crashes

**Solutions**:

- **Increase heap size**: `-Xmx4G` or higher
- **Enable garbage collection** optimization
- **Limit concurrent operations**
- **Unload empty dimensions** automatically

## 🔧 Advanced Diagnostics

### Debug Mode

```bash
# Enable debug logging
/wdn debug log true

# Disable debug logging
/wdn debug log false
```

**Note:** Debug information is written to the server's debug.log file. Check the server logs
directory for detailed output.

### Check Available Commands

```bash
# List all dimensions
/wdn dimension list

# Get dimension information
/wdn dimension info [dimension_name]

# Check auto-teleport rules
/wdn autoteleport list
```

### File System Issues

- **Check permissions** - Ensure server can read/write files
- **Disk space** - Verify adequate storage available
- **Path issues** - Check for special characters in paths
- **Backup corruption** - Verify export file integrity

## 🆘 Getting Help

### Before Reporting Issues

1. **Check this guide** - Most common issues are covered here
2. **Review server logs** - Include relevant error messages
3. **Test in isolation** - Disable other mods temporarily
4. **Document steps** - Record exact steps to reproduce issue

### Information to Include

- **Mod version** and Minecraft version
- **Server type** (NeoForge/Forge/Fabric)
- **Error messages** from logs
- **Steps to reproduce** the problem
- **Configuration files** if relevant

### Common Solutions Summary

- **90% of issues**: Restart server after changes
- **Permission problems**: Use `/op <username>`
- **Import issues**: Restart server after import
- **Command failures**: Check mod loading and permissions
- **Performance issues**: Increase memory and optimize config

## 🔗 Related Resources

- [Configuration Guide](Configuration) - Detailed config options
- [Commands Overview](Commands-Overview) - Complete command reference
- [Import & Export](Import-Export) - File management help

Most issues can be resolved with a server restart and proper permissions!
