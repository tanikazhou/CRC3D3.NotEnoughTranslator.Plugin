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

## Pull requests to upstream

None yet.

## Requirements

The same as upstream, plus one setting. `BepInEx/config/BepInEx.cfg` must have `HideManagerGameObject = true`. With the setting off, CRC3D3 destroys the BepInEx manager object at startup, and the plugin can unload itself.

## License

BSD 3-Clause, the same as upstream. See [LICENSE](LICENSE).
