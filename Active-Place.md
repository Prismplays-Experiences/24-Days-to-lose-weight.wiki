## 🧠 Short Explanation
- **Active Place** — string variable, which is just place name (MainGame | Lobby) and saved by PrismTemplate
- Some commands use this variable, like `lunar load`

## Get Active Place
`lunar place -g` OR `lunar place --get`

## Set Active Place
`lunar place <Lobby | MainGame>`

## Place Argument
- Some commands use active place saved variable, but you can specify which place you want to use in this specific command run
- `lunar <COMMAND> --place <Lobby | MainGame | ALL-PLACES>` arguments will specify which place(s) you want to use
- For example, `lunar save --place ALL-PLACES` will save instances from all places. This is just like shorthand for `lunar save --place MainGame` and `lunar save --place Lobby`