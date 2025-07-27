# 📂 Import & Export System

The Import & Export system provides powerful tools for dimension management, allowing you to share
and migrate dimensions between servers safely and efficiently.

**⚠️ Important**: The Import & Export system is **NOT a backup solution**.
Always create proper server backups before using import/export operations.

## 📋 Table of Contents

1. [What is Import & Export?](#-what-is-import--export)
2. [Prerequisites](#-prerequisites)
3. [Getting Started](#-getting-started)
4. [Exporting Dimensions](#-exporting-dimensions)
5. [Importing Dimensions](#-importing-dimensions)
6. [File Management](#-file-management)
7. [Common Use Cases](#-common-use-cases)
8. [Best Practices](#-best-practices)
9. [Troubleshooting](#-troubleshooting)

## 🎯 What is Import & Export?

The Import & Export feature is a dimension management system that allows you to:

- **Share dimensions** between different servers or players
- **Migrate dimensions** when upgrading or changing servers
- **Create dimension templates** for repeated use across multiple servers
- **Transfer specific builds** or world sections

All exports are saved in the standardized `.wdn` format (World Dimension Nexus), which preserves
dimension data including terrain, settings, and metadata.

**🚨 Critical**: This system is designed for dimension sharing and migration, **not for backups**.
Use proper server backup solutions for data protection.

## ⚙️ Prerequisites

### Before Using Import/Export:

1. **Create a Full Server Backup**
    - Always backup your entire server before any import/export operation
    - Test your backup restore process beforehand
    - Keep multiple backup versions

2. **Mod Environment**
    - Ensure all mods are **up-to-date** on both source and target servers
    - Install only **essential mods** to avoid conflicts
    - Verify mod compatibility between servers
    - Document mod versions used for each export

3. **Server Requirements**
    - Owner-level permissions for import/export operations
    - Sufficient disk space for export files
    - Coordinated server downtime for imports

## 🚀 Getting Started

### Quick Start Checklist:

1. ✅ **Backup your server completely**
2. ✅ **Update all mods** to latest versions
3. ✅ **Remove unnecessary mods** that might cause conflicts
4. ✅ **Test on development server** first

### First Export:

```bash
# Export your first dimension
/wdn dimension export mydimension

# File will be created as: mydimension.wdn (in server root directory)
```

### First Import:

```bash
# Import dimension with original name
/wdn dimension import mydimension.wdn

# Import with custom name
/wdn dimension import mydimension.wdn new_dimension_name
```

## 📤 Exporting Dimensions

### Export Commands

```bash
# Export any custom dimension
/wdn dimension export mydimension

# Export vanilla dimensions
/wdn dimension export minecraft:overworld
/wdn dimension export minecraft:nether
/wdn dimension export minecraft:the_end

# Export with custom filename
/wdn dimension export mydimension custom_name
```

### Export Process

When you export a dimension, the system:

1. **Validates** the dimension exists and is accessible
2. **Collects** dimension data from the `dimensions/` folder
3. **Includes** dimension configuration if available
4. **Compresses** everything into a `.wdn` file
5. **Saves** the file to the server root directory

### Export File Details

- **📁 Location**: Server root directory (not world/exports/)
- **📋 Format**: `.wdn` (World Dimension Nexus format)
- **🏷️ Naming**: `dimensionname.wdn` or custom filename
- **📦 Contents**: Complete dimension data and configuration

> **💡 Tip**: For detailed information about the `.wdn` format structure, see
> the [WDN File Format](WDN-File-Format) documentation.

## 📥 Importing Dimensions

### Import Commands

```bash
# Import with original configuration
/wdn dimension import lobby_dimension.wdn

# Import with custom name
/wdn dimension import creative_backup.wdn creative_restored

# Import with custom name and chunk generator type
/wdn dimension import world.wdn myworld flat
```

### Import File Location

Import files must be placed in the **datapacks directory** for the server to recognize them:

```
world/datapacks/world_dimension_nexus/dimensions/
├── fishing_dimension.wdn
├── lobby_dimension.wdn
├── creative_backup.wdn
└── your_custom_dimension.wdn
```

**Important**: The import command looks for files in
`world/datapacks/world_dimension_nexus/dimensions/` directory, not in the server root where export
files are created.

### File Transfer Workflow

1. **Export**: Creates `.wdn` file in server root directory
2. **Transfer**: Move or copy the `.wdn` file to `world/datapacks/world_dimension_nexus/dimensions/`
3. **Import**: Use import command to load the dimension

Example workflow:

```bash
# 1. Export creates file in server root
/wdn dimension export mydimension
# Creates: mydimension.wdn

# 2. Move file to import directory (manual step)
# Move mydimension.wdn to world/datapacks/world_dimension_nexus/dimensions/

# 3. Import from the datapacks directory
/wdn dimension import mydimension.wdn
```

### Import Process

The import process follows these steps:

1. **🔍 File Validation**
    - Checks if the file exists and is accessible
    - Validates the `.wdn` format structure
    - Ensures mod compatibility

2. **🏗️ Dimension Creation**
    - Creates a new dimension with specified name
    - Uses configuration from dimension.json if present
    - Applies default settings if no configuration found

3. **📋 Data Loading**
    - Extracts dimension data to `dimensions/` folder
    - Configures dimension settings and spawn points
    - Registers the dimension with the server

4. **✅ Confirmation**
    - Reports successful import or detailed error messages
    - Provides restart recommendation

### Post-Import Requirements

**⚠️ Important**: After importing a dimension, **restart your server** for full functionality.
While basic terrain is available immediately, entities, NPCs, and advanced features require a server
restart.

## 📋 File Management

### File Structure

```
server_root/
├── mydimension.wdn           # Exported dimension files
├── lobby_backup.wdn          # Custom named exports
├── world/
│   └── dimensions/           # Actual dimension data
│       ├── minecraft/
│       └── worlddimensionnexus/
└── ...
```

### File Operations

```bash
# Files are saved directly in server root directory
# Use file manager to organize exported .wdn files
# Transfer files between servers via FTP, file sharing, etc.
```

### File Size Optimization

Large dimension files can be optimized by:

- **Removing unnecessary chunks** before export
- **Cleaning up unused structures**
- **Using chunk management tools** to reduce file size

> **📖 Learn More**: See [WDN File Format](WDN-File-Format) for detailed optimization techniques.

## 🔄 Common Use Cases

### 1. Sharing Dimensions Between Servers

```bash
# Server A: Export the dimension
/wdn dimension export minigames

# Transfer minigames.wdn to Server B
# Server B: Import the dimension
/wdn dimension import minigames.wdn
```

### 2. Creating Reusable Templates

```bash
# Create a clean template
/wdn dimension export lobby_template template

# Use template on multiple servers
/wdn dimension import template.wdn lobby
/wdn dimension import template.wdn hub
```

### 3. Migration During Server Upgrades

```bash
# Before upgrade: Export important dimensions
/wdn dimension export creative important_builds
/wdn dimension export minigames game_worlds

# After upgrade: Import dimensions
/wdn dimension import important_builds.wdn creative
/wdn dimension import game_worlds.wdn minigames
```

## 📊 Best Practices

### 🔒 Safety First

- **Always backup** your entire server before any import/export operation
- **Test on development servers** before production use
- **Document mod versions** used for each export
- **Verify file integrity** after transfers

### 🔄 Mod Management

- **Keep mods updated** and synchronized between servers
- **Minimize mod count** to reduce compatibility issues
- **Document dependencies** for each exported dimension
- **Test mod compatibility** before large imports

### 🗂️ File Organization

- **Use descriptive names** for exported files
- **Include version/date info** in custom filenames
- **Create dedicated directories** for organizing exports
- **Remove old exports** regularly to save disk space

### 🖥️ Server Management

- **Coordinate with players** about dimension changes
- **Schedule imports** during low-traffic periods
- **Monitor server performance** during operations
- **Plan for server restarts** after imports

## ⚠️ Important Considerations

### Compatibility Requirements

- **Mod Versions**: Ensure identical or compatible mod versions
- **Minecraft Version**: Source and target must use same MC version
- **Dependencies**: All required mods must be installed
- **Configuration**: Server configs should be compatible

### Performance Impact

- **Large Dimensions**: Take longer to export and import
- **Server Performance**: May cause temporary lag during operations
- **Disk Space**: Ensure sufficient space for export files
- **Network Transfer**: Consider file sizes for remote transfers

### Limitations

- **Not a backup solution**: Use proper backup tools for data protection
- **Server restart required**: Full functionality needs restart after import
- **Mod conflicts**: Incompatible mods can cause import failures
- **File corruption**: Always verify file integrity during transfers

## 🛠️ Troubleshooting

### Import Issues

**Problem**: Import command fails with "File not found"

```
Solution: 
- Verify the file exists in the server root directory
- Check file name spelling (case-sensitive)
- Ensure proper file permissions
```

**Problem**: Dimension appears empty after import

```
Solution:
- Restart the server to load all features
- Check server logs for import errors
- Verify the original export was successful
- Ensure mod compatibility between servers
```

**Problem**: Import fails with mod conflicts

```
Solution:
- Update all mods to latest versions
- Remove unnecessary mods that might cause conflicts
- Check server logs for specific error messages
- Test import on development server first
```

### Export Issues

**Problem**: Export command fails

```
Solution:
- Verify you have owner-level permissions
- Check that the dimension exists and is loaded
- Ensure sufficient disk space for export file
```

**Problem**: Large export file sizes

```
Solution:
- Optimize dimension before export (remove unused chunks)
- Use chunk management tools to clean up world
- Consider exporting smaller sections separately
```

For more detailed troubleshooting and technical information, see
the [WDN File Format](WDN-File-Format) documentation.
