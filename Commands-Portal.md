# 🌀 Portal Commands

This page explains all portal-related commands in World Dimension Nexus. The guide is written for
everyone, including young players and people new to Minecraft servers.

## 🔐 Permission Requirements

- **Level 0 (Everyone)** 👤: View portal information and list portals
- **Level 2 (Moderator)** 🛡️: Create, modify, link, and remove portals

## 📝 Command Reference

### List All Portals

```bash
/wdn portal list
```

**What it does:**

- Shows all portals on the server with their IDs and locations

**Examples:**

```bash
# List all portals on the server
/wdn portal list
```

### List Portals in Dimension

```bash
/wdn portal list <dimension>
```

**What it does:**

- Shows all portals in a specific dimension

**Examples:**

```bash
# List all portals in the lobby dimension
/wdn portal list world_dimension_nexus:lobby_dimension

# List all portals in the creative dimension
/wdn portal list world_dimension_nexus:creative_dimension

# List all portals in the overworld
/wdn portal list minecraft:overworld
```

### Get Portal Information

```bash
/wdn portal info <x> <y> <z>
```

**What it does:**

- Shows detailed information about a portal at specific coordinates

**Examples:**

```bash
# Get info about a portal at coordinates 0, 64, 0
/wdn portal info 0 64 0

# Get info about a portal at coordinates 100, 70, -50
/wdn portal info 100 70 -50
```

### Create a Portal

```bash
/wdn portal create <portal_type> <frame_color>
/wdn portal create <portal_type> <frame_color> <x> <y> <z>
/wdn portal create <portal_type> <frame_color> <x> <y> <z> <name>
```

**What it does:**

- Creates a new portal at your current location or specified coordinates

**Portal Types:**

- **`player`** - Standard player portal for personal use
- **`world`** - World portal for connecting dimensions
- **`unbound`** - Unbound portal that can be linked later
- **`event`** - Event portal (requires moderator permissions)

**Frame Colors:**

- `white`, `orange`, `magenta`, `light_blue`, `yellow`, `lime`, `pink`, `gray`
- `light_gray`, `cyan`, `purple`, `blue`, `brown`, `green`, `red`, `black`

**Examples:**

```bash
# Create a player portal with blue frame at your location
/wdn portal create player blue

# Create a world portal with purple frame at specific coordinates
/wdn portal create world purple 0 64 0

# Create a named event portal with red frame
/wdn portal create event red 100 65 200 "Tournament Portal"

# Create an unbound portal with white frame (can be linked later)
/wdn portal create unbound white
```

### Link Portals

```bash
/wdn portal link <portal_uuid> <target_uuid>
```

**What it does:**

- Links two portals together so players can travel between them

**Examples:**

```bash
# Link two portals using their UUIDs (get UUIDs from portal info)
/wdn portal link abc12345-def6-7890-abcd-ef1234567890 fed09876-cba5-4321-fedc-ba0987654321
```

### Unlink Portal

```bash
/wdn portal unlink <x> <y> <z>
```

**What it does:**

- Removes all links from a portal at the specified coordinates

**Examples:**

```bash
# Unlink a portal at coordinates 0, 64, 0
/wdn portal unlink 0 64 0

# Unlink a portal at coordinates 100, 70, -50
/wdn portal unlink 100 70 -50
```

### Remove a Portal

```bash
/wdn portal remove <x> <y> <z>
```

**What it does:**

- Completely removes a portal at the specified coordinates

**Examples:**

```bash
# Remove a portal at coordinates 0, 64, 0
/wdn portal remove 0 64 0

# Remove a portal at coordinates 50, 65, -25
/wdn portal remove 50 65 -25
```

### Teleport Through Portal

```bash
/wdn portal teleport <x> <y> <z>
/wdn portal teleport <x> <y> <z> <player>
```

**What it does:**

- Manually teleports yourself or another player through a portal

**Examples:**

```bash
# Teleport yourself through a portal at coordinates 0, 64, 0
/wdn portal teleport 0 64 0

# Teleport another player through a portal
/wdn portal teleport 100 65 200 Steve
```

## 🎪 Event Portal Commands

Event portals are special portals that require moderator permissions to create and manage. They use
the `/wdn event_portal` command structure.

### Create Event Portal

```bash
/wdn event_portal create <frame_color> <portal_x> <portal_y> <portal_z> <target_x> <target_y> <target_z>
/wdn event_portal create <frame_color> <portal_x> <portal_y> <portal_z> <target_x> <target_y> <target_z> <name>
```

**What it does:**

- Creates a special event portal with both position and target specified

**Examples:**

```bash
# Create an event portal with blue frame at coordinates 0,64,0 that teleports to 100,65,200
/wdn event_portal create blue 0 64 0 100 65 200

# Create a named event portal with red frame
/wdn event_portal create red 50 65 50 200 70 300 "Tournament Entry Portal"

# Create an event portal with yellow frame for competitions
/wdn event_portal create yellow 10 64 10 500 64 500 "Competition Arena Portal"
```

### List Event Portals

```bash
/wdn event_portal list
```

**What it does:**

- Shows all event portals on the server

**Examples:**

```bash
# List all event portals
/wdn event_portal list
```

### Set Event Portal Target

```bash
/wdn event_portal set target <portal_uuid> <target_x> <target_y> <target_z>
/wdn event_portal set target <portal_x> <portal_y> <portal_z> <target_x> <target_y> <target_z>
```

**What it does:**

- Changes where an event portal teleports players

**Examples:**

