# Standalone addon validation

HSK Alpha d3e6faa251, RimWorld 1.7.5028 rev893, Russian, 183 mods in a copied profile. The run used an isolated executable directory with a private addon copy. Existing saves and unrelated running test processes were not used.

All 19 original mod XML files match Alpha byte for byte in the source fork and local installation. The tested addon applied 84 guarded keyed corrections and 28 guarded definition corrections. All 685 sampled values matched: 627 exact, 46 after line break normalization and 12 recipe descriptions with the expected product list appended.

The language report returned zero general load errors, zero DefInjected errors and zero missing keyed translations. It still reports 406 argument-count warnings and 89 keyed entries equal to English. These are not a claim that every optional mod combination has been tested.

The build succeeded with zero warnings and zero errors. ZIP validation checked all file hashes and confirmed one addon folder with only LocalHskRussian.dll as a bundled assembly. Game and Harmony assemblies are external build references.

Tested DLL SHA-256

    b86e38339bb1dd4bf7ec8ed5de6d5d30623c986afe5038565e5a86a66f3580f2

The installed profile keeps package ID local.hsk.russian.supplement. Its active sessions may still hold the previous DLL until restart. The prepared ZIP supplies the tested DLL.
