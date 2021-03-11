# TImage

A remote image in the form of a SwiftUI `View`.

``` swift
@available(iOS 14.0, macOS 11, tvOS 14.0, *) public struct TImage: View
```

## Inheritance

`View`

## Initializers

### `init(_:)`

Creates a new instance of a Telescope `TImage`.

``` swift
public init(_ remoteImage: RemoteImage?)
```

#### Parameters

  - remoteImage: The remote image reference.

## Properties

### `body`

The content and behavior of the view.

``` swift
var body: some View
```

## Methods

### `resizable()`

``` swift
public func resizable() -> TImage
```
