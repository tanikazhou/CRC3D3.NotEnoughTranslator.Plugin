# NotEnoughTranslator Module Architecture

[简体中文](../简体中文_SimplifiedChinese/模块架构.md) | [Home](../../README.md) | [Translation and resource guide](TranslationGuide.md)

This document describes the current foundation for plugin development and integration. See the [translation guide](TranslationGuide.md) for resource formats and translation-pack authoring.

## 1. Current Scope

| Module | Implemented | Not yet connected or verified |
| --- | --- | --- |
| UI | I2 CSV terms and refresh, replacement and dumping of individual uGUI sprites including atlas entries, TMP font replacement and fallback | In-game UI coverage |
| General text | JSONL loading, KAG and UI contextual exact matching, regex replacement, query API, KAG tags, TMP and uGUI display hooks, legacy TextMesh scene and fishing UI hooks | In-game coverage and XUAT interaction |
| Texture replacement | PNG / JPG / JPEG indexing, reading data by texture name, in-place replacement at the sprite load entry and on uGUI image assignment, original dumps on a miss, reload and unload | Atlas sub-rects, non-Texture2D textures, and asynchronous load paths |
| Random names (opt-in) | JSONL loading, getter and button postfixes | In-game check of every caller |

This is a foundation, not a claim of complete game text or image coverage. Each module can be enabled or disabled independently.

XUAT interop is shared infrastructure, not another translation module. It protects recorded NET translations but does not supply the missing general text display hooks.

## 2. Design Constraints

- Do not register languages, add a `LanguageSource`, or modify the game language or `Product.supportMultiLanguage`.
- Do not provide JAT-style translation-language selection or multilingual-string splitting. A pack supplies the text to display directly.
- Do not use LRU or text hit/miss caches. Compile regex rules during loading and match them directly during queries.
- XUAT protection records returned translations only, without caching source-to-result queries or adding, detecting, or stripping special markers.
- Use .NET regex syntax with secondary exact translation of captures, without custom `Unescape` processing.
- Read JSONL only in the general text module; do not introduce a TXT compatibility layer. The random-name module uses the same JSONL format.
- Target CRC3D3's Unity text components and resource APIs.
- Translate at display or query boundaries, without modifying the game's business data in place.

## 3. Data Flow

Paths below are relative to `BepInEx/NotEnoughTranslator`. They follow JAT's module boundaries without a language directory:

| Module | Resource loading | Dump output |
| --- | --- | --- |
| UI / I2 | `UI/Text` | `Dump/UI/Text` |
| UI sprites | `UI/Sprite` | |
| General text | `Text` | `Dump/Text` |
| Texture replacement | `Texture` | `Dump/Texture` |
| Random names | `RandomName` | None |

Each loader scans only its own resource subtree, never the shared root or dump directories. ZIP packs must also be placed in the corresponding text module's subtree.

```text
UI/Text: CSV / ZIP
  -> AsyncTranslationLoader
  -> TranslationLoadResult.I2Terms
  -> UITranslateManager
  -> UITextTranslatePatch
  -> I2 display flow

UI/Sprite: images
  -> TextureReplacementCatalog path index
  -> UITranslateManager
  -> UISpriteReplacePatch (Image.sprite / Image.overrideSprite / Image.OnEnable)

Text: JSONL / ZIP
  -> AsyncTranslationLoader
  -> TextTranslations / ContextualTextTranslations / TextRegexTranslations
  -> TextTranslateManager
  -> TextTranslatePatch (KAG and system-message fallback)
  -> UiTextDisplayPatch (TMP / uGUI / TextMesh)

Images under Texture
  -> TextureReplacementCatalog path index
  -> TextureReplaceManager
  -> TextureReplacePatch (AssetBundle.LoadAsset(string, Type) / Image.sprite)

RandomName: JSONL / ZIP
  -> AsyncTranslationLoader
  -> TextTranslations (regex rows ignored)
  -> RandomNameTranslateManager (ScopedLookupCatalog)
  -> RandomNameTranslatePatch -> Random-name getters, before the game stores the name
  -> RandomNameButtonTranslatePatch -> SetRandomName on four name panels, writes the selected input field
```

The two text modules share loading infrastructure, but keep their resource channels and consumers separate. `TranslationCatalog` handles exact and regex queries; `ResourceModule<T>` manages loading tasks and publishes results on the main thread.

## 4. UI / I2 Query Overrides

The target is CRC's `LocalizationManager.TryGetTranslation`, including its `Localize.AdvancedFormat` parameter. A signature mismatch logs an error and disables the I2 hook.

Query behavior:

