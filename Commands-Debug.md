# 🔍 Debug Commands

This page provides a complete reference for debug and troubleshooting commands in World Dimension
Nexus. All commands start with `/wdn debug`.

## 🔐 Permission Requirements

- **Level 3 (Gamemaster)** ⚔️: All debug commands

## 📝 Command Reference

### Enable Debug Logging

```bash
/wdn debug log true
```

**Description**: Enables detailed debug logging for troubleshooting issues.

**What it does**:

- Creates extensive log output in `logs/debug.log`
- Tracks dimension operations, teleportation, and auto-teleport events
- Monitors safety checks and system performance

**When to use**: Dimension creation issues, teleportation problems, before reporting bugs

### Disable Debug Logging

```bash
/wdn debug log false
```

**Description**: Disables debug logging and returns to normal log levels.

**Important**: Always disable after troubleshooting to prevent performance impact.

## 🛠️ Troubleshooting Workflow

1. **Enable debug**: `/wdn debug log true`
2. **Reproduce the issue** you're experiencing
3. **Check logs**: `logs/debug.log` and `logs/latest.log`
4. **Disable debug**: `/wdn debug log false`

## 📊 Reading Debug Output

### Success Messages

```
[DEBUG] Successfully created dimension 'creative' with void generation
[DEBUG] Safe teleport completed: Player -> creative (0, 64, 0)
```

### Error Messages

```
[ERROR] Failed to create dimension: Invalid characters
[ERROR] Teleport failed: No safe location found
```

## ⚠️ Important Notes

### Performance Impact

Debug logging significantly affects server performance:

- **Increased CPU usage** from extensive logging
- **Higher disk usage** from large log files
- **Potential lag** during heavy operations

### Storage Requirements

- **Normal use**: 10-50MB per hour
- **Heavy usage**: 100-500MB per hour
- **Problem scenarios**: 1GB+ per hour

**Always disable debug logging when troubleshooting is complete!**

## 🔗 Related Commands

- [`/wdn dimension info <name>`](Commands-Dimension.md#get-dimension-information) - Get dimension
  details
- [Troubleshooting Guide](Troubleshooting.md) - General troubleshooting steps
