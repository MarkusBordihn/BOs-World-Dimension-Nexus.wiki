# 🚪 Portal Commands

This page provides a complete reference for all portal commands in World Dimension Nexus. All
commands start with `/wdn portal`.

## 🔐 Permission Requirements

- **Level 0 (All Players)** 🌟: Portal information and listing commands
- **Level 2 (Moderator)** 🛡️: Portal creation, linking, and management commands

## 📝 Command Reference

### Portal Information

#### List All Portals

```bash
/wdn portal list
```

**Description**: Lists all portals on the server across all dimensions.

**Permission**: Level 0 (All Players)

**Examples**:

```bash
/wdn portal list
```

**What happens**:

- Shows a list of all portals with their UUIDs, names, and locations
- Displays portal type and current status
- Shows target information if portals are linked

#### List Portals in Dimension

```bash
/wdn portal list <dimension>
```

**Description**: Lists all portals in a specific dimension.

**Parameters**:

- `<dimension>`: Name of the dimension to list portals from

**Permission**: Level 0 (All Players)

**Examples**:

```bash
/wdn portal list minecraft:overworld
/wdn portal list creative
/wdn portal list lobby
```

#### Portal Information

```bash
/wdn portal info <position>
```

**Description**: Shows detailed information about a portal at the specified position.

**Parameters**:

- `<position>`: Block coordinates of the portal (x y z)

**Permission**: Level 0 (All Players)

**Examples**:

```bash
/wdn portal info 100 64 200
/wdn portal info ~ ~ ~
```

**What happens**:

- Displays portal UUID, name, and type
- Shows portal position and dimension
- Lists target information if linked
- Shows frame color and other properties

### Portal Creation

#### Create Typed Portal

```bash
/wdn portal create <portal_type> <frame_color>
/wdn portal create <portal_type> <frame_color> <position>
/wdn portal create <portal_type> <frame_color> <position> <name>
```

**Description**: Creates a new portal of the specified type at your location or a specified
position.

**Parameters**:

- `<portal_type>`: Type of portal to create (e.g., "standard", "event", "nether")
- `<frame_color>`: Color of the portal frame (e.g., "blue", "red", "green")
- `<position>`: Optional block coordinates where to create the portal
- `<name>`: Optional custom name for the portal

**Permission**: Level 2 (Moderator)

**Examples**:

```bash
/wdn portal create standard blue
/wdn portal create event red 100 64 200
/wdn portal create standard green 50 70 150 "Spawn Portal"
```

**What happens**:

- Creates a physical portal structure at the specified location
- Portal faces the direction you're looking (if created at your position)
- Portal is automatically registered in the portal management system
- Returns the portal's UUID for future reference

### Portal Management

#### Link Portals

```bash
/wdn portal link <portal_uuid> <target_uuid>
```

**Description**: Links two portals together for bidirectional teleportation.

**Parameters**:

- `<portal_uuid>`: UUID of the first portal
- `<target_uuid>`: UUID of the target portal

**Permission**: Level 2 (Moderator)

**Examples**:

```bash
/wdn portal link 12345678-1234-1234-1234-123456789abc 87654321-4321-4321-4321-cba987654321
```

**What happens**:

- Creates a bidirectional link between the two portals
- Players entering either portal will be teleported to the other
- Both portals must exist and be functional
- Existing links are replaced

#### Unlink Portal

```bash
/wdn portal unlink <position>
```

**Description**: Removes the link from a portal at the specified position.

**Parameters**:

- `<position>`: Block coordinates of the portal to unlink

**Permission**: Level 2 (Moderator)

**Examples**:

```bash
/wdn portal unlink 100 64 200
/wdn portal unlink ~ ~ ~
```

**What happens**:

- Removes the target link from the specified portal
- Portal becomes non-functional until linked again
- Does not affect the target portal's link back

#### Remove Portal

```bash
/wdn portal remove <position>
```

**Description**: Completely removes a portal and its structure.

**Parameters**:

- `<position>`: Block coordinates of the portal to remove

