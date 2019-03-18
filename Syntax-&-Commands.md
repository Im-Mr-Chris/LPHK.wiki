### Headers
Headers are commands that start with `@` and go on the first line of a script. They are used to put the scripting engine into different "modes", allowing you to do some interesting things.

#### The `@ASYNC` Header
There is one exception to the scheduling system. If the script has the `@ASYNC` header, it will run in the background and will not interact with the other scripts. It can still be prematurely killed by tapping the button. If this is used, it must be on the very first line.

#### The `@SIMPLE` Header
This is a quick way to bind a controller button to a simple keypress of (argument 1). This has the equivilant code to:
```
@ASYNC
PRESS (argument 1)
WAIT_UNPRESSED
RELEASE (argument 1)
```
If this is used, all other lines in the file must either be whitespace or comments. In addition, it must be on the very first line.

### Comments
Any line that starts with a dash `-` will be considered a comment, and will be ignored by the syntax validator/script parser. If a header is used, a comment cannot come before the header, as those must be on the first line, always.

### Commands List
Commands follow the format: `COMMAND arg1 arg2 ...`. Scripts are just a text file with newlines seperating commands.

* **Utility**
  * `DELAY`
    * Delays the script for (argument 1) seconds.
  * `GOTO_LABEL`
    * Goto label (argument 1).
  * `IF_PRESSED_GOTO_LABEL`
    * If the button the script is bound to is pressed, goto label (argument 1).
  * `IF_PRESSED_REPEAT_LABEL`
    * If the button the script is bound to is pressed, goto label (argument 1) a maximum of (argument 2) times.
  * `IF_UNPRESSED_GOTO_LABEL`
    * If the button the script is bound to is not pressed, goto label (argument 1).
  * `IF_UNPRESSED_REPEAT_LABEL`
    * If the button the script is bound to is not pressed, goto label (argument 1) a maximum of (argument 2) times.
  * `LABEL`
    * Sets a label named (argument 1) for use with the `*GOTO_LABEL` commands.
  * `OPEN`
    * Opens the file or folder (argument 1).
  * `REPEAT_LABEL`
    * Goto label (argument 1) a maximum of (argument 2) times.
  * `RESET_REPEATS`
    * Reset the counter on all repeats. (no arguments)
  * `SOUND`
    * Play a sound named (argument 1) inside the `user_sounds/` folder.
      * Supports `.wav`, `.flac`, and `.ogg` only.
    * If (argument 2) supplied, set volume to (argument 2).
      * Range is 0 to 100
  * `WAIT_UNPRESSED`
    * Waits until the button the script is bound to is unpressed. (no arguments)
  * `WEB`
    * Open website (argument 1) in default browser.
  * `WEB_NEW`
    * Open website (argument 1) in default browser, try new window.
* **Keypresses**
  * `PRESS`
    * Presses the key (argument 1).
      * See valid key names below.
  * `RELEASE`
    * Releases the key (argument 1).
      * See valid key names below.
  * `RELEASE_ALL`
    * Releases all pressed keys, including those pressed by other scripts. (no arguments)
  * `STRING`
    * Types whatever text comes after it.
  * `TAP`
    * Taps the key (argument 1).
      * See valid key names below.
    * If (argument 2) supplied, tap (argument 2) number of times.
    * If (argument 3) supplied,  delay (argument 3) seconds before releasing each time.
* **Mouse Movement**
  * `M_LINE`
    * Move the mouse in a line from absolute point (argument 1),(argument 2) to absolute point (argument 3),(argument 4).
    * If (argument 5) supplied, delay (argument 5) milliseconds between each step.
    * If (argument 6) supplied, move (argument 6) pixels per step.
      * If not supplied, assumed to be 1
  * `M_LINE_MOVE`
    * Move the mouse cursor in a line (argument 1) horizontally and (argument 2) vertically, relative to current position
    * If (argument 3) supplied, delay (argument 3) milliseconds between each step.
    * If (argument 4) supplied, move (argument 4) pixels per step.
      * If not supplied, assumed to be 1
  * `M_LINE_SET`
    * Move the mouse cursor in a line to absolute point (argument 1),(argument 2)
    * If (argument 3) supplied, delay (argument 3) milliseconds between each step.
    * If (argument 4) supplied, move (argument 4) pixels per step.
      * If not supplied, assumed to be 1
  * `M_MOVE`
    * Moves the mouse cursor (argument 1) horizontally and (argument 2) vertically, relative to current position.
  * `M_RECALL`
    * Sets the mouse position to the last location stored with `M_STORE`.
      * Will not do anything if `M_STORE` has not been called in that script.
  * `M_RECALL_LINE`
    * Move the mouse cursor in a line to the last location stored with `M_STORE`.
      * Will not do anything if `M_STORE` has not been called in that script.
    * If (argument 1) supplied, delay (argument 1) milliseconds between each step.
    * If (argument 2) supplied, move (argument 2) pixels per step.
      * If not supplied, assumed to be 1
  * `M_SCROLL`
    * Scrolls the mouse vertically by (argument 1).
    * If (argument 2) supplied, scroll horizontally by (argument 2).
  * `M_SET`
    * Sets the absolute cursor posistion to (argument 1) horizontal and (argument 2) vertical.
  * `M_STORE`
    * Stores the current mouse position for use with the `M_RECALL*` commands.

For the `PRESS`, `RELEASE`, and `TAP` commands, all single character non-whitespace keys and the following key names are allowed:
* `alt`
* `alt_gr`
* `backspace`
* `caps_lock`
* `cmd`
* `crtl`
* `delete`
* `down`
* `end`
* `enter`
* `esc`
* `f1` - `f24`
* `home`
* `insert`
* `left`
* `menu`
* `mouse_left`
* `mouse_middle`
* `mouse_right`
* `mute`
* `next_track`
* `num_lock`
* `page_down`
* `page_up`
* `pause`
* `play_pause`
* `prev_track`
* `print_screen`
* `right`
* `scroll_lock`
* `shift`
* `shift_r`
* `space`
* `tab`
* `up`
* `vol_down`
* `vol_up`

For all commands, the arguments cannot contain the following strings, as they are reserved for the LPHKlayout file format:
* `LPHK_BUTTON_SEP`
* `LPHK_ENTRY_SEP`
* `LPHK_NEWLINE_REP`