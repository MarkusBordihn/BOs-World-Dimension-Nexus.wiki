# 🎮 Game Mode Management

This guide explains how World Dimension Nexus handles game modes across different dimensions.

## 🎯 How Game Modes Work

Each dimension can have its own default game mode that automatically applies when players enter:

- **Automatic switching** when entering dimensions
- **Persistent settings** across server restarts
- **Fallback to server default** if not configured

## ⚙️ Setting Up Game Modes

### During Dimension Creation

```bash
# Create dimension with specific game mode
/wdn dimension create creative void creative
/wdn dimension create survival normal survival
/wdn dimension create minigames flat adventure
```

### Changing Existing Dimensions

```bash
# Set dimension game mode
/wdn dimension set gametype creative creative
/wdn dimension set gametype survival survival
```

## 🎮 Available Game Modes

### Survival Mode

**Best for**: Main gameplay, survival worlds, challenges

- ❤️ Health and hunger mechanics
- 💎 Resource gathering and crafting
- 👹 Monster spawning and combat

### Creative Mode

**Best for**: Building worlds, creative projects, showcases

- 🚀 Flight capability
- 📦 Unlimited blocks and items
- ⚡ Instant block breaking
- 🛡️ No damage or hunger

### Adventure Mode

**Best for**: Minigames, story worlds, controlled experiences

- 🚫 Cannot break/place blocks (unless tool allows)
- ❤️ Health and hunger active
- 🎮 Designed for custom maps and games

### Spectator Mode

**Best for**: Observation, showcases, event watching

- 👻 Phase through blocks and entities
- 🚀 Free flight with increased speed
- 🚫 Cannot interact with world

## 🔄 Game Mode Transitions

When players teleport between dimensions, their game mode automatically changes:

```bash
# Player teleports from survival to creative dimension
/wdn teleport dimension creative
# → Player automatically switches to creative mode
```

### Safety Features

- **Inventory preservation** during mode switches
- **Flight state management** to prevent fall damage
- **Position validation** for safe landings

## 📋 Best Practices

### Dimension Design

1. **Match mode to purpose**: Creative for building, Survival for gameplay
2. **Clear communication**: Inform players about dimension purposes
3. **Test transitions**: Verify game mode changes work correctly

### Common Setups

```bash
# Creative building server
/wdn dimension create hub flat creative
/wdn dimension create plots flat creative

# Adventure server
/wdn dimension create lobby flat adventure
/wdn dimension create quest1 normal adventure

# Mixed server
/wdn dimension create spawn flat adventure
/wdn dimension create creative void creative
/wdn dimension create survival normal survival
```

## 🚨 Common Issues

**"Game mode not changing"**

- Check: `/wdn dimension info <name>`
- Verify game mode is set correctly
- Test with admin account first

**"Inventory lost during transitions"**

- Normal behavior between creative/survival
- Prevents creative items in survival mode
- Use ender chests for important items

## 🔗 Related Commands

- [`/wdn dimension set gametype`](Commands-Dimension.md#set-default-game-mode)
- [`/wdn dimension info`](Commands-Dimension.md#get-dimension-information)
