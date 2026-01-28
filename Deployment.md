Deployment allows script mods to determine details about the version of PlumbBuddy with which they're dealing, including its semantic version and build mode.
Deployment became available in PlumbBuddy 1.7.34.

*Deployment is a part of [Runtime Mod Integration](Runtime-Mod-Integration).*

# SemVer
The `SemVer` class can be imported from Deployment.
When an instance is created, a version in text is expected.
For details on the rules of this format, see [semver.org](https://semver.org/).
```python
from plumbbuddy_proxy.deployment import SemVer

my_version = SemVer('5.0.6')
```
`SemVer` objects support equality and comparison.
They also have `minor`, `major`, and `patch` properties which return the individual integers that make up the semantic version.
If you want to represent them in text, pass them to [`str`](https://docs.python.org/3.7/library/stdtypes.html?highlight=str#str).

The `gateway` object importable from the API module exposes a `version` property which is a `SemVer`.
It is the precise version of PlumbBuddy that the player currently has installed.
```python
pb_1_7_34_or_later = False

try:
    from plumbbuddy_proxy.api import gateway
    from plumbbuddy_proxy.deployment import SemVer
    plumbbuddy_version = getattr(gateway, 'version', None)
    if not plumbbuddy_version is None:
        pb_1_7_34_or_later = plumbbuddy_version >= SemVer('1.7.34')
except ModuleNotFoundError:
    pass
```

# BuildMode
The `BuildMode` [integer enumeration](https://docs.python.org/3.7/library/enum.html?highlight=intenum#enum.IntEnum) can be imported from Deployment.
It defines `Unknown`, `Debug`, and `Release`.

The `gateway` object importable from the API module exposes a `build_mode` property which is a `BuildMode` integer enumeration.
It is the build mode used to compile the PlumbBuddy that the player currently has installed.
```python
pb_in_release_mode = False

try:
    from plumbbuddy_proxy.api import gateway
    from plumbbuddy_proxy.deployment import BuildMode
    pb_build_mode = getattr(gateway, 'build_mode', None)
    if not pb_build_mode is None:
        pb_in_release_mode = pb_build_mode == BuildMode.Release
except ModuleNotFoundError:
    pass
```

_**Note**: Checking for PlumbBuddy's build mode is almost never useful for mods except when being included in a diagnostic trace for support._