Welcome to BrackeysBot v4!

v4 is a from-scratch rewrite of BrackeysBot which aims to introduce feature parity [with v3](https://github.com/yiliansource/brackeys-bot). This page should help you get started with running the bot in your own server.

## About
This repository contains the core application code - but running it alone will offer no usable functionality. BrackeysBot v4 functions as a single application which loads plugins dynamically, and is essentially implemented as plugin loader.

## Plugins
Currently, there are two plugins available for consumption: [Core](https://github.com/oliverbooth/BrackeysBot.Core) and [Hammer](https://github.com/oliverbooth/Hammer)

The Core plugin contains a common shared API as well as support for plugin management, whereas Hammer adds the current iteration of moderation tools.

### Building plugins
At this time, plugins rely on NuGet dependencies which are uploaded to [my GitHub NuGet feed](https://github.com/oliverbooth?tab=packages). **This means that simply cloning and building a plugin will result in an error**, as it's currently necessary to specify a token to access GitHub NuGet feeds.

The steps to counter this:
1. Clone and build [this repository](https://github.com/oliverbooth/BrackeysBot)
2. Clone [the Core plugin repository](https://github.com/oliverbooth/BrackeysBot.Core)
3. Take the build artifact `BrackeysBot.API.dll` and add it as a manual reference to BrackeysBot.Core - removing the existing `PackageReference` from the csproj
4. Build the Core plugin
5. Clone [the Hammer plugin repository](https://github.com/oliverbooth/Hammer)
6. Take the build artifacts `BrackeysBot.API.dll` and `BrackeysBot.Core.API.dll` and add them as manual references to Hammer - removing the existing `PackReference`s from the csproj
7. Build the Hammer plugin
8. Take the build artifacts `BrackeysBot.Core.API.dll` and `Hammer.API.dll`, and place them into the `libraries` directory relative to the bot's startup directory
9. Take the build artifacts `BrackeysBot.Core.dll` and `Hammer.dll`, and place them into the `plugins` directory relative to the bot's startup directory

These steps will be simplified in future when the CI/CD generates pre-built artifacts on release.

## Running BrackeysBot
With the API assemblies in `libraries` and the plugin assemblies in `plugins`, simply start BrackeysBot. Data directories will be created for each loaded plugin - which will contain an initial `config.json`. Here you can specify the Discord token for each plugin's client instance. An example `config.json` for a given plugin should be:
```json
{
    "discord": {
        "token": "<TOKEN_HERE>",
        "prefix": "[]"
    }
}
```

Save these configs, and restart BrackeysBot.