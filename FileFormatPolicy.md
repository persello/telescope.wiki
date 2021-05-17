# FileFormatPolicy

A policy for choosing the best file format when storing images in the file cache.

``` swift
public enum FileFormatPolicy 
```

## Enumeration Cases

### `alwaysPNG`

Always store images as PNG (more memory and storage use).

``` swift
case alwaysPNG
```

### `PNGWhenTransparent`

Only store images in PNG format when they have an alpha channel, otherwise use JPG.

``` swift
case PNGWhenTransparent(jpgQuality: CGFloat)
```

#### Parameters

  - jpgQuality: The compression quality of the image when stored to JPG.

### `alwaysJPG`

Always store images as JPG.

``` swift
case alwaysJPG(jpgQuality: CGFloat)
```

> 

#### Parameters

  - jpgQuality: The compression quality of the stored image.
