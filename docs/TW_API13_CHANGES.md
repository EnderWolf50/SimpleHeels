# SimpleHeels Taiwan API 13 maintenance

## Lineage

- Upstream: <https://github.com/Caraxi/SimpleHeels> (remote `upstream`, default branch `master`). Fork: <https://github.com/EnderWolf50/SimpleHeels> (remote `origin`, default branch `api13`).
- Base: `1d4d6fcdc924e61586bb974186741ba666dc8f7b` ("Emote Overrides", 2025-12-03). No tag; `git describe` gives `0.8.0.0-138-g1d4d6fc`. At this commit `SimpleHeels.csproj` uses `Dalamud.NET.SDK/13.1.0`, `net9.0-windows`, `Version` `0.11.0.19`, and lockfile restore (`packages.lock.json`).
- Evidence: the next upstream commit moving `Dalamud.NET.SDK` is `0528609b4167e50bef591a4166420a2d0249140e` ("7.4", 2025-12-19), whose first parent is the base. It moves `Dalamud.NET.SDK` from `13.1.0` to `14.0.1` and updates the `LivePose` submodule to API 14.
- Submodules: `LivePose` at `752d9a87f04e976e75246506c42a28c808fd5ee8` (`LivePose/LivePose/LivePose.csproj` uses `Dalamud.NET.SDK/13.1.0` and `net9.0-windows`).
- Other remotes compared: `reference` (<https://github.com/cycleapple/SimpleHeels>, branch `api13-tw`, tip `8bb08300c685602ccd52b2bb0570b99d56261382`, merged from upstream at `cd79efd4572f0661c9a66eafc53dbc4b68e35f04`, 2025-08-06). Its `AddChatLinkHandler` command-ID fix in `ConfigWindow.cs` (`93c2f4a`) was already fixed upstream in base `1d4d6fcdc`; its `DalamudLibPath` fallback in `SimpleHeels.csproj` (`93c2f4a`) is unnecessary when building with `-p:DalamudLibPath`; its Traditional Chinese UI localization and version bump (`8bb0830`, `0.10.7.4` -> `0.10.7.5`) were skipped.

## Changes

- `Util.cs`: In `Utils.IsPlayerWorld(this World world)`, fall back to checking `!world.InternalName.Data.IsEmpty && char.IsUpper((char)world.InternalName.Data.Span[0])` when `world.Name` does not start with an uppercase ASCII character. On the Taiwan client's `World` sheet, all eight live worlds on DataCenter 151 (`陸行鳥`, rows `4028`–`4035`: `伊弗利特`–`泰坦`) have `IsPublic = false` and UTF-8 Traditional Chinese names whose lead byte fails `char.IsUpper`, omitting every Taiwan world from the world dropdowns in `ConfigWindow.cs`. Checking `InternalName` (`TcIfrit`–`TcTitan`) restores all Taiwan worlds while preserving upstream behavior on global worlds and continuing to exclude lowercase dev worlds (`t-euteles`–`td-ornatus`) and `DataCenter.RowId == 0` entries.
- Traditional Chinese (Taiwan) interface localization: added `Loc.cs` (`Loc.Init` in the `Plugin` constructor, `Loc.Dispose` in `Plugin.Dispose`), embedded `Localization/zh-TW.json` (403 catalog entries) in `SimpleHeels.csproj`, recorded the string audit in `docs/zh-TW-inventory.tsv`, and wrapped player-facing strings with `Loc.T`/`Loc.F` in `ApiProvider.cs`, `Changelog.cs`, `ConfigWindow.cs`, `Debug/ExtraDebug.cs`, `EmoteIdentifier.cs`, `HotkeyHelper.cs`, `PerformanceMonitors.cs`, `Plugin.cs` (including the `/heels` help message and chat output), `TempOffsetOverlay.cs` and `Utility/SimpleJsonViewer.cs`. The catalog applies only while Dalamud's `UiLanguage` is `tw`; any other language shows the English text. Five `Loc.F` arguments that were nullable inside the original interpolations get `?? string.Empty`, which is what the interpolation printed for null. Hard-coded: `Punchline` and `Description` in `SimpleHeels.json`. Not translated: command tokens, window names, the stored default group labels (`New Group`, `Group from {0}@{1}`), and the `(+ {1} other{2})` emote preview, which composes an English plural suffix.
- Traditional Chinese gap pass: replaced `ModelSlot` enum interpolation in `ConfigWindow.cs` (`Top`, `Legs`, `Feet`) and `DisplayType` enum interpolation in `PerformanceMonitors.cs` (`Milliseconds`, `Ticks`) with explicit localized switches; split the linked-emote preview `(+ {1} other{2})` into singular/plural `Loc.F` templates; and localized the `TempOffsetOverlay` window title (`{0} | Temp Offset###SimpleHeelsTempOffset`) in `Plugin.cs`. Updated `Localization/zh-TW.json` (411 entries) and `docs/zh-TW-inventory.tsv`.
- Traditional Chinese review fixes on the gap pass: added `Loc.Label` to `Loc.cs`; the temp offset overlay keeps upstream's window title and ID (`{Name} | Temp Offset`; the overlay draws without a title bar, so the gap pass's translated title with a new ID was never visible and lost the saved position); the equip slot and performance display-type combos translate the preview and draw items with `Loc.Label`. Translation review: the `Top` slot reads 上衣, as `Top:` and `[Top]` do.
- Kept-English decisions: the missing-row fallbacks `EmoteMode#{0}` (`EmoteIdentifier.cs`) and `World#{0}` (world combo in `ConfigWindow.cs`) and the default group labels `New Group` (`GroupConfig.cs`) and `Group from {0}@{1}` (`ConfigWindow.cs`) go through `Loc.T`/`Loc.F`, so a group created under `tw` gets a Chinese default label; the game World reads 伺服器 per the glossary (world combo labels, the Copy Character Config hint, the `renamechar` and `identity` help placeholders, the `World not found` chat errors, a changelog line).
- Translation breakage fix: new groups are labelled `New Group` and `Group from <name>@<world>` in English again (`GroupConfig.cs`, `ConfigWindow.cs`), as saved in the config; `ConfigWindow.GroupLabel` translates exactly these two defaults where the group list and its Delete entry draw them. The group context-popup ID and the Group Label input keep the saved text.

