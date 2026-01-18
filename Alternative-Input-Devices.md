Alternative Input Devices (AID) provides script mods (and [bridged UIs](UI-Bridge)) with access to standards-compliant gamepads connected to the player's computer, via either USB or Bluetooth.
They can get the current status of any connected gamepads, be notified when any gamepads' input actuators change state, and be notified when the player connects or disconnects a gamepad. Additionally, they can control a gamepad's somatosensory output, if it supports that.

*AID is a part of [Runtime Mod Integration](Runtime-Mod-Integration).*

# Reminder about Using the Gateway from Script Mods
_**Important**: Don't forget that players may not have PlumbBuddy 1.7 or later installed or running!_

```python
try:
    from plumbbuddy_proxy.api import gateway
    get_gamepad = getattr(gateway, 'get_gamepad', None)
    if callable(get_gamepad):
        if gateway.is_connected:
            pass # the player has PlumbBuddy 1.7 or later installed, RMI is enabled, and PlumbBuddy is running
        else:
            pass # the player has PlumbBuddy 1.7 or later installed, RMI is enabled, but PlumbBuddy is NOT running
    else:
        pass # the player has a version of PlumbBuddy prior to 1.7 and they will need to update it for it to support AID
except ModuleNotFoundError:
    pass # the player either does not have PlumbBuddy or has disabled RMI in PlumbBuddy's Settings
```

# Gamepads (`Gamepad`)
Both Windows and macOS support up to four (4) connected gamepads.
The gateway will report how many gamepads are currently connected, allow a reference to any particular gamepad to be retrieved by zero-based index, and raises an event when a gamepad is connected.

## Getting the number of gamepads currently connected
Script mods:
```python
from plumbbuddy_proxy.api import gateway

if gateway.gamepad_count > 0:
    do_something()
```
Bridged UIs:
```javascript
if (gateway.gamepadCount > 0) {
    doSomething();
}
```

## Getting a reference to a gamepad
Script mods:
```python
from plumbbuddy_proxy.api import gateway

first_gamepad = gateway.get_gamepad(0)
```
Bridged UIs:
```javascript
const firstGamepad = gateway.getGamepad(0);
```

## Getting notified when a gamepad is connected
Script mods (see: [Asynchronous Utilities](Asynchronous-Utilities)):
```python
from plumbbuddy_proxy.api import gateway
from plumbbuddy_proxy.asynchronous import listen_for

@listen_for(gateway.gamepad_connected)
def handle_gamepad_connected(gamepad):
    index_of_new_gamepad = gamepad.index
```
Bridged UIs:
```javascript
gateway.gamepadConnected.addListener(gamepad => {
    const indexOfNewGamepad = gamepad.index;
});
```

## Getting notified when a gamepad is disconnected
```python
from plumbbuddy_proxy.api import gateway

def handle_gamepad_disconnected(gamepad):
    """
    Could have used @listen_for here, but manually adding the listener makes it easier to reuse
    The listener is given the gamepad that was disconnected for that purpose
    """
    pass

gateway.get_gamepad(0).disconnected.add_listener(handle_gamepad_disconnected)
```
Bridged UIs:
```javascript
function handleGamepadDisconnected(gamepad) {
    // ibid
}

gateway.getGamepad(0).disconnected.addListener(handleGamepadDisconnected);
```

## Gamepad Properties
| Property | Type | Description
|-|-|-
| Python: `button_names`<br />Bridged UI: `buttonNames` | Python: `Sequence[str]`<br />Bridged UI: `Array<String>` | Gets the names of the gamepad's buttons
| `index` | Python: `int`<br />Bridged UI: `Number` | Gets the index of this gamepad according to the gateway
| Python: `thumbstick_count`<br />Bridged UI: `thumbstickCount` | Python: `int`<br />Bridged UI: `Number` | Gets the number of thumbsticks the gamepad has
| Python: `trigger_count`<br />Bridged UI: `triggerCount` | Python: `int`<br />Bridged UI: `Number` | Gets the number of triggers the gamepad has

