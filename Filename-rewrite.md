#### Twitter `:large` images
```
// Remove :large from Twitter images
filename: (.*)(:|_)large
sourceurl: pbs.twimg.com
capture: filename
into: :$1:
```

#### Add ISO date to filenames
```
// Add ISO date to filenames
filename: .*
into: :isodate:_:filename:
```

#### Add jpg and mp4 extensions to images and videos without extensions in filename
```
// Matches images with no dot extension in filename
filename: ^[^\.]+[^\.]{0,5}$
mediatype: image
into: :filename:.jpg

// Matches videos with no dot extension in filename
filename: ^[^\.]+[^\.]{0,5}$
mediatype: video
into: :filename:.mp4
```

## Migrating to the new syntax

Replace existing rules with matchers. If you are using capture groups (`:$1:`) you need to add a capture clause.

```
cat.jpg               filename: cat.jpg
:date:            >   into: :date:
pbs.twimg.com         sourceurl: pbs.twimg.com
                      capture: filename
```

Chrome users: the replacement character (previously `-`) is now user-configured and defaults to `_`.

## 1.6

The filename rewrite feature is still experimental.

Make sure the rules work on both Firefox and Chrome!

#### Twitter `:large` images
```
(.*)(:|-)large
:$1:
pbs.twimg.com
```

#### Add ISO date to filename
```
.*
:isodate:_:filename:
```

#### Renaming page selections (blobs)

Firefox
```
.{8}-.{4}-.{4}-.{12}
:pageurl:.txt
```

Chrome
```
.{8}-.{4}-.{4}-.{12}.txt
:pageurl:.txt
```