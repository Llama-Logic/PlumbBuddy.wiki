Runtime Mod Integration first became available in PlumbBuddy 1.5.
When switched on by the player in Settings, Runtime Mod Integration adds and maintains a special `.package` and `.ts4script` file to the player's Mods folder which, together, allow mods to interoperate with PlumbBuddy.
The features this enables in turn are listed below.

# Asynchronous Utilities
[Asyncronous Utilities](Asynchronous-Utilities) allow script mods to perform long-running or complex operations without blocking the simulation thread in The Sims 4 and to subscibe to be notified of various events occurring if/when they do.

# Global Manifest
The global manifest is a snippet PlumbBuddy makes available to mods primarily outlining the manifest mods which are installed.
It is altered whenever the player installs, updates, or removes a mod while the game is not running.
The full description of the contents of the snippet are available in [the Llama Logic Packages library documentation](https://llama-logic.github.io/LlamaLogic/packages/LlamaLogic.Packages.Models.GlobalManifest.GlobalModsManifestModel.html).

# Mod Localization Look Up
[Mod Localization Look Up](Mod-Localization-Look-Up) allows both script mods and [bridged UIs](UI-Bridge) to look up *effective* string table resource entries by LOCKEY and locale.
This system is load order and platform / file system aware, and will produce only entries that were not overriden.
It *is not* able to retrieve localization from game resources such as the base game, packs, or kits.

# Relational Data Storage
[Relational Data Storage](Relational-Data-Storage) provides script mods (and [bridged UIs](UI-Bridge)) with robust, persistent access to native relational databases, enabling them to store, query, and manage structured data using standard SQL.
This system is designed for mods that require more complex data handling than what is feasible with in-memory structures or ad hoc file persistence, without burdening creators with file management, save file manipulation, and most importantly slowing down the simulation.

# UI Bridge
The [UI Bridge](UI-Bridge) allows script mods in The Sims 4 to present interactive user interfaces from within the PlumbBuddy desktop application.
These UIs are defined using standard web technologies (HTML, JavaScript, CSS) and are bundled within `.ts4script` files.
When authorized by the player, PlumbBuddy renders the bridged UI in a native web view running in its own process that cannot access the internet, but can engage in two-way communication with the gateway, similarly to how script mods can.
