# ArchiveDurationProvider

Time it took to build and archive the app.
Requirements: Build logs of a successful xcodebuild archive.
You must also have Xcode's ShowBuildOperationDuration enabled.
(run in the Terminal: `defaults write com.apple.dt.Xcode ShowBuildOperationDuration YES` to enable it)

``` swift
public struct ArchiveDurationProvider: InfoProvider
```

## Inheritance

[`InfoProvider`](InfoProvider)

## Nested Type Aliases

### `Arguments`

``` swift
public typealias Arguments = Args
```

## Initializers

### `init(timeInt:)`

``` swift
public init(timeInt: Int)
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

### `timeInt`

``` swift
let timeInt: Int
```

## Methods

### `extract(fromApi:args:)`

``` swift
public static func extract(fromApi api: SwiftInfo, args _: Args?) throws -> ArchiveDurationProvider
```

### `summary(comparingWith:args:)`

``` swift
public func summary(comparingWith other: ArchiveDurationProvider?, args _: Args?) -> Summary
```
