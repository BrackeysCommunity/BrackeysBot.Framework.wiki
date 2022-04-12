Welcome to BrackeysBot v4!

v4 is a from-scratch rewrite of BrackeysBot which aims to introduce feature parity [with v3](https://github.com/yiliansource/brackeys-bot). This page should help you get started with running the bot in your own server.

## About
This repository contains the core application code - but running it alone will offer no usable functionality. BrackeysBot v4 functions as a single application which loads plugins dynamically, and is essentially implemented as plugin loader.

## Building BrackeysBot
Simply clone this repository, and run
```sh
$ dotnet build -c Release
```
You may also build under Debug configuration, but this will result in debug messages being logged into the console - which can get very verbose.

## Building plugins
Clone the necessary repositories for the plugins you wish to have installed into BrackeysBot.
At this time, the following plugins are open source and available for public consumption:
* [BrackeysBot.Core](https://github.com/BrackeysBot/BrackeysBot.Core)
* [Hammer](https://github.com/BrackeysBot/Hammer)
* [Pencil](https://github.com/BrackeysBot/Pencil)

Some of these plugins (namely Core and Hammer) produce two build artifacts each. One is the primary plugin library (named `BrackeysBot.Core.dll` and `Hammer.dll` respectively). These artifacts should be placed into the `plugins` directory relative to the application's directory.

The others are API libraries (named `BrackeysBot.Core.API.dll` and `Hammer.API.dll` respectively), these artifactrs should be placed into the `libraries/managed` directory relative to the application's directory. **These files are not plugins, they are reference libraries so that other plugins can interface with them.**

Your folder structure should look like this:
```
│   BrackeysBot.exe
├───libraries
│   └───managed
│           BrackeysBot.Core.API.dll
│           Hammer.API.dll
├───plugins
│   │   BrackeysBot.Core.dll
│   │   Hammer.dll
│   │   Hawkeye.dll
│   │   Pencil.dll
```

## Third-party dependencies
Some plugins may require access to third-party libraries that are not referenced by BrackeysBot. These libraries should also be included into the `libraries/managed` directory. For example, Hammer makes use of [SmartFormat](https://github.com/axuno/SmartFormat) and [Humanizer](https://github.com/Humanizr/Humanizer); the libraries `SmartFormat.dll`, `SmartFormat.ZString.dll`, and `Humanizer.dll` must also be placed here!

## Running BrackeysBot
With the API assemblies in `libraries/managed` and the plugin assemblies in `plugins`, simply start BrackeysBot. Data directories will be created for each loaded plugin - which will contain an initial `config.json`. Here you can specify the Discord token for each plugin's client instance. An example `config.json` for a given plugin should be:
```json
{
    "discord": {
        "token": "<TOKEN_HERE>",
        "prefix": "[]"
    }
}
```

Save these configs, and restart BrackeysBot.