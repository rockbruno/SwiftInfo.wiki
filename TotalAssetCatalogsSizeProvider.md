# TotalAssetCatalogsSizeProvider

The sum of the size of all asset catalogs.
Requirements: Build logs.

``` swift
public struct TotalAssetCatalogsSizeProvider: InfoProvider
```

## Inheritance

[`InfoProvider`](InfoProvider)

## Nested Type Aliases

### `Arguments`

``` swift
public typealias Arguments = Args
```

## Initializers

### `init(size:)`

``` swift
public init(size: Int)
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

### `size`

``` swift
let size: Int
```

## Methods

### `extract(fromApi:args:)`

``` swift
public static func extract(fromApi api: SwiftInfo, args _: Args?) throws -> TotalAssetCatalogsSizeProvider
```

### `allCatalogs(api:)`

``` swift
static func allCatalogs(api: SwiftInfo) throws -> [AssetCatalog]
```

### `folderSize(ofCatalog:api:)`

``` swift
static func folderSize(ofCatalog catalog: String, api: SwiftInfo) throws -> (size: Int, largestInnerFile: File?)
```

### `summary(comparingWith:args:)`

``` swift
public func summary(comparingWith other: TotalAssetCatalogsSizeProvider?, args _: Args?) -> Summary
```
