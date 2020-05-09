# ProjectInfo

``` swift
public struct ProjectInfo: CustomStringConvertible
```

## Inheritance

`CustomStringConvertible`

## Initializers

### `init(xcodeproj:target:configuration:plistPath:versionString:buildNumber:fileUtils:plistExtractor:)`

``` swift
public init(xcodeproj: String, target: String, configuration: String, plistPath: String? = nil, versionString: String? = nil, buildNumber: String? = nil, fileUtils: FileUtils = .init(), plistExtractor: PlistExtractor = XcodeprojPlistExtractor())
```

## Properties

### `xcodeproj`

``` swift
let xcodeproj: String
```

### `target`

``` swift
let target: String
```

### `configuration`

``` swift
let configuration: String
```

### `fileUtils`

``` swift
let fileUtils: FileUtils
```

### `plistPath`

``` swift
let plistPath: String
```

### `versionString`

``` swift
let versionString: String?
```

### `buildNumber`

``` swift
let buildNumber: String?
```

### `description`

A visual description of this project.

``` swift
var description: String
```

## Methods

### `plistDict()`

``` swift
func plistDict() throws -> NSDictionary
```

### `getVersionString()`

``` swift
func getVersionString() throws -> String
```

### `getBuildNumber()`

``` swift
func getBuildNumber() throws -> String
```
