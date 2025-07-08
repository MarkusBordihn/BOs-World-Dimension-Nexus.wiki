# 🏠 Example: Building a Lobby System

This comprehensive tutorial will guide you through creating a professional lobby system that serves
as the central hub for your multi-world server.

## 🎯 What We'll Build

By the end of this tutorial, you'll have:

- ✅ A beautiful lobby dimension that welcomes players
- ✅ Automatic teleportation for new and returning players
- ✅ Clear navigation to different server areas
- ✅ Professional spawn area with information boards
- ✅ Death recovery system that brings players back to lobby

## 📋 Prerequisites

Before starting, ensure you have:

- World Dimension Nexus mod installed and working
- Gamemaster permissions (level 3) or higher
- At least one other dimension to connect to (survival, creative, etc.)
- Basic building skills in Minecraft

## 🚀 Quick Start: Import Pre-built Lobby

The fastest way to get started is using our pre-built lobby dimension:

```bash
/wdn dimension import lobby_dimension.wdn
```

This command imports a complete lobby dimension with:

- **Pre-built lobby structure** with spawn platform and navigation areas
- **Pre-configured spawn point** in the optimal location
- **Example information boards** and teleport zones
- **Professional design** ready for customization

**Expected output:**

```
Successfully imported dimension 'lobby' from lobby_dimension.wdn
Dimension loaded and ready for use.
```

**⚠️ Important Note:**
After importing, only the terrain and blocks are immediately available for testing. For full
functionality including entities, NPCs, item frames, and other advanced features, a **complete
server restart is required**. However, the hotloaded version is perfect for initial testing and
exploring the layout.

## 🔄 Testing the Imported Lobby

Test your new lobby immediately after import:

```bash
/wdn teleport dimension lobby
```

You can explore the structure and test basic functionality right away, but remember that some
features will only work after a server restart.

## 🏗️ Alternative: Create Custom Lobby from Scratch

If you prefer to build your own lobby from the ground up:

```bash
/wdn dimension create lobby flat creative
```

This command:

- **Creates** a dimension named "lobby"
- **Uses** flat world generation (perfect for building)
- **Sets** creative mode for easy construction

**Expected output:**

```
Successfully created dimension 'lobby' with flat generation and creative mode.
```

## 🚀 Step 2: Teleport and Start Building

Enter your new lobby dimension:

```bash
/wdn teleport dimension lobby
```

You'll spawn on a flat grass world. Now let's build an impressive lobby!

### Basic Lobby Structure

**Recommended lobby features:**

1. **Central spawn platform** (15x15 minimum)
2. **Welcome area** with server information
3. **Portal areas** or teleport zones for different worlds
4. **Rules and information boards**
5. **Decorative elements** (fountain, statue, gardens)

### Building Tips

- **Use beacons** for dramatic lighting effects
- **Create pathways** with different colored concrete or terracotta
- **Add height variation** with stairs, slabs, and different levels
- **Include seating areas** where players can chat
- **Make it memorable** - this is players' first impression!

## 📍 Step 3: Configure Spawn Point (Optional for Imported Lobby)

**Note:** If you imported the pre-built lobby, a spawn point is already configured optimally. You
can skip this step or adjust it to your preference.

For custom lobbies or spawn point adjustments:

1. **Stand in the center** of your spawn platform
2. **Face the main lobby area** (where you want players to look when they spawn)
3. **Set the spawn point:**

```bash
/wdn dimension set spawnpoint lobby ~ ~ ~
```

**Expected output:**

```
Set spawn point for dimension 'lobby' to [0, 65, 0]
```

## 🎮 Step 4: Configure Game Mode

For most lobby systems, adventure mode works best:

```bash
/wdn dimension set gametype lobby adventure
```

**Why adventure mode?**

- Prevents players from breaking blocks
- Allows interaction with buttons, levers, and doors
- Maintains the lobby's appearance
- Prevents griefing while allowing exploration

## 🚪 Step 5: Customize Navigation Areas

The imported lobby includes example navigation areas that you can customize:

### Update Information Boards

Replace the example signs with your server-specific information:

- **Server rules**
- **Staff contact information**
- **Available worlds and their purposes**
- **Special events or announcements**

### Teleport Zones

Modify the existing teleport signs or create new ones:

**Example sign setup:**

```
[CREATIVE WORLD]
Stand here and type:
/wdn teleport dimension creative
```

**Or use auto-teleport zones:**

```bash
# Players automatically go to creative when they step on specific blocks
# (This would require additional setup with auto-teleport rules)
```

## 🤖 Step 6: Set Up Auto-Teleport Rules

Make your lobby the central hub with auto-teleport rules:

```bash
# New players start in lobby
/wdn autoteleport add on_first_join lobby

# Players return to lobby when they die
/wdn autoteleport add on_death lobby

# Players return to lobby after server restarts
/wdn autoteleport add on_server_restart lobby
```

**Expected output for each:**

```
Successfully added auto-teleport rule: on_first_join -> lobby
Successfully added auto-teleport rule: on_death -> lobby
Successfully added auto-teleport rule: on_server_restart -> lobby
```

