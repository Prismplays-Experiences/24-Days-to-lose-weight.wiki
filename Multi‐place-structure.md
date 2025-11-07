## 🧠 Short Explanation
This is system which I added to make possible to work with multi-place experience. This makes possible to set active place (Lobby or MainGame). This is used by some commands like `lunar save`

## Get Active Place
`lunar place -g` OR `lunar place --get`

## Set Active Place
`lunar place <Lobby | MainGame>`

## Place Argument
- Some commands use active place saved variable, but you can specify which place you want to use in this specific command run
- `... --place <Lobby | MainGame | ALL-PLACES>` arguments will specify which place(s) you want to use
- For example, `lunar save --place ALL-PLACES` will save instances from all places. This is just like shorthand for `lunar save --place MainGame` and `lunar save --place Lobby`