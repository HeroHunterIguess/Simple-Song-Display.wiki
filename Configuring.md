# Configuring The Server & Client

The server and client each have their own [TOML](https://toml.io/en/) config file. These files are stored in `~/.config/simple_song_display/`. Inside of that directory there is `client.toml` and `server.toml`. 

These config files are initialized with a default config when the program runs for the first time. If you remove any values from these configs then it will use the default value. 

The syntax must follow the rules of toml, and if you don't then it will probably cause the program to crash or otherwise break. You can read about the syntax toml [here](https://toml.io/en/v1.1.0). Simple Song Display uses Python's tomllib to parse it.

## client.toml

The client configuration file includes many values, mostly changing its appearance. All the values should just be self explanatory, and any that are not have comments within the config file for them. You can change whatever you want in here, however you might end up with the program looking really messed up... Worst case scenario you can just delete the file and the program will generate a new default one. 

## server.toml

This file exists basically just for configuring the logging/output options. The other values are not recommended to be changed, but you can if you really want too I guess... I'm not stopping you! 

If you mess anything up and forget the defaults you can always either just remove the line (which will then assume the default), or just like the client you can delete the file and the program will regenerate it next time it runs.

