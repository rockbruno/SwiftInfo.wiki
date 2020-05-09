# LargestAssetCatalogProvider

The name and size of the largest asset catalog.
Requirements: Build logs.

``` swift
public struct LargestAssetCatalogProvider: InfoProvider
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
public static func extract(fromApi api: SwiftInfo, args _: Args?) throws -> LargestAssetCatalogProvider
```

### `summary(comparingWith:args:)`

``` swift
public func summary(comparingWith other: LargestAssetCatalogProvider?, args _: Args?) -> Summary
```
