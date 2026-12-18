# runinbg Scoop bucket

Public Scoop bucket for [runinbg](https://github.com/hgx127/runinbg), the
Windows detached job manager.

## Install

```powershell
scoop bucket add runinbg https://github.com/hgx127/runinbg-scoop-bucket
scoop install runinbg/runinbg
```

Update the bucket and installed app with `scoop update` and `scoop update runinbg`.
Uninstall with `scoop uninstall runinbg`; this does not remove job state stored
under `%LOCALAPPDATA%\runinbg` or `RUNINBG_HOME`.

The Excavator workflow checks GitHub releases on a schedule and updates the
manifest. It uses this repository's `GITHUB_TOKEN` with `contents: write`.
