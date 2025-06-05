This wiki contains technical information about PlumbBuddy and working with its more advanced features, typically as a developer or mod creator.
If you're looking for general information about PlumbBuddy as a player or mod creator, please refer to [the text guides available on the main website](https://plumbbuddy.app/text-guides).

# Runtime Mod Integration
Runtime Mod Integration first became available in PlumbBuddy 1.5.
When switched on by a player, Runtime Mod Integration adds and maintains a special `.package` and `.ts4script` file to the player's Mods folder which, together, allow mods to interoperate with PlumbBuddy.
The ways this can happen are divided into the categories listed below.

## Global Manifest
The global manifest is a snippet PlumbBuddy makes available to mods primarily outlining the manifest mods which are installed.
It is altered whenever the player installs, updates, or removes a mod while the game is not running.
The full description of the contents of the snippet are available in [the Llama Logic Packages library documentation](https://llama-logic.github.io/LlamaLogic/packages/LlamaLogic.Packages.Models.GlobalManifest.GlobalModsManifestModel.html).

## Relational Data Storage
*Note: Not yet implemented.*

## UI Bridge
UI Bridge allows script mods to display custom web-based interfaces within PlumbBuddy itself which have a connection to the running game.

### Limitations
* The files for a bridged UI must be stored within a script mod file the player has installed.
* The player must grant consent for a bridged UI to be displayed which may be revoked at any time.
* Bridged UIs are blocked from accessing the player's computer or the internet (although they can communicate with mods and other Runtime Mod Integration services).

### Use within Script Mods
Accessing the UI Bridge service is done via the PlumbBuddy API Gateway.
```python
try:
    from plumbbuddy_proxy.api import gateway, BridgedUi
except ModuleNotFoundError:
    # either PlumbBuddy is not installed, not running, or Runtime Mod Integration has been disabled by the player
    # handling this is the mod's responsibility, unfortunately
    pass
```

#### Launching a Bridged UI