## 🏗️ Step 7: Connect Other Worlds

### Create Connected Dimensions

```bash
# Main survival world
/wdn dimension create survival normal survival

# Creative building world
/wdn dimension create creative void creative

# Minigames area
/wdn dimension create minigames flat adventure

# Staff area
/wdn dimension create staff void creative
```

### Test Connections

```bash
# Test teleportation to each world
/wdn teleport dimension survival
/wdn teleport back

/wdn teleport dimension creative
/wdn teleport back

/wdn teleport dimension minigames
/wdn teleport back
```

## 🎨 Step 8: Advanced Lobby Features

### Multiple Lobby Areas

Create different sections for different purposes:

```bash
# Create specialized lobby areas
/wdn dimension create lobby_events flat adventure
/wdn dimension create lobby_vip flat creative
/wdn dimension create lobby_tutorial flat adventure
```

### Themed Sections

Build different themed areas within your main lobby:

- **Medieval section** → Survival world access
- **Modern section** → Creative world access
- **Futuristic section** → Minigames access
- **Natural section** → Resource worlds access

### Interactive Elements

Add interactive features to enhance player experience:

- **Clickable signs** with server information
- **Hidden areas** for exploration
- **Easter eggs** for returning players
- **Seasonal decorations** for events

## 📋 Step 9: Test Your Lobby System

### Testing Checklist

- [ ] **Spawn point works correctly**
- [ ] **Players spawn facing the right direction**
- [ ] **Auto-teleport rules function properly**
- [ ] **Navigation signs are clear and accurate**
- [ ] **All connected worlds are accessible**
- [ ] **Game mode restrictions work as intended**
- [ ] **No griefing vulnerabilities exist**

### Test Scenarios

```bash
# Test new player experience
/wdn autoteleport add on_first_join lobby
# Have a test account join the server

# Test death recovery
/wdn autoteleport add on_death lobby
# Test dying in various dimensions

# Test server restart recovery
/wdn autoteleport add on_server_restart lobby
# Restart server and verify functionality
```

## 🚀 Step 10: Going Live

### Pre-Launch Tasks

1. **Final building touches**
2. **Double-check all teleport destinations**
3. **Test with multiple players**
4. **Create backup of lobby dimension**
5. **Prepare staff training materials**

### Launch Commands

```bash
# Export lobby for backup
/wdn dimension export lobby

# Verify all auto-teleport rules
/wdn autoteleport list

# Check dimension information
/wdn dimension info lobby
```

## 💡 Advanced Lobby Concepts

### Multi-Hub System

```bash
# Create specialized hubs
/wdn dimension create hub_survival flat adventure
/wdn dimension create hub_creative flat creative
/wdn dimension create hub_events flat adventure

# Connect them with auto-teleport rules
/wdn autoteleport add on_first_join hub_survival
```

### Seasonal Lobbies

```bash
# Create seasonal variations
/wdn dimension create lobby_christmas flat adventure
/wdn dimension create lobby_halloween flat adventure

# Switch auto-teleport rules for events
/wdn autoteleport remove on_first_join
/wdn autoteleport add on_first_join lobby_christmas
```

### VIP/Donor Lobbies

```bash
# Create special areas for supporters
/wdn dimension create vip_lobby flat creative

# Use permission-based access
# (Players with special permissions can access via commands)
```

## 🛠️ Maintenance and Updates

### Regular Maintenance

- **Weekly**: Check for griefing or changes
- **Monthly**: Update information signs
- **Seasonally**: Refresh decorations and themes
- **After updates**: Verify all systems work correctly

### Backup Schedule

```bash
# Weekly lobby backup
/wdn dimension export lobby

# Before major changes
/wdn dimension export lobby
# Make changes
# Test thoroughly
```

### Performance Monitoring

- Monitor player flow through lobby
- Check for bottlenecks or confusion points
- Gather player feedback on navigation
- Adjust auto-teleport rules based on usage

## 🎯 Success Metrics

### A Great Lobby Should:

✅ **Welcome new players** with clear information
✅ **Provide easy navigation** to all server areas
✅ **Prevent griefing** while allowing exploration
✅ **Load quickly** without lag
✅ **Look impressive** and professional
✅ **Function reliably** across server restarts
✅ **Scale well** with increasing player count

### Common Improvements

- **Add more interactive elements**
- **Create better visual separation** between areas
- **Improve signage clarity**
- **Add more seating and social areas**
- **Include staff offices or help desks**

## 🔗 Related Tutorials

- [Creating a Creative World](Examples-Creative-World.md) - Set up building dimensions
- [Minigame Dimension Setup](Examples-Minigame-Dimension.md) - Event hosting areas
- [Auto-Teleport System](Auto-Teleport-System.md) - Advanced automation rules
- [Game Mode Management](Game-Mode-Management.md) - Optimize player experience

Your lobby system is now complete and ready to welcome players to your multi-dimensional server!
Remember to keep improving based on player feedback and server needs!
