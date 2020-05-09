# Output

``` swift
public struct Output
```

## Initializers

### `init(info:)`

``` swift
init<T: InfoProvider>(info: ExtractedInfo<T>) throws
```

### `init(rawDictionary:summaries:errors:)`

``` swift
public init(rawDictionary: [String: Any], summaries: [Summary], errors: [String])
```

## Properties

### `rawDictionary`

``` swift
let rawDictionary: [String: Any]
```

### `summaries`

``` swift
let summaries: [Summary]
```

### `errors`

``` swift
let errors: [String]
```

## Methods

### `extractedInfo(ofType:)`

``` swift
func extractedInfo<T: InfoProvider>(ofType type: T.Type) throws -> T?
```

### `+(lhs:rhs:)`

``` swift
public static func +(lhs: Output, rhs: Output) -> Output
```

### `+=(lhs:rhs:)`

``` swift
public static func +=(lhs: inout Output, rhs: Output)
```
