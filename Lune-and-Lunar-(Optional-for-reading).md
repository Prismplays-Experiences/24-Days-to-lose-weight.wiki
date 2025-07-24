## What is Lune/Lunar?
[Lune](https://github.com/lune-org/lune) is a standalone Luau runtime that executes scripts outside of Roblox Studio. [Lunar](https://github.com/Corecii/Lunar) is a CLI tool that manages and runs Lune scripts with descriptions and argument parsing. Together, they provide a complete automation system for Roblox development workflows

## What Lune can do?
1. Read/write files
2. Serde. Serialize and deserialize `json`/`toml`/`yaml` files. In pair with reading/writing files this can be used to edit, for example, Mantle/Asphalt/Rojo config files
3. Read/Write instances from/into Roblox place file. I use this for saving/loading all instances from/into place file
4. Serve localhost and send requests to sites. This is just cool, however I didn't use it in this template
5. And so on

## Difference between Lunar and Lune
- Lune — code
- Lunar — runs Lune code

However Lune adds commands to run commands, but Lunar is just better