Complete overview of all commands:
https://vim.rtorr.com/

## Basics
### Movement
**{ H }** = naar links
**{ K }** = Omhoog
**{ J }** = Omlaag
**{ I }** = naar Rechts

### How to quit
Exit Vim (normal mode): **{ :q }**
Exit vim without saving: **{ :q! }**

### Basic text edition
**{ X }** = Verwijderd het geselecteerde symbool

**{ I }** = Voeg tekst toe aan de **linker** kant van de selector.

**{ A }** = Voeg tekst toe aan de **rechter** kant van de selector.


## Mode: Normal
default mode when no other is entered. Can always return to by mashing **{ esc }**

### Special commands
- **{ : }** - Allows for special commands.

- **{ ! }** - Allows for normal terminal commands through the VIM enviroment
	- Example: ":!ls" of ":!sudo rm -rf \*"

- **{ W }** (write) - Writes file to disk
- **{ Q }** (quit) - quits the current document

- **{ s }** (substitute) - Changes the characters in old, to the characters in new. Can be given various modifiers, all of which can be mixed and matched. Without it will change the first found string that matches new, and stop.
	- **format:** :s/old/new/mod

- **{ r }** - reads the the given thing and imports it into the document. Think reading an text file.
	- Can be combined with **{ ! }** to import the results of commands. Think ":r !ls", which will import a what is in the current directory.
	- Can use { FILENAME } to import a file.

#### Command modifiers
- **?s?** - Replace ? with line numbers. Will make the command function in the given range.
- **%s** – Will make the command function over the whole file.
- **/g** (global) - substitutes over the entire line
- **/c** - gives a prompt on whether to substitute or not.
- **!** - Forces the command to go through. Think quitting without saving. Needs to be added at the end of the command.

### Keyboard shortcuts
#### Deletion
- **{ d }** (delete) - Deletes the added motion. Will not function without motion. Typing {dd} deletes a full line.

- **{ $ }** (line) - Deletes the whole line after the selector. Stops at the next line break.

- **{ u }** (undo) - Undoes n actions, with the default being one. Can also be typed as capital which undoes a whole line of smaller changes.

- **{ p }** (paste) - Deletions are stored in memory. Pressing P will paste the stored line BELOW the cursor, or the stored text ON the cursor.

	- Works with both deletion, and selection **{ y }**

#### Replacement
- { R } (replace) - Replaces the highlit character. The cursor needs to be ON the character to replace it.
- **{ shift } + { r }** - Starts the **{ R }** replace mode until **{ esc }** is pressed.
- **{ C }** (Change) - Works with **{ w }**, **{ e }** and **{ $ }**. Moves to insertion mode and deletes according to the modifier so you can change what was typed.

#### Quick file navigation
- **{ Shift } + { g }** - Moves you to the end of the file
- **{ g } + { g }** - Moves you to the start of the file
- **{ n } + { shift } + { g }** - Moves you to the n'th line in the file.
- **{ n } + { g }** - Moves you n lines down.

- **{ / }** or **{ ? }** (search) - When **{ / }** is typed, you can fill in the word to search for. It'll scan the document from the current selected point, DOWN.  
    An alternative is **{ ? }**. This searched from the current selected point UPWARD.

- **{ n }** - Repeats the last search downward.
- **{ shift }** + **{ n }** - Repeats the last search upward.
These commands moves you to the start of the first found word.

- **{ % }** - Finds the matching bracket type. Works for \[, {, ( and ), }, ].
- **{ Ctrl } + { o }** - Moves backwards through the action history to show you where actions where taken.
- **{ ctrl } + { i }** - Moves forwards through the action history to show you where actions where taken.

#### Motions:
- **{ - }** - Line up
- **{ + }** - Line Down
- **{ = }** - Equalise indentation. If a number is provided it will indent by that amount.
- **{ w }** (word) - Moves to the start of the n'th word. When deleting it deletes the whole word.
- **{ e }** (end-of-word) - Moves to the end of the n'th word. When deleting it deletes untill the start of the new word, leaving the first letter untouched.

Most command shown here can be preceded by a number to either do it x times, or do an appropriate action x steps.

### Mode: Insert

- allows you to type and add characters. Can be entered using **{ a }** and **{ i }**
- **{ a }** (append) - Starts insert mode after the selected character.
- **{ shift } + { a }** - Starts insert mode at the END of the current line.
- **{ i }** (insert) - Starts insert mode before the current selected character.
- **{ shift } + { I }** - Starts insert mode at the START of the current line.
- **{ o }** - Starts insert mode on the line after the currently selected one.

### Mode: Visual

- Entered by typing **{ v }** in normal mode.

- **{ : }** - Allows you to use the special menu with the selected test. Using e.g. **{ w }** after this will write the selected test to an external file.
- **{ y }** - "yanks" the selection to memory, allowing you to copy and paste tekst.


## Better VIM
For better vim settings do the following:

1. Start editing the following file:
	- $VIM/_vimrc

2. When in vim, read the example files.
	- :r $VIMRUNTIME/vimrc_example.vim

3. Then save the new document. The document name will cause it to run every time VIM is started.