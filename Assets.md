## Assets Using Workflow
- We prefer using Asphalt for deploying into Roblox from files in repository

## What is Asphalt?

[Asphalt](https://github.com/jackTabsCode/asphalt) is an asset management tool for Roblox that handles uploading, syncing, and managing game assets (images, audio, meshes, etc.) across different environments. It automates the tedious process of manually uploading assets to Roblox and keeps them organized.

## What are Assets in this Template?

**Assets** refer to external files (images, sounds, 3D models) that your Roblox game uses. The template's asset system:
- Automatically uploads assets to Roblox using Asphalt
- Generates asset IDs for use in scripts  
- Syncs assets between development environments
- Manages asset locks per environment (dev/prod/feature)

## Why Asset Management is Useful

### 🚀 **Automated Uploads**
- No more manual asset uploading through Roblox Studio
- Batch upload hundreds of assets at once
- Automatic retry on failed uploads

### 🔄 **Environment Isolation**
- Different asset IDs for dev/prod environments
- Prevents production assets from being overwritten during development
- Safe testing with separate asset pools

### 🎯 **Developer Experience**
- Reference assets by filename instead of cryptic IDs
- Auto-generated asset modules for easy scripting
- Version control for asset metadata

## How the Asset System Works

### **Asset Storage Structure**
```
assets/
├── images/
│   ├── ui/
│   │   ├── button.png
│   │   └── logo.png
│   └── characters/
│       └── player_avatar.png
├── audio/
│   ├── music/
│   └── sfx/
└── models/
    └── weapons/
```

### **Asset Lock Files**
**Assets lock (`asphalt.lock.toml`)** — it is a file which stores relationship between file and asset id. We need one lock file per group, because asset id is different between groups

### **Generated Asset Module**
Asphalt generates a Lua module at `assets.luau` that contains asset IDs for use in your scripts.

## How to Use Assets & Asphalt

### 1. **Quick Asset Sync**
```bash
# Sync assets only
lunar sync-assets
```

This command does:
- Checks if a tag is set
- Runs `asphalt sync` to upload/update assets
- Formats the generated assets file with StyLua
- Compiles the assets module

### 2. **Environment-Specific Asset Management**
```bash
# Switch to development environment
lunar tag dev
lunar sync-assets  # Uses dev asset locks

# Switch to production environment  
lunar tag prod
lunar sync-assets  # Uses prod asset locks

# Switch to feature environment
lunar tag feature_combar
lunar sync-assets  # Uses feature assets locks (assets are being uploaded to Scripting group)
```

### 3. **Using Assets in Scripts**
```lua
-- In your Roblox scripts
local assets = require("@Assets")

-- Use assets by their generated structure
local buttonImage = assets.images.ui.button
local explosionSound = assets.audio.sfx.explosion

-- Apply to GUI elements
ImageLabel.Image = buttonImage
SoundEffect.SoundId = explosionSound
```