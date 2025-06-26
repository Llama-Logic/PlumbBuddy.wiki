Asyncronous Utilities allow script mods to perform long-running or complex operations without blocking the simulation thread in The Sims 4 and to subscibe to be notified of various events occurring if/when they do.

*Asyncronous Utilities are a part of [Runtime Mod Integration](Runtime-Mod-Integration).*

# Event
Objects of this type accept callbacks from script mods which will be executed whenever the event for which they are named occurs.
Thank goodness no one has to inject, am I right?

All objects of type `Event(Generic[T])` have two methods:
* `add_listener`: accepts a single `Callable[[T], None]`, which will be invoked when the event occurs, including whatever associated data there may be (`T`)
* `remove_listener`: accepts a single `Callable[[T], None]`, attempting to remove it from the list of callbacks for the event, returning a `bool` to indicate whether that occurred or not

## listen_for decorator
The `listen_for` decorator can be used as a convenient alternative to calling the `add_listener` method of an `Event`.
Just decorate your listener with it, passing the `Event` to it:

```python
from plumbbuddy_proxy.asynchronous import listen_for

# ...

@listen_for(bridged_ui.announcement)
def handle_bridged_ui_announcement(announcement):
    # the announcement Event of bridged_ui was just dispatched — what to do now?
    pass
```

# Eventual
Although Maxis didn't include `Future`, that doesn't mean we can afford to block, hence: `Eventual(Generic[T])`.
Structured a bit more like a JavaScript promise (and not supporting async/await since the game doesn't know how to handle that), you may instead call the `then` method of an `Eventual(Generic[T])` whenever we hand you one.
It has one parameter:
* `continuation` (`Callable[[Optional[T], Optional[BaseException]], None]`) - when whatever operation the `Eventual(Generic[T])` represents is complete, this callable will be invoked with the result of the operation as its first argument and any error which may have been thrown as its second

`Eventual(Generic[T])` also has a number of convenience properties (although you really shouldn't use them as an excuse to poll and *not* provide a continuation via `then` or `await_for`):
* `fault` (`Optional[BaseException]`) - if something did go wrong, this is what it was
* `has_result` (`bool`) - gets whether the `result` property has been populated
* `is_complete` (`bool`) - gets whether the `Eventual(Generic[T])` has run its course (one way, *or another*)
* `is_faulted` (`bool`) - gets whether something went wrong
* `result` (`Optional[T]`) - the result if it has been determined at this point; otherwise, `None`

## await_for decorator
The `await_for` decorator can be used as a convenient alternative to calling the `then` method of an `Eventual`.
Just decorate your continuation with it, passing the `Eventual` to it:

```python
from plumbbuddy_proxy.api import gateway
from plumbbuddy_proxy.asynchronous import await_for
from uuid import uuid4

@await_for(gateway.request_bridged_ui(__file__, 'online-banking-ui', uuid4(), 'SNBank', 'Your Sim used the Online Banking Interation on a computer.', 'Online Banking', 'snb_online_banking_logo.png'))
def request_bridged_ui_continuation(bridged_ui, fault):
    # have a look at bridged_ui and fault to see what to do next
    pass
```