## Build and package

`$DALAMUD_HOME` (machine-local environment variable) points at the Taiwan Dalamud API 13 injector directory. Pass it explicitly as `DalamudLibPath`.

Build command, run from the repository root:

```bash
dotnet restore SimpleHeels.csproj --locked-mode "-p:DalamudLibPath=$DALAMUD_HOME/" --nologo
dotnet build SimpleHeels.csproj -c Release --no-restore "-p:DalamudLibPath=$DALAMUD_HOME/" --nologo
```

Last verified build: 2026-11-27, commit `1c95c90802dee89d6f7764475ab953261a4af7d6` (only documentation sits on top of it, so the source is identical to that commit):

- `DalamudApiLevel`: 13.
- `AssemblyVersion`: `0.11.0.19`.
- Package: `bin/Release/SimpleHeels/latest.zip`.
- `latest.zip` SHA-256: `42134979edfa7af7ecb5ee05198476c4781ca58a078359118e8ff42ebfad9d30`.

Mechanical checks on the Taiwan client data:

- Signature scan against Taiwan `ffxiv_dx11.exe`: 15 patterns (15 distinct), 0 missing (6 in `Plugin.cs`, 9 in `LivePose`), each matching uniquely once.
- Ad-hoc focused verification against Taiwan `game/sqpack`: before the `Util.cs` fix, 0/8 live Taiwan worlds passed `IsPlayerWorld()`; after the fix, 8/8 live Taiwan worlds (`4028`–`4035`) return `true` and dev/contents worlds (`4020`, `4021`, `4023`, `4024`, `4003`, `4036`) return `false`. All LivePose custom sheets (`BrioActionTimeline`, `BrioCharaMakeType`, `BrioHairMakeType`) and `chara/xls/charamake/human.cmp` loaded cleanly under `Lumina.Data.Language.TraditionalChinese` (`8`).

## Runtime verification

Confirmed in game: none.

Pending in the Taiwan client:

- Load and reload SimpleHeels; verify all six hooks in `Plugin.cs` (`CloneActor`, `SetDrawOffset`, `SetDrawRotation`, `TerminateCharacter`, `SetMode`, `UpdateMountedPositions`) attach and work without errors.
- Open `/heels`, configure footwear/emote/temp offsets, and test the GPose/cutscene chat link handlers (`AddChatLinkHandler` command IDs `1000` and `1001`).
- Verify Taiwan worlds (`陸行鳥`: `伊弗利特`–`泰坦`) appear and save properly in both `ConfigWindow.cs` world dropdowns (Group Assignment character matching and Copy Character Config) and in `/heels identity` and `/heels renamechar`.
- Verify plugin-defined fixed memory offsets outside `FFXIVClientStructs`: `Plugin.Attach` (`Plugin.cs`, size `0x78`, offsets `0x50`/`0x58`/`0x60`) during mounted position updates, plus (when the optional LivePose module is enabled) LivePose's nine hooks and plugin-defined structs (`BrioCharacterBase`, `BrioHuman`, `BrioCamera`, `ActorCustomize`, `ActorEquipment`, `IKService` Havok structs, and `BrioHairMakeType` offset `0xBC0`).
- Localization: with Dalamud's language set to `tw`, open `/heels` and check the config window (plugin options, group assignments, equipment and emote offset tables including Model Path equip slot combo and linked-emote count preview, tooltips, changelog), the temp offset overlay window title and controls, `/heels temp help` and its error messages, and the GPose/cutscene hidden-window chat notice in Traditional Chinese; then switch Dalamud to English and check the same windows and messages revert to English.
- Review fixes: the temp offset overlay keeps its saved position and size after updating; with `tw`, the Model Path slot combo shows 上衣, 腿部, 腳部.
- Kept-English decisions: under `tw`, a new group is named 新群組 and a group made from a character 來自 <name>@<world> 的群組; the world combo and Copy Character Config read 伺服器; `/heels` help shows `[伺服器]`; with English all of these are upstream's text, and groups saved earlier keep their names.
- Translation breakage fix: under `tw`, create a group and a group from a character: the list reads 新群組 and 來自 <name>@<world> 的群組, the Group Label field and the saved config hold `New Group` / `Group from <name>@<world>`, and right-click Delete still works; switch to English: the list reads the English labels, unchanged.

## Rebase policy

Do not fast-forward `api13` across the API 14 transition `0528609b4167e50bef591a4166420a2d0249140e`; the base is its first parent, so no newer upstream revision stays on API 13. Review and cherry-pick later upstream fixes individually, only after verifying API 13 and Taiwan client binary compatibility. Keep the base above when rebuilding or distributing this branch.