```bash
# Set target using portal UUID
/wdn event_portal set target abc12345-def6-7890-abcd-ef1234567890 200 70 300

# Set target using portal coordinates
/wdn event_portal set target 0 64 0 150 65 250
```

### Get Event Portal Information

```bash
/wdn event_portal info <portal_uuid>
/wdn event_portal info <x> <y> <z>
```

**What it does:**

- Shows detailed information about an event portal

**Examples:**

```bash
# Get info using portal UUID
/wdn event_portal info abc12345-def6-7890-abcd-ef1234567890

# Get info using portal coordinates
/wdn event_portal info 0 64 0
```

### Remove Event Portal

```bash
/wdn event_portal remove <portal_uuid>
/wdn event_portal remove <x> <y> <z>
```

**What it does:**

- Removes an event portal (portal blocks remain)

**Examples:**

```bash
# Remove using portal UUID
/wdn event_portal remove abc12345-def6-7890-abcd-ef1234567890

# Remove using portal coordinates
/wdn event_portal remove 0 64 0
```

### Destroy Event Portal

```bash
/wdn event_portal destroy <portal_uuid>
/wdn event_portal destroy <x> <y> <z>
```

**What it does:**

- Completely destroys an event portal including the physical blocks

**Examples:**

```bash
# Destroy using portal UUID
/wdn event_portal destroy abc12345-def6-7890-abcd-ef1234567890

# Destroy using portal coordinates
/wdn event_portal destroy 0 64 0
```

## 💡 Usage Examples

### Basic Portal Network

```bash
# Create a player portal in the lobby
/wdn portal create player blue 0 64 0 "Lobby Portal"

# Create a world portal in the creative dimension
/wdn portal create world green 0 64 0 "Creative Portal"

# Get portal UUIDs from info commands
/wdn portal info 0 64 0

# Link the portals together (use actual UUIDs from info)
/wdn portal link <lobby_portal_uuid> <creative_portal_uuid>
```

### Event Management

```bash
# Create an event portal for a tournament
/wdn event_portal create red 50 65 100 200 70 300 "Tournament Portal"

# Get the portal UUID for management
/wdn event_portal info 50 65 100

# Change the target if needed
/wdn event_portal set target 50 65 100 250 70 350

# Remove the portal after the event (keeps blocks)
/wdn event_portal remove 50 65 100

# Or completely destroy it (removes blocks)
/wdn event_portal destroy 50 65 100
```

### Hub System

```bash
# Create unbound portals in different areas
/wdn portal create unbound blue 0 64 0 "Hub Portal 1"
/wdn portal create unbound red 100 64 0 "Hub Portal 2"
/wdn portal create unbound green 0 64 100 "Hub Portal 3"

# Link them in a network (get UUIDs first)
/wdn portal info 0 64 0
/wdn portal info 100 64 0
/wdn portal info 0 64 100

# Link portals together
/wdn portal link <portal1_uuid> <portal2_uuid>
/wdn portal link <portal2_uuid> <portal3_uuid>
/wdn portal link <portal3_uuid> <portal1_uuid>
```

## 🎯 Portal Types Explained

### Player Portals

- **Purpose**: Personal transportation for individual players
- **Permissions**: Anyone can create
- **Best for**: Small server setups, personal worlds

### World Portals

- **Purpose**: Major connections between dimensions
- **Permissions**: Anyone can create
- **Best for**: Main server transportation network

### Unbound Portals

- **Purpose**: Flexible portals that can be linked later
- **Permissions**: Anyone can create
- **Best for**: Complex portal networks, temporary connections

### Event Portals

- **Purpose**: Special portals for events and competitions
- **Permissions**: Moderators only
- **Best for**: Tournaments, special events, controlled access
- **Features**: Can be created with immediate target, easier management

## 🎯 Best Practices

### Portal Placement

- **Build clear frames** around portals for visibility
- **Add signs** explaining where each portal goes
- **Use different colors** for different destinations
- **Place in logical locations** like hub areas

### Portal Management

- **Document portal UUIDs** for easy linking and management
- **Use descriptive names** when creating portals
- **Test portal links** before opening to players
- **Remove unused portals** to keep things clean

### Event Portal Tips

- **Create with targets** - Event portals can have immediate destinations
- **Use descriptive names** - Essential for event management
- **Plan coordinates** - Know where portals and targets will be
- **Clean up afterwards** - Remove or destroy when events end

## 🚨 Common Issues & Solutions

**"Portal not found"**

- Check the coordinates are correct
- Make sure you're in the right dimension
- Verify the portal still exists with portal info commands

**"Invalid portal type"**

- Use only: `player`, `world`, `unbound`, or `event`
- Check spelling and use lowercase

**"Cannot create portal"**

- Check you have the right permissions for the portal type
- Make sure there's enough space at the coordinates
- Verify the area isn't protected

**"Portal link failed"**

- Check both portal UUIDs are correct
- Make sure both portals exist
- Verify portals aren't already linked

**"Portal is not an event portal"**

- Make sure you're using event portal commands on actual event portals
- Use regular portal commands for non-event portals

## ⚠️ Important Notes

- Portal UUIDs are generated automatically when you create portals
- Use portal info commands to find portal UUIDs for linking
- Event portals require moderator permissions to create
- Event portals can be created with immediate targets
- Removing a portal keeps the blocks, destroying removes everything
- Players can walk through linked portals to teleport

## 🔗 Related Commands

- [Dimension Commands](Commands-Dimension.md) - Create destinations for portals
- [Teleport Commands](Commands-Teleport.md) - Alternative transportation
- [Debug Commands](Commands-Debug.md) - Troubleshoot portal issues
