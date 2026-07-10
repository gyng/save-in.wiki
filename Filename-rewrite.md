#### X (Twitter) `/media` images
```sass
// Fix X (Twitter) media extensions
// https://pbs.twimg.com/media/D7daES-XoAAPyoA?format=jpg&name=large > D7daES-XoAAPyoA.jpg
sourceurl: pbs.twimg.com/media/(.*)\?.*format=(.*)&.*
capture: sourceurl
into: :$1:.:$2:
```

#### X (Twitter) `:large` images
```sass
// Remove :large from X (Twitter) images
filename: (.*)(:|_)large
sourceurl: pbs.twimg.com
capture: filename
into: :$1:
```

#### Add ISO date to filenames
```sass
// Add ISO date to filenames
filename: .*
into: :isodate:_:filename:
```

#### Route into a folder without renaming (trailing slash)
End `into:` with a `/` to route into a folder and keep the file's own name —
the server's `Content-Disposition`/MIME name where available (v4+). Handy when
you only want to sort by destination, not rename.
```sass
// All PDFs → a pdfs/ folder, keeping each file's real name
fileext: pdf
into: pdfs/
```

#### Note: extensionless downloads
Since v4, an extensionless download (e.g. a CDN URL with no `.ext`) automatically
gets an extension from the server's `Content-Type` — you no longer need a rule
just to add `.jpg`/`.mp4`. Toggle it under More Options → Filenames.

#### Add jpg and mp4 extensions to images and videos without extensions in filename
```sass
// Matches images with no dot extension in filename
filename: ^[^\.]+[^\.]{0,5}$
mediatype: image
into: :filename:.jpg

// Matches videos with no dot extension in filename
filename: ^[^\.]+[^\.]{0,5}$
mediatype: video
into: :filename:.mp4
```
#### Add html extension to all page saves
```sass
// Add .html extension to pages
context: page
into: :filename:.html
```