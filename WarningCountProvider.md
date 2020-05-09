# WarningCountProvider

Number of warnings in a build.
Requirements: Build logs.

``` swift
public struct WarningCountProvider: InfoProvider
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
public static func extract(fromApi api: SwiftInfo, args _: Args?) throws -> WarningCountProvider
```

### `summary(comparingWith:args:)`

``` swift
public func summary(comparingWith other: WarningCountProvider?, args _: Args?) -> Summary
```
