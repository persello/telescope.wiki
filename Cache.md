# Cache

A protocol for defining a caching system of remote images.

``` swift
public protocol Cache 
```

## Requirements

### get(\_:​preferredSize:​completion:​)

Get the `UIImage` of this `URL` from the fastest source.

``` swift
func get(_ imageURL: URL, preferredSize: CGSize?, completion: @escaping (UIImage?, Error?) -> Void)
```

#### Parameters

  - imageURL: The `URL` object to lookup.
  - preferredSize: The preferred `UIImage` size.
  - completion: Completion handler.

### get(\_:​with:​)

Get the edited version of this `URL` identified by the specified tag.

``` swift
func get(_ imageURL: URL, with tag: String) throws -> UIImage
```

#### Parameters

  - imageURL: The `URL` object to consider.
  - tag: The edit tag for looking up the requested image.

### delete(\_:​tag:​)

Deletes the image with specified `URL` and tag from the entire caching system.

``` swift
func delete(_ imageURL: URL, tag: String?) throws
```

#### Parameters

  - imageURL: The original image's `URL`.
  - tag: The specific tagged edit to delete.

### deleteAll()

Deletes all the images from the entire caching system.

``` swift
func deleteAll() throws
```

### refresh(\_:​)

Refreshes the specified image.

``` swift
func refresh(_ imageURL: URL) throws
```

> 

#### Parameters

  - imageURL: The original URL of the image.

### refreshAll()

Refreshes all the original images stored as files.

``` swift
func refreshAll() throws
```

### edit(\_:​new:​saveWith:​)

Saves an edited version of an image with the specified tag.

``` swift
func edit(_ imageURL: URL, new image: UIImage, saveWith tag: String?) throws
```

#### Parameters

  - imageURL: The original image's URL.
  - image: The edited image.
  - tag: The tag to use for saving the edited image. `nil` for original.

### refreshTime

The refresh time interval after the images should be refetched from source.

``` swift
var refreshTime: TimeInterval 
```

### fileCacheFolder

The folder to use for saving the images as cache files and other related files.

``` swift
var fileCacheFolder: URL 
```

### fileFormatPolicy

The policy to use for choosing which format to use when saving an image to a file.

``` swift
var fileFormatPolicy: FileFormatPolicy 
```