1. Preserve the original result when `overrideLanguage` is specified. Nested term queries within that call are also left unchanged.
2. Preserve the original translation and success flag when the custom dictionary has no match.
3. Do not replace resource identifiers as text when the original term metadata describes a non-text type.
4. On a match, apply localization parameters, RTL processing, and `AdvancedFormat.Format` to the new translation under the original conditions.
5. Replace the translation and set the success flag only after processing succeeds and the result is not blank.
6. On a processing exception, preserve the original result and warn only once per term per resource load.

There is no need to change the game's language list, language indices, or Source priority. See the [translation guide](TranslationGuide.md) for UI translation formatting requirements.

## 5. Lifecycle and Threading

Each manager provides `Init` / `Reload` / `Unload`, called on Unity's main thread. Resource loading is completion-driven, with no per-frame `Tick` calls.

- Translation-file reading, JSON / CSV parsing, regex compilation, and texture-path scanning run in the background without calling Unity APIs.
- Awaiting a load captures Unity's synchronization context; completion resumes on the main thread to publish the result, without polling task status.
- Reloading keeps the previous snapshot available. Cancelled or obsolete tasks cannot publish stale results.
- File-reading failures retain the previous snapshot. Successfully loading an empty directory clears that module's old resources.
- Texture bytes are read when queried, without caching image contents; path scanning and image reading are separate stages.
- Configuration-change events post reload requests to the main thread, coalescing pending requests. The plugin's `Update` only checks reload and dump-flush shortcuts; it never polls resource loading, dump buffers, or interop initialization.

### Display Refresh

After publishing UI resources, the module calls `LocalizeAll(true)` if `LocalizeManager.isSetupCompleted` is already true. Otherwise, a postfix on that property's setter triggers the pending refresh when setup completes, without a frame loop.

When UI translation is enabled, `UITranslateManager.Init` installs both the I2 translation hook and the localization-readiness hook. `Unload` removes the translation hook but retains readiness callbacks, so disabling UI translation before setup completes does not lose a pending native refresh. On plugin destruction, `UITranslateManager.Shutdown` unloads the UI module, clears pending refresh state, and removes the readiness hook. The plugin entry point only calls manager lifecycle methods; it does not manage UI patches directly. None of these operations switches the game's language.

If the game has no original translation for a term, a null I2 result merely leaves the component's current text unchanged; it does not guarantee restoration of an earlier value.

The UI sprite switch controls its own resource snapshot. The manager indexes `UI/Sprite` in the background and publishes it on the Unity thread. `UISpriteReplacePatch` decodes an image on its first hit and reuses the generated sprite for the same original Sprite object. It runs before the whole-texture hook on `Image.sprite`, which skips sprites owned by the UI module. Reload and disable restore base and override references before freeing generated resources. The override field is read directly to distinguish an empty slot from the getter's base-sprite fallback.

The UI manager loads configured TMP fonts on Unity's main thread at startup. `TmpFontReplacePatch` registers the fallback with `TMP_Settings` and applies the primary font when TMP components enable or reload their font. Its configuration takes effect on game restart. [Font setup](../../README.md#using-a-textmesh-pro-font)

After publication, general text refreshes active labels from their sources. A weak component record holds the source while the component displays its NET translation, so reloading or disabling the module can replace or restore it. Prefab labels are also checked on enable. Scenario text uses the new catalog when it is next read from KAG, and texture replacements apply the next time an asset loads. The random-name module affects only names generated after a reload; names already stored do not change.

### Harmony Patch IDs

Following JAT, each patch class declares an explicit, stable, lowercase `HarmonyId`. Prefixes, postfixes, and finalizers in the same patch class share that owner ID; different patch classes use separate IDs. Installation, failure rollback, and unloading use the same Harmony instance, and `UnpatchSelf()` removes only that owner's patches.

| Patch owner | Harmony ID |
| --- | --- |
| `UITextTranslatePatch` | `github.meidopromotionassociation.crc3d3.notenoughtranslator.plugin.hooks.ui.uitexttranslatepatch` |
| `LocalizationReadyPatch` | `github.meidopromotionassociation.crc3d3.notenoughtranslator.plugin.hooks.ui.localizationreadypatch` |
| `UISpriteReplacePatch` | `github.meidopromotionassociation.crc3d3.notenoughtranslator.plugin.hooks.ui.uispritereplacepatch` |
| `TmpFontReplacePatch` | `github.meidopromotionassociation.crc3d3.notenoughtranslator.plugin.hooks.ui.tmpfontreplacepatch` |
| `TextureReplacePatch` | `github.meidopromotionassociation.crc3d3.notenoughtranslator.plugin.hooks.texture.texturereplacepatch` |
| `TextTranslatePatch` | `github.meidopromotionassociation.crc3d3.notenoughtranslator.plugin.hooks.text.texttranslatepatch` |
| `UiTextDisplayPatch` | `github.meidopromotionassociation.crc3d3.notenoughtranslator.plugin.hooks.text.uitextdisplaypatch` |
| `XUATInterop` | `github.meidopromotionassociation.crc3d3.notenoughtranslator.plugin.utils.xuatinterop` |
| `RandomNameTranslatePatch` | `github.meidopromotionassociation.crc3d3.notenoughtranslator.plugin.hooks.status.randomnametranslatepatch` |
| `RandomNameButtonTranslatePatch` | `github.meidopromotionassociation.crc3d3.notenoughtranslator.plugin.hooks.ui.randomnamebuttontranslatepatch` |

