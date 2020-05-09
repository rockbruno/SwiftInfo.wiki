# OBJCFileCountProvider

Number of OBJ-C files and headers (for mixed OBJ-C / Swift projects).
Requirements: Build logs.

``` swift
public struct OBJCFileCountProvider: InfoProvider
```

## Inheritance

[`InfoProvider`](InfoProvider)

## Nested Type Aliases

### `Arguments`

``` swift
public typealias Arguments = Args
```

## Initializers

### `init(count:)`

``` swift
public init(count: Int)
```

## Properties

### `identifier`

``` swift
let identifier: String
```

### `description`

``` swift
let description: String
```

### `count`

``` swift
let count: Int
```

## Methods

### `extract(fromApi:args:)`

``` swift
public static func extract(fromApi api: SwiftInfo, args _: Args?) throws -> OBJCFileCountProvider
```

### `summary(comparingWith:args:)`

``` swift
public func summary(comparingWith other: OBJCFileCountProvider?, args _: Args?) -> Summary
```
