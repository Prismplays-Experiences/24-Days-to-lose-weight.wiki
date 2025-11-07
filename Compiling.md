## Compiling Workflow
- We're using Darklua to compile code

## Explanation of Darklua
- [Darklua](https://darklua.com/) — tool, which is used for compiling code in order to simplify it, make it run a bit faster and, the most important, transform string requires to path requires. This tool compiles code by rules that was given in `.darklua.json` file
- [Transforming string to path requires](https://darklua.com/docs/rules/convert_require/) — this is when, for example, `require("@Packages/Knit")` transforms into `require(game.ReplicatedStorage.Packages.Knit)`

## Add new rules/require aliases
You can see example in `.darklua.json` file

Take attention, this file can be hid in `.vscode/settings.json`. If so, you can enable showing it in this file

## Compile Commands

### 1️⃣ Compile Once
Compiles code once

`lunar compile -o` or `lunar compile --one-time`

### 🔁 `Live Compile (don't compiles code at the start, compiles only changes)
Live compiling changes + starts Rojo server

`lunar compile -l` or `lunar compile --live`

### 🔂 Compile Once and then Live Compile
Compiles code once + live compiling changes + starts Rojo server

`lunar compile`

However there is also Darklua's compile command, about which you can read [here](https://darklua.com/docs/getting-started/) 

## Known issues and how to fix them
### 1. String require causes a red line warning (error) in src
This is related to Luau LSP. Maybe you don't have this extension. Read more about this in Extensions page