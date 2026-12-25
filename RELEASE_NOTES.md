# DIALCRSH release notes

> Crash tracker: reads the BBS crash logs and names the likely culprits
>
> By Marc (Dialsoft) and Claude (Anthropic AI).

Newest first. Each `## vX.Y` section becomes a GitHub release (zip + Setup.exe)
and is shipped inside the package as DIALCRSH.RLN.

## v1.5.1 (2026-12-24) New installer

> A new installer and uninstaller, with the Dialsoft logo animation

- Every build now has a revision number of its own, such as 1.5.1. The last
  number goes up with each build, and the file name, the setup and uninstall
  windows, Windows Settings, the program and these notes all show it.
- **New installer.** It checks your folder as you type, finds the version you have, and says what to do next when it is done. Your settings and data are kept, as before.
- **Shortcuts.** A Dialsoft group in the Start menu, and a desktop shortcut if you want one.
- **New uninstaller.** It lists what goes and what stays. Your data is only deleted when you tick the box and confirm it.
- **Listed in Windows Settings > Apps**, so you can remove it there too. For this, Setup now writes one registry entry.
- `DIALINST.LOG` in the DIALCRSH folder records what Setup did.
- The program itself has not changed.

## v1.4 (2026-12-23) Startup checker

New
- DIALSTRT.EXE, for a BBS that won't start. It tells you whether Btrieve is
  what stops it, and what to do. It checks:
  - the last stop recorded in GALCAT.OUT;
  - a BBS or Btrieve engine (W32MKDE.EXE) that is already running or stuck;
  - missing, damaged or blocked WBTRV32.DLL and W32MKDE.EXE;
  - a missing, locked or read-only data file, and a protected BBS folder;
  - whether WGSAPPGO.EXE is set to run as Administrator, which the v10 guide
    requires;
  - a real, read-only test open through the BBS's own Btrieve, as a normal
    user and, if that fails, as Administrator.
- It changes no BBS file or setting, never ends a program, and leaves
  Btrieve alone while any BBS is running on the PC.
- It is one program with nothing to install, and is also offered on its own
  on the release page.

Not yet tested
- Tested with a stand-in for Btrieve. The real Btrieve engine and the real
  Windows Administrator prompt have not been tried yet.

DIALCRSH.EXE itself works as in v1.3.

## v1.3.1 (2026-12-25) The Dialsoft installer

> The same installer as DIALMENU, with the animated logo

- New installer and uninstaller: animated Dialsoft logo, live checks of the
  folder, a progress bar, and a last page that says what to do next.
- It finds the BBS on other drives.
- A Dialsoft group in the Start menu, and a desktop shortcut if you want one.
- Uninstall from Windows Settings > Apps. The crash history and the report
  stay unless you tick the box to delete them.
- The program itself is the same as v1.3.

## v1.3 (2026-12-20) Support file, test suite, fixes

New
- Every run now also writes a support file, DIALCRSH_SUPPORT.TXT, next to
  the report. Send that one file to Claude for analysis. It holds the
  summary, the reasoning for each crash group, your notes, the full crash
  history, and the raw details of the 50 newest crashes (loaded modules,
  call chain and top of stack). It can include user IDs and IP addresses
  that were in memory at crash time.
- New /SUPPORT option to pick a different support file name.
- New hint for crashes inside the audit trail writer (shocst): it takes
  printf-style text, so text with % in it or missing values makes it read
  past the end of memory. This fits the long-running nightly crash.
- Automatic test suite that runs on every build; nothing is packaged
  unless it all passes:
  - 75 unit checks on parsing, blame rules, hashing and HTML escaping.
  - 300+ checks running the real program on test crash logs: report,
    history, support file, options, upgrades from older history files.
  - 250 damaged or hostile log files (cut short, scrambled, huge lines,
    random bytes) that must never crash it, run with memory checking on.
  - Versions, credits, sources and installer rules checked.
- Readme: new TESTING, SOURCES and CREDITS sections. The source code
  names the documents it relies on.
- The source code, build script and installer script are fully commented.

Fixed (all found by the new tests)
- Starting DIALCRSH with no options (double-click) could write past the
  end of a small list in memory once it found the logs. On Windows this
  could crash it or damage its memory.
- A crash log cut off in the middle of a header line could make it read
  past the end of the line.
- An empty history no longer trips an undefined call when sorting.
- Crash ids now use the correct FNV-1a hash (one digit of its starting
  constant was missing). History files from v1.1 and v1.2 are converted
  automatically, so no crash is counted twice.

- The uninstaller also removes the support file.

## v1.2 (2026-12-19)

- When started with no options (double-click, shortcut or the installer's
  "Scan now" box) it now always works from its own folder, so it finds the
  BBS logs and its history wherever it is launched from.

## v1.1 (2026-12-19)

- Now a single standalone DIALCRSH.EXE. Nothing to install: it uses only
  files already built into Windows. The Python version is retired.
- Double-click to run. With no options it reads GALEXCEP.OUT, GALCAT.OUT
  and wgserver.out from its own folder and the BBS root (..\), then opens
  the report in your browser.
- History moved from DIALCRSH.JSN to DIALCRSH.DAT (plain text), created on
  the first run.
- The window stays open with "Press Enter to close" when started by
  double-click, so messages can be read.
- New /NOOPEN option to skip opening the browser (for nightly events).
- Options now work with either /OPTION or --option.
- Choice of a zip or a Windows installer (DIALCRSH-v1.1-Setup.exe),
  installs only inside the BBS folder, with an uninstaller.
- Known limit: built and tested off Windows; the first run on the BBS is
  the first real Windows run.

## v1.0 (2026-12-19)

- First version (Python script, needed Python installed).
- Reads Worldgroup exception dumps (GALEXCEP.OUT, GALCAT.OUT) and memory
  maps (wgserver.out).
- Finds the module each crash happened in and the module that called it,
  and groups crashes that share a root cause.
- Keeps a history so crashes stay on record after the .OUT files are
  cleared; re-running never counts a crash twice.
- HTML report: likely culprits with scores, crash signatures, crashes per
  month and by hour, full call chains, and module versions seen.
- /NOTE lets you attach your own note to a culprit (e.g. "patched 12/2026").
