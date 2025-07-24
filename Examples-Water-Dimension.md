# 🌊 Example: Creating a Water Dimension

This tutorial will guide you through setting up a beautiful water dimension perfect for fishing,
underwater exploration, and aquatic adventures.

## 🎯 What We'll Build

- ✅ A stunning water world with underwater structures
- ✅ Perfect fishing spots and aquatic environments
- ✅ Pre-built underwater bases and exploration areas
- ✅ Optimized spawn point for water activities

## 📋 Prerequisites

- World Dimension Nexus mod installed and working
- Gamemaster permissions (level 3) or higher
- Optional: Aqua Affinity and Respiration enchanted gear for exploration

## 🚀 Quick Start: Import Pre-built Water Dimension

```bash
# Import a pre-built fishing/water dimension for instant setup
/wdn dimension import fishing_dimension.wdn
```

This imports a complete water dimension featuring:

- **Vast ocean areas** with varying depths
- **Pre-built underwater structures** including bases and ruins
- **Optimized fishing spots** with different biomes
- **Pre-configured spawn point** on a safe platform
- **Beautiful coral reefs** and underwater landscapes

**⚠️ Important Note:**
After importing, terrain and basic structures are immediately available for testing. However, for
full functionality including fish spawning, underwater mobs, and coral animations, a **complete
server restart is required**. The hotloaded version is perfect for initial exploration.

## 🔄 Testing the Water Dimension

```bash
# Teleport to the fishing/water dimension to explore and test
/wdn teleport dimension world_dimension_nexus:fishing_dimension
```

You'll spawn on a safe platform above water where you can:

- **Dive down** to explore underwater structures
- **Test fishing mechanics** in different areas
- **Check spawn point positioning** for optimal experience

## 🎮 Configure Game Mode

```bash
# Set the default game mode for the fishing dimension to survival
/wdn dimension set gametype world_dimension_nexus:fishing_dimension survival
```

**Why survival mode?**

- Realistic underwater mechanics with oxygen management
- Authentic fishing gameplay
- Resource gathering from ocean monuments

## 📍 Spawn Point Configuration (Optional)

```bash
# Set the spawn point to your current location in the fishing dimension
/wdn dimension set spawnpoint world_dimension_nexus:fishing_dimension ~ ~ ~
```

**Note:** The imported fishing dimension already has an optimally placed spawn point. You can adjust
it if needed.

## 🐟 Key Features

### Prime Fishing Locations

- **Deep ocean zones** for rare fish and treasure
- **Coral reef areas** for tropical fish varieties
- **River systems** for freshwater fishing
- **Underwater caves** for unique catches

### Safety Features

- **Air pocket chambers** for underwater breathing
- **Safe diving platforms** at various depths
- **Emergency exit routes** to surface areas
- **Respawn-friendly spawn point** above water level

### After Server Restart

Once fully restarted, enjoy:

- **Diverse fish spawning** in appropriate biomes
- **Guardian and elder guardian** encounters
- **Dolphin interactions** and assistance
- **Coral reef ecosystems** with tropical fish

## 🏗️ Customization Options

```bash
# Switch to creative mode for building and customizing
/wdn dimension set gametype world_dimension_nexus:fishing_dimension creative
```

**Recommended additions:**

- **Floating islands** with unique fishing spots
- **Underwater glass tunnels** for safe exploration
- **Deep sea research stations**
- **Custom coral formations** using colored blocks

## 🤖 Auto-Teleport Integration

```bash
# Automatically send players to the fishing dimension for tournaments
/wdn autoteleport add once_per_day world_dimension_nexus:fishing_dimension

# Peaceful respawn location (alternative to lobby)
/wdn autoteleport add on_death world_dimension_nexus:fishing_dimension
```

## 🏊 Essential Preparations

Before exploring the water dimension:

- **Bring underwater breathing gear** (helmets with Respiration)
- **Aqua Affinity tools** for underwater mining
- **Boats** for surface transportation
- **Night vision potions** for deep water exploration

## 🎣 Fishing Tournament Setup

### Tournament Areas

The dimension includes designated tournament zones:

- **Competition platforms** for organized events
- **Judging areas** for catch evaluation
- **Spectator zones** for watching tournaments

### Event Management

```bash
# Set up tournament-specific rules
/wdn dimension set gametype world_dimension_nexus:fishing_dimension adventure

# Temporary fishing tournament mode
/wdn autoteleport add once_per_server_join world_dimension_nexus:fishing_dimension
# Run tournament
/wdn autoteleport remove once_per_server_join
```

## 📋 Testing Checklist

### Essential Tests

- [ ] **Spawn point functions correctly** above water
- [ ] **Players can safely dive** and return to surface
- [ ] **Underwater structures are accessible**
- [ ] **Fishing mechanics work** in different areas

### Post-Restart Tests

- [ ] **Fish spawn correctly** in appropriate areas
- [ ] **Marine mobs appear** as expected
- [ ] **Coral reefs are active** with movement and color

## 🌊 Advanced Features

```bash
# Arctic fishing dimension for cold biomes
/wdn dimension create arctic_fishing_dimension normal survival

# Tropical lagoon dimension for warm biomes
/wdn dimension create tropical_lagoon_dimension normal survival
```

## 🎯 Success Metrics

A great water dimension should:

✅ **Provide safe exploration** with emergency exits

✅ **Offer diverse fishing experiences** across different areas

✅ **Include stunning underwater visuals** and structures

✅ **Balance challenge and accessibility** for all players

✅ **Perform well** without lag from water rendering

## 🔗 Related Tutorials

- [Building a Lobby System](Examples-Lobby-System.md) - Connect water dimension to main hub
- [Auto-Teleport System](Auto-Teleport-System.md) - Set up fishing tournament automation
- [Game Mode Management](Game-Mode-Management.md) - Optimize underwater gameplay

Your water dimension is now ready to provide endless aquatic adventures!
