# FAQ

### Why does it ask for administrator rights?

As Administrator on an NTFS drive, ClutterCutter reads the **Master File Table** directly, which is far faster than walking the filesystem — see [Scanning & performance](Scanning-and-Performance). Without elevation it falls back to a slower walker that still works. You can decline elevation.

### Why do the file/folder counts differ from other tools?

In MFT mode, hard-linked files (heavily used by `WinSxS`) are counted **once** by their canonical name; tree-walking tools count each path separately. ClutterCutter's total reflects what's actually on disk.

### Is it safe? SmartScreen/Defender warns on it.

The binaries are currently **unsigned**, and the app requests admin + reads the raw NTFS volume — behaviour heuristic scanners flag. Choose *More info → Run anyway*. The source is public and builds are reproduced by GitHub Actions; signing is planned. See [Security & privacy](Security-and-Privacy).

### What does "Safe-to-delete temp files" actually delete?

Nothing until you say so. That view lists known temp/cache locations; you pick what to recycle (multi-select, or **Recycle all**). Everything goes to the **Recycle Bin**, so it's recoverable.

### Does deleting trigger a full rescan?

No. Recycling updates the view **in place** on a background thread — the sizes along the path adjust with no freeze and no rescan.

### Which download should I use?

`ClutterCutter-rust.exe` (no runtime needed) for most people — it's the winget build. `ClutterCutter.exe` is the C# build and needs the in-box .NET Framework 4. Both are the same app.

### How do I install / update via winget?

```powershell
winget install StruisICT.ClutterCutter
winget upgrade StruisICT.ClutterCutter
```

See [Installation](Installation).

### Where are settings stored?

The window size is remembered in `%APPDATA%\ClutterCutter\window.cfg`.
