# DLOpenFlags

``` swift
public struct DLOpenFlags: RawRepresentable, OptionSet
```

## Inheritance

`OptionSet`, `RawRepresentable`

## Initializers

### `init(rawValue:)`

``` swift
public init(rawValue: Int32)
```

## Properties

### `lazy`

``` swift
let lazy: DLOpenFlags
```

### `now`

``` swift
let now: DLOpenFlags
```

### `local`

``` swift
let local: DLOpenFlags
```

### `global`

``` swift
let global: DLOpenFlags
```

### `first`

<dl>
<dt><code>os(macOS)</code></dt>
<dd>

``` swift
let first: DLOpenFlags
```

</dd>
</dl>

### `deepBind`

<dl>
<dt><code>os(macOS)</code></dt>
<dd>

``` swift
let deepBind: DLOpenFlags
```

</dd>
</dl>

### `first`

<dl>
<dt><code>!((os(macOS)))</code></dt>
<dd>

``` swift
let first: DLOpenFlags
```

</dd>
</dl>

### `deepBind`

<dl>
<dt><code>!((os(macOS)))</code></dt>
<dd>

``` swift
let deepBind: DLOpenFlags
```

</dd>
</dl>

### `rawValue`

``` swift
var rawValue: Int32
```
