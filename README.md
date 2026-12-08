# WordRef

Word Ref turns the numbered list items of a Word document into bookmarks, and every mention of them in the text into a clickable internal link.

Upload a `.docx` whose requirements are numbered with a custom list format (e.g. `R_TEC_1`, `R_TEC_2`, ...). Word Ref rebuilds the list numbering exactly as Word displays it, adds a bookmark to each list item, and links every occurrence of that label elsewhere in the document to its bookmark. Ctrl+click (Cmd+click on Mac) on a link in Word jumps to the item.

- Runs entirely in the browser: the file is never uploaded anywhere.
- Single self-contained HTML file (HTML, CSS, JavaScript, JSZip and font embedded), works offline.
- Multi-level lists, restarts, start overrides, style-based numbering and split text runs are handled.
- Options: choose which labels to link, whole-word matching, case sensitivity, replace existing links.
- Limitations: only the document body is processed (not headers, footers or notes); labels typed by hand without automatic numbering are not detected.
