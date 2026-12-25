
> A new checker that says why a BBS won't start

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

DIALCRSH.EXE itself works as in v1.3.1.

