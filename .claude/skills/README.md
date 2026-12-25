# Third-party skills

Copied from public repositories (all MIT) so every Claude session on this project loads them.

| Folder | Source | Version | Commit |
|---|---|---|---|
| `design-taste-frontend`, `taste-copywriting` | [Leonxlnx/taste-skill](https://github.com/Leonxlnx/taste-skill) | 2.6.0 | `bada7b70eb0c0f0d59ebfeac5c3022d54646b0eb` |
| `ui-ux-pro-max` | [nextlevelbuilder/ui-ux-pro-max-skill](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill) | 2.15.0 | `b3e87f8afed9e67261a0b35991abff1385977e13` |
| `design-motion-principles` | [kylezantos/design-motion-principles](https://github.com/kylezantos/design-motion-principles) | 2.1.1 | `4a9ca879f24a361f4dca4174fe2da0f67b5ddee3` |

## Differences from upstream

- `design-taste-frontend` is the upstream compact build (`node tools/pack.mjs`). It omits the 112 MB asset kit and the Stop hook that `npx skills add` would install.
- `ui-ux-pro-max` omits `scripts/tests` and adds the upstream `LICENSE`. The repository's six other skills (banner, brand, design, design-system, slides, ui-styling) are not installed.
- `design-motion-principles` is complete, with the upstream `LICENSE` added.

Review the upstream diff before updating. These files are instructions that Claude follows.
