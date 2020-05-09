# TestCountProvider.Args

``` swift
public struct Args
```

## Initializers

### `init(buildSystem:)`

``` swift
public init(buildSystem: BuildSystem = .xcode)
```

## Properties

### `buildSystem`

The build system that was used to test the app.
If Xcode was used, SwiftInfo will parse the `testLogFilePath` file,
but if Buck was used, `buckLogFilePath` will be used instead.

``` swift
let buildSystem: BuildSystem
```
