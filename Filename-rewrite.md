## Useful filename rewrite rules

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