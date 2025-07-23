## What is this?
This is system which I added to make possible to work with multi-place experience. This makes possible to set active place (Lobby or MainGame). This is required in order to make that lune will load/save instances in correct `objects` folder, in order to make that `lunar serve` will know which `.project.json` file run and so on

## How to see which place I'm editing?
I will implement soon CLI command for this, currently you can just look into `lune/config.toml` and there will be `current_place` line

## How to switch active place?
In order to switch between places you need to write `lunar switch <Lobby | MainGame>`