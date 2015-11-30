# How to use Config
The Config class in the package `spacegame.util` provides functionality for loading configuration data from a file, saving configuration data, and provides many methods for accessing and modifying the configuration data. This tutorial explains how to use the Config class and the config files it creates to make your part of the project configurable by users and developers for convenience. This allows a quick change in a plaintext config file instead of completely recompiling the project to update variables like the protocol port, server IP address, etcetera.

##Config file structure
Configuration files have the file extension `*.config` and are stored as plaintext. You can edit them in notepad, in eclipse, or any other text editor of your choice. They always start with a heading (first line of the file) such as `Config 0.3`. This tells what version the config file is. Newer versions of config may not be compatible with older versions. The version is stored in the public static final variable `Config.VERSION`. Config 0.1 was the first version and separated variable names and values by using a colon ':', Config 0.2 changed the deliminator to an equals sign '=', and Config 0.3 added comments by ignoring lines starting with a '#'. If the version of the file and the class don't match up it will generate a ConfigParseException. Variables are set by including the name, then an equals sign, and then the value for the variable. The config parser is sensitive to incorrect syntax and will throw a ConfigParseException when it encounters a line it cannot parse. Here is an example of a config file, client.config used in the GameClient project and by the DebuggerClient class specifically:

    Config 0.3
    address=10.11.1.110
    port=8080
    name=Caleb

Following this syntax you should be able to make your own config file.
##Loading and Saving config

