# 🔧 OcuFix
A BSIPA compatible mod that can automatically disable ASW (Asynchronous Spacewarp) and set game / Oculus service priority when you launch the game.

![screenshot](screenshot.png)

## Installation
Make sure that you have core mods installed with [BSManager](https://github.com/Zagrios/bs-manager) (BSIPA, BSML). Go to the [releases page](https://github.com/SamuelTulach/OcuFix/releases) and download the latest build (or build compatible with your Beat Saber version). Extract the zip file by dragging it onto the BSManager window with the "Mods" tab open. 

## Usage
There is not much configuration that you have to do. If you have the debug tool in its default install location, you can just install the mod and stop caring about it. Otherwise, please change the Oculus Debug Tool CLI path in the plugin configuration (OcuFix.json in UserData). Make sure that it's a full path and that it properly escapes characters (Environment variables work now). Below you can see an example default config:

    {
        "DisableASW": true,
        "SetPriority": true,
        "Restore": true,
        "GamePriority": true,
        "DebugToolPath": "%OculusBase%\\Support\\oculus-diagnostics\\OculusDebugToolCLI.exe",
        "EnableChecks": false
    }

## Issues/constributing
If you find any issue or you have a suggestion, you can use GitHub issues. If you want to contribute, this repo is accepting pull requests.
