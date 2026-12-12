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
