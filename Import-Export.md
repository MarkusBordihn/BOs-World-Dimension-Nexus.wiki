# 📂 Import & Export

The Import & Export system allows you to backup, share, and migrate dimensions between servers.

## 🎯 Overview

The Import & Export feature lets you:

- **Backup dimensions** before making major changes
- **Share worlds** between different servers
- **Create dimension templates** for repeated use
- **Restore previous versions** of dimensions

## 📤 Exporting Dimensions

### Basic Export

```bash
# Export any dimension
/wdn dimension export mydimension

# Export vanilla dimensions
/wdn dimension export minecraft:overworld
/wdn dimension export minecraft:nether
```

### Export Details

- **Location**: `world/exports/`
- **Format**: `.wdn` (World Dimension Nexus format)
- **Naming**: `dimensionname_YYYY-MM-DD_HH-MM-SS.wdn`
- **Contents**: World data, spawn points, game modes, and settings

## 📥 Importing Dimensions

### Basic Import

```bash
# Import from .wdn file
/wdn dimension import lobby_dimension.wdn

# Import with custom name
/wdn dimension import creative_backup.wdn creative_restored
```

### Import Process

1. **File validation** - Checks format and compatibility
2. **Dimension creation** - Creates new dimension with imported data
3. **Data loading** - Applies world data and settings
4. **Confirmation** - Reports success or errors

**⚠️ Important:** After import, a server restart is required for full functionality (entities, NPCs,
etc.). Basic terrain is available immediately for testing.

## 🔄 Common Use Cases

### Backup Before Changes

```bash
# Create backup before modifications
/wdn dimension export creative
# Make changes
# If needed, restore from backup
/wdn dimension import creative_2025-01-15_14-30-22.wdn creative_restored
```

### Share Between Servers

```bash
# Server A: Export dimension
/wdn dimension export minigames

# Transfer file to Server B
# Server B: Import dimension
/wdn dimension import minigames_2025-01-15_14-30-22.wdn
```

### Create Templates

```bash
# Export clean template
/wdn dimension export lobby_template

# Use template on new servers
/wdn dimension import lobby_template.wdn lobby
```

## 📋 File Management

### Export Directory Structure

```
world/exports/
├── creative_2025-01-15_14-30-22.wdn
├── lobby_2025-01-15_15-45-10.wdn
└── minigames_2025-01-15_16-20-35.wdn
```

### File Operations

```bash
# List available export files (use file explorer)
# Manual cleanup of old exports recommended

# Import specific file
/wdn dimension import filename.wdn [new_name]
```

## ⚠️ Important Considerations

### Compatibility

- **Version compatibility** - Files from newer mod versions may not work on older versions
- **Mod dependencies** - Ensure required mods are installed on target server
- **Resource packs** - Custom textures/models may need separate transfer

### Performance

- **Large dimensions** take longer to export/import
- **Server lag** may occur during operations
- **Disk space** requirements for export files

### Data Integrity

- **Always backup** before importing over existing dimensions
- **Test imports** on development servers first
- **Verify functionality** after import and restart

## 🛠️ Troubleshooting

### Common Issues

**Import fails:**

- Check file exists in correct directory
- Verify file isn't corrupted
- Ensure sufficient disk space

**Missing features after import:**

- Restart server for full functionality
- Check mod compatibility
- Verify all required mods are installed

**Large file sizes:**

- Consider cleaning up unnecessary structures
- Remove unused chunks before export
- Use world optimization tools if available

## 📊 Best Practices

### Regular Backups

- **Schedule regular exports** of important dimensions
- **Test restore procedures** periodically
- **Keep multiple backup versions**

### File Organization

- **Use descriptive names** for export files
- **Include date/version** in filenames
- **Document changes** made to dimensions

### Server Management

- **Coordinate imports** with server downtime
- **Inform players** about dimension changes
- **Test thoroughly** before going live

## 🔗 Related Commands

- [Dimension Management](Dimension-Management) - Creating and managing dimensions
- [Commands Overview](Commands-Overview) - Complete command reference
- [Troubleshooting](Troubleshooting) - Solving common issues

Your dimensions are now safely backed up and ready to share!
