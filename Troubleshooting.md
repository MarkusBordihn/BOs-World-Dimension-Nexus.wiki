# 🐛 Troubleshooting

This guide helps you solve common problems with World Dimension Nexus. The tips below are written
for everyone, including young players and people who are new to Minecraft servers.

## 🚨 Common Problems and Easy Solutions

### Command Not Found

**❌ Problem:** You type a `/wdn` command, but nothing happens or you get an error.

**✅ How to fix:**

1. **Check if the mod is installed:**
    - Open your server folder and look for a file called `WorldDimensionNexus` in the `mods` folder.

2. **Check the server log:**
    - When you start the server, look for any error messages about missing mods.

3. **Check your Minecraft version:**
    - Make sure you are using the right version for your mod and server (for example, Fabric,
      NeoForge or Forge).

4. **Restart the server:**
    - Sometimes you need to restart after installing a new mod.

### Permission Errors

**❌ Problem:** You see "You don't have permission" when using a command.

**✅ How to fix:**

1. **Become an operator:**
    - Type `/op <your_username>` in the server console or chat.

2. **Check your permission level:**
    - Level 2: You can teleport and see info.
    - Level 3: You can create new worlds (dimensions).
    - Level 4: You can use advanced features and remove worlds.

3. **Check for permission plugins:**
    - Some plugins can block commands. Ask your server admin if you are not sure.

### Dimension Creation Fails

**❌ Problem:** You try to create a new world, but it doesn't work.

**✅ How to fix:**

1. **Use simple names:**
    - Only use lowercase letters, numbers, underscores, or hyphens. No spaces or special characters!

2. **Make sure the name is unique:**
    - Every world needs a different name. Use `/wdn dimension list` to see all existing worlds.

3. **Check disk space:**
    - Your server needs enough free space to create new worlds.

4. **Check server memory:**
    - If your server is slow or has little memory, it may not create new worlds.

### Teleportation Problems

**❌ Problem:** You can't teleport, or you get stuck after teleporting.

**✅ How to fix:**

1. **Check the spawn point:**
    - Make sure the world has a safe spawn location. Use
      `/wdn dimension set spawnpoint <name> <x> <y> <z>`.

2. **Safety checks:**
    - The mod tries to keep you safe, but make sure you are not teleporting into lava or the void.

3. **Wait for cooldown:**
    - Sometimes you need to wait a few seconds before teleporting again.

4. **Check coordinates:**
    - Make sure the place you want to teleport to actually exists.

### Import/Export Problems

**❌ Problem:** You can't import or export worlds.

**✅ How to fix:**

1. **Check the file location:**
    - All import/export files should be in the `world/exports/` folder.

2. **Check the file format:**
    - Only `.wdn` files can be imported.

3. **Check the file for damage:**
    - If the file is very small or missing, it may be broken. Try exporting again.

4. **Restart the server:**
    - After importing, restart the server to complete the process.

## 🔍 Diagnostic Steps

### Check Mod Status

```bash
# Verify mod is loaded (this command may not exist)
/wdn version

# Check dimension list
/wdn dimension list

# Test basic functionality
/wdn dimension info world_dimension_nexus:lobby_dimension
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
# Enable debug logging (if available)
/wdn debug log true

# Disable debug logging (if available)
/wdn debug log false
```

**Note:** Debug information is written to the server's debug.log file. Check the server logs
directory for detailed output.

### Check Available Commands

```bash
# List all dimensions
/wdn dimension list

# Get dimension information
/wdn dimension info world_dimension_nexus:lobby_dimension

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

- [Configuration Guide](Configuration.md) - Detailed config options
- [Commands Overview](Commands-Overview.md) - Complete command reference
- [Import & Export](Import-Export.md) - File management help

Most issues can be resolved with a server restart and proper permissions!
