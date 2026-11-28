# Zero OS · Zero · Ezero

An experimental operating system, an original self-hosted language and compiler,
and an easier language built on Zero. Project implementations are written in
**Zero or Ezero**, with original internal formats and tools.

**License: GNU GPL version 3 only (GPL-3.0-only).** The project owner has licensed
the original project source and distributed programs under GPLv3. See [LICENSE](LICENSE).
The official license text is also available in our own [LICENSE.ztext](LICENSE.ztext).

## Download

Use the [release page](https://github.com/newmokee-gif/Zero/releases/tag/v0.19.0-preview.1)
for the system image, native Linux/Windows kits, guest programs and complete
corresponding source. The release is a preview, not a production-ready system.

| Download | Purpose |
| --- | --- |
| `zero-os-0.19.zmedia` | Own system-media container, written with Zero Flash |
| `zero-os-0.19.iso` | BIOS/UEFI optical compatibility image for a virtual machine |
| `zero-native-linux-x64-0.19.zpack` | All native Linux programs, Zero/Ezero compilers and libraries |
| `zero-native-windows-x64-0.19.zpack` | All native Windows programs, Zero/Ezero compilers and libraries |
| `zero-programs-0.15.zpack` | Guest compiler/reader applications and UEFI utilities |
| `zero-source-0.19-preview.zpack` | Complete corresponding source, seed and own tests |
| `zero-archive` / `zero-archive.exe` | Standalone original unpacker for the `.zpack` downloads |
| `zero-text` / `zero-text.exe` | Standalone original reader for `.ztext` documentation |

On Linux, make the downloaded unpacker executable. Extract into a **new single
directory name in the current directory**, preserving its `lib` subdirectory:

```console
chmod +x zero-archive
./zero-archive read zero-native-linux-x64-0.19.zpack zero-tools
cd zero-tools
./zero-text read README.ztext
./zero examples/hello.zero hello
./hello
./ezero examples/hello.ezero easy-hello
./easy-hello
```

On Windows, use the corresponding `.exe` programs and Windows kit:

```console
zero-archive.exe read zero-native-windows-x64-0.19.zpack zero-tools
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
yet installed into the running Zero OS kernel. Version 0.19 updates both guest kernels and the optical and USB media.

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

The 28 November Drive snapshot contains **85,148** numbered proposals in
86 documents. Fifteen entries had implementation evidence through 0.18.
This release records results for eleven more, including two sorting tests.
[IDEAS.ztext](IDEAS.ztext) lists the source documents, lines and scope.
[Verification](verification/catalogue-0.19.ztext) records the checks.
[Open terminal requirements](verification/catalogue-open-0.19.ztext) records
the current filesystem and search limits for ideas 384, 385 and 391.

This is **not** a complete Chromium rewrite or an all-sites browser. The new
engine has no URL fetching, TLS/HTTPS, complete HTML5/ECMAScript, flex/grid,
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
point. The current build produces **94 artifacts in 98 stages**. It does not
invoke a foreign compiler, assembler, linker or shell. Read `tools/build.ztext`
with `zero-text` for the raw compiler entry point and full build contracts.

The implementation and distributed tests use Zero and Ezero. The native tool
manuals describe inputs, format boundaries and error conditions. Platform
checks exercise Linux x86-64 and Windows x64 through Wine. The compiler
fixed point and full output set can be checked from the source package by
rebuilding into another empty directory and comparing the files.

The release ISO and the disk extracted from Zmedia each passed two cold boots
in QEMU for x86 and x64 BIOS, UEFI IA32 and UEFI x64. Native Windows hardware, physical flash drives and VirtualBox are
not newly verified by this release. Wine and QEMU are external test tools and are
not bundled implementations. Private data disks and personal correspondence are
excluded from the public source package.

Development rules: [AGENTS.md](AGENTS.md). Detailed documentation uses the own
`.ztext` format; use `zero-text read FILE.ztext`. The Markdown README and official
license are publication metadata, not additional implementation languages.