These are Harmony owner IDs, not the BepInEx plugin GUID; the plugin GUID remains unchanged. Future patch classes should declare their own IDs rather than reuse a module-level shorthand.

`UITextTranslatePatch` and `TextTranslatePatch` use Harmony attributes and their managers install them with `Harmony.CreateAndPatchAll`. `UiTextDisplayPatch` references the game's `Unity.TextMeshPro.dll` and uses its types and properties directly to patch TMP targets, read and write labels, and identify input fields. It subscribes to scene loading for legacy TextMesh. The system-message queue provides a general-text fallback when the TMP setter hook is unavailable.

I2 callbacks and KAG display methods have a scoped bypass for component translation. Editable labels are preserved, and topic-filter logic reads the original category name while the label displays its translation. UI paths are collected only when the original has a UI-scoped entry or text dumping is active.

## 6. Integration APIs

| Manager | Consumer API | Result |
| --- | --- | --- |
| `UITranslateManager` | `TryGetTranslation(term, out translation)` | Text lookup by I2 term |
| `TextTranslateManager` | `TryGetTranslation(sourceText, out translation)` | Exact matching first, then regex rules |
| `TextureReplaceManager` | `TryGetReplacement(textureName, out data)` | Encoded replacement-image bytes |
| `RandomNameTranslateManager` | `TryGetTranslation(original, out translation)` | Exact match of a generated random name |

All four expose `IsLoaded`, `IsLoading`, `EntryCount`, and `IsHookInstalled`. The text module also exposes `ExactCount` / `RegexCount`; the texture module also exposes `HasReplacement`, which queries the index without reading files. The random-name module also exposes `IsButtonHookInstalled`.

The random-name module is a named exception to the rule "translate at display or query boundaries" (section 2). Both hooks change a value that the game then stores in the character status and the save. The getter postfix changes the default name that the game stores. The button postfix writes the translation into the input field of the pressed button through the field's `text` setter. The game's own `onValueChanged` listener then stores it, as it stores a typed name. NET writes no status member itself. The button hook reads only the field of the pressed button, so a typed name is never translated. For these reasons, the `8RandomName` switch is disabled by default.

The button hook reaches `TMP_InputField.text` through reflection, so the build needs no `Unity.TextMeshPro.dll`. At installation it checks each field of the four panels, in order: the panel declares the instance field, the field type derives from `TMPro.TMP_InputField`, and `TMP_InputField` declares a read-write `string` property `text`. If a check fails, the log names the failed check, and no button patch is installed. A failed field check also names the panel and the field. The manager installs the getter patch and the button patch independently, and logs the state of both.

### Dump Infrastructure

`DumpManager` is shared infrastructure, not another translation module. The plugin initializes its directories once and shuts it down after removing module hooks. A lock protects session deduplication and buffered writes; no timers or frame polling are used.

| API | Purpose |
| --- | --- |
| `UITranslateManager.DumpTerm(term, original)` | Export a missing I2 term after a snapshot is published, including during the first forced UI refresh |
| `DumpManager.DumpTerm(term, original)` | Buffer a caller-confirmed untranslated term as a CSV template |
| `DumpManager.DumpText(original)` | Buffer caller-confirmed untranslated general text as a JSONL template |
| `DumpManager.DumpSprite(spriteName, encodePng)` | Encode and write a single UI sprite on demand if its dump file is absent |
| `DumpManager.DumpTexture(textureName, pngData)` | Write an original PNG using the replacement catalog's filename key, without overwriting existing files; called by the texture patch on a miss |
| `DumpManager.Flush()` | Flush both text buffers and report whether all writes succeeded |

The I2 query hook can export missing text terms. General-text display hooks dump misses after snapshot publication, deduplicating by original and any available KAG or UI context. `IsInTranslationDictionary` remains a side-effect-free probe. The texture patch encodes and dumps the original image on a miss.

Text-write failures retain buffers and attempt to restore the previous file length. PNG output uses a temporary file and a non-overwriting move. Dump deduplication survives resource reloads and is separate from XUAT's translated-output registry; it is not a translation-query cache. Switches, thresholds, and flush triggers are documented in the [resource guide](TranslationGuide.md).

Source entry points:

- [UITranslateManager.cs](../../CRC3D3.NotEnoughTranslator.Plugin/Manger/UITranslateManager.cs)
- [TextTranslateManager.cs](../../CRC3D3.NotEnoughTranslator.Plugin/Manger/TextTranslateManager.cs)
- [TextureReplaceManager.cs](../../CRC3D3.NotEnoughTranslator.Plugin/Manger/TextureReplaceManager.cs)
- [RandomNameTranslateManager.cs](../../CRC3D3.NotEnoughTranslator.Plugin/Manger/RandomNameTranslateManager.cs)
- [ResourceModule.cs](../../CRC3D3.NotEnoughTranslator.Plugin/Loader/ResourceModule.cs)
- [DumpManager.cs](../../CRC3D3.NotEnoughTranslator.Plugin/Manger/DumpManager.cs)

## 7. XUAT Interoperability

Following JAT's decision-hook approach, NET locates the loaded `XUnity.AutoTranslator.Plugin.Core` assembly through reflection. No compile-time XUAT reference or DLL in `lib` is required. Compatible targets are `IsTranslatable` methods returning `bool` with a first parameter of type `string` on these types:

- `Utilities.LanguageHelper`
- `TextTranslationCache`
- `CompositeTextTranslationCache`

A recorded NET output causes `IsTranslatable` to return `false`. Other strings and decision failures use XUAT's normal decision. NET selects contextual translations where the original is written, while the display hook has access to the component or KAG position.

Translation recording and query APIs:

- With interop active, general text `TryGetTranslation` skips recorded NET translations and records successful results before returning them.
- `IsInTranslationDictionary` only probes translation availability without recording candidate results; a probe is not treated as output.
- UI calls `MarkTranslated` only after parameter, RTL, and `AdvancedFormat` processing succeeds, recording final results rather than unexpanded templates.
- Both managers expose `IsNetTranslatedText` and `MarkTranslated`. Future display hooks that further modify a returned value should record the final text they actually submit.
- UI and general text use separate, thread-safe sets with Ordinal matching. Publishing new resources successfully or unloading a module clears its own set; failed loads preserve the previous state.
- These sets only prevent retranslation; they never return cached translations and contain no miss records or LRU logic. No additional normalization, unescaping, or placeholder inference is performed.

Initialization runs from plugin `Start`. Late assembly-load events post a callback to Unity's synchronization context; actual patching runs on the main thread without `Update` polling. Queued callbacks do nothing after interop is unloaded. Without XUAT, NET behaves normally. Incompatible signatures or installation failures produce warnings. Unloading removes only NET's own Harmony patches and unsubscribes from assembly-load events.

`EnableXUATInterop/启用 XUAT 互操作` in `2General` is enabled by default. `XUATInterop.IsInstalled` and `PatchedMethodCount` expose integration status. Reflection compatibility checks do not replace validation with a real XUAT version or the game.

See [XUATInterop.cs](../../CRC3D3.NotEnoughTranslator.Plugin/Utils/XUATInterop.cs) and [TranslatedTextRegistry.cs](../../CRC3D3.NotEnoughTranslator.Plugin/Translation/TranslatedTextRegistry.cs).

## 8. Future Integration Requirements

- General text hooks must replace display values only, without modifying names that double as business keys, CSV data, or game state.
- General-text hooks use the catalog and dump infrastructure through `TextTranslateManager`.
- Isolate I2 call context to avoid translating an I2-produced display value a second time.
- Do not permanently exclude a component merely because it has `Localize`; the game can still assign text to that same component directly.
- Texture integration must create and manage `Texture` / `Sprite` objects on Unity's main thread, with clear ownership of original and replacement resources.
- Do not treat the current query APIs or loaded-entry counts as evidence of in-game coverage.

## 9. Building

Target environment: .NET Framework 4.8 / Unity 2022.3 / BepInEx 5.

Place matching CRC versions of these assemblies in the repository-root `lib` directory:

- `I2.Localization.dll`
- `Assembly-CSharp.dll`
- `Assembly-CSharp-firstpass.dll`
- `WfSystem.FileSystem.dll`
- `UnityEngine.UI.dll`
- `Unity.TextMeshPro.dll`

Run from the repository root:

```powershell
dotnet build CRC3D3.NotEnoughTranslator.Plugin/CRC3D3.NotEnoughTranslator.Plugin.csproj -c Release
```

Async code uses `Task`, without adding a `System.Threading.Tasks.Extensions` / `ValueTask` runtime dependency. A successful build does not replace in-game verification.

CI downloads the assemblies above from the private `MeidoPromotionAssociation/CRC3D3.GameLibs` repository into `lib` before building. That repository keeps one directory per game version. `DEFAULT_VERSION` at the top of `.github/scripts/fetch_game_libs.sh` selects the version and the `GAME_LIBS_VERSION` repository variable can override it. A tag matching `PluginVersion` runs `.github/workflows/release.yml` to package and publish the plugin. The release uses the game's copy of `Unity.TextMeshPro.dll` at runtime.
