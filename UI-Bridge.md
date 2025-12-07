The UI Bridge allows script mods in The Sims 4 to present interactive user interfaces from within the PlumbBuddy desktop application.
These UIs are defined using standard web technologies (HTML, JavaScript, CSS) and are bundled within `.ts4script` files.
When authorized by the player, PlumbBuddy renders the bridged UI in a native web view running in its own process that cannot access the internet, but can engage in two-way communication with the gateway, similarly to how script mods can.

*The UI Bridge is a part of [Runtime Mod Integration](Runtime-Mod-Integration).*

# Limitations
* The files for a bridged UI must be stored within a script mod file the player has installed.
* The player must grant consent for a bridged UI to be displayed which may be revoked at any time.
* Bridged UIs are blocked from accessing the player's computer or the internet (although they can communicate with mods and other Runtime Mod Integration services).

# Use within Script Mods
Accessing the UI Bridge service is done via the PlumbBuddy API Gateway.
```python
try:
    from plumbbuddy_proxy.api import gateway
except ModuleNotFoundError:
    # either PlumbBuddy is not installed, not running, or Runtime Mod Integration has been disabled by the player
    # handling this is the mod's responsibility, unfortunately
    pass
```

All bridged UI tabs are identified with their own [UUID](https://docs.python.org/3.7/library/uuid.html#uuid.UUID), the module for which has been made available by Maxis in The Sims 4.
Interacting with a bridged UI requires an instance of the `BridgedUi` class, for which there are two methods of the `gateway` object: one to request that a bridged UI be displayed *-and-* one to attempt to look up one that is *already* being displayed.
Both of these methods return an `Eventual[BridgedUI]` (see: [Asynchronous Utilities](Asynchronous-Utilities)).

## `gateway.request_bridged_ui`

### Parameters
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
* `host_name` (`str`) - (optional) the host name for the simulated web server to use when displaying your bridged UI, which matters to common browser services like local storage and IndexedDB (this will be your UI's `unique_id` if ommitted)
* `layers` (`Sequence[dict]`) - (optional) a sequence of dictionaries, each expected to contain `script_mod` and `ui_root` keys with values like the parameters of this function, which will indicate that contents of multiple bridged UIs are to be layered, one on top of another, for purposes of reusing JavaScript logic and assets

### Example
```python
from plumbbuddy_proxy.api import gateway, PlumbBuddyNotConnectedError, ScriptModNotFoundError, IndexNotFoundError, PlayerDeniedRequestError, InvalidHostNameError
from plumbbuddy_proxy.asynchronous import await_for
from uuid import uuid4

@await_for(gateway.request_bridged_ui(__file__, 'online-banking-ui', uuid4(), 'SNBank', 'Your Sim used the Online Banking Interation on a computer.', 'Online Banking', 'snb_online_banking_logo.png'))
def request_bridged_ui_continuation(bridged_ui, fault):
    if bridged_ui:
        # yay, now you can do things with your bridged UI!
        return
    
    if isinstance(fault, PlumbBuddyNotConnectedError):
        # uh oh, the player shut down PlumbBuddy — maybe ask her to start it again?
        return
    
    if isinstance(fault, ScriptModNotFoundError):
        # might want to double check your `script_mod` argument OR make sure you have UI Bridge Dev Mode enabled if you're trying to use it
        return
    
    if isinstance(fault, IndexNotFoundError):
        # PlumbBuddy looked for an "index.html" at the location indicated by combining `script_mod` and `ui_root` and came up with zilch
        return
    
    if isinstance(fault, PlayerDeniedRequestError):
        # what you do here is up to you, but the player told PlumbBuddy not to show your bridged UI
        return
    
    if isinstance(fault, InvalidHostNameError):
        # hey now, follow the rules for DNS host names, pal
        return
    
    # if we get here the request failed for some odd reason, but `fault` should be a big hint
```

## `gateway.look_up_bridged_ui`

### Parameters
* `unique_id` (`UUID`) - the UUID for the tab of the bridged UI

### Example
```python
from plumbbuddy_proxy.api import gateway, PlumbBuddyNotConnectedError, BridgedUiNotFoundError
from plumbbuddy_proxy.asynchronous import await_for
from uuid import UUID

@await_for(gateway.look_up_bridged_ui(UUID('df837abf-54ef-431b-b946-8ab9fc4fbf7b')))
def look_up_bridged_ui_continuation(bridged_ui, fault):
    if bridged_ui:
        # cool, the bridged UI was already loaded — maybe call .focus on it?
        return
    
    if isinstance(fault, BridgedUiNotFoundError):
        # alright, totally normal, the UI's not loaded — maybe the next step is to request it?
        return
    
    if isinstance(fault, PlumbBuddyNotConnectedError):
        # uh oh, the player shut down PlumbBuddy — maybe ask her to start it again?
        return
    
    # if we get here the request failed for some odd reason, but `fault` should be a big hint
```

## Methods
* `close`: closes the bridged UI in PlumbBuddy
* `focus`: focuses the bridged UI in PlumbBuddy
* `send_data`: accepts a single parameter of `Any` type (must be something which can legally be passed to [json.dumps](https://docs.python.org/3.7/library/json.html#json.dumps)), sending it to the bridged UI
  
## Events
* `announcement` (`Event[Any]`): dispatched whenever the bridged UI makes an announcement to send data to mods or other components
* `destroyed`  (`Event[None]`): dispatched whenever the bridged UI has been unloaded (whether because a mod or component has closed it, or the player has)

Here's an example of an announcement being handled:

```python
@listen_for(_bridged_ui.announcement)
def _handle_bridged_ui_announcement(announcement):
    # a JavaScript object like { type: 'account_transfer' } is going to come across as a dict
    if announcement['type'] == 'account_transfer':
        # move that money around
        pass
```

For more details about Events, see [Asynchronous Utilities](Asynchronous-Utilities).

# Use within Bridged UIs
Bridged UIs have their own gateway instances (`window.gateway`) injected by the native web view into their pages as they're loaded.
Because JavaScript already provides `Promise`, the gateway and its types will give you those for asynchronous operations.

However, there is a mirrored `Event` type also injected into your bridged UI since the gateway and its types are not DOM elements and can't use their event scheme.
The methods of events are:
* `addListener`: accepts a single `function` which will be invoked when the event occurs, including whatever associated data there may be
* `removeListener`: accepts a single `function`, attempting to remove it from the list of callbacks for the event, returning a `bool` to indicate whether that occurred or not

The gateway has the following methods, mirroring the ones available to script mods:
* `getRelationalDataStorage`: returns a `RelationalDataStorage` (see: [Relational Data Storage](Relational-Data-Storage))
* `lookUpBridgedUi`: when awaited, either returns a `BridgedUi` or throws `BridgedUiNotFoundError`
* `requestBridgedUi`: when awaited, either returns a `BridgedUi` or throws `ScriptModNotFoundError`, `IndexNotFoundError`, `PlayerDeniedRequestError`, or `InvalidHostNameError`

`BridgedUi` references within bridged UIs are identical to those within script mods, except that all members use camelCase instead of lower_snake_case.
Bridged UIs can get references to themselves and call their own methods, such as to close themselves.

In addition, the gateway in a bridged UI provides the following methods:
* `announce`: accepts a single parameter of any type (as long as it can legally be passed to [JSON.stringify](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/JSON/stringify)), dispatching the `announcement` event on all references to the bridged UI
* `foregroundGame`: causes PlumbBuddy to attempt bring the game to the foreground of the user's desktop, which will work if it, itself, in the foreground
* `getScreenshotDetails`: accepts a single parameter that is the name of a screenshot currently in the player's The Sims 4 Screenshots folder and when awaited, returns an object describing the screenshot, including file system characteristics and metadata encoded into it by the game
* `listScreenshotNames`: when awaited, returns an array of strings each the name of a screenshot currently in the player's The Sims 4 folder's Screenshots folder
* `listScreenshots`: when awaited, returns an array of objects containing the names and details of each screenshot currently in the player's The Sims 4 folder's Screenshots folder; accepts an optional progress callback which, if provided, will be invoked with: (1) the total number of screenshots being listed; (2) the current number of screenshots which have been loaded; (3) the screenshot that was just loaded, if there is one
* `openUrl`: causes PlumbBuddy to launch a URL passed by the bridged UI in the player's chosen web browser
* `uuid4`: generates a random UUID
  
*Note: Unfortunately, the built-in `crypto.randomUUID()` is not consistently available in all native web views PlumbBuddy may display on all platforms. However, `gateway.uuid4()` will *always* work.*

Finally, bridged UI gateways provide the following events unique to bridged UIs:
* `dataReceived`: dispatched whenever a mod or another component with a reference to this bridged UI sends data to it
* `screenshotsChanged`: dispatched whenever the contents of the Screenshots folder in the player's The Sims 4 folder is altered

***Important**: If **UI Bridge Dev Mode** is enabled, WebView2 Dev Tools in Windows will be accessible via the F12 key and access to the bridged UI tab via Safari Web Inspector will be granted in macOS.*

# Intercepted Requests
There are a number of paths, requests for which PlumbBuddy will intercept and perform a look-up on the bridged UI's behalf.

## Raw Resources
Requests to `/game-environment/resources/${fullTgi}` will produce the `application/octet-stream` data for any mod or game resource that PlumbBuddy has on file, which includes *all* resources in mod packages but only raw DirectDraw Surfaces and STBLs from the game.

## DirectDraw Surfaces
Requests to `/game-environment/direct-draw-surfaces/${fullTgi}` will produce the `image/png` data for any mod or game diffuse surface texture which has been unshuffled, if necessary, and transcoded. Both types from the the DBPF index *or* which would be legal in XML tuning are acceptable, therefore feel free to specify either:
* `00b2d882` (DST Image), or;
* `2f7d0004` (PNG Image), or;
* `2f7d0006` (PNG Image).

## Screenshots
Requests to `/game-environment/screenshots/${fileName}` will produce the `image/png` data for the screenshot at that location in the player's `Screenshots` folder.