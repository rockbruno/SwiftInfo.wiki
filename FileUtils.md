# FileUtils

Wraps utilities for opening and saving files needed by SwiftInfo.

``` swift
public struct FileUtils
```

## Initializers

### `init(fileManager:fileOpener:)`

``` swift
public init(fileManager: FileManager = .default, fileOpener: FileOpener = .init())
```

## Properties

### `supportedInfofilePaths`

``` swift
let supportedInfofilePaths
```

### `buildLogFilePath`

The path to the Xcode build log.

``` swift
var buildLogFilePath
```

### `testLogFilePath`

The path to the Xcode test log.

``` swift
var testLogFilePath
```

### `buckLogFilePath`

The path to the Buck log.

``` swift
var buckLogFilePath
```

### `outputFileName`

``` swift
let outputFileName
```

### `infofileName`

``` swift
let infofileName
```

### `fileManager`

A file manager.

``` swift
let fileManager: FileManager
```

### `fileOpener`

The utility that opens and saves files.

``` swift
let fileOpener: FileOpener
```

### `toolFolder`

The working path that is containing the SwiftInfo binary.

``` swift
var toolFolder: String
```

## Methods

### `infofileFolder()`

The path where Infofile.swift is located.

``` swift
public func infofileFolder() throws -> String
```

### `testLog()`

The contents of the test log located in the `testLogFilePath` path.

``` swift
public func testLog() throws -> String
```

### `buckLog()`

The contents of the buck log located in the `buckLogFilePath` path.

``` swift
public func buckLog() throws -> String
```

### `buildLog()`

The contents of the build log located in the `buildLogFilePath` path.

``` swift
public func buildLog() throws -> String
```

### `outputFileFolder()`

The folder where the output should be stored.

``` swift
public func outputFileFolder() throws -> String
```

### `outputFileURL()`

The desired file path of the output.

``` swift
public func outputFileURL() throws -> URL
```

### `fullOutput()`

Opens the current output JSON in `outputFileURL()` and returns it as a dictionary.

``` swift
public func fullOutput() throws -> [String: Any]
```

### `outputArray()`

Opens the current output JSON in `outputFileURL()` and returns the array of SwiftInfo executions.

``` swift
public func outputArray() throws -> [[String: Any]]
```

### `lastOutput()`

Opens the current output JSON in `outputFileURL()` and returns the latest SwiftInfo execution.

``` swift
public func lastOutput() throws -> Output
```

### `save(output:)`

Saves an output dictionary to the `outputFileURL()`.

``` swift
public func save(output: [[String: Any]]) throws
```
