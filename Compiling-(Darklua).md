## What is this?
- [Darklua](https://darklua.com/) — tool, which is used for compiling code in order to simplify it, make it run a bit faster and, the most important, transform string requires to path requires. This tool compiles code by rules that was given in `.darklua.json` file
- [Transforming string to path requires](https://darklua.com/docs/rules/convert_require/) — this is when, for example, `require("@Packages/Knit")` transforms into `require(game.ReplicatedStorage.Packages.Knit)`

## How I can add my rules/require paths?
You can see example in `.darklua.json` file

Take attention, this file can be hid in `.vscode/settings.json`. If so, you can enable showing it in this file

## How to compile code?
In this template, there is a specific command for this called `lunar compile -o`, which compiles code into `out/src` directory. If you'll type only `lunar compile`, this will watch for the changes and then will compile changes into `out/src` directory + runs Rojo sync (`rojo serve`) so you can connect to Rojo (In order to stop watching for changes and stop Rojo sync, you can use `Ctrl + C` in terminal in VScode)

However there is also Darklua's compile command, about which you can read [here](https://darklua.com/docs/getting-started/) 

Take attention, that in both situations you need to have `sourcemap.json` in your repo (hid in `.vscode/settings.json`). Sourcemap is the file which describes to some tooling which shapes relationships between roblox instances and file structure in your repo. In order to generate it, you can use `lunar sourcemap` or `rojo sourcemap <PATH_TO_ROJO_PROJECT_FILE> -o sourcemap.json`

## Known issues and how to fix them
### 1. String path doesn't converts to normal one
This is because Darklua don't know relationship between your string and roblox instance. In order to fix this, try to run again `lunar sourcemap`
### 2. String require causes a red line warning (error) in src
This is related to Luau LSP. Maybe you don't have this extension. Read more about this in Extensions page