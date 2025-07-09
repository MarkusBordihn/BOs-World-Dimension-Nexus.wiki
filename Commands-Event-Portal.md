# 🎪 Event Portal Commands

This page provides a complete reference for all event portal commands in World Dimension Nexus.
Event portals are specialized portals designed for temporary events, tournaments, and special
occasions. All commands start with `/wdn event_portal`.

## 🔐 Permission Requirements

- **Level 2 (Moderator)** 🛡️: All event portal commands (creation, management, and configuration)

## 📝 Command Reference

### Event Portal Creation

#### Create Event Portal with Target

```bash
/wdn event_portal create <frame_color> <portal_position> <target_position>
/wdn event_portal create <frame_color> <portal_position> <target_position> <name>
```

**Description**: Creates a new event portal at the specified position with a predefined target
location.

**Parameters**:

- `<frame_color>`: Color of the portal frame (e.g., "red", "blue", "purple")
- `<portal_position>`: Block coordinates where to create the portal (x y z)
- `<target_position>`: Block coordinates of the teleportation target (x y z)
- `<name>`: Optional custom name for the event portal

**Permission**: Level 2 (Moderator)

**Examples**:

```bash
/wdn event_portal create red 100 64 200 500 70 300
/wdn event_portal create purple 0 65 0 1000 64 1000 "Tournament Portal"
/wdn event_portal create blue -50 70 100 200 65 -150 "Event Arena Entrance"
```

**What happens**:

- Creates a physical event portal structure at the portal position
- Automatically sets the target to the specified coordinates
- Portal is immediately functional and ready for use
- Returns the portal's UUID for future reference
- Event portal has special properties for temporary use

### Event Portal Information

#### List All Event Portals

```bash
/wdn event_portal list
```

**Description**: Lists all event portals on the server across all dimensions.

**Permission**: Level 2 (Moderator)

**Examples**:

```bash
/wdn event_portal list
```

**What happens**:

- Shows a list of all event portals with their UUIDs, names, and locations
- Displays portal type and current status
- Shows target information for each portal

#### Event Portal Information

```bash
/wdn event_portal info <portal_uuid>
/wdn event_portal info <portal_position>
```

**Description**: Shows detailed information about a specific event portal.

**Parameters**:

- `<portal_uuid>`: UUID of the event portal OR
- `<portal_position>`: Block coordinates of the portal (x y z)

**Permission**: Level 2 (Moderator)

**Examples**:

```bash
/wdn event_portal info 12345678-1234-1234-1234-123456789abc
/wdn event_portal info 100 64 200
/wdn event_portal info ~ ~ ~
```

**What happens**:

- Displays portal UUID, name, and type
- Shows current target coordinates
- Lists portal status and properties
- Shows frame color and creation details

### Event Portal Management

#### Set Portal Target

```bash
/wdn event_portal set target <portal_uuid> <target_position>
/wdn event_portal set target <portal_position> <target_position>
```

**Description**: Changes the target location of an existing event portal.

**Parameters**:

- `<portal_uuid>`: UUID of the event portal to modify OR
- `<portal_position>`: Block coordinates of the portal to modify (x y z)
- `<target_position>`: New target coordinates (x y z)

**Permission**: Level 2 (Moderator)

**Examples**:

```bash
/wdn event_portal set target 12345678-1234-1234-1234-123456789abc 500 70 300
/wdn event_portal set target 100 64 200 500 70 300
/wdn event_portal set target ~ ~ ~ 1000 64 1000
```

**What happens**:

- Updates the portal's target to the new coordinates
- Change takes effect immediately
- All players using the portal will now teleport to the new location
- Previous target is overwritten

#### Remove Event Portal

```bash
/wdn event_portal remove <portal_uuid>
/wdn event_portal remove <portal_position>
```

**Description**: Removes an event portal from the system without destroying the physical structure.

**Parameters**:

- `<portal_uuid>`: UUID of the portal to remove OR
- `<portal_position>`: Block coordinates of the portal (x y z)

**Permission**: Level 2 (Moderator)

**Examples**:

```bash
/wdn event_portal remove 12345678-1234-1234-1234-123456789abc
/wdn event_portal remove 100 64 200
/wdn event_portal remove ~ ~ ~
```

**What happens**:

- Removes the portal from the management system
- Portal structure remains but becomes non-functional
- Portal data is deleted from the server
- Cannot be undone

#### Destroy Event Portal

```bash
/wdn event_portal destroy <portal_uuid>
/wdn event_portal destroy <portal_position>
```

**Description**: Completely destroys an event portal including its physical structure.

**Parameters**:

- `<portal_uuid>`: UUID of the portal to destroy OR
- `<portal_position>`: Block coordinates of the portal (x y z)

**Permission**: Level 2 (Moderator)

**Examples**:

