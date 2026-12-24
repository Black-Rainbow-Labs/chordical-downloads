# Chordical downloads

This repository is a download mirror for [Chordical](https://chordical.com). It holds installers only, no source code.

- The main download page is https://chordical.com/downloads.
- The files here are the same files, under the same names. Get the newest from [Releases](https://github.com/Black-Rainbow-Labs/chordical-downloads/releases/latest).

## Check a file

Each release has a `SHA256SUMS` file. Print the SHA-256 of your download and compare it with the line for that file.

```sh
shasum -a 256 Chordical-<version>-macos.zip                        # macOS
Get-FileHash ChordicalSetup-<version>-x64.exe -Algorithm SHA256    # Windows PowerShell
```
