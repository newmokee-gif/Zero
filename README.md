# Zero OS · Zero · Ezero

An experimental operating system, an original self-hosted language and compiler,
and an easier language built on Zero. Project implementations are written in
**Zero or Ezero**, with original internal formats and tools.

**License: GNU GPL version 3 only (GPL-3.0-only).** The project owner has licensed
the original project source and distributed programs under GPLv3. See [LICENSE](LICENSE).
The official license text is also available in our own [LICENSE.ztext](LICENSE.ztext).

## Download

Use the [release page](https://github.com/newmokee-gif/Zero/releases/tag/v0.23.0-preview.1)
for the system image, native Linux/Windows kits, guest programs and complete
corresponding source. The release is a preview, not a production-ready system.

| Download | Purpose |
| --- | --- |
| `zero-os-0.23.zmedia` | Own system-media container, written with Zero Flash |
| `zero-os-0.23.iso` | BIOS/UEFI optical compatibility image for a virtual machine |
| `zero-native-linux-x64-0.23.zpack` | All native Linux programs, Zero/Ezero compilers and libraries |
| `zero-native-windows-x64-0.23.zpack` | All native Windows programs, Zero/Ezero compilers and libraries |
| `zero-programs-0.23.zpack` | Guest compiler/reader applications and UEFI utilities |
| `zero-source-0.23-preview.zpack` | Complete corresponding source, seed and own tests |
| `zero-archive` / `zero-archive.exe` | Standalone original unpacker for the `.zpack` downloads |
| `zero-text` / `zero-text.exe` | Standalone original reader for `.ztext` documentation |

On Linux, make the downloaded unpacker executable. Extract into a **new single
directory name in the current directory**, preserving its `lib` subdirectory:

```console
chmod +x zero-archive
./zero-archive read zero-native-linux-x64-0.23.zpack zero-tools
cd zero-tools
./zero-text read README.ztext
./zero examples/hello.zero hello
./hello
./ezero examples/hello.ezero easy-hello
./easy-hello
```

On Windows, use the corresponding `.exe` programs and Windows kit:

```console
zero-archive.exe read zero-native-windows-x64-0.23.zpack zero-tools
cd zero-tools
zero-text.exe read README.ztext
zero.exe examples/hello.zero hello.exe
hello.exe
ezero.exe examples/hello.ezero easy-hello.exe
easy-hello.exe
```

The packaged `zero` is a file-to-file compiler CLI. The `zero` emitted by a raw
project build is a different entry point that reads source from standard input;
the kits include it separately as `zero-native-compiler` (`.exe` on Windows).
Keep the companion libraries together with the packaged compilers.

## Current scope

The system has original x86 BIOS/UEFI32/64 boot paths, a monolithic kernel,
terminal and bounded disk files, bundled Zero/Ezero compilers, a graphical
desktop, an editor and a bounded HTTP text reader. The media tools use the own
`.zmedia`, `.zpack`, `.ztext` and `.zpix` formats and original implementations.

The **Zero Web preview** is a Linux/Windows local-document viewer with
an HTML tree, a CSS subset, a bounded JavaScript interpreter, own pixel renderer
and a native window. Run `zero-web demo.ztext` inside the native kit. It is not
yet installed into the running Zero OS kernel. The guest includes its own HTTP text reader.

Version 0.16 adds `zero-web --about`, a built-in graphical capabilities page,
and headless `--help` / `--capabilities`. The original diagnostic document at
`browser/engine/capabilities-demo.ztext` exercises CSS priority, hidden elements,
line breaks and script text replacement.

The new `zero-inspect FILE` prints a header card for Ztext, Zpix, Zpack, Zmedia
and Zero applications. It detects signatures independently of extensions,
reads at most 4096 bytes, checks header/length consistency and never executes
or extracts input. Payload integrity is explicitly **not checked** by this card;
use the respective format verifier for that. Both additions are native tools,
not new guest OS features.

Version 0.17 adds `zero-picture-diff FIRST.zpix SECOND.zpix THRESHOLD NEW.zpix`.
It validates both images and writes an absolute RGB difference map, treating
a pixel as changed when its largest channel difference exceeds the threshold
(0–255). It reports counts and the location of differences. Output creation
preserves existing files; images must have the same dimensions.

Native Zero Studio now compares an opened file against its original bytes
before saving. Detected external changes or read failures preserve both the
disk file and unsaved buffer. Save As never replaces an existing destination.
The final check and rename are separate operations: this is not a filesystem
lock or a guarantee against every concurrent writer. Windows saves use Unicode
paths; Windows F5 currently requires an ASCII source path. Use the native
compiler CLI for Unicode build paths.

Version 0.18 adds four native tools. Commands and worked examples are in
[tools](tools).

| Command | What it shows |
| --- | --- |
| `zero-build-sizes OLD_BUILD NEW_BUILD` | Size changes grouped by source module |
| `zero-size-bands FOLDER` | Distribution of immediate files by size |
| `zero-column-sort INPUT.ztext FIRST LAST NEW.ztext` | Stable ordering by one-based Unicode columns |
| `zero-text-patterns period LINE` | Shortest repeating unit. The same tool traces search and maps palindromes |

In native Zero Studio, **F6** highlights the token at the caret and opens
the stack of syntax constructs. **F7** pages through a deep stack. The
[Ezero examples](ezero/examples/catalogue) include an island editor that
measures coastline, a clock accuracy trainer and a printable riddle wheel.

Version 0.19 adds numbered lines to the **guest terminal**. Use `read note #`
to see the numbers, then `read note 2-4` to show lines 2 through 4. It works
on ordinary guest text files and validated Ztext files on supported volumes.

The native kits include the following new commands and examples.

| Command | Result |
| --- | --- |
| `zero-duplicates FOLDER` | Group files by byte-for-byte identity |
| `zero-archive read backup.zpack recovered chapters/one` | Restore the selected folder into a new directory |
| `zero-archive check-files backup.zpack recovered chapters/one` | Count missing, different and unreadable archived members |
| `zero-column-sort in.ztext 1 2 5 8 ordered.ztext` | Sort by columns 1–2, then 5–8, preserving ties |
| `zero-text-patterns edits FIRST SECOND` | List a shortest sequence of insertions and deletions. Use `table` for prefix distances or `common` for the longest shared contiguous text |
| `apps/units 1 m + 25 cm` | Print `1.25 m` |
| `apps/fractions 1 6 add 1 3` | Print `1/2` |

In **0.20**, the guest shell compiles Ezero source directly from a disk
file. Use `GO B:|` and then `run units.ezero` for a source on a supported ext4
volume. The calculator reads `units.in` from the active drive. The command
accepts ASCII Ezero source files up to 8192 bytes. The shipped ISO and USB
image for that release display `ZERO OS 0.20.0` at startup. Full calculator inputs and the
format of `fractions.in` are in [the math guide](ezero/examples/catalogue/math.ztext).

In native Zero Studio, **Ctrl+G** jumps to a one-based logical line. The
header shows the character position and the screen column separately, so
tabs and wrapping stay visible. The new native programs include these examples.

| Command | Result |
| --- | --- |
| `zero-rename-preview drawings .zpix 'frame-{n}.zpix'` | Show proposed names in order and report collisions before any change |
| `zero-word-lab anagrams "её" ёлка елка лаке` | Group anagrams with user-specified letter equivalences |
| `zero-word-lab merge 2 ant eel bee cat` | Trace where each word comes from while merging two sorted lists |
| `zero-word-lab save case.ztext "Matches never overlap" aaaaa aaa 1` | Save the predicted and observed match counts in a new Ztext record |
| `apps/sort-cards print` | Print a real sorting trace showing equal surnames, comparisons and exchanges |

### Version 0.21

On the guest terminal, `search B:|paper? size 5 modified 2025-01-01` finds
five-byte files whose modification time falls on that UTC date. Both filters
work independently or together on supported ext4 volumes. ZeroFS supports
size filtering. Its current on-disk format carries no modification time.
[Guest checks](verification/catalogue-search-0.21.ztext)

The following programs ship with both native kits.

| Try it | Result |
| --- | --- |
| `zero-web browser/engine/button-demo.ztext` | Click **Add one** twice to change the count from 0 to 2 in the window |
| `zero-web --color browser/engine/css-inspect-demo.ztext swatch` | Inspect a local element's computed color and the winning CSS declaration |
| `zero-web --rules browser/engine/css-inspect-demo.ztext` | See how many elements each supported CSS rule matches and where it wins |
| `zero-notes follow routes stops` in `examples/notebook` | Follow a note link even after renaming the target file. The target shows its backlinks |
| `zero-picture-atlas pack 256 icons first.zpix second.zpix` | Put two images in a new atlas with a one-based rectangle map. Use `unpack` to extract the original pixels |

The Ezero [recipe book](ezero/examples/catalogue/recipe.ztext) adjusts
fractional ingredients to a new number of servings. The [spending planner](ezero/examples/catalogue/spending.ztext)
checks the monthly total of purchases, split categories and refunds against
the amount you expect, down to one cent. Both applications also run from
source with `run recipe.ezero` and `run spending.ezero` inside Zero OS.

### Version 0.22

In the guest, `search B:|doc* depth 3` lists matching files from the root
and the next two levels. Supported ext4 volumes accept depths from 1 to 8,
including combinations with the size and UTC date filters. Results include
relative paths so like-named files remain distinguishable. [Guest tests](verification/catalogue-depth-0.22.ztext)

| Try it | Result |
| --- | --- |
| `zero-web browser/engine/guide-start.ztext` | Press End, click **Read the next chapter**, then press Backspace to return to the same paragraph |
| `zero-revisions show examples/revisions/first.ztext examples/revisions/second.ztext` | Read paragraphs side by side. Use `take` with base and donor paragraph numbers to save a new edition |
| `zero-text rotate-cw tools/text-grid-sample.ztext 1 2 2 4 cw.ztext` | Turn the selected rectangle clockwise. The reader can also copy a diagonal or mark every third cell |

The [weekly menu application](ezero/examples/catalogue/market-week.ztext)
checks meals against pantry quantities and organizes the shopping list by
store department. The [package price comparison](ezero/examples/catalogue/price-tags.ztext)
ranks offers by the exact price per kilogram and shows ties. Both are Ezero
programs for the guest, Linux and Windows.

### Version 0.23

In the guest, `create dir B:|books|notes` creates the missing components of
a branch on the supported writable ext4 profile. Repeating the command for
an existing branch preserves its contents. Up to eight components of 1 to
31 ASCII characters are supported. If writing is interrupted, the volume
can require an offline ext4 repair. The tested recovery used external
`e2fsck`. [Guest acceptance checks](verification/catalogue-mkdir-0.23.ztext)

| Try it | Result |
| --- | --- |
| `zero-web browser/engine/responsive-demo.ztext` | Resize the window. Two cards become a single column and the wrapped link remains clickable |
| `zero-export-paths examples/export-list.ztext "D:\|Saved" 35 utf16` | Preview which selected names exceed the target's full path length |
| `zero-archive verify FILE.zpack` | For damaged file contents, show the archived member name before extracting |
| `zero-text number-column`, `align-comma`, `fill-down`, `trim-after` | Number selected rows, align decimal commas, fill cells down or trim trailing spaces beyond a chosen column |

The [Ezero spreadsheet](ezero/examples/catalogue/sheet.ztext) recalculates
integer formulas, marks cycles in the affected cells and compares two
saved parameter scenarios. The [photo exhibition](ezero/examples/catalogue/photo-show.ztext)
gives each print a permanent display number. Questions stay attached to the
number after removal. A print marked for exchange becomes available when
the exhibition closes. Both programs run on Zero OS, Linux and Windows.

The browser was exercised in actual Linux windows and with the Windows PE
under Wine. The full frames were captured from both hosts and their RGB
bytes matched. [1920×1080 Zpix](distributions/zero-web-0.23-1080p.zpix)
· [421×481 Zpix](distributions/zero-web-0.23-narrow.zpix)
· [Layout checks](verification/catalogue-layout-0.23.ztext)

The fixed 28 November snapshot contains **85,148 entries in 86 documents**.
**70 entries** have verified implementations and **85,078** await full
acceptance. Entries 1–4 and 8 in the browser section have passed their
catalogue examples. [Catalogue ledger](IDEAS.ztext)
· [Current verification](verification/catalogue-0.23.ztext) · [Release passport](verification/release-passport-0.23.ztext)

This is **not** a complete Chromium rewrite or an all-sites browser. The new
engine has no URL fetching, TLS/HTTPS, complete HTML5/ECMAScript, full CSS Flexbox or Grid,
external scripts/styles or multimedia. It uses an ASCII bitmap font. Website
server-side Python does not require a Python interpreter in the browser; no
Python implementation or runtime is shipped in this project.

Full physical Wi-Fi support, general Btrfs/NTFS/ext4 read/write, process isolation,
SMP and broad hardware compatibility must not be inferred from plans or historical
notes. Current limitations are documented in `WORKSTATE.ztext` and module docs.

## Build and verify

From a native kit, the original builder consumes this repository and writes a
new output directory:

```console
zero-build PROJECT_DIRECTORY NEW_BUILD_DIRECTORY
```

It uses the included original compiler seed and checks its self-hosted fixed
point. The current build produces **106 artifacts in 110 stages**. It does not
invoke a foreign compiler, assembler, linker or shell. Read `tools/build.ztext`
with `zero-text` for the raw compiler entry point and full build contracts.

The implementation and distributed tests use Zero and Ezero. The native tool
manuals describe inputs, format boundaries and error conditions. Platform
checks exercise Linux x86-64 and Windows x64 through Wine. The compiler
fixed point and full output set can be checked from the source package by
rebuilding into another empty directory and comparing the files.

The release ISO and the disk extracted from Zmedia each passed three cold boots
in QEMU for x86 and x64 BIOS, UEFI IA32 and UEFI x64. Four additional QEMU
starts used genuine VirtualBox BIOS firmware. Native VirtualBox is unverified
for this release. The host still lacks its kernel device and hardened launcher.
The [VirtualBox report](verification/virtualbox-0.23.ztext) records the firmware
tests and identifies the earlier native attempts. Wine and QEMU were external
test tools. Physical hardware was outside this run. The public source archive
excludes private data disks and personal correspondence.

Development rules: [AGENTS.md](AGENTS.md). Detailed documentation uses the own
`.ztext` format; use `zero-text read FILE.ztext`. The Markdown README and official
license are publication metadata, not additional implementation languages.
