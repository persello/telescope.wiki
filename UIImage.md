# Extensions on UIImage

## Methods

### `isTransparent()`

Tells whether an image has transparent parts or not.

``` swift
public func isTransparent() -> Bool 
```

#### Returns

Returns `true` if the image has an available alpha channel, `false` otherwise.

### `scaleWith(newSize:)`

``` swift
public func scaleWith(newSize size: CGSize) -> UIImage? 
```
