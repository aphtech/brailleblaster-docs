## Appendix D: Using BrailleBlaster from the Command Line

BrailleBlaster can be started from a terminal or command prompt. From
the command line you can:

- Open BrailleBlaster with a file already loaded.
- Convert a document to BRF, PEF, or eBraille without using the menus.
- Choose which braille translation (braille profile) to use for a
  conversion.
- Display the BrailleBlaster version or a summary of the available
  commands.

Converting from the command line is useful when you have many files to
convert, or when you want to convert files as part of a script.

### The Command Line Launcher

BrailleBlaster installs two launchers:

- **brailleblaster** starts BrailleBlaster as a normal desktop program.
- **brailleblaster-cli** is for use in a terminal. It shows messages,
  help text, and error messages in the terminal window.

Use **brailleblaster-cli** when typing commands. On Windows the main
**brailleblaster** program does not show any text in the Command Prompt
or PowerShell window, so help, version, and error messages would not be
visible.

**Note:** Where the launchers are installed depends on your operating
system and how BrailleBlaster was installed. If typing
`brailleblaster-cli` gives a "command not found" message, either use the
full path to the launcher or add the folder that contains it to your
`PATH`. All examples in this appendix assume the launcher can be found
by typing `brailleblaster-cli`.

### Command Summary

```text
brailleblaster-cli [-h] [-v] [<input-file>]
brailleblaster-cli export brf      [--braille-profile <profile>] <input-file> <output-file>
brailleblaster-cli export pef      [--braille-profile <profile>] <input-file> <output-file>
brailleblaster-cli export ebraille [--braille-profile <profile>] <input-file> <output-file>
```

| Command or option             | What it does                                                            |
|-------------------------------|-------------------------------------------------------------------------|
| *(no command)*                | Starts BrailleBlaster normally.                                         |
| `<input-file>`                | With no command, opens this file when BrailleBlaster starts.            |
| `-h`, `--help`                | Shows help for the command it follows, then exits.                      |
| `-v`, `--version`             | Shows the BrailleBlaster version, then exits.                           |
| `export brf`                  | Converts a document to a Braille Ready File (BRF).                      |
| `export pef`                  | Converts a document to a Portable Embosser Format file (PEF).           |
| `export ebraille`             | Converts a document to an eBraille file.                                |
| `--braille-profile <profile>` | Sets the braille translation for an export. See Braille Profiles below. |

Command names and option names must be typed in lowercase.

### Getting Help and Version Information

To see the main commands and options:

```text
brailleblaster-cli --help
```

`-h` and `--help` can follow any command to show help for that
command. To list the available export formats:

```text
brailleblaster-cli export --help
```

To see the options for one export format, such as BRF:

```text
brailleblaster-cli export brf --help
```

To display the version:

```text
brailleblaster-cli --version
```

The version is shown on one line with the release number, the build
commit, and the build date, for example:

```text
BrailleBlaster 3.2.5 commit: 1a2b3c4 built: 2026-10-01 14:30:00
```

### Opening a File When BrailleBlaster Starts

Type the name of a file after the launcher name to start BrailleBlaster
with that file open. This works with any file type BrailleBlaster can
open (see {ref}`Opening Files <opening-files>`).

```text
brailleblaster-cli "C:\Users\me\Documents\Chapter 1.docx"
```

```text
brailleblaster-cli ~/books/history.bbz
```

Put quotation marks around a file name that contains spaces.

If the file cannot be found, is a folder, or cannot be read,
BrailleBlaster shows a message explaining the problem and lets you
choose whether to continue without opening the file.

### Converting Files

The `export` command converts a document to braille and saves the
result without opening any BrailleBlaster window or dialog. Type
`export`, then the format (`brf`, `pef`, or `ebraille`), then the file
to convert, then the name of the file to create.

```text
brailleblaster-cli export <format> <input-file> <output-file>
```

