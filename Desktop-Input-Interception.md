Desktop Input Interception (DII) provides script mods with the ability to monitor keystrokes made by the player when The Sims 4 is the foreground app.

*DII is a part of [Runtime Mod Integration](Runtime-Mod-Integration).*

# Reminder about Using the Gateway from Script Mods
_**Important**: Don't forget that players may not have PlumbBuddy 1.7.30 or later installed or running!_

```python
try:
    from plumbbuddy_proxy.api import gateway
    start_intercepting_keys = getattr(gateway, 'start_intercepting_keys', None)
    if callable(start_intercepting_keys):
        if gateway.is_connected:
            pass # the player has PlumbBuddy 1.7.30 or later installed, RMI is enabled, and PlumbBuddy is running
        else:
            pass # the player has PlumbBuddy 1.7.30 or later installed, RMI is enabled, but PlumbBuddy is NOT running
    else:
        pass # the player has a version of PlumbBuddy prior to 1.7.30 and they will need to update it for it to support DII
except ModuleNotFoundError:
    pass # the player either does not have PlumbBuddy or has disabled RMI in PlumbBuddy's Settings
```

# Constraints
## Desktop Input Interception is off by default
For DII to work, players must opt-in:
1. open PlumbBuddy
2. click the menu in the top left
3. click **Settings**
4. switch **Allow mods to monitor keystrokes** on
5. click **OK**

Players can enable *or disable* DII while the game is running.

## macOS has additional safeguards
Once PlumbBuddy attempts to intercept key events on a Mac, macOS will prompt the player to grant the System Events (for monitoring the foreground app) and Accessibility (for monitoring the keyboard) permissions to PlumbBuddy in System Settings.

## Mods are limited to nine concurrent keys at most
Multiple mods can be intercepting the same key, but only nine unique keys can be being intercepted concurrently.

# Desktop Input Interception Gateway members
## Properties
| Property | Type | Description
|-|-|-
| `intercepting_keys` | `Sequence[str]` | Gets the keys that are currently being intercepted by PlumbBuddy (note: the keys have been passed to [`casefold`](https://docs.python.org/3.7/library/stdtypes.html?highlight=casefold#str.casefold))

## Methods
The `Eventual` type is a part of [Asynchronous Utilities](Asynchronous-Utilities).
| Method | Return Type | Description
|-|-|-
| `start_intercepting_keys` | `Eventual[Dict[str, int]]` | Submits a request to start keystroke monitoring with the specified `keys` (a sequence of strings), returning a dictionary of integers (return codes) keyed by strings (one result for each key requested; a table of integers and their meanings is in the Reference section below)
| `stop_intercepting_keys` | `Eventual[Dict[str, int]]` | Submits a request to stop keystroke monitoring with the specified `keys` (a sequence of strings), returning a dictionary of integers (return codes) keyed by strings (one result for each key requested; a table of integers and their meanings is in the Reference section below)

## Events
The `Event` type is a part of [Asynchronous Utilities](Asynchronous-Utilities).
| Event | Parameter Type | Description
|-|-|-
| `intercepting_keys_changed` | `Sequence[str]` | The event which is dispatched when the set of keys currently being intercepted has changed
| `key_down_intercepted` | `str` | The event which is dispatched when the intercepted key is pressed by the player while The Sims 4 is in the foreground
| `key_up_intercepted` | `str` | The event which is dispatched when the intercepted key is released by the player while The Sims 4 is in the foreground

# Technical Notes & Reference
## It is wise to ignore case when comparing keys
PlumbBuddy will accept keys in any case, but it may also report keys to mods in a variety of cases.
To avoid being caught out by case inequality, we suggest that you use [`casefold`](https://docs.python.org/3.7/library/stdtypes.html?highlight=casefold#str.casefold) when comparing keys, for example:
```python
@listen_for(gateway.key_down_intercepted)
def handle_key_down_intercepted(key: str):
    if key and key.casefold() == 'k':
        # the player has press the K key
        pass
```

## Key interception reference counting
Whenever PlumbBuddy accepts a request to start intercepting a key, the reference count for that key is incremented by `1` *and* if that reference count is now `1`, PlumbBuddy will begin to intercept the key.
Subsequent requests to intercept that key will just continue to increment the reference count.
Whenever PlumbBuddy accepts a request to stop intercepting a key, the reference count for that key is decremented by `1` *and* if that reference count is now `0`, PlumbBuddy will stop intercepting the key.

## Key down events from the OS are de-duped in advance by PlumbBuddy
Pressing and holding any key in Windows or macOS will result in repeated keydown events until the key is released.
PlumbBuddy keeps track of the current state of all keys based on these events internally and only dispatches events to mods for changes.

## PlumbBuddy does not capture or trap key events
While mods will be notified about intercepted key state changes, PlumbBuddy does not prevent the game from *also* getting these events.
Keep in mind that the game will continue to react to keystrokes as it normally would, and what could happen if the game mode changes or UI dialogs are shown to players, and consider checking for these circumstances when listening to gateway DII events.

## Key names
The key names are standardized on the US ANSI layout and keys which are typically used by the operating system or the game for flow control are not available. The available keys are:
* Backspace
* Enter
* Space
* PageUp
* PageDown
* End
* Home
* Left
* Up
* Right
* Down
* Insert
* Delete
* Grave
* Minus
* Equals
* LeftBracket
* RightBracket
* Backslash
* Semicolon
* Apostrophe
* Comma
* Period
* ForwardSlash
* Number0
* Number1
* Number2
* Number3
* Number4
* Number5
* Number6
* Number7
* Number8
* Number9
* A
* B
* C
* D
* E
* F
* G
* H
* I
* J
* K
* L
* M
* N
* O
* P
* Q
* R
* S
* T
* U
* V
* W
* X
* Y
* Z
* NumberPad0
* NumberPad1
* NumberPad2
* NumberPad3
* NumberPad4
* NumberPad5
* NumberPad6
* NumberPad7
* NumberPad8
* NumberPad9
* Multiply
* Add
* Subtract
* Decimal
* Divide
* F1
* F2
* F3
* F4
* F5
* F6
* F7
* F8
* F9
* F10
* F11
* F12

## `start_intercepting_keys` return codes
| Code | Meaning
|-|-
| `0` | Succeeded
| `1` | Failed: unknown or disallowed key
| `2` | Failed: DII is disabled in Settings
| `3` | Failed: the maximum number of concurrently intercepted keys has been reached

## `stop_intercepting_keys` return codes
| Code | Meaning
|-|-
| `0` | Succeeded: the key is no longer being intercepted
| `1` | Succeeded: the key is still being monitored by other mods
| `2` | Failed: unknown or disallowed key
| `3` | Failed: the key was not being monitored