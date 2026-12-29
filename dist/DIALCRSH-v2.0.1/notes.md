
> Now a BBS module as well, with a flight recorder, a window in Windows, timelines, reports and sharing

DIALCRSH now works from two sides on one archive: a window in Windows that also
works while the BBS is down, and a module in the BBS with screens for sysops.
Your crash history from earlier versions is kept.

**Not yet tried on a real BBS:** the module was tested on a stand-in BBS and the
rest on Windows, and with the logs of a real board. If anything is odd, delete
DIALCRSH.DLL while the BBS is down; the Windows part works without it. Version
1.5.1 stays available.

New in Windows
- **A real window**, light or dark, with an explanation on everything. New
  crashes show up by themselves a few seconds after they were logged.
- **The archive by date**, culprit, kind of crash or status, with filters and a
  search that also looks at callers, addresses, modules and your notes.
- **What stands out:** a module replaced shortly before, a restart loop, the
  nightly cleanup, a burst of calls, little memory, nobody on, how long the BBS
  had been up and how long it was down.
- **Timeline** of the last minutes before a crash, from the audit trail and the
  flight recorder. It is kept with the crash, because the audit trail is trimmed.
- **Who was on**, where each caller was, and what he typed last.
- **Patterns:** charts by hour, day of the week and month, and who gets the blame.
- **Status and notes:** mark a cause as fixed, watched or ignored. A fixed cause
  that crashes the BBS again comes back in red.
- **Reports** of everything, some days, one module or one crash: as a web page,
  for the printer or PDF, by e-mail, or for Excel.
- **Share** a crash as text, e-mail, web page or link. User-IDs, addresses and
  typed text are left out unless you choose otherwise. With a link nothing is
  uploaded: the crash is inside the link itself. Links start to work as soon as
  their page on dialsoft.com is up; until then DIALCRSH says so.
- **Updates itself** after asking. The BBS has to be down for that.

New in the BBS
- **/CRASH** opens the tracker for sysops, in ANSI, with sound: overview, the
  list, one crash with its timeline and callers, patterns, and a live page.
- **Flight recorder:** keeps who is on, in which module, from where, the last
  commands, and the load of the PC, so that it is known after a crash. Each part
  can be turned off. Hidden input and passwords are never kept.
- A sysop is told at logon when the BBS has crashed since he last looked, and
  the audit trail gets a line about it.
- 20 settings, changed live on the BBS or from the window.

Better
- Crashes in quick succession count as one incident, and the second crash of a
  BBS that is already going down is no longer taken for the cause.
- "ERROR WRITING TO AUDIT TRAIL" is blamed on the file and what holds it open,
  not on the module that happened to write.
- Windows' own files are recognized better, so they are not blamed.

Changed
- DIALCRSH.EXE without options opens the window. For the report, as in a nightly
  event, use `DIALCRSH /REPORT`; `/SCAN` only brings the history up to date.
- Setup now installs into the BBS folder, so the BBS has to be shut down for it.
- README.TXT is now DIALCRSH.TXT.

