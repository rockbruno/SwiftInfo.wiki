# InfoProvider

The base protocol that defines a struct capable of extracting and comparing pieces of information.

``` swift
public protocol InfoProvider: Codable
```

## Inheritance

`Codable`

## Requirements

## Arguments

A structure that represents the arguments to use when extracting and comparing this provider.

``` swift
associatedtype Arguments
```

## identifier

The unique identifier of this provider.

``` swift
var identifier: String
```

## extract(fromApi:args:)

Executes this provider and returns an instance of it that contains the extracted info.

``` swift
static func extract(fromApi api: SwiftInfo, args: Arguments?) throws -> Self
```

## description

The descriptive name of this provider, for visual purposes.

``` swift
var description: String
```

## summary(comparingWith:args:)

Given another instance of this provider, return a `Summary` that explains the difference between them.

``` swift
func summary(comparingWith other: Self?, args: Arguments?) -> Summary
```
