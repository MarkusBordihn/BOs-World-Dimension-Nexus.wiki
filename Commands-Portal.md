# 🏛️ Portal Commands

This page provides a complete reference for all portal-related commands in World Dimension Nexus.
All commands start with `/wdn portal`.

## ⚠️ **Current Development Status**

**Portal System Status: Under Development**

The portal system is currently in early development phase. The command structure exists but most
functionality is not yet implemented. This documentation describes the planned features and the
current state.

## 🔐 Planned Permission Requirements

- **Level 2 (Moderator)** 🛡️: Portal usage and basic info
- **Level 3 (Gamemaster)** ⚔️: Portal creation and configuration
- **Level 4 (Admin)** 👑: Portal removal and advanced management

## 📝 Current Command Status

### Available Commands

Currently, only the base command structure is implemented:

```bash
/wdn portal
```

**Current Status**: Command exists but returns no functionality

## 🚀 Planned Portal Features

### Portal Creation (Planned)

```bash
# Create a basic portal
/wdn portal create <name> <destination_dimension>

# Create portal with specific coordinates
/wdn portal create <name> <destination_dimension> <x> <y> <z>

# Create bi-directional portal
/wdn portal create <name> <destination_dimension> --bidirectional
```

### Portal Management (Planned)

```bash
# List all portals
/wdn portal list

# Get portal information
/wdn portal info <portal_name>

# Remove a portal
/wdn portal remove <portal_name>

# Enable/disable portal
/wdn portal set enabled <portal_name> <true|false>
```

### Portal Configuration (Planned)

```bash
# Set portal destination
/wdn portal set destination <portal_name> <dimension> [x] [y] [z]

# Set portal frame material
/wdn portal set frame <portal_name> <block_type>

# Set portal access permissions
/wdn portal set permission <portal_name> <permission_level>

# Set portal effects
/wdn portal set effects <portal_name> <effect_type>
```

## 🏗️ Planned Portal Types

### Basic Portals

- **Simple Frame Portals**: Rectangular frames that players walk through
- **Pressure Plate Portals**: Activated by stepping on a plate
- **Sign Portals**: Right-click interaction portals

### Advanced Portals

- **Multi-Destination Hubs**: Portals with multiple destination options
- **Conditional Portals**: Access based on permissions, items, or achievements
- **Timed Portals**: Portals that are only active at certain times

### Special Portals

- **One-Way Portals**: Only allow travel in one direction
- **Return Portals**: Automatically created return routes
- **Emergency Portals**: Special safety portals for stuck players

## 🎯 Planned Portal Mechanics

### Portal Activation

```bash
# Manual portal creation at current location
/wdn portal create lobby_entrance lobby

# Create portal with visual effects
/wdn portal create event_portal events --effects particles

# Create portal with sound effects
/wdn portal create main_hub spawn --effects sound
```

### Portal Linking

```bash
# Create linked portal pair
/wdn portal link create portal1 portal2

# Break portal link
/wdn portal link remove portal1 portal2

# List all portal links
/wdn portal link list
```

### Portal Security

```bash
# Set portal access level
/wdn portal set access <portal_name> public|private|restricted

# Add player to portal whitelist
/wdn portal whitelist add <portal_name> <player>

# Remove player from portal whitelist
/wdn portal whitelist remove <portal_name> <player>
```

## 🛠️ Current Workarounds

While the portal system is under development, you can achieve similar functionality using:

### Alternative Portal-Like Solutions

#### Sign-Based Teleportation

Create signs with instructions for players to use manual teleport commands:

```
[Portal to Creative]
Use command:
/wdn teleport dimension creative
Click to copy command
```

#### Command Blocks (Creative Mode)

Set up command blocks with teleport commands for automated portal-like behavior:

```
/wdn teleport dimension @p creative
```

#### Auto-Teleport Triggers

Use area-based auto-teleport rules as temporary portal solutions:

```bash
/wdn autoteleport add on_dimension_enter lobby
```

### Manual Portal Construction

Build decorative portal frames and instruct players to use teleport commands:

1. **Build Portal Frame**: Use blocks like obsidian or nether bricks
2. **Add Information Signs**: Display destination and command to use
3. **Create Landing Pad**: Safe area in destination dimension
4. **Document Portals**: Keep a list of all "portals" and their commands

## 📋 Current Development Roadmap

### Phase 1: Basic Portal Framework ✅

- [x] Command structure implemented
- [x] Base portal classes created
- [ ] Basic portal creation

### Phase 2: Core Portal Functionality (In Progress)

- [ ] Portal frame detection
- [ ] Basic teleportation through portals
- [ ] Portal persistence and data storage
- [ ] Simple portal list and info commands

### Phase 3: Advanced Features (Planned)

- [ ] Multi-destination portals
- [ ] Portal linking system
- [ ] Visual and audio effects
- [ ] Permission-based access control

### Phase 4: Polish and Optimization (Future)

- [ ] Portal performance optimization
- [ ] Advanced portal types
- [ ] Integration with other mod features
- [ ] Comprehensive portal management tools

## 🔧 For Developers and Contributors

If you're interested in contributing to the portal system development:

### Current Code Structure

- **Base Class**: `PortalCommand.java` (basic structure implemented)
- **Service Layer**: `PortalService.java` (framework exists)
- **Data Storage**: `PortalDataStorage.java` (basic implementation)

### How to Help

1. **Testing**: Test current teleport functionality that will be integrated
2. **Feedback**: Provide input on planned portal features
3. **Documentation**: Help improve this documentation as features are implemented
4. **Bug Reports**: Report any issues with the current command structure

## 🚨 Important Notes

### For Server Administrators

- **Do not rely on portal commands** for production servers yet
- **Use alternative solutions** (teleport commands, auto-teleport) until portal system is complete
- **Plan portal locations** for future implementation
- **Keep documentation updated** as features are released

### For Players

- **Portal commands are not functional** in the current version
- **Use `/wdn teleport dimension` commands** for dimension travel
- **Check with server administrators** for alternative portal solutions
- **Stay updated** on portal system development progress

## 🔗 Related Commands (Currently Available)

While portals are under development, use these alternatives:

- [`/wdn teleport dimension <name>`](Commands-Teleport.md#teleport-to-dimension) - Manual
  teleportation
- [`/wdn autoteleport add`](Commands-Auto-Teleport.md#add-auto-teleport-to-spawn) - Automatic
  teleportation triggers
- [`/wdn dimension list`](Commands-Dimension.md#list-all-dimensions) - See available destinations

## 📧 Feedback and Suggestions

We welcome feedback on the planned portal system! Please share your thoughts on:

- **Portal types** you'd like to see
- **Portal mechanics** that would be useful
- **Use cases** for your server
- **Integration ideas** with existing features

*Note: This documentation will be updated as portal features are implemented and become available.*
