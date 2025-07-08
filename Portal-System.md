# 🏛️ Portal System

The Portal System provides physical gateways between dimensions, allowing players to travel
seamlessly without using commands.

## 🎯 What are Portals?

Portals are physical structures in the world that players can walk through to travel between
dimensions.
Unlike command-based teleportation, portals provide:

- **Visual presence** in the world
- **Intuitive interaction** (just walk through)
- **Immersive travel experience**
- **No commands required** for players

## ⚠️ Current Status

**Portal System Status: Under Development**

The portal system is currently being developed and is not yet fully available.
This documentation describes the planned features and functionality.

## 🚀 Planned Portal Features

### Portal Types

**Basic Portals:**

- Simple rectangular frames
- Single destination per portal
- Bi-directional or one-way options
- Customizable frame materials

**Advanced Portals:**

- Multi-destination hubs
- Conditional access (permissions, items, etc.)
- Animated effects and particles
- Sound effects on travel

**Special Portals:**

- Temporary portals (expire after time)
- Private portals (player-specific)
- Group portals (team/guild access)
- Event portals (special occasions)

### Portal Mechanics

**Activation:**

- Walk through the frame to teleport
- Optional activation items or keys
- Cooldown periods between uses
- Safety checks before teleportation

**Visual Effects:**

- Particle effects at portal frame
- Animation when players pass through
- Different effects for different destinations
- Customizable portal "filling" (water-like, nether-like, etc.)

## 🔧 Planned Portal Commands

### Portal Creation (Planned)

```bash
# Create a basic portal
/wdn portal create <name> <destination>

# Create portal with specific coordinates
/wdn portal create <name> <destination> <x> <y> <z>

# Create portal with frame material
/wdn portal create <name> <destination> material:<block>
```

### Portal Management (Planned)

```bash
# List all portals
/wdn portal list

# Get portal information
/wdn portal info <name>

# Remove a portal
/wdn portal remove <name>

# Enable/disable a portal
/wdn portal enable <name>
/wdn portal disable <name>
```

### Portal Configuration (Planned)

```bash
# Set portal permissions
/wdn portal set permission <name> <level>

# Set portal cooldown
/wdn portal set cooldown <name> <seconds>

# Set portal effects
/wdn portal set effect <name> <effect_type>
```

## 🏗️ Portal Construction (Planned)

### Basic Portal Frame

**Standard Portal Size:**

- Minimum: 3x3 blocks (1x1 walkable area)
- Recommended: 4x5 blocks (2x3 walkable area)
- Maximum: 10x10 blocks (8x8 walkable area)

**Frame Materials:**

- **Obsidian**: Classic portal material, very durable
- **Quartz**: Clean, modern appearance
- **Stone Bricks**: Medieval or ancient theme
- **Custom Blocks**: Any solid block (configurable)

### Portal Hub Design

**Central Hub Concept:**

```
    [Portal A]
        |
[Portal D] - [HUB] - [Portal B]
        |
    [Portal C]
```

**Multi-Level Hubs:**

- Ground level: Common destinations
- Upper level: Special or restricted areas
- Lower level: Service or utility areas

## 🎮 Player Experience (Planned)

### Portal Discovery

**Visual Indicators:**

- Particle effects around active portals
- Distinct portal "filling" effects
- Information signs near portals
- Coordinate displays or destination names

**Audio Cues:**

- Ambient sounds near portals
- Activation sounds when approaching
- Travel sounds during teleportation
- Arrival sounds at destination

### Portal Interaction

**Simple Usage:**

1. **Approach portal** - see visual effects
2. **Walk through frame** - automatic teleportation
3. **Arrive at destination** - smooth transition
4. **Continue playing** - no commands needed

**Advanced Interactions:**

- **Hold items** to access special destinations
- **Group travel** - multiple players at once
- **Permission checking** - access control
- **Conditional activation** - time, location, or event based

## 🔧 Integration with Existing Systems

### Dimension Management

Portals will integrate with existing dimension features:

- **Automatic destinations** to all created dimensions
- **Spawn point respect** - arrive at proper locations
- **Game mode handling** - follow dimension settings
- **Safety features** - use existing teleportation safety

### Auto-Teleport Compatibility

Portals will work alongside auto-teleport:

- **Portal overrides** auto-teleport when available
- **Fallback behavior** if portal is disabled
- **Event logging** for both portal and auto-teleport usage

### Permission System

Portal access will respect existing permissions:

- **Dimension access** - same as teleport commands
- **Portal-specific** permissions for restricted areas
- **Admin controls** for portal management

## 🎯 Planned Use Cases

### Server Lobbies

**Lobby Portal Hub:**

- Central spawn area with multiple portals
- Each portal leads to different server areas
- Clear labeling and visual themes
- One-way portals from activities back to lobby

### Dimension Networks

**Connected Worlds:**

- Bi-directional portals between related dimensions
- Themed portal designs matching destinations
- Network maps showing connections
- Emergency return portals

### Event Areas

**Special Event Portals:**

- Temporary portals for events
- Restricted access during events
- Special effects and themes
- Automatic cleanup after events

### Private Areas

**Player-Owned Portals:**

- Personal portals to private dimensions
- Access control for friends/groups
- Customizable appearance
- Limited number per player

## 🔮 Future Enhancements

### Advanced Portal Features

**Smart Portals:**

- **Destination selection** - choose from multiple options
- **Conditional routing** - different destinations based on conditions
- **Dynamic destinations** - change based on time or events
- **Portal networks** - interconnected portal systems

**Portal Customization:**

- **Custom effects** - unique visual styles
- **Sound packs** - themed audio experiences
- **Animation options** - different portal behaviors
- **Material variations** - unlimited frame options

### Integration Possibilities

**Plugin Integration:**

- **Economy systems** - portal usage fees
- **Permission plugins** - advanced access control
- **Quest systems** - portal-based objectives
- **World generation** - procedural portal placement

**Server Features:**

- **Cross-server portals** - connect multiple servers
- **Load balancing** - distribute players across worlds
- **Analytics** - track portal usage patterns
- **Maintenance tools** - automated portal management

## 🚨 Current Alternatives

While waiting for the portal system, you can create portal-like experiences:

### Command Block Portals

**Setup:**

1. **Build portal frame** with your chosen material
2. **Place pressure plates** inside the frame
3. **Hide command blocks** underneath
4. **Set teleport commands** in command blocks
5. **Add redstone circuitry** for activation

**Example Command:**

```
/execute as @p run wdn teleport dimension creative
```

### Sign-Based Portals

**Simple Alternative:**

1. **Build attractive portal frame**
2. **Place signs** with instructions
3. **Add clear directions** for teleport commands
4. **Include destination information**

**Example Signs:**

```
[Portal to Creative World]
Click sign below to travel
↓
[Click here to teleport]
/wdn teleport dimension creative
```

### Themed Portal Areas

**Building Tips:**

- **Use consistent themes** for each destination
- **Add particle effects** with redstone contraptions
- **Create immersive environments** around portals
- **Include information boards** and navigation aids

## 🔗 Related Documentation

- [🌍 Dimension Management](Dimension-Management.md) - Creating portal destinations
- [🚀 Teleportation System](Teleportation-System.md) - Current teleportation features
- [🏠 Building a Lobby System](Examples-Lobby-System.md) - Portal hub design ideas
- [📋 Commands Overview](Commands-Overview.md) - Current available commands

---

**💡 Pro Tip**: While waiting for the full portal system, you can create impressive portal
experiences using command blocks and creative building.
The visual impact is often more important than the technical implementation!
