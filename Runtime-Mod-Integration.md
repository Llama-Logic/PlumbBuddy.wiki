Runtime Mod Integration first became available in PlumbBuddy 1.5.
When switched on by the player in Settings, Runtime Mod Integration adds and maintains a special `.package` and `.ts4script` file to the player's Mods folder which, together, allow mods to interoperate with PlumbBuddy.
The features this enables in turn are listed below.

# Asynchronous Utilities
[Asyncronous Utilities](Asynchronous-Utilities) allow script mods to perform long-running or complex operations without blocking the simulation thread in The Sims 4.

# Global Manifest
The global manifest is a snippet PlumbBuddy makes available to mods primarily outlining the manifest mods which are installed.
It is altered whenever the player installs, updates, or removes a mod while the game is not running.
The full description of the contents of the snippet are available in [the Llama Logic Packages library documentation](https://llama-logic.github.io/LlamaLogic/packages/LlamaLogic.Packages.Models.GlobalManifest.GlobalModsManifestModel.html).

# Relational Data Storage
[Relational Data Storage](Relational-Data-Storage) allows script mods and [bridged UIs](UI-Bridge) to access a full relational database engine running in native code.

# UI Bridge
[UI Bridge](UI-Bridge) allows script mods to display custom web-based interfaces within PlumbBuddy itself which have a connection to the running game.
