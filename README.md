# Draw on HTML

Circle, underline, highlight and add notes with your mouse right on an HTML report, then save an HTML file with your marks already in it.

The whole tool is one file, `draw-on-html.html`. There is nothing to install, it works offline, and it never uploads your reports.

## How to use

1. Download `draw-on-html.html` and open it in Chrome or Edge.
2. Drag an HTML report into it, or click **Choose an HTML file**.
3. Pick a tool and draw.
4. Click **Save** to create a new copy with your marks. The original file is left as it is, unless you choose to overwrite it.

Anyone who opens the saved copy in a browser sees your marks, along with a button to hide or show them. To keep drawing, open that copy in the tool again.

## Tools and shortcuts

| Tool | Key | Notes |
| --- | --- | --- |
| Pointer | V | Select and move marks; double-click a note to edit it |
| Circle | O | Hold Shift for a perfect circle |
| Pen | P | Draw freehand |
| Highlight | H | Drag over text to highlight it, or over an image to highlight freehand |
| Line | L | Hold Shift to snap to 45° angles |
| Box | R | Hold Shift for a square |
| Arrow | A | Drag from the tail to the tip |
| Note | N | Click where you want the note, then type |
| Eraser | E | Click or drag across marks to remove them |

Undo: Ctrl+Z. Redo: Ctrl+Y. Save: Ctrl+S. Delete the selected mark: Delete.

## Good to know

- If a report uses images or CSS stored in separate files, put the tool in the same folder as the report and open it from there.
- Tested in Chrome. Not yet tested in Edge or Firefox.

## How it works

Each mark is anchored to the text or element beneath it instead of to page coordinates, so it stays in place when the window is resized or the report is printed to PDF. Saving keeps the original report content unchanged and only adds the marks and the code that displays them to the end of the file.
