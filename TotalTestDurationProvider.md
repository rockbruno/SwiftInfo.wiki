# TotalTestDurationProvider

Time it took to build and run all tests.
Requirements: Test logs.

``` swift
public struct TotalTestDurationProvider: InfoProvider
```

## Inheritance

[`InfoProvider`](InfoProvider)

## Nested Type Aliases

### `Arguments`

``` swift
public typealias Arguments = Args
```

## Initializers

### `init(durationInt:)`

``` swift
public init(durationInt: Int)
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

### `durationInt`

``` swift
let durationInt: Int
```

## Methods

### `extract(fromApi:args:)`

``` swift
public static func extract(fromApi api: SwiftInfo, args _: Args?) throws -> TotalTestDurationProvider
```

### `summary(comparingWith:args:)`

``` swift
public func summary(comparingWith other: TotalTestDurationProvider?, args _: Args?) -> Summary
```
