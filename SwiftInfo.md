# SwiftInfo

The base API for SwiftInfo operations.

``` swift
public struct SwiftInfo
```

## Initializers

### `init(projectInfo:fileUtils:slackFormatter:client:sourceKit:)`

``` swift
public init(projectInfo: ProjectInfo, fileUtils: FileUtils = .init(), slackFormatter: SlackFormatter = .init(), client: HTTPClient = .init(), sourceKit: SourceKit? = nil)
```

## Properties

### `projectInfo`

The information about the current project.

``` swift
let projectInfo: ProjectInfo
```

### `fileUtils`

Utilities for opening and saving files.

``` swift
let fileUtils: FileUtils
```

### `client`

A HTTP Client that sends synchronous POST requests.

``` swift
let client: HTTPClient
```

### `sourceKit`

An instance of SourceKit.

``` swift
let sourceKit: SourceKit
```

### `slackFormatter`

``` swift
let slackFormatter: SlackFormatter
```

## Methods

### `extract(_:args:)`

Executes a provider with an optional set of additional arguments.

``` swift
public func extract<T: InfoProvider>(_ provider: T.Type, args: T.Arguments? = nil) -> Output
```

#### Parameters

  - provider: The provider metatype to execute.
  - args: (Optional) The arguments to send to the provider, if applicable.

#### Returns

The output of this provider.

### `sendToSlack(output:webhookUrl:)`

Sends an output to slack.

``` swift
public func sendToSlack(output: Output, webhookUrl: String)
```

### `print(output:)`

Uses the SlackFormatter to format the output and print it.

``` swift
public func print(output: Output)
```

#### Parameters

  - output: The output to print.

### `save(output:timestamp:)`

Saves the current output to the device.

``` swift
public func save(output: Output, timestamp: TimeInterval = Date().timeIntervalSince1970)
```

#### Parameters

  - output: The output to save. The file will be saved as {Infofile path}/SwiftInfo-output.json.
  - timestamp: (Optional) A custom timestamp for the output.
