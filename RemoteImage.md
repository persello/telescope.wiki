# RemoteImage

Represents an image that is loaded from a remote resource path.

``` swift
public class RemoteImage
```

## Properties

### `cache`

The local caching system for this instance of `RemoteImage`.

``` swift
var cache: Cache = TelescopeImageCache.shared
```

## Methods

### `preload()`

Preloads the image right now.

``` swift
public func preload() throws -> RemoteImage
```

#### Throws

Errors coming from the caching system. Depends on the system chosen.

#### Returns

This `RemoteImage` instance, but preloaded.

### `image()`

Returns the enclosed image, getting it from the nearest source.

``` swift
public func image() throws -> UIImage?
```

#### Throws

Errors coming from the caching system. Depends on the system chosen.

#### Returns

An optional image.
