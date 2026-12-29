# Olef Scoop bucket

Add the bucket once:

```powershell
scoop bucket add olef https://github.com/olef-dev/scoop-bucket
```

Olef CLI for Android (`olef`) connects coding agents to Android apps, emulators and devices. It talks to devices
through Android Platform Tools (`adb`):

```powershell
scoop install olef
scoop install adb
olef doctor
```

Olef Cloud CLI (`ocloud`) runs agents in cloud workspaces. It doesn't need `olef` or `adb`:

```powershell
scoop install ocloud
ocloud login
```

Upgrade later with `scoop update olef` or `scoop update ocloud`.

ShadowDroid is now Olef. To switch: `scoop uninstall shadowdroid`, then `scoop install olef`.

Releases: [olef](https://github.com/olef-dev/olef/releases) · [ocloud](https://github.com/olef-dev/ocloud/releases)
