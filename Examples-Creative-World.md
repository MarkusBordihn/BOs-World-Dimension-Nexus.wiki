# 🏗️ Example: Setting Up a Creative World

This step-by-step tutorial will guide you through creating a dedicated creative building world on
your server.

## 🎯 What We'll Build

By the end of this tutorial, you'll have:

- ✅ A dedicated creative dimension with void generation
- ✅ A proper spawn platform for builders
- ✅ Creative game mode automatically applied
- ✅ Easy teleportation access for players
- ✅ Safety features to prevent accidents

## 📋 Prerequisites

Before starting, ensure you have:

- World Dimension Nexus mod installed and working
- Gamemaster permissions (level 3) or higher
- Basic understanding of Minecraft commands

## 🚀 Step 1: Create the Creative Dimension

```bash
# Create a new creative dimension with void generation and creative mode
/wdn dimension create creative_dimension void creative
```

This command:

- **Creates** a dimension named "creative_dimension"
- **Uses** void world generation (empty space)
- **Sets** the default game mode to creative

**Expected output:**

```
Successfully created dimension 'creative_dimension' with void generation and creative mode.
```

## 🏢 Step 2: Build a Spawn Platform

Since we're using void generation, we need to create a safe spawn area:

1. **Teleport to the new dimension:**

   ```bash
   # Teleport to the creative dimension
   /wdn teleport dimension world_dimension_nexus:creative_dimension
   ```

2. **You'll spawn in void** - don't panic! You're in creative mode.

3. **Build a spawn platform** around coordinates 0, 64, 0:
    - Use a solid, recognizable block (like quartz or stone bricks)
    - Make it at least 9x9 blocks for safety
    - Add some lighting (torches, glowstone, or sea lanterns)
    - Consider adding walls or barriers to prevent accidental falls

4. **Optional: Add decorative elements:**
    - Welcome signs with server rules
    - Item frames with tools
    - Information boards about the world

## 📍 Step 3: Set the Spawn Point

Once your platform is ready, set it as the official spawn point:

```bash
# Set the spawn point to your current location in the creative dimension
/wdn dimension set spawnpoint world_dimension_nexus:creative_dimension ~ ~ ~
```

This uses your current location as the spawn point.

**Expected output:**

```
Set spawn point for dimension 'world_dimension_nexus:creative_dimension' to [0, 64, 0]
```

**💡 Pro Tip:** Stand in the center of your platform when setting the spawn point!

## 🧪 Step 4: Test the Setup

Let's verify everything works correctly:

1. **Go back to overworld:**

```bash
# Return to your previous location
/wdn teleport back
```

2. **Teleport to creative dimension again:**

```bash
# Teleport to the creative dimension
/wdn teleport dimension world_dimension_nexus:creative_dimension
```

3. **Verify you spawn on your platform** in creative mode

4. **Test with another player** (if available):

```bash
# Teleport another player to the creative dimension
/wdn teleport dimension world_dimension_nexus:creative_dimension <playername>
```

## 🎯 Step 5: Add Access Rules (Optional)

Make the creative world more accessible with auto-teleport rules:

### Option A: Creative Access for Builders

```bash
# Set up auto-teleport for creative building sessions
/wdn autoteleport add once_per_server_join world_dimension_nexus:creative_dimension
```

### Option B: Death Recovery

```bash
# Send players to creative world when they die (useful for testing)
/wdn autoteleport add on_death world_dimension_nexus:creative_dimension
```

**⚠️ Note:** Be careful with death auto-teleport in creative worlds - consider if this fits your
server's gameplay style.

## 🔧 Step 6: Advanced Configuration (Optional)

### Add a Return System

Create a way for players to easily return to survival:

1. **Build a return portal area** on your spawn platform
2. **Add command blocks** with teleport commands (requires additional setup)
3. **Create signs** with instructions for players

### Set Up Building Areas

Consider organizing your creative world:

1. **Mark different zones** for different types of builds
2. **Create pathways** between major building areas
3. **Add coordinates markers** to help players navigate
4. **Establish building guidelines** with signs

## 📊 Managing Your Creative World

### Regular Maintenance

**Weekly tasks:**

- Check for inappropriate builds
- Clean up unfinished structures (if server policy allows)
- Backup the creative world: `/wdn dimension export world_dimension_nexus:creative_dimension`

**Monthly tasks:**

- Review and showcase impressive builds
- Archive old builds if space is needed
- Update spawn area decorations or information

### Player Guidelines

Create clear rules for your creative world:

- **Build size limits** (if any)
- **Content guidelines** (appropriate builds only)
- **Collaboration rules** (how players can work together)
- **Resource availability** (unlimited in creative)

## 🎨 Creative World Variations

### Theme-Based Creative Worlds

You can create multiple creative worlds for different purposes:

```bash
# Modern city building
/wdn dimension create modern_city_dimension flat creative

# Medieval fantasy builds
/wdn dimension create medieval_dimension void creative

# Redstone testing area
/wdn dimension create redstone_dimension flat creative

# Pixel art gallery
/wdn dimension create pixelart_dimension void creative
```

### Size-Specific Worlds

```bash
# Small builds and testing
/wdn dimension create small_builds_dimension void creative

# Massive projects
/wdn dimension create mega_builds_dimension void creative
```

## 🚨 Troubleshooting Common Issues

### Players Fall Through Platform

- **Cause:** Spawn point set in air instead of on solid block
- **Solution:** Rebuild platform and reset spawn point on solid ground

### Can't Access Creative World

- **Cause:** Permission issues or dimension not found
- **Solution:** Check dimension exists with `/wdn dimension list` and verify permissions

### Platform Too Small

- **Cause:** Initial platform too small for multiple players
- **Solution:** Expand platform to at least 15x15 for busy servers

### Players Get Lost

- **Cause:** No clear navigation in void world
- **Solution:** Add coordinate markers, pathways, and return signs

## 🎯 Success Checklist

After completing this tutorial, verify:

- ✅ Creative dimension exists and loads properly
- ✅ Players spawn safely on your platform
- ✅ Game mode automatically switches to creative
- ✅ Players can return to other dimensions easily
- ✅ Spawn area is well-lit and decorated
- ✅ Clear instructions are available for players

## 🔮 Next Steps

Now that you have a basic creative world:

1. **Explore other tutorials:**
    - [🎮 Creating a Minigame Dimension](Examples-Minigame-Dimension.md)
    - [🏠 Building a Lobby System](Examples-Lobby-System.md)

2. **Advanced features:**
    - Set up portal connections
    - Create themed building areas
    - Implement build competitions

3. **Server integration:**
    - Connect with permission systems
    - Add economy features (if desired)
    - Create build showcases

## 🔗 Related Documentation

- [🌍 Dimension Management](Dimension-Management.md) - More dimension features
- [🚀 Teleportation System](Teleportation-System.md) - Advanced teleportation
- [📂 Import & Export](Import-Export.md) - Backing up your creative builds
- [🔧 Configuration](Configuration.md) - Customizing behavior

**💡 Pro Tip**: Start simple with one creative world, then expand based on your community's needs.
The most successful creative servers grow organically based on player feedback!
