# 📂 Import & Export

The Import & Export system allows you to backup, share, and migrate dimensions between servers or
save them for later use.

## 🎯 What is Import & Export?

The Import & Export feature lets you:

- **Backup dimensions** before making major changes
- **Share worlds** between different servers
- **Migrate legacy worlds** from other servers
- **Create dimension templates** for repeated use
- **Restore previous versions** of dimensions

## 📤 Exporting Dimensions

### Basic Export

Export any dimension to a file:

```bash
# Export a custom dimension
/wdn dimension export mydimension

# Export vanilla dimensions
/wdn dimension export minecraft:overworld
/wdn dimension export minecraft:nether
/wdn dimension export minecraft:the_end
```

### Export Process

When you export a dimension:

1. **World data is packaged** into a compressed file
2. **Metadata is included** (spawn points, game modes, settings)
3. **File is saved** in the server's export directory
4. **Confirmation message** shows the file location

### Export Files

Exported files are saved as:

- **Location**: `world/exports/`
- **Format**: `.wdn` (World Dimension Nexus format)
- **Naming**: `dimensionname_YYYY-MM-DD_HH-MM-SS.wdn`
- **Example**: `creative_2025-01-15_14-30-22.wdn`

### What Gets Exported

The export includes:

- **All world chunks and blocks**
- **Spawn point coordinates**
- **Dimension settings** (game mode, etc.)
- **World generation type**
- **Creation timestamp**
- **Player statistics** (optional)

## 📥 Importing Dimensions

### Basic Import

Import a dimension from an export file:

```bash
# Import with original name
/wdn dimension import creative_2025-01-15_14-30-22.wdn

# Import with new name
/wdn dimension import creative_2025-01-15_14-30-22.wdn newcreative

# Import with new name and type
/wdn dimension import creative_2025-01-15_14-30-22.wdn newcreative void
```

### Import Options

**Import with original settings:**

```bash
/wdn dimension import backup.wdn
```

- Uses original dimension name
- Keeps original world generation type
- Preserves spawn points and settings

**Import with custom name:**

```bash
/wdn dimension import backup.wdn mynewworld
```

- Uses specified name instead of original
- Keeps all other original settings

**Import with custom type:**

```bash
/wdn dimension import backup.wdn mynewworld normal
```

- Uses specified name and world generation type
- Useful for converting between world types

### File Discovery

The import command supports tab completion:

```bash
/wdn dimension import <TAB>
```

Shows all available `.wdn` files in the imports directory.

### Import Sources

You can import from:

- **Export directory**: `world/exports/`
- **Import directory**: `world/imports/`
- **Custom paths**: Full file paths (admin only)

## 🗂️ File Management

### Directory Structure

```
world/
├── exports/          # Generated export files
│   ├── creative_2025-01-15_14-30-22.wdn
│   ├── survival_2025-01-14_10-15-30.wdn
│   └── lobby_2025-01-13_16-45-12.wdn
├── imports/          # Files ready for import
│   ├── shared_world.wdn
│   ├── template_lobby.wdn
│   └── backup_restore.wdn
└── dimensions/       # Active dimension data
    ├── creative/
    ├── survival/
    └── lobby/
```

### File Naming Conventions

**Exported files** (automatic naming):

- Format: `dimensionname_YYYY-MM-DD_HH-MM-SS.wdn`
- Example: `creative_2025-01-15_14-30-22.wdn`

**Import files** (manual naming):

- Use descriptive names: `lobby_template.wdn`
- Include version info: `survival_v2.wdn`
- Add source info: `server1_creative.wdn`

## 🔄 Common Use Cases

### Backup Before Changes

Before making major modifications:

```bash
# Export current state
/wdn dimension export creative

# Make your changes...
# If something goes wrong, reimport the backup
/wdn dimension import creative_2025-01-15_14-30-22.wdn creative_restored
```

### Sharing Between Servers

**On source server:**

```bash
/wdn dimension export mybuild
# Copy the .wdn file to target server
```

**On target server:**

```bash
# Place file in world/imports/
/wdn dimension import mybuild_2025-01-15_14-30-22.wdn mybuild
```

