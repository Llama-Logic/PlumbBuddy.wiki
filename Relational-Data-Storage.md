Relational Data Storage (RDS) provides script mods (and [bridged UIs](UI-Bridge)) with robust, persistent access to native relational databases, enabling them to store, query, and manage structured data using standard SQL.
This system is designed for mods that require more complex data handling than what is feasible with in-memory structures or ad hoc file persistence, without burdening creators with file management, save file manipulation, and most importantly slowing down the simulation.

*RDS is a part of [Runtime Mod Integration](Runtime-Mod-Integration).*

# Database Scope & Identification
There are two possible scopes an RDS may have:
* **Global**: the save the player is currently playing is irrelevant, the database is the same
* **Save-Specific**: the save the player is currently playing *is critically relevant*, and the database is inexorably tied to it

All RDS databases are identified using the combination of one of the two above scopes and a [UUID](https://docs.python.org/3.7/library/uuid.html#uuid.UUID), the module for latter having been made available by Maxis in The Sims 4.

# Connections
Interacting with an RDS database requires an instance of the `RelationalDataStorage` class, for which there is a method the `gateway` object which accepts the UUID and whether the database is save-specific as a boolean.

Python example:
```python
from plumbbuddy_proxy.api import gateway
from uuid import UUID

# this database is save-specific
database = gateway.get_relational_data_storage(UUID('032d952d-ae07-4072-8cd9-61820a010ed5'), True)
```

JavaScript example in a bridged UI:
```javascript
// this database is save-specific
const database = gateway.getRelationalDataStorage('032d952d-ae07-4072-8cd9-61820a010ed5', true);
```

Instances of this class encapsulate a connection to an RDS database and are synchronously returned to you (you do not need to await this gateway method).

## Scope & Identification Properties
`RelationalDataStorage` objects have properties that provide the UUID and scope of the database they are encapsulating:
* In Python:
  * `unique_id` (`UUID`)
  * `is_save_specific` (`bool`)
* In bridged UIs:
  * `uniqueId` (`String`)
  * `isSaveSpecific` (`Boolean`)

# Executing Queries
`RelationalDataStorage` objects have an `execute` method which executes a SQL query against the database.
This method accepts the SQL query as a string, an optional tag string for mod and component use, and an optional parameters map ()`dict` in Python / `object` in a bridged UI) for parameters in the SQL query.
This method returns a `UUID` in Python or a `String` in a bridged UI, in either case, a UUID which was generated just for this particular query so that it can be uniquely identified later.

Python example:
```python
query_id = database.execute('INSERT INTO Sims (FirstName, LastName) VALUES (@first_name, @last_name);', 'insert bella', { '@first_name': 'Bella', '@last_name', 'Goth' })
```

JavaScript example in a bridged UI:
```javascript
const queryId = database.execute('INSERT INTO Sims (FirstName, LastName) VALUES (@first_name, @last_name);', 'insert bella', { '@first_name': 'Bella', '@last_name', 'Goth' });
```

***Note**: While you can just concatenate values into the SQL string yourself, you are highly encouraged to use the parameters map since this will protect you from SQL injection vulnerabilities which may be accidentally (or intentionally) invoked by players.*

Calling `execute` does not *immediately* execute your query, but instead dispatches a request for it to be executed.
This ensures that processing your query does not impact the performance of The Sims 4.
Getting the results of executing your query is explained in the next section.

# Receiving Query Results
`RelationalDataStorage` objects have an `Event` (see: [Asynchronous Utilities](Asynchronous-Utilities)) property (in Python: `query_completed` / in a bridged UI: `queryCompleted`) that is dispatched when the results of a query which was executed against the database for them has been completed and the results are available.

## RelationalDataStorageQueryCompletedEventData
The data passed to handlers of the query completed event are instances of the `RelationalDataStorageQueryCompletedEventData` class.