```bash
/wdn event_portal destroy 12345678-1234-1234-1234-123456789abc
/wdn event_portal destroy 100 64 200
/wdn event_portal destroy ~ ~ ~
```

**What happens**:

- Destroys the physical portal structure completely
- Removes the portal from the management system
- Portal blocks are broken and dropped (if applicable)
- Cannot be undone

## 🎪 Event Portal Features

### Temporary Nature

- **Quick Setup**: Designed for rapid deployment during events
- **Easy Configuration**: Target can be changed without recreating the portal
- **Event Control**: Can be quickly removed or destroyed for event management

### Enhanced Control

- **Precise Targeting**: Set exact target coordinates during creation
- **Dynamic Reconfiguration**: Change targets during live events
- **UUID or Position Management**: Manage portals by UUID or block position
- **Separate Remove/Destroy**: Choose between data removal or physical destruction

### Event Use Cases

- **Tournament Brackets**: Different portals for different competition stages
- **Timed Events**: Create and destroy portals for specific time periods
- **Emergency Exits**: Quick escape routes that can be created when needed
- **VIP Access**: Special portals for event staff or premium participants

## 💡 Usage Examples

### Tournament Setup

```bash
# Create main tournament entrance
/wdn event_portal create red 0 64 0 1000 64 1000 "Tournament Entrance"

# Create bracket portals
/wdn event_portal create blue 10 64 0 1100 64 1000 "Bracket A"
/wdn event_portal create green 20 64 0 1200 64 1000 "Bracket B"
/wdn event_portal create purple 30 64 0 1300 64 1000 "Finals"

# Get portal info to retrieve UUIDs
/wdn event_portal info 10 64 0
/wdn event_portal info 20 64 0
/wdn event_portal info 30 64 0
```

### Dynamic Event Management

```bash
# Create flexible event portal
/wdn event_portal create orange 50 65 50 100 64 100 "Event Portal"

# Change target during event phases
/wdn event_portal set target 50 65 50 200 64 200  # Phase 1
/wdn event_portal set target 50 65 50 300 64 300  # Phase 2
/wdn event_portal set target 50 65 50 400 64 400  # Final Phase

# Remove when event ends
/wdn event_portal remove 50 65 50
```

### Emergency System

```bash
# Create emergency exit portals
/wdn event_portal create yellow 500 64 500 0 64 0 "Emergency Exit 1"
/wdn event_portal create yellow 600 64 500 0 64 0 "Emergency Exit 2"

# List all event portals for management
/wdn event_portal list

# Remove after emergency
/wdn event_portal destroy 500 64 500
/wdn event_portal destroy 600 64 500
```

### Festival Hub

```bash
# Create festival area portals
/wdn event_portal create pink 0 65 0 100 64 100 "Main Stage"
/wdn event_portal create lime 10 65 0 200 64 200 "Food Court"
/wdn event_portal create cyan 20 65 0 300 64 300 "Game Area"
/wdn event_portal create magenta 30 65 0 400 64 400 "Prize Tent"

# Create return portal at each location
/wdn event_portal create white 100 64 100 0 65 0 "Return to Hub"
/wdn event_portal create white 200 64 200 0 65 0 "Return to Hub"
/wdn event_portal create white 300 64 300 0 65 0 "Return to Hub"
/wdn event_portal create white 400 64 400 0 65 0 "Return to Hub"
```

### Portal Management by UUID

```bash
# Get portal information to find UUID
/wdn event_portal info 100 64 200

# Use UUID for management (more reliable for scripts)
/wdn event_portal set target 12345678-1234-1234-1234-123456789abc 500 70 300
/wdn event_portal info 12345678-1234-1234-1234-123456789abc
/wdn event_portal remove 12345678-1234-1234-1234-123456789abc
```

## 🎯 Best Practices

### Event Planning

- Plan portal locations before the event starts
- Test all portals thoroughly before going live
- Document portal UUIDs for reliable management
- Use descriptive names for easy identification

### During Events

- Monitor portal usage and performance
- Use UUID-based commands for scripted management
- Be ready to quickly change targets as needed
- Keep portal target changes minimal to avoid confusion

### After Events

- Use `remove` to keep structures but disable functionality
- Use `destroy` to completely clean up temporary portals
- Clean up any orphaned portal data
- Document successful portal configurations for future events

### Security Considerations

- Ensure target locations are safe and appropriate
- Test for exploits or unintended access
- Monitor for griefing around portal areas
- Have moderation tools ready for portal management

## 🔗 Related Commands

- [Portal Commands](Commands-Portal.md) - General portal management
- [Teleport Commands](Commands-Teleport.md) - Manual teleportation
- [Dimension Commands](Commands-Dimension.md) - Dimension management

Event portals provide powerful tools for creating dynamic, engaging events with flexible
transportation systems that can be adapted in real-time to meet changing event needs.
