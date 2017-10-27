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