**Permission**: Level 2 (Moderator)

**Examples**:

```bash
/wdn portal remove 100 64 200
/wdn portal remove ~ ~ ~
```

**What happens**:

- Destroys the physical portal structure
- Removes the portal from the management system
- Unlinks any connected portals
- Cannot be undone

### Portal Teleportation

#### Teleport to Portal

```bash
/wdn portal teleport <position>
/wdn portal teleport <position> <player>
```

**Description**: Teleports yourself or another player to a portal location.

**Parameters**:

- `<position>`: Block coordinates of the portal
- `<player>`: Optional player name to teleport instead of yourself

**Permission**: Level 2 (Moderator)

**Examples**:

```bash
/wdn portal teleport 100 64 200
/wdn portal teleport 50 70 150 Steve
```

**What happens**:

- Teleports to the portal's entrance position
- Safe landing is guaranteed
- Does not activate the portal (just teleports to its location)

## 🎨 Portal Types

### Standard Portal

- **Creation**: Available to moderators
- **Features**: Basic teleportation between dimensions
- **Use Case**: General transportation between worlds

### Event Portal

- **Creation**: Moderator only
- **Features**: Specialized for events and temporary connections
- **Use Case**: Special events, tournaments, limited-time access
- **See**: [Event Portal Commands](Commands-Event-Portal.md) for specialized commands

### Nether Portal

- **Creation**: Automatically generated or moderator-created
- **Features**: Traditional nether transportation
- **Use Case**: Nether access and fast travel

## 🎨 Frame Colors

Available frame colors for portal customization:

- `white`, `orange`, `magenta`, `light_blue`
- `yellow`, `lime`, `pink`, `gray`
- `light_gray`, `cyan`, `purple`, `blue`
- `brown`, `green`, `red`, `black`

## 🛡️ Safety Features

### Portal Validation

- Portals are validated before creation
- Ensures safe teleportation locations
- Prevents creation in dangerous areas

### Automatic Cleanup

- Orphaned portals (without valid targets) are marked
- Invalid portal data is automatically cleaned
- Portal integrity is checked on server startup

### Access Control

- Portal creation requires moderator permissions
- Portal usage can be restricted per portal type
- Event portals have additional access controls

## 💡 Usage Examples

### Creating a Hub System

```bash
# Create central hub portal
/wdn portal create standard blue 0 64 0 "Hub Portal"

# Create destination portals
/wdn portal create standard red 1000 64 1000 "Mining World"
/wdn portal create standard green -500 64 500 "Creative World"

# Link portals (use actual UUIDs from creation)
wdn portal link [hub_uuid] [mining_uuid]
/wdn portal link [hub_uuid] [creative_uuid]
```

### Event Setup

```bash
# Create event portal
/wdn portal create event purple 100 64 200 "Tournament Arena"

# Create return portal
/wdn portal create event purple 2000 64 2000 "Arena Exit"

# Link them
/wdn portal link [arena_uuid] [exit_uuid]
```

### Portal Maintenance

```bash
# Check portal status
/wdn portal info 100 64 200

# List all portals for inspection
/wdn portal list

# Remove broken portal
/wdn portal remove 50 70 150
```

## 🎯 Best Practices

### For Server Administrators

- Plan portal networks before creation
- Use consistent naming conventions
- Document portal UUIDs for management
- Regular portal audits and cleanup
- Test portal links before public use

### Portal Network Design

- Create central hub systems for easy navigation
- Use color coding for different portal types
- Place portals in accessible but protected areas
- Maintain backup documentation of portal links

### Performance Considerations

- Limit the number of portals per dimension
- Remove unused or broken portals regularly
- Monitor portal usage for optimization opportunities

## 🔗 Related Commands

- [Event Portal Commands](Commands-Event-Portal.md) - Specialized event portal management
- [Teleport Commands](Commands-Teleport.md) - Manual teleportation
- [Dimension Commands](Commands-Dimension.md) - Dimension management

The portal system provides a flexible and powerful way to create transportation networks between
dimensions and locations.
