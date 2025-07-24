# 🔧 Debug Commands

This page explains debug commands in World Dimension Nexus for troubleshooting and development
purposes. These commands are primarily for server administrators and developers.

## 🔐 Permission Requirements

- **Level 3 (Gamemaster)** ⚔️: All debug commands

## 📝 Command Reference

### Enable Debug Logging

```bash
/wdn debug log true
```

**What it does:**

- Enables detailed debug logging for troubleshooting
- Logs are written to the `debug.log` file
- Provides detailed information about mod operations

**Examples:**

```bash
# Enable debug logging to troubleshoot dimension issues
/wdn debug log true
```

**Expected output:**

```
► Enable debug for World Dimension Nexus, please check debug.log for the full output.
> Use '/wdn debug log false' to disable the debug!
```

### Disable Debug Logging

```bash
/wdn debug log false
```

**What it does:**

- Disables debug logging
- Stops writing detailed logs to reduce file size
- Returns to normal logging level

**Examples:**

```bash
# Disable debug logging after troubleshooting
/wdn debug log false
```

**Expected output:**

```
■ Disable debug for World Dimension Nexus!
> Please check the latest.log and/or debug.log for the full output.
```

## 📋 When to Use Debug Commands

### Troubleshooting Scenarios

- **Dimension creation failures** - Enable debug before creating dimensions
- **Teleportation issues** - Debug player movement and safety checks
- **Import/export problems** - Track file operations and errors
- **Performance issues** - Monitor system resource usage
- **Auto-teleport problems** - Debug trigger conditions and execution

### Development and Testing

- **New server setup** - Verify all systems work correctly
- **Configuration changes** - Test custom settings
- **Mod interactions** - Check compatibility with other mods
- **Performance optimization** - Identify bottlenecks

## 📁 Log File Locations

### Debug Log File

**Location:** `logs/debug.log`

**Contains:**

- Detailed mod operation logs
- Error stack traces
- Performance metrics
- System state information

### Latest Log File

**Location:** `logs/latest.log`

**Contains:**

- General server logs
- Error messages
- Startup information
- Basic mod operations

## 💡 Debug Workflow

### Before Troubleshooting

```bash
# Step 1: Enable debug logging
/wdn debug log true

# Step 2: Reproduce the issue
# (Perform the actions that cause problems)

# Step 3: Check the logs
# Look at debug.log for detailed information

# Step 4: Disable debug logging
/wdn debug log false
```

### Reading Debug Logs

**Look for these patterns:**

- `[ERROR]` - Critical problems that need fixing
- `[WARN]` - Warnings that might indicate issues
- `[INFO]` - General information about operations
- `[DEBUG]` - Detailed technical information

**Common debug entries:**

```
[DEBUG] Creating dimension: world_dimension_nexus:test_dimension
[DEBUG] Validating spawn point safety at [0, 64, 0]
[DEBUG] Teleporting player Steve to dimension world_dimension_nexus:lobby_dimension
[ERROR] Failed to load dimension configuration: file not found
```

## ⚠️ Important Notes

### Performance Impact

- **Debug logging uses more resources** - CPU and disk space
- **Only enable when needed** for troubleshooting
- **Disable after fixing issues** to improve performance
- **Large log files** can slow down the server

### Privacy Considerations

- **Debug logs contain player information** - usernames, coordinates, actions
- **Protect log files** from unauthorized access
- **Clean up old logs** regularly
- **Be careful when sharing logs** - remove sensitive information

### Best Practices

- **Enable debug before reproducing issues**
- **Keep debug sessions short** to manage file sizes
- **Document what you're testing** when enabling debug
- **Always disable debug when finished**

## 🔍 Common Debug Scenarios

### Dimension Creation Issues

```bash
# Enable debug
/wdn debug log true

# Try to create the problematic dimension
/wdn dimension create test_dimension void survival

# Check debug.log for errors
# Look for dimension creation, validation, and loading messages

# Disable debug
/wdn debug log false
```

### Teleportation Problems

```bash
# Enable debug
/wdn debug log true

# Attempt the problematic teleportation
/wdn teleport dimension world_dimension_nexus:problem_dimension

# Check debug.log for:
# - Dimension existence checks
# - Spawn point validation
# - Safety checks
# - Teleportation execution

# Disable debug
/wdn debug log false
```

### Auto-Teleport Issues

```bash
# Enable debug
/wdn debug log true

# Trigger the auto-teleport condition
# (join server, die, etc.)

# Check debug.log for:
# - Trigger detection
# - Rule evaluation
# - Teleportation execution

# Disable debug
/wdn debug log false
```

## 🚨 Troubleshooting Debug Commands

### Command Not Working

**Possible causes:**

- Insufficient permissions (need level 3)
- Mod not properly loaded
- Server configuration issues

**Solutions:**

- Verify your permission level: `/op <username>`
- Check mod is installed and loaded
- Restart the server if needed

### Debug Logs Too Large

**Management strategies:**

- Disable debug when not needed
- Archive old debug.log files
- Clear logs before major debugging sessions
- Monitor disk space usage

### Can't Find Debug Information

**Check these locations:**

- `logs/debug.log` - Primary debug file
- `logs/latest.log` - General server logs
- Server console output - Real-time messages

## 🔗 Related Resources

- [Troubleshooting Guide](Troubleshooting.md) - Common problems and solutions
- [Configuration Guide](Configuration.md) - Server settings and options
- [Commands Overview](Commands-Overview.md) - All available commands

**💡 Pro Tip:** Always reproduce issues with debug enabled for the most detailed information!
