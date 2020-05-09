# CodeCoverageProvider.Args

``` swift
public struct Args
```

## Initializers

### `init(targets:)`

``` swift
public init(targets: Set<String>)
```

## Properties

### `targets`

If provided, only these targets will be considered
when calculating the result. The contents should be the name
of the generated frameworks. For example, For MyLib.framework and MyApp.app,
`targets` should be \["MyLib", "MyApp"\].
If no args are provided, only the coverage of the main .app will be considered.

``` swift
let targets: Set<String>
```
