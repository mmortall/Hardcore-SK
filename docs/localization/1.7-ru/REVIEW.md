# Russian localization review for Hardcore SK 1.7

Review branch **codex/hsk-russian-localization-1.7** is based on HSK Alpha commit [0ca9195199](https://github.com/mmortall/Hardcore-SK/commit/0ca9195199), the revision underlying the in-game tests. The earlier Androids, Childhood Backstories, HSK Autosort and WVC Work Modes fixes already exist in this base. [Russian PDF report](hsk-russian-localization-1.7-dark.pdf)

## Changes available in this branch

| Area | Changes to review |
| --- | --- |
| [Russian supplement](../../../Mods/Local-HSK-Russian-Supplement) | Russian UI keys, definition fields and generated text across HSK and enabled add-ons. Includes compatibility source, data and tested assembly for late-loaded strings, guarded replacements and definition injection repairs. |
| Combat Extended | Bulk and weight tooltips, counter-raid messages, recipes, ammunition labels and combat log wording. |
| Core SK and Deep Storage | Restored the missing measure parameter in storage capacity text. |
| Dubs Bad Hygiene and Rimefeller | Corrected keyed interface text while preserving argument order. |
| Rimatomics | Restored research step and test text. Aligned radiation settings and technical wording with the active values. The first radiation setting applies a multiplier of 0.1. |
| Layered Atmosphere and Orbit and Rename Everything! | Reworded templates that receive pre-rendered labels. Native tests verified the resulting Russian phrases. |
| Planning Extended and Need Bar Overflow | Corrected help and status templates with named or positional arguments. |
| [Wooden Weapon Recycling](../../../Mods/HSK-WoodenWeaponRecycling) | Optional HSK add-on by mmortall, with Russian names, work text and descriptions for recycling recipes. Enable one copy. |
| [Settlement Threats](settlement-threats-reviewed-strings.json) | Ten verified follow-up strings for review in the separate [Settlement Threats repository](https://github.com/mmortall/settlement-threats-hsk). The JSON records target paths and keys for the maintainers. |

The branch represents 578 of the 610 runtime-verified edits directly in HSK or its bundled optional add-ons. The other results cover ten Settlement Threats strings and 22 local Life Lessons strings. The tested Life Lessons build stays local. GhostData authored [Life Lessons v1.2.6](https://gitlab.com/Ghost.Data/life-lessons/-/releases/v1.2.6), and TheLoneTec authored [HSK Alternative Content](https://github.com/TheLoneTec/Life-Lessons-HSK-Alternative-Content). The local package records its provenance and credits. The original package license reserves distribution rights.

## Review and validation

- Fable 5.2 reviewed **10,711 rows in 231 files** in the project translation inventory. This includes 9,525 supplement rows, 578 Life Lessons rows, 57 direct HSK edits, 62 guarded compatibility rows, 212 restored Rimatomics overlap rows and 277 local add-on rows.
- The final isolated run used **RimWorld 1.7.5028 rev893** in Russian and **183 enabled mods**. It loaded Life Lessons and used a diagnostic mod in place of Unified XML Export. The game's localization report returned zero general language errors, zero DefInjected errors and zero missing keyed translations.
- The game verified 610 revised rows. There were 566 exact matches, 38 matches with line breaks normalized and six recipe descriptions with the expected product list appended by the game. The 404 argument-count warnings came from 388 official Russian templates and 16 guarded corrections. The audit retained 89 keyed values identical to English, including technical tokens, placeholders and official names.
- On a separate test colony, the game rendered the HSK research tree, Life Lessons skill tree, practical experience tooltip, lesson plans and the proficiency letter. The diagnostic invoked the mod's experience path. The mod issued the letter through its normal notification path.
- The run verifies the installed profile and sampled UI paths. Dynamically assembled strings outside those paths and unrelated current Alpha revisions remain unverified.

## How to reproduce

1. Use RimWorld 1.7 with HSK and your existing optional dependencies. Copy your test profile and leave only one copy of each add-on enabled.
2. Enable local.hsk.russian.supplement after the mods it localizes. Use the Russian / Русский language and restart into the test profile. Life Lessons, if available from your own setup, must load after Core SK and ResearchTree_SK.
3. Open the localization report. Check the three zero-error categories above. Compare capacity, planning, bulk, rename and orbit tooltips with the diff. Open the research and skills trees on a test map and trigger a proficiency notification.
4. To rebuild the supplement, run the following command from the repo root with .NET SDK 10. Set RimWorldRoot to an installation with the game and Harmony reference assemblies. Copy only LocalHskRussian.dll into the supplement's Assemblies directory when testing a rebuilt version.

```powershell
dotnet build 'Mods/Local-HSK-Russian-Supplement/Compatibility/LocalHskRussian.csproj' -c Release '-p:RimWorldRoot=C:/Program Files (x86)/Steam/steamapps/common/RimWorld' -o './out/hsk-ru'
```

## Selected changes by key

These are the identifiers for the before-and-after examples in the PDF. For file-level review, their links point to the files in this branch.

| Package | Key | Review focus |
| --- | --- | --- |
| TD Find Lib | [`Query_CanDesignate.label`](../../../Mods/Local-HSK-Russian-Supplement/Languages/Russian/DefInjected/TD_Find_Lib.ThingQueryDef/LocalFullRussian.xml) | можно отдать приказ |
| Vanilla Expanded Framework | [`VFE_Loot.gerund`](../../../Mods/Local-HSK-Russian-Supplement/Languages/Russian/DefInjected/WorkGiverDef/LocalFullRussian.xml) | разграбить |
| Factional War | [`SrNeedOptimization`](../../../Mods/Local-HSK-Russian-Supplement/Languages/Russian/Keyed/LocalFullRussian.xml) | Сохранять персонажей за пределами базы |
| SkyAI | [`SkyAI.Cells`](../../../Mods/Local-HSK-Russian-Supplement/Languages/Russian/Keyed/LocalFullRussian.xml) | кл. |
| RimWorld | [`BossWithApparel`](../../../Mods/Local-HSK-Russian-Supplement/Languages/Russian/Keyed/LocalFullRussian.xml) | {BOSS} ({APPAREL}) |
| Rename Everything! | [`RenameEverything.RenameGizmo_Description`](../../../Mods/Rename%20Everything%21/Languages/Russian/Keyed/Keys.xml) | Задать имя для объекта типа «{0}». |
| Rename Everything! | [`RenameEverything.RecolourLabel_Description`](../../../Mods/Rename%20Everything%21/Languages/Russian/Keyed/Keys.xml) | Выбрать цвет имени объекта типа «{0}». |
| Rename Everything! | [`RenameEverything.RemoveName_Description`](../../../Mods/Rename%20Everything%21/Languages/Russian/Keyed/Keys.xml) | Убрать имя объекта типа «{0}». |
| Layered Atmosphere and Orbit | [`LayeredAtmosphereOrbit.WorldGrid.Gizmo.SelectPlanerLayer.Desc`](../../../Mods/Layered%20Atmosphere%20and%20Orbit/Languages/Russian/Keyed/WorldGrid.xml) | Сменить текущий слой «{0}».\n{1} |
| Rimatomics | [`RadiationStrength.options.0.label`](../../../Mods/Local-HSK-Russian-Supplement/Languages/Russian/DefInjected/Rimatomics.DubsModOptions/LocalShortRussian.xml) | 10 % (минимум) |
| Combat Extended | [`MakeAmmo_ChargedRocket_BB.label`](../../../Mods/Local-HSK-Russian-Supplement/Languages/Russian/DefInjected/RecipeDef/LocalFullRussian.xml) | изготовить противобункерную ракету (BB) x1 |
| HSK | [`Feenix.lifeStages.0.label`](../../../Mods/Local-HSK-Russian-Supplement/Languages/Russian/DefInjected/PawnKindDef/LocalCuratedRussian.xml) | Птенец феникса |
| HSK | [`OxidizedChemfuel.stuffProps.stuffAdjective`](../../../Mods/Local-HSK-Russian-Supplement/Languages/Russian/DefInjected/ThingDef/LocalCuratedRussian.xml) | окисленного химтоплива |
| Vanilla Vehicles Expanded | [`VVE_Nauticals.symbolPacks.0.adjective`](../../../Mods/Local-HSK-Russian-Supplement/Languages/Russian/DefInjected/MemeDef/LocalCuratedRussian.xml) | морской |
| Vanilla Vehicles Expanded | [`VVE_Nauticals.description`](../../../Mods/Local-HSK-Russian-Supplement/Languages/Russian/DefInjected/MemeDef/LocalFullRussian.xml) | Принимая безбрежность вод, мы обретаем глубокую связь с тайнами жизни. |
| Core SK / Deep Storage | [`LWM.ContentsHeaderMaxSize`](../../../Mods/Core_SK/Languages/Russian/Keyed/LWM.DeepStorage.Keys.xml) | (Предельный показатель для предмета: {0} — {1} кг) |
| Prepare Landing | [`PLMWT2T_MostLeastSelectingTiles`](../../../Mods/Local-HSK-Russian-Supplement/Languages/Russian/Keyed/LocalFullRussian.xml) | {1} — {0}. Показатель «{3}» — {2}. |

| Combat Extended | [`CE_DetailedBulkTip`](../../../Mods/CombatExtended/Languages/Russian/Keyed/BulkAndWeight.xml) | Shows capacity and the three modifiers passed by the game. |
| Dubs Bad Hygiene | [`ConnectedHeatingCapacity`](../../../Mods/Dubs-Bad-Hygiene/Languages/Russian/Keyed/DubsHygiene.xml) | Displays heating load, capacity and state. |
| Need Bar Overflow | [`NBO.Need_Food.OverfPerc`](../../../Mods/Need%20Bar%20Overflow/Languages/Russian/Keyed/NeedBarOverflow_Keyed_NeedBarOverflow.xml) | Displays the configured fullness multiplier. |
| Planning Extended | [`PlanningExtended.Designator.PlanDoors.Desc`](../../../Mods/Planning%20Extended/1.6/Languages/Russian/Keyed/Translations.xml) | Restores the shortcut for resizing a selected shape. |
| Rimefeller | [`TotalOilStorage`](../../../Mods/Rimefeller_SK/Languages/Russian/Keyed/Rimefeller.xml) | Takes the second argument after the oil volume. |

The Rename Everything! recolour and remove descriptions were rendered with diagnostic arguments. The tested implementation uses separate labels for those actions.

## Inventory by active package

The table counts inventory rows with a package ID confirmed in the native run. It attributes **8,184 rows to 106 active packages**. The other **2,527 rows** have shared, file-level or standalone labels, including Life Lessons, Settlement Threats, Rimatomics overlaps and generated rules. Counts measure the project's review inventory.

| Active package | Package ID | Rows |
| --- | --- | ---: |
| Core SK | `skyarkhangel.hsk` | 1,262 |
| HSK more content | `arpomo6.hmc.project` | 1,148 |
| Vanilla Expanded Framework | `oskarpotocki.vanillafactionsexpanded.core` | 888 |
| Vanilla Vehicles Expanded | `oskarpotocki.vanillavehiclesexpanded` | 761 |
| Vehicle Framework | `smashphil.vehicleframework` | 694 |
| Combat Extended | `ceteam.combatextended` | 656 |
| Vanilla Vehicles Expanded - Tier 3 | `oskarpotocki.vanillavehiclesexpandedtier3` | 464 |
| Prepare Landing (Continued) | `m00nl1ght.unofficialupdates.preparelanding` | 291 |
| Stratum | `solarweb.stratum` | 178 |
| Cybernetic Organism and Neural Network | `doug.conn` | 173 |
| Core | `ludeon.rimworld` | 165 |
| Dubs Bad Hygiene | `dubwise.dubsbadhygiene` | 106 |
| Anomaly | `ludeon.rimworld.anomaly` | 90 |
| TD Find Lib - Continued | `memegoddess.tdfindlib` | 89 |
| HSK kebab tweaks | `kebabebak.hsk.kebab.tweaks` | 75 |
| Odyssey | `ludeon.rimworld.odyssey` | 72 |
| Map Preview | `m00nl1ght.mappreview` | 72 |
| Rimatomics++ | `nachotoast.rimatomicsplusplus` | 71 |
| Dubs Mint Menus | `dubwise.dubsmintmenus` | 67 |
| Toggleable Overlays | `owlchemist.toggleableoverlays` | 57 |
| Character Editor | `void.charactereditor` | 56 |
| Allow Tool | `unlimitedhugs.allowtool` | 50 |
| RimThemesLite | `skyarkhangel.rimthemeslite` | 48 |
| Rimatomics | `dubwise.rimatomics` | 44 |
| Adaptive Storage Framework | `adaptive.storage.framework` | 40 |
| Skynet | `skyarkhangel.skynet` | 39 |
| HMC bizarre materials | `arpomo6.hmc.bizmat` | 35 |
| HSK Vehicles Bridge | `blakil.hsk.vehiclesbridge` | 29 |
| Locks | `avius.locks` | 27 |
| Defensive Positions | `unlimitedhugs.defensivepositions` | 24 |
| Work Tab 1.5 and 1.6 Temp | `arof.fluffy.worktab.continued` | 23 |
| Cybranian - Diseases+ | `dimonsever000.diseasesplus.specific` | 22 |
| Biotech | `ludeon.rimworld.biotech` | 20 |
| Androids | `chjees.androids` | 18 |
| Rimefeller | `dubwise.rimefeller` | 16 |
| Time Bombs | `glucocorticoid.timebombs` | 16 |
| Core SK - Mods Module | `hsk.module.mods` | 16 |
| While You Are Nearby | `puremj.mjrimmods.whileyouarenearby` | 16 |
| HSK More Balance: Economy and Resources | `linya.hskmorebalance.core` | 14 |
| Follow Me | `fluffy.followme` | 13 |
| Quarry | `ogliss.thewhitecrayon.quarry` | 13 |
| Geological Landforms | `m00nl1ght.geologicallandforms` | 11 |
| WVC - Work Modes | `wvc.sergkart.biotech.moremechanoidsworkmodes` | 11 |
| Cybranian - Events Lite | `dimonsever000.events.specific` | 10 |
| Backup Power (Updated) | `mersid.backuppowerupdated` | 10 |
| Numbers | `mehni.numbers` | 9 |
| SeedsPlease | `notfood.seedsplease` | 9 |
| Craftable Serum HSK | `elldar.craftableserum` | 8 |
| Common Sense | `avilmask.commonsense` | 7 |
| Colonists Are Not Zergling | `grimoireofalice.colonistsarenotzergling` | 7 |
| Core SK - DLC Module | `skyarkhangel.hsk.dlc` | 7 |
| Minerals | `zacharyfoster.minerals` | 7 |
| Set Up Camp | `alias.setupcamp` | 6 |
| RT_Fuse_SK | `ratys.rtfuse` | 6 |
| Raid Extension | `sr.modrimworld.raidextension` | 6 |
| Animal Tab | `fluffy.animaltab` | 5 |
| Medical Tab | `memegoddess.medicaltab` | 5 |
| Scattered Flames | `owlchemist.scatteredflames` | 5 |
| Factional War | `sr.modrimworld.factionalwarcontinued` | 5 |
| Snap Out! | `weilbyte.snapout` | 5 |
| Camera+ | `brrainz.cameraplus` | 4 |
| Humanoid Alien Races | `erdelf.humanoidalienraces` | 4 |
| Tech Advancing | `ghxx.techadvancing` | 4 |
| Simple sidearms | `petetimessix.simplesidearms` | 4 |
| Settlement Threats (HSK) | `rimmodding.settlementthreats` | 4 |
| Need Bar Overflow | `amch.needbaroverflow` | 3 |
| Misc. Training (no Task) | `haplo.miscellaneous.trainingnotask` | 3 |
| Outfit Stands Plus | `khamenman.outfitstandsplus` | 3 |
| Ideology | `ludeon.rimworld.ideology` | 3 |
| Moonlight | `owlchemist.moonlight` | 3 |
| AssortedTweaks | `thelonetec.assortedtweaks` | 3 |
| Dynamic Trade Interface | `zeracronius.dynamictradeinterface` | 3 |
| Useful Marks | `andromeda.usefulmarks` | 2 |
| HSK Autosort and Mod Assistant | `dimonsever000.modindicator.specific` | 2 |
| Better Workbench Management | `falconne.bwm` | 2 |
| HSK More Info | `glucocorticoid.hskmoreinfo` | 2 |
| HSK More Balance: Quests and Events | `linya.hskmorebalance.quests` | 2 |
| Ctrl F - Continued | `memegoddess.ctrlf` | 2 |
| Clothing Sorter | `mlie.clothingsorter` | 2 |
| Layered Atmosphere and Orbit | `mrhydralisk.layeredatmosphereorbit` | 2 |
| Research Tree SK | `qwerty19106.researchtreesk` | 2 |
| RT_SolarFlareShield_SK | `ratys.rtsolarflareshield` | 2 |
| Darkest night SK | `skyarkhangel.darkestnight` | 2 |
| HugsLib | `unlimitedhugs.hugslib` | 2 |
| Non uno Pinata (don't drop items) | `avilmask.nonunopinata` | 1 |
| Vehicles CE Overhaul | `blakil.vehiclesceoverhaul` | 1 |
| Animals are fun! | `colossalfossil.animalsarefuncontinued` | 1 |
| Cybranian - Elderhood Backstory | `dimonsever000.elderhoodbackstory` | 1 |
| Cybranian - Faction Interface | `dimonsever000.factioninterface.specific` | 1 |
| Cybranian - Ideology Virtues | `dimonsever000.ideologyvirtues` | 1 |
| Cybranian - Social Interface | `dimonsever000.socialinterface.specific` | 1 |
| HSK kebab limits | `kebabebak.hsk.kebab.limits` | 1 |
| Choose Your Medicine | `kopp.chooseyourmedicine` | 1 |
| Haul Explicitly Reborn | `likeafox.haulexplicitly` | 1 |
| Custom Prisoner Interactions | `mlie.customprisonerinteractions` | 1 |
| Rename Everything! | `mlie.xndrenameeverything` | 1 |
| [KV] More Trait Slots [1.4] | `moretraitslots.kv.rw` | 1 |
| ModDiff | `name.krypt.rimworld.moddiff` | 1 |
| Combat Extended - Extended Loadout | `pirateby.ce.extendedloadout` | 1 |
| Roo's Painting Expansion | `rooboid.paintings.ex` | 1 |
| RPG Style Inventory Revamped | `sandy.rpgstyleinventory.avilmask.revamped` | 1 |
| [sbz] Fridge | `sbz.neatstoragefridge` | 1 |
| Survival Tools Lite | `skyarkhangel.survivaltoolslite` | 1 |
| Favourites! | `xeonovadan.rimworldfavourites` | 1 |
| World Map Beautification Project | `zal.wmbp` | 1 |
| Childhood Backstories | `zylle.childboodbackstories` | 1 |
