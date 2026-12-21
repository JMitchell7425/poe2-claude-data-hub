# PoE2 Data Manifest Summary

- Generated UTC: `2026-12-21T19:48:14+00:00`
- Source priority: GGG passive tree -> RePoE PoE2 -> PoB-data PoE2 -> community sources only as benchmarks

## Download results

| Status | File | Records | Size | Source |
|---|---|---:|---:|---|
| OK | `sources/ggg/passive_tree_data.json` | 10 | 5,332,408 | https://raw.githubusercontent.com/grindinggear/poe2-skilltree-export/main/data.json |
| OK | `sources/repoe_poe2/skill_gems.json` | 1,492 | 1,758,806 | https://repoe-fork.github.io/poe2/skill_gems.json |
| OK | `sources/repoe_poe2/skills.json` | 9,976 | 36,869,486 | https://repoe-fork.github.io/poe2/skills.json |
| OK | `sources/repoe_poe2/gem_tags.json` | 72 | 1,883 | https://repoe-fork.github.io/poe2/gem_tags.json |
| OK | `sources/repoe_poe2/active_skill_types.json` | 320 | 6,982 | https://repoe-fork.github.io/poe2/active_skill_types.json |
| OK | `sources/repoe_poe2/cost_types.json` | 18 | 1,769 | https://repoe-fork.github.io/poe2/cost_types.json |
| OK | `sources/repoe_poe2/keywords.json` | 1,174 | 311,963 | https://repoe-fork.github.io/poe2/keywords.json |
| OK | `sources/repoe_poe2/base_items.json` | 5,921 | 8,855,833 | https://repoe-fork.github.io/poe2/base_items.json |
| OK | `sources/repoe_poe2/item_classes.json` | 124 | 16,808 | https://repoe-fork.github.io/poe2/item_classes.json |
| OK | `sources/repoe_poe2/tags.json` | 1,364 | 29,690 | https://repoe-fork.github.io/poe2/tags.json |
| OK | `sources/repoe_poe2/tag_details.json` | 1,364 | 102,111 | https://repoe-fork.github.io/poe2/tag_details.json |
| OK | `sources/repoe_poe2/mods.json` | 18,698 | 14,869,990 | https://repoe-fork.github.io/poe2/mods.json |
| OK | `sources/repoe_poe2/mods_by_base.json` | 85 | 6,604,081 | https://repoe-fork.github.io/poe2/mods_by_base.json |
| OK | `sources/repoe_poe2/characters.json` | 12 | 6,985 | https://repoe-fork.github.io/poe2/characters.json |
| OK | `sources/repoe_poe2/ascendancies.json` | 37 | 7,438,663 | https://repoe-fork.github.io/poe2/ascendancies.json |
| OK | `sources/repoe_poe2/uniques.json` | 517 | 197,402 | https://repoe-fork.github.io/poe2/uniques.json |
| OK | `sources/repoe_poe2/stats_by_file.json` | 28,255 | 15,701,564 | https://repoe-fork.github.io/poe2/stats_by_file.json |
| OK | `sources/repoe_poe2/stat_value_handlers.json` | 93 | 432,035 | https://repoe-fork.github.io/poe2/stat_value_handlers.json |
| OK | `sources/pob_data_poe2/Gems.json` | 1,244 | 733,207 | https://repoe-fork.github.io/pob-data/poe2/Gems.json |
| OK | `sources/pob_data_poe2/ModItem.json` | 2,672 | 1,211,379 | https://repoe-fork.github.io/pob-data/poe2/ModItem.json |
| OK | `sources/pob_data_poe2/ModRunes.json` | 318 | 361,674 | https://repoe-fork.github.io/pob-data/poe2/ModRunes.json |
| OK | `sources/pob_data_poe2/ModJewel.json` | 398 | 174,194 | https://repoe-fork.github.io/pob-data/poe2/ModJewel.json |
| OK | `sources/pob_data_poe2/ModCharm.json` | 51 | 19,122 | https://repoe-fork.github.io/pob-data/poe2/ModCharm.json |
| OK | `sources/pob_data_poe2/ModFlask.json` | 78 | 33,441 | https://repoe-fork.github.io/pob-data/poe2/ModFlask.json |
| OK | `sources/pob_data_poe2/QueryMods.json` | 9 | 886,720 | https://repoe-fork.github.io/pob-data/poe2/QueryMods.json |
| OK | `sources/pob_data_poe2/SkillStatMap.json` | 973 | 196,804 | https://repoe-fork.github.io/pob-data/poe2/SkillStatMap.json |
| OK | `sources/pob_data_poe2/TradeSiteStats.json` | 10 | 1,296,136 | https://repoe-fork.github.io/pob-data/poe2/TradeSiteStats.json |
| OK | `sources/pob_data_poe2/Costs.json` | 19 | 2,437 | https://repoe-fork.github.io/pob-data/poe2/Costs.json |
| OK | `sources/pob_data_poe2/Misc.json` | 23 | 26,855 | https://repoe-fork.github.io/pob-data/poe2/Misc.json |
| OK | `sources/pob_data_poe2/Minions.json` | 32 | 36,250 | https://repoe-fork.github.io/pob-data/poe2/Minions.json |

## Generated compact indexes

| Index | Records | Size | Recommended for Claude Project Knowledge? |
|---|---:|---:|---|
| `CLAUDE_DATA_HUB_INSTRUCTIONS.md` | 1 | 951 | YES |
| `gem_index.json` | 14,077 | 2,683,063 | YES |
| `item_base_index.json` | 8,773 | 1,841,344 | YES |
| `manifest_summary.md` | 1 | 5,588 | YES |
| `misc_index.json` | 30,190 | 6,060,282 | OPTIONAL |
| `mod_index.json` | 21,474 | 5,990,044 | YES, if size allows |
| `passive_tree_edges.json` | 5,570 | 256,245 | ONLY when exact pathing is needed |
| `passive_tree_full_compact.json` | 5,593 | 763,637 | ONLY when exact small-node routing is needed |
| `passive_tree_key_nodes.json` | 5,427 | 755,937 | YES |
| `rune_mod_index.json` | 318 | 36,727 | YES |
| `unique_index.json` | 517 | 67,364 | YES |

## Claude Project Knowledge recommendation

Add these first:

- `build_knowledge/manifest_summary.md`
- `build_knowledge/CLAUDE_DATA_HUB_INSTRUCTIONS.md`
- `build_knowledge/compact/passive_tree_key_nodes.json`
- `build_knowledge/compact/gem_index.json`
- `build_knowledge/compact/item_base_index.json`
- `build_knowledge/compact/rune_mod_index.json`
- `build_knowledge/compact/unique_index.json`

Add only if space allows:

- `build_knowledge/compact/mod_index.json`
- `build_knowledge/compact/misc_index.json`
- `build_knowledge/compact/passive_tree_edges.json`

Do not add raw `sources/ggg/passive_tree_data.json` to Claude Project Knowledge unless absolutely necessary; it is large.

## Usage rules

- Passive claims: use GGG source data or compact passive indexes.
- Skill/gem claims: use `gem_index.json` and relevant raw source files if needed.
- Gear/mod/rune/unique claims: use item, mod, rune, and unique indexes.
- If the local data does not support a claim, label it unverified.