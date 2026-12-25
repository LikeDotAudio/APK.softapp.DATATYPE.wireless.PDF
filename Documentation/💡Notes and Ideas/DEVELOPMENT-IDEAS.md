# Development ideas: DATATYPE.wireless.PDF

Directions that the code and its history show. Planned work lives in the APK.audio roadmap, not here.

## Positions over text order
The parser uses the glyph positions, not the text stream (`SRC/importer/src/lib.rs:6`). This survives wrapped cells such as "G57 -" and "Narrowband". A second report style would need new geometry rules, and new fixtures with them.

## A report with no header is an error
An empty table looks like success. The code refuses a PDF with no header row (`SRC/importer/src/lib.rs:25`).

## One result type across formats
The PDF worker reuses the SOUNDbase record so one panel table serves both. The panel routes a `.pdf` to this worker and a `.csv` to `wireless_soundbase`.

## A worker is a job, not a service
The worker holds no file and serves no path. A caller sends bytes and gets a document (`SRC/src/lib.rs:51`). The same parser therefore runs from a panel, a script or a test. The runner supplies session, resubscribe, busy answer and self test (ROAD-3472 is cited at `SRC/src/lib.rs:103`).

## A plan becomes presence
An imported file is turned into carriers on the same tree that radios use (ROAD-3519, `SRC/src/carriers.rs:4`). A reader that knows one radio then knows a planned one. The status stays `discovered`, so a plan never looks like a unit that answered.
