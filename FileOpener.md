# FileOpener

``` swift
open class FileOpener
```

## Initializers

### `init()`

``` swift
public init()
```

## Methods

### `stringContents(ofUrl:)`

``` swift
open func stringContents(ofUrl url: URL) throws -> String
```

### `dataContents(ofUrl:)`

``` swift
open func dataContents(ofUrl url: URL) throws -> Data
```

### `plistContents(ofPath:)`

``` swift
open func plistContents(ofPath path: String) -> NSDictionary?
```

### `write(data:toUrl:)`

``` swift
open func write(data: Data, toUrl url: URL) throws
```
