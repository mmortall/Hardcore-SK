# HSK Russian Localization

Russian translations and guarded localization corrections for RimWorld 1.7 and HSK Alpha.

## Install

Extract the ZIP into RimWorld/Mods. Enable HSK Russian Localization after the mods it translates. Keep Harmony enabled. Select Russian and restart the game. Keep only one copy of package local.hsk.russian.supplement enabled.

The archive contains the compiled DLL, translation data and compatibility source. It changes translations in memory. It does not replace other mod files. Disable it and restart to return to the original translations.

This package targets the tested HSK Alpha profile. Optional mods absent from that profile may need additional compatibility checks. Correction records check the original text before applying.

## Build from the HSK fork

Run from the repository root with PowerShell 7 and .NET SDK 10. RimWorld 1.7 and Harmony provide the compile references.

    ./tools/Build-HskRussianAddon.ps1 -OutputDirectory C:/Projects/RimWorld/Releases

Pass -RimWorldRoot for another game installation and -BuildRoot for temporary compilation files. The archive has one mod directory and includes a source revision and SHA-256 manifest. A working suffix and dirty=true identify a build with uncommitted changes.

Life Lessons and Settlement Threats remain separate packages. The local Life Lessons distribution and the three external Settlement Threats correction suggestions are not included. Four Settlement Threats strings already in the shared supplement remain available for that optional mod.

Wooden Weapon Recycling gameplay content is separate. Its 18 Russian recipe strings are included in this addon and apply when the recipe mod is enabled.

## Continuous integration

GitHub Actions workflow `HSK Russian addon` builds on addon, Harmony reference, build script or workflow changes in `alpha` and `codex/hsk-russian-localization-1.7`, and on pull requests affecting those paths. It also supports manual **Run workflow** from the Actions tab.

CI uses .NET SDK 10, pinned `Krafs.Rimworld.Ref` 1.7.5028 compile references and the repository Harmony DLL. No game installation, Steam credentials or repository secrets are required. The same build target can run locally without the game:

    ./tools/Build-HskRussianAddon.ps1 -UseReferenceAssemblies -OutputDirectory C:/Projects/RimWorld/Releases

Each successful run uploads `HSK-Russian-Addon-<commit>` in Actions Artifacts (30-day retention). Download and unpack the artifact, then install the enclosed addon ZIP as described above. ZIP and SHA-256 checksum identify the exact source commit. CI recompiles the DLL rather than copying the committed binary. Package verification checks the clean revision, every file hash, XML/JSON validity, translations and exclusion of dependency DLLs. This is build/package validation; gameplay requires a separate RimWorld session. CI does not publish releases or modify the branch.