- **`<input-file>`** can be any file type BrailleBlaster can open, such
  as BBZ, DOCX, EPUB, HTML, Markdown, or NIMAS XML.
- **`<output-file>`** is the file to create. If a file with this name
  already exists it is **replaced without warning**.

`export` must be followed by a format. Typing `export` on its own shows
an error and a list of the formats.

The document is translated and formatted exactly as it would be if you
opened it in BrailleBlaster, using:

- the braille translation saved in the document, or your default
  translation if the document has none (unless you use
  `--braille-profile`); and
- the page settings saved in the document, or your default page
  settings if the document has none.

Opening a document for conversion does not change it. The input file is
never saved or modified.

Files made with BrailleBlaster 1.x or 2.0 can be converted too.
BrailleBlaster converts them to the current format as it opens them, the
same as when you open them in the editor, but the File converted message
is not shown. See
{ref}`Opening Files from Earlier Versions of BrailleBlaster <opening-older-files>`.

#### Exporting to BRF

```text
brailleblaster-cli export brf <input-file> <output-file>
```

Creates a Braille Ready File, the same as File \> Export \> Save BRF/PEF.

Example:

```text
brailleblaster-cli export brf "Chapter 1.docx" "Chapter 1.brf"
```

#### Exporting to PEF

```text
brailleblaster-cli export pef <input-file> <output-file>
```

Creates a Portable Embosser Format (PEF) file containing all volumes of
the document. The title stored in the PEF is the output file name
without its extension. For example, `science-unit-3.pef` has the title
`science-unit-3`.

Example:

```text
brailleblaster-cli export pef science.bbz science-unit-3.pef
```

#### Exporting to eBraille

```text
brailleblaster-cli export ebraille <input-file> <output-file>
```

Creates an eBraille file, the same as File \> Export to eBraille. Use
the `.ebrl` extension for the output file. The title of the eBraille
file is the output file name without its extension.

Example:

```text
brailleblaster-cli export ebraille novel.epub novel.ebrl
```

### Braille Profiles

By default, an export uses the braille translation saved in the
document, or your default translation from Settings \> Translation
Settings. To choose a different translation for one conversion, add
`--braille-profile` followed by a profile name:

```text
brailleblaster-cli export brf --braille-profile UEB-UNCONTRACTED story.docx story.brf
```

The profile name can be typed before or after the file names. The
following two commands do the same thing:

```text
brailleblaster-cli export pef --braille-profile UEB-PLUS-NEMETH math.bbz math.pef
brailleblaster-cli export pef math.bbz math.pef --braille-profile UEB-PLUS-NEMETH
```

The profile you choose:

- is used only for that conversion;
- takes priority over the translation saved in the document; and
- does not change the input file or your default translation setting.

The following profiles are included with BrailleBlaster. Type the name
exactly as shown, in capital letters.

| Profile name                   | Translation                  |
|--------------------------------|------------------------------|
| `UEB`                          | UEB (contracted)             |
| `UEB-UNCONTRACTED`             | UEB Uncontracted             |
| `UEB-PLUS-NEMETH`              | UEB with Nemeth              |
| `UEB-UNCONTRACTED-PLUS-NEMETH` | UEB Uncontracted with Nemeth |
| `EBAE`                         | EBAE (contracted)            |
| `EBAE-UNCONTRACTED`            | EBAE Uncontracted            |
| `SPANISH-US`                   | Spanish US (uncontracted)    |
| `SPANISH-US-CONTRACTED`        | Spanish US contracted        |
| `CHEROKEE-PLUS-NEMETH`         | Cherokee Plus Nemeth         |

If the profile name is not recognized, nothing is converted and this
message is shown:

```text
No Braille profile of 'UEB-CONTRACTED' exists.
```

### Results and Exit Codes

When a conversion succeeds, nothing is printed and the output file is
created. When it fails, a short message is printed:

| Message                                           | Meaning                                                       |
|---------------------------------------------------|---------------------------------------------------------------|
| `Unable to open file`                             | The input file could not be opened.                           |
| `There was a problem converting your file to BRF` | The BRF could not be created.                                 |
| `Unable to convert to PEF`                        | The PEF could not be created.                                 |
| `Unable to convert file`                          | The eBraille file could not be created.                       |
| `No Braille profile of '<name>' exists.`          | The name given to `--braille-profile` is not a known profile. |

If the input file cannot be found or read, a message explaining the
problem is printed instead.

If the BrailleBlaster license has never been accepted, nothing is
converted and this message is printed:

```text
Start BrailleBlaster once and accept the licence before exporting from the command line.
```

Scripts can check the exit code to find out whether a command worked:

| Exit code | Meaning                                                                                                             |
|-----------|---------------------------------------------------------------------------------------------------------------------|
| `0`       | Success.                                                                                                            |
| `1`       | The file could not be opened or converted, the braille profile was not found, or the license has not been accepted. |
| `2`       | The command was typed incorrectly, such as a missing file name or an unknown option.                                |

When a command is typed incorrectly, BrailleBlaster prints what was
wrong followed by the help for that command.

### Things to Know Before Converting from the Command Line

- **Run BrailleBlaster normally at least once first.** The first time
  BrailleBlaster runs it shows the first-run setup, where you accept the
  license. `export` commands skip the first-run setup. Until the license
  has been accepted, they print a message and do not convert anything.
- **A desktop session is required.** No window is shown during an
  export, but BrailleBlaster loads the same components as it does when
  you open a file normally, so commands must be run while you are logged
  in to a desktop. They do not work over a text-only remote connection.
- **No windows or questions appear.** An export never stops to wait for
  a response. Messages and errors are printed in the terminal and
  written to the BrailleBlaster log.
- **An export does not change your BrailleBlaster setup.** It does not
  ask to save, does not change your saved window sizes, and leaves any
  auto-save recovery for the next time you start BrailleBlaster
  normally.
- **Existing output files are replaced.** Choose output file names
  carefully, especially in scripts.

### Examples

#### Convert One Word Document to BRF

```text
brailleblaster-cli export brf report.docx report.brf
```

#### Convert One File to All Three Formats

```text
brailleblaster-cli export brf lesson.bbz lesson.brf
brailleblaster-cli export pef lesson.bbz lesson.pef
brailleblaster-cli export ebraille lesson.bbz lesson.ebrl
```

#### Make an Uncontracted and a Contracted Copy

```text
brailleblaster-cli export brf --braille-profile UEB-UNCONTRACTED story.docx story-uncontracted.brf
brailleblaster-cli export brf --braille-profile UEB story.docx story-contracted.brf
```

#### Convert Every Word Document in a Folder (Windows PowerShell)

```powershell
Get-ChildItem *.docx | ForEach-Object {
    $out = [System.IO.Path]::ChangeExtension($_.FullName, ".brf")
    brailleblaster-cli export brf $_.FullName $out
    if ($LASTEXITCODE -ne 0) { Write-Warning "Failed: $($_.Name)" }
}
```

#### Convert Every Word Document in a Folder (Windows Command Prompt)

```bat
for %f in (*.docx) do brailleblaster-cli export brf "%f" "%~nf.brf"
```

In a `.bat` file, type `%%f` and `%%~nf` instead of `%f` and `%~nf`.

#### Convert Every EPUB in a Folder to eBraille (macOS or Linux)

```bash
for f in *.epub; do
    brailleblaster-cli export ebraille "$f" "${f%.epub}.ebrl" \
        || echo "Failed: $f" >&2
done
```

#### Convert Spanish Documents to Contracted Spanish BRF (macOS or Linux)

```bash
for f in spanish/*.docx; do
    brailleblaster-cli export brf --braille-profile SPANISH-US-CONTRACTED \
        "$f" "out/$(basename "${f%.docx}").brf"
done
```
