# AGENTS.md

## Cursor Cloud specific instructions

### What this repository is
This is the **ComPort Library** — an Embarcadero **Delphi VCL component library** for
accessing Windows serial / virtual COM ports (a fork of ComPort Library 4.10). It is
**Windows-only Object Pascal** and its only supported toolchain is **Embarcadero
Delphi / RAD Studio** (proprietary, Windows-only). See `README.MD` for the full
Delphi-version → package table.

Layout:
- `Source/` — library units. `CPort.pas` is the non-visual core (`TComPort`, etc.);
  `CPortCtl.pas`, `CPortSetup.pas`, `CPortTrmSet.pas`, `CPortEsc.pas` are **VCL** visual
  units. `CPort.inc` holds the per-Delphi-version `{$IFDEF VERxxx}` defines.
- `Packages/<ver>/` — Delphi run-time (`CPort_R.dpk`) and design-time (`CPort_D.dpk`)
  packages. Every `.dpk`/`.dproj` `requires vcl, rtl`.
- `Examples/` — VCL GUI demo apps (`ComExample.dpr`, `MiniTerm.dpr`, `ModTest.dpr`).
- `Tests/` — `CPortUTest.dpr`, a VCL GUI test app (uses `Forms`). There is **no**
  automated/CLI test runner, no lint config, no build script, and no CI.

### Build / run / test
There is **no Linux build, run, lint, or test path.** Building, running the examples,
running `Tests/CPortUTest.dpr`, and installing the design-time package all require the
Delphi IDE/compiler (`dcc32`/`dcc64`) + the **VCL** on Windows. None of these are
installable on the Linux Cloud VM. Use a Windows machine with Delphi (open the
`Packages/<ver>/CPort.groupproj`, e.g. `Packages/104S/CPort.groupproj`, and Compile) for
any real build/test work.

### Free Pascal (FPC) — partial syntax checking only (NOT a real build)
The update script installs FPC (`fpc`), the only FOSS Pascal compiler available here. It
**cannot build this library**: `Source/CPort.pas` uses `TComStateFlags`, a type provided
only by Delphi's proprietary `Windows.pas` RTL (FPC's RTL lacks it), and all visual
units/packages need the Delphi VCL (FPC ships LCL instead). FPC is useful only for
ad-hoc syntax inspection of small, non-visual snippets.

If you want to reproduce the documented compile *attempt* of the core unit, FPC needs
Win64 RTL units, which are **not** in the Debian `fpc` package and are **not** committed.
Build them once (uses `binutils-mingw-w64-x86-64` + `fpc-source`):

```bash
sudo apt-get install -y fpc-source binutils-mingw-w64-x86-64 mingw-w64
cp -r /usr/share/fpcsrc/3.2.2 ~/fpcsrc
touch ~/fpcsrc/rtl/x86_64/makefile.cpu            # Debian source omits this; stub it
cd ~/fpcsrc/rtl/win64 && fpcmake -Twin64 && make all OS_TARGET=win64 CPU_TARGET=x86_64 BINUTILSPREFIX=x86_64-w64-mingw32-
U=~/fpcsrc/rtl/units/x86_64-win64
for p in fcl-base/src/inifiles fcl-registry/src/registry; do \
  fpc -Twin64 -Mobjfpc -FU"$U" -Fu"$U" -Fi "$(dirname ~/fpcsrc/packages/$p)" ~/fpcsrc/packages/$p.pp; done
cd /workspace && fpc -Twin64 -Mdelphi -FiSource -Fu"$U" Source/CPort.pas   # still fails: TComStateFlags
```
This is documentation of a dead end, not a working build — expect it to stop at
`CPort.pas(... ) Error: Identifier not found "TComStateFlags"`.
