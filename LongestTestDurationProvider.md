# LongestTestDurationProvider

The name and duration of the longest test.
Requirements: Test logs.

``` swift
public struct LongestTestDurationProvider: InfoProvider
```

## Inheritance

[`InfoProvider`](InfoProvider)

## Nested Type Aliases

### `Arguments`

``` swift
public typealias Arguments = Args
```

## Initializers

### `init(name:durationInt:)`

``` swift
public init(name: String, durationInt: Int)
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

### `name`

``` swift
let name: String
```

### `durationInt`

``` swift
let durationInt: Int
```

### `duration`

``` swift
var duration: Float
```

## Methods

### `extract(fromApi:args:)`

``` swift
public static func extract(fromApi api: SwiftInfo, args _: Args?) throws -> LongestTestDurationProvider
```

### `allTests(api:)`

``` swift
public static func allTests(api: SwiftInfo) throws -> [(String, Float)]
```

### `summary(comparingWith:args:)`

``` swift
public func summary(comparingWith other: LongestTestDurationProvider?, args _: Args?) -> Summary
```
