Asyncronous Utilities allow script mods to perform long-running or complex operations without blocking the simulation thread in The Sims 4 and to subscibe to be notified of various events occurring if/when they do.

*Asyncronous Utilities are a part of [Runtime Mod Integration](Runtime-Mod-Integration).*

# Event
Objects of this type accept callbacks from script mods which will be executed whenever the event for which they are named occurs.
Thank goodness no one has to inject, am I right?

All objects of type `Event(Generic[T])` have two methods:
* `add_listener`: accepts a single `Callable[[T], None]`, which will be invoked when the event occurs, including whatever associated data there may be (`T`)
* `remove_listener`: accepts a single `Callable[[T], None]`, attempting to remove it from the list of callbacks for the event, returning a `bool` to indicate whether that occurred or not

# Eventual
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
