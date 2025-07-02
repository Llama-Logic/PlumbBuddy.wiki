Mod Localization Look Up allows both script mods and [bridged UIs](UI-Bridge) to look up *effective* string table resource entries by LOCKEY and locale.
This system is load order and platform / file system aware, and will produce only entries that were not overriden.
It *is not* able to retrieve localization from game resources such as the base game, packs, or kits.

*Mod Localization Look Up is a part of [Runtime Mod Integration](Runtime-Mod-Integration).*

# Look Up Method
The method is made available to both script mods and bridged UIs by the `gateway` object.

## LOCKEYs
This parameter is a sequence of qualifying localization keys (LOCKEYs) expressed as integers, which are typically the FNV 32 hash of the US English value for the entry.
This parameter is required.

## Locales
This parameter is a sequence of qualifying locales expressed as integers.
These integers are the same as the first byte of the full instances of string table resources.

| Integer | Locale ID | Name                  |
|---------|-----------|-----------------------|
| `0x00`  | `en-us`   | English (US)          |
| `0x01`  | `zh-cn`   | Chinese (Simplified)  |
| `0x02`  | `zh-tw`   | Chinese (Traditional) |
| `0x03`  | `cs`      | Czech                 |
| `0x04`  | `da`      | Danish                |
| `0x05`  | `nl`      | Dutch                 |
| `0x06`  | `fi`      | Finnish               |
| `0x07`  | `fr-fr`   | French (France)       |
| `0x08`  | `de`      | German                |
| `0x0b`  | `it`      | Italian               |
| `0x0c`  | `ja`      | Japanese              |
| `0x0d`  | `ko`      | Korean                |
| `0x0e`  | `nb`      | Norwegian (Bokmål)    |
| `0x0f`  | `pl`      | Polish                |
| `0x11`  | `pt-pr`   | Portuguese (Brazil)   |
| `0x12`  | `ru`      | Russian               |
| `0x13`  | `es-es`   | Spanish (Spain)       |
| `0x15`  | `sv`      | Swedish               |

# Script Mod Python Example
```python
from plumbbuddy_proxy.api import gateway
from plumbbuddy_proxy.asynchronous import await_for

@await_for(gateway.look_up_mod_string_table_entries([0x9CF2BE32, 0xC195B4AF], [0x00]))
def look_up_mod_string_table_entries_continuation(entries, fault):
    # check fault, if it's None you're good
    for entry in entries:
        # entry.locale is the integer identifying the locale of the origin string table (hint: this is the first byte of the STBL's full instance)
        # entry.loc_key is the LOCKEY for the entry (typically the FNV 32 hash of the value) expressed as an int
        # entry.value is the value of the entry (the actual text with no token replacements)
        pass
    pass
```

# Bridged UI JavaScript Example
```javascript
try {
    const entries = await gateway.lookUpModStringTableEntries([0x9CF2BE32, 0xC195B4AF], [0x00]);
    entries.forEach(entry => {
        // entry.locale is the integer identifying the locale of the origin string table (hint: this is the first byte of the STBL's full instance)
        // entry.locKey is the LOCKEY for the entry (typically the FNV 32 hash of the value) expressed as an int
        // entry.value is the value of the entry (the actual text with no token replacements)
    });
} catch (e) {
    // uh oh, something went wrong
}
```