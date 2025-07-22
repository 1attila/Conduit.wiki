# How to install & setup Conduit

## Download
Conduit is avaiable via pip.

To install or update it, simply run or `python3 -m pip install --upgrade -i https://test.pypi.org/simple/ mconduit`

## Setup
Conduit needs a minecraft server that has been setup already.
You also need to setup Rcon port and password in each `server.properties` file.

Config is able to build it's own configs once you have prepped the servers without doing anything!
For the automatic setup go to the `Automatic setup` section of this page.

If you want to setup it yourself anyway, you can still do that by compiling manually the `config.json` file.

This is the description of Conduit server fields:
- `name`: the name of the server
- `names`: other names you can use in commands as aliases
- `path`: complete path of the folder that contains the `.jar`
- `start_command`: the command used to start the minecraft server. can be empty ("start_command": "")
- `high_permissions`: if set to True you will be able to modify server.properties directly from the CLI. False by default
- `rcon_config`: needed to run Rcon. This is it's structure:
```json
{
    "address": "127.0.0.1",
    "port": 25575,
    "password": "supersecret"
}
```
  

## Run
To run Conduit simply run `python -m conduit` in the cmd.

## Automatic setup
If you want to setup Conduit automatically you simply need to run the program and it will fetch all the data for you.

If there is no server in `config.json`, Conduit will ask to find them into your machine, type y and press enter to proceed.

For every possible server it finds Conduit will ask for it's name (useful for accessing it's attributes via cli e.g. `<server-name>.get-online-players`).

Write the server name and press enter. If you don't want that server to be considered, just press enter.

After all the server has been setup Conduit will save them and start polling for events.

Make sure to check the config.json file to assert everything has been setup correctly and to personalize it even more!

## Permissions
Permissions are needed to run external plugins, but also some Conduit commands requires them.

You can still use some of those commands from the CLI, but it's not practical at all so it's best if you set them soon.

All you need to do is answer with "y" to the question that asks you to set the permissions now.

You don't really need to set all the permissions now, a permission equal or above `Helper` is enough!

For each permission you want to set, all you have to do is type the name of teams you want to give that permission. (e.g. assign to all the players of the team "Mod" the "Helper" permissions).

Keep in mind that the teams can be created after you have set the permission!

After the permission have been set, Conduit will asks you if it shoulds generate the teams in-game for you.

Congratulations! Now everything should be setup. If you get any error, please check the `Help` section of this page.

## What do to next
Now that you have installed Conduit you can do many stuffs like:

- Inspect lots of Conduit classes and server properties directly from the Cli (try with `?` or `help`)
- Get some help by typing `!! help` in-game
- Download some external plugin and load it in-game
- Code your own plugins with the Conduis APIs

## Help
If something goes wrong, just DM me via discord (attila8829) and i'll try to help you as soon as i can.