**NOTE**: the following list is **not** up-to-date.

The table below contains the list of the escape sequences currently
supported by Tilck's console. It's a strict subset of the sequences
supported by the Linux console.

See https://en.wikipedia.org/wiki/ANSI_escape_code for a detailed
explanation for each one of them.

  Sequence        | Meaning
------------------|-----------------------------------------------------
   ESC [          | CSI - Control Sequence Introducer
   ESC c          | RIS – Reset to Initial State
   CSI *n* A      | CUU – Cursor Up
   CSI *n* B      | CUD – Cursor Down
   CSI *n* C      | CUF – Cursor Forward
   CSI *n* D      | CUB – Cursor Backward
   CSI *n* E      | CNL – Cursor Next Line
   CSI *n* F      | CPL – Cursor Previous Line
   CSI *n* G      | CHA – Cursor Horizontal Absolute
   CSI *n*;*m* H  | CUP – Cursor Position
   CSI *n* J      | ED – Erase in Display
   CSI *n* K      | EL – Erase in Line
   CSI *n* S      | SU – Scroll Up
   CSI *n* T      | SD – Scroll Down
   CSI *n*;*m* f  | HVP – Horizontal Vertical Position (same as CUP)
   CSI *n* m      | SGR – Select Graphic Rendition (n = param)
   CSI s          | SCP – Save Cursor Position
   CSI u          | RCP – Restore Cursor Position
   CSI *n* d      | Move cursor to row *n*, same column
   CSI *n* `      | Move cursor to column *n*, same row
   ESC (0         | Use default translation table for character set G0
   ESC (B         | Use gfx translation table for character set G0
   ESC )0         | Use default translation table for character set G1
   ESC )B         | Use gfx translation table for character set G1
   \016           | Shift-out: switch to character set G1
   \017           | Shift-in: switch to character set G0 (default)
   CSI ? 25 h     | DECTCEM Shows the cursor
   CSI ? 25 l     | DECTCEM Hides the cursor
   ESC D          | IND - Linefeed
   ESC M          | RI - Reverse linefeed

List of supported *n* parameters for the SGR command:

  n   | Meaning
-----:|------------------------------------------ 
  0   | Reset attributes
  1   | Bright/Bold
  7   | Reverse video (swap fg/bg colors)
 30   | Set foreground color: black
 31   | Set foreground color: red
 32   | Set foreground color: green
 33   | Set foreground color: yellow [= brown]
 34   | Set foreground color: blue
 35   | Set foreground color: magenta
 36   | Set foreground color: cyan
 37   | Set foreground color: white [= light grey]
 40   | Set background color: black
 41   | Set background color: red
 42   | Set background color: green
 43   | Set background color: yellow [= brown]
 44   | Set background color: blue
 45   | Set background color: magenta
 46   | Set background color: cyan
 47   | Set background color: white [= light grey]
 90   | Set foreground color: *bright* black [= dark grey]
 91   | Set foreground color: *bright* red
 92   | Set foreground color: *bright* green
 93   | Set foreground color: *bright* yellow
 94   | Set foreground color: *bright* blue
 95   | Set foreground color: *bright* magenta
 96   | Set foreground color: *bright* cyan
 97   | Set foreground color: *bright* white
100   | Set background color: *bright* black [= dark grey]
101   | Set background color: *bright* red
102   | Set background color: *bright* green
103   | Set background color: *bright* yellow
104   | Set background color: *bright* blue
105   | Set background color: *bright* magenta
106   | Set background color: *bright* cyan
107   | Set background color: *bright* white





