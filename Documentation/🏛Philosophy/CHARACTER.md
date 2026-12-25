# Character: DATATYPE.wireless.PDF

The code is small and careful. It would rather say nothing than say something the file did not say.

## It anchors on the one thing it trusts
"SO A ROW IS ANCHORED ON ITS FREQUENCY." (`SRC/importer/src/lib.rs:17`) A PDF has no table. It has glyphs at positions, so the parser rebuilds the table around the number.

## A scar in the title block
The running title above the Frequency column, "All Your Friends 2025", must never become a row (`SRC/importer/src/lib.rs:22`). The font size filter is the reason it does not.

## The stub that says it is a stub
The Python edge "Must not: return `MARKER_HEADERS, []`" (`IMPORT.file.PDF/Entry.py:11`). It once imported a module under a disabled name while `status()` reported "Running with Rust Engine" (`IMPORT.file.PDF/Entry.py:20`).

## The family voice
The carrier code is the same in all five wireless workers. It says "THE SAME PATH PLUGIN.WIFI TAKES." (`SRC/src/carriers.rs:11`) A file import and a live radio scan speak one tree. It also says "Nothing here is guessed" (`SRC/src/carriers.rs:65`).
