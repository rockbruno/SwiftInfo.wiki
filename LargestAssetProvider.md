# LargestAssetProvider

The largest asset in the project. Only considers files inside asset catalogs.
Requirements: Build logs.

``` swift
public struct LargestAssetProvider: InfoProvider
```

## Inheritance

[`InfoProvider`](InfoProvider)

## Nested Type Aliases

### `Arguments`

``` swift
public typealias Arguments = Args
```

## Initializers

### `init(name:size:)`

``` swift
public init(name: String, size: Int)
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

### `size`

``` swift
let size: Int
```

## Methods

### `extract(fromApi:args:)`

``` swift
public static func extract(fromApi api: SwiftInfo, args _: Args?) throws -> LargestAssetProvider
```

### `summary(comparingWith:args:)`

``` swift
public func summary(comparingWith other: LargestAssetProvider?, args _: Args?) -> Summary
```
