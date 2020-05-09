# IPASizeProvider

Size of the .ipa archive (not the App Store size\!).
Requirements: .ipa available in the `#{PROJECT_DIR}/build` folder.

``` swift
public struct IPASizeProvider: InfoProvider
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
public static func extract(fromApi api: SwiftInfo, args _: Args?) throws -> IPASizeProvider
```

### `summary(comparingWith:args:)`

``` swift
public func summary(comparingWith other: IPASizeProvider?, args _: Args?) -> Summary
```
