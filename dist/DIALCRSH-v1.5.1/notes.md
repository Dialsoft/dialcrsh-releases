
> A new installer and uninstaller, with the Dialsoft logo animation

- Every build now has a revision number of its own, such as 1.5.1. The last
  number goes up with each build, and the file name, the setup and uninstall
  windows, Windows Settings, the program and these notes all show it.
- **New installer.** It checks your folder as you type, finds the version you have, and says what to do next when it is done. Your settings and data are kept, as before.
- **Shortcuts.** A Dialsoft group in the Start menu, and a desktop shortcut if you want one.
- **New uninstaller.** It lists what goes and what stays. Your data is only deleted when you tick the box and confirm it.
- **Listed in Windows Settings > Apps**, so you can remove it there too. For this, Setup now writes one registry entry.
- `DIALINST.LOG` in the DIALCRSH folder records what Setup did.
- **Also new since v1.3.1: DIALSTRT, the startup checker.** Run it when the BBS will not start,
  and it tells you what stops it. See v1.4 in the release notes.
- The crash tracker itself has not changed.

