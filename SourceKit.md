# SourceKit

A wrapper for accessing the API of a sourcekitd library loaded via `dlopen`.

``` swift
open class SourceKit
```

## Initializers

### `init()`

``` swift
public init()
```

### `init(path:)`

``` swift
public init(path: String)
```

## Properties

### `path`

The path to the sourcekitd dylib.

``` swift
let path: String
```

### `dylib`

The handle to the dylib.

``` swift
let dylib: DLHandle!
```

### `api`

The sourcekitd API functions.

``` swift
let api: sourcekitd_functions_t!
```

### `keys`

Convenience for accessing known keys.

``` swift
let keys: sourcekitd_keys!
```

### `requests`

Convenience for accessing known keys.

``` swift
let requests: sourcekitd_requests!
```

### `values`

Convenience for accessing known keys.

``` swift
let values: sourcekitd_values!
```

## Methods

### `sendSync(_:)`

Send the given request and synchronously receive a reply dictionary (or error).

``` swift
public func sendSync(_ req: SKRequestDictionary) -> SKResult<SKResponseDictionary>
```
