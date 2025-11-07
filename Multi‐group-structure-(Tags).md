## What are Tags?

### Quick Answer
- **Tag** = group
- `dev` = development group
- `prod` = production group

### More In-Depth Answer

**Tags** in this template are environment identifiers that manage different deployment environments for your Roblox game. They act as a configuration switch that determines which settings, API keys, and deployment targets to use (deployment target = experience, which means that tag determines to which experience load all files)

## Supported Tag Types

- **`dev`** - Development environment
- **`prod`** - Production environment  
- **`feature_*`** - Feature branch environments (e.g., `feature_newUI`, `feature_combat`)

## Why Tags are Useful

### 🔄 **Environment Separation**
- Keeps development and production completely isolated
- Prevents accidental deployments to the wrong environment
- Allows safe testing without affecting live players

### 🚀 **Feature Development**
- Create isolated environments for new features
- Test changes without disrupting main development
- Easy switching between different feature branches

### ⚙️ **Automatic Configuration**
- Automatically selects the correct Mantle configuration file
- Switches between different Roblox groups and API keys
- Manages asset locks and deployment targets

## How Tags Work

### **Configuration Files**
Each tag corresponds to a specific Mantle configuration:

- `dev` → dev-mantle.yml (Group: 35834292)
- `prod` → prod-mantle.yml (Group: 35058813)  
- `feature_*` → feature-mantle.yml (dynamically generated)

### **Tag Storage**
Tags are stored in TagStore.txt and persist between sessions.

## How to Use Tags

### 1. **Setting a Tag**
```bash
# Set development environment
lunar tag dev

# Set production environment  
lunar tag prod

# Set feature environment
lunar tag feature_newUI
```

### 2. **Getting Current Tag**
```bash
# Check current tag
lunar tag --get
# or
lunar tag -g
```

### 3. **Using Tags with Commands**
```bash
# Some commands can use saved tag in TagStore
lunar create
lunar deploy

# Or you can just specify tag. In this scenario, these commands will use provided tag instead of saved one
lunar create --tag prod
lunar deploy --tag feature_combat
```

## What Happens When You Set a Tag

### **Environment Configuration**
1. **API Keys**: Sets `MANTLE_OPEN_CLOUD_API_KEY` and `ASPHALT_API_KEY`
2. **Group Selection**: Switches between different Roblox groups
3. **Asset Management**: Saves/loads asset locks for the environment
4. **Mantle Config**: Selects appropriate `.yml` configuration file

### Configuration Generation
If the tag will be feature_, the system will automatically generate feature-mantle.yml with appropriate settings based on the feature name

## Example Workflow

### **Feature Development**
```bash
# Start working on new feature
lunar tag feature_inventory

# Build and deploy to feature environment
lunar create
```