## Gamepad Methods
| Method | Return Type | Description
|-|-|-
| Python: `get_button`<br />Bridged UI: `getButton` | `GamepadButton` | Gets the gamepad's button with the specified name
| Python: `get_thumbstick`<br />Bridged UI: `getThumbstick` | `GamepadThumbstick` | Gets the gamepad's thumbstick with the specified index
| Python: `get_trigger`<br />Bridged UI: `getTrigger` | `GamepadTrigger` | Gets the gamepad's trigger with the specified index
| `vibrate` | *none* | Vibrates the gamepad with the specified `intensity` (a floating point value between `0` for off and `1` for full intensity) and `duration` (a floating point value between `0` and `30`, inclusive, that is the number of seconds to vibrate the gamepad)

## Gamepad Events
| Event | Parameter Type | Description
|-|-|-
| `disconnected` | `Gamepad` | The event which is dispatched when the gamepad has been disconnected
| Python: `index_changed`<br />Bridged UI: `indexChanged` | `Gamepad` | The event which is dispatched when the gamepad's index according to the gateway has changed

# Gamepad Buttons (`GamepadButton`)
Buttons are input actuators with only a binary state: pressed or not pressed.
The following named buttons are supported:
* `A` (X on a PlayStation controller will map to this)
* `B` (Circle on a PlayStation controller will map to this)
* `Back`
* `DPadDown`
* `DPadLeft`
* `DPadRight`
* `DPadUp`
* `Home`
* `LeftBumper`
* `LeftStick`
* `RightBumper`
* `RightStick`
* `Start`
* `X` (Square on a PlayStation controller will map to this)
* `Y` (Triangle on a PlayStation controller will map to this)

## Gamepad Button Properties
| Property | Type | Description
|-|-|-
| `gamepad` | `Gamepad` | Gets the gamepad to which this button belongs
| `name` | Python: `str`<br />Bridged UI: `String` | Gets the name of the button
| `pressed` | Python: `bool`<br />Bridged UI: `Boolean` | Gets whether the button is pressed

## Gamepad Button Events
| Event | Parameter Type | Description
|-|-|-
| `changed` | `GamepadButton` | The event which is dispatched when the state of the button has changed

# Gamepad Thumbsticks (`GamepadThumbstick`)
Thumbsticks are dual-axis positional input actuators.
They typically also count as buttons when they are pressed into the gamepad (`LeftStick` and `RightStick`).

# Gamepad Thumbstick Properties
| Property | Type | Description
|-|-|-
| `direction` | Python: `float`<br />Bridged UI: `Number` | Gets the direction in which the thumbstick is pointed as a floating point value (East being `0`, South being π/2, West being π or -π, North being -π/2)
| `gamepad` | `Gamepad` | Gets the gamepad to which this thumbstick belongs
| `index` | Python: `int`<br />Bridged UI: `Number` | Gets the index of the thumbstick according to the gamepad to which it belongs
| `position` | Python: `float`<br />Bridged UI: `Number` | Gets the position of the thumbstick as a floating point value inclusively between `0` (dead center) and `1` (as far in the direction as is possible)<br /><br />_**Important**: When pushed all the way in one direction, a thumbstick may report its position as slightly greater than `1`._
| `x` | Python: `float`<br />Bridged UI: `Number` | Gets the X axis coordinate of the thumbstick as a floating point value inclusively between `-1` (all the way West) and `1` (all the way East)
| `y` | Python: `float`<br />Bridged UI: `Number` | Gets the Y axis coordinate of the thumbstick as a floating point value inclusively between `-1` (all the way North) and `1` (all the way South)

## Gamepad Thumbstick Events
| Event | Parameter Type | Description
|-|-|-
| `changed` | `GamepadThumbstick` | The event which is dispatched when the state of the thumbstick has changed

# Gamepad Triggers (`GamepadTrigger`)
Triggers are single-axis positional input actuators on which the player typically rest their index fingers.

# Gamepad Trigger Properties
| Property | Type | Description
|-|-|-
| `gamepad` | `Gamepad` | Gets the gamepad to which this trigger belongs
| `index` | Python: `int`<br />Bridged UI: `Number` | Gets the index of the trigger according to the gamepad to which it belongs
| `position` | Python: `float`<br />Bridged UI: `Number` | Gets the position of the trigger as a floating point value inclusively between `0` (no pressure) and `1` (fully squeezed)

## Gamepad Trigger Events
| Event | Parameter Type | Description
|-|-|-
| `changed` | `GamepadTrigger` | The event which is dispatched when the state of the trigger has changed