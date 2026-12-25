# PoE2 Data Manifest Summary

- Generated UTC: `2026-12-25T17:13:34+00:00`
- Source priority: GGG passive tree -> RePoE PoE2 -> PoB-data PoE2 -> community sources only as benchmarks

## Download results

| Status | File | Records | Size | Source |
|---|---|---:|---:|---|
| OK | `sources/ggg/passive_tree_data.json` | 10 | 5,366,995 | https://raw.githubusercontent.com/grindinggear/poe2-skilltree-export/main/data.json |
| OK | `sources/repoe_poe2/skill_gems.json` | 1,494 | 1,760,924 | https://repoe-fork.github.io/poe2/skill_gems.json |
| OK | `sources/repoe_poe2/skills.json` | 10,026 | 37,002,721 | https://repoe-fork.github.io/poe2/skills.json |
| OK | `sources/repoe_poe2/gem_tags.json` | 72 | 1,883 | https://repoe-fork.github.io/poe2/gem_tags.json |
| OK | `sources/repoe_poe2/active_skill_types.json` | 320 | 6,982 | https://repoe-fork.github.io/poe2/active_skill_types.json |
| OK | `sources/repoe_poe2/cost_types.json` | 18 | 1,769 | https://repoe-fork.github.io/poe2/cost_types.json |
| OK | `sources/repoe_poe2/keywords.json` | 1,179 | 312,735 | https://repoe-fork.github.io/poe2/keywords.json |
| OK | `sources/repoe_poe2/base_items.json` | 5,957 | 8,914,745 | https://repoe-fork.github.io/poe2/base_items.json |
| OK | `sources/repoe_poe2/item_classes.json` | 124 | 16,808 | https://repoe-fork.github.io/poe2/item_classes.json |
| OK | `sources/repoe_poe2/tags.json` | 1,363 | 29,677 | https://repoe-fork.github.io/poe2/tags.json |
| OK | `sources/repoe_poe2/tag_details.json` | 1,363 | 102,045 | https://repoe-fork.github.io/poe2/tag_details.json |
| OK | `sources/repoe_poe2/mods.json` | 18,770 | 14,922,425 | https://repoe-fork.github.io/poe2/mods.json |
| OK | `sources/repoe_poe2/mods_by_base.json` | 85 | 6,732,625 | https://repoe-fork.github.io/poe2/mods_by_base.json |
| OK | `sources/repoe_poe2/characters.json` | 12 | 6,985 | https://repoe-fork.github.io/poe2/characters.json |
| OK | `sources/repoe_poe2/ascendancies.json` | 37 | 7,438,663 | https://repoe-fork.github.io/poe2/ascendancies.json |
| OK | `sources/repoe_poe2/uniques.json` | 518 | 197,775 | https://repoe-fork.github.io/poe2/uniques.json |
| OK | `sources/repoe_poe2/stats_by_file.json` | 28,313 | 15,732,206 | https://repoe-fork.github.io/poe2/stats_by_file.json |
| OK | `sources/repoe_poe2/stat_value_handlers.json` | 93 | 432,512 | https://repoe-fork.github.io/poe2/stat_value_handlers.json |
| OK | `sources/pob_data_poe2/Gems.json` | 1,245 | 733,821 | https://repoe-fork.github.io/pob-data/poe2/Gems.json |
| OK | `sources/pob_data_poe2/ModItem.json` | 2,674 | 1,212,438 | https://repoe-fork.github.io/pob-data/poe2/ModItem.json |
| OK | `sources/pob_data_poe2/ModRunes.json` | 319 | 370,390 | https://repoe-fork.github.io/pob-data/poe2/ModRunes.json |
| OK | `sources/pob_data_poe2/ModJewel.json` | 398 | 174,194 | https://repoe-fork.github.io/pob-data/poe2/ModJewel.json |
| OK | `sources/pob_data_poe2/ModCharm.json` | 51 | 19,122 | https://repoe-fork.github.io/pob-data/poe2/ModCharm.json |
| OK | `sources/pob_data_poe2/ModFlask.json` | 78 | 33,441 | https://repoe-fork.github.io/pob-data/poe2/ModFlask.json |
| OK | `sources/pob_data_poe2/QueryMods.json` | 9 | 889,890 | https://repoe-fork.github.io/pob-data/poe2/QueryMods.json |
| OK | `sources/pob_data_poe2/SkillStatMap.json` | 973 | 196,804 | https://repoe-fork.github.io/pob-data/poe2/SkillStatMap.json |
| OK | `sources/pob_data_poe2/TradeSiteStats.json` | 10 | 1,319,271 | https://repoe-fork.github.io/pob-data/poe2/TradeSiteStats.json |
| OK | `sources/pob_data_poe2/Costs.json` | 19 | 2,437 | https://repoe-fork.github.io/pob-data/poe2/Costs.json |
| OK | `sources/pob_data_poe2/Misc.json` | 23 | 26,990 | https://repoe-fork.github.io/pob-data/poe2/Misc.json |
| OK | `sources/pob_data_poe2/Minions.json` | 32 | 36,250 | https://repoe-fork.github.io/pob-data/poe2/Minions.json |

## Generated compact indexes

| Index | Records | Size | Recommended for Claude Project Knowledge? |
|---|---:|---:|---|
| `CLAUDE_DATA_HUB_INSTRUCTIONS.md` | 1 | 951 | YES |
| `gem_index.json` | 14,130 | 2,691,813 | YES |
| `item_base_index.json` | 8,807 | 1,852,966 | YES |
| `manifest_summary.md` | 1 | 5,606 | YES |
| `misc_index.json` | 30,253 | 6,073,522 | OPTIONAL |
| `mod_index.json` | 21,548 | 6,009,631 | YES, if size allows |
| `passive_tree_edges.json` | 5,588 | 257,152 | ONLY when exact pathing is needed |
| `passive_tree_full_compact.json` | 5,630 | 768,654 | ONLY when exact small-node routing is needed |
| `passive_tree_key_nodes.json` | 5,464 | 760,954 | YES |
| `rune_mod_index.json` | 319 | 36,817 | YES |
| `unique_index.json` | 518 | 67,493 | YES |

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