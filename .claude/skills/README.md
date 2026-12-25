# Third-party skills

Copied from public repositories (MIT, except `frontend-design`, which is Apache 2.0) so every Claude session on this project loads them.

| Folder | Source | Version | Commit |
|---|---|---|---|
| `frontend-design` | [anthropics/skills](https://github.com/anthropics/skills) | n/a | `719bc4d770751e89b8937629f83a2f87bcdef070` |
| `ui-ux-pro-max` | [nextlevelbuilder/ui-ux-pro-max-skill](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill) | 2.15.0 | `b3e87f8afed9e67261a0b35991abff1385977e13` |
| `design-motion-principles` | [kylezantos/design-motion-principles](https://github.com/kylezantos/design-motion-principles) | 2.1.1 | `4a9ca879f24a361f4dca4174fe2da0f67b5ddee3` |

## Differences from upstream

- `frontend-design` is complete. The repository's other skills are not installed.
- `ui-ux-pro-max` omits `scripts/tests` and adds the upstream `LICENSE`. The repository's six other skills (banner, brand, design, design-system, slides, ui-styling) are not installed.
- `design-motion-principles` is complete, with the upstream `LICENSE` added.

Review the upstream diff before updating. These files are instructions that Claude follows.
