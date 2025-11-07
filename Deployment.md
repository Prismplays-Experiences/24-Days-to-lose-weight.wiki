## Deployment Workflow
- We're using Mantle to deploy games

## 🧠 Mantle Explanation

[Mantle](https://github.com/blake-mealey/mantle) — deployment and infrastructure management tool for Roblox experiences. It handles publishing places, managing game configurations, syncing developer products/gamepasses. And this for multiple groups

## 🥊 Mantle Functionality

### 🚀 **Experience Deployment**
- Publishes Roblox place files (`.rbxlx`) to the cloud
- Handles environment-specific (group-specific) configurations and settings

### 🎯 **Product, Gamepass, Experience Info Management**
- Publishes products and gamepasses from files
- Generates module scripts with info about game

### 🔧 **Configuration Management**
- Manages experience settings for every group (avatar type, devices, player count, etc.)

## 📝 **Configuration Files**
- Each environment (tag/group) has its own Mantle configuration. It's like an instruction what we should include in our game and settings of this game
- They're located in `PrismTemplate/MantleConfigs` dir

Group configs:
- **dev-mantle.yml** - Development environment (Group: 35834292)
- **prod-mantle.yml** - Production environment (Group: 35058813)
- **feature-mantle.yml** - Dynamically generated for feature branches

## 💻 Deployment Commands

### 1. **Full Deployment with Assets**
```bash
# Complete build and deployment
lunar create --tag dev    # Deploy to development
lunar create --tag prod   # Deploy to production
lunar create --tag feature_newUI  # Deploy to feature branch
```

This command sequence from `#create.luau`:
- Syncs assets using Asphalt
- Compiles source code
- Builds place files
- Deploys to Roblox using Mantle
- Syncs products/passes, experience info

### 2. **Products & Passes & Experience Info Only**
```bash
# Deploys & sync products/passes. This command takes tag which is saved in TagStore.txt (more about it in Tag wiki page)
lunar sync-info

# This command also can take Tag instead of reading saved
lunar sync-info --tag dev
lunar sync-info --tag prod

# Sync without deploying (But this only works if experience was published before)
lunar sync-info --no-deploy
# or
lunar sync-info -n

# Sync with mocked info (Without deploying at all, but gives fake ids)
lunar sync-info --offline
# or
lunar sync-info -o
```

From `#sync-info.luau`, this command:
- Creates Mantle working configuration if needed (if you're deploying using feature_ environment)
- Optionally deploys the experience (deploys by default. Can be changed to false if provided `--no-deploy` or `-n` args)
- Syncs developer products and gamepasses
- Generates information modules

## 📝 Generated Marketing Information

Mantle automatically generates modules `Marketing.luau` and `ExperienceInfo.luau`

## 🖊 Using Marketing Information in Scripts

Example:

```lua
local Marketing = require("@Info/Marketing")
local ExperienceInfo = require("@Info/ExperienceInfo")
local placeId = require("@Info/PlaceId").Get() -- you need to receive PlaceId ONLY from this module script, NOT from the game.placeId

-- Use product IDs in your scripts
MarketplaceService:PromptProductPurchase(Player, Marketing.Products["50 Gold"].assetId)

if placeId == ExperienceInfo.Places.Lobby.Id then
   print(Player.name.. " is in Lobby!")
end

-- Teleport between places
TeleportService:Teleport(placeId, Player)
```

## 🤵 Configuration Management

### **Automatic Config Generation**
For feature branches, Mantle automatically creates feature-mantle.yml based on your dev-mantle.yml template, just replaces groupId and some small things

### **Environment-Specific Settings**
Each environment can have different:
- Roblox group ownership
- Player count limits
- Access permissions (private/public)
- Avatar settings
- Spatial voice configuration
- and etc