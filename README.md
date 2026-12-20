<img src="https://github.com/djkt2067-byte/Jellyfin-Studio-Distribution/releases/download/v0.1.1/studio.png" alt="Jellyfin Studio" width="100">

# Jellyfin Studio · Corresponding source

[Source archives and checksums](HISTORY.md) · [Install Jellyfin Studio](https://github.com/djkt2067-byte/Jellyfin-Studio-Distribution) · [GPL version 3](LICENSE)

Use the named **Jellyfin-Studio-…-source.zip** asset for the exact release. GitHub’s automatically generated repository archives contain the catalog of sources and can omit the plugin implementation.

## Verify and build

1. Download the matching ZIP and its `.sha256` file. Compare the checksum with `Get-FileHash -Algorithm SHA256` or `sha256sum`. Inspect the contents before running any scripts.
2. Extract the archive into an empty, isolated working directory. Read its README and license.
3. Use PowerShell 7 and the .NET 10 SDK with a separate copy of the matching server binaries. Use 12.1.0 for v0.1.1 and exp.4–9, or 12.4.0 for exp.10–15.
4. From the extracted folder, set `$server` to the server binary directory. For exp.15 run

```powershell
./scripts/Build-Studio.ps1 -ServerDirectory $server -ExperimentalRevision 15
```

Use the exact experimental revision for other experimental releases. Exp.4–9 store the base version in source metadata and require the revision argument. For stable v0.1.1 use revision zero. The build runs core checks. Inspect the ZIP under `artifacts` and check the assembly and target version. Build timestamps and archive compression may differ. A local build does not replace an official release.

## Recovery and support

Use the documentation and recovery scripts from the version that created the records. Preserve protected files and back up configuration before making changes. [Upgrade guidance, known issues and support](https://github.com/djkt2067-byte/Jellyfin-Studio-Distribution#upgrade-and-recovery) are maintained with the downloads. Report missing source or mismatched checksums in [Issues](https://github.com/djkt2067-byte/Jellyfin-Studio-Source/issues) with the tag and filename. Exclude credentials, local paths and personal data.
