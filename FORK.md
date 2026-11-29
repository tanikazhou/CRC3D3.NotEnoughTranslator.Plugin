# NotEnoughTranslator: tnkz fork

This repository is a fork of [CRC3D3.NotEnoughTranslator.Plugin](https://github.com/MeidoPromotionAssociation/CRC3D3.NotEnoughTranslator.Plugin) by MeidoPromotionAssociation. It adds features for CRC3D3. Each feature is kept on its own branch, so that it can become a separate pull request to upstream later. Upstream owns the design. This fork follows upstream's rules and conventions.

The upstream [README](README.md) and the documents in [Document/](Document/) describe the plugin. This file describes only what the fork changes.

## Branches

| Branch | Content |
| --- | --- |
| `main` | Upstream `main`, unchanged. It only follows upstream. |
| `tnkz/main` | The default branch of the fork: upstream `main`, plus this file, plus the merged feature branches. |
| `tnkz/<topic>` | One feature, based on upstream `main`. Its diff against upstream is exactly one possible pull request. |

When upstream `main` moves, the fork rebuilds every `tnkz/*` branch on the new `main`, `tnkz/main` included, and force-pushes it. A clone of an older state then cannot fast-forward. Fetch the branch again and reset your copy to it.

## Features in `tnkz/main`

### Random names (`tnkz/random-names`)

NET can translate the random names on the heroine and protagonist edit screens: the default last and first names when a screen opens, and the names from the random buttons (last name, first name and nickname).

- Folder: `BepInEx/NotEnoughTranslator/RandomName`, with JSONL rows that have `original` and `text`, exact matches only. These rows never enter the `Text` dictionary. Upstream's UI text hook translates every label that equals a `Text` row, so a name there would also change a label that shows a typed name.
- Hooks: a postfix on the three default-name getters of `MaidRandomName`, and a postfix on `SetRandomName(string)` of the four name panels. The button hook writes the translation into the input field of the pressed button, and the game stores it as it stores a typed name. A name that the player typed is never translated. Upstream's UI text hook skips input fields, so it does not reach these names.
- Switch: `8RandomName/Enabled`, on by default in `tnkz/main`. The topic branch has it off, because the button hook reads private game fields and the game stores the translated name in the save.
- Not translated: the default nickname when a screen opens. It is the cast's own nickname from the cast data, not a random name. Names that are already stored do not change.
- Tested in the second trial: the getters and all three buttons on the initial edit screens. In the retail game 1.0.0 (2026-11-28), the install checks of both hooks pass with the old build. Not seen on screen yet: the protagonist and heroine status panels.

The details are in the [translation guide](Document/English/TranslationGuide.md), section 9, and in the [module architecture](Document/English/ModuleArchitecture.md).

## Pull requests to upstream

None yet.

## Requirements

The same as upstream, plus one setting. `BepInEx/config/BepInEx.cfg` must have `HideManagerGameObject = true`. With the setting off, CRC3D3 destroys the BepInEx manager object at startup, and the plugin can unload itself.

## License

BSD 3-Clause, the same as upstream. See [LICENSE](LICENSE).
