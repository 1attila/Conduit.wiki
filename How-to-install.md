# How to install & setup Conduit

## Download
Conduit is avaiable via pip.

To install it, simply run `pip install conduit` or `pip install -i https://test.pypi.org/simple/ conduit`

## Setup
Conduit needs a minecraft server that has been setup already.
You also need to setup Rcon port and password in each `server.properties` file.

Config is able to build it's own configs once you have prepped the servers without doing anything!

If you want to setup it yourself anyway, you can still do that by compiling manually the `config.json` file.

## Run
To run Conduit simply run `python -m conduit` in the cmd.

## Automatic setup
If you want to setup Conduit automatically you simply need to run the program and it will fetch all the data for you.

If there is no server in `config.json`, Conduit will ask to find them into your machine, type y and press enter to proceed.

For every possible server it finds Conduit will ask for it's name (useful for accessing it's attributes via cli e.g. `<server-name>.get-online-players`).

Write the server name and press enter. If you don't want that server to be considered, just press enter.

After all the server has been setup Conduit will save them and start polling for events.

Make sure to check the config.json file to assert everything has been setup correctly and to personalize it even more!
 
## First test
To assert everything is working you can try to join the server and send some messages and check if they are also printed in the Conduit console.
You can also replace the `main.py` file with on of the examples and see if everything works as intended.

## What do to next
Rigth now Conduit doesnt support plugins yet like MCDReforged, so you need to program your own commands on your own or use an example.

## Help
If something goes wrong, just DM me via discord (attila8829) and i'll try to help you as soon as i can.


 