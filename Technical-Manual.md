This wiki contains technical information about PlumbBuddy and working with its more advanced features, typically as a developer or mod creator.
If you're looking for general information about PlumbBuddy as a player or mod creator, please refer to [the text guides available on the main website](https://plumbbuddy.app/text-guides).

# Runtime Mod Integration
Runtime Mod Integration first became available in PlumbBuddy 1.5.
When switched on by a player, Runtime Mod Integration adds and maintains a special `.package` and `.ts4script` file to the player's Mods folder which, together, allow mods to interoperate with PlumbBuddy.
The ways this can happen are divided into the categories listed below.

## General-Purpose Types
Runtime Mod Integration adds some general-purpose types for use by script mods.

### Event
Objects of this type accept callbacks from script mods which will be executed whenever the event for which they are named occurs.
Thank goodness no one has to inject, am I right?

All objects of type `Event(Generic[T])` have two methods:
* `add_listener`: accepts a single `Callable[[T], None]`, which will be invoked when the event occurs, including whatever associated data there may be (`T`)
* `remove_listener`: accepts a single `Callable[[T], None]`, attempting to remove it from the list of callbacks for the event, returning a `bool` to indicate whether that occurred or not

### Eventual
Although Maxis didn't include `Future`, that doesn't mean we can afford to block, hence: `Eventual(Generic[T])`.
Structured a bit more like a JavaScript promise (and not supporting async/await since the game doesn't know how to handle that), you may instead call the `then` method of an `Eventual(Generic[T])` whenever we hand you one.
It has two parameters:
* `result_callback` (`Callable[[Optional[T]], None]`) - when whatever operation the `Eventual(Generic[T])` represents is complete, this callback will be invoked with the result of the operation
* `fault_callback` (`Callable[[BaseException], None]`, optional) - if and when whatever operation the `Eventual(Generic[T])` represents runs into an irreconcilable problem (the kind which would have resulted in a `raise` in synchronous code), this callback will be invoked with whatever we're throwing at you (sorry)

`Eventual(Generic[T])` also has a number of convenience properties (although you really shouldn't use them as an excuse to poll and *not* provide callbacks):
* `fault` (`Optional[BaseException]`) - if something did go wrong, this is what it was
* `has_result` (`bool`) - gets whether the `result` property has been populated
* `is_complete` (`bool`) - gets whether the `Eventual(Generic[T])` has run its course (one way, *or another*)
* `is_faulted` (`bool`) - gets whether something went wrong
* `result` (`Optional[T]`) - the result if it has been determined at this point; otherwise, `None`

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
    from plumbbuddy_proxy.api import gateway
except ModuleNotFoundError:
    # either PlumbBuddy is not installed, not running, or Runtime Mod Integration has been disabled by the player
    # handling this is the mod's responsibility, unfortunately
    pass
```

Interacting with a bridged UI requires an instance of the `BridgedUi` class, for which there are two methods of the `gateway` object: one to request that a bridged UI be displayed *-and-* one to attempting to look up one that is *already* being displayed.

`gateway.request_bridged_ui` accepts the following parameters:
* `script_mod` (`str`) - the script mod from which to load the bridged UI
  * this can be `None` only when in **UI Bridge Dev Mode** in order to pass a full system path or URL to `ui_root`)
  * `__file__` is sufficient to indicate the script mod from which to load the bridged UI if you intend to load it from the same script mod file in which your Python is currently running, PlumbBuddy will figure that out; 
  * you may *also* provide the hex of a SHA 256 Llama Logic Manifest hash for the script mod file from which to load the bridged UI *if* it is manifested
* `ui_root` (`str`) - the path within the script mod file from which to load the bridged UI
  * this can also be a full system path or URL, but *only* when in **UI Bridge Dev Mode**
* `unique_id` (`UUID`) - the UUID you are assigning to this tab to identify it to other gateway participants
  * if you intend this UI to be contactable by other creators, it's best to hard-code the UUID and invoke its constructor rather than generating a random one
* `requestor_name` (`str`) - the name of party making the request, to be presented to the player
* `request_reason` (`str`) - the reason the party is making the request, to be presented to the player
* `tab_name` (`str`) - the name of the tab for the bridged UI in PlumbBuddy's interface if the request is approved
* `tab_icon_path` (`str`) - (optional) a path to an icon to be displayed on the bridged UI's tab in PlumbBuddy's interface, inside the `.ts4script` file, relative to `ui_root`
```python
from plumbbuddy_proxy.api import gateway
from uuid import uuid4

eventual_bridged_ui = gateway.request_bridged_ui(__file__, 'online-banking-ui', uuid4(), 'SNBank', 'Your Sim used the Online Banking Interation on a computer.', 'Online Banking', 'snb_online_banking_logo.png')
```

`gateway.lookup_bridged_ui` accepts the following parameters:
* `unique_id` (`UUID`) - the UUID for the tab of the bridged UI
```python
from plumbbuddy_proxy.api import gateway
from uuid import UUID

eventual_bridged_ui = gateway.look_up_bridged_ui(UUID('df837abf-54ef-431b-b946-8ab9fc4fbf7b'))
```

Either way you're trying to get a bridged UI instance, you need to provide callbacks to the ``Eventual[BridgedUi]` the gateway handed back:
```python
from plumbbuddy_proxy.api import PlumbBuddyNotConnectedError, ScriptModNotFoundError, IndexNotFoundError, PlayerDeniedRequestError, BridgedUiNotFoundError

def result_callback(bridged_ui):
    # bridged_ui is the actual reference, might want to put that somewhere for safekeeping!
    pass

def fault_callback(fault):
    if isinstance(fault, PlumbBuddyNotConnectedError):
        # whoops, Brittney shutdown PlumbBuddy while the game was running
        pass
    elif isinstance(fault, ScriptModNotFoundError):
        # couldn't find the script mod file you wanted to load that bridged UI from
        pass
    elif isinstance(fault, IndexNotFoundError):
        # couldn't find "index.html" inside the script mod file and at the UI root path you indicated
        pass
    elif isinstance(fault, PlayerDeniedRequestError):
        # Brittney decided to click the cancel button on that confirmation dialog, sorry
        pass
    elif isinstance(fault, BridgedUiNotFoundError):
        # your look-up didn't yield any currently loaded bridged UIs
        pass
    else
        # ???
        pass

eventual_bridged_ui.then(result_callback, fault_callback)
```

Once you have a bridged UI reference, there are three methods available to you:
* `close`: closes the bridged UI in PlumbBuddy
* `focus`: focuses the bridged UI in PlumbBuddy
* `send_data`: accepts a single parameter of `Any` type (must be something which can legally be passed to [json.dumps](https://docs.python.org/3.7/library/json.html#json.dumps)), sending it to the bridged UI
  
Bridged UI references also have two events:
* `announcement` (`Event[Any]`): dispatched whenever the bridged UI makes an announcement to send data to mods or other components
* `destroyed`  (`Event[None]`): dispatched whenever the bridged UI has been unloaded (whether because a mod or component has closed it, or the player has)

Here's an example of an announcement being handled:
```python
def _on_online_banking_ui_announcement(announcement):
    # a JavaScript object like { type: 'account_transfer' } is going to come across as a dict
    if announcement['type'] == 'account_transfer':
        # move that money around
        pass

_bridged_ui.announcement.add_listener(_on_online_banking_ui_announcement)
```

### Use within Bridged UIs
Bridged UIs have their own gateway instances (`window.gateway`) injected by the native web view into their pages as they're loaded.
Because JavaScript already provides `Promise`, the gateway and its types will give you those for asynchronous operations.

However, there is a mirrored `Event` type also injected into your bridged UI since the gateway and its types are not DOM elements and can't use their event scheme.
The methods of events are:
* `addListener`: accepts a single `function` which will be invoked when the event occurs, including whatever associated data there may be
* `removeListener`: accepts a single `function`, attempting to remove it from the list of callbacks for the event, returning a `bool` to indicate whether that occurred or not

The gateway has the following methods, mirroring the ones available to script mods:
* `lookUpBridgedUi`: when awaited, either returns a `BridgedUi` or throws `BridgedUiNotFoundError`
* `requestBridgedUi`: when awaited, either returns a `BridgedUi` or throws `ScriptModNotFoundError`, `IndexNotFoundError`, or `PlayerDeniedRequestError`

`BridgedUi` references within bridged UIs are identical to those within script mods, except that all members use camelCase instead of lower_snake_case.
Bridged UIs can get references to themselves and call their own methods, such as to close themselves.

In addition, the gateway in a bridged UI provides the following methods:
* `announce`: accepts a single parameter of any type (as long as it can legally be passed to [JSON.stringify](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/JSON/stringify)), dispatching the `announcement` event on all references to the bridged UI

Finally, bridged UI gateways provide the following events unique to bridged UIs:
* `dataReceived`: dispatched whenever a mod or another component with a reference to this bridged UI sends data to it