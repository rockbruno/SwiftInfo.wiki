# TestCountProvider

Sum of all test target's test count.
Requirements: Test logs (if building with Xcode) or Buck build log (if building with Buck)

``` swift
public struct TestCountProvider: InfoProvider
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
public static func extract(fromApi api: SwiftInfo, args: Args?) throws -> TestCountProvider
```

### `getCountFromXcode(_:)`

``` swift
static func getCountFromXcode(_ api: SwiftInfo) throws -> Int
```

### `getCountFromBuck(_:)`

``` swift
static func getCountFromBuck(_ api: SwiftInfo) throws -> Int
```

### `summary(comparingWith:args:)`

``` swift
public func summary(comparingWith other: TestCountProvider?, args _: Args?) -> Summary
```
