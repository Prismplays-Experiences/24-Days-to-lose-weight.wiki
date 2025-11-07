## Linting Tools
- We use Selene to lint code

## What is Selene?
[Selene](https://github.com/Kampfkarren/selene) — Static analysis tool (linter) specifically designed for Lua and Luau code. It analyzes your code without running it to detect potential issues, enforce coding standards, and catch common programming mistakes

## Why is Selene Useful for Roblox Development?
### 🔍 Code Quality Assurance
Catches common programming errors before runtime
Identifies unused variables, unreachable code, and potential bugs
Enforces consistent coding practices across your project
### 🎯 Roblox-Specific Support
Understands Roblox's API and services
Recognizes Luau-specific syntax and features
Helps prevent common Roblox scripting mistakes
### ⚡ Early Bug Detection
Finds issues during development rather than in-game testing
Reduces debugging time and improves code reliability
Integrates with your development workflow

## Known issues
### Selene not working
There is multiple possible reasons:
1. Selene is not installed. Run `aftman install` to fix this
2. Selene is not installed in VScode. Install it [here](https://marketplace.visualstudio.com/items?itemName=Kampfkarren.selene-vscode)
3. Roblox library broke. I'm not that pro to describe what standard libary in Selene is, I think, this is file which contains rules or something like this. Anyways, to fix this, run `selene generate-roblox-std`