| Property | Description |
|-|-|
| Python: `error_code` (`int`)<br />Bridged UI: `errorCode` (`Number`) | Gets the SQLite error code raised by the query (see: https://www.sqlite.org/rescode.html); `-1` if another type of error occured; otherwise, `0`
| Python: `error_message` (`str`)<br />Bridged UI: `errorMessage` (`String`) | Gets the message of the error if one was raised; otherwise, `None`/`null`
| Python: `execution_time` ([`timedelta`](https://docs.python.org/3.7/library/datetime.html?highlight=timedelta#datetime.timedelta))<br />Bridged UI: `executionSeconds` (`Number`) | Gets the duration of time for which the query was executing
| Python: `extended_error_code` (`int`)<br />Bridged UI: `extendedErrorCode` (`Number`) |  Gets the SQLite error code raised by the query (see: https://www.sqlite.org/rescode.html#extrc); `-1` if another type of error occured; otherwise, `0`
| Python: `query_id` (`str`)<br />Bridged UI: `queryId` (`String`) | Gets the UUID which was assigned to the query when execute was called on the connection
| Python: `record_sets` (`Sequence[RelationalDataStorageQueryRecordSet]`)<br />Bridged UI: `recordSets` (`Array<RelationalDataStorageQueryRecordSet>`) | Gets the record sets resulting from the query
| Python: `tag` (`str`)<br />Bridged UI: `tag` (`String`) | Gets the tag string if one was provided when execute was called on the connection; otherwise, `None`/`null`

## RelationalDataStorageQueryRecordSet
Each record set is an instance of the `RelationalDataStorageQueryRecordSet` class.

| Property | Description |
|-|-|
| Python: `field_names` (`Sequence[str]`)<br />Bridged UI: `fieldNames` (`Array<String>`) | Gets the names of the fields of the record set
| Python: `records` (`Sequence[Tuple]`)<br />Bridged UI: `records` (`Array<Array<Object>>`) | Gets the records of the record set

## Example
```python
from plumbbuddy_proxy.api import gateway
from plumbbuddy_proxy.asynchronous import listen_for
from uuid import UUID

database = gateway.get_relational_data_storage(UUID('032d952d-ae07-4072-8cd9-61820a010ed5'), True)

@listen_for(database.query_completed)
def handle_query_completed(results):
    # could also global in query_id here or have added it to a list or dict or something
    if results.tag == 'get the housholds with more than three members in reverse alphabetical order':
        # results.record_sets[0] will be a sequence of two-length tuples, one per household
        pass

query_id = database.execute('SELECT h.Id, h.Name FROM Households h LEFT JOIN Sims s ON s.HouseholdId = h.Id GROUP BY h.Id, h.Name HAVING COUNT(s.Id) > 3 ORDER BY h.Name DESC', 'get the housholds with more than three members in reverse alphabetical order')
```

```javascript
const database = gateway.getRelationalDataStorage('032d952d-ae07-4072-8cd9-61820a010ed5', true);

database.queryCompleted.addListener(results => {
    if (results.tag === 'get the housholds with more than three members in reverse alphabetical order') {
        // results.recordSets[0] will be an array of two-length of arrays, one per household
    }
});

const queryId = database.execute('SELECT h.Id, h.Name FROM Households h LEFT JOIN Sims s ON s.HouseholdId = h.Id GROUP BY h.Id, h.Name HAVING COUNT(s.Id) > 3 ORDER BY h.Name DESC', 'get the housholds with more than three members in reverse alphabetical order');
```

# Advanced Topics

## Using RDS as IPC
The `execute` method of a `RelationalDataStorage` object is synchronous (does not return an `Eventual` in Python or `Promise` in JavaScript) deliberately.
This is because the query completed `Event` is dispatched whether or not your mod or component called `execute` for the database to begin with.

*This can be useful*, not only as a means of interprocess communication between a mod and its bridged UI, but also between mods.
Creators are free to come to their own agreements about what RDS databases they'd like to share, how those databases are schematically defined, and how the tags are structured by the mod(s) responsible for managing their data.
Other mods can leverage understanding of these agreements to great potential.

## Binary Data
RDS databases are SQLite databases behind the scenes.
This means they have its `BINARY` data type for use in columns and query parameters.
The `execute` method of `RelationalDataStorage` and the individual column values in instances of `RelationalDataStorageQueryRecordSet` will account for your desire to store and work with binary data automatically and efficiently so long as you observe the proper in-language paradigm when specifying it. In Python, this means providing and expecting the [`bytes`](https://docs.python.org/3.7/library/stdtypes.html#bytes) type, and in a bridged UI, the [`Uint8Array`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Uint8Array) type.

## How Save-Specific Databases are Stored
Inside the save files themselves, of course, under their own custom resource type: `0x5263aa84`.
Each time the game is saved, PlumbBuddy packs up all the save-specific database files, puts them in a ZIP file, and stuffs them into the save file.
This keeps them strongly tied to the saved game, ensuring not only save slot but also *temporal integrity*.

If you ever suspect you need to diagnose a problem with a save-specific database outside of the game, you can do that using just two tools: [Sims 4 Studio](https://sims4studio.com/) and [DB Browser for SQLite](https://sqlitebrowser.org/):
1. open the save file in Sims 4 Studio
2. find the **Save-Specific Relational Data Storage** resource and click **Export**
3. extract the RDS database you want to examine from the ZIP file exported by S4S
4. open the database in DB Browser for SQLite

# Alternatives
Using RDS for simple data storage is overkill.
It's asynhronous, requires that the player is actively running PlumbBuddy, and ferries queries and results between processes.
If you're just keeping track of the player's preferences or settings, why press handkerchiefs with a steamroller?

## Lot 51 Core Library `SaveBasedConfig`
Why use `SaveBasedConfig` over RDS?
* The arbitrary data you need to store is not excessive in size
* You have no need of complex query logic involving your data
* You'd prefer not to require PlumbBuddy as a dependency for your mod

How to use `SaveBasedConfig`:
1. Add [Lot 51 Core Library](https://lot51.cc/mods/core-library) as a documented dependency of your mod so that players know they need it for your mod
2. Add logic to your script mod to utilize `SaveBasedConfig`, for example:
   ```python
   from lot51_core.utils.log import Logger
   from lot51_core.utils.paths import get_mod_root
   from lot51_core.utils.save_based_config import SaveBasedConfig

   logger = Logger("NameOfYourMod", get_mod_root(__file__, depth=2), "my_mod.log", version="1.0")
   config = SaveBasedConfig('NameOfYourConfig', logger)
   
   # do this before using your config
   config.load()

   # do this to commit the state of your config to the save game protobuf
   config.save()

   # this is how you set a value (this should handle anything you'd want to save in a script mod, but for those interested, it needs to be legal to pass to pickle.dumps)
   config.set('NameOfKey', 'SomeValue')
   config.set('NameOfAnotherKey', 42)

   # you can also set this way if you want to immediately save it
   config.set_hard('NameOfImmediatelySavedKey', 'NAO')

   # to get a value, you can just
   will_be_some_value = config.get('NameOfKey')

   # but it's probably smarter to
   will_be_42 = config.get('NameOfAnotherKey', 73)
   # this is telling Core Library that you prefer to get 73 if NameOfAnotherKey hasn't been set yet
   ```
   *See: [pickle.dumps](https://docs.python.org/3.7/library/pickle.html#pickle.dumps)*