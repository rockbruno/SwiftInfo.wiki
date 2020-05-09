# SKResponse

``` swift
public final class SKResponse
```

## Inheritance

`CustomStringConvertible`

## Initializers

### `init(_:sourcekitd:)`

``` swift
public init(_ response: sourcekitd_response_t?, sourcekitd: SourceKit)
```

## Properties

### `response`

``` swift
let response: sourcekitd_response_t?
```

### `sourcekitd`

``` swift
let sourcekitd: SourceKit
```

### `error`

``` swift
var error: String?
```

### `value`

``` swift
var value: SKResponseDictionary?
```

### `description`

``` swift
var description: String
```