### Creating Templates

Create reusable dimension templates:

```bash
# Create and configure a perfect lobby
/wdn dimension create lobby_template flat creative
# Build your lobby...
# Export as template
/wdn dimension export lobby_template

# Use template on other servers
/wdn dimension import lobby_template_2025-01-15_14-30-22.wdn lobby
```

### Legacy World Migration

Import worlds from other servers or vanilla saves:

```bash
# Convert and import old world
/wdn dimension import old_survival_world.wdn survival normal

# Update settings after import
/wdn dimension set spawnpoint survival 0 64 0
/wdn dimension set gametype survival survival
```

## ⚙️ Advanced Features

### Metadata Preservation

Export files include:

- **Original spawn coordinates**
- **Game mode settings**
- **World generation type**
- **Creation and export timestamps**
- **Server information**

### Compression and Optimization

Export files are:

- **Compressed** to save disk space
- **Optimized** to remove empty chunks
- **Validated** for data integrity
- **Checksummed** to detect corruption

### Version Compatibility

Export format is designed for:

- **Forward compatibility**: Newer versions can read older exports
- **Cross-server compatibility**: Works between different server setups
- **Mod compatibility**: Handles modded blocks gracefully

## 🚨 Important Considerations

### Before Exporting

**Check dimension status:**

- Ensure no players are currently in the dimension
- Wait for any ongoing world generation to complete
- Save the world manually if needed

**Storage space:**

- Large dimensions create large export files
- Ensure adequate disk space for exports
- Clean up old exports regularly

### Before Importing

**Name conflicts:**

- Importing overwrites existing dimensions with the same name
- Always backup existing dimensions first
- Use different names to avoid conflicts

**Resource requirements:**

- Large imports may take significant time
- Ensure adequate server memory and disk space
- Consider importing during low-traffic periods

## 🔐 Security and Permissions

### Export Permissions

Exporting requires **Level 4 (Admin)** permissions because:

- Exports contain complete world data
- Can be used to extract builds and creations
- May include sensitive server information

### Import Permissions

Importing requires **Level 4 (Admin)** permissions because:

- Can overwrite existing dimensions
- Imports from unknown sources may contain malicious content
- Affects server storage and performance

### File Security

**Best practices:**

- Only import files from trusted sources
- Scan import files for inappropriate content
- Backup existing data before importing
- Monitor disk space usage

## 📊 Monitoring and Maintenance

### Export Management

**Regular maintenance:**

```bash
# Export important dimensions weekly
/wdn dimension export creative
/wdn dimension export survival
/wdn dimension export lobby

# Clean up old exports monthly
# Remove exports older than 30 days
```

### Storage Monitoring

Monitor disk usage:

- **Export directory size**: Track growth over time
- **Individual file sizes**: Identify large dimensions
- **Available space**: Ensure adequate storage
- **Cleanup schedules**: Regular maintenance routines

## 🐛 Troubleshooting

### Export Issues

**❌ "Not enough disk space"**

- Free up space in the exports directory
- Consider exporting to external storage
- Compress or remove old exports

**❌ "Dimension is busy"**

- Ensure no players are in the dimension
- Wait for world saving to complete
- Try again during low server activity

### Import Issues

**❌ "File not found"**

- Check file exists in imports or exports directory
- Verify file name spelling and case
- Use tab completion to see available files

**❌ "Corrupt import file"**

- Re-download or re-copy the import file
- Check file size matches expected size
- Try importing a different backup

**❌ "Import failed"**

- Ensure adequate disk space and memory
- Check server logs for detailed error messages
- Verify file format compatibility

## 🔗 Related Documentation

- [🌍 Dimension Management](Dimension-Management.md) - Creating and managing dimensions
- [🏗️ Examples](Examples-Creative-World.md) - Step-by-step tutorials
- [🔐 Permissions](Permissions.md) - Access control and security
- [🐛 Troubleshooting](Troubleshooting.md) - General problem solving

---

**💡 Pro Tip**: Create export backups before major server updates or when experimenting with new
features. It's much easier to restore from a backup than to rebuild from scratch!
