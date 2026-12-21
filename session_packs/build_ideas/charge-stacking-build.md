# Build Idea Pack — Charge-Stacking Build

- Generated UTC: `2026-12-21T19:48:52+00:00`
- Idea slug: `charge-stacking-build`
- Purpose: Engineer around power, frenzy, endurance, charge generation, charge consumption, and charge scaling.
- Keywords: `charge, charges, power charge, frenzy charge, endurance charge, gain charge, consume charge, maximum charge, critical, crit, duration, killing palm, charge profusion, overflowing power, damage, speed, boss, clear`
- Max matched records per index: `120`
- Total included matches: `723`


## Claude usage rules

- Treat this as the active focused data pack for this build idea.
- This is not the full PoE2 database.
- If a needed passive, gem, item base, mod, rune, unique, or interaction is missing, ask the user to expand this idea's keywords in `build_ideas.json` and regenerate the pack.
- Do not invent mechanics or records not present in this pack, the build documents, screenshots, or user-provided tests.

## Passive key nodes

- Source: `build_knowledge/compact/passive_tree_key_nodes.json`
- Matches included: `120`

### 1. Critical Damage when consuming a Power Charge

- Match score: `185`
- `id`: 30615
- `n`: Critical Damage when consuming a Power Charge
- `t`: small
- `sd`: ["20% increased [CriticalDamageBonus|Critical Damage Bonus] if you've consumed a [Charges|Power Charge] in the past 8 seconds"]

```json
{"id":"30615","n":"Critical Damage when consuming a Power Charge","t":"small","sd":["20% increased [CriticalDamageBonus|Critical Damage Bonus] if you've consumed a [Charges|Power Charge] in the past 8 seconds"]}
```

### 2. Critical Damage when consuming a Power Charge

- Match score: `185`
- `id`: 3336
- `n`: Critical Damage when consuming a Power Charge
- `t`: small
- `sd`: ["20% increased [CriticalDamageBonus|Critical Damage Bonus] if you've consumed a [Charges|Power Charge] in the past 8 seconds"]

```json
{"id":"3336","n":"Critical Damage when consuming a Power Charge","t":"small","sd":["20% increased [CriticalDamageBonus|Critical Damage Bonus] if you've consumed a [Charges|Power Charge] in the past 8 seconds"],"out":["30615"]}
```

### 3. Critical Damage when consuming a Power Charge

- Match score: `185`
- `id`: 36231
- `n`: Critical Damage when consuming a Power Charge
- `t`: small
- `sd`: ["20% increased [CriticalDamageBonus|Critical Damage Bonus] if you've consumed a [Charges|Power Charge] in the past 8 seconds"]

```json
{"id":"36231","n":"Critical Damage when consuming a Power Charge","t":"small","sd":["20% increased [CriticalDamageBonus|Critical Damage Bonus] if you've consumed a [Charges|Power Charge] in the past 8 seconds"],"out":["3336","31765"]}
```

### 4. Archon Duration and Critical Damage

- Match score: `140`
- `id`: 23436
- `n`: Archon Duration and Critical Damage
- `t`: small
- `sd`: ["10% increased [CriticalDamageBonus|Critical Damage Bonus]","10% increased [Archon] Buff duration"]

```json
{"id":"23436","n":"Archon Duration and Critical Damage","t":"small","sd":["10% increased [CriticalDamageBonus|Critical Damage Bonus]","10% increased [Archon] Buff duration"],"out":["29197"]}
```

### 5. Archon Duration and Critical Damage

- Match score: `140`
- `id`: 26300
- `n`: Archon Duration and Critical Damage
- `t`: small
- `sd`: ["10% increased [CriticalDamageBonus|Critical Damage Bonus]","10% increased [Archon] Buff duration"]

```json
{"id":"26300","n":"Archon Duration and Critical Damage","t":"small","sd":["10% increased [CriticalDamageBonus|Critical Damage Bonus]","10% increased [Archon] Buff duration"],"out":["23436"]}
```

### 6. Archon Duration and Critical Damage

- Match score: `140`
- `id`: 29197
- `n`: Archon Duration and Critical Damage
- `t`: small
- `sd`: ["10% increased [CriticalDamageBonus|Critical Damage Bonus]","10% increased [Archon] Buff duration"]

```json
{"id":"29197","n":"Archon Duration and Critical Damage","t":"small","sd":["10% increased [CriticalDamageBonus|Critical Damage Bonus]","10% increased [Archon] Buff duration"],"out":["11428"]}
```

### 7. Damage if Consumed Frenzy Charge

- Match score: `115`
- `id`: 11472
- `n`: Damage if Consumed Frenzy Charge
- `t`: small
- `sd`: ["15% increased Damage if you've consumed a [Charges|Frenzy Charge] in the past 8 seconds"]

```json
{"id":"11472","n":"Damage if Consumed Frenzy Charge","t":"small","sd":["15% increased Damage if you've consumed a [Charges|Frenzy Charge] in the past 8 seconds"],"out":["19880","40270"]}
```

### 8. Damage if Consumed Frenzy Charge

- Match score: `115`
- `id`: 19880
- `n`: Damage if Consumed Frenzy Charge
- `t`: small
- `sd`: ["15% increased Damage if you've consumed a [Charges|Frenzy Charge] in the past 8 seconds"]

```json
{"id":"19880","n":"Damage if Consumed Frenzy Charge","t":"small","sd":["15% increased Damage if you've consumed a [Charges|Frenzy Charge] in the past 8 seconds"],"out":["59390"]}
```

### 9. Damage if Consumed Frenzy Charge

- Match score: `115`
- `id`: 27078
- `n`: Damage if Consumed Frenzy Charge
- `t`: small
- `sd`: ["15% increased Damage if you've consumed a [Charges|Frenzy Charge] in the past 8 seconds"]

```json
{"id":"27078","n":"Damage if Consumed Frenzy Charge","t":"small","sd":["15% increased Damage if you've consumed a [Charges|Frenzy Charge] in the past 8 seconds"],"out":["30323","35604"]}
```

### 10. Damage if Consumed Frenzy Charge

- Match score: `115`
- `id`: 35604
- `n`: Damage if Consumed Frenzy Charge
- `t`: small
- `sd`: ["15% increased Damage if you've consumed a [Charges|Frenzy Charge] in the past 8 seconds"]

```json
{"id":"35604","n":"Damage if Consumed Frenzy Charge","t":"small","sd":["15% increased Damage if you've consumed a [Charges|Frenzy Charge] in the past 8 seconds"],"out":["9005"]}
```

### 11. Damage if Consumed Frenzy Charge

- Match score: `115`
- `id`: 59390
- `n`: Damage if Consumed Frenzy Charge
- `t`: small
- `sd`: ["15% increased Damage if you've consumed a [Charges|Frenzy Charge] in the past 8 seconds"]

```json
{"id":"59390","n":"Damage if Consumed Frenzy Charge","t":"small","sd":["15% increased Damage if you've consumed a [Charges|Frenzy Charge] in the past 8 seconds"],"out":["11472"]}
```

### 12. Endurance Charge Duration

- Match score: `115`
- `id`: 21390
- `n`: Endurance Charge Duration
- `t`: small
- `sd`: ["20% increased [Charges|Endurance Charge] Duration"]

```json
{"id":"21390","n":"Endurance Charge Duration","t":"small","sd":["20% increased [Charges|Endurance Charge] Duration"],"out":["7972"]}
```

### 13. Endurance Charge Duration

- Match score: `115`
- `id`: 25229
- `n`: Endurance Charge Duration
- `t`: small
- `sd`: ["20% increased [Charges|Endurance Charge] Duration"]

```json
{"id":"25229","n":"Endurance Charge Duration","t":"small","sd":["20% increased [Charges|Endurance Charge] Duration"],"out":["21390"]}
```

### 14. Endurance Charge Duration

- Match score: `115`
- `id`: 7972
- `n`: Endurance Charge Duration
- `t`: small
- `sd`: ["20% increased [Charges|Endurance Charge] Duration"]

```json
{"id":"7972","n":"Endurance Charge Duration","t":"small","sd":["20% increased [Charges|Endurance Charge] Duration"],"out":["25229","5663"]}
```

### 15. Endurance Charge Duration and Armour

- Match score: `115`
- `id`: 11027
- `n`: Endurance Charge Duration and Armour
- `t`: small
- `sd`: ["10% increased [Charges|Endurance Charge] Duration","10% increased [Armour] if you've consumed an [Charges|Endurance Charge] in the past 8 seconds"]

```json
{"id":"11027","n":"Endurance Charge Duration and Armour","t":"small","sd":["10% increased [Charges|Endurance Charge] Duration","10% increased [Armour] if you've consumed an [Charges|Endurance Charge] in the past 8 seconds"],"out":["59433"]}
```

### 16. Endurance Charge Duration and Armour

- Match score: `115`
- `id`: 41701
- `n`: Endurance Charge Duration and Armour
- `t`: small
- `sd`: ["10% increased [Charges|Endurance Charge] Duration","10% increased [Armour] if you've consumed an [Charges|Endurance Charge] in the past 8 seconds"]

```json
{"id":"41701","n":"Endurance Charge Duration and Armour","t":"small","sd":["10% increased [Charges|Endurance Charge] Duration","10% increased [Armour] if you've consumed an [Charges|Endurance Charge] in the past 8 seconds"],"out":["11741","11027"]}
```

### 17. Fire Damage if Consumed Endurance Charge

- Match score: `115`
- `id`: 15494
- `n`: Fire Damage if Consumed Endurance Charge
- `t`: small
- `sd`: ["18% increased [Fire] Damage if you've consumed an [Charges|Endurance Charge] in the past 8 seconds"]

```json
{"id":"15494","n":"Fire Damage if Consumed Endurance Charge","t":"small","sd":["18% increased [Fire] Damage if you've consumed an [Charges|Endurance Charge] in the past 8 seconds"],"out":["1865","43584"]}
```

### 18. Fire Damage if Consumed Endurance Charge

- Match score: `115`
- `id`: 1865
- `n`: Fire Damage if Consumed Endurance Charge
- `t`: small
- `sd`: ["18% increased [Fire] Damage if you've consumed an [Charges|Endurance Charge] in the past 8 seconds"]

```json
{"id":"1865","n":"Fire Damage if Consumed Endurance Charge","t":"small","sd":["18% increased [Fire] Damage if you've consumed an [Charges|Endurance Charge] in the past 8 seconds"],"out":["54934","51921"]}
```

### 19. Fire Damage if Consumed Endurance Charge

- Match score: `115`
- `id`: 54934
- `n`: Fire Damage if Consumed Endurance Charge
- `t`: small
- `sd`: ["18% increased [Fire] Damage if you've consumed an [Charges|Endurance Charge] in the past 8 seconds"]

```json
{"id":"54934","n":"Fire Damage if Consumed Endurance Charge","t":"small","sd":["18% increased [Fire] Damage if you've consumed an [Charges|Endurance Charge] in the past 8 seconds"],"out":["15494"]}
```

### 20. Frenzy Charge Duration

- Match score: `115`
- `id`: 13341
- `n`: Frenzy Charge Duration
- `t`: small
- `sd`: ["20% increased [Charges|Frenzy Charge] Duration"]

```json
{"id":"13341","n":"Frenzy Charge Duration","t":"small","sd":["20% increased [Charges|Frenzy Charge] Duration"],"out":["56841","18451","63255"]}
```

### 21. Frenzy Charge Duration

- Match score: `115`
- `id`: 151
- `n`: Frenzy Charge Duration
- `t`: small
- `sd`: ["20% increased [Charges|Frenzy Charge] Duration"]

```json
{"id":"151","n":"Frenzy Charge Duration","t":"small","sd":["20% increased [Charges|Frenzy Charge] Duration"],"out":["6274"]}
```

### 22. Frenzy Charge Duration

- Match score: `115`
- `id`: 18451
- `n`: Frenzy Charge Duration
- `t`: small
- `sd`: ["20% increased [Charges|Frenzy Charge] Duration"]

```json
{"id":"18451","n":"Frenzy Charge Duration","t":"small","sd":["20% increased [Charges|Frenzy Charge] Duration"]}
```

### 23. Frenzy Charge Duration

- Match score: `115`
- `id`: 24210
- `n`: Frenzy Charge Duration
- `t`: small
- `sd`: ["20% increased [Charges|Frenzy Charge] Duration"]

```json
{"id":"24210","n":"Frenzy Charge Duration","t":"small","sd":["20% increased [Charges|Frenzy Charge] Duration"],"out":["26932"]}
```

### 24. Frenzy Charge Duration

- Match score: `115`
- `id`: 24295
- `n`: Frenzy Charge Duration
- `t`: small
- `sd`: ["25% increased [Charges|Frenzy Charge] Duration"]

```json
{"id":"24295","n":"Frenzy Charge Duration","t":"small","sd":["25% increased [Charges|Frenzy Charge] Duration"],"out":["37336"]}
```

### 25. Frenzy Charge Duration

- Match score: `115`
- `id`: 26932
- `n`: Frenzy Charge Duration
- `t`: small
- `sd`: ["20% increased [Charges|Frenzy Charge] Duration"]

```json
{"id":"26932","n":"Frenzy Charge Duration","t":"small","sd":["20% increased [Charges|Frenzy Charge] Duration"],"out":["34543"]}
```

### 26. Frenzy Charge Duration

- Match score: `115`
- `id`: 34747
- `n`: Frenzy Charge Duration
- `t`: small
- `sd`: ["20% increased [Charges|Frenzy Charge] Duration"]

```json
{"id":"34747","n":"Frenzy Charge Duration","t":"small","sd":["20% increased [Charges|Frenzy Charge] Duration"],"out":["151","6274"]}
```

### 27. Frenzy Charge Duration

- Match score: `115`
- `id`: 35801
- `n`: Frenzy Charge Duration
- `t`: small
- `sd`: ["25% increased [Charges|Frenzy Charge] Duration"]

```json
{"id":"35801","n":"Frenzy Charge Duration","t":"small","sd":["25% increased [Charges|Frenzy Charge] Duration"],"out":["23508"]}
```

### 28. Frenzy Charge Duration

- Match score: `115`
- `id`: 41873
- `n`: Frenzy Charge Duration
- `t`: small
- `sd`: ["20% increased [Charges|Frenzy Charge] Duration"]

```json
{"id":"41873","n":"Frenzy Charge Duration","t":"small","sd":["20% increased [Charges|Frenzy Charge] Duration"]}
```

### 29. Frenzy Charge Duration

- Match score: `115`
- `id`: 55995
- `n`: Frenzy Charge Duration
- `t`: small
- `sd`: ["20% increased [Charges|Frenzy Charge] Duration"]

```json
{"id":"55995","n":"Frenzy Charge Duration","t":"small","sd":["20% increased [Charges|Frenzy Charge] Duration"],"out":["41873"]}
```

### 30. Frenzy Charge Duration

- Match score: `115`
- `id`: 56841
- `n`: Frenzy Charge Duration
- `t`: small
- `sd`: ["20% increased [Charges|Frenzy Charge] Duration"]

```json
{"id":"56841","n":"Frenzy Charge Duration","t":"small","sd":["20% increased [Charges|Frenzy Charge] Duration"],"out":["18451"]}
```

### 31. Frenzy Charge Duration

- Match score: `115`
- `id`: 57970
- `n`: Frenzy Charge Duration
- `t`: small
- `sd`: ["20% increased [Charges|Frenzy Charge] Duration"]

```json
{"id":"57970","n":"Frenzy Charge Duration","t":"small","sd":["20% increased [Charges|Frenzy Charge] Duration"],"out":["55995","21537"]}
```

### 32. Frenzy Charge Duration

- Match score: `115`
- `id`: 6274
- `n`: Frenzy Charge Duration
- `t`: small
- `sd`: ["20% increased [Charges|Frenzy Charge] Duration"]

```json
{"id":"6274","n":"Frenzy Charge Duration","t":"small","sd":["20% increased [Charges|Frenzy Charge] Duration"]}
```

### 33. Infusion and Power Charge Duration

- Match score: `115`
- `id`: 44188
- `n`: Infusion and Power Charge Duration
- `t`: small
- `sd`: ["10% increased [Charges|Power Charge] Duration","10% increased [ElementalInfusion|Elemental Infusion] duration"]

```json
{"id":"44188","n":"Infusion and Power Charge Duration","t":"small","sd":["10% increased [Charges|Power Charge] Duration","10% increased [ElementalInfusion|Elemental Infusion] duration"],"out":["64427"]}
```

### 34. Infusion and Power Charge Duration

- Match score: `115`
- `id`: 51892
- `n`: Infusion and Power Charge Duration
- `t`: small
- `sd`: ["10% increased [Charges|Power Charge] Duration","10% increased [ElementalInfusion|Elemental Infusion] duration"]

```json
{"id":"51892","n":"Infusion and Power Charge Duration","t":"small","sd":["10% increased [Charges|Power Charge] Duration","10% increased [ElementalInfusion|Elemental Infusion] duration"],"out":["59387","64427","44188"]}
```

### 35. Infusion and Power Charge Duration

- Match score: `115`
- `id`: 64427
- `n`: Infusion and Power Charge Duration
- `t`: small
- `sd`: ["10% increased [Charges|Power Charge] Duration","10% increased [ElementalInfusion|Elemental Infusion] duration"]

```json
{"id":"64427","n":"Infusion and Power Charge Duration","t":"small","sd":["10% increased [Charges|Power Charge] Duration","10% increased [ElementalInfusion|Elemental Infusion] duration"]}
```

### 36. Power Charge Duration

- Match score: `115`
- `id`: 13777
- `n`: Power Charge Duration
- `t`: small
- `sd`: ["20% increased [Charges|Power Charge] Duration"]

```json
{"id":"13777","n":"Power Charge Duration","t":"small","sd":["20% increased [Charges|Power Charge] Duration"],"out":["38532"]}
```

### 37. Power Charge Duration

- Match score: `115`
- `id`: 20791
- `n`: Power Charge Duration
- `t`: small
- `sd`: ["20% increased [Charges|Power Charge] Duration"]

```json
{"id":"20791","n":"Power Charge Duration","t":"small","sd":["20% increased [Charges|Power Charge] Duration"],"out":["13777","11741"]}
```

### 38. Power Charge Duration

- Match score: `115`
- `id`: 21327
- `n`: Power Charge Duration
- `t`: small
- `sd`: ["20% increased [Charges|Power Charge] Duration"]

```json
{"id":"21327","n":"Power Charge Duration","t":"small","sd":["20% increased [Charges|Power Charge] Duration"],"out":["56876"]}
```

### 39. Power Charge Duration

- Match score: `115`
- `id`: 24812
- `n`: Power Charge Duration
- `t`: small
- `sd`: ["20% increased [Charges|Power Charge] Duration"]

```json
{"id":"24812","n":"Power Charge Duration","t":"small","sd":["20% increased [Charges|Power Charge] Duration"],"out":["64643"]}
```

### 40. Power Charge Duration

- Match score: `115`
- `id`: 46380
- `n`: Power Charge Duration
- `t`: small
- `sd`: ["20% increased [Charges|Power Charge] Duration"]

```json
{"id":"46380","n":"Power Charge Duration","t":"small","sd":["20% increased [Charges|Power Charge] Duration"],"out":["21327"]}
```

### 41. Power Charge Duration

- Match score: `115`
- `id`: 56360
- `n`: Power Charge Duration
- `t`: small
- `sd`: ["20% increased [Charges|Power Charge] Duration"]

```json
{"id":"56360","n":"Power Charge Duration","t":"small","sd":["20% increased [Charges|Power Charge] Duration"],"out":["24812"]}
```

### 42. Power Charge Duration

- Match score: `115`
- `id`: 56876
- `n`: Power Charge Duration
- `t`: small
- `sd`: ["20% increased [Charges|Power Charge] Duration"]

```json
{"id":"56876","n":"Power Charge Duration","t":"small","sd":["20% increased [Charges|Power Charge] Duration"],"out":["46380"]}
```

### 43. Power Charge Duration

- Match score: `115`
- `id`: 64643
- `n`: Power Charge Duration
- `t`: small
- `sd`: ["20% increased [Charges|Power Charge] Duration"]

```json
{"id":"64643","n":"Power Charge Duration","t":"small","sd":["20% increased [Charges|Power Charge] Duration"],"out":["56360","27176"]}
```

### 44. Ambush Critical Damage

- Match score: `105`
- `id`: 52630
- `n`: Ambush Critical Damage
- `t`: small
- `sd`: ["[OpeningBlow|Opening Blows] have 30% increased [CriticalDamageBonus|Critical Damage Bonus]"]

```json
{"id":"52630","n":"Ambush Critical Damage","t":"small","sd":["[OpeningBlow|Opening Blows] have 30% increased [CriticalDamageBonus|Critical Damage Bonus]"],"out":["61800","28371"]}
```

### 45. Ambush Critical Damage

- Match score: `105`
- `id`: 61800
- `n`: Ambush Critical Damage
- `t`: small
- `sd`: ["[OpeningBlow|Opening Blows] have 30% increased [CriticalDamageBonus|Critical Damage Bonus]"]

```json
{"id":"61800","n":"Ambush Critical Damage","t":"small","sd":["[OpeningBlow|Opening Blows] have 30% increased [CriticalDamageBonus|Critical Damage Bonus]"]}
```

### 46. Attack Critical Damage

- Match score: `105`
- `id`: 26176
- `n`: Attack Critical Damage
- `t`: small
- `sd`: ["15% increased [CriticalDamageBonus|Critical Damage Bonus] for [Attack] Damage"]

```json
{"id":"26176","n":"Attack Critical Damage","t":"small","sd":["15% increased [CriticalDamageBonus|Critical Damage Bonus] for [Attack] Damage"],"out":["43650"]}
```

### 47. Attack Critical Damage

- Match score: `105`
- `id`: 32562
- `n`: Attack Critical Damage
- `t`: small
- `sd`: ["15% increased [CriticalDamageBonus|Critical Damage Bonus] for [Attack] Damage"]

```json
{"id":"32562","n":"Attack Critical Damage","t":"small","sd":["15% increased [CriticalDamageBonus|Critical Damage Bonus] for [Attack] Damage"],"out":["28722","3436","19802"]}
```

### 48. Attack Critical Damage

- Match score: `105`
- `id`: 3436
- `n`: Attack Critical Damage
- `t`: small
- `sd`: ["15% increased [CriticalDamageBonus|Critical Damage Bonus] for [Attack] Damage"]

```json
{"id":"3436","n":"Attack Critical Damage","t":"small","sd":["15% increased [CriticalDamageBonus|Critical Damage Bonus] for [Attack] Damage"],"out":["54254"]}
```

### 49. Attack Critical Damage

- Match score: `105`
- `id`: 40097
- `n`: Attack Critical Damage
- `t`: small
- `sd`: ["15% increased [CriticalDamageBonus|Critical Damage Bonus] for [Attack] Damage"]

```json
{"id":"40097","n":"Attack Critical Damage","t":"small","sd":["15% increased [CriticalDamageBonus|Critical Damage Bonus] for [Attack] Damage"],"out":["64321"]}
```

### 50. Attack Critical Damage

- Match score: `105`
- `id`: 53386
- `n`: Attack Critical Damage
- `t`: small
- `sd`: ["15% increased [CriticalDamageBonus|Critical Damage Bonus] for [Attack] Damage"]

```json
{"id":"53386","n":"Attack Critical Damage","t":"small","sd":["15% increased [CriticalDamageBonus|Critical Damage Bonus] for [Attack] Damage"],"out":["57388"]}
```

### 51. Attack Critical Damage

- Match score: `105`
- `id`: 54254
- `n`: Attack Critical Damage
- `t`: small
- `sd`: ["15% increased [CriticalDamageBonus|Critical Damage Bonus] for [Attack] Damage"]

```json
{"id":"54254","n":"Attack Critical Damage","t":"small","sd":["15% increased [CriticalDamageBonus|Critical Damage Bonus] for [Attack] Damage"],"out":["40097"]}
```

### 52. Ballista Critical Damage

- Match score: `105`
- `id`: 56897
- `n`: Ballista Critical Damage
- `t`: small
- `sd`: ["15% increased [Ballista] [CriticalDamageBonus|Critical Damage Bonus]"]

```json
{"id":"56897","n":"Ballista Critical Damage","t":"small","sd":["15% increased [Ballista] [CriticalDamageBonus|Critical Damage Bonus]"]}
```

### 53. Ballista Critical Damage

- Match score: `105`
- `id`: 63828
- `n`: Ballista Critical Damage
- `t`: small
- `sd`: ["15% increased [Ballista] [CriticalDamageBonus|Critical Damage Bonus]"]

```json
{"id":"63828","n":"Ballista Critical Damage","t":"small","sd":["15% increased [Ballista] [CriticalDamageBonus|Critical Damage Bonus]"]}
```

### 54. Bow Critical Damage

- Match score: `105`
- `id`: 25586
- `n`: Bow Critical Damage
- `t`: small
- `sd`: ["15% increased [CriticalDamageBonus|Critical Damage Bonus] with Bows"]

```json
{"id":"25586","n":"Bow Critical Damage","t":"small","sd":["15% increased [CriticalDamageBonus|Critical Damage Bonus] with Bows"],"out":["38993"]}
```

### 55. Bow Critical Damage

- Match score: `105`
- `id`: 38993
- `n`: Bow Critical Damage
- `t`: small
- `sd`: ["15% increased [CriticalDamageBonus|Critical Damage Bonus] with Bows"]

```json
{"id":"38993","n":"Bow Critical Damage","t":"small","sd":["15% increased [CriticalDamageBonus|Critical Damage Bonus] with Bows"],"out":["21112"]}
```

### 56. Critical Bleeding Damage

- Match score: `105`
- `id`: 23786
- `n`: Critical Bleeding Damage
- `t`: small
- `sd`: ["15% increased [BuffMagnitude|Magnitude] of [Bleeding|Bleeding] you inflict with [Critical|Critical Hits]"]

```json
{"id":"23786","n":"Critical Bleeding Damage","t":"small","sd":["15% increased [BuffMagnitude|Magnitude] of [Bleeding|Bleeding] you inflict with [Critical|Critical Hits]"],"out":["33391"]}
```

### 57. Critical Bleeding Damage

- Match score: `105`
- `id`: 39570
- `n`: Critical Bleeding Damage
- `t`: small
- `sd`: ["15% increased [BuffMagnitude|Magnitude] of [Bleeding|Bleeding] you inflict with [Critical|Critical Hits]"]

```json
{"id":"39570","n":"Critical Bleeding Damage","t":"small","sd":["15% increased [BuffMagnitude|Magnitude] of [Bleeding|Bleeding] you inflict with [Critical|Critical Hits]"],"out":["49394"]}
```

### 58. Critical Bleeding Damage

- Match score: `105`
- `id`: 49394
- `n`: Critical Bleeding Damage
- `t`: small
- `sd`: ["15% increased [BuffMagnitude|Magnitude] of [Bleeding|Bleeding] you inflict with [Critical|Critical Hits]"]

```json
{"id":"49394","n":"Critical Bleeding Damage","t":"small","sd":["15% increased [BuffMagnitude|Magnitude] of [Bleeding|Bleeding] you inflict with [Critical|Critical Hits]"],"out":["23786"]}
```

### 59. Critical Bleeding Damage and Bleeding Damage

- Match score: `105`
- `id`: 33391
- `n`: Critical Bleeding Damage and Bleeding Damage
- `t`: small
- `sd`: ["8% increased [BuffMagnitude|Magnitude] of [Bleeding|Bleeding] you inflict","10% increased [BuffMagnitude|Magnitude] of [Bleeding|Bleeding] you inflict with [Critical|Critical Hits]"]

```json
{"id":"33391","n":"Critical Bleeding Damage and Bleeding Damage","t":"small","sd":["8% increased [BuffMagnitude|Magnitude] of [Bleeding|Bleeding] you inflict","10% increased [BuffMagnitude|Magnitude] of [Bleeding|Bleeding] you inflict with [Critical|Critical Hits]"],"out":["56330","49661"]}
```

### 60. Critical Damage

- Match score: `105`
- `id`: 13419
- `n`: Critical Damage
- `t`: small
- `sd`: ["15% increased [CriticalDamageBonus|Critical Damage Bonus]"]

```json
{"id":"13419","n":"Critical Damage","t":"small","sd":["15% increased [CriticalDamageBonus|Critical Damage Bonus]"],"out":["14958"]}
```

### 61. Critical Damage

- Match score: `105`
- `id`: 14958
- `n`: Critical Damage
- `t`: small
- `sd`: ["20% increased [CriticalDamageBonus|Critical Damage Bonus] if you haven't dealt a [Critical|Critical Hit] [Recently]"]

```json
{"id":"14958","n":"Critical Damage","t":"small","sd":["20% increased [CriticalDamageBonus|Critical Damage Bonus] if you haven't dealt a [Critical|Critical Hit] [Recently]"],"out":["17548"]}
```

### 62. Critical Damage

- Match score: `105`
- `id`: 20024
- `n`: Critical Damage
- `t`: small
- `sd`: ["15% increased [CriticalDamageBonus|Critical Damage Bonus]"]

```json
{"id":"20024","n":"Critical Damage","t":"small","sd":["15% increased [CriticalDamageBonus|Critical Damage Bonus]"],"out":["44223"]}
```

### 63. Critical Damage

- Match score: `105`
- `id`: 21017
- `n`: Critical Damage
- `t`: small
- `sd`: ["15% increased [CriticalDamageBonus|Critical Damage Bonus]"]

```json
{"id":"21017","n":"Critical Damage","t":"small","sd":["15% increased [CriticalDamageBonus|Critical Damage Bonus]"],"out":["26969","55789"]}
```

### 64. Critical Damage

- Match score: `105`
- `id`: 23915
- `n`: Critical Damage
- `t`: small
- `sd`: ["15% increased [CriticalDamageBonus|Critical Damage Bonus]"]

```json
{"id":"23915","n":"Critical Damage","t":"small","sd":["15% increased [CriticalDamageBonus|Critical Damage Bonus]"],"out":["41529"]}
```

### 65. Critical Damage

- Match score: `105`
- `id`: 26319
- `n`: Critical Damage
- `t`: small
- `sd`: ["15% increased [CriticalDamageBonus|Critical Damage Bonus]"]

```json
{"id":"26319","n":"Critical Damage","t":"small","sd":["15% increased [CriticalDamageBonus|Critical Damage Bonus]"],"out":["30990"]}
```

### 66. Critical Damage

- Match score: `105`
- `id`: 28223
- `n`: Critical Damage
- `t`: small
- `sd`: ["20% increased [CriticalDamageBonus|Critical Damage Bonus]"]

```json
{"id":"28223","n":"Critical Damage","t":"small","sd":["20% increased [CriticalDamageBonus|Critical Damage Bonus]"],"out":["6100"]}
```

### 67. Critical Damage

- Match score: `105`
- `id`: 29959
- `n`: Critical Damage
- `t`: small
- `sd`: ["15% increased [CriticalDamageBonus|Critical Damage Bonus]"]

```json
{"id":"29959","n":"Critical Damage","t":"small","sd":["15% increased [CriticalDamageBonus|Critical Damage Bonus]"],"out":["6891","60362"]}
```

### 68. Critical Damage

- Match score: `105`
- `id`: 32660
- `n`: Critical Damage
- `t`: small
- `sd`: ["15% increased [CriticalDamageBonus|Critical Damage Bonus]"]

```json
{"id":"32660","n":"Critical Damage","t":"small","sd":["15% increased [CriticalDamageBonus|Critical Damage Bonus]"]}
```

### 69. Critical Damage

- Match score: `105`
- `id`: 3458
- `n`: Critical Damage
- `t`: small
- `sd`: ["15% increased [CriticalDamageBonus|Critical Damage Bonus]"]

```json
{"id":"3458","n":"Critical Damage","t":"small","sd":["15% increased [CriticalDamageBonus|Critical Damage Bonus]"],"out":["45609"]}
```

### 70. Critical Damage

- Match score: `105`
- `id`: 34621
- `n`: Critical Damage
- `t`: small
- `sd`: ["15% increased [CriticalDamageBonus|Critical Damage Bonus]"]

```json
{"id":"34621","n":"Critical Damage","t":"small","sd":["15% increased [CriticalDamageBonus|Critical Damage Bonus]"],"out":["38541"]}
```

### 71. Critical Damage

- Match score: `105`
- `id`: 36602
- `n`: Critical Damage
- `t`: small
- `sd`: ["15% increased [CriticalDamageBonus|Critical Damage Bonus]"]

```json
{"id":"36602","n":"Critical Damage","t":"small","sd":["15% increased [CriticalDamageBonus|Critical Damage Bonus]"],"out":["18465"]}
```

### 72. Critical Damage

- Match score: `105`
- `id`: 38541
- `n`: Critical Damage
- `t`: small
- `sd`: ["15% increased [CriticalDamageBonus|Critical Damage Bonus]"]

```json
{"id":"38541","n":"Critical Damage","t":"small","sd":["15% increased [CriticalDamageBonus|Critical Damage Bonus]"],"out":["61601"]}
```

### 73. Critical Damage

- Match score: `105`
- `id`: 39540
- `n`: Critical Damage
- `t`: small
- `sd`: ["15% increased [CriticalDamageBonus|Critical Damage Bonus]"]

```json
{"id":"39540","n":"Critical Damage","t":"small","sd":["15% increased [CriticalDamageBonus|Critical Damage Bonus]"],"out":["55933","50558"]}
```

### 74. Critical Damage

- Match score: `105`
- `id`: 39569
- `n`: Critical Damage
- `t`: small
- `sd`: ["15% increased [CriticalDamageBonus|Critical Damage Bonus]"]

```json
{"id":"39569","n":"Critical Damage","t":"small","sd":["15% increased [CriticalDamageBonus|Critical Damage Bonus]"],"out":["3458","7353"]}
```

### 75. Critical Damage

- Match score: `105`
- `id`: 41529
- `n`: Critical Damage
- `t`: small
- `sd`: ["15% increased [CriticalDamageBonus|Critical Damage Bonus]"]

```json
{"id":"41529","n":"Critical Damage","t":"small","sd":["15% increased [CriticalDamageBonus|Critical Damage Bonus]"],"out":["21380"]}
```

### 76. Critical Damage

- Match score: `105`
- `id`: 4157
- `n`: Critical Damage
- `t`: small
- `sd`: ["15% increased [CriticalDamageBonus|Critical Damage Bonus]"]

```json
{"id":"4157","n":"Critical Damage","t":"small","sd":["15% increased [CriticalDamageBonus|Critical Damage Bonus]"],"out":["49220"]}
```

### 77. Critical Damage

- Match score: `105`
- `id`: 41665
- `n`: Critical Damage
- `t`: small
- `sd`: ["15% increased [CriticalDamageBonus|Critical Damage Bonus]"]

```json
{"id":"41665","n":"Critical Damage","t":"small","sd":["15% increased [CriticalDamageBonus|Critical Damage Bonus]"],"out":["50562"]}
```

### 78. Critical Damage

- Match score: `105`
- `id`: 44223
- `n`: Critical Damage
- `t`: small
- `sd`: ["15% increased [CriticalDamageBonus|Critical Damage Bonus]"]

```json
{"id":"44223","n":"Critical Damage","t":"small","sd":["15% increased [CriticalDamageBonus|Critical Damage Bonus]"]}
```

### 79. Critical Damage

- Match score: `105`
- `id`: 44357
- `n`: Critical Damage
- `t`: small
- `sd`: ["20% increased [CriticalDamageBonus|Critical Damage Bonus]"]

```json
{"id":"44357","n":"Critical Damage","t":"small","sd":["20% increased [CriticalDamageBonus|Critical Damage Bonus]"],"out":["63713"]}
```

### 80. Critical Damage

- Match score: `105`
- `id`: 44420
- `n`: Critical Damage
- `t`: small
- `sd`: ["15% increased [CriticalDamageBonus|Critical Damage Bonus]"]

```json
{"id":"44420","n":"Critical Damage","t":"small","sd":["15% increased [CriticalDamageBonus|Critical Damage Bonus]"],"out":["28021"]}
```

### 81. Critical Damage

- Match score: `105`
- `id`: 45609
- `n`: Critical Damage
- `t`: small
- `sd`: ["15% increased [CriticalDamageBonus|Critical Damage Bonus]"]

```json
{"id":"45609","n":"Critical Damage","t":"small","sd":["15% increased [CriticalDamageBonus|Critical Damage Bonus]"]}
```

### 82. Critical Damage

- Match score: `105`
- `id`: 55088
- `n`: Critical Damage
- `t`: small
- `sd`: ["15% increased [CriticalDamageBonus|Critical Damage Bonus]"]

```json
{"id":"55088","n":"Critical Damage","t":"small","sd":["15% increased [CriticalDamageBonus|Critical Damage Bonus]"],"out":["61196"]}
```

### 83. Critical Damage

- Match score: `105`
- `id`: 55596
- `n`: Critical Damage
- `t`: small
- `sd`: ["15% increased [CriticalDamageBonus|Critical Damage Bonus]"]

```json
{"id":"55596","n":"Critical Damage","t":"small","sd":["15% increased [CriticalDamageBonus|Critical Damage Bonus]"],"out":["8509"]}
```

### 84. Critical Damage

- Match score: `105`
- `id`: 55789
- `n`: Critical Damage
- `t`: small
- `sd`: ["15% increased [CriticalDamageBonus|Critical Damage Bonus]"]

```json
{"id":"55789","n":"Critical Damage","t":"small","sd":["15% increased [CriticalDamageBonus|Critical Damage Bonus]"],"out":["41665"]}
```

### 85. Critical Damage

- Match score: `105`
- `id`: 57181
- `n`: Critical Damage
- `t`: small
- `sd`: ["20% increased [CriticalDamageBonus|Critical Damage Bonus]"]

```json
{"id":"57181","n":"Critical Damage","t":"small","sd":["20% increased [CriticalDamageBonus|Critical Damage Bonus]"],"out":["52448"]}
```

### 86. Critical Damage

- Match score: `105`
- `id`: 59039
- `n`: Critical Damage
- `t`: small
- `sd`: ["20% increased [CriticalDamageBonus|Critical Damage Bonus]"]

```json
{"id":"59039","n":"Critical Damage","t":"small","sd":["20% increased [CriticalDamageBonus|Critical Damage Bonus]"],"out":["28223"]}
```

### 87. Critical Damage

- Match score: `105`
- `id`: 59256
- `n`: Critical Damage
- `t`: small
- `sd`: ["15% increased [CriticalDamageBonus|Critical Damage Bonus]"]

```json
{"id":"59256","n":"Critical Damage","t":"small","sd":["15% increased [CriticalDamageBonus|Critical Damage Bonus]"],"out":["8531"]}
```

### 88. Critical Damage

- Match score: `105`
- `id`: 60362
- `n`: Critical Damage
- `t`: small
- `sd`: ["15% increased [CriticalDamageBonus|Critical Damage Bonus]"]

```json
{"id":"60362","n":"Critical Damage","t":"small","sd":["15% increased [CriticalDamageBonus|Critical Damage Bonus]"],"out":["56265"]}
```

### 89. Critical Damage

- Match score: `105`
- `id`: 6100
- `n`: Critical Damage
- `t`: small
- `sd`: ["20% increased [CriticalDamageBonus|Critical Damage Bonus]"]

```json
{"id":"6100","n":"Critical Damage","t":"small","sd":["20% increased [CriticalDamageBonus|Critical Damage Bonus]"],"out":["20963"]}
```

### 90. Critical Damage

- Match score: `105`
- `id`: 630
- `n`: Critical Damage
- `t`: small
- `sd`: ["15% increased [CriticalDamageBonus|Critical Damage Bonus]"]

```json
{"id":"630","n":"Critical Damage","t":"small","sd":["15% increased [CriticalDamageBonus|Critical Damage Bonus]"],"out":["13419"]}
```

### 91. Critical Damage

- Match score: `105`
- `id`: 6891
- `n`: Critical Damage
- `t`: small
- `sd`: ["15% increased [CriticalDamageBonus|Critical Damage Bonus]"]

```json
{"id":"6891","n":"Critical Damage","t":"small","sd":["15% increased [CriticalDamageBonus|Critical Damage Bonus]"],"out":["56265"]}
```

### 92. Critical Damage

- Match score: `105`
- `id`: 8631
- `n`: Critical Damage
- `t`: small
- `sd`: ["15% increased [CriticalDamageBonus|Critical Damage Bonus]"]

```json
{"id":"8631","n":"Critical Damage","t":"small","sd":["15% increased [CriticalDamageBonus|Critical Damage Bonus]"],"out":["32660","59256","30979"]}
```

### 93. Critical Damage against Enemies exited your Presence Recently

- Match score: `105`
- `id`: 11509
- `n`: Critical Damage against Enemies exited your Presence Recently
- `t`: small
- `sd`: ["15% increased [CriticalDamageBonus|Critical Damage Bonus] against Enemies that have exited your [Presence] [Recently]"]

```json
{"id":"11509","n":"Critical Damage against Enemies exited your Presence Recently","t":"small","sd":["15% increased [CriticalDamageBonus|Critical Damage Bonus] against Enemies that have exited your [Presence] [Recently]"],"out":["7465"]}
```

### 94. Critical Damage against Enemies exited your Presence Recently

- Match score: `105`
- `id`: 7465
- `n`: Critical Damage against Enemies exited your Presence Recently
- `t`: small
- `sd`: ["15% increased [CriticalDamageBonus|Critical Damage Bonus] against Enemies that have exited your [Presence] [Recently]"]

```json
{"id":"7465","n":"Critical Damage against Enemies exited your Presence Recently","t":"small","sd":["15% increased [CriticalDamageBonus|Critical Damage Bonus] against Enemies that have exited your [Presence] [Recently]"],"out":["17664"]}
```

### 95. Critical Damage against Stunned Enemies

- Match score: `105`
- `id`: 21070
- `n`: Critical Damage against Stunned Enemies
- `t`: small
- `sd`: ["15% increased [CriticalDamageBonus|Critical Damage Bonus] against Stunned Enemies"]

```json
{"id":"21070","n":"Critical Damage against Stunned Enemies","t":"small","sd":["15% increased [CriticalDamageBonus|Critical Damage Bonus] against Stunned Enemies"],"out":["57388"]}
```

### 96. Critical Damage against Stunned Enemies

- Match score: `105`
- `id`: 35048
- `n`: Critical Damage against Stunned Enemies
- `t`: small
- `sd`: ["15% increased [CriticalDamageBonus|Critical Damage Bonus] against Stunned Enemies"]

```json
{"id":"35048","n":"Critical Damage against Stunned Enemies","t":"small","sd":["15% increased [CriticalDamageBonus|Critical Damage Bonus] against Stunned Enemies"],"out":["43650"]}
```

### 97. Critical Damage and Critical Damage against Stunned Enemies

- Match score: `105`
- `id`: 43650
- `n`: Critical Damage and Critical Damage against Stunned Enemies
- `t`: small
- `sd`: ["10% increased [CriticalDamageBonus|Critical Damage Bonus]","10% increased [CriticalDamageBonus|Critical Damage Bonus] against Stunned Enemies"]

```json
{"id":"43650","n":"Critical Damage and Critical Damage against Stunned Enemies","t":"small","sd":["10% increased [CriticalDamageBonus|Critical Damage Bonus]","10% increased [CriticalDamageBonus|Critical Damage Bonus] against Stunned Enemies"],"out":["21070","53386"]}
```

### 98. Critical Damage and reduced Armour, Evasion and Energy Shield

- Match score: `105`
- `id`: 7353
- `n`: Critical Damage and reduced Armour, Evasion and Energy Shield
- `t`: small
- `sd`: ["20% increased [CriticalDamageBonus|Critical Damage Bonus]","10% reduced [Armour], [Evasion] and [EnergyShield|Energy Shield]"]

```json
{"id":"7353","n":"Critical Damage and reduced Armour, Evasion and Energy Shield","t":"small","sd":["20% increased [CriticalDamageBonus|Critical Damage Bonus]","10% reduced [Armour], [Evasion] and [EnergyShield|Energy Shield]"],"out":["9046"]}
```

### 99. Critical Damage and reduced Armour, Evasion and Energy Shield

- Match score: `105`
- `id`: 9046
- `n`: Critical Damage and reduced Armour, Evasion and Energy Shield
- `t`: small
- `sd`: ["20% increased [CriticalDamageBonus|Critical Damage Bonus]","10% reduced [Armour], [Evasion] and [EnergyShield|Energy Shield]"]

```json
{"id":"9046","n":"Critical Damage and reduced Armour, Evasion and Energy Shield","t":"small","sd":["20% increased [CriticalDamageBonus|Critical Damage Bonus]","10% reduced [Armour], [Evasion] and [EnergyShield|Energy Shield]"],"out":["56776"]}
```

### 100. Critical Damage Bonus on You

- Match score: `105`
- `id`: 25092
- `n`: Critical Damage Bonus on You
- `t`: small
- `sd`: ["[Hit|Hits] against you have 12% reduced [CriticalDamageBonus|Critical Damage Bonus]"]

```json
{"id":"25092","n":"Critical Damage Bonus on You","t":"small","sd":["[Hit|Hits] against you have 12% reduced [CriticalDamageBonus|Critical Damage Bonus]"],"out":["34313"]}
```

### 101. Critical Damage Bonus on You

- Match score: `105`
- `id`: 59061
- `n`: Critical Damage Bonus on You
- `t`: small
- `sd`: ["[Hit|Hits] against you have 15% reduced [CriticalDamageBonus|Critical Damage Bonus]"]

```json
{"id":"59061","n":"Critical Damage Bonus on You","t":"small","sd":["[Hit|Hits] against you have 15% reduced [CriticalDamageBonus|Critical Damage Bonus]"],"out":["28267"]}
```

### 102. Critical Damage Bonus on You

- Match score: `105`
- `id`: 8509
- `n`: Critical Damage Bonus on You
- `t`: small
- `sd`: ["[Hit|Hits] against you have 15% reduced [CriticalDamageBonus|Critical Damage Bonus]"]

```json
{"id":"8509","n":"Critical Damage Bonus on You","t":"small","sd":["[Hit|Hits] against you have 15% reduced [CriticalDamageBonus|Critical Damage Bonus]"],"out":["59061"]}
```

### 103. Critical Damage while Readied

- Match score: `105`
- `id`: 38663
- `n`: Critical Damage while Readied
- `t`: small
- `sd`: ["Skills used while [ReadyStance|Readied] have 20% increased [CriticalDamageBonus|Critical Damage Bonus]"]

```json
{"id":"38663","n":"Critical Damage while Readied","t":"small","sd":["Skills used while [ReadyStance|Readied] have 20% increased [CriticalDamageBonus|Critical Damage Bonus]"],"out":["3516","39564","49618"]}
```

### 104. Critical Hit Damage

- Match score: `105`
- `id`: 30990
- `n`: Critical Hit Damage
- `t`: small
- `sd`: ["15% increased [CriticalDamageBonus|Critical Damage Bonus]"]

```json
{"id":"30990","n":"Critical Hit Damage","t":"small","sd":["15% increased [CriticalDamageBonus|Critical Damage Bonus]"],"out":["58939"]}
```

### 105. Critical Hit Damage

- Match score: `105`
- `id`: 33946
- `n`: Critical Hit Damage
- `t`: small
- `sd`: ["15% increased [CriticalDamageBonus|Critical Damage Bonus]"]

```json
{"id":"33946","n":"Critical Hit Damage","t":"small","sd":["15% increased [CriticalDamageBonus|Critical Damage Bonus]"],"out":["34074","57227"]}
```

### 106. Critical Hit Damage against Bleeding Enemies

- Match score: `105`
- `id`: 57227
- `n`: Critical Hit Damage against Bleeding Enemies
- `t`: small
- `sd`: ["15% increased [CriticalDamageBonus|Critical Damage Bonus] against [Bleeding] Enemies"]

```json
{"id":"57227","n":"Critical Hit Damage against Bleeding Enemies","t":"small","sd":["15% increased [CriticalDamageBonus|Critical Damage Bonus] against [Bleeding] Enemies"],"out":["23259"]}
```

### 107. Crossbow Critical Damage

- Match score: `105`
- `id`: 31763
- `n`: Crossbow Critical Damage
- `t`: small
- `sd`: ["15% increased [CriticalDamageBonus|Critical Damage Bonus] with [Crossbow|Crossbows]"]

```json
{"id":"31763","n":"Crossbow Critical Damage","t":"small","sd":["15% increased [CriticalDamageBonus|Critical Damage Bonus] with [Crossbow|Crossbows]"],"out":["54127"]}
```

### 108. Crossbow Critical Damage

- Match score: `105`
- `id`: 33415
- `n`: Crossbow Critical Damage
- `t`: small
- `sd`: ["15% increased [CriticalDamageBonus|Critical Damage Bonus] with [Crossbow|Crossbows]"]

```json
{"id":"33415","n":"Crossbow Critical Damage","t":"small","sd":["15% increased [CriticalDamageBonus|Critical Damage Bonus] with [Crossbow|Crossbows]"],"out":["31763"]}
```

### 109. Dagger Critical Damage

- Match score: `105`
- `id`: 35755
- `n`: Dagger Critical Damage
- `t`: small
- `sd`: ["20% increased [CriticalDamageBonus|Critical Damage Bonus] with [Dagger|Daggers]"]

```json
{"id":"35755","n":"Dagger Critical Damage","t":"small","sd":["20% increased [CriticalDamageBonus|Critical Damage Bonus] with [Dagger|Daggers]"],"out":["54058"]}
```

### 110. Dagger Critical Damage

- Match score: `105`
- `id`: 54058
- `n`: Dagger Critical Damage
- `t`: small
- `sd`: ["20% increased [CriticalDamageBonus|Critical Damage Bonus] with [Dagger|Daggers]"]

```json
{"id":"54058","n":"Dagger Critical Damage","t":"small","sd":["20% increased [CriticalDamageBonus|Critical Damage Bonus] with [Dagger|Daggers]"],"out":["62001"]}
```

### 111. Flask Charges and Physical Damage

- Match score: `105`
- `id`: 10733
- `n`: Flask Charges and Physical Damage
- `t`: small
- `sd`: ["8% increased [Flask|Flask] Charges gained","8% increased [Physical] Damage"]

```json
{"id":"10733","n":"Flask Charges and Physical Damage","t":"small","sd":["8% increased [Flask|Flask] Charges gained","8% increased [Physical] Damage"],"out":["38025","42118"]}
```

### 112. Flask Charges and Physical Damage

- Match score: `105`
- `id`: 34282
- `n`: Flask Charges and Physical Damage
- `t`: small
- `sd`: ["8% increased [Flask|Flask] Charges gained","8% increased [Physical] Damage"]

```json
{"id":"34282","n":"Flask Charges and Physical Damage","t":"small","sd":["8% increased [Flask|Flask] Charges gained","8% increased [Physical] Damage"],"out":["1594"]}
```

### 113. Flask Charges and Physical Damage

- Match score: `105`
- `id`: 44553
- `n`: Flask Charges and Physical Damage
- `t`: small
- `sd`: ["8% increased [Flask|Flask] Charges gained","8% increased [Physical] Damage"]

```json
{"id":"44553","n":"Flask Charges and Physical Damage","t":"small","sd":["8% increased [Flask|Flask] Charges gained","8% increased [Physical] Damage"],"out":["4743"]}
```

### 114. Flask Charges and Physical Damage

- Match score: `105`
- `id`: 4743
- `n`: Flask Charges and Physical Damage
- `t`: small
- `sd`: ["8% increased [Flask|Flask] Charges gained","8% increased [Physical] Damage"]

```json
{"id":"4743","n":"Flask Charges and Physical Damage","t":"small","sd":["8% increased [Flask|Flask] Charges gained","8% increased [Physical] Damage"],"out":["10733"]}
```

### 115. Gain Maximum Endurance Charges on Gaining Endurance Charge

- Match score: `105`
- `id`: 12601
- `n`: Gain Maximum Endurance Charges on Gaining Endurance Charge
- `t`: small
- `sd`: ["2% chance that if you would gain [Charges|Endurance Charges], you instead gain up to maximum [Charges|Endurance Charges]"]

```json
{"id":"12601","n":"Gain Maximum Endurance Charges on Gaining Endurance Charge","t":"small","sd":["2% chance that if you would gain [Charges|Endurance Charges], you instead gain up to maximum [Charges|Endurance Charges]"],"out":["50908","35745"]}
```

### 116. Gain Maximum Endurance Charges on Gaining Endurance Charge

- Match score: `105`
- `id`: 35745
- `n`: Gain Maximum Endurance Charges on Gaining Endurance Charge
- `t`: small
- `sd`: ["2% chance that if you would gain [Charges|Endurance Charges], you instead gain up to maximum [Charges|Endurance Charges]"]

```json
{"id":"35745","n":"Gain Maximum Endurance Charges on Gaining Endurance Charge","t":"small","sd":["2% chance that if you would gain [Charges|Endurance Charges], you instead gain up to maximum [Charges|Endurance Charges]"]}
```

### 117. Gain Maximum Endurance Charges on Gaining Endurance Charge

- Match score: `105`
- `id`: 483
- `n`: Gain Maximum Endurance Charges on Gaining Endurance Charge
- `t`: small
- `sd`: ["2% chance that if you would gain [Charges|Endurance Charges], you instead gain up to maximum [Charges|Endurance Charges]"]

```json
{"id":"483","n":"Gain Maximum Endurance Charges on Gaining Endurance Charge","t":"small","sd":["2% chance that if you would gain [Charges|Endurance Charges], you instead gain up to maximum [Charges|Endurance Charges]"],"out":["12601","35745"]}
```

### 118. Gain Maximum Frenzy Charges on Gaining Frenzy Charge

- Match score: `105`
- `id`: 25058
- `n`: Gain Maximum Frenzy Charges on Gaining Frenzy Charge
- `t`: small
- `sd`: ["2% chance that if you would gain [Charges|Frenzy Charges], you instead gain up to your maximum number of [Charges|Frenzy Charges]"]

```json
{"id":"25058","n":"Gain Maximum Frenzy Charges on Gaining Frenzy Charge","t":"small","sd":["2% chance that if you would gain [Charges|Frenzy Charges], you instead gain up to your maximum number of [Charges|Frenzy Charges]"],"out":["48828","4681"]}
```

### 119. Gain Maximum Frenzy Charges on Gaining Frenzy Charge

- Match score: `105`
- `id`: 4681
- `n`: Gain Maximum Frenzy Charges on Gaining Frenzy Charge
- `t`: small
- `sd`: ["2% chance that if you would gain [Charges|Frenzy Charges], you instead gain up to your maximum number of [Charges|Frenzy Charges]"]

```json
{"id":"4681","n":"Gain Maximum Frenzy Charges on Gaining Frenzy Charge","t":"small","sd":["2% chance that if you would gain [Charges|Frenzy Charges], you instead gain up to your maximum number of [Charges|Frenzy Charges]"],"out":["48828","26228"]}
```

### 120. Gain Maximum Frenzy Charges on Gaining Frenzy Charge

- Match score: `105`
- `id`: 48828
- `n`: Gain Maximum Frenzy Charges on Gaining Frenzy Charge
- `t`: small
- `sd`: ["2% chance that if you would gain [Charges|Frenzy Charges], you instead gain up to your maximum number of [Charges|Frenzy Charges]"]

```json
{"id":"48828","n":"Gain Maximum Frenzy Charges on Gaining Frenzy Charge","t":"small","sd":["2% chance that if you would gain [Charges|Frenzy Charges], you instead gain up to your maximum number of [Charges|Frenzy Charges]"],"out":["34840"]}
```

## Passive full compact

- Source: `build_knowledge/compact/passive_tree_full_compact.json`
- Matches included: `120`

### 1. Critical Damage when consuming a Power Charge

- Match score: `185`
- `id`: 30615
- `n`: Critical Damage when consuming a Power Charge
- `t`: small
- `sd`: ["20% increased [CriticalDamageBonus|Critical Damage Bonus] if you've consumed a [Charges|Power Charge] in the past 8 seconds"]

```json
{"id":"30615","n":"Critical Damage when consuming a Power Charge","t":"small","sd":["20% increased [CriticalDamageBonus|Critical Damage Bonus] if you've consumed a [Charges|Power Charge] in the past 8 seconds"]}
```

### 2. Critical Damage when consuming a Power Charge

- Match score: `185`
- `id`: 3336
- `n`: Critical Damage when consuming a Power Charge
- `t`: small
- `sd`: ["20% increased [CriticalDamageBonus|Critical Damage Bonus] if you've consumed a [Charges|Power Charge] in the past 8 seconds"]

```json
{"id":"3336","n":"Critical Damage when consuming a Power Charge","t":"small","sd":["20% increased [CriticalDamageBonus|Critical Damage Bonus] if you've consumed a [Charges|Power Charge] in the past 8 seconds"],"out":["30615"]}
```

### 3. Critical Damage when consuming a Power Charge

- Match score: `185`
- `id`: 36231
- `n`: Critical Damage when consuming a Power Charge
- `t`: small
- `sd`: ["20% increased [CriticalDamageBonus|Critical Damage Bonus] if you've consumed a [Charges|Power Charge] in the past 8 seconds"]

```json
{"id":"36231","n":"Critical Damage when consuming a Power Charge","t":"small","sd":["20% increased [CriticalDamageBonus|Critical Damage Bonus] if you've consumed a [Charges|Power Charge] in the past 8 seconds"],"out":["3336","31765"]}
```

### 4. Archon Duration and Critical Damage

- Match score: `140`
- `id`: 23436
- `n`: Archon Duration and Critical Damage
- `t`: small
- `sd`: ["10% increased [CriticalDamageBonus|Critical Damage Bonus]","10% increased [Archon] Buff duration"]

```json
{"id":"23436","n":"Archon Duration and Critical Damage","t":"small","sd":["10% increased [CriticalDamageBonus|Critical Damage Bonus]","10% increased [Archon] Buff duration"],"out":["29197"]}
```

### 5. Archon Duration and Critical Damage

- Match score: `140`
- `id`: 26300
- `n`: Archon Duration and Critical Damage
- `t`: small
- `sd`: ["10% increased [CriticalDamageBonus|Critical Damage Bonus]","10% increased [Archon] Buff duration"]

```json
{"id":"26300","n":"Archon Duration and Critical Damage","t":"small","sd":["10% increased [CriticalDamageBonus|Critical Damage Bonus]","10% increased [Archon] Buff duration"],"out":["23436"]}
```

### 6. Archon Duration and Critical Damage

- Match score: `140`
- `id`: 29197
- `n`: Archon Duration and Critical Damage
- `t`: small
- `sd`: ["10% increased [CriticalDamageBonus|Critical Damage Bonus]","10% increased [Archon] Buff duration"]

```json
{"id":"29197","n":"Archon Duration and Critical Damage","t":"small","sd":["10% increased [CriticalDamageBonus|Critical Damage Bonus]","10% increased [Archon] Buff duration"],"out":["11428"]}
```

### 7. Damage if Consumed Frenzy Charge

- Match score: `115`
- `id`: 11472
- `n`: Damage if Consumed Frenzy Charge
- `t`: small
- `sd`: ["15% increased Damage if you've consumed a [Charges|Frenzy Charge] in the past 8 seconds"]

```json
{"id":"11472","n":"Damage if Consumed Frenzy Charge","t":"small","sd":["15% increased Damage if you've consumed a [Charges|Frenzy Charge] in the past 8 seconds"],"out":["19880","40270"]}
```

### 8. Damage if Consumed Frenzy Charge

- Match score: `115`
- `id`: 19880
- `n`: Damage if Consumed Frenzy Charge
- `t`: small
- `sd`: ["15% increased Damage if you've consumed a [Charges|Frenzy Charge] in the past 8 seconds"]

```json
{"id":"19880","n":"Damage if Consumed Frenzy Charge","t":"small","sd":["15% increased Damage if you've consumed a [Charges|Frenzy Charge] in the past 8 seconds"],"out":["59390"]}
```

### 9. Damage if Consumed Frenzy Charge

- Match score: `115`
- `id`: 27078
- `n`: Damage if Consumed Frenzy Charge
- `t`: small
- `sd`: ["15% increased Damage if you've consumed a [Charges|Frenzy Charge] in the past 8 seconds"]

```json
{"id":"27078","n":"Damage if Consumed Frenzy Charge","t":"small","sd":["15% increased Damage if you've consumed a [Charges|Frenzy Charge] in the past 8 seconds"],"out":["30323","35604"]}
```

### 10. Damage if Consumed Frenzy Charge

- Match score: `115`
- `id`: 35604
- `n`: Damage if Consumed Frenzy Charge
- `t`: small
- `sd`: ["15% increased Damage if you've consumed a [Charges|Frenzy Charge] in the past 8 seconds"]

```json
{"id":"35604","n":"Damage if Consumed Frenzy Charge","t":"small","sd":["15% increased Damage if you've consumed a [Charges|Frenzy Charge] in the past 8 seconds"],"out":["9005"]}
```

### 11. Damage if Consumed Frenzy Charge

- Match score: `115`
- `id`: 59390
- `n`: Damage if Consumed Frenzy Charge
- `t`: small
- `sd`: ["15% increased Damage if you've consumed a [Charges|Frenzy Charge] in the past 8 seconds"]

```json
{"id":"59390","n":"Damage if Consumed Frenzy Charge","t":"small","sd":["15% increased Damage if you've consumed a [Charges|Frenzy Charge] in the past 8 seconds"],"out":["11472"]}
```

### 12. Endurance Charge Duration

- Match score: `115`
- `id`: 21390
- `n`: Endurance Charge Duration
- `t`: small
- `sd`: ["20% increased [Charges|Endurance Charge] Duration"]

```json
{"id":"21390","n":"Endurance Charge Duration","t":"small","sd":["20% increased [Charges|Endurance Charge] Duration"],"out":["7972"]}
```

### 13. Endurance Charge Duration

- Match score: `115`
- `id`: 25229
- `n`: Endurance Charge Duration
- `t`: small
- `sd`: ["20% increased [Charges|Endurance Charge] Duration"]

```json
{"id":"25229","n":"Endurance Charge Duration","t":"small","sd":["20% increased [Charges|Endurance Charge] Duration"],"out":["21390"]}
```

### 14. Endurance Charge Duration

- Match score: `115`
- `id`: 7972
- `n`: Endurance Charge Duration
- `t`: small
- `sd`: ["20% increased [Charges|Endurance Charge] Duration"]

```json
{"id":"7972","n":"Endurance Charge Duration","t":"small","sd":["20% increased [Charges|Endurance Charge] Duration"],"out":["25229","5663"]}
```

### 15. Endurance Charge Duration and Armour

- Match score: `115`
- `id`: 11027
- `n`: Endurance Charge Duration and Armour
- `t`: small
- `sd`: ["10% increased [Charges|Endurance Charge] Duration","10% increased [Armour] if you've consumed an [Charges|Endurance Charge] in the past 8 seconds"]

```json
{"id":"11027","n":"Endurance Charge Duration and Armour","t":"small","sd":["10% increased [Charges|Endurance Charge] Duration","10% increased [Armour] if you've consumed an [Charges|Endurance Charge] in the past 8 seconds"],"out":["59433"]}
```

### 16. Endurance Charge Duration and Armour

- Match score: `115`
- `id`: 41701
- `n`: Endurance Charge Duration and Armour
- `t`: small
- `sd`: ["10% increased [Charges|Endurance Charge] Duration","10% increased [Armour] if you've consumed an [Charges|Endurance Charge] in the past 8 seconds"]

```json
{"id":"41701","n":"Endurance Charge Duration and Armour","t":"small","sd":["10% increased [Charges|Endurance Charge] Duration","10% increased [Armour] if you've consumed an [Charges|Endurance Charge] in the past 8 seconds"],"out":["11741","11027"]}
```

### 17. Fire Damage if Consumed Endurance Charge

- Match score: `115`
- `id`: 15494
- `n`: Fire Damage if Consumed Endurance Charge
- `t`: small
- `sd`: ["18% increased [Fire] Damage if you've consumed an [Charges|Endurance Charge] in the past 8 seconds"]

```json
{"id":"15494","n":"Fire Damage if Consumed Endurance Charge","t":"small","sd":["18% increased [Fire] Damage if you've consumed an [Charges|Endurance Charge] in the past 8 seconds"],"out":["1865","43584"]}
```

### 18. Fire Damage if Consumed Endurance Charge

- Match score: `115`
- `id`: 1865
- `n`: Fire Damage if Consumed Endurance Charge
- `t`: small
- `sd`: ["18% increased [Fire] Damage if you've consumed an [Charges|Endurance Charge] in the past 8 seconds"]

```json
{"id":"1865","n":"Fire Damage if Consumed Endurance Charge","t":"small","sd":["18% increased [Fire] Damage if you've consumed an [Charges|Endurance Charge] in the past 8 seconds"],"out":["54934","51921"]}
```

### 19. Fire Damage if Consumed Endurance Charge

- Match score: `115`
- `id`: 54934
- `n`: Fire Damage if Consumed Endurance Charge
- `t`: small
- `sd`: ["18% increased [Fire] Damage if you've consumed an [Charges|Endurance Charge] in the past 8 seconds"]

```json
{"id":"54934","n":"Fire Damage if Consumed Endurance Charge","t":"small","sd":["18% increased [Fire] Damage if you've consumed an [Charges|Endurance Charge] in the past 8 seconds"],"out":["15494"]}
```

### 20. Frenzy Charge Duration

- Match score: `115`
- `id`: 13341
- `n`: Frenzy Charge Duration
- `t`: small
- `sd`: ["20% increased [Charges|Frenzy Charge] Duration"]

```json
{"id":"13341","n":"Frenzy Charge Duration","t":"small","sd":["20% increased [Charges|Frenzy Charge] Duration"],"out":["56841","18451","63255"]}
```

### 21. Frenzy Charge Duration

- Match score: `115`
- `id`: 151
- `n`: Frenzy Charge Duration
- `t`: small
- `sd`: ["20% increased [Charges|Frenzy Charge] Duration"]

```json
{"id":"151","n":"Frenzy Charge Duration","t":"small","sd":["20% increased [Charges|Frenzy Charge] Duration"],"out":["6274"]}
```

### 22. Frenzy Charge Duration

- Match score: `115`
- `id`: 18451
- `n`: Frenzy Charge Duration
- `t`: small
- `sd`: ["20% increased [Charges|Frenzy Charge] Duration"]

```json
{"id":"18451","n":"Frenzy Charge Duration","t":"small","sd":["20% increased [Charges|Frenzy Charge] Duration"]}
```

### 23. Frenzy Charge Duration

- Match score: `115`
- `id`: 24210
- `n`: Frenzy Charge Duration
- `t`: small
- `sd`: ["20% increased [Charges|Frenzy Charge] Duration"]

```json
{"id":"24210","n":"Frenzy Charge Duration","t":"small","sd":["20% increased [Charges|Frenzy Charge] Duration"],"out":["26932"]}
```

### 24. Frenzy Charge Duration

- Match score: `115`
- `id`: 24295
- `n`: Frenzy Charge Duration
- `t`: small
- `sd`: ["25% increased [Charges|Frenzy Charge] Duration"]

```json
{"id":"24295","n":"Frenzy Charge Duration","t":"small","sd":["25% increased [Charges|Frenzy Charge] Duration"],"out":["37336"]}
```

### 25. Frenzy Charge Duration

- Match score: `115`
- `id`: 26932
- `n`: Frenzy Charge Duration
- `t`: small
- `sd`: ["20% increased [Charges|Frenzy Charge] Duration"]

```json
{"id":"26932","n":"Frenzy Charge Duration","t":"small","sd":["20% increased [Charges|Frenzy Charge] Duration"],"out":["34543"]}
```

### 26. Frenzy Charge Duration

- Match score: `115`
- `id`: 34747
- `n`: Frenzy Charge Duration
- `t`: small
- `sd`: ["20% increased [Charges|Frenzy Charge] Duration"]

```json
{"id":"34747","n":"Frenzy Charge Duration","t":"small","sd":["20% increased [Charges|Frenzy Charge] Duration"],"out":["151","6274"]}
```

### 27. Frenzy Charge Duration

- Match score: `115`
- `id`: 35801
- `n`: Frenzy Charge Duration
- `t`: small
- `sd`: ["25% increased [Charges|Frenzy Charge] Duration"]

```json
{"id":"35801","n":"Frenzy Charge Duration","t":"small","sd":["25% increased [Charges|Frenzy Charge] Duration"],"out":["23508"]}
```

### 28. Frenzy Charge Duration

- Match score: `115`
- `id`: 41873
- `n`: Frenzy Charge Duration
- `t`: small
- `sd`: ["20% increased [Charges|Frenzy Charge] Duration"]

```json
{"id":"41873","n":"Frenzy Charge Duration","t":"small","sd":["20% increased [Charges|Frenzy Charge] Duration"]}
```

### 29. Frenzy Charge Duration

- Match score: `115`
- `id`: 55995
- `n`: Frenzy Charge Duration
- `t`: small
- `sd`: ["20% increased [Charges|Frenzy Charge] Duration"]

```json
{"id":"55995","n":"Frenzy Charge Duration","t":"small","sd":["20% increased [Charges|Frenzy Charge] Duration"],"out":["41873"]}
```

### 30. Frenzy Charge Duration

- Match score: `115`
- `id`: 56841
- `n`: Frenzy Charge Duration
- `t`: small
- `sd`: ["20% increased [Charges|Frenzy Charge] Duration"]

```json
{"id":"56841","n":"Frenzy Charge Duration","t":"small","sd":["20% increased [Charges|Frenzy Charge] Duration"],"out":["18451"]}
```

### 31. Frenzy Charge Duration

- Match score: `115`
- `id`: 57970
- `n`: Frenzy Charge Duration
- `t`: small
- `sd`: ["20% increased [Charges|Frenzy Charge] Duration"]

```json
{"id":"57970","n":"Frenzy Charge Duration","t":"small","sd":["20% increased [Charges|Frenzy Charge] Duration"],"out":["55995","21537"]}
```

### 32. Frenzy Charge Duration

- Match score: `115`
- `id`: 6274
- `n`: Frenzy Charge Duration
- `t`: small
- `sd`: ["20% increased [Charges|Frenzy Charge] Duration"]

```json
{"id":"6274","n":"Frenzy Charge Duration","t":"small","sd":["20% increased [Charges|Frenzy Charge] Duration"]}
```

### 33. Infusion and Power Charge Duration

- Match score: `115`
- `id`: 44188
- `n`: Infusion and Power Charge Duration
- `t`: small
- `sd`: ["10% increased [Charges|Power Charge] Duration","10% increased [ElementalInfusion|Elemental Infusion] duration"]

```json
{"id":"44188","n":"Infusion and Power Charge Duration","t":"small","sd":["10% increased [Charges|Power Charge] Duration","10% increased [ElementalInfusion|Elemental Infusion] duration"],"out":["64427"]}
```

### 34. Infusion and Power Charge Duration

- Match score: `115`
- `id`: 51892
- `n`: Infusion and Power Charge Duration
- `t`: small
- `sd`: ["10% increased [Charges|Power Charge] Duration","10% increased [ElementalInfusion|Elemental Infusion] duration"]

```json
{"id":"51892","n":"Infusion and Power Charge Duration","t":"small","sd":["10% increased [Charges|Power Charge] Duration","10% increased [ElementalInfusion|Elemental Infusion] duration"],"out":["59387","64427","44188"]}
```

### 35. Infusion and Power Charge Duration

- Match score: `115`
- `id`: 64427
- `n`: Infusion and Power Charge Duration
- `t`: small
- `sd`: ["10% increased [Charges|Power Charge] Duration","10% increased [ElementalInfusion|Elemental Infusion] duration"]

```json
{"id":"64427","n":"Infusion and Power Charge Duration","t":"small","sd":["10% increased [Charges|Power Charge] Duration","10% increased [ElementalInfusion|Elemental Infusion] duration"]}
```

### 36. Power Charge Duration

- Match score: `115`
- `id`: 13777
- `n`: Power Charge Duration
- `t`: small
- `sd`: ["20% increased [Charges|Power Charge] Duration"]

```json
{"id":"13777","n":"Power Charge Duration","t":"small","sd":["20% increased [Charges|Power Charge] Duration"],"out":["38532"]}
```

### 37. Power Charge Duration

- Match score: `115`
- `id`: 20791
- `n`: Power Charge Duration
- `t`: small
- `sd`: ["20% increased [Charges|Power Charge] Duration"]

```json
{"id":"20791","n":"Power Charge Duration","t":"small","sd":["20% increased [Charges|Power Charge] Duration"],"out":["13777","11741"]}
```

### 38. Power Charge Duration

- Match score: `115`
- `id`: 21327
- `n`: Power Charge Duration
- `t`: small
- `sd`: ["20% increased [Charges|Power Charge] Duration"]

```json
{"id":"21327","n":"Power Charge Duration","t":"small","sd":["20% increased [Charges|Power Charge] Duration"],"out":["56876"]}
```

### 39. Power Charge Duration

- Match score: `115`
- `id`: 24812
- `n`: Power Charge Duration
- `t`: small
- `sd`: ["20% increased [Charges|Power Charge] Duration"]

```json
{"id":"24812","n":"Power Charge Duration","t":"small","sd":["20% increased [Charges|Power Charge] Duration"],"out":["64643"]}
```

### 40. Power Charge Duration

- Match score: `115`
- `id`: 46380
- `n`: Power Charge Duration
- `t`: small
- `sd`: ["20% increased [Charges|Power Charge] Duration"]

```json
{"id":"46380","n":"Power Charge Duration","t":"small","sd":["20% increased [Charges|Power Charge] Duration"],"out":["21327"]}
```

### 41. Power Charge Duration

- Match score: `115`
- `id`: 56360
- `n`: Power Charge Duration
- `t`: small
- `sd`: ["20% increased [Charges|Power Charge] Duration"]

```json
{"id":"56360","n":"Power Charge Duration","t":"small","sd":["20% increased [Charges|Power Charge] Duration"],"out":["24812"]}
```

### 42. Power Charge Duration

- Match score: `115`
- `id`: 56876
- `n`: Power Charge Duration
- `t`: small
- `sd`: ["20% increased [Charges|Power Charge] Duration"]

```json
{"id":"56876","n":"Power Charge Duration","t":"small","sd":["20% increased [Charges|Power Charge] Duration"],"out":["46380"]}
```

### 43. Power Charge Duration

- Match score: `115`
- `id`: 64643
- `n`: Power Charge Duration
- `t`: small
- `sd`: ["20% increased [Charges|Power Charge] Duration"]

```json
{"id":"64643","n":"Power Charge Duration","t":"small","sd":["20% increased [Charges|Power Charge] Duration"],"out":["56360","27176"]}
```

### 44. Ambush Critical Damage

- Match score: `105`
- `id`: 52630
- `n`: Ambush Critical Damage
- `t`: small
- `sd`: ["[OpeningBlow|Opening Blows] have 30% increased [CriticalDamageBonus|Critical Damage Bonus]"]

```json
{"id":"52630","n":"Ambush Critical Damage","t":"small","sd":["[OpeningBlow|Opening Blows] have 30% increased [CriticalDamageBonus|Critical Damage Bonus]"],"out":["61800","28371"]}
```

### 45. Ambush Critical Damage

- Match score: `105`
- `id`: 61800
- `n`: Ambush Critical Damage
- `t`: small
- `sd`: ["[OpeningBlow|Opening Blows] have 30% increased [CriticalDamageBonus|Critical Damage Bonus]"]

```json
{"id":"61800","n":"Ambush Critical Damage","t":"small","sd":["[OpeningBlow|Opening Blows] have 30% increased [CriticalDamageBonus|Critical Damage Bonus]"]}
```

### 46. Attack Critical Damage

- Match score: `105`
- `id`: 26176
- `n`: Attack Critical Damage
- `t`: small
- `sd`: ["15% increased [CriticalDamageBonus|Critical Damage Bonus] for [Attack] Damage"]

```json
{"id":"26176","n":"Attack Critical Damage","t":"small","sd":["15% increased [CriticalDamageBonus|Critical Damage Bonus] for [Attack] Damage"],"out":["43650"]}
```

### 47. Attack Critical Damage

- Match score: `105`
- `id`: 32562
- `n`: Attack Critical Damage
- `t`: small
- `sd`: ["15% increased [CriticalDamageBonus|Critical Damage Bonus] for [Attack] Damage"]

```json
{"id":"32562","n":"Attack Critical Damage","t":"small","sd":["15% increased [CriticalDamageBonus|Critical Damage Bonus] for [Attack] Damage"],"out":["28722","3436","19802"]}
```

### 48. Attack Critical Damage

- Match score: `105`
- `id`: 3436
- `n`: Attack Critical Damage
- `t`: small
- `sd`: ["15% increased [CriticalDamageBonus|Critical Damage Bonus] for [Attack] Damage"]

```json
{"id":"3436","n":"Attack Critical Damage","t":"small","sd":["15% increased [CriticalDamageBonus|Critical Damage Bonus] for [Attack] Damage"],"out":["54254"]}
```

### 49. Attack Critical Damage

- Match score: `105`
- `id`: 40097
- `n`: Attack Critical Damage
- `t`: small
- `sd`: ["15% increased [CriticalDamageBonus|Critical Damage Bonus] for [Attack] Damage"]

```json
{"id":"40097","n":"Attack Critical Damage","t":"small","sd":["15% increased [CriticalDamageBonus|Critical Damage Bonus] for [Attack] Damage"],"out":["64321"]}
```

### 50. Attack Critical Damage

- Match score: `105`
- `id`: 53386
- `n`: Attack Critical Damage
- `t`: small
- `sd`: ["15% increased [CriticalDamageBonus|Critical Damage Bonus] for [Attack] Damage"]

```json
{"id":"53386","n":"Attack Critical Damage","t":"small","sd":["15% increased [CriticalDamageBonus|Critical Damage Bonus] for [Attack] Damage"],"out":["57388"]}
```

### 51. Attack Critical Damage

- Match score: `105`
- `id`: 54254
- `n`: Attack Critical Damage
- `t`: small
- `sd`: ["15% increased [CriticalDamageBonus|Critical Damage Bonus] for [Attack] Damage"]

```json
{"id":"54254","n":"Attack Critical Damage","t":"small","sd":["15% increased [CriticalDamageBonus|Critical Damage Bonus] for [Attack] Damage"],"out":["40097"]}
```

### 52. Ballista Critical Damage

- Match score: `105`
- `id`: 56897
- `n`: Ballista Critical Damage
- `t`: small
- `sd`: ["15% increased [Ballista] [CriticalDamageBonus|Critical Damage Bonus]"]

```json
{"id":"56897","n":"Ballista Critical Damage","t":"small","sd":["15% increased [Ballista] [CriticalDamageBonus|Critical Damage Bonus]"]}
```

### 53. Ballista Critical Damage

- Match score: `105`
- `id`: 63828
- `n`: Ballista Critical Damage
- `t`: small
- `sd`: ["15% increased [Ballista] [CriticalDamageBonus|Critical Damage Bonus]"]

```json
{"id":"63828","n":"Ballista Critical Damage","t":"small","sd":["15% increased [Ballista] [CriticalDamageBonus|Critical Damage Bonus]"]}
```

### 54. Bow Critical Damage

- Match score: `105`
- `id`: 25586
- `n`: Bow Critical Damage
- `t`: small
- `sd`: ["15% increased [CriticalDamageBonus|Critical Damage Bonus] with Bows"]

```json
{"id":"25586","n":"Bow Critical Damage","t":"small","sd":["15% increased [CriticalDamageBonus|Critical Damage Bonus] with Bows"],"out":["38993"]}
```

### 55. Bow Critical Damage

- Match score: `105`
- `id`: 38993
- `n`: Bow Critical Damage
- `t`: small
- `sd`: ["15% increased [CriticalDamageBonus|Critical Damage Bonus] with Bows"]

```json
{"id":"38993","n":"Bow Critical Damage","t":"small","sd":["15% increased [CriticalDamageBonus|Critical Damage Bonus] with Bows"],"out":["21112"]}
```

### 56. Critical Bleeding Damage

- Match score: `105`
- `id`: 23786
- `n`: Critical Bleeding Damage
- `t`: small
- `sd`: ["15% increased [BuffMagnitude|Magnitude] of [Bleeding|Bleeding] you inflict with [Critical|Critical Hits]"]

```json
{"id":"23786","n":"Critical Bleeding Damage","t":"small","sd":["15% increased [BuffMagnitude|Magnitude] of [Bleeding|Bleeding] you inflict with [Critical|Critical Hits]"],"out":["33391"]}
```

### 57. Critical Bleeding Damage

- Match score: `105`
- `id`: 39570
- `n`: Critical Bleeding Damage
- `t`: small
- `sd`: ["15% increased [BuffMagnitude|Magnitude] of [Bleeding|Bleeding] you inflict with [Critical|Critical Hits]"]

```json
{"id":"39570","n":"Critical Bleeding Damage","t":"small","sd":["15% increased [BuffMagnitude|Magnitude] of [Bleeding|Bleeding] you inflict with [Critical|Critical Hits]"],"out":["49394"]}
```

### 58. Critical Bleeding Damage

- Match score: `105`
- `id`: 49394
- `n`: Critical Bleeding Damage
- `t`: small
- `sd`: ["15% increased [BuffMagnitude|Magnitude] of [Bleeding|Bleeding] you inflict with [Critical|Critical Hits]"]

```json
{"id":"49394","n":"Critical Bleeding Damage","t":"small","sd":["15% increased [BuffMagnitude|Magnitude] of [Bleeding|Bleeding] you inflict with [Critical|Critical Hits]"],"out":["23786"]}
```

### 59. Critical Bleeding Damage and Bleeding Damage

- Match score: `105`
- `id`: 33391
- `n`: Critical Bleeding Damage and Bleeding Damage
- `t`: small
- `sd`: ["8% increased [BuffMagnitude|Magnitude] of [Bleeding|Bleeding] you inflict","10% increased [BuffMagnitude|Magnitude] of [Bleeding|Bleeding] you inflict with [Critical|Critical Hits]"]

```json
{"id":"33391","n":"Critical Bleeding Damage and Bleeding Damage","t":"small","sd":["8% increased [BuffMagnitude|Magnitude] of [Bleeding|Bleeding] you inflict","10% increased [BuffMagnitude|Magnitude] of [Bleeding|Bleeding] you inflict with [Critical|Critical Hits]"],"out":["56330","49661"]}
```

### 60. Critical Damage

- Match score: `105`
- `id`: 13419
- `n`: Critical Damage
- `t`: small
- `sd`: ["15% increased [CriticalDamageBonus|Critical Damage Bonus]"]

```json
{"id":"13419","n":"Critical Damage","t":"small","sd":["15% increased [CriticalDamageBonus|Critical Damage Bonus]"],"out":["14958"]}
```

### 61. Critical Damage

- Match score: `105`
- `id`: 14958
- `n`: Critical Damage
- `t`: small
- `sd`: ["20% increased [CriticalDamageBonus|Critical Damage Bonus] if you haven't dealt a [Critical|Critical Hit] [Recently]"]

```json
{"id":"14958","n":"Critical Damage","t":"small","sd":["20% increased [CriticalDamageBonus|Critical Damage Bonus] if you haven't dealt a [Critical|Critical Hit] [Recently]"],"out":["17548"]}
```

### 62. Critical Damage

- Match score: `105`
- `id`: 20024
- `n`: Critical Damage
- `t`: small
- `sd`: ["15% increased [CriticalDamageBonus|Critical Damage Bonus]"]

```json
{"id":"20024","n":"Critical Damage","t":"small","sd":["15% increased [CriticalDamageBonus|Critical Damage Bonus]"],"out":["44223"]}
```

### 63. Critical Damage

- Match score: `105`
- `id`: 21017
- `n`: Critical Damage
- `t`: small
- `sd`: ["15% increased [CriticalDamageBonus|Critical Damage Bonus]"]

```json
{"id":"21017","n":"Critical Damage","t":"small","sd":["15% increased [CriticalDamageBonus|Critical Damage Bonus]"],"out":["26969","55789"]}
```

### 64. Critical Damage

- Match score: `105`
- `id`: 23915
- `n`: Critical Damage
- `t`: small
- `sd`: ["15% increased [CriticalDamageBonus|Critical Damage Bonus]"]

```json
{"id":"23915","n":"Critical Damage","t":"small","sd":["15% increased [CriticalDamageBonus|Critical Damage Bonus]"],"out":["41529"]}
```

### 65. Critical Damage

- Match score: `105`
- `id`: 26319
- `n`: Critical Damage
- `t`: small
- `sd`: ["15% increased [CriticalDamageBonus|Critical Damage Bonus]"]

```json
{"id":"26319","n":"Critical Damage","t":"small","sd":["15% increased [CriticalDamageBonus|Critical Damage Bonus]"],"out":["30990"]}
```

### 66. Critical Damage

- Match score: `105`
- `id`: 28223
- `n`: Critical Damage
- `t`: small
- `sd`: ["20% increased [CriticalDamageBonus|Critical Damage Bonus]"]

```json
{"id":"28223","n":"Critical Damage","t":"small","sd":["20% increased [CriticalDamageBonus|Critical Damage Bonus]"],"out":["6100"]}
```

### 67. Critical Damage

- Match score: `105`
- `id`: 29959
- `n`: Critical Damage
- `t`: small
- `sd`: ["15% increased [CriticalDamageBonus|Critical Damage Bonus]"]

```json
{"id":"29959","n":"Critical Damage","t":"small","sd":["15% increased [CriticalDamageBonus|Critical Damage Bonus]"],"out":["6891","60362"]}
```

### 68. Critical Damage

- Match score: `105`
- `id`: 32660
- `n`: Critical Damage
- `t`: small
- `sd`: ["15% increased [CriticalDamageBonus|Critical Damage Bonus]"]

```json
{"id":"32660","n":"Critical Damage","t":"small","sd":["15% increased [CriticalDamageBonus|Critical Damage Bonus]"]}
```

### 69. Critical Damage

- Match score: `105`
- `id`: 3458
- `n`: Critical Damage
- `t`: small
- `sd`: ["15% increased [CriticalDamageBonus|Critical Damage Bonus]"]

```json
{"id":"3458","n":"Critical Damage","t":"small","sd":["15% increased [CriticalDamageBonus|Critical Damage Bonus]"],"out":["45609"]}
```

### 70. Critical Damage

- Match score: `105`
- `id`: 34621
- `n`: Critical Damage
- `t`: small
- `sd`: ["15% increased [CriticalDamageBonus|Critical Damage Bonus]"]

```json
{"id":"34621","n":"Critical Damage","t":"small","sd":["15% increased [CriticalDamageBonus|Critical Damage Bonus]"],"out":["38541"]}
```

### 71. Critical Damage

- Match score: `105`
- `id`: 36602
- `n`: Critical Damage
- `t`: small
- `sd`: ["15% increased [CriticalDamageBonus|Critical Damage Bonus]"]

```json
{"id":"36602","n":"Critical Damage","t":"small","sd":["15% increased [CriticalDamageBonus|Critical Damage Bonus]"],"out":["18465"]}
```

### 72. Critical Damage

- Match score: `105`
- `id`: 38541
- `n`: Critical Damage
- `t`: small
- `sd`: ["15% increased [CriticalDamageBonus|Critical Damage Bonus]"]

```json
{"id":"38541","n":"Critical Damage","t":"small","sd":["15% increased [CriticalDamageBonus|Critical Damage Bonus]"],"out":["61601"]}
```

### 73. Critical Damage

- Match score: `105`
- `id`: 39540
- `n`: Critical Damage
- `t`: small
- `sd`: ["15% increased [CriticalDamageBonus|Critical Damage Bonus]"]

```json
{"id":"39540","n":"Critical Damage","t":"small","sd":["15% increased [CriticalDamageBonus|Critical Damage Bonus]"],"out":["55933","50558"]}
```

### 74. Critical Damage

- Match score: `105`
- `id`: 39569
- `n`: Critical Damage
- `t`: small
- `sd`: ["15% increased [CriticalDamageBonus|Critical Damage Bonus]"]

```json
{"id":"39569","n":"Critical Damage","t":"small","sd":["15% increased [CriticalDamageBonus|Critical Damage Bonus]"],"out":["3458","7353"]}
```

### 75. Critical Damage

- Match score: `105`
- `id`: 41529
- `n`: Critical Damage
- `t`: small
- `sd`: ["15% increased [CriticalDamageBonus|Critical Damage Bonus]"]

```json
{"id":"41529","n":"Critical Damage","t":"small","sd":["15% increased [CriticalDamageBonus|Critical Damage Bonus]"],"out":["21380"]}
```

### 76. Critical Damage

- Match score: `105`
- `id`: 4157
- `n`: Critical Damage
- `t`: small
- `sd`: ["15% increased [CriticalDamageBonus|Critical Damage Bonus]"]

```json
{"id":"4157","n":"Critical Damage","t":"small","sd":["15% increased [CriticalDamageBonus|Critical Damage Bonus]"],"out":["49220"]}
```

### 77. Critical Damage

- Match score: `105`
- `id`: 41665
- `n`: Critical Damage
- `t`: small
- `sd`: ["15% increased [CriticalDamageBonus|Critical Damage Bonus]"]

```json
{"id":"41665","n":"Critical Damage","t":"small","sd":["15% increased [CriticalDamageBonus|Critical Damage Bonus]"],"out":["50562"]}
```

### 78. Critical Damage

- Match score: `105`
- `id`: 44223
- `n`: Critical Damage
- `t`: small
- `sd`: ["15% increased [CriticalDamageBonus|Critical Damage Bonus]"]

```json
{"id":"44223","n":"Critical Damage","t":"small","sd":["15% increased [CriticalDamageBonus|Critical Damage Bonus]"]}
```

### 79. Critical Damage

- Match score: `105`
- `id`: 44357
- `n`: Critical Damage
- `t`: small
- `sd`: ["20% increased [CriticalDamageBonus|Critical Damage Bonus]"]

```json
{"id":"44357","n":"Critical Damage","t":"small","sd":["20% increased [CriticalDamageBonus|Critical Damage Bonus]"],"out":["63713"]}
```

### 80. Critical Damage

- Match score: `105`
- `id`: 44420
- `n`: Critical Damage
- `t`: small
- `sd`: ["15% increased [CriticalDamageBonus|Critical Damage Bonus]"]

```json
{"id":"44420","n":"Critical Damage","t":"small","sd":["15% increased [CriticalDamageBonus|Critical Damage Bonus]"],"out":["28021"]}
```

### 81. Critical Damage

- Match score: `105`
- `id`: 45609
- `n`: Critical Damage
- `t`: small
- `sd`: ["15% increased [CriticalDamageBonus|Critical Damage Bonus]"]

```json
{"id":"45609","n":"Critical Damage","t":"small","sd":["15% increased [CriticalDamageBonus|Critical Damage Bonus]"]}
```

### 82. Critical Damage

- Match score: `105`
- `id`: 55088
- `n`: Critical Damage
- `t`: small
- `sd`: ["15% increased [CriticalDamageBonus|Critical Damage Bonus]"]

```json
{"id":"55088","n":"Critical Damage","t":"small","sd":["15% increased [CriticalDamageBonus|Critical Damage Bonus]"],"out":["61196"]}
```

### 83. Critical Damage

- Match score: `105`
- `id`: 55596
- `n`: Critical Damage
- `t`: small
- `sd`: ["15% increased [CriticalDamageBonus|Critical Damage Bonus]"]

```json
{"id":"55596","n":"Critical Damage","t":"small","sd":["15% increased [CriticalDamageBonus|Critical Damage Bonus]"],"out":["8509"]}
```

### 84. Critical Damage

- Match score: `105`
- `id`: 55789
- `n`: Critical Damage
- `t`: small
- `sd`: ["15% increased [CriticalDamageBonus|Critical Damage Bonus]"]

```json
{"id":"55789","n":"Critical Damage","t":"small","sd":["15% increased [CriticalDamageBonus|Critical Damage Bonus]"],"out":["41665"]}
```

### 85. Critical Damage

- Match score: `105`
- `id`: 57181
- `n`: Critical Damage
- `t`: small
- `sd`: ["20% increased [CriticalDamageBonus|Critical Damage Bonus]"]

```json
{"id":"57181","n":"Critical Damage","t":"small","sd":["20% increased [CriticalDamageBonus|Critical Damage Bonus]"],"out":["52448"]}
```

### 86. Critical Damage

- Match score: `105`
- `id`: 59039
- `n`: Critical Damage
- `t`: small
- `sd`: ["20% increased [CriticalDamageBonus|Critical Damage Bonus]"]

```json
{"id":"59039","n":"Critical Damage","t":"small","sd":["20% increased [CriticalDamageBonus|Critical Damage Bonus]"],"out":["28223"]}
```

### 87. Critical Damage

- Match score: `105`
- `id`: 59256
- `n`: Critical Damage
- `t`: small
- `sd`: ["15% increased [CriticalDamageBonus|Critical Damage Bonus]"]

```json
{"id":"59256","n":"Critical Damage","t":"small","sd":["15% increased [CriticalDamageBonus|Critical Damage Bonus]"],"out":["8531"]}
```

### 88. Critical Damage

- Match score: `105`
- `id`: 60362
- `n`: Critical Damage
- `t`: small
- `sd`: ["15% increased [CriticalDamageBonus|Critical Damage Bonus]"]

```json
{"id":"60362","n":"Critical Damage","t":"small","sd":["15% increased [CriticalDamageBonus|Critical Damage Bonus]"],"out":["56265"]}
```

### 89. Critical Damage

- Match score: `105`
- `id`: 6100
- `n`: Critical Damage
- `t`: small
- `sd`: ["20% increased [CriticalDamageBonus|Critical Damage Bonus]"]

```json
{"id":"6100","n":"Critical Damage","t":"small","sd":["20% increased [CriticalDamageBonus|Critical Damage Bonus]"],"out":["20963"]}
```

### 90. Critical Damage

- Match score: `105`
- `id`: 630
- `n`: Critical Damage
- `t`: small
- `sd`: ["15% increased [CriticalDamageBonus|Critical Damage Bonus]"]

```json
{"id":"630","n":"Critical Damage","t":"small","sd":["15% increased [CriticalDamageBonus|Critical Damage Bonus]"],"out":["13419"]}
```

### 91. Critical Damage

- Match score: `105`
- `id`: 6891
- `n`: Critical Damage
- `t`: small
- `sd`: ["15% increased [CriticalDamageBonus|Critical Damage Bonus]"]

```json
{"id":"6891","n":"Critical Damage","t":"small","sd":["15% increased [CriticalDamageBonus|Critical Damage Bonus]"],"out":["56265"]}
```

### 92. Critical Damage

- Match score: `105`
- `id`: 8631
- `n`: Critical Damage
- `t`: small
- `sd`: ["15% increased [CriticalDamageBonus|Critical Damage Bonus]"]

```json
{"id":"8631","n":"Critical Damage","t":"small","sd":["15% increased [CriticalDamageBonus|Critical Damage Bonus]"],"out":["32660","59256","30979"]}
```

### 93. Critical Damage against Enemies exited your Presence Recently

- Match score: `105`
- `id`: 11509
- `n`: Critical Damage against Enemies exited your Presence Recently
- `t`: small
- `sd`: ["15% increased [CriticalDamageBonus|Critical Damage Bonus] against Enemies that have exited your [Presence] [Recently]"]

```json
{"id":"11509","n":"Critical Damage against Enemies exited your Presence Recently","t":"small","sd":["15% increased [CriticalDamageBonus|Critical Damage Bonus] against Enemies that have exited your [Presence] [Recently]"],"out":["7465"]}
```

### 94. Critical Damage against Enemies exited your Presence Recently

- Match score: `105`
- `id`: 7465
- `n`: Critical Damage against Enemies exited your Presence Recently
- `t`: small
- `sd`: ["15% increased [CriticalDamageBonus|Critical Damage Bonus] against Enemies that have exited your [Presence] [Recently]"]

```json
{"id":"7465","n":"Critical Damage against Enemies exited your Presence Recently","t":"small","sd":["15% increased [CriticalDamageBonus|Critical Damage Bonus] against Enemies that have exited your [Presence] [Recently]"],"out":["17664"]}
```

### 95. Critical Damage against Stunned Enemies

- Match score: `105`
- `id`: 21070
- `n`: Critical Damage against Stunned Enemies
- `t`: small
- `sd`: ["15% increased [CriticalDamageBonus|Critical Damage Bonus] against Stunned Enemies"]

```json
{"id":"21070","n":"Critical Damage against Stunned Enemies","t":"small","sd":["15% increased [CriticalDamageBonus|Critical Damage Bonus] against Stunned Enemies"],"out":["57388"]}
```

### 96. Critical Damage against Stunned Enemies

- Match score: `105`
- `id`: 35048
- `n`: Critical Damage against Stunned Enemies
- `t`: small
- `sd`: ["15% increased [CriticalDamageBonus|Critical Damage Bonus] against Stunned Enemies"]

```json
{"id":"35048","n":"Critical Damage against Stunned Enemies","t":"small","sd":["15% increased [CriticalDamageBonus|Critical Damage Bonus] against Stunned Enemies"],"out":["43650"]}
```

### 97. Critical Damage and Critical Damage against Stunned Enemies

- Match score: `105`
- `id`: 43650
- `n`: Critical Damage and Critical Damage against Stunned Enemies
- `t`: small
- `sd`: ["10% increased [CriticalDamageBonus|Critical Damage Bonus]","10% increased [CriticalDamageBonus|Critical Damage Bonus] against Stunned Enemies"]

```json
{"id":"43650","n":"Critical Damage and Critical Damage against Stunned Enemies","t":"small","sd":["10% increased [CriticalDamageBonus|Critical Damage Bonus]","10% increased [CriticalDamageBonus|Critical Damage Bonus] against Stunned Enemies"],"out":["21070","53386"]}
```

### 98. Critical Damage and reduced Armour, Evasion and Energy Shield

- Match score: `105`
- `id`: 7353
- `n`: Critical Damage and reduced Armour, Evasion and Energy Shield
- `t`: small
- `sd`: ["20% increased [CriticalDamageBonus|Critical Damage Bonus]","10% reduced [Armour], [Evasion] and [EnergyShield|Energy Shield]"]

```json
{"id":"7353","n":"Critical Damage and reduced Armour, Evasion and Energy Shield","t":"small","sd":["20% increased [CriticalDamageBonus|Critical Damage Bonus]","10% reduced [Armour], [Evasion] and [EnergyShield|Energy Shield]"],"out":["9046"]}
```

### 99. Critical Damage and reduced Armour, Evasion and Energy Shield

- Match score: `105`
- `id`: 9046
- `n`: Critical Damage and reduced Armour, Evasion and Energy Shield
- `t`: small
- `sd`: ["20% increased [CriticalDamageBonus|Critical Damage Bonus]","10% reduced [Armour], [Evasion] and [EnergyShield|Energy Shield]"]

```json
{"id":"9046","n":"Critical Damage and reduced Armour, Evasion and Energy Shield","t":"small","sd":["20% increased [CriticalDamageBonus|Critical Damage Bonus]","10% reduced [Armour], [Evasion] and [EnergyShield|Energy Shield]"],"out":["56776"]}
```

### 100. Critical Damage Bonus on You

- Match score: `105`
- `id`: 25092
- `n`: Critical Damage Bonus on You
- `t`: small
- `sd`: ["[Hit|Hits] against you have 12% reduced [CriticalDamageBonus|Critical Damage Bonus]"]

```json
{"id":"25092","n":"Critical Damage Bonus on You","t":"small","sd":["[Hit|Hits] against you have 12% reduced [CriticalDamageBonus|Critical Damage Bonus]"],"out":["34313"]}
```

### 101. Critical Damage Bonus on You

- Match score: `105`
- `id`: 59061
- `n`: Critical Damage Bonus on You
- `t`: small
- `sd`: ["[Hit|Hits] against you have 15% reduced [CriticalDamageBonus|Critical Damage Bonus]"]

```json
{"id":"59061","n":"Critical Damage Bonus on You","t":"small","sd":["[Hit|Hits] against you have 15% reduced [CriticalDamageBonus|Critical Damage Bonus]"],"out":["28267"]}
```

### 102. Critical Damage Bonus on You

- Match score: `105`
- `id`: 8509
- `n`: Critical Damage Bonus on You
- `t`: small
- `sd`: ["[Hit|Hits] against you have 15% reduced [CriticalDamageBonus|Critical Damage Bonus]"]

```json
{"id":"8509","n":"Critical Damage Bonus on You","t":"small","sd":["[Hit|Hits] against you have 15% reduced [CriticalDamageBonus|Critical Damage Bonus]"],"out":["59061"]}
```

### 103. Critical Damage while Readied

- Match score: `105`
- `id`: 38663
- `n`: Critical Damage while Readied
- `t`: small
- `sd`: ["Skills used while [ReadyStance|Readied] have 20% increased [CriticalDamageBonus|Critical Damage Bonus]"]

```json
{"id":"38663","n":"Critical Damage while Readied","t":"small","sd":["Skills used while [ReadyStance|Readied] have 20% increased [CriticalDamageBonus|Critical Damage Bonus]"],"out":["3516","39564","49618"]}
```

### 104. Critical Hit Damage

- Match score: `105`
- `id`: 30990
- `n`: Critical Hit Damage
- `t`: small
- `sd`: ["15% increased [CriticalDamageBonus|Critical Damage Bonus]"]

```json
{"id":"30990","n":"Critical Hit Damage","t":"small","sd":["15% increased [CriticalDamageBonus|Critical Damage Bonus]"],"out":["58939"]}
```

### 105. Critical Hit Damage

- Match score: `105`
- `id`: 33946
- `n`: Critical Hit Damage
- `t`: small
- `sd`: ["15% increased [CriticalDamageBonus|Critical Damage Bonus]"]

```json
{"id":"33946","n":"Critical Hit Damage","t":"small","sd":["15% increased [CriticalDamageBonus|Critical Damage Bonus]"],"out":["34074","57227"]}
```

### 106. Critical Hit Damage against Bleeding Enemies

- Match score: `105`
- `id`: 57227
- `n`: Critical Hit Damage against Bleeding Enemies
- `t`: small
- `sd`: ["15% increased [CriticalDamageBonus|Critical Damage Bonus] against [Bleeding] Enemies"]

```json
{"id":"57227","n":"Critical Hit Damage against Bleeding Enemies","t":"small","sd":["15% increased [CriticalDamageBonus|Critical Damage Bonus] against [Bleeding] Enemies"],"out":["23259"]}
```

### 107. Crossbow Critical Damage

- Match score: `105`
- `id`: 31763
- `n`: Crossbow Critical Damage
- `t`: small
- `sd`: ["15% increased [CriticalDamageBonus|Critical Damage Bonus] with [Crossbow|Crossbows]"]

```json
{"id":"31763","n":"Crossbow Critical Damage","t":"small","sd":["15% increased [CriticalDamageBonus|Critical Damage Bonus] with [Crossbow|Crossbows]"],"out":["54127"]}
```

### 108. Crossbow Critical Damage

- Match score: `105`
- `id`: 33415
- `n`: Crossbow Critical Damage
- `t`: small
- `sd`: ["15% increased [CriticalDamageBonus|Critical Damage Bonus] with [Crossbow|Crossbows]"]

```json
{"id":"33415","n":"Crossbow Critical Damage","t":"small","sd":["15% increased [CriticalDamageBonus|Critical Damage Bonus] with [Crossbow|Crossbows]"],"out":["31763"]}
```

### 109. Dagger Critical Damage

- Match score: `105`
- `id`: 35755
- `n`: Dagger Critical Damage
- `t`: small
- `sd`: ["20% increased [CriticalDamageBonus|Critical Damage Bonus] with [Dagger|Daggers]"]

```json
{"id":"35755","n":"Dagger Critical Damage","t":"small","sd":["20% increased [CriticalDamageBonus|Critical Damage Bonus] with [Dagger|Daggers]"],"out":["54058"]}
```

### 110. Dagger Critical Damage

- Match score: `105`
- `id`: 54058
- `n`: Dagger Critical Damage
- `t`: small
- `sd`: ["20% increased [CriticalDamageBonus|Critical Damage Bonus] with [Dagger|Daggers]"]

```json
{"id":"54058","n":"Dagger Critical Damage","t":"small","sd":["20% increased [CriticalDamageBonus|Critical Damage Bonus] with [Dagger|Daggers]"],"out":["62001"]}
```

### 111. Flask Charges and Physical Damage

- Match score: `105`
- `id`: 10733
- `n`: Flask Charges and Physical Damage
- `t`: small
- `sd`: ["8% increased [Flask|Flask] Charges gained","8% increased [Physical] Damage"]

```json
{"id":"10733","n":"Flask Charges and Physical Damage","t":"small","sd":["8% increased [Flask|Flask] Charges gained","8% increased [Physical] Damage"],"out":["38025","42118"]}
```

### 112. Flask Charges and Physical Damage

- Match score: `105`
- `id`: 34282
- `n`: Flask Charges and Physical Damage
- `t`: small
- `sd`: ["8% increased [Flask|Flask] Charges gained","8% increased [Physical] Damage"]

```json
{"id":"34282","n":"Flask Charges and Physical Damage","t":"small","sd":["8% increased [Flask|Flask] Charges gained","8% increased [Physical] Damage"],"out":["1594"]}
```

### 113. Flask Charges and Physical Damage

- Match score: `105`
- `id`: 44553
- `n`: Flask Charges and Physical Damage
- `t`: small
- `sd`: ["8% increased [Flask|Flask] Charges gained","8% increased [Physical] Damage"]

```json
{"id":"44553","n":"Flask Charges and Physical Damage","t":"small","sd":["8% increased [Flask|Flask] Charges gained","8% increased [Physical] Damage"],"out":["4743"]}
```

### 114. Flask Charges and Physical Damage

- Match score: `105`
- `id`: 4743
- `n`: Flask Charges and Physical Damage
- `t`: small
- `sd`: ["8% increased [Flask|Flask] Charges gained","8% increased [Physical] Damage"]

```json
{"id":"4743","n":"Flask Charges and Physical Damage","t":"small","sd":["8% increased [Flask|Flask] Charges gained","8% increased [Physical] Damage"],"out":["10733"]}
```

### 115. Gain Maximum Endurance Charges on Gaining Endurance Charge

- Match score: `105`
- `id`: 12601
- `n`: Gain Maximum Endurance Charges on Gaining Endurance Charge
- `t`: small
- `sd`: ["2% chance that if you would gain [Charges|Endurance Charges], you instead gain up to maximum [Charges|Endurance Charges]"]

```json
{"id":"12601","n":"Gain Maximum Endurance Charges on Gaining Endurance Charge","t":"small","sd":["2% chance that if you would gain [Charges|Endurance Charges], you instead gain up to maximum [Charges|Endurance Charges]"],"out":["50908","35745"]}
```

### 116. Gain Maximum Endurance Charges on Gaining Endurance Charge

- Match score: `105`
- `id`: 35745
- `n`: Gain Maximum Endurance Charges on Gaining Endurance Charge
- `t`: small
- `sd`: ["2% chance that if you would gain [Charges|Endurance Charges], you instead gain up to maximum [Charges|Endurance Charges]"]

```json
{"id":"35745","n":"Gain Maximum Endurance Charges on Gaining Endurance Charge","t":"small","sd":["2% chance that if you would gain [Charges|Endurance Charges], you instead gain up to maximum [Charges|Endurance Charges]"]}
```

### 117. Gain Maximum Endurance Charges on Gaining Endurance Charge

- Match score: `105`
- `id`: 483
- `n`: Gain Maximum Endurance Charges on Gaining Endurance Charge
- `t`: small
- `sd`: ["2% chance that if you would gain [Charges|Endurance Charges], you instead gain up to maximum [Charges|Endurance Charges]"]

```json
{"id":"483","n":"Gain Maximum Endurance Charges on Gaining Endurance Charge","t":"small","sd":["2% chance that if you would gain [Charges|Endurance Charges], you instead gain up to maximum [Charges|Endurance Charges]"],"out":["12601","35745"]}
```

### 118. Gain Maximum Frenzy Charges on Gaining Frenzy Charge

- Match score: `105`
- `id`: 25058
- `n`: Gain Maximum Frenzy Charges on Gaining Frenzy Charge
- `t`: small
- `sd`: ["2% chance that if you would gain [Charges|Frenzy Charges], you instead gain up to your maximum number of [Charges|Frenzy Charges]"]

```json
{"id":"25058","n":"Gain Maximum Frenzy Charges on Gaining Frenzy Charge","t":"small","sd":["2% chance that if you would gain [Charges|Frenzy Charges], you instead gain up to your maximum number of [Charges|Frenzy Charges]"],"out":["48828","4681"]}
```

### 119. Gain Maximum Frenzy Charges on Gaining Frenzy Charge

- Match score: `105`
- `id`: 4681
- `n`: Gain Maximum Frenzy Charges on Gaining Frenzy Charge
- `t`: small
- `sd`: ["2% chance that if you would gain [Charges|Frenzy Charges], you instead gain up to your maximum number of [Charges|Frenzy Charges]"]

```json
{"id":"4681","n":"Gain Maximum Frenzy Charges on Gaining Frenzy Charge","t":"small","sd":["2% chance that if you would gain [Charges|Frenzy Charges], you instead gain up to your maximum number of [Charges|Frenzy Charges]"],"out":["48828","26228"]}
```

### 120. Gain Maximum Frenzy Charges on Gaining Frenzy Charge

- Match score: `105`
- `id`: 48828
- `n`: Gain Maximum Frenzy Charges on Gaining Frenzy Charge
- `t`: small
- `sd`: ["2% chance that if you would gain [Charges|Frenzy Charges], you instead gain up to your maximum number of [Charges|Frenzy Charges]"]

```json
{"id":"48828","n":"Gain Maximum Frenzy Charges on Gaining Frenzy Charge","t":"small","sd":["2% chance that if you would gain [Charges|Frenzy Charges], you instead gain up to your maximum number of [Charges|Frenzy Charges]"],"out":["34840"]}
```

## Passive edges

- Source: `build_knowledge/compact/passive_tree_edges.json`
- Matches included: `0`

_No keyword matches in this index._

## Gems and skills

- Source: `build_knowledge/compact/gem_index.json`
- Matches included: `120`

### 1. [{'flags': 0, 'keywordFlags': 0, 'name': 'ExposureDuration', 'type': 'BASE', '1': {'type': 'Condition', 'var': 'CritInPast8Sec'}, '2': {'type': 'Condition', 'var': 'ColdHasDamage'}}, {'flags': 0, 'keywordFlags': 0, 'name': 'InflictExposure', 'type': 'FLAG', 'value': True, '1': {'type': 'Condition', 'var': 'CritInPast8Sec'}, '2': {'type': 'Condition', 'var': 'ColdHasDamage'}}]

- Match score: `105`
- `k`: inflict_exposure_for_x_ms_on_cold_crit
- `n`: [{'flags': 0, 'keywordFlags': 0, 'name': 'ExposureDuration', 'type': 'BASE', '1': {'type': 'Condition', 'var': 'CritInPast8Sec'}, '2': {'type': 'Condition', 'var': 'ColdHasDamage'}}, {'flags': 0, 'keywordFlags': 0, 'name': 'InflictExposure', 'type': 'FLAG', 'value': True, '1': {'type': 'Condition', 'var': 'CritInPast8Sec'}, '2': {'type': 'Condition', 'var': 'ColdHasDamage'}}]
- `cat`: pob_skill_stat_map
- `src`: pob_data_poe2/SkillStatMap.json

```json
{"k":"inflict_exposure_for_x_ms_on_cold_crit","n":"[{'flags': 0, 'keywordFlags': 0, 'name': 'ExposureDuration', 'type': 'BASE', '1': {'type': 'Condition', 'var': 'CritInPast8Sec'}, '2': {'type': 'Condition', 'var': 'ColdHasDamage'}}, {'flags': 0, 'keywordFlags': 0, 'name': 'InflictExposure', 'type': 'FLAG', 'value': True, '1': {'type': 'Condition', 'var': 'CritInPast8Sec'}, '2': {'type': 'Condition', 'var': 'ColdHasDamage'}}]","cat":"pob_skill_stat_map","src":"pob_data_poe2/SkillStatMap.json","v":[{"flags":0,"keywordFlags":0,"name":"ExposureDuration","type":"BASE","1":{"type":"Condition","var":"CritInPast8Sec"},"2":{"type":"Condition","var":"ColdHasDamage"}},{"flags":0,"keywordFlags":0,"name":"InflictExposure","type":"FLAG","value":true,"1":{"type":"Condition","var":"CritInPast8Sec"},"2":{"type":"Condition","var":"ColdHasDamage"}}]}
```

### 2. GAHarborBossChargeStomp

- Match score: `105`
- `k`: GAHarborBossChargeStomp
- `n`: GAHarborBossChargeStomp
- `cat`: repoe_skills
- `src`: repoe_poe2/skills.json
- `is_support`: False

```json
{"k":"GAHarborBossChargeStomp","n":"GAHarborBossChargeStomp","cat":"repoe_skills","src":"repoe_poe2/skills.json","is_support":false}
```

### 3. GAHarborBossChargeStompFire

- Match score: `105`
- `k`: GAHarborBossChargeStompFire
- `n`: GAHarborBossChargeStompFire
- `cat`: repoe_skills
- `src`: repoe_poe2/skills.json
- `is_support`: False

```json
{"k":"GAHarborBossChargeStompFire","n":"GAHarborBossChargeStompFire","cat":"repoe_skills","src":"repoe_poe2/skills.json","is_support":false}
```

### 4. SupportIncreasedCriticalDamagePlayer

- Match score: `105`
- `k`: SupportIncreasedCriticalDamagePlayer
- `n`: SupportIncreasedCriticalDamagePlayer
- `cat`: repoe_skills
- `src`: repoe_poe2/skills.json
- `support`: {"added_minion_types":null,"added_types":null,"allowed_types":["Hit"],"excluded_types":null,"letter":"","supports_gems_only":false}
- `is_support`: True

```json
{"k":"SupportIncreasedCriticalDamagePlayer","n":"SupportIncreasedCriticalDamagePlayer","cat":"repoe_skills","src":"repoe_poe2/skills.json","support":{"added_minion_types":null,"added_types":null,"allowed_types":["Hit"],"excluded_types":null,"letter":"","supports_gems_only":false},"is_support":true}
```

### 5. [{'flags': 0, 'keywordFlags': 0, 'name': 'CritChance', 'type': 'INC', '1': {'type': 'Multiplier', 'var': 'PowerCharge'}}]

- Match score: `80`
- `k`: critical_strike_chance_+%_per_power_charge
- `n`: [{'flags': 0, 'keywordFlags': 0, 'name': 'CritChance', 'type': 'INC', '1': {'type': 'Multiplier', 'var': 'PowerCharge'}}]
- `cat`: pob_skill_stat_map
- `src`: pob_data_poe2/SkillStatMap.json

```json
{"k":"critical_strike_chance_+%_per_power_charge","n":"[{'flags': 0, 'keywordFlags': 0, 'name': 'CritChance', 'type': 'INC', '1': {'type': 'Multiplier', 'var': 'PowerCharge'}}]","cat":"pob_skill_stat_map","src":"pob_data_poe2/SkillStatMap.json","v":[{"flags":0,"keywordFlags":0,"name":"CritChance","type":"INC","1":{"type":"Multiplier","var":"PowerCharge"}}]}
```

### 6. [{'flags': 0, 'keywordFlags': 0, 'name': 'CritMultiplier', 'type': 'BASE', '1': {'type': 'Multiplier', 'var': 'PowerCharge'}}]

- Match score: `80`
- `k`: critical_strike_multiplier_+_per_power_charge
- `n`: [{'flags': 0, 'keywordFlags': 0, 'name': 'CritMultiplier', 'type': 'BASE', '1': {'type': 'Multiplier', 'var': 'PowerCharge'}}]
- `cat`: pob_skill_stat_map
- `src`: pob_data_poe2/SkillStatMap.json

```json
{"k":"critical_strike_multiplier_+_per_power_charge","n":"[{'flags': 0, 'keywordFlags': 0, 'name': 'CritMultiplier', 'type': 'BASE', '1': {'type': 'Multiplier', 'var': 'PowerCharge'}}]","cat":"pob_skill_stat_map","src":"pob_data_poe2/SkillStatMap.json","v":[{"flags":0,"keywordFlags":0,"name":"CritMultiplier","type":"BASE","1":{"type":"Multiplier","var":"PowerCharge"}}]}
```

### 7. [{'flags': 0, 'keywordFlags': 4096, 'name': 'CritMultiplier', 'type': 'BASE', '1': {'type': 'Multiplier', 'var': 'PowerCharge'}}]

- Match score: `80`
- `k`: trap_critical_strike_multiplier_+_per_power_charge
- `n`: [{'flags': 0, 'keywordFlags': 4096, 'name': 'CritMultiplier', 'type': 'BASE', '1': {'type': 'Multiplier', 'var': 'PowerCharge'}}]
- `cat`: pob_skill_stat_map
- `src`: pob_data_poe2/SkillStatMap.json

```json
{"k":"trap_critical_strike_multiplier_+_per_power_charge","n":"[{'flags': 0, 'keywordFlags': 4096, 'name': 'CritMultiplier', 'type': 'BASE', '1': {'type': 'Multiplier', 'var': 'PowerCharge'}}]","cat":"pob_skill_stat_map","src":"pob_data_poe2/SkillStatMap.json","v":[{"flags":0,"keywordFlags":4096,"name":"CritMultiplier","type":"BASE","1":{"type":"Multiplier","var":"PowerCharge"}}]}
```

### 8. [{'flags': 0, 'keywordFlags': 8192, 'name': 'CritChance', 'type': 'INC', '1': {'type': 'Multiplier', 'var': 'PowerCharge'}}]

- Match score: `80`
- `k`: mine_critical_strike_chance_+%_per_power_charge
- `n`: [{'flags': 0, 'keywordFlags': 8192, 'name': 'CritChance', 'type': 'INC', '1': {'type': 'Multiplier', 'var': 'PowerCharge'}}]
- `cat`: pob_skill_stat_map
- `src`: pob_data_poe2/SkillStatMap.json

```json
{"k":"mine_critical_strike_chance_+%_per_power_charge","n":"[{'flags': 0, 'keywordFlags': 8192, 'name': 'CritChance', 'type': 'INC', '1': {'type': 'Multiplier', 'var': 'PowerCharge'}}]","cat":"pob_skill_stat_map","src":"pob_data_poe2/SkillStatMap.json","v":[{"flags":0,"keywordFlags":8192,"name":"CritChance","type":"INC","1":{"type":"Multiplier","var":"PowerCharge"}}]}
```

### 9. Blazing Critical

- Match score: `80`
- `k`: Metadata/Items/Gems/SkillGemBlazingCriticalSupport
- `n`: Blazing Critical
- `cat`: pob_gems
- `src`: pob_data_poe2/Gems.json
- `tags`: {"attack":true,"duration":true,"fire":true,"support":true}

```json
{"k":"Metadata/Items/Gems/SkillGemBlazingCriticalSupport","n":"Blazing Critical","cat":"pob_gems","src":"pob_data_poe2/Gems.json","tags":{"attack":true,"duration":true,"fire":true,"support":true}}
```

### 10. Metadata/Items/Gems/SupportGemBlazingCritical

- Match score: `80`
- `k`: Metadata/Items/Gems/SupportGemBlazingCritical
- `n`: Metadata/Items/Gems/SupportGemBlazingCritical
- `cat`: repoe_skill_gems
- `src`: repoe_poe2/skill_gems.json
- `tags`: ["support","attack","fire","duration"]
- `base`: {"display_name":"Blazing Critical","id":"Metadata/Items/Gems/SupportGemBlazingCritical","release_state":"released"}

```json
{"k":"Metadata/Items/Gems/SupportGemBlazingCritical","n":"Metadata/Items/Gems/SupportGemBlazingCritical","cat":"repoe_skill_gems","src":"repoe_poe2/skill_gems.json","base":{"display_name":"Blazing Critical","id":"Metadata/Items/Gems/SupportGemBlazingCritical","release_state":"released"},"tags":["support","attack","fire","duration"]}
```

### 11. Supercritical

- Match score: `80`
- `k`: Metadata/Items/Gems/SkillGemIncreasedCriticalDamageSupport
- `n`: Supercritical
- `cat`: pob_gems
- `src`: pob_data_poe2/Gems.json
- `tags`: {"support":true}

```json
{"k":"Metadata/Items/Gems/SkillGemIncreasedCriticalDamageSupport","n":"Supercritical","cat":"pob_gems","src":"pob_data_poe2/Gems.json","tags":{"support":true}}
```

### 12. SupportBlazingCriticalPlayer

- Match score: `80`
- `k`: SupportBlazingCriticalPlayer
- `n`: SupportBlazingCriticalPlayer
- `cat`: repoe_skills
- `src`: repoe_poe2/skills.json
- `support`: {"added_minion_types":null,"added_types":["Duration"],"allowed_types":["Hit"],"excluded_types":["UsedByProxy","Triggered","Persistent"],"letter":"","supports_gems_only":false}
- `is_support`: True

```json
{"k":"SupportBlazingCriticalPlayer","n":"SupportBlazingCriticalPlayer","cat":"repoe_skills","src":"repoe_poe2/skills.json","support":{"added_minion_types":null,"added_types":["Duration"],"allowed_types":["Hit"],"excluded_types":["UsedByProxy","Triggered","Persistent"],"letter":"","supports_gems_only":false},"is_support":true}
```

### 13. [{'flags': 0, 'keywordFlags': 0, 'name': 'Condition:CannotConsumeCharges', 'type': 'FLAG', 'value': True}]

- Match score: `70`
- `k`: cannot_consume_power_frenzy_endurance_charges
- `n`: [{'flags': 0, 'keywordFlags': 0, 'name': 'Condition:CannotConsumeCharges', 'type': 'FLAG', 'value': True}]
- `cat`: pob_skill_stat_map
- `src`: pob_data_poe2/SkillStatMap.json

```json
{"k":"cannot_consume_power_frenzy_endurance_charges","n":"[{'flags': 0, 'keywordFlags': 0, 'name': 'Condition:CannotConsumeCharges', 'type': 'FLAG', 'value': True}]","cat":"pob_skill_stat_map","src":"pob_data_poe2/SkillStatMap.json","v":[{"flags":0,"keywordFlags":0,"name":"Condition:CannotConsumeCharges","type":"FLAG","value":true}]}
```

### 14. [{'flags': 0, 'keywordFlags': 0, 'name': 'Damage', 'type': 'INC', '1': {'limit': 1, 'type': 'Multiplier', 'var': 'RemovableEnduranceCharge'}, '2': {'limit': 1, 'type': 'Multiplier', 'var': 'RemovableFrenzyCharge'}, '3': {'limit': 1, 'type': 'Multiplier', 'var': 'RemovablePowerCharge'}}]

- Match score: `70`
- `k`: discharge_damage_+%_if_3_charge_types_removed
- `n`: [{'flags': 0, 'keywordFlags': 0, 'name': 'Damage', 'type': 'INC', '1': {'limit': 1, 'type': 'Multiplier', 'var': 'RemovableEnduranceCharge'}, '2': {'limit': 1, 'type': 'Multiplier', 'var': 'RemovableFrenzyCharge'}, '3': {'limit': 1, 'type': 'Multiplier', 'var': 'RemovablePowerCharge'}}]
- `cat`: pob_skill_stat_map
- `src`: pob_data_poe2/SkillStatMap.json

```json
{"k":"discharge_damage_+%_if_3_charge_types_removed","n":"[{'flags': 0, 'keywordFlags': 0, 'name': 'Damage', 'type': 'INC', '1': {'limit': 1, 'type': 'Multiplier', 'var': 'RemovableEnduranceCharge'}, '2': {'limit': 1, 'type': 'Multiplier', 'var': 'RemovableFrenzyCharge'}, '3': {'limit': 1, 'type': 'Multiplier', 'var': 'RemovablePowerCharge'}}]","cat":"pob_skill_stat_map","src":"pob_data_poe2/SkillStatMap.json","v":[{"flags":0,"keywordFlags":0,"name":"Damage","type":"INC","1":{"limit":1,"type":"Multiplier","var":"RemovableEnduranceCharge"},"2":{"limit":1,"type":"Multiplier","var":"RemovableFrenzyCharge"},"3":{"limit":1,"type":"Multiplier","var":"RemovablePowerCharge"}}]}
```

### 15. [{'flags': 0, 'keywordFlags': 0, 'name': 'Damage', 'type': 'INC', '1': {'type': 'Multiplier', 'var': 'EnduranceCharge'}}]

- Match score: `70`
- `k`: damage_+%_per_endurance_charge
- `n`: [{'flags': 0, 'keywordFlags': 0, 'name': 'Damage', 'type': 'INC', '1': {'type': 'Multiplier', 'var': 'EnduranceCharge'}}]
- `cat`: pob_skill_stat_map
- `src`: pob_data_poe2/SkillStatMap.json

```json
{"k":"damage_+%_per_endurance_charge","n":"[{'flags': 0, 'keywordFlags': 0, 'name': 'Damage', 'type': 'INC', '1': {'type': 'Multiplier', 'var': 'EnduranceCharge'}}]","cat":"pob_skill_stat_map","src":"pob_data_poe2/SkillStatMap.json","v":[{"flags":0,"keywordFlags":0,"name":"Damage","type":"INC","1":{"type":"Multiplier","var":"EnduranceCharge"}}]}
```

### 16. [{'flags': 0, 'keywordFlags': 0, 'name': 'Damage', 'type': 'INC', '1': {'type': 'Multiplier', 'var': 'FrenzyCharge'}}]

- Match score: `70`
- `k`: damage_+%_per_frenzy_charge
- `n`: [{'flags': 0, 'keywordFlags': 0, 'name': 'Damage', 'type': 'INC', '1': {'type': 'Multiplier', 'var': 'FrenzyCharge'}}]
- `cat`: pob_skill_stat_map
- `src`: pob_data_poe2/SkillStatMap.json

```json
{"k":"damage_+%_per_frenzy_charge","n":"[{'flags': 0, 'keywordFlags': 0, 'name': 'Damage', 'type': 'INC', '1': {'type': 'Multiplier', 'var': 'FrenzyCharge'}}]","cat":"pob_skill_stat_map","src":"pob_data_poe2/SkillStatMap.json","v":[{"flags":0,"keywordFlags":0,"name":"Damage","type":"INC","1":{"type":"Multiplier","var":"FrenzyCharge"}}]}
```

### 17. [{'flags': 0, 'keywordFlags': 0, 'name': 'Damage', 'type': 'INC', '1': {'type': 'Multiplier', 'var': 'PowerCharge'}}]

- Match score: `70`
- `k`: damage_+%_per_power_charge
- `n`: [{'flags': 0, 'keywordFlags': 0, 'name': 'Damage', 'type': 'INC', '1': {'type': 'Multiplier', 'var': 'PowerCharge'}}]
- `cat`: pob_skill_stat_map
- `src`: pob_data_poe2/SkillStatMap.json

```json
{"k":"damage_+%_per_power_charge","n":"[{'flags': 0, 'keywordFlags': 0, 'name': 'Damage', 'type': 'INC', '1': {'type': 'Multiplier', 'var': 'PowerCharge'}}]","cat":"pob_skill_stat_map","src":"pob_data_poe2/SkillStatMap.json","v":[{"flags":0,"keywordFlags":0,"name":"Damage","type":"INC","1":{"type":"Multiplier","var":"PowerCharge"}}]}
```

### 18. [{'flags': 0, 'keywordFlags': 0, 'name': 'DotMultiplier', 'type': 'BASE', '1': {'type': 'Condition', 'var': 'CriticalStrike'}}]

- Match score: `70`
- `k`: critical_ailment_dot_multiplier_+
- `n`: [{'flags': 0, 'keywordFlags': 0, 'name': 'DotMultiplier', 'type': 'BASE', '1': {'type': 'Condition', 'var': 'CriticalStrike'}}]
- `cat`: pob_skill_stat_map
- `src`: pob_data_poe2/SkillStatMap.json

```json
{"k":"critical_ailment_dot_multiplier_+","n":"[{'flags': 0, 'keywordFlags': 0, 'name': 'DotMultiplier', 'type': 'BASE', '1': {'type': 'Condition', 'var': 'CriticalStrike'}}]","cat":"pob_skill_stat_map","src":"pob_data_poe2/SkillStatMap.json","v":[{"flags":0,"keywordFlags":0,"name":"DotMultiplier","type":"BASE","1":{"type":"Condition","var":"CriticalStrike"}}]}
```

### 19. [{'flags': 0, 'keywordFlags': 0, 'name': 'Duration', 'type': 'INC', '1': {'limit': 5, 'type': 'Multiplier', 'var': 'RemovableEnduranceCharge'}}]

- Match score: `70`
- `k`: buff_effect_duration_+%_per_removable_endurance_charge_limited_to_5
- `n`: [{'flags': 0, 'keywordFlags': 0, 'name': 'Duration', 'type': 'INC', '1': {'limit': 5, 'type': 'Multiplier', 'var': 'RemovableEnduranceCharge'}}]
- `cat`: pob_skill_stat_map
- `src`: pob_data_poe2/SkillStatMap.json

```json
{"k":"buff_effect_duration_+%_per_removable_endurance_charge_limited_to_5","n":"[{'flags': 0, 'keywordFlags': 0, 'name': 'Duration', 'type': 'INC', '1': {'limit': 5, 'type': 'Multiplier', 'var': 'RemovableEnduranceCharge'}}]","cat":"pob_skill_stat_map","src":"pob_data_poe2/SkillStatMap.json","v":[{"flags":0,"keywordFlags":0,"name":"Duration","type":"INC","1":{"limit":5,"type":"Multiplier","var":"RemovableEnduranceCharge"}}]}
```

### 20. [{'flags': 0, 'keywordFlags': 0, 'name': 'Duration', 'type': 'INC', '1': {'type': 'Multiplier', 'var': 'RemovableEnduranceCharge'}}]

- Match score: `70`
- `k`: buff_effect_duration_+%_per_removable_endurance_charge
- `n`: [{'flags': 0, 'keywordFlags': 0, 'name': 'Duration', 'type': 'INC', '1': {'type': 'Multiplier', 'var': 'RemovableEnduranceCharge'}}]
- `cat`: pob_skill_stat_map
- `src`: pob_data_poe2/SkillStatMap.json

```json
{"k":"buff_effect_duration_+%_per_removable_endurance_charge","n":"[{'flags': 0, 'keywordFlags': 0, 'name': 'Duration', 'type': 'INC', '1': {'type': 'Multiplier', 'var': 'RemovableEnduranceCharge'}}]","cat":"pob_skill_stat_map","src":"pob_data_poe2/SkillStatMap.json","v":[{"flags":0,"keywordFlags":0,"name":"Duration","type":"INC","1":{"type":"Multiplier","var":"RemovableEnduranceCharge"}}]}
```

### 21. [{'flags': 0, 'keywordFlags': 0, 'name': 'Duration', 'type': 'INC', '1': {'type': 'Multiplier', 'var': 'RemovableFrenzyCharge'}}]

- Match score: `70`
- `k`: skill_effect_duration_+%_per_removable_frenzy_charge
- `n`: [{'flags': 0, 'keywordFlags': 0, 'name': 'Duration', 'type': 'INC', '1': {'type': 'Multiplier', 'var': 'RemovableFrenzyCharge'}}]
- `cat`: pob_skill_stat_map
- `src`: pob_data_poe2/SkillStatMap.json

```json
{"k":"skill_effect_duration_+%_per_removable_frenzy_charge","n":"[{'flags': 0, 'keywordFlags': 0, 'name': 'Duration', 'type': 'INC', '1': {'type': 'Multiplier', 'var': 'RemovableFrenzyCharge'}}]","cat":"pob_skill_stat_map","src":"pob_data_poe2/SkillStatMap.json","v":[{"flags":0,"keywordFlags":0,"name":"Duration","type":"INC","1":{"type":"Multiplier","var":"RemovableFrenzyCharge"}}]}
```

### 22. [{'flags': 0, 'keywordFlags': 0, 'name': 'EnduranceChargesMax', 'type': 'OVERRIDE'}]

- Match score: `70`
- `k`: set_max_endurance_charges
- `n`: [{'flags': 0, 'keywordFlags': 0, 'name': 'EnduranceChargesMax', 'type': 'OVERRIDE'}]
- `cat`: pob_skill_stat_map
- `src`: pob_data_poe2/SkillStatMap.json

```json
{"k":"set_max_endurance_charges","n":"[{'flags': 0, 'keywordFlags': 0, 'name': 'EnduranceChargesMax', 'type': 'OVERRIDE'}]","cat":"pob_skill_stat_map","src":"pob_data_poe2/SkillStatMap.json","v":[{"flags":0,"keywordFlags":0,"name":"EnduranceChargesMax","type":"OVERRIDE"}]}
```

### 23. [{'flags': 0, 'keywordFlags': 0, 'name': 'FrenzyChargesMax', 'type': 'OVERRIDE'}]

- Match score: `70`
- `k`: set_max_frenzy_charges
- `n`: [{'flags': 0, 'keywordFlags': 0, 'name': 'FrenzyChargesMax', 'type': 'OVERRIDE'}]
- `cat`: pob_skill_stat_map
- `src`: pob_data_poe2/SkillStatMap.json

```json
{"k":"set_max_frenzy_charges","n":"[{'flags': 0, 'keywordFlags': 0, 'name': 'FrenzyChargesMax', 'type': 'OVERRIDE'}]","cat":"pob_skill_stat_map","src":"pob_data_poe2/SkillStatMap.json","v":[{"flags":0,"keywordFlags":0,"name":"FrenzyChargesMax","type":"OVERRIDE"}]}
```

### 24. [{'flags': 0, 'keywordFlags': 0, 'name': 'MineLayingSpeed', 'type': 'INC', '1': {'type': 'Multiplier', 'var': 'FrenzyCharge'}}]

- Match score: `70`
- `k`: mine_throwing_speed_+%_per_frenzy_charge
- `n`: [{'flags': 0, 'keywordFlags': 0, 'name': 'MineLayingSpeed', 'type': 'INC', '1': {'type': 'Multiplier', 'var': 'FrenzyCharge'}}]
- `cat`: pob_skill_stat_map
- `src`: pob_data_poe2/SkillStatMap.json

```json
{"k":"mine_throwing_speed_+%_per_frenzy_charge","n":"[{'flags': 0, 'keywordFlags': 0, 'name': 'MineLayingSpeed', 'type': 'INC', '1': {'type': 'Multiplier', 'var': 'FrenzyCharge'}}]","cat":"pob_skill_stat_map","src":"pob_data_poe2/SkillStatMap.json","v":[{"flags":0,"keywordFlags":0,"name":"MineLayingSpeed","type":"INC","1":{"type":"Multiplier","var":"FrenzyCharge"}}]}
```

### 25. [{'flags': 0, 'keywordFlags': 0, 'name': 'PhysicalDamage', 'type': 'INC', '1': {'type': 'Multiplier', 'var': 'FrenzyCharge'}}]

- Match score: `70`
- `k`: physical_damage_+%_per_frenzy_charge
- `n`: [{'flags': 0, 'keywordFlags': 0, 'name': 'PhysicalDamage', 'type': 'INC', '1': {'type': 'Multiplier', 'var': 'FrenzyCharge'}}]
- `cat`: pob_skill_stat_map
- `src`: pob_data_poe2/SkillStatMap.json

```json
{"k":"physical_damage_+%_per_frenzy_charge","n":"[{'flags': 0, 'keywordFlags': 0, 'name': 'PhysicalDamage', 'type': 'INC', '1': {'type': 'Multiplier', 'var': 'FrenzyCharge'}}]","cat":"pob_skill_stat_map","src":"pob_data_poe2/SkillStatMap.json","v":[{"flags":0,"keywordFlags":0,"name":"PhysicalDamage","type":"INC","1":{"type":"Multiplier","var":"FrenzyCharge"}}]}
```

### 26. [{'flags': 0, 'keywordFlags': 0, 'name': 'PowerChargesMax', 'type': 'OVERRIDE'}]

- Match score: `70`
- `k`: set_max_power_charges
- `n`: [{'flags': 0, 'keywordFlags': 0, 'name': 'PowerChargesMax', 'type': 'OVERRIDE'}]
- `cat`: pob_skill_stat_map
- `src`: pob_data_poe2/SkillStatMap.json

```json
{"k":"set_max_power_charges","n":"[{'flags': 0, 'keywordFlags': 0, 'name': 'PowerChargesMax', 'type': 'OVERRIDE'}]","cat":"pob_skill_stat_map","src":"pob_data_poe2/SkillStatMap.json","v":[{"flags":0,"keywordFlags":0,"name":"PowerChargesMax","type":"OVERRIDE"}]}
```

### 27. [{'flags': 0, 'keywordFlags': 0, 'name': 'ProjectileSpeedAppliesToProjectileDamage', 'type': 'FLAG', 'value': True}]

- Match score: `70`
- `k`: projectile_speed_additive_modifiers_also_apply_to_projectile_damage
- `n`: [{'flags': 0, 'keywordFlags': 0, 'name': 'ProjectileSpeedAppliesToProjectileDamage', 'type': 'FLAG', 'value': True}]
- `cat`: pob_skill_stat_map
- `src`: pob_data_poe2/SkillStatMap.json

```json
{"k":"projectile_speed_additive_modifiers_also_apply_to_projectile_damage","n":"[{'flags': 0, 'keywordFlags': 0, 'name': 'ProjectileSpeedAppliesToProjectileDamage', 'type': 'FLAG', 'value': True}]","cat":"pob_skill_stat_map","src":"pob_data_poe2/SkillStatMap.json","v":[{"flags":0,"keywordFlags":0,"name":"ProjectileSpeedAppliesToProjectileDamage","type":"FLAG","value":true}]}
```

### 28. [{'flags': 0, 'keywordFlags': 0, 'name': 'TrapThrowingSpeed', 'type': 'INC', '1': {'type': 'Multiplier', 'var': 'FrenzyCharge'}}]

- Match score: `70`
- `k`: trap_throwing_speed_+%_per_frenzy_charge
- `n`: [{'flags': 0, 'keywordFlags': 0, 'name': 'TrapThrowingSpeed', 'type': 'INC', '1': {'type': 'Multiplier', 'var': 'FrenzyCharge'}}]
- `cat`: pob_skill_stat_map
- `src`: pob_data_poe2/SkillStatMap.json

```json
{"k":"trap_throwing_speed_+%_per_frenzy_charge","n":"[{'flags': 0, 'keywordFlags': 0, 'name': 'TrapThrowingSpeed', 'type': 'INC', '1': {'type': 'Multiplier', 'var': 'FrenzyCharge'}}]","cat":"pob_skill_stat_map","src":"pob_data_poe2/SkillStatMap.json","v":[{"flags":0,"keywordFlags":0,"name":"TrapThrowingSpeed","type":"INC","1":{"type":"Multiplier","var":"FrenzyCharge"}}]}
```

### 29. [{'flags': 0, 'keywordFlags': 2097152, 'name': 'DotMultiplier', 'type': 'BASE', '1': {'type': 'Condition', 'var': 'CriticalStrike'}}]

- Match score: `70`
- `k`: critical_poison_dot_multiplier_+
- `n`: [{'flags': 0, 'keywordFlags': 2097152, 'name': 'DotMultiplier', 'type': 'BASE', '1': {'type': 'Condition', 'var': 'CriticalStrike'}}]
- `cat`: pob_skill_stat_map
- `src`: pob_data_poe2/SkillStatMap.json

```json
{"k":"critical_poison_dot_multiplier_+","n":"[{'flags': 0, 'keywordFlags': 2097152, 'name': 'DotMultiplier', 'type': 'BASE', '1': {'type': 'Condition', 'var': 'CriticalStrike'}}]","cat":"pob_skill_stat_map","src":"pob_data_poe2/SkillStatMap.json","v":[{"flags":0,"keywordFlags":2097152,"name":"DotMultiplier","type":"BASE","1":{"type":"Condition","var":"CriticalStrike"}}]}
```

### 30. [{'flags': 0, 'keywordFlags': 524288, 'name': 'Damage', 'type': 'INC', '1': {'type': 'Multiplier', 'var': 'FrenzyCharge'}}]

- Match score: `70`
- `k`: ailment_damage_+%_per_frenzy_charge
- `n`: [{'flags': 0, 'keywordFlags': 524288, 'name': 'Damage', 'type': 'INC', '1': {'type': 'Multiplier', 'var': 'FrenzyCharge'}}]
- `cat`: pob_skill_stat_map
- `src`: pob_data_poe2/SkillStatMap.json

```json
{"k":"ailment_damage_+%_per_frenzy_charge","n":"[{'flags': 0, 'keywordFlags': 524288, 'name': 'Damage', 'type': 'INC', '1': {'type': 'Multiplier', 'var': 'FrenzyCharge'}}]","cat":"pob_skill_stat_map","src":"pob_data_poe2/SkillStatMap.json","v":[{"flags":0,"keywordFlags":524288,"name":"Damage","type":"INC","1":{"type":"Multiplier","var":"FrenzyCharge"}}]}
```

### 31. [{'flags': 0, 'keywordFlags': 8192, 'name': 'ProjectileSpeed', 'type': 'INC', '1': {'type': 'Multiplier', 'var': 'FrenzyCharge'}}]

- Match score: `70`
- `k`: mine_projectile_speed_+%_per_frenzy_charge
- `n`: [{'flags': 0, 'keywordFlags': 8192, 'name': 'ProjectileSpeed', 'type': 'INC', '1': {'type': 'Multiplier', 'var': 'FrenzyCharge'}}]
- `cat`: pob_skill_stat_map
- `src`: pob_data_poe2/SkillStatMap.json

```json
{"k":"mine_projectile_speed_+%_per_frenzy_charge","n":"[{'flags': 0, 'keywordFlags': 8192, 'name': 'ProjectileSpeed', 'type': 'INC', '1': {'type': 'Multiplier', 'var': 'FrenzyCharge'}}]","cat":"pob_skill_stat_map","src":"pob_data_poe2/SkillStatMap.json","v":[{"flags":0,"keywordFlags":8192,"name":"ProjectileSpeed","type":"INC","1":{"type":"Multiplier","var":"FrenzyCharge"}}]}
```

### 32. [{'flags': 1, 'keywordFlags': 0, 'name': 'Damage', 'type': 'MORE', '1': {'type': 'Multiplier', 'var': 'EnduranceCharge'}}]

- Match score: `70`
- `k`: active_skill_attack_damage_+%_final_per_endurance_charge
- `n`: [{'flags': 1, 'keywordFlags': 0, 'name': 'Damage', 'type': 'MORE', '1': {'type': 'Multiplier', 'var': 'EnduranceCharge'}}]
- `cat`: pob_skill_stat_map
- `src`: pob_data_poe2/SkillStatMap.json

```json
{"k":"active_skill_attack_damage_+%_final_per_endurance_charge","n":"[{'flags': 1, 'keywordFlags': 0, 'name': 'Damage', 'type': 'MORE', '1': {'type': 'Multiplier', 'var': 'EnduranceCharge'}}]","cat":"pob_skill_stat_map","src":"pob_data_poe2/SkillStatMap.json","v":[{"flags":1,"keywordFlags":0,"name":"Damage","type":"MORE","1":{"type":"Multiplier","var":"EnduranceCharge"}}]}
```

### 33. [{'flags': 1, 'keywordFlags': 0, 'name': 'Speed', 'type': 'INC', '1': {'type': 'Multiplier', 'var': 'FrenzyCharge'}}]

- Match score: `70`
- `k`: base_attack_speed_+%_per_frenzy_charge
- `n`: [{'flags': 1, 'keywordFlags': 0, 'name': 'Speed', 'type': 'INC', '1': {'type': 'Multiplier', 'var': 'FrenzyCharge'}}]
- `cat`: pob_skill_stat_map
- `src`: pob_data_poe2/SkillStatMap.json

```json
{"k":"base_attack_speed_+%_per_frenzy_charge","n":"[{'flags': 1, 'keywordFlags': 0, 'name': 'Speed', 'type': 'INC', '1': {'type': 'Multiplier', 'var': 'FrenzyCharge'}}]","cat":"pob_skill_stat_map","src":"pob_data_poe2/SkillStatMap.json","v":[{"flags":1,"keywordFlags":0,"name":"Speed","type":"INC","1":{"type":"Multiplier","var":"FrenzyCharge"}}]}
```

### 34. [{'flags': 2, 'keywordFlags': 0, 'name': 'AreaOfEffect', 'type': 'MORE', '1': {'type': 'Multiplier', 'var': 'RemovableTotalCharges'}}]

- Match score: `70`
- `k`: area_of_effect_+%_final_per_removable_power_frenzy_or_endurance_charge
- `n`: [{'flags': 2, 'keywordFlags': 0, 'name': 'AreaOfEffect', 'type': 'MORE', '1': {'type': 'Multiplier', 'var': 'RemovableTotalCharges'}}]
- `cat`: pob_skill_stat_map
- `src`: pob_data_poe2/SkillStatMap.json

```json
{"k":"area_of_effect_+%_final_per_removable_power_frenzy_or_endurance_charge","n":"[{'flags': 2, 'keywordFlags': 0, 'name': 'AreaOfEffect', 'type': 'MORE', '1': {'type': 'Multiplier', 'var': 'RemovableTotalCharges'}}]","cat":"pob_skill_stat_map","src":"pob_data_poe2/SkillStatMap.json","v":[{"flags":2,"keywordFlags":0,"name":"AreaOfEffect","type":"MORE","1":{"type":"Multiplier","var":"RemovableTotalCharges"}}]}
```

### 35. [{'flags': 2, 'keywordFlags': 0, 'name': 'ImpaleChance', 'type': 'BASE', '1': {'type': 'Condition', 'var': 'CriticalStrike'}}]

- Match score: `70`
- `k`: spell_impale_on_crit_%_chance
- `n`: [{'flags': 2, 'keywordFlags': 0, 'name': 'ImpaleChance', 'type': 'BASE', '1': {'type': 'Condition', 'var': 'CriticalStrike'}}]
- `cat`: pob_skill_stat_map
- `src`: pob_data_poe2/SkillStatMap.json

```json
{"k":"spell_impale_on_crit_%_chance","n":"[{'flags': 2, 'keywordFlags': 0, 'name': 'ImpaleChance', 'type': 'BASE', '1': {'type': 'Condition', 'var': 'CriticalStrike'}}]","cat":"pob_skill_stat_map","src":"pob_data_poe2/SkillStatMap.json","v":[{"flags":2,"keywordFlags":0,"name":"ImpaleChance","type":"BASE","1":{"type":"Condition","var":"CriticalStrike"}}]}
```

### 36. additional_base_critical_strike_chance

- Match score: `70`
- `k`: additional_base_critical_strike_chance
- `n`: additional_base_critical_strike_chance
- `cat`: pob_skill_stat_map
- `src`: pob_data_poe2/SkillStatMap.json

```json
{"k":"additional_base_critical_strike_chance","n":"additional_base_critical_strike_chance","cat":"pob_skill_stat_map","src":"pob_data_poe2/SkillStatMap.json"}
```

### 37. additional_critical_strike_chance_per_10_shield_maximum_energy_shield_permyriad

- Match score: `70`
- `k`: additional_critical_strike_chance_per_10_shield_maximum_energy_shield_permyriad
- `n`: additional_critical_strike_chance_per_10_shield_maximum_energy_shield_permyriad
- `cat`: pob_skill_stat_map
- `src`: pob_data_poe2/SkillStatMap.json

```json
{"k":"additional_critical_strike_chance_per_10_shield_maximum_energy_shield_permyriad","n":"additional_critical_strike_chance_per_10_shield_maximum_energy_shield_permyriad","cat":"pob_skill_stat_map","src":"pob_data_poe2/SkillStatMap.json"}
```

### 38. additional_critical_strike_chance_permyriad_while_affected_by_elusive

- Match score: `70`
- `k`: additional_critical_strike_chance_permyriad_while_affected_by_elusive
- `n`: additional_critical_strike_chance_permyriad_while_affected_by_elusive
- `cat`: pob_skill_stat_map
- `src`: pob_data_poe2/SkillStatMap.json

```json
{"k":"additional_critical_strike_chance_permyriad_while_affected_by_elusive","n":"additional_critical_strike_chance_permyriad_while_affected_by_elusive","cat":"pob_skill_stat_map","src":"pob_data_poe2/SkillStatMap.json"}
```

### 39. Avowed Inexorable Critical

- Match score: `70`
- `k`: Metadata/Items/Gems/SkillGemInevitableCriticalsSupportTwo
- `n`: Avowed Inexorable Critical
- `cat`: pob_gems
- `src`: pob_data_poe2/Gems.json
- `tags`: {"support":true}

```json
{"k":"Metadata/Items/Gems/SkillGemInevitableCriticalsSupportTwo","n":"Avowed Inexorable Critical","cat":"pob_gems","src":"pob_data_poe2/Gems.json","tags":{"support":true}}
```

### 40. base_self_critical_strike_multiplier_-%

- Match score: `70`
- `k`: base_self_critical_strike_multiplier_-%
- `n`: base_self_critical_strike_multiplier_-%
- `cat`: pob_skill_stat_map
- `src`: pob_data_poe2/SkillStatMap.json

```json
{"k":"base_self_critical_strike_multiplier_-%","n":"base_self_critical_strike_multiplier_-%","cat":"pob_skill_stat_map","src":"pob_data_poe2/SkillStatMap.json"}
```

### 41. CannotConsumeCharges

- Match score: `70`
- `k`: 212
- `n`: CannotConsumeCharges
- `cat`: repoe_active_skill_types
- `src`: repoe_poe2/active_skill_types.json

```json
{"k":"212","n":"CannotConsumeCharges","cat":"repoe_active_skill_types","src":"repoe_poe2/active_skill_types.json","v":"CannotConsumeCharges"}
```

### 42. Cast on Critical

- Match score: `70`
- `k`: Metadata/Items/Gems/SkillGemCastOnCriticalStrike
- `n`: Cast on Critical
- `cat`: pob_gems
- `src`: pob_data_poe2/Gems.json
- `tags`: {"buff":true,"grants_active_skill":true,"intelligence":true,"meta":true,"persistent":true,"trigger":true}

```json
{"k":"Metadata/Items/Gems/SkillGemCastOnCriticalStrike","n":"Cast on Critical","cat":"pob_gems","src":"pob_data_poe2/Gems.json","tags":{"buff":true,"grants_active_skill":true,"intelligence":true,"meta":true,"persistent":true,"trigger":true}}
```

### 43. CGEFallenGodBossChaosChargeFire

- Match score: `70`
- `k`: CGEFallenGodBossChaosChargeFire
- `n`: CGEFallenGodBossChaosChargeFire
- `cat`: repoe_skills
- `src`: repoe_poe2/skills.json
- `is_support`: False

```json
{"k":"CGEFallenGodBossChaosChargeFire","n":"CGEFallenGodBossChaosChargeFire","cat":"repoe_skills","src":"repoe_poe2/skills.json","is_support":false}
```

### 44. CGEFallenGodBossChaosChargeFireSanctified

- Match score: `70`
- `k`: CGEFallenGodBossChaosChargeFireSanctified
- `n`: CGEFallenGodBossChaosChargeFireSanctified
- `cat`: repoe_skills
- `src`: repoe_poe2/skills.json
- `is_support`: False

```json
{"k":"CGEFallenGodBossChaosChargeFireSanctified","n":"CGEFallenGodBossChaosChargeFireSanctified","cat":"repoe_skills","src":"repoe_poe2/skills.json","is_support":false}
```

### 45. CGEHarborBossChargeBurningGround

- Match score: `70`
- `k`: CGEHarborBossChargeBurningGround
- `n`: CGEHarborBossChargeBurningGround
- `cat`: repoe_skills
- `src`: repoe_poe2/skills.json
- `is_support`: False

```json
{"k":"CGEHarborBossChargeBurningGround","n":"CGEHarborBossChargeBurningGround","cat":"repoe_skills","src":"repoe_poe2/skills.json","is_support":false}
```

### 46. Charge Profusion I

- Match score: `70`
- `k`: Metadata/Items/Gems/SkillGemChargeProfusionSupport
- `n`: Charge Profusion I
- `cat`: pob_gems
- `src`: pob_data_poe2/Gems.json
- `tags`: {"support":true}

```json
{"k":"Metadata/Items/Gems/SkillGemChargeProfusionSupport","n":"Charge Profusion I","cat":"pob_gems","src":"pob_data_poe2/Gems.json","tags":{"support":true}}
```

### 47. Charge Profusion II

- Match score: `70`
- `k`: Metadata/Items/Gems/SkillGemChargeProfusionSupportTwo
- `n`: Charge Profusion II
- `cat`: pob_gems
- `src`: pob_data_poe2/Gems.json
- `tags`: {"support":true}

```json
{"k":"Metadata/Items/Gems/SkillGemChargeProfusionSupportTwo","n":"Charge Profusion II","cat":"pob_gems","src":"pob_data_poe2/Gems.json","tags":{"support":true}}
```

### 48. ConsumesCharges

- Match score: `70`
- `k`: 124
- `n`: ConsumesCharges
- `cat`: repoe_active_skill_types
- `src`: repoe_poe2/active_skill_types.json

```json
{"k":"124","n":"ConsumesCharges","cat":"repoe_active_skill_types","src":"repoe_poe2/active_skill_types.json","v":"ConsumesCharges"}
```

### 49. EASKulemakBossHeadCharge

- Match score: `70`
- `k`: EASKulemakBossHeadCharge
- `n`: EASKulemakBossHeadCharge
- `cat`: repoe_skills
- `src`: repoe_poe2/skills.json
- `is_support`: False

```json
{"k":"EASKulemakBossHeadCharge","n":"EASKulemakBossHeadCharge","cat":"repoe_skills","src":"repoe_poe2/skills.json","is_support":false}
```

### 50. GAArenaBeastBossFissureDamage

- Match score: `70`
- `k`: GAArenaBeastBossFissureDamage
- `n`: GAArenaBeastBossFissureDamage
- `cat`: repoe_skills
- `src`: repoe_poe2/skills.json
- `is_support`: False

```json
{"k":"GAArenaBeastBossFissureDamage","n":"GAArenaBeastBossFissureDamage","cat":"repoe_skills","src":"repoe_poe2/skills.json","is_support":false}
```

### 51. GAChaosGodOwlBossBatDamage

- Match score: `70`
- `k`: GAChaosGodOwlBossBatDamage
- `n`: GAChaosGodOwlBossBatDamage
- `cat`: repoe_skills
- `src`: repoe_poe2/skills.json
- `is_support`: False

```json
{"k":"GAChaosGodOwlBossBatDamage","n":"GAChaosGodOwlBossBatDamage","cat":"repoe_skills","src":"repoe_poe2/skills.json","is_support":false}
```

### 52. GAConqCountessDreamBossSwordSpinnerDamage

- Match score: `70`
- `k`: GAConqCountessDreamBossSwordSpinnerDamage
- `n`: GAConqCountessDreamBossSwordSpinnerDamage
- `cat`: repoe_skills
- `src`: repoe_poe2/skills.json
- `is_support`: False

```json
{"k":"GAConqCountessDreamBossSwordSpinnerDamage","n":"GAConqCountessDreamBossSwordSpinnerDamage","cat":"repoe_skills","src":"repoe_poe2/skills.json","is_support":false}
```

### 53. GACountessDreamBossSwordSpinnerDamage

- Match score: `70`
- `k`: GACountessDreamBossSwordSpinnerDamage
- `n`: GACountessDreamBossSwordSpinnerDamage
- `cat`: repoe_skills
- `src`: repoe_poe2/skills.json
- `is_support`: False

```json
{"k":"GACountessDreamBossSwordSpinnerDamage","n":"GACountessDreamBossSwordSpinnerDamage","cat":"repoe_skills","src":"repoe_poe2/skills.json","is_support":false}
```

### 54. GAFountainStatueBossBackStatueSpearChargedExplosion

- Match score: `70`
- `k`: GAFountainStatueBossBackStatueSpearChargedExplosion
- `n`: GAFountainStatueBossBackStatueSpearChargedExplosion
- `cat`: repoe_skills
- `src`: repoe_poe2/skills.json
- `is_support`: False

```json
{"k":"GAFountainStatueBossBackStatueSpearChargedExplosion","n":"GAFountainStatueBossBackStatueSpearChargedExplosion","cat":"repoe_skills","src":"repoe_poe2/skills.json","is_support":false}
```

### 55. GAHarborBossChargeBash

- Match score: `70`
- `k`: GAHarborBossChargeBash
- `n`: GAHarborBossChargeBash
- `cat`: repoe_skills
- `src`: repoe_poe2/skills.json
- `is_support`: False

```json
{"k":"GAHarborBossChargeBash","n":"GAHarborBossChargeBash","cat":"repoe_skills","src":"repoe_poe2/skills.json","is_support":false}
```

### 56. GAHellscapeDemonBossLeapSlamDamage

- Match score: `70`
- `k`: GAHellscapeDemonBossLeapSlamDamage
- `n`: GAHellscapeDemonBossLeapSlamDamage
- `cat`: repoe_skills
- `src`: repoe_poe2/skills.json
- `is_support`: False

```json
{"k":"GAHellscapeDemonBossLeapSlamDamage","n":"GAHellscapeDemonBossLeapSlamDamage","cat":"repoe_skills","src":"repoe_poe2/skills.json","is_support":false}
```

### 57. GAMastodonChargeShape

- Match score: `70`
- `k`: GAMastodonChargeShape
- `n`: GAMastodonChargeShape
- `cat`: repoe_skills
- `src`: repoe_poe2/skills.json
- `is_support`: False

```json
{"k":"GAMastodonChargeShape","n":"GAMastodonChargeShape","cat":"repoe_skills","src":"repoe_poe2/skills.json","is_support":false}
```

### 58. GAOgTheManglerChargeSlam

- Match score: `70`
- `k`: GAOgTheManglerChargeSlam
- `n`: GAOgTheManglerChargeSlam
- `cat`: repoe_skills
- `src`: repoe_poe2/skills.json
- `is_support`: False

```json
{"k":"GAOgTheManglerChargeSlam","n":"GAOgTheManglerChargeSlam","cat":"repoe_skills","src":"repoe_poe2/skills.json","is_support":false}
```

### 59. GAPrimordialExpeditionBossChargedSlam

- Match score: `70`
- `k`: GAPrimordialExpeditionBossChargedSlam
- `n`: GAPrimordialExpeditionBossChargedSlam
- `cat`: repoe_skills
- `src`: repoe_poe2/skills.json
- `is_support`: False

```json
{"k":"GAPrimordialExpeditionBossChargedSlam","n":"GAPrimordialExpeditionBossChargedSlam","cat":"repoe_skills","src":"repoe_poe2/skills.json","is_support":false}
```

### 60. GARathbreakerChargeSlash

- Match score: `70`
- `k`: GARathbreakerChargeSlash
- `n`: GARathbreakerChargeSlash
- `cat`: repoe_skills
- `src`: repoe_poe2/skills.json
- `is_support`: False

```json
{"k":"GARathbreakerChargeSlash","n":"GARathbreakerChargeSlash","cat":"repoe_skills","src":"repoe_poe2/skills.json","is_support":false}
```

### 61. GASerpentCasterBossTailSwipeDamage

- Match score: `70`
- `k`: GASerpentCasterBossTailSwipeDamage
- `n`: GASerpentCasterBossTailSwipeDamage
- `cat`: repoe_skills
- `src`: repoe_poe2/skills.json
- `is_support`: False

```json
{"k":"GASerpentCasterBossTailSwipeDamage","n":"GASerpentCasterBossTailSwipeDamage","cat":"repoe_skills","src":"repoe_poe2/skills.json","is_support":false}
```

### 62. GASharkBossDiveLongRangeCharge

- Match score: `70`
- `k`: GASharkBossDiveLongRangeCharge
- `n`: GASharkBossDiveLongRangeCharge
- `cat`: repoe_skills
- `src`: repoe_poe2/skills.json
- `is_support`: False

```json
{"k":"GASharkBossDiveLongRangeCharge","n":"GASharkBossDiveLongRangeCharge","cat":"repoe_skills","src":"repoe_poe2/skills.json","is_support":false}
```

### 63. GASharkBossDiveMediumRangeCharge

- Match score: `70`
- `k`: GASharkBossDiveMediumRangeCharge
- `n`: GASharkBossDiveMediumRangeCharge
- `cat`: repoe_skills
- `src`: repoe_poe2/skills.json
- `is_support`: False

```json
{"k":"GASharkBossDiveMediumRangeCharge","n":"GASharkBossDiveMediumRangeCharge","cat":"repoe_skills","src":"repoe_poe2/skills.json","is_support":false}
```

### 64. GASkeletonSnakeBossHeadSlamBodyDamage

- Match score: `70`
- `k`: GASkeletonSnakeBossHeadSlamBodyDamage
- `n`: GASkeletonSnakeBossHeadSlamBodyDamage
- `cat`: repoe_skills
- `src`: repoe_poe2/skills.json
- `is_support`: False

```json
{"k":"GASkeletonSnakeBossHeadSlamBodyDamage","n":"GASkeletonSnakeBossHeadSlamBodyDamage","cat":"repoe_skills","src":"repoe_poe2/skills.json","is_support":false}
```

### 65. GATitanBossFissureDamage

- Match score: `70`
- `k`: GATitanBossFissureDamage
- `n`: GATitanBossFissureDamage
- `cat`: repoe_skills
- `src`: repoe_poe2/skills.json
- `is_support`: False

```json
{"k":"GATitanBossFissureDamage","n":"GATitanBossFissureDamage","cat":"repoe_skills","src":"repoe_poe2/skills.json","is_support":false}
```

### 66. GAVaalColossusBossChargedSlam

- Match score: `70`
- `k`: GAVaalColossusBossChargedSlam
- `n`: GAVaalColossusBossChargedSlam
- `cat`: repoe_skills
- `src`: repoe_poe2/skills.json
- `is_support`: False

```json
{"k":"GAVaalColossusBossChargedSlam","n":"GAVaalColossusBossChargedSlam","cat":"repoe_skills","src":"repoe_poe2/skills.json","is_support":false}
```

### 67. GAVolcanicMinibossFissureDamage

- Match score: `70`
- `k`: GAVolcanicMinibossFissureDamage
- `n`: GAVolcanicMinibossFissureDamage
- `cat`: repoe_skills
- `src`: repoe_poe2/skills.json
- `is_support`: False

```json
{"k":"GAVolcanicMinibossFissureDamage","n":"GAVolcanicMinibossFissureDamage","cat":"repoe_skills","src":"repoe_poe2/skills.json","is_support":false}
```

### 68. GeneratesCharges

- Match score: `70`
- `k`: 139
- `n`: GeneratesCharges
- `cat`: repoe_active_skill_types
- `src`: repoe_poe2/active_skill_types.json

```json
{"k":"139","n":"GeneratesCharges","cat":"repoe_active_skill_types","src":"repoe_poe2/active_skill_types.json","v":"GeneratesCharges"}
```

### 69. GSCyclopsSpiderBossComboBeamDamage

- Match score: `70`
- `k`: GSCyclopsSpiderBossComboBeamDamage
- `n`: GSCyclopsSpiderBossComboBeamDamage
- `cat`: repoe_skills
- `src`: repoe_poe2/skills.json
- `is_support`: False

```json
{"k":"GSCyclopsSpiderBossComboBeamDamage","n":"GSCyclopsSpiderBossComboBeamDamage","cat":"repoe_skills","src":"repoe_poe2/skills.json","is_support":false}
```

### 70. GSCyclopsSpiderBossWebRockFlyingDamage

- Match score: `70`
- `k`: GSCyclopsSpiderBossWebRockFlyingDamage
- `n`: GSCyclopsSpiderBossWebRockFlyingDamage
- `cat`: repoe_skills
- `src`: repoe_poe2/skills.json
- `is_support`: False

```json
{"k":"GSCyclopsSpiderBossWebRockFlyingDamage","n":"GSCyclopsSpiderBossWebRockFlyingDamage","cat":"repoe_skills","src":"repoe_poe2/skills.json","is_support":false}
```

### 71. GSDemonClawBossBulletHellDamageHigh

- Match score: `70`
- `k`: GSDemonClawBossBulletHellDamageHigh
- `n`: GSDemonClawBossBulletHellDamageHigh
- `cat`: repoe_skills
- `src`: repoe_poe2/skills.json
- `is_support`: False

```json
{"k":"GSDemonClawBossBulletHellDamageHigh","n":"GSDemonClawBossBulletHellDamageHigh","cat":"repoe_skills","src":"repoe_poe2/skills.json","is_support":false}
```

### 72. GSDemonClawBossBulletHellDamageLow

- Match score: `70`
- `k`: GSDemonClawBossBulletHellDamageLow
- `n`: GSDemonClawBossBulletHellDamageLow
- `cat`: repoe_skills
- `src`: repoe_poe2/skills.json
- `is_support`: False

```json
{"k":"GSDemonClawBossBulletHellDamageLow","n":"GSDemonClawBossBulletHellDamageLow","cat":"repoe_skills","src":"repoe_poe2/skills.json","is_support":false}
```

### 73. GSDwarvenPipeBossSpotLightSkillDamage

- Match score: `70`
- `k`: GSDwarvenPipeBossSpotLightSkillDamage
- `n`: GSDwarvenPipeBossSpotLightSkillDamage
- `cat`: repoe_skills
- `src`: repoe_poe2/skills.json
- `is_support`: False

```json
{"k":"GSDwarvenPipeBossSpotLightSkillDamage","n":"GSDwarvenPipeBossSpotLightSkillDamage","cat":"repoe_skills","src":"repoe_poe2/skills.json","is_support":false}
```

### 74. GSFallenGodBossFireBeamDamage

- Match score: `70`
- `k`: GSFallenGodBossFireBeamDamage
- `n`: GSFallenGodBossFireBeamDamage
- `cat`: repoe_skills
- `src`: repoe_poe2/skills.json
- `is_support`: False

```json
{"k":"GSFallenGodBossFireBeamDamage","n":"GSFallenGodBossFireBeamDamage","cat":"repoe_skills","src":"repoe_poe2/skills.json","is_support":false}
```

### 75. GSIceOwlBossIceSpikeDamage

- Match score: `70`
- `k`: GSIceOwlBossIceSpikeDamage
- `n`: GSIceOwlBossIceSpikeDamage
- `cat`: repoe_skills
- `src`: repoe_poe2/skills.json
- `is_support`: False

```json
{"k":"GSIceOwlBossIceSpikeDamage","n":"GSIceOwlBossIceSpikeDamage","cat":"repoe_skills","src":"repoe_poe2/skills.json","is_support":false}
```

### 76. GSKaruiCaptainBoss2LaserDamage

- Match score: `70`
- `k`: GSKaruiCaptainBoss2LaserDamage
- `n`: GSKaruiCaptainBoss2LaserDamage
- `cat`: repoe_skills
- `src`: repoe_poe2/skills.json
- `is_support`: False

```json
{"k":"GSKaruiCaptainBoss2LaserDamage","n":"GSKaruiCaptainBoss2LaserDamage","cat":"repoe_skills","src":"repoe_poe2/skills.json","is_support":false}
```

### 77. GSOverlordBossRaiseAndRazeExplosionDamage

- Match score: `70`
- `k`: GSOverlordBossRaiseAndRazeExplosionDamage
- `n`: GSOverlordBossRaiseAndRazeExplosionDamage
- `cat`: repoe_skills
- `src`: repoe_poe2/skills.json
- `is_support`: False

```json
{"k":"GSOverlordBossRaiseAndRazeExplosionDamage","n":"GSOverlordBossRaiseAndRazeExplosionDamage","cat":"repoe_skills","src":"repoe_poe2/skills.json","is_support":false}
```

### 78. GSOverlordBossRaiseAndRazeRockUpwardDamage

- Match score: `70`
- `k`: GSOverlordBossRaiseAndRazeRockUpwardDamage
- `n`: GSOverlordBossRaiseAndRazeRockUpwardDamage
- `cat`: repoe_skills
- `src`: repoe_poe2/skills.json
- `is_support`: False

```json
{"k":"GSOverlordBossRaiseAndRazeRockUpwardDamage","n":"GSOverlordBossRaiseAndRazeRockUpwardDamage","cat":"repoe_skills","src":"repoe_poe2/skills.json","is_support":false}
```

### 79. GSShipwreckBossWaveDamage

- Match score: `70`
- `k`: GSShipwreckBossWaveDamage
- `n`: GSShipwreckBossWaveDamage
- `cat`: repoe_skills
- `src`: repoe_poe2/skills.json
- `is_support`: False

```json
{"k":"GSShipwreckBossWaveDamage","n":"GSShipwreckBossWaveDamage","cat":"repoe_skills","src":"repoe_poe2/skills.json","is_support":false}
```

### 80. GSUtulaTribeConquerorsBossFissureDamage

- Match score: `70`
- `k`: GSUtulaTribeConquerorsBossFissureDamage
- `n`: GSUtulaTribeConquerorsBossFissureDamage
- `cat`: repoe_skills
- `src`: repoe_poe2/skills.json
- `is_support`: False

```json
{"k":"GSUtulaTribeConquerorsBossFissureDamage","n":"GSUtulaTribeConquerorsBossFissureDamage","cat":"repoe_skills","src":"repoe_poe2/skills.json","is_support":false}
```

### 81. GTLieutenantBruteChargeSlam

- Match score: `70`
- `k`: GTLieutenantBruteChargeSlam
- `n`: GTLieutenantBruteChargeSlam
- `cat`: repoe_skills
- `src`: repoe_poe2/skills.json
- `is_support`: False

```json
{"k":"GTLieutenantBruteChargeSlam","n":"GTLieutenantBruteChargeSlam","cat":"repoe_skills","src":"repoe_poe2/skills.json","is_support":false}
```

### 82. Heightened Charges

- Match score: `70`
- `k`: Metadata/Items/Gems/SkillGemHeightenedChargesSupport
- `n`: Heightened Charges
- `cat`: pob_gems
- `src`: pob_data_poe2/Gems.json
- `tags`: {"support":true}

```json
{"k":"Metadata/Items/Gems/SkillGemHeightenedChargesSupport","n":"Heightened Charges","cat":"pob_gems","src":"pob_data_poe2/Gems.json","tags":{"support":true}}
```

### 83. HeistMilitaryMinibossShieldCharge

- Match score: `70`
- `k`: HeistMilitaryMinibossShieldCharge
- `n`: HeistMilitaryMinibossShieldCharge
- `cat`: repoe_skills
- `src`: repoe_poe2/skills.json
- `is_support`: False

```json
{"k":"HeistMilitaryMinibossShieldCharge","n":"HeistMilitaryMinibossShieldCharge","cat":"repoe_skills","src":"repoe_poe2/skills.json","is_support":false}
```

### 84. HellscapeDemonBossMeleeAtAnimationSpeedFireKnockback

- Match score: `70`
- `k`: HellscapeDemonBossMeleeAtAnimationSpeedFireKnockback
- `n`: HellscapeDemonBossMeleeAtAnimationSpeedFireKnockback
- `cat`: repoe_skills
- `src`: repoe_poe2/skills.json
- `is_support`: False

```json
{"k":"HellscapeDemonBossMeleeAtAnimationSpeedFireKnockback","n":"HellscapeDemonBossMeleeAtAnimationSpeedFireKnockback","cat":"repoe_skills","src":"repoe_poe2/skills.json","is_support":false}
```

### 85. Inexorable Critical

- Match score: `70`
- `k`: Metadata/Items/Gems/SkillGemInevitableCriticalsSupport
- `n`: Inexorable Critical
- `cat`: pob_gems
- `src`: pob_data_poe2/Gems.json
- `tags`: {"support":true}

```json
{"k":"Metadata/Items/Gems/SkillGemInevitableCriticalsSupport","n":"Inexorable Critical","cat":"pob_gems","src":"pob_data_poe2/Gems.json","tags":{"support":true}}
```

### 86. MASBaronBossBackwardsChargeCleave

- Match score: `70`
- `k`: MASBaronBossBackwardsChargeCleave
- `n`: MASBaronBossBackwardsChargeCleave
- `cat`: repoe_skills
- `src`: repoe_poe2/skills.json
- `is_support`: False

```json
{"k":"MASBaronBossBackwardsChargeCleave","n":"MASBaronBossBackwardsChargeCleave","cat":"repoe_skills","src":"repoe_poe2/skills.json","is_support":false}
```

### 87. MASBaronBossFrontalChargeCleave

- Match score: `70`
- `k`: MASBaronBossFrontalChargeCleave
- `n`: MASBaronBossFrontalChargeCleave
- `cat`: repoe_skills
- `src`: repoe_poe2/skills.json
- `is_support`: False

```json
{"k":"MASBaronBossFrontalChargeCleave","n":"MASBaronBossFrontalChargeCleave","cat":"repoe_skills","src":"repoe_poe2/skills.json","is_support":false}
```

### 88. MDJetpackMiniBossChargedCannon

- Match score: `70`
- `k`: MDJetpackMiniBossChargedCannon
- `n`: MDJetpackMiniBossChargedCannon
- `cat`: repoe_skills
- `src`: repoe_poe2/skills.json
- `is_support`: False

```json
{"k":"MDJetpackMiniBossChargedCannon","n":"MDJetpackMiniBossChargedCannon","cat":"repoe_skills","src":"repoe_poe2/skills.json","is_support":false}
```

### 89. MDJetpackMiniBossChargedCannonTriggered

- Match score: `70`
- `k`: MDJetpackMiniBossChargedCannonTriggered
- `n`: MDJetpackMiniBossChargedCannonTriggered
- `cat`: repoe_skills
- `src`: repoe_poe2/skills.json
- `is_support`: False

```json
{"k":"MDJetpackMiniBossChargedCannonTriggered","n":"MDJetpackMiniBossChargedCannonTriggered","cat":"repoe_skills","src":"repoe_poe2/skills.json","is_support":false}
```

### 90. MDJetpackMiniBossFloatingChargedCannon

- Match score: `70`
- `k`: MDJetpackMiniBossFloatingChargedCannon
- `n`: MDJetpackMiniBossFloatingChargedCannon
- `cat`: repoe_skills
- `src`: repoe_poe2/skills.json
- `is_support`: False

```json
{"k":"MDJetpackMiniBossFloatingChargedCannon","n":"MDJetpackMiniBossFloatingChargedCannon","cat":"repoe_skills","src":"repoe_poe2/skills.json","is_support":false}
```

### 91. MDJetpackMiniBossFloatingChargedCannonTriggered

- Match score: `70`
- `k`: MDJetpackMiniBossFloatingChargedCannonTriggered
- `n`: MDJetpackMiniBossFloatingChargedCannonTriggered
- `cat`: repoe_skills
- `src`: repoe_poe2/skills.json
- `is_support`: False

```json
{"k":"MDJetpackMiniBossFloatingChargedCannonTriggered","n":"MDJetpackMiniBossFloatingChargedCannonTriggered","cat":"repoe_skills","src":"repoe_poe2/skills.json","is_support":false}
```

### 92. MeleeAtAnimationSpeedBoss

- Match score: `70`
- `k`: MeleeAtAnimationSpeedBoss
- `n`: MeleeAtAnimationSpeedBoss
- `cat`: repoe_skills
- `src`: repoe_poe2/skills.json
- `is_support`: False

```json
{"k":"MeleeAtAnimationSpeedBoss","n":"MeleeAtAnimationSpeedBoss","cat":"repoe_skills","src":"repoe_poe2/skills.json","is_support":false}
```

### 93. MeleeAtAnimationSpeedBoss180

- Match score: `70`
- `k`: MeleeAtAnimationSpeedBoss180
- `n`: MeleeAtAnimationSpeedBoss180
- `cat`: repoe_skills
- `src`: repoe_poe2/skills.json
- `is_support`: False

```json
{"k":"MeleeAtAnimationSpeedBoss180","n":"MeleeAtAnimationSpeedBoss180","cat":"repoe_skills","src":"repoe_poe2/skills.json","is_support":false}
```

### 94. MeleeAtAnimationSpeedBossDistance

- Match score: `70`
- `k`: MeleeAtAnimationSpeedBossDistance
- `n`: MeleeAtAnimationSpeedBossDistance
- `cat`: repoe_skills
- `src`: repoe_poe2/skills.json
- `is_support`: False

```json
{"k":"MeleeAtAnimationSpeedBossDistance","n":"MeleeAtAnimationSpeedBossDistance","cat":"repoe_skills","src":"repoe_poe2/skills.json","is_support":false}
```

### 95. MeleeAtAnimationSpeedWithDirectionalKnockbackMarakethSentinelMaceBoss

- Match score: `70`
- `k`: MeleeAtAnimationSpeedWithDirectionalKnockbackMarakethSentinelMaceBoss
- `n`: MeleeAtAnimationSpeedWithDirectionalKnockbackMarakethSentinelMaceBoss
- `cat`: repoe_skills
- `src`: repoe_poe2/skills.json
- `is_support`: False

```json
{"k":"MeleeAtAnimationSpeedWithDirectionalKnockbackMarakethSentinelMaceBoss","n":"MeleeAtAnimationSpeedWithDirectionalKnockbackMarakethSentinelMaceBoss","cat":"repoe_skills","src":"repoe_poe2/skills.json","is_support":false}
```

### 96. MeleeAtAnimationSpeedWithDirectionalKnockbackMarakethSentinelUnarmedBoss

- Match score: `70`
- `k`: MeleeAtAnimationSpeedWithDirectionalKnockbackMarakethSentinelUnarmedBoss
- `n`: MeleeAtAnimationSpeedWithDirectionalKnockbackMarakethSentinelUnarmedBoss
- `cat`: repoe_skills
- `src`: repoe_poe2/skills.json
- `is_support`: False

```json
{"k":"MeleeAtAnimationSpeedWithDirectionalKnockbackMarakethSentinelUnarmedBoss","n":"MeleeAtAnimationSpeedWithDirectionalKnockbackMarakethSentinelUnarmedBoss","cat":"repoe_skills","src":"repoe_poe2/skills.json","is_support":false}
```

### 97. Metadata/Items/Gems/SkillGemCastOnCritical

- Match score: `70`
- `k`: Metadata/Items/Gems/SkillGemCastOnCritical
- `n`: Metadata/Items/Gems/SkillGemCastOnCritical
- `cat`: repoe_skill_gems
- `src`: repoe_poe2/skill_gems.json
- `tags`: ["intelligence","grants_active_skill","buff","persistent","trigger","meta"]
- `base`: {"display_name":"Cast on Critical","id":"Metadata/Items/Gems/SkillGemCastOnCritical","release_state":"released"}

```json
{"k":"Metadata/Items/Gems/SkillGemCastOnCritical","n":"Metadata/Items/Gems/SkillGemCastOnCritical","cat":"repoe_skill_gems","src":"repoe_poe2/skill_gems.json","base":{"display_name":"Cast on Critical","id":"Metadata/Items/Gems/SkillGemCastOnCritical","release_state":"released"},"tags":["intelligence","grants_active_skill","buff","persistent","trigger","meta"]}
```

### 98. Metadata/Items/Gems/SupportGemInevitableCritical

- Match score: `70`
- `k`: Metadata/Items/Gems/SupportGemInevitableCritical
- `n`: Metadata/Items/Gems/SupportGemInevitableCritical
- `cat`: repoe_skill_gems
- `src`: repoe_poe2/skill_gems.json
- `tags`: ["support"]
- `base`: {"display_name":"Inexorable Critical","id":"Metadata/Items/Gems/SupportGemInevitableCritical","release_state":"released"}

```json
{"k":"Metadata/Items/Gems/SupportGemInevitableCritical","n":"Metadata/Items/Gems/SupportGemInevitableCritical","cat":"repoe_skill_gems","src":"repoe_poe2/skill_gems.json","base":{"display_name":"Inexorable Critical","id":"Metadata/Items/Gems/SupportGemInevitableCritical","release_state":"released"},"tags":["support"]}
```

### 99. Metadata/Items/Gems/SupportGemInevitableCriticalTwo

- Match score: `70`
- `k`: Metadata/Items/Gems/SupportGemInevitableCriticalTwo
- `n`: Metadata/Items/Gems/SupportGemInevitableCriticalTwo
- `cat`: repoe_skill_gems
- `src`: repoe_poe2/skill_gems.json
- `tags`: ["support"]
- `base`: {"display_name":"Avowed Inexorable Critical","id":"Metadata/Items/Gems/SupportGemInevitableCriticalTwo","release_state":"released"}

```json
{"k":"Metadata/Items/Gems/SupportGemInevitableCriticalTwo","n":"Metadata/Items/Gems/SupportGemInevitableCriticalTwo","cat":"repoe_skill_gems","src":"repoe_poe2/skill_gems.json","base":{"display_name":"Avowed Inexorable Critical","id":"Metadata/Items/Gems/SupportGemInevitableCriticalTwo","release_state":"released"},"tags":["support"]}
```

### 100. Metadata/Items/Gems/SupportGemPinpointCritical

- Match score: `70`
- `k`: Metadata/Items/Gems/SupportGemPinpointCritical
- `n`: Metadata/Items/Gems/SupportGemPinpointCritical
- `cat`: repoe_skill_gems
- `src`: repoe_poe2/skill_gems.json
- `tags`: ["support"]
- `base`: {"display_name":"Pinpoint Critical","id":"Metadata/Items/Gems/SupportGemPinpointCritical","release_state":"released"}

```json
{"k":"Metadata/Items/Gems/SupportGemPinpointCritical","n":"Metadata/Items/Gems/SupportGemPinpointCritical","cat":"repoe_skill_gems","src":"repoe_poe2/skill_gems.json","base":{"display_name":"Pinpoint Critical","id":"Metadata/Items/Gems/SupportGemPinpointCritical","release_state":"released"},"tags":["support"]}
```

### 101. Metadata/Items/Gems/SupportGemSupercritical

- Match score: `70`
- `k`: Metadata/Items/Gems/SupportGemSupercritical
- `n`: Metadata/Items/Gems/SupportGemSupercritical
- `cat`: repoe_skill_gems
- `src`: repoe_poe2/skill_gems.json
- `tags`: ["support"]
- `base`: {"display_name":"Supercritical","id":"Metadata/Items/Gems/SupportGemSupercritical","release_state":"released"}

```json
{"k":"Metadata/Items/Gems/SupportGemSupercritical","n":"Metadata/Items/Gems/SupportGemSupercritical","cat":"repoe_skill_gems","src":"repoe_poe2/skill_gems.json","base":{"display_name":"Supercritical","id":"Metadata/Items/Gems/SupportGemSupercritical","release_state":"released"},"tags":["support"]}
```

### 102. override_off_hand_base_critical_strike_chance_to_5%

- Match score: `70`
- `k`: override_off_hand_base_critical_strike_chance_to_5%
- `n`: override_off_hand_base_critical_strike_chance_to_5%
- `cat`: pob_skill_stat_map
- `src`: pob_data_poe2/SkillStatMap.json

```json
{"k":"override_off_hand_base_critical_strike_chance_to_5%","n":"override_off_hand_base_critical_strike_chance_to_5%","cat":"pob_skill_stat_map","src":"pob_data_poe2/SkillStatMap.json"}
```

### 103. Pinpoint Critical

- Match score: `70`
- `k`: Metadata/Items/Gems/SkillGemPinpointCritical
- `n`: Pinpoint Critical
- `cat`: pob_gems
- `src`: pob_data_poe2/Gems.json
- `tags`: {"support":true}

```json
{"k":"Metadata/Items/Gems/SkillGemPinpointCritical","n":"Pinpoint Critical","cat":"pob_gems","src":"pob_data_poe2/Gems.json","tags":{"support":true}}
```

### 104. RequiresCharges

- Match score: `70`
- `k`: 211
- `n`: RequiresCharges
- `cat`: repoe_active_skill_types
- `src`: repoe_poe2/active_skill_types.json

```json
{"k":"211","n":"RequiresCharges","cat":"repoe_active_skill_types","src":"repoe_poe2/active_skill_types.json","v":"RequiresCharges"}
```

### 105. RockSliderShieldChargeSanctum

- Match score: `70`
- `k`: RockSliderShieldChargeSanctum
- `n`: RockSliderShieldChargeSanctum
- `cat`: repoe_skills
- `src`: repoe_poe2/skills.json
- `is_support`: False

```json
{"k":"RockSliderShieldChargeSanctum","n":"RockSliderShieldChargeSanctum","cat":"repoe_skills","src":"repoe_poe2/skills.json","is_support":false}
```

### 106. SkillConsumesEnduranceChargesOnUse

- Match score: `70`
- `k`: 162
- `n`: SkillConsumesEnduranceChargesOnUse
- `cat`: repoe_active_skill_types
- `src`: repoe_poe2/active_skill_types.json

```json
{"k":"162","n":"SkillConsumesEnduranceChargesOnUse","cat":"repoe_active_skill_types","src":"repoe_poe2/active_skill_types.json","v":"SkillConsumesEnduranceChargesOnUse"}
```

### 107. SkillConsumesFrenzyChargesOnUse

- Match score: `70`
- `k`: 161
- `n`: SkillConsumesFrenzyChargesOnUse
- `cat`: repoe_active_skill_types
- `src`: repoe_poe2/active_skill_types.json

```json
{"k":"161","n":"SkillConsumesFrenzyChargesOnUse","cat":"repoe_active_skill_types","src":"repoe_poe2/active_skill_types.json","v":"SkillConsumesFrenzyChargesOnUse"}
```

### 108. SkillConsumesPowerChargesOnUse

- Match score: `70`
- `k`: 160
- `n`: SkillConsumesPowerChargesOnUse
- `cat`: repoe_active_skill_types
- `src`: repoe_poe2/active_skill_types.json

```json
{"k":"160","n":"SkillConsumesPowerChargesOnUse","cat":"repoe_active_skill_types","src":"repoe_poe2/active_skill_types.json","v":"SkillConsumesPowerChargesOnUse"}
```

### 109. SupportHeightenedChargesPlayer

- Match score: `70`
- `k`: SupportHeightenedChargesPlayer
- `n`: SupportHeightenedChargesPlayer
- `cat`: repoe_skills
- `src`: repoe_poe2/skills.json
- `support`: {"added_minion_types":null,"added_types":null,"allowed_types":["ConsumesCharges"],"excluded_types":null,"letter":"","supports_gems_only":false}
- `is_support`: True

```json
{"k":"SupportHeightenedChargesPlayer","n":"SupportHeightenedChargesPlayer","cat":"repoe_skills","src":"repoe_poe2/skills.json","support":{"added_minion_types":null,"added_types":null,"allowed_types":["ConsumesCharges"],"excluded_types":null,"letter":"","supports_gems_only":false},"is_support":true}
```

### 110. SupportInevitableCriticalsPlayer

- Match score: `70`
- `k`: SupportInevitableCriticalsPlayer
- `n`: SupportInevitableCriticalsPlayer
- `cat`: repoe_skills
- `src`: repoe_poe2/skills.json
- `support`: {"added_minion_types":null,"added_types":null,"allowed_types":["Hit"],"excluded_types":["UsedByProxy","Triggered","Persistent"],"letter":"","supports_gems_only":false}
- `is_support`: True

```json
{"k":"SupportInevitableCriticalsPlayer","n":"SupportInevitableCriticalsPlayer","cat":"repoe_skills","src":"repoe_poe2/skills.json","support":{"added_minion_types":null,"added_types":null,"allowed_types":["Hit"],"excluded_types":["UsedByProxy","Triggered","Persistent"],"letter":"","supports_gems_only":false},"is_support":true}
```

### 111. SupportInevitableCriticalsPlayerTwo

- Match score: `70`
- `k`: SupportInevitableCriticalsPlayerTwo
- `n`: SupportInevitableCriticalsPlayerTwo
- `cat`: repoe_skills
- `src`: repoe_poe2/skills.json
- `support`: {"added_minion_types":null,"added_types":null,"allowed_types":["Hit"],"excluded_types":["UsedByProxy","Triggered","Persistent"],"letter":"","supports_gems_only":false}
- `is_support`: True

```json
{"k":"SupportInevitableCriticalsPlayerTwo","n":"SupportInevitableCriticalsPlayerTwo","cat":"repoe_skills","src":"repoe_poe2/skills.json","support":{"added_minion_types":null,"added_types":null,"allowed_types":["Hit"],"excluded_types":["UsedByProxy","Triggered","Persistent"],"letter":"","supports_gems_only":false},"is_support":true}
```

### 112. SupportPinpointCriticalPlayer

- Match score: `70`
- `k`: SupportPinpointCriticalPlayer
- `n`: SupportPinpointCriticalPlayer
- `cat`: repoe_skills
- `src`: repoe_poe2/skills.json
- `support`: {"added_minion_types":null,"added_types":null,"allowed_types":["Hit"],"excluded_types":null,"letter":"","supports_gems_only":false}
- `is_support`: True

```json
{"k":"SupportPinpointCriticalPlayer","n":"SupportPinpointCriticalPlayer","cat":"repoe_skills","src":"repoe_poe2/skills.json","support":{"added_minion_types":null,"added_types":null,"allowed_types":["Hit"],"excluded_types":null,"letter":"","supports_gems_only":false},"is_support":true}
```

### 113. TCBaronBossHowlChargeOut

- Match score: `70`
- `k`: TCBaronBossHowlChargeOut
- `n`: TCBaronBossHowlChargeOut
- `cat`: repoe_skills
- `src`: repoe_poe2/skills.json
- `is_support`: False

```json
{"k":"TCBaronBossHowlChargeOut","n":"TCBaronBossHowlChargeOut","cat":"repoe_skills","src":"repoe_poe2/skills.json","is_support":false}
```

### 114. TCFallenGodChaosChargeSanctified

- Match score: `70`
- `k`: TCFallenGodChaosChargeSanctified
- `n`: TCFallenGodChaosChargeSanctified
- `cat`: repoe_skills
- `src`: repoe_poe2/skills.json
- `is_support`: False

```json
{"k":"TCFallenGodChaosChargeSanctified","n":"TCFallenGodChaosChargeSanctified","cat":"repoe_skills","src":"repoe_poe2/skills.json","is_support":false}
```

### 115. TCHarborBossCharge

- Match score: `70`
- `k`: TCHarborBossCharge
- `n`: TCHarborBossCharge
- `cat`: repoe_skills
- `src`: repoe_poe2/skills.json
- `is_support`: False

```json
{"k":"TCHarborBossCharge","n":"TCHarborBossCharge","cat":"repoe_skills","src":"repoe_poe2/skills.json","is_support":false}
```

### 116. TCHarborBossChargeClone

- Match score: `70`
- `k`: TCHarborBossChargeClone
- `n`: TCHarborBossChargeClone
- `cat`: repoe_skills
- `src`: repoe_poe2/skills.json
- `is_support`: False

```json
{"k":"TCHarborBossChargeClone","n":"TCHarborBossChargeClone","cat":"repoe_skills","src":"repoe_poe2/skills.json","is_support":false}
```

### 117. SupportChargeInhibitionPlayer

- Match score: `55`
- `k`: SupportChargeInhibitionPlayer
- `n`: SupportChargeInhibitionPlayer
- `cat`: repoe_skills
- `src`: repoe_poe2/skills.json
- `support`: {"added_minion_types":null,"added_types":["CannotConsumeCharges"],"allowed_types":["Hit","Spell","DamageOverTime","Attack"],"excluded_types":["UsedByProxy","Persistent","RequiresCharges"],"letter":"","supports_gems_only":false}
- `is_support`: True

```json
{"k":"SupportChargeInhibitionPlayer","n":"SupportChargeInhibitionPlayer","cat":"repoe_skills","src":"repoe_poe2/skills.json","support":{"added_minion_types":null,"added_types":["CannotConsumeCharges"],"allowed_types":["Hit","Spell","DamageOverTime","Attack"],"excluded_types":["UsedByProxy","Persistent","RequiresCharges"],"letter":"","supports_gems_only":false},"is_support":true}
```

### 118. [{'flags': 0, 'keywordFlags': 0, 'name': 'ColdMax', 'type': 'BASE', '1': {'type': 'Multiplier', 'var': 'FrenzyCharge'}}]

- Match score: `45`
- `k`: maximum_added_cold_damage_per_frenzy_charge
- `n`: [{'flags': 0, 'keywordFlags': 0, 'name': 'ColdMax', 'type': 'BASE', '1': {'type': 'Multiplier', 'var': 'FrenzyCharge'}}]
- `cat`: pob_skill_stat_map
- `src`: pob_data_poe2/SkillStatMap.json

```json
{"k":"maximum_added_cold_damage_per_frenzy_charge","n":"[{'flags': 0, 'keywordFlags': 0, 'name': 'ColdMax', 'type': 'BASE', '1': {'type': 'Multiplier', 'var': 'FrenzyCharge'}}]","cat":"pob_skill_stat_map","src":"pob_data_poe2/SkillStatMap.json","v":[{"flags":0,"keywordFlags":0,"name":"ColdMax","type":"BASE","1":{"type":"Multiplier","var":"FrenzyCharge"}}]}
```

### 119. [{'flags': 0, 'keywordFlags': 0, 'name': 'ColdMin', 'type': 'BASE', '1': {'type': 'Multiplier', 'var': 'FrenzyCharge'}}]

- Match score: `45`
- `k`: minimum_added_cold_damage_per_frenzy_charge
- `n`: [{'flags': 0, 'keywordFlags': 0, 'name': 'ColdMin', 'type': 'BASE', '1': {'type': 'Multiplier', 'var': 'FrenzyCharge'}}]
- `cat`: pob_skill_stat_map
- `src`: pob_data_poe2/SkillStatMap.json

```json
{"k":"minimum_added_cold_damage_per_frenzy_charge","n":"[{'flags': 0, 'keywordFlags': 0, 'name': 'ColdMin', 'type': 'BASE', '1': {'type': 'Multiplier', 'var': 'FrenzyCharge'}}]","cat":"pob_skill_stat_map","src":"pob_data_poe2/SkillStatMap.json","v":[{"flags":0,"keywordFlags":0,"name":"ColdMin","type":"BASE","1":{"type":"Multiplier","var":"FrenzyCharge"}}]}
```

### 120. [{'flags': 0, 'keywordFlags': 0, 'name': 'CritChance', 'type': 'INC', '1': {'actor': 'enemy', 'type': 'ActorCondition', 'var': 'Bleeding'}}]

- Match score: `45`
- `k`: critical_strike_chance_+%_vs_bleeding_enemies
- `n`: [{'flags': 0, 'keywordFlags': 0, 'name': 'CritChance', 'type': 'INC', '1': {'actor': 'enemy', 'type': 'ActorCondition', 'var': 'Bleeding'}}]
- `cat`: pob_skill_stat_map
- `src`: pob_data_poe2/SkillStatMap.json

```json
{"k":"critical_strike_chance_+%_vs_bleeding_enemies","n":"[{'flags': 0, 'keywordFlags': 0, 'name': 'CritChance', 'type': 'INC', '1': {'actor': 'enemy', 'type': 'ActorCondition', 'var': 'Bleeding'}}]","cat":"pob_skill_stat_map","src":"pob_data_poe2/SkillStatMap.json","v":[{"flags":0,"keywordFlags":0,"name":"CritChance","type":"INC","1":{"actor":"enemy","type":"ActorCondition","var":"Bleeding"}}]}
```

## Item bases/classes

- Source: `build_knowledge/compact/item_base_index.json`
- Matches included: `120`

### 1. Avowed Inexorable Critical

- Match score: `70`
- `k`: Metadata/Items/Gems/SupportGemInevitableCriticalTwo
- `n`: Avowed Inexorable Critical
- `cat`: repoe_base_items
- `src`: repoe_poe2/base_items.json
- `tags`: ["support_gem","gem","default"]
- `domain`: undefined

```json
{"k":"Metadata/Items/Gems/SupportGemInevitableCriticalTwo","n":"Avowed Inexorable Critical","cat":"repoe_base_items","src":"repoe_poe2/base_items.json","item_class":"Support Skill Gem","tags":["support_gem","gem","default"],"domain":"undefined"}
```

### 2. Blazing Critical

- Match score: `70`
- `k`: Metadata/Items/Gems/SupportGemBlazingCritical
- `n`: Blazing Critical
- `cat`: repoe_base_items
- `src`: repoe_poe2/base_items.json
- `tags`: ["support_gem","gem","default"]
- `domain`: undefined

```json
{"k":"Metadata/Items/Gems/SupportGemBlazingCritical","n":"Blazing Critical","cat":"repoe_base_items","src":"repoe_poe2/base_items.json","item_class":"Support Skill Gem","tags":["support_gem","gem","default"],"domain":"undefined"}
```

### 3. Cast on Critical

- Match score: `70`
- `k`: Metadata/Items/Gems/SkillGemCastOnCritical
- `n`: Cast on Critical
- `cat`: repoe_base_items
- `src`: repoe_poe2/base_items.json
- `tags`: ["gem","default"]
- `domain`: undefined

```json
{"k":"Metadata/Items/Gems/SkillGemCastOnCritical","n":"Cast on Critical","cat":"repoe_base_items","src":"repoe_poe2/base_items.json","item_class":"Meta Skill Gem","tags":["gem","default"],"domain":"undefined"}
```

### 4. caster_critical

- Match score: `70`
- `k`: caster_critical
- `n`: caster_critical
- `cat`: repoe_tag_details
- `src`: repoe_poe2/tag_details.json

```json
{"k":"caster_critical","n":"caster_critical","cat":"repoe_tag_details","src":"repoe_poe2/tag_details.json"}
```

### 5. caster_critical

- Match score: `70`
- `k`: 1308
- `n`: caster_critical
- `cat`: repoe_tags
- `src`: repoe_poe2/tags.json

```json
{"k":"1308","n":"caster_critical","cat":"repoe_tags","src":"repoe_poe2/tags.json","v":"caster_critical"}
```

### 6. Charge Profusion I

- Match score: `70`
- `k`: Metadata/Items/Gems/SupportGemProfusion
- `n`: Charge Profusion I
- `cat`: repoe_base_items
- `src`: repoe_poe2/base_items.json
- `tags`: ["support_gem","gem","default"]
- `domain`: undefined

```json
{"k":"Metadata/Items/Gems/SupportGemProfusion","n":"Charge Profusion I","cat":"repoe_base_items","src":"repoe_poe2/base_items.json","item_class":"Support Skill Gem","tags":["support_gem","gem","default"],"domain":"undefined"}
```

### 7. Charge Profusion II

- Match score: `70`
- `k`: Metadata/Items/Gems/SupportGemProfusionTwo
- `n`: Charge Profusion II
- `cat`: repoe_base_items
- `src`: repoe_poe2/base_items.json
- `tags`: ["support_gem","gem","default"]
- `domain`: undefined

```json
{"k":"Metadata/Items/Gems/SupportGemProfusionTwo","n":"Charge Profusion II","cat":"repoe_base_items","src":"repoe_poe2/base_items.json","item_class":"Support Skill Gem","tags":["support_gem","gem","default"],"domain":"undefined"}
```

### 8. Critical

- Match score: `70`
- `k`: critical
- `n`: Critical
- `cat`: repoe_tag_details
- `src`: repoe_poe2/tag_details.json

```json
{"k":"critical","n":"Critical","cat":"repoe_tag_details","src":"repoe_poe2/tag_details.json"}
```

### 9. critical

- Match score: `70`
- `k`: 575
- `n`: critical
- `cat`: repoe_tags
- `src`: repoe_poe2/tags.json

```json
{"k":"575","n":"critical","cat":"repoe_tags","src":"repoe_poe2/tags.json","v":"critical"}
```

### 10. Critical Wand

- Match score: `70`
- `k`: Metadata/Items/Weapons/OneHandWeapons/Wands/FourWand11
- `n`: Critical Wand
- `cat`: repoe_base_items
- `src`: repoe_poe2/base_items.json
- `tags`: ["wand","onehand","default"]
- `req`: {"dexterity":0,"intelligence":96,"level":54,"strength":0}
- `domain`: item

```json
{"k":"Metadata/Items/Weapons/OneHandWeapons/Wands/FourWand11","n":"Critical Wand","cat":"repoe_base_items","src":"repoe_poe2/base_items.json","item_class":"Wand","tags":["wand","onehand","default"],"req":{"dexterity":0,"intelligence":96,"level":54,"strength":0},"domain":"item"}
```

### 11. critical_utility_flask

- Match score: `70`
- `k`: critical_utility_flask
- `n`: critical_utility_flask
- `cat`: repoe_tag_details
- `src`: repoe_poe2/tag_details.json

```json
{"k":"critical_utility_flask","n":"critical_utility_flask","cat":"repoe_tag_details","src":"repoe_poe2/tag_details.json"}
```

### 12. critical_utility_flask

- Match score: `70`
- `k`: 47
- `n`: critical_utility_flask
- `cat`: repoe_tags
- `src`: repoe_poe2/tags.json

```json
{"k":"47","n":"critical_utility_flask","cat":"repoe_tags","src":"repoe_poe2/tags.json","v":"critical_utility_flask"}
```

### 13. Heightened Charges

- Match score: `70`
- `k`: Metadata/Items/Gem/SupportGemTwofold
- `n`: Heightened Charges
- `cat`: repoe_base_items
- `src`: repoe_poe2/base_items.json
- `tags`: ["support_gem","gem","default"]
- `domain`: undefined

```json
{"k":"Metadata/Items/Gem/SupportGemTwofold","n":"Heightened Charges","cat":"repoe_base_items","src":"repoe_poe2/base_items.json","item_class":"Support Skill Gem","tags":["support_gem","gem","default"],"domain":"undefined"}
```

### 14. Inexorable Critical

- Match score: `70`
- `k`: Metadata/Items/Gems/SupportGemInevitableCritical
- `n`: Inexorable Critical
- `cat`: repoe_base_items
- `src`: repoe_poe2/base_items.json
- `tags`: ["support_gem","gem","default"]
- `domain`: undefined

```json
{"k":"Metadata/Items/Gems/SupportGemInevitableCritical","n":"Inexorable Critical","cat":"repoe_base_items","src":"repoe_poe2/base_items.json","item_class":"Support Skill Gem","tags":["support_gem","gem","default"],"domain":"undefined"}
```

### 15. Pinpoint Critical

- Match score: `70`
- `k`: Metadata/Items/Gems/SupportGemPinpointCritical
- `n`: Pinpoint Critical
- `cat`: repoe_base_items
- `src`: repoe_poe2/base_items.json
- `tags`: ["support_gem","gem","default"]
- `domain`: undefined

```json
{"k":"Metadata/Items/Gems/SupportGemPinpointCritical","n":"Pinpoint Critical","cat":"repoe_base_items","src":"repoe_poe2/base_items.json","item_class":"Support Skill Gem","tags":["support_gem","gem","default"],"domain":"undefined"}
```

### 16. Supercritical

- Match score: `70`
- `k`: Metadata/Items/Gems/SupportGemSupercritical
- `n`: Supercritical
- `cat`: repoe_base_items
- `src`: repoe_poe2/base_items.json
- `tags`: ["support_gem","gem","default"]
- `domain`: undefined

```json
{"k":"Metadata/Items/Gems/SupportGemSupercritical","n":"Supercritical","cat":"repoe_base_items","src":"repoe_poe2/base_items.json","item_class":"Support Skill Gem","tags":["support_gem","gem","default"],"domain":"undefined"}
```

### 17. Essence of Alacrity

- Match score: `45`
- `k`: Metadata/Items/Currency/CurrencyEssenceSpeedCaster
- `n`: Essence of Alacrity
- `cat`: repoe_base_items
- `src`: repoe_poe2/base_items.json
- `tags`: ["essence","currency","default"]
- `domain`: undefined

```json
{"k":"Metadata/Items/Currency/CurrencyEssenceSpeedCaster","n":"Essence of Alacrity","cat":"repoe_base_items","src":"repoe_poe2/base_items.json","item_class":"StackableCurrency","tags":["essence","currency","default"],"domain":"undefined"}
```

### 18. Greater Essence of Alacrity

- Match score: `45`
- `k`: Metadata/Items/Currency/CurrencyGreaterEssenceSpeedCaster
- `n`: Greater Essence of Alacrity
- `cat`: repoe_base_items
- `src`: repoe_poe2/base_items.json
- `tags`: ["essence","currency","default"]
- `domain`: undefined

```json
{"k":"Metadata/Items/Currency/CurrencyGreaterEssenceSpeedCaster","n":"Greater Essence of Alacrity","cat":"repoe_base_items","src":"repoe_poe2/base_items.json","item_class":"StackableCurrency","tags":["essence","currency","default"],"domain":"undefined"}
```

### 19. Lesser Essence of Alacrity

- Match score: `45`
- `k`: Metadata/Items/Currency/CurrencyLesserEssenceSpeedCaster
- `n`: Lesser Essence of Alacrity
- `cat`: repoe_base_items
- `src`: repoe_poe2/base_items.json
- `tags`: ["essence","currency","default"]
- `domain`: undefined

```json
{"k":"Metadata/Items/Currency/CurrencyLesserEssenceSpeedCaster","n":"Lesser Essence of Alacrity","cat":"repoe_base_items","src":"repoe_poe2/base_items.json","item_class":"StackableCurrency","tags":["essence","currency","default"],"domain":"undefined"}
```

### 20. Perfect Essence of Alacrity

- Match score: `45`
- `k`: Metadata/Items/Currency/CurrencyPerfectEssenceSpeedCaster
- `n`: Perfect Essence of Alacrity
- `cat`: repoe_base_items
- `src`: repoe_poe2/base_items.json
- `tags`: ["essence","currency","default"]
- `domain`: undefined

```json
{"k":"Metadata/Items/Currency/CurrencyPerfectEssenceSpeedCaster","n":"Perfect Essence of Alacrity","cat":"repoe_base_items","src":"repoe_poe2/base_items.json","item_class":"StackableCurrency","tags":["essence","currency","default"],"domain":"undefined"}
```

### 21. [DNT-UNUSED] Bone Cultist Shield Boss Drop

- Match score: `35`
- `k`: Metadata/Items/QuestItems/Gallows/Act2/BoneCultistShieldBossDrop
- `n`: [DNT-UNUSED] Bone Cultist Shield Boss Drop
- `cat`: repoe_base_items
- `src`: repoe_poe2/base_items.json
- `tags`: ["quest_item","quest_item","default"]
- `domain`: undefined

```json
{"k":"Metadata/Items/QuestItems/Gallows/Act2/BoneCultistShieldBossDrop","n":"[DNT-UNUSED] Bone Cultist Shield Boss Drop","cat":"repoe_base_items","src":"repoe_poe2/base_items.json","item_class":"QuestItem","tags":["quest_item","quest_item","default"],"domain":"undefined"}
```

### 22. [DNT-UNUSED] ChargedBladeBolts

- Match score: `35`
- `k`: Metadata/Items/Gems/SkillGemChargedBladeBolts
- `n`: [DNT-UNUSED] ChargedBladeBolts
- `cat`: repoe_base_items
- `src`: repoe_poe2/base_items.json
- `tags`: ["gem","default"]
- `domain`: undefined

```json
{"k":"Metadata/Items/Gems/SkillGemChargedBladeBolts","n":"[DNT-UNUSED] ChargedBladeBolts","cat":"repoe_base_items","src":"repoe_poe2/base_items.json","item_class":"Active Skill Gem","tags":["gem","default"],"domain":"undefined"}
```

### 23. [DNT-UNUSED] Dredge Fiend Shaman Boss Drop

- Match score: `35`
- `k`: Metadata/Items/QuestItems/Gallows/Act3/DredgeFiendShamanBossDrop
- `n`: [DNT-UNUSED] Dredge Fiend Shaman Boss Drop
- `cat`: repoe_base_items
- `src`: repoe_poe2/base_items.json
- `tags`: ["quest_item","quest_item","default"]
- `domain`: undefined

```json
{"k":"Metadata/Items/QuestItems/Gallows/Act3/DredgeFiendShamanBossDrop","n":"[DNT-UNUSED] Dredge Fiend Shaman Boss Drop","cat":"repoe_base_items","src":"repoe_poe2/base_items.json","item_class":"QuestItem","tags":["quest_item","quest_item","default"],"domain":"undefined"}
```

### 24. [DNT-UNUSED] Eel Monster Boss Drop

- Match score: `35`
- `k`: Metadata/Items/QuestItems/Gallows/Act3/EelMonsterBossDrop
- `n`: [DNT-UNUSED] Eel Monster Boss Drop
- `cat`: repoe_base_items
- `src`: repoe_poe2/base_items.json
- `tags`: ["quest_item","quest_item","default"]
- `domain`: undefined

```json
{"k":"Metadata/Items/QuestItems/Gallows/Act3/EelMonsterBossDrop","n":"[DNT-UNUSED] Eel Monster Boss Drop","cat":"repoe_base_items","src":"repoe_poe2/base_items.json","item_class":"QuestItem","tags":["quest_item","quest_item","default"],"domain":"undefined"}
```

### 25. [DNT-UNUSED] Fallen God Miniboss Drop

- Match score: `35`
- `k`: Metadata/Items/QuestItems/Gallows/Act5/FallenGodMinibossDrop
- `n`: [DNT-UNUSED] Fallen God Miniboss Drop
- `cat`: repoe_base_items
- `src`: repoe_poe2/base_items.json
- `tags`: ["quest_item","quest_item","default"]
- `domain`: undefined

```json
{"k":"Metadata/Items/QuestItems/Gallows/Act5/FallenGodMinibossDrop","n":"[DNT-UNUSED] Fallen God Miniboss Drop","cat":"repoe_base_items","src":"repoe_poe2/base_items.json","item_class":"QuestItem","tags":["quest_item","quest_item","default"],"domain":"undefined"}
```

### 26. [DNT-UNUSED] Fountain Statue Boss Drop

- Match score: `35`
- `k`: Metadata/Items/QuestItems/Gallows/Act4/FountainStatueBossDrop
- `n`: [DNT-UNUSED] Fountain Statue Boss Drop
- `cat`: repoe_base_items
- `src`: repoe_poe2/base_items.json
- `tags`: ["quest_item","quest_item","default"]
- `domain`: undefined

```json
{"k":"Metadata/Items/QuestItems/Gallows/Act4/FountainStatueBossDrop","n":"[DNT-UNUSED] Fountain Statue Boss Drop","cat":"repoe_base_items","src":"repoe_poe2/base_items.json","item_class":"QuestItem","tags":["quest_item","quest_item","default"],"domain":"undefined"}
```

### 27. [DNT-UNUSED] Quadrilla Boss Drop

- Match score: `35`
- `k`: Metadata/Items/QuestItems/Gallows/Act3/QuadrillaBossDrop
- `n`: [DNT-UNUSED] Quadrilla Boss Drop
- `cat`: repoe_base_items
- `src`: repoe_poe2/base_items.json
- `tags`: ["quest_item","quest_item","default"]
- `domain`: undefined

```json
{"k":"Metadata/Items/QuestItems/Gallows/Act3/QuadrillaBossDrop","n":"[DNT-UNUSED] Quadrilla Boss Drop","cat":"repoe_base_items","src":"repoe_poe2/base_items.json","item_class":"QuestItem","tags":["quest_item","quest_item","default"],"domain":"undefined"}
```

### 28. [DNT-UNUSED] Shipwreck Boss Drop

- Match score: `35`
- `k`: Metadata/Items/QuestItems/Gallows/Act4/ShipwreckBossDrop
- `n`: [DNT-UNUSED] Shipwreck Boss Drop
- `cat`: repoe_base_items
- `src`: repoe_poe2/base_items.json
- `tags`: ["quest_item","quest_item","default"]
- `domain`: undefined

```json
{"k":"Metadata/Items/QuestItems/Gallows/Act4/ShipwreckBossDrop","n":"[DNT-UNUSED] Shipwreck Boss Drop","cat":"repoe_base_items","src":"repoe_poe2/base_items.json","item_class":"QuestItem","tags":["quest_item","quest_item","default"],"domain":"undefined"}
```

### 29. [DNT-UNUSED] Sudoku Boss Drop

- Match score: `35`
- `k`: Metadata/Items/QuestItems/Gallows/Act4/SudokuBossDrop
- `n`: [DNT-UNUSED] Sudoku Boss Drop
- `cat`: repoe_base_items
- `src`: repoe_poe2/base_items.json
- `tags`: ["quest_item","quest_item","default"]
- `domain`: undefined

```json
{"k":"Metadata/Items/QuestItems/Gallows/Act4/SudokuBossDrop","n":"[DNT-UNUSED] Sudoku Boss Drop","cat":"repoe_base_items","src":"repoe_poe2/base_items.json","item_class":"QuestItem","tags":["quest_item","quest_item","default"],"domain":"undefined"}
```

### 30. [DNT-UNUSED] Twilight Order Guard Boss

- Match score: `35`
- `k`: Metadata/Items/QuestItems/Gallows/Act4/TwilightOrderGuardBoss
- `n`: [DNT-UNUSED] Twilight Order Guard Boss
- `cat`: repoe_base_items
- `src`: repoe_poe2/base_items.json
- `tags`: ["quest_item","quest_item","default"]
- `domain`: undefined

```json
{"k":"Metadata/Items/QuestItems/Gallows/Act4/TwilightOrderGuardBoss","n":"[DNT-UNUSED] Twilight Order Guard Boss","cat":"repoe_base_items","src":"repoe_poe2/base_items.json","item_class":"QuestItem","tags":["quest_item","quest_item","default"],"domain":"undefined"}
```

### 31. [DNT-UNUSED] Vaal Blood Priestess Boss Drop

- Match score: `35`
- `k`: Metadata/Items/QuestItems/Gallows/Act3/VaalBloodPriestessBossDrop
- `n`: [DNT-UNUSED] Vaal Blood Priestess Boss Drop
- `cat`: repoe_base_items
- `src`: repoe_poe2/base_items.json
- `tags`: ["quest_item","quest_item","default"]
- `domain`: undefined

```json
{"k":"Metadata/Items/QuestItems/Gallows/Act3/VaalBloodPriestessBossDrop","n":"[DNT-UNUSED] Vaal Blood Priestess Boss Drop","cat":"repoe_base_items","src":"repoe_poe2/base_items.json","item_class":"QuestItem","tags":["quest_item","quest_item","default"],"domain":"undefined"}
```

### 32. [DNT-UNUSED] Vaal Sun Worshipper Boss Drop

- Match score: `35`
- `k`: Metadata/Items/QuestItems/Gallows/Act3/VaalSunWorshipperBossDrop
- `n`: [DNT-UNUSED] Vaal Sun Worshipper Boss Drop
- `cat`: repoe_base_items
- `src`: repoe_poe2/base_items.json
- `tags`: ["quest_item","quest_item","default"]
- `domain`: undefined

```json
{"k":"Metadata/Items/QuestItems/Gallows/Act3/VaalSunWorshipperBossDrop","n":"[DNT-UNUSED] Vaal Sun Worshipper Boss Drop","cat":"repoe_base_items","src":"repoe_poe2/base_items.json","item_class":"QuestItem","tags":["quest_item","quest_item","default"],"domain":"undefined"}
```

### 33. abyss_lich_boss

- Match score: `35`
- `k`: abyss_lich_boss
- `n`: abyss_lich_boss
- `cat`: repoe_tag_details
- `src`: repoe_poe2/tag_details.json

```json
{"k":"abyss_lich_boss","n":"abyss_lich_boss","cat":"repoe_tag_details","src":"repoe_poe2/tag_details.json"}
```

### 34. abyss_lich_boss

- Match score: `35`
- `k`: 860
- `n`: abyss_lich_boss
- `cat`: repoe_tags
- `src`: repoe_poe2/tags.json

```json
{"k":"860","n":"abyss_lich_boss","cat":"repoe_tags","src":"repoe_poe2/tags.json","v":"abyss_lich_boss"}
```

### 35. act_boss_area

- Match score: `35`
- `k`: act_boss_area
- `n`: act_boss_area
- `cat`: repoe_tag_details
- `src`: repoe_poe2/tag_details.json

```json
{"k":"act_boss_area","n":"act_boss_area","cat":"repoe_tag_details","src":"repoe_poe2/tag_details.json"}
```

### 36. act_boss_area

- Match score: `35`
- `k`: 159
- `n`: act_boss_area
- `cat`: repoe_tags
- `src`: repoe_poe2/tags.json

```json
{"k":"159","n":"act_boss_area","cat":"repoe_tags","src":"repoe_poe2/tags.json","v":"act_boss_area"}
```

### 37. affliction_boss

- Match score: `35`
- `k`: affliction_boss
- `n`: affliction_boss
- `cat`: repoe_tag_details
- `src`: repoe_poe2/tag_details.json

```json
{"k":"affliction_boss","n":"affliction_boss","cat":"repoe_tag_details","src":"repoe_poe2/tag_details.json"}
```

### 38. affliction_boss

- Match score: `35`
- `k`: 993
- `n`: affliction_boss
- `cat`: repoe_tags
- `src`: repoe_poe2/tags.json

```json
{"k":"993","n":"affliction_boss","cat":"repoe_tags","src":"repoe_poe2/tags.json","v":"affliction_boss"}
```

### 39. archer_boss

- Match score: `35`
- `k`: archer_boss
- `n`: archer_boss
- `cat`: repoe_tag_details
- `src`: repoe_poe2/tag_details.json

```json
{"k":"archer_boss","n":"archer_boss","cat":"repoe_tag_details","src":"repoe_poe2/tag_details.json"}
```

### 40. archer_boss

- Match score: `35`
- `k`: 834
- `n`: archer_boss
- `cat`: repoe_tags
- `src`: repoe_poe2/tags.json

```json
{"k":"834","n":"archer_boss","cat":"repoe_tags","src":"repoe_poe2/tags.json","v":"archer_boss"}
```

### 41. archer_boss_area

- Match score: `35`
- `k`: archer_boss_area
- `n`: archer_boss_area
- `cat`: repoe_tag_details
- `src`: repoe_poe2/tag_details.json

```json
{"k":"archer_boss_area","n":"archer_boss_area","cat":"repoe_tag_details","src":"repoe_poe2/tag_details.json"}
```

### 42. archer_boss_area

- Match score: `35`
- `k`: 835
- `n`: archer_boss_area
- `cat`: repoe_tags
- `src`: repoe_poe2/tags.json

```json
{"k":"835","n":"archer_boss_area","cat":"repoe_tags","src":"repoe_poe2/tags.json","v":"archer_boss_area"}
```

### 43. Atziri's Soul Core of Alacrity

- Match score: `35`
- `k`: Metadata/Items/SoulCores/SoulCoreSpecial31
- `n`: Atziri's Soul Core of Alacrity
- `cat`: repoe_base_items
- `src`: repoe_poe2/base_items.json
- `tags`: ["soul_core","soul_core_tier4","default"]
- `domain`: undefined

```json
{"k":"Metadata/Items/SoulCores/SoulCoreSpecial31","n":"Atziri's Soul Core of Alacrity","cat":"repoe_base_items","src":"repoe_poe2/base_items.json","item_class":"SoulCore","tags":["soul_core","soul_core_tier4","default"],"domain":"undefined"}
```

### 44. atziri_boss

- Match score: `35`
- `k`: atziri_boss
- `n`: atziri_boss
- `cat`: repoe_tag_details
- `src`: repoe_poe2/tag_details.json

```json
{"k":"atziri_boss","n":"atziri_boss","cat":"repoe_tag_details","src":"repoe_poe2/tag_details.json"}
```

### 45. atziri_boss

- Match score: `35`
- `k`: 899
- `n`: atziri_boss
- `cat`: repoe_tags
- `src`: repoe_poe2/tags.json

```json
{"k":"899","n":"atziri_boss","cat":"repoe_tags","src":"repoe_poe2/tags.json","v":"atziri_boss"}
```

### 46. bear_boss_map

- Match score: `35`
- `k`: bear_boss_map
- `n`: bear_boss_map
- `cat`: repoe_tag_details
- `src`: repoe_poe2/tag_details.json

```json
{"k":"bear_boss_map","n":"bear_boss_map","cat":"repoe_tag_details","src":"repoe_poe2/tag_details.json"}
```

### 47. bear_boss_map

- Match score: `35`
- `k`: 962
- `n`: bear_boss_map
- `cat`: repoe_tags
- `src`: repoe_poe2/tags.json

```json
{"k":"962","n":"bear_boss_map","cat":"repoe_tags","src":"repoe_poe2/tags.json","v":"bear_boss_map"}
```

### 48. bestiary_beast_boss

- Match score: `35`
- `k`: bestiary_beast_boss
- `n`: bestiary_beast_boss
- `cat`: repoe_tag_details
- `src`: repoe_poe2/tag_details.json

```json
{"k":"bestiary_beast_boss","n":"bestiary_beast_boss","cat":"repoe_tag_details","src":"repoe_poe2/tag_details.json"}
```

### 49. bestiary_beast_boss

- Match score: `35`
- `k`: 293
- `n`: bestiary_beast_boss
- `cat`: repoe_tags
- `src`: repoe_poe2/tags.json

```json
{"k":"293","n":"bestiary_beast_boss","cat":"repoe_tags","src":"repoe_poe2/tags.json","v":"bestiary_beast_boss"}
```

### 50. bestiary_spirit_boss

- Match score: `35`
- `k`: bestiary_spirit_boss
- `n`: bestiary_spirit_boss
- `cat`: repoe_tag_details
- `src`: repoe_poe2/tag_details.json

```json
{"k":"bestiary_spirit_boss","n":"bestiary_spirit_boss","cat":"repoe_tag_details","src":"repoe_poe2/tag_details.json"}
```

### 51. bestiary_spirit_boss

- Match score: `35`
- `k`: 833
- `n`: bestiary_spirit_boss
- `cat`: repoe_tags
- `src`: repoe_poe2/tags.json

```json
{"k":"833","n":"bestiary_spirit_boss","cat":"repoe_tags","src":"repoe_poe2/tags.json","v":"bestiary_spirit_boss"}
```

### 52. blight_boss

- Match score: `35`
- `k`: blight_boss
- `n`: blight_boss
- `cat`: repoe_tag_details
- `src`: repoe_poe2/tag_details.json

```json
{"k":"blight_boss","n":"blight_boss","cat":"repoe_tag_details","src":"repoe_poe2/tag_details.json"}
```

### 53. blight_boss

- Match score: `35`
- `k`: 649
- `n`: blight_boss
- `cat`: repoe_tags
- `src`: repoe_poe2/tags.json

```json
{"k":"649","n":"blight_boss","cat":"repoe_tags","src":"repoe_poe2/tags.json","v":"blight_boss"}
```

### 54. blood_mage_boss_map

- Match score: `35`
- `k`: blood_mage_boss_map
- `n`: blood_mage_boss_map
- `cat`: repoe_tag_details
- `src`: repoe_poe2/tag_details.json

```json
{"k":"blood_mage_boss_map","n":"blood_mage_boss_map","cat":"repoe_tag_details","src":"repoe_poe2/tag_details.json"}
```

### 55. blood_mage_boss_map

- Match score: `35`
- `k`: 944
- `n`: blood_mage_boss_map
- `cat`: repoe_tags
- `src`: repoe_poe2/tags.json

```json
{"k":"944","n":"blood_mage_boss_map","cat":"repoe_tags","src":"repoe_poe2/tags.json","v":"blood_mage_boss_map"}
```

### 56. boss

- Match score: `35`
- `k`: boss
- `n`: boss
- `cat`: repoe_tag_details
- `src`: repoe_poe2/tag_details.json

```json
{"k":"boss","n":"boss","cat":"repoe_tag_details","src":"repoe_poe2/tag_details.json"}
```

### 57. boss

- Match score: `35`
- `k`: 1105
- `n`: boss
- `cat`: repoe_tags
- `src`: repoe_poe2/tags.json

```json
{"k":"1105","n":"boss","cat":"repoe_tags","src":"repoe_poe2/tags.json","v":"boss"}
```

### 58. breachlord_boss_domain

- Match score: `35`
- `k`: breachlord_boss_domain
- `n`: breachlord_boss_domain
- `cat`: repoe_tag_details
- `src`: repoe_poe2/tag_details.json

```json
{"k":"breachlord_boss_domain","n":"breachlord_boss_domain","cat":"repoe_tag_details","src":"repoe_poe2/tag_details.json"}
```

### 59. breachlord_boss_domain

- Match score: `35`
- `k`: 887
- `n`: breachlord_boss_domain
- `cat`: repoe_tags
- `src`: repoe_poe2/tags.json

```json
{"k":"887","n":"breachlord_boss_domain","cat":"repoe_tags","src":"repoe_poe2/tags.json","v":"breachlord_boss_domain"}
```

### 60. brute_boss

- Match score: `35`
- `k`: brute_boss
- `n`: brute_boss
- `cat`: repoe_tag_details
- `src`: repoe_poe2/tag_details.json

```json
{"k":"brute_boss","n":"brute_boss","cat":"repoe_tag_details","src":"repoe_poe2/tag_details.json"}
```

### 61. brute_boss

- Match score: `35`
- `k`: 967
- `n`: brute_boss
- `cat`: repoe_tags
- `src`: repoe_poe2/tags.json

```json
{"k":"967","n":"brute_boss","cat":"repoe_tags","src":"repoe_poe2/tags.json","v":"brute_boss"}
```

### 62. cannot_possess_boss

- Match score: `35`
- `k`: cannot_possess_boss
- `n`: cannot_possess_boss
- `cat`: repoe_tag_details
- `src`: repoe_poe2/tag_details.json

```json
{"k":"cannot_possess_boss","n":"cannot_possess_boss","cat":"repoe_tag_details","src":"repoe_poe2/tag_details.json"}
```

### 63. cannot_possess_boss

- Match score: `35`
- `k`: 948
- `n`: cannot_possess_boss
- `cat`: repoe_tags
- `src`: repoe_poe2/tags.json

```json
{"k":"948","n":"cannot_possess_boss","cat":"repoe_tags","src":"repoe_poe2/tags.json","v":"cannot_possess_boss"}
```

### 64. Cast when Damage Taken

- Match score: `35`
- `k`: Metadata/Items/Gems/SkillGemCastWhenDamageTaken
- `n`: Cast when Damage Taken
- `cat`: repoe_base_items
- `src`: repoe_poe2/base_items.json
- `tags`: ["gem","default"]
- `domain`: undefined

```json
{"k":"Metadata/Items/Gems/SkillGemCastWhenDamageTaken","n":"Cast when Damage Taken","cat":"repoe_base_items","src":"repoe_poe2/base_items.json","item_class":"Meta Skill Gem","tags":["gem","default"],"domain":"undefined"}
```

### 65. caster_damage

- Match score: `35`
- `k`: caster_damage
- `n`: caster_damage
- `cat`: repoe_tag_details
- `src`: repoe_poe2/tag_details.json

```json
{"k":"caster_damage","n":"caster_damage","cat":"repoe_tag_details","src":"repoe_poe2/tag_details.json"}
```

### 66. caster_damage

- Match score: `35`
- `k`: 614
- `n`: caster_damage
- `cat`: repoe_tags
- `src`: repoe_poe2/tags.json

```json
{"k":"614","n":"caster_damage","cat":"repoe_tags","src":"repoe_poe2/tags.json","v":"caster_damage"}
```

### 67. caster_speed

- Match score: `35`
- `k`: caster_speed
- `n`: caster_speed
- `cat`: repoe_tag_details
- `src`: repoe_poe2/tag_details.json

```json
{"k":"caster_speed","n":"caster_speed","cat":"repoe_tag_details","src":"repoe_poe2/tag_details.json"}
```

### 68. caster_speed

- Match score: `35`
- `k`: 1307
- `n`: caster_speed
- `cat`: repoe_tags
- `src`: repoe_poe2/tags.json

```json
{"k":"1307","n":"caster_speed","cat":"repoe_tags","src":"repoe_poe2/tags.json","v":"caster_speed"}
```

### 69. chaos_damage

- Match score: `35`
- `k`: chaos_damage
- `n`: chaos_damage
- `cat`: repoe_tag_details
- `src`: repoe_poe2/tag_details.json

```json
{"k":"chaos_damage","n":"chaos_damage","cat":"repoe_tag_details","src":"repoe_poe2/tag_details.json"}
```

### 70. chaos_damage

- Match score: `35`
- `k`: 659
- `n`: chaos_damage
- `cat`: repoe_tags
- `src`: repoe_poe2/tags.json

```json
{"k":"659","n":"chaos_damage","cat":"repoe_tags","src":"repoe_poe2/tags.json","v":"chaos_damage"}
```

### 71. chaos_golem_boss_area

- Match score: `35`
- `k`: chaos_golem_boss_area
- `n`: chaos_golem_boss_area
- `cat`: repoe_tag_details
- `src`: repoe_poe2/tag_details.json

```json
{"k":"chaos_golem_boss_area","n":"chaos_golem_boss_area","cat":"repoe_tag_details","src":"repoe_poe2/tag_details.json"}
```

### 72. chaos_golem_boss_area

- Match score: `35`
- `k`: 807
- `n`: chaos_golem_boss_area
- `cat`: repoe_tags
- `src`: repoe_poe2/tags.json

```json
{"k":"807","n":"chaos_golem_boss_area","cat":"repoe_tags","src":"repoe_poe2/tags.json","v":"chaos_golem_boss_area"}
```

### 73. Charge Inhibitor

- Match score: `35`
- `k`: Metadata/Items/Gem/SupportGemInhibitor
- `n`: Charge Inhibitor
- `cat`: repoe_base_items
- `src`: repoe_poe2/base_items.json
- `tags`: ["support_gem","gem","default"]
- `domain`: undefined

```json
{"k":"Metadata/Items/Gem/SupportGemInhibitor","n":"Charge Inhibitor","cat":"repoe_base_items","src":"repoe_poe2/base_items.json","item_class":"Support Skill Gem","tags":["support_gem","gem","default"],"domain":"undefined"}
```

### 74. Charge Regulation

- Match score: `35`
- `k`: Metadata/Items/Gem/SkillGemChargeInfusion
- `n`: Charge Regulation
- `cat`: repoe_base_items
- `src`: repoe_poe2/base_items.json
- `tags`: ["gem","default"]
- `domain`: undefined

```json
{"k":"Metadata/Items/Gem/SkillGemChargeInfusion","n":"Charge Regulation","cat":"repoe_base_items","src":"repoe_poe2/base_items.json","item_class":"Active Skill Gem","tags":["gem","default"],"domain":"undefined"}
```

### 75. Charged Compass

- Match score: `35`
- `k`: Metadata/Items/Currency/CurrencyItemisedSextantModifier
- `n`: Charged Compass
- `cat`: repoe_base_items
- `src`: repoe_poe2/base_items.json
- `tags`: ["currency","default"]
- `domain`: undefined

```json
{"k":"Metadata/Items/Currency/CurrencyItemisedSextantModifier","n":"Charged Compass","cat":"repoe_base_items","src":"repoe_poe2/base_items.json","item_class":"StackableCurrency","tags":["currency","default"],"domain":"undefined"}
```

### 76. Charged Dirk

- Match score: `35`
- `k`: Metadata/Items/Weapons/OneHandWeapons/Daggers/FourDagger12
- `n`: Charged Dirk
- `cat`: repoe_base_items
- `src`: repoe_poe2/base_items.json
- `tags`: ["oriath_basetype","dagger","one_hand_weapon","onehand","weapon","default"]
- `req`: {"dexterity":66,"intelligence":47,"level":58,"strength":0}
- `domain`: item

```json
{"k":"Metadata/Items/Weapons/OneHandWeapons/Daggers/FourDagger12","n":"Charged Dirk","cat":"repoe_base_items","src":"repoe_poe2/base_items.json","item_class":"Dagger","tags":["oriath_basetype","dagger","one_hand_weapon","onehand","weapon","default"],"req":{"dexterity":66,"intelligence":47,"level":58,"strength":0},"domain":"item"}
```

### 77. Charged Mark

- Match score: `35`
- `k`: Metadata/Items/Gems/SupportGemChargedMark
- `n`: Charged Mark
- `cat`: repoe_base_items
- `src`: repoe_poe2/base_items.json
- `tags`: ["support_gem","gem","default"]
- `domain`: undefined

```json
{"k":"Metadata/Items/Gems/SupportGemChargedMark","n":"Charged Mark","cat":"repoe_base_items","src":"repoe_poe2/base_items.json","item_class":"Support Skill Gem","tags":["support_gem","gem","default"],"domain":"undefined"}
```

### 78. Charged Shots I

- Match score: `35`
- `k`: Metadata/Items/Gem/SupportGemChargedShots
- `n`: Charged Shots I
- `cat`: repoe_base_items
- `src`: repoe_poe2/base_items.json
- `tags`: ["support_gem","gem","default"]
- `domain`: undefined

```json
{"k":"Metadata/Items/Gem/SupportGemChargedShots","n":"Charged Shots I","cat":"repoe_base_items","src":"repoe_poe2/base_items.json","item_class":"Support Skill Gem","tags":["support_gem","gem","default"],"domain":"undefined"}
```

### 79. Charged Shots II

- Match score: `35`
- `k`: Metadata/Items/Gem/SupportGemChargedShotsTwo
- `n`: Charged Shots II
- `cat`: repoe_base_items
- `src`: repoe_poe2/base_items.json
- `tags`: ["support_gem","gem","default"]
- `domain`: undefined

```json
{"k":"Metadata/Items/Gem/SupportGemChargedShotsTwo","n":"Charged Shots II","cat":"repoe_base_items","src":"repoe_poe2/base_items.json","item_class":"Support Skill Gem","tags":["support_gem","gem","default"],"domain":"undefined"}
```

### 80. Charged Slash

- Match score: `35`
- `k`: Metadata/Items/Gems/SkillGemChargedSlash
- `n`: Charged Slash
- `cat`: repoe_base_items
- `src`: repoe_poe2/base_items.json
- `tags`: ["gem","default"]
- `domain`: undefined

```json
{"k":"Metadata/Items/Gems/SkillGemChargedSlash","n":"Charged Slash","cat":"repoe_base_items","src":"repoe_poe2/base_items.json","item_class":"Active Skill Gem","tags":["gem","default"],"domain":"undefined"}
```

### 81. Charged Sparks

- Match score: `35`
- `k`: Metadata/Items/Gems/SupportGemEmpoweredSparks
- `n`: Charged Sparks
- `cat`: repoe_base_items
- `src`: repoe_poe2/base_items.json
- `tags`: ["support_gem","gem","default"]
- `domain`: undefined

```json
{"k":"Metadata/Items/Gems/SupportGemEmpoweredSparks","n":"Charged Sparks","cat":"repoe_base_items","src":"repoe_poe2/base_items.json","item_class":"Support Skill Gem","tags":["support_gem","gem","default"],"domain":"undefined"}
```

### 82. Charged Staff

- Match score: `35`
- `k`: Metadata/Items/Gems/SkillGemChargedStaff
- `n`: Charged Staff
- `cat`: repoe_base_items
- `src`: repoe_poe2/base_items.json
- `tags`: ["gem","default"]
- `domain`: undefined

```json
{"k":"Metadata/Items/Gems/SkillGemChargedStaff","n":"Charged Staff","cat":"repoe_base_items","src":"repoe_poe2/base_items.json","item_class":"Active Skill Gem","tags":["gem","default"],"domain":"undefined"}
```

### 83. Chargedflame

- Match score: `35`
- `k`: Metadata/Items/Gems/SkillGemBlueflameBracersChargedflame
- `n`: Chargedflame
- `cat`: repoe_base_items
- `src`: repoe_poe2/base_items.json
- `tags`: ["gem","default"]
- `domain`: undefined

```json
{"k":"Metadata/Items/Gems/SkillGemBlueflameBracersChargedflame","n":"Chargedflame","cat":"repoe_base_items","src":"repoe_poe2/base_items.json","item_class":"Active Skill Gem","tags":["gem","default"],"domain":"undefined"}
```

### 84. Chayula's Charged Breachstone

- Match score: `35`
- `k`: Metadata/Items/MapFragments/CurrencyBreachFragmentChaos2
- `n`: Chayula's Charged Breachstone
- `cat`: repoe_base_items
- `src`: repoe_poe2/base_items.json
- `tags`: ["breachstone2","default"]
- `domain`: undefined

```json
{"k":"Metadata/Items/MapFragments/CurrencyBreachFragmentChaos2","n":"Chayula's Charged Breachstone","cat":"repoe_base_items","src":"repoe_poe2/base_items.json","item_class":"Breachstone","tags":["breachstone2","default"],"domain":"undefined"}
```

### 85. chayula_boss

- Match score: `35`
- `k`: chayula_boss
- `n`: chayula_boss
- `cat`: repoe_tag_details
- `src`: repoe_poe2/tag_details.json

```json
{"k":"chayula_boss","n":"chayula_boss","cat":"repoe_tag_details","src":"repoe_poe2/tag_details.json"}
```

### 86. chayula_boss

- Match score: `35`
- `k`: 862
- `n`: chayula_boss
- `cat`: repoe_tags
- `src`: repoe_poe2/tags.json

```json
{"k":"862","n":"chayula_boss","cat":"repoe_tags","src":"repoe_poe2/tags.json","v":"chayula_boss"}
```

### 87. Compressed Duration I

- Match score: `35`
- `k`: Metadata/Items/Gems/SupportGemFastForward
- `n`: Compressed Duration I
- `cat`: repoe_base_items
- `src`: repoe_poe2/base_items.json
- `tags`: ["support_gem","gem","default"]
- `domain`: undefined

```json
{"k":"Metadata/Items/Gems/SupportGemFastForward","n":"Compressed Duration I","cat":"repoe_base_items","src":"repoe_poe2/base_items.json","item_class":"Support Skill Gem","tags":["support_gem","gem","default"],"domain":"undefined"}
```

### 88. Compressed Duration II

- Match score: `35`
- `k`: Metadata/Items/Gems/SupportGemFastForwardTwo
- `n`: Compressed Duration II
- `cat`: repoe_base_items
- `src`: repoe_poe2/base_items.json
- `tags`: ["support_gem","gem","default"]
- `domain`: undefined

```json
{"k":"Metadata/Items/Gems/SupportGemFastForwardTwo","n":"Compressed Duration II","cat":"repoe_base_items","src":"repoe_poe2/base_items.json","item_class":"Support Skill Gem","tags":["support_gem","gem","default"],"domain":"undefined"}
```

### 89. cortex_boss

- Match score: `35`
- `k`: cortex_boss
- `n`: cortex_boss
- `cat`: repoe_tag_details
- `src`: repoe_poe2/tag_details.json

```json
{"k":"cortex_boss","n":"cortex_boss","cat":"repoe_tag_details","src":"repoe_poe2/tag_details.json"}
```

### 90. cortex_boss

- Match score: `35`
- `k`: 938
- `n`: cortex_boss
- `cat`: repoe_tags
- `src`: repoe_poe2/tags.json

```json
{"k":"938","n":"cortex_boss","cat":"repoe_tags","src":"repoe_poe2/tags.json","v":"cortex_boss"}
```

### 91. crusader_conqueror_boss

- Match score: `35`
- `k`: crusader_conqueror_boss
- `n`: crusader_conqueror_boss
- `cat`: repoe_tag_details
- `src`: repoe_poe2/tag_details.json

```json
{"k":"crusader_conqueror_boss","n":"crusader_conqueror_boss","cat":"repoe_tag_details","src":"repoe_poe2/tag_details.json"}
```

### 92. crusader_conqueror_boss

- Match score: `35`
- `k`: 886
- `n`: crusader_conqueror_boss
- `cat`: repoe_tags
- `src`: repoe_poe2/tags.json

```json
{"k":"886","n":"crusader_conqueror_boss","cat":"repoe_tags","src":"repoe_poe2/tags.json","v":"crusader_conqueror_boss"}
```

### 93. Damage

- Match score: `35`
- `k`: damage
- `n`: Damage
- `cat`: repoe_tag_details
- `src`: repoe_poe2/tag_details.json

```json
{"k":"damage","n":"Damage","cat":"repoe_tag_details","src":"repoe_poe2/tag_details.json"}
```

### 94. damage

- Match score: `35`
- `k`: 582
- `n`: damage
- `cat`: repoe_tags
- `src`: repoe_poe2/tags.json

```json
{"k":"582","n":"damage","cat":"repoe_tags","src":"repoe_poe2/tags.json","v":"damage"}
```

### 95. delve_lich_boss

- Match score: `35`
- `k`: delve_lich_boss
- `n`: delve_lich_boss
- `cat`: repoe_tag_details
- `src`: repoe_poe2/tag_details.json

```json
{"k":"delve_lich_boss","n":"delve_lich_boss","cat":"repoe_tag_details","src":"repoe_poe2/tag_details.json"}
```

### 96. delve_lich_boss

- Match score: `35`
- `k`: 902
- `n`: delve_lich_boss
- `cat`: repoe_tags
- `src`: repoe_poe2/tags.json

```json
{"k":"902","n":"delve_lich_boss","cat":"repoe_tags","src":"repoe_poe2/tags.json","v":"delve_lich_boss"}
```

### 97. delve_protovaal_boss

- Match score: `35`
- `k`: delve_protovaal_boss
- `n`: delve_protovaal_boss
- `cat`: repoe_tag_details
- `src`: repoe_poe2/tag_details.json

```json
{"k":"delve_protovaal_boss","n":"delve_protovaal_boss","cat":"repoe_tag_details","src":"repoe_poe2/tag_details.json"}
```

### 98. delve_protovaal_boss

- Match score: `35`
- `k`: 900
- `n`: delve_protovaal_boss
- `cat`: repoe_tags
- `src`: repoe_poe2/tags.json

```json
{"k":"900","n":"delve_protovaal_boss","cat":"repoe_tags","src":"repoe_poe2/tags.json","v":"delve_protovaal_boss"}
```

### 99. delve_vaal_boss

- Match score: `35`
- `k`: delve_vaal_boss
- `n`: delve_vaal_boss
- `cat`: repoe_tag_details
- `src`: repoe_poe2/tag_details.json

```json
{"k":"delve_vaal_boss","n":"delve_vaal_boss","cat":"repoe_tag_details","src":"repoe_poe2/tag_details.json"}
```

### 100. delve_vaal_boss

- Match score: `35`
- `k`: 901
- `n`: delve_vaal_boss
- `cat`: repoe_tags
- `src`: repoe_poe2/tags.json

```json
{"k":"901","n":"delve_vaal_boss","cat":"repoe_tags","src":"repoe_poe2/tags.json","v":"delve_vaal_boss"}
```

### 101. elder_boss

- Match score: `35`
- `k`: elder_boss
- `n`: elder_boss
- `cat`: repoe_tag_details
- `src`: repoe_poe2/tag_details.json

```json
{"k":"elder_boss","n":"elder_boss","cat":"repoe_tag_details","src":"repoe_poe2/tag_details.json"}
```

### 102. elder_boss

- Match score: `35`
- `k`: 884
- `n`: elder_boss
- `cat`: repoe_tags
- `src`: repoe_poe2/tags.json

```json
{"k":"884","n":"elder_boss","cat":"repoe_tags","src":"repoe_poe2/tags.json","v":"elder_boss"}
```

### 103. elder_guardian_boss

- Match score: `35`
- `k`: elder_guardian_boss
- `n`: elder_guardian_boss
- `cat`: repoe_tag_details
- `src`: repoe_poe2/tag_details.json

```json
{"k":"elder_guardian_boss","n":"elder_guardian_boss","cat":"repoe_tag_details","src":"repoe_poe2/tag_details.json"}
```

### 104. elder_guardian_boss

- Match score: `35`
- `k`: 861
- `n`: elder_guardian_boss
- `cat`: repoe_tags
- `src`: repoe_poe2/tags.json

```json
{"k":"861","n":"elder_guardian_boss","cat":"repoe_tags","src":"repoe_poe2/tags.json","v":"elder_guardian_boss"}
```

### 105. elder_map_boss

- Match score: `35`
- `k`: elder_map_boss
- `n`: elder_map_boss
- `cat`: repoe_tag_details
- `src`: repoe_poe2/tag_details.json

```json
{"k":"elder_map_boss","n":"elder_map_boss","cat":"repoe_tag_details","src":"repoe_poe2/tag_details.json"}
```

### 106. elder_map_boss

- Match score: `35`
- `k`: 783
- `n`: elder_map_boss
- `cat`: repoe_tags
- `src`: repoe_poe2/tags.json

```json
{"k":"783","n":"elder_map_boss","cat":"repoe_tags","src":"repoe_poe2/tags.json","v":"elder_map_boss"}
```

### 107. eldritch_pinnacle_boss

- Match score: `35`
- `k`: eldritch_pinnacle_boss
- `n`: eldritch_pinnacle_boss
- `cat`: repoe_tag_details
- `src`: repoe_poe2/tag_details.json

```json
{"k":"eldritch_pinnacle_boss","n":"eldritch_pinnacle_boss","cat":"repoe_tag_details","src":"repoe_poe2/tag_details.json"}
```

### 108. eldritch_pinnacle_boss

- Match score: `35`
- `k`: 990
- `n`: eldritch_pinnacle_boss
- `cat`: repoe_tags
- `src`: repoe_poe2/tags.json

```json
{"k":"990","n":"eldritch_pinnacle_boss","cat":"repoe_tags","src":"repoe_poe2/tags.json","v":"eldritch_pinnacle_boss"}
```

### 109. Elemental Discharge

- Match score: `35`
- `k`: Metadata/Items/Gems/SkillGemTriggeredElementalDischargeOnConsumeIgnite
- `n`: Elemental Discharge
- `cat`: repoe_base_items
- `src`: repoe_poe2/base_items.json
- `tags`: ["gem","default"]
- `domain`: undefined

```json
{"k":"Metadata/Items/Gems/SkillGemTriggeredElementalDischargeOnConsumeIgnite","n":"Elemental Discharge","cat":"repoe_base_items","src":"repoe_poe2/base_items.json","item_class":"Active Skill Gem","tags":["gem","default"],"domain":"undefined"}
```

### 110. Elemental Discharge

- Match score: `35`
- `k`: Metadata/Items/Gems/SupportGemElementalDischarge
- `n`: Elemental Discharge
- `cat`: repoe_base_items
- `src`: repoe_poe2/base_items.json
- `tags`: ["support_gem","gem","default"]
- `domain`: undefined

```json
{"k":"Metadata/Items/Gems/SupportGemElementalDischarge","n":"Elemental Discharge","cat":"repoe_base_items","src":"repoe_poe2/base_items.json","item_class":"Support Skill Gem","tags":["support_gem","gem","default"],"domain":"undefined"}
```

### 111. elemental_damage

- Match score: `35`
- `k`: elemental_damage
- `n`: elemental_damage
- `cat`: repoe_tag_details
- `src`: repoe_poe2/tag_details.json

```json
{"k":"elemental_damage","n":"elemental_damage","cat":"repoe_tag_details","src":"repoe_poe2/tag_details.json"}
```

### 112. elemental_damage

- Match score: `35`
- `k`: 611
- `n`: elemental_damage
- `cat`: repoe_tags
- `src`: repoe_poe2/tags.json

```json
{"k":"611","n":"elemental_damage","cat":"repoe_tags","src":"repoe_poe2/tags.json","v":"elemental_damage"}
```

### 113. Embossed Boots

- Match score: `35`
- `k`: Metadata/Items/Armours/Boots/FourBootsDex3
- `n`: Embossed Boots
- `cat`: repoe_base_items
- `src`: repoe_poe2/base_items.json
- `tags`: ["dex_armour","maraketh_basetype","boots","armour","default"]
- `req`: {"dexterity":23,"intelligence":0,"level":16,"strength":0}
- `domain`: item

```json
{"k":"Metadata/Items/Armours/Boots/FourBootsDex3","n":"Embossed Boots","cat":"repoe_base_items","src":"repoe_poe2/base_items.json","item_class":"Boots","tags":["dex_armour","maraketh_basetype","boots","armour","default"],"req":{"dexterity":23,"intelligence":0,"level":16,"strength":0},"domain":"item"}
```

### 114. endurance_charge

- Match score: `35`
- `k`: endurance_charge
- `n`: endurance_charge
- `cat`: repoe_tag_details
- `src`: repoe_poe2/tag_details.json

```json
{"k":"endurance_charge","n":"endurance_charge","cat":"repoe_tag_details","src":"repoe_poe2/tag_details.json"}
```

### 115. endurance_charge

- Match score: `35`
- `k`: 581
- `n`: endurance_charge
- `cat`: repoe_tags
- `src`: repoe_poe2/tags.json

```json
{"k":"581","n":"endurance_charge","cat":"repoe_tags","src":"repoe_poe2/tags.json","v":"endurance_charge"}
```

### 116. Esh's Charged Breachstone

- Match score: `35`
- `k`: Metadata/Items/MapFragments/CurrencyBreachFragmentLightning2
- `n`: Esh's Charged Breachstone
- `cat`: repoe_base_items
- `src`: repoe_poe2/base_items.json
- `tags`: ["breachstone2","default"]
- `domain`: undefined

```json
{"k":"Metadata/Items/MapFragments/CurrencyBreachFragmentLightning2","n":"Esh's Charged Breachstone","cat":"repoe_base_items","src":"repoe_poe2/base_items.json","item_class":"Breachstone","tags":["breachstone2","default"],"domain":"undefined"}
```

### 117. frenzy_charge

- Match score: `35`
- `k`: frenzy_charge
- `n`: frenzy_charge
- `cat`: repoe_tag_details
- `src`: repoe_poe2/tag_details.json

```json
{"k":"frenzy_charge","n":"frenzy_charge","cat":"repoe_tag_details","src":"repoe_poe2/tag_details.json"}
```

### 118. frenzy_charge

- Match score: `35`
- `k`: 580
- `n`: frenzy_charge
- `cat`: repoe_tags
- `src`: repoe_poe2/tags.json

```json
{"k":"580","n":"frenzy_charge","cat":"repoe_tags","src":"repoe_poe2/tags.json","v":"frenzy_charge"}
```

### 119. goatman_boss_area

- Match score: `35`
- `k`: goatman_boss_area
- `n`: goatman_boss_area
- `cat`: repoe_tag_details
- `src`: repoe_poe2/tag_details.json

```json
{"k":"goatman_boss_area","n":"goatman_boss_area","cat":"repoe_tag_details","src":"repoe_poe2/tag_details.json"}
```

### 120. goatman_boss_area

- Match score: `35`
- `k`: 844
- `n`: goatman_boss_area
- `cat`: repoe_tags
- `src`: repoe_poe2/tags.json

```json
{"k":"844","n":"goatman_boss_area","cat":"repoe_tags","src":"repoe_poe2/tags.json","v":"goatman_boss_area"}
```

## Mods and affixes

- Source: `build_knowledge/compact/mod_index.json`
- Matches included: `120`

### 1. GlobalCriticalMultiplierWithNoFrenzyChargesUnique__1

- Match score: `140`
- `k`: GlobalCriticalMultiplierWithNoFrenzyChargesUnique__1
- `n`: GlobalCriticalMultiplierWithNoFrenzyChargesUnique__1
- `cat`: repoe_mods
- `src`: repoe_poe2/mods.json
- `lvl`: 1
- `gen`: unique
- `domain`: item
- `stats`: [{"id":"global_critical_strike_multiplier_+_while_you_have_no_frenzy_charges","max":50,"min":50}]

```json
{"k":"GlobalCriticalMultiplierWithNoFrenzyChargesUnique__1","n":"GlobalCriticalMultiplierWithNoFrenzyChargesUnique__1","cat":"repoe_mods","src":"repoe_poe2/mods.json","stats":[{"id":"global_critical_strike_multiplier_+_while_you_have_no_frenzy_charges","max":50,"min":50}],"domain":"item","gen":"unique","lvl":1}
```

### 2. ReducedExtraDamageFromCritsWithNoPowerChargesUnique__1

- Match score: `140`
- `k`: ReducedExtraDamageFromCritsWithNoPowerChargesUnique__1
- `n`: ReducedExtraDamageFromCritsWithNoPowerChargesUnique__1
- `cat`: repoe_mods
- `src`: repoe_poe2/mods.json
- `lvl`: 1
- `gen`: unique
- `domain`: item
- `stats`: [{"id":"extra_damage_taken_from_crit_while_no_power_charges_+%","max":-50,"min":-50}]

```json
{"k":"ReducedExtraDamageFromCritsWithNoPowerChargesUnique__1","n":"ReducedExtraDamageFromCritsWithNoPowerChargesUnique__1","cat":"repoe_mods","src":"repoe_poe2/mods.json","stats":[{"id":"extra_damage_taken_from_crit_while_no_power_charges_+%","max":-50,"min":-50}],"domain":"item","gen":"unique","lvl":1}
```

### 3. UniqueMutatedVaalCriticalStrikeMultiplierIfConsumedPowerChargeRecently

- Match score: `115`
- `k`: UniqueMutatedVaalCriticalStrikeMultiplierIfConsumedPowerChargeRecently
- `n`: UniqueMutatedVaalCriticalStrikeMultiplierIfConsumedPowerChargeRecently
- `cat`: repoe_mods
- `src`: repoe_poe2/mods.json
- `lvl`: 1
- `gen`: unique
- `domain`: item
- `stats`: [{"id":"critical_hit_damage_bonus_+%_if_consumed_power_charge_recently","max":60,"min":-60}]

```json
{"k":"UniqueMutatedVaalCriticalStrikeMultiplierIfConsumedPowerChargeRecently","n":"UniqueMutatedVaalCriticalStrikeMultiplierIfConsumedPowerChargeRecently","cat":"repoe_mods","src":"repoe_poe2/mods.json","stats":[{"id":"critical_hit_damage_bonus_+%_if_consumed_power_charge_recently","max":60,"min":-60}],"domain":"item","gen":"unique","lvl":1}
```

### 4. AdditionalCriticalStrikeChancePerPowerChargeUnique__1

- Match score: `105`
- `k`: AdditionalCriticalStrikeChancePerPowerChargeUnique__1
- `n`: AdditionalCriticalStrikeChancePerPowerChargeUnique__1
- `cat`: repoe_mods
- `src`: repoe_poe2/mods.json
- `lvl`: 1
- `gen`: unique
- `domain`: item
- `stats`: [{"id":"additional_critical_strike_chance_per_power_charge_permyriad","max":30,"min":30}]

```json
{"k":"AdditionalCriticalStrikeChancePerPowerChargeUnique__1","n":"AdditionalCriticalStrikeChancePerPowerChargeUnique__1","cat":"repoe_mods","src":"repoe_poe2/mods.json","stats":[{"id":"additional_critical_strike_chance_per_power_charge_permyriad","max":30,"min":30}],"domain":"item","gen":"unique","lvl":1}
```

### 5. BodyArmourImplicitReducedCriticalStrikeDamageTaken1

- Match score: `105`
- `k`: BodyArmourImplicitReducedCriticalStrikeDamageTaken1
- `n`: BodyArmourImplicitReducedCriticalStrikeDamageTaken1
- `cat`: repoe_mods
- `src`: repoe_poe2/mods.json
- `lvl`: 1
- `gen`: unique
- `domain`: item
- `stats`: [{"id":"base_self_critical_strike_multiplier_-%","max":25,"min":15}]

```json
{"k":"BodyArmourImplicitReducedCriticalStrikeDamageTaken1","n":"BodyArmourImplicitReducedCriticalStrikeDamageTaken1","cat":"repoe_mods","src":"repoe_poe2/mods.json","stats":[{"id":"base_self_critical_strike_multiplier_-%","max":25,"min":15}],"domain":"item","gen":"unique","lvl":1}
```

### 6. ChargeBonusCriticalStrikeChancePerEnduranceCharge

- Match score: `105`
- `k`: ChargeBonusCriticalStrikeChancePerEnduranceCharge
- `n`: ChargeBonusCriticalStrikeChancePerEnduranceCharge
- `cat`: repoe_mods
- `src`: repoe_poe2/mods.json
- `lvl`: 1
- `gen`: unique
- `domain`: item
- `stats`: [{"id":"critical_strike_chance_+%_per_endurance_charge","max":6,"min":6}]

```json
{"k":"ChargeBonusCriticalStrikeChancePerEnduranceCharge","n":"ChargeBonusCriticalStrikeChancePerEnduranceCharge","cat":"repoe_mods","src":"repoe_poe2/mods.json","stats":[{"id":"critical_strike_chance_+%_per_endurance_charge","max":6,"min":6}],"domain":"item","gen":"unique","lvl":1}
```

### 7. ChargeBonusCriticalStrikeChancePerFrenzyCharge

- Match score: `105`
- `k`: ChargeBonusCriticalStrikeChancePerFrenzyCharge
- `n`: ChargeBonusCriticalStrikeChancePerFrenzyCharge
- `cat`: repoe_mods
- `src`: repoe_poe2/mods.json
- `lvl`: 1
- `gen`: unique
- `domain`: item
- `stats`: [{"id":"critical_strike_chance_+%_per_frenzy_charge","max":6,"min":6}]

```json
{"k":"ChargeBonusCriticalStrikeChancePerFrenzyCharge","n":"ChargeBonusCriticalStrikeChancePerFrenzyCharge","cat":"repoe_mods","src":"repoe_poe2/mods.json","stats":[{"id":"critical_strike_chance_+%_per_frenzy_charge","max":6,"min":6}],"domain":"item","gen":"unique","lvl":1}
```

### 8. ChargeBonusCriticalStrikeMultiplierPerPowerCharge

- Match score: `105`
- `k`: ChargeBonusCriticalStrikeMultiplierPerPowerCharge
- `n`: ChargeBonusCriticalStrikeMultiplierPerPowerCharge
- `cat`: repoe_mods
- `src`: repoe_poe2/mods.json
- `lvl`: 1
- `gen`: unique
- `domain`: item
- `stats`: [{"id":"critical_strike_multiplier_+_per_power_charge","max":3,"min":3}]

```json
{"k":"ChargeBonusCriticalStrikeMultiplierPerPowerCharge","n":"ChargeBonusCriticalStrikeMultiplierPerPowerCharge","cat":"repoe_mods","src":"repoe_poe2/mods.json","stats":[{"id":"critical_strike_multiplier_+_per_power_charge","max":3,"min":3}],"domain":"item","gen":"unique","lvl":1}
```

### 9. ChargeBonusFlaskChargeOnCritFrenzyCharges

- Match score: `105`
- `k`: ChargeBonusFlaskChargeOnCritFrenzyCharges
- `n`: ChargeBonusFlaskChargeOnCritFrenzyCharges
- `cat`: repoe_mods
- `src`: repoe_poe2/mods.json
- `lvl`: 1
- `gen`: unique
- `domain`: item
- `stats`: [{"id":"gain_flask_charge_on_crit_chance_%_while_at_maximum_frenzy_charges","max":100,"min":100}]

```json
{"k":"ChargeBonusFlaskChargeOnCritFrenzyCharges","n":"ChargeBonusFlaskChargeOnCritFrenzyCharges","cat":"repoe_mods","src":"repoe_poe2/mods.json","stats":[{"id":"gain_flask_charge_on_crit_chance_%_while_at_maximum_frenzy_charges","max":100,"min":100}],"domain":"item","gen":"unique","lvl":1}
```

### 10. CriticalMultiplierPerPowerChargeUnique__1

- Match score: `105`
- `k`: CriticalMultiplierPerPowerChargeUnique__1
- `n`: CriticalMultiplierPerPowerChargeUnique__1
- `cat`: repoe_mods
- `src`: repoe_poe2/mods.json
- `lvl`: 1
- `gen`: unique
- `domain`: item
- `stats`: [{"id":"critical_strike_multiplier_+_per_power_charge","max":10,"min":6}]

```json
{"k":"CriticalMultiplierPerPowerChargeUnique__1","n":"CriticalMultiplierPerPowerChargeUnique__1","cat":"repoe_mods","src":"repoe_poe2/mods.json","stats":[{"id":"critical_strike_multiplier_+_per_power_charge","max":10,"min":6}],"domain":"item","gen":"unique","lvl":1}
```

### 11. CriticalStrikesDealIncreasedLightningDamageUnique__1

- Match score: `105`
- `k`: CriticalStrikesDealIncreasedLightningDamageUnique__1
- `n`: CriticalStrikesDealIncreasedLightningDamageUnique__1
- `cat`: repoe_mods
- `src`: repoe_poe2/mods.json
- `lvl`: 87
- `gen`: unique
- `domain`: item
- `stats`: [{"id":"lightning_damage_+%","max":50,"min":50}]

```json
{"k":"CriticalStrikesDealIncreasedLightningDamageUnique__1","n":"CriticalStrikesDealIncreasedLightningDamageUnique__1","cat":"repoe_mods","src":"repoe_poe2/mods.json","stats":[{"id":"lightning_damage_+%","max":50,"min":50}],"domain":"item","gen":"unique","lvl":87}
```

### 12. CriticalStrikesDealIncreasedLightningDamageUnique__1Royale_

- Match score: `105`
- `k`: CriticalStrikesDealIncreasedLightningDamageUnique__1Royale_
- `n`: CriticalStrikesDealIncreasedLightningDamageUnique__1Royale_
- `cat`: repoe_mods
- `src`: repoe_poe2/mods.json
- `lvl`: 87
- `gen`: unique
- `domain`: item
- `stats`: [{"id":"lightning_damage_+%","max":20,"min":20}]

```json
{"k":"CriticalStrikesDealIncreasedLightningDamageUnique__1Royale_","n":"CriticalStrikesDealIncreasedLightningDamageUnique__1Royale_","cat":"repoe_mods","src":"repoe_poe2/mods.json","stats":[{"id":"lightning_damage_+%","max":20,"min":20}],"domain":"item","gen":"unique","lvl":87}
```

### 13. CriticalStrikesDealNoDamageUnique__1

- Match score: `105`
- `k`: CriticalStrikesDealNoDamageUnique__1
- `n`: CriticalStrikesDealNoDamageUnique__1
- `cat`: repoe_mods
- `src`: repoe_poe2/mods.json
- `lvl`: 1
- `gen`: unique
- `domain`: item
- `stats`: [{"id":"critical_strikes_deal_no_damage","max":1,"min":1}]

```json
{"k":"CriticalStrikesDealNoDamageUnique__1","n":"CriticalStrikesDealNoDamageUnique__1","cat":"repoe_mods","src":"repoe_poe2/mods.json","stats":[{"id":"critical_strikes_deal_no_damage","max":1,"min":1}],"domain":"item","gen":"unique","lvl":1}
```

### 14. DamageTakenPerPowerChargeOnCritUnique__1

- Match score: `105`
- `k`: DamageTakenPerPowerChargeOnCritUnique__1
- `n`: DamageTakenPerPowerChargeOnCritUnique__1
- `cat`: repoe_mods
- `src`: repoe_poe2/mods.json
- `lvl`: 1
- `gen`: unique
- `domain`: item
- `stats`: [{"id":"dummy_stat_display_nothing","max":12000,"min":12000}]

```json
{"k":"DamageTakenPerPowerChargeOnCritUnique__1","n":"DamageTakenPerPowerChargeOnCritUnique__1","cat":"repoe_mods","src":"repoe_poe2/mods.json","stats":[{"id":"dummy_stat_display_nothing","max":12000,"min":12000}],"domain":"item","gen":"unique","lvl":1}
```

### 15. EssenceReducedCriticalDamageAgainstYou1

- Match score: `105`
- `k`: EssenceReducedCriticalDamageAgainstYou1
- `n`: EssenceReducedCriticalDamageAgainstYou1
- `cat`: pob_mod_item
- `src`: pob_data_poe2/ModItem.json

```json
{"k":"EssenceReducedCriticalDamageAgainstYou1","n":"EssenceReducedCriticalDamageAgainstYou1","cat":"pob_mod_item","src":"pob_data_poe2/ModItem.json","level":72}
```

### 16. FlaskChargesOnCritUniqueTwoHandAxe8

- Match score: `105`
- `k`: FlaskChargesOnCritUniqueTwoHandAxe8
- `n`: FlaskChargesOnCritUniqueTwoHandAxe8
- `cat`: repoe_mods
- `src`: repoe_poe2/mods.json
- `lvl`: 1
- `gen`: unique
- `domain`: item
- `stats`: [{"id":"recharge_flasks_on_crit","max":1,"min":1}]

```json
{"k":"FlaskChargesOnCritUniqueTwoHandAxe8","n":"FlaskChargesOnCritUniqueTwoHandAxe8","cat":"repoe_mods","src":"repoe_poe2/mods.json","stats":[{"id":"recharge_flasks_on_crit","max":1,"min":1}],"domain":"item","gen":"unique","lvl":1}
```

### 17. GainEnduranceChargeWhenCriticallyHit

- Match score: `105`
- `k`: GainEnduranceChargeWhenCriticallyHit
- `n`: GainEnduranceChargeWhenCriticallyHit
- `cat`: repoe_mods
- `src`: repoe_poe2/mods.json
- `lvl`: 1
- `gen`: unique
- `domain`: item
- `stats`: [{"id":"add_endurance_charge_on_enemy_critical_strike","max":1,"min":1}]

```json
{"k":"GainEnduranceChargeWhenCriticallyHit","n":"GainEnduranceChargeWhenCriticallyHit","cat":"repoe_mods","src":"repoe_poe2/mods.json","stats":[{"id":"add_endurance_charge_on_enemy_critical_strike","max":1,"min":1}],"domain":"item","gen":"unique","lvl":1}
```

### 18. GainFrenzyChargeOnCriticalHit

- Match score: `105`
- `k`: GainFrenzyChargeOnCriticalHit
- `n`: GainFrenzyChargeOnCriticalHit
- `cat`: repoe_mods
- `src`: repoe_poe2/mods.json
- `lvl`: 1
- `gen`: unique
- `domain`: item
- `stats`: [{"id":"add_frenzy_charge_on_critical_strike","max":1,"min":1}]

```json
{"k":"GainFrenzyChargeOnCriticalHit","n":"GainFrenzyChargeOnCriticalHit","cat":"repoe_mods","src":"repoe_poe2/mods.json","stats":[{"id":"add_frenzy_charge_on_critical_strike","max":1,"min":1}],"domain":"item","gen":"unique","lvl":1}
```

### 19. GladiatorBossEliteSharingEnduranceCharges

- Match score: `105`
- `k`: GladiatorBossEliteSharingEnduranceCharges
- `n`: GladiatorBossEliteSharingEnduranceCharges
- `cat`: repoe_mods
- `src`: repoe_poe2/mods.json
- `lvl`: 1
- `gen`: unique
- `domain`: monster
- `stats`: [{"id":"add_endurance_charge_on_skill_hit_%","max":100,"min":100},{"id":"monster_share_charges_with_pack","max":1,"min":1}]

```json
{"k":"GladiatorBossEliteSharingEnduranceCharges","n":"GladiatorBossEliteSharingEnduranceCharges","cat":"repoe_mods","src":"repoe_poe2/mods.json","stats":[{"id":"add_endurance_charge_on_skill_hit_%","max":100,"min":100},{"id":"monster_share_charges_with_pack","max":1,"min":1}],"domain":"monster","gen":"unique","lvl":1}
```

### 20. IncreasedDamageAtNoFrenzyChargesUnique__1

- Match score: `105`
- `k`: IncreasedDamageAtNoFrenzyChargesUnique__1
- `n`: IncreasedDamageAtNoFrenzyChargesUnique__1
- `cat`: repoe_mods
- `src`: repoe_poe2/mods.json
- `lvl`: 1
- `gen`: unique
- `domain`: item
- `stats`: [{"id":"damage_while_no_frenzy_charges_+%","max":80,"min":60}]

```json
{"k":"IncreasedDamageAtNoFrenzyChargesUnique__1","n":"IncreasedDamageAtNoFrenzyChargesUnique__1","cat":"repoe_mods","src":"repoe_poe2/mods.json","stats":[{"id":"damage_while_no_frenzy_charges_+%","max":80,"min":60}],"domain":"item","gen":"unique","lvl":1}
```

### 21. MapMonsterCriticalStrikesAndDamageDelve

- Match score: `105`
- `k`: MapMonsterCriticalStrikesAndDamageDelve
- `n`: MapMonsterCriticalStrikesAndDamageDelve
- `cat`: repoe_mods
- `src`: repoe_poe2/mods.json
- `lvl`: 1
- `gen`: delve_area
- `domain`: delve_area
- `stats`: [{"id":"map_item_drop_quantity_+%","max":16,"min":16},{"id":"map_item_drop_rarity_+%","max":9,"min":9},{"id":"map_pack_size_+%","max":6,"min":6},{"id":"map_monsters_critical_strike_chance_+%","max":150,"min":100},{"id":"map_monsters_critical_strike_multiplier_+","max":25,"min":20}]

```json
{"k":"MapMonsterCriticalStrikesAndDamageDelve","n":"MapMonsterCriticalStrikesAndDamageDelve","cat":"repoe_mods","src":"repoe_poe2/mods.json","stats":[{"id":"map_item_drop_quantity_+%","max":16,"min":16},{"id":"map_item_drop_rarity_+%","max":9,"min":9},{"id":"map_pack_size_+%","max":6,"min":6},{"id":"map_monsters_critical_strike_chance_+%","max":150,"min":100},{"id":"map_monsters_critical_strike_multiplier_+","max":25,"min":20}],"domain":"delve_area","gen":"delve_area","weights":[{"tag":"default","weight":1}],"lvl":1}
```

### 22. MapMonsterCriticalStrikesAndDamageDelve2

- Match score: `105`
- `k`: MapMonsterCriticalStrikesAndDamageDelve2
- `n`: MapMonsterCriticalStrikesAndDamageDelve2
- `cat`: repoe_mods
- `src`: repoe_poe2/mods.json
- `lvl`: 20
- `gen`: delve_area
- `domain`: delve_area
- `stats`: [{"id":"map_item_drop_quantity_+%","max":16,"min":16},{"id":"map_item_drop_rarity_+%","max":9,"min":9},{"id":"map_pack_size_+%","max":6,"min":6},{"id":"map_monsters_critical_strike_chance_+%","max":200,"min":151},{"id":"map_monsters_critical_strike_multiplier_+","max":30,"min":26}]

```json
{"k":"MapMonsterCriticalStrikesAndDamageDelve2","n":"MapMonsterCriticalStrikesAndDamageDelve2","cat":"repoe_mods","src":"repoe_poe2/mods.json","stats":[{"id":"map_item_drop_quantity_+%","max":16,"min":16},{"id":"map_item_drop_rarity_+%","max":9,"min":9},{"id":"map_pack_size_+%","max":6,"min":6},{"id":"map_monsters_critical_strike_chance_+%","max":200,"min":151},{"id":"map_monsters_critical_strike_multiplier_+","max":30,"min":26}],"domain":"delve_area","gen":"delve_area","weights":[{"tag":"default","weight":1}],"lvl":20}
```

### 23. MapMonsterCriticalStrikesAndDamageDelve3

- Match score: `105`
- `k`: MapMonsterCriticalStrikesAndDamageDelve3
- `n`: MapMonsterCriticalStrikesAndDamageDelve3
- `cat`: repoe_mods
- `src`: repoe_poe2/mods.json
- `lvl`: 52
- `gen`: delve_area
- `domain`: delve_area
- `stats`: [{"id":"map_item_drop_quantity_+%","max":16,"min":16},{"id":"map_item_drop_rarity_+%","max":9,"min":9},{"id":"map_pack_size_+%","max":6,"min":6},{"id":"map_monsters_critical_strike_chance_+%","max":250,"min":201},{"id":"map_monsters_critical_strike_multiplier_+","max":35,"min":31}]

```json
{"k":"MapMonsterCriticalStrikesAndDamageDelve3","n":"MapMonsterCriticalStrikesAndDamageDelve3","cat":"repoe_mods","src":"repoe_poe2/mods.json","stats":[{"id":"map_item_drop_quantity_+%","max":16,"min":16},{"id":"map_item_drop_rarity_+%","max":9,"min":9},{"id":"map_pack_size_+%","max":6,"min":6},{"id":"map_monsters_critical_strike_chance_+%","max":250,"min":201},{"id":"map_monsters_critical_strike_multiplier_+","max":35,"min":31}],"domain":"delve_area","gen":"delve_area","weights":[{"tag":"default","weight":1}],"lvl":52}
```

### 24. MapMonsterCriticalStrikesAndDamageDelve4

- Match score: `105`
- `k`: MapMonsterCriticalStrikesAndDamageDelve4
- `n`: MapMonsterCriticalStrikesAndDamageDelve4
- `cat`: repoe_mods
- `src`: repoe_poe2/mods.json
- `lvl`: 92
- `gen`: delve_area
- `domain`: delve_area
- `stats`: [{"id":"map_item_drop_quantity_+%","max":16,"min":16},{"id":"map_item_drop_rarity_+%","max":9,"min":9},{"id":"map_pack_size_+%","max":6,"min":6},{"id":"map_monsters_critical_strike_chance_+%","max":300,"min":251},{"id":"map_monsters_critical_strike_multiplier_+","max":40,"min":36}]

```json
{"k":"MapMonsterCriticalStrikesAndDamageDelve4","n":"MapMonsterCriticalStrikesAndDamageDelve4","cat":"repoe_mods","src":"repoe_poe2/mods.json","stats":[{"id":"map_item_drop_quantity_+%","max":16,"min":16},{"id":"map_item_drop_rarity_+%","max":9,"min":9},{"id":"map_pack_size_+%","max":6,"min":6},{"id":"map_monsters_critical_strike_chance_+%","max":300,"min":251},{"id":"map_monsters_critical_strike_multiplier_+","max":40,"min":36}],"domain":"delve_area","gen":"delve_area","weights":[{"tag":"default","weight":1}],"lvl":92}
```

### 25. MapMonsterCriticalStrikesAndDamageDelve5

- Match score: `105`
- `k`: MapMonsterCriticalStrikesAndDamageDelve5
- `n`: MapMonsterCriticalStrikesAndDamageDelve5
- `cat`: repoe_mods
- `src`: repoe_poe2/mods.json
- `lvl`: 173
- `gen`: delve_area
- `domain`: delve_area
- `stats`: [{"id":"map_item_drop_quantity_+%","max":16,"min":16},{"id":"map_item_drop_rarity_+%","max":9,"min":9},{"id":"map_pack_size_+%","max":6,"min":6},{"id":"map_monsters_critical_strike_chance_+%","max":400,"min":301},{"id":"map_monsters_critical_strike_multiplier_+","max":45,"min":41}]

```json
{"k":"MapMonsterCriticalStrikesAndDamageDelve5","n":"MapMonsterCriticalStrikesAndDamageDelve5","cat":"repoe_mods","src":"repoe_poe2/mods.json","stats":[{"id":"map_item_drop_quantity_+%","max":16,"min":16},{"id":"map_item_drop_rarity_+%","max":9,"min":9},{"id":"map_pack_size_+%","max":6,"min":6},{"id":"map_monsters_critical_strike_chance_+%","max":400,"min":301},{"id":"map_monsters_critical_strike_multiplier_+","max":45,"min":41}],"domain":"delve_area","gen":"delve_area","weights":[{"tag":"default","weight":1}],"lvl":173}
```

### 26. MapMonsterCriticalStrikesAndDamageLabyrinth1

- Match score: `105`
- `k`: MapMonsterCriticalStrikesAndDamageLabyrinth1
- `n`: MapMonsterCriticalStrikesAndDamageLabyrinth1
- `cat`: repoe_mods
- `src`: repoe_poe2/mods.json
- `lvl`: 1
- `gen`: unique
- `domain`: area
- `stats`: [{"id":"map_item_drop_quantity_+%","max":15,"min":15},{"id":"map_item_drop_rarity_+%","max":30,"min":30},{"id":"map_monsters_critical_strike_chance_+%","max":180,"min":180},{"id":"map_monsters_critical_strike_multiplier_+","max":33,"min":33}]

```json
{"k":"MapMonsterCriticalStrikesAndDamageLabyrinth1","n":"MapMonsterCriticalStrikesAndDamageLabyrinth1","cat":"repoe_mods","src":"repoe_poe2/mods.json","stats":[{"id":"map_item_drop_quantity_+%","max":15,"min":15},{"id":"map_item_drop_rarity_+%","max":30,"min":30},{"id":"map_monsters_critical_strike_chance_+%","max":180,"min":180},{"id":"map_monsters_critical_strike_multiplier_+","max":33,"min":33}],"domain":"area","gen":"unique","lvl":1}
```

### 27. MapMonsterCriticalStrikesAndDamageLabyrinth2

- Match score: `105`
- `k`: MapMonsterCriticalStrikesAndDamageLabyrinth2
- `n`: MapMonsterCriticalStrikesAndDamageLabyrinth2
- `cat`: repoe_mods
- `src`: repoe_poe2/mods.json
- `lvl`: 1
- `gen`: unique
- `domain`: area
- `stats`: [{"id":"map_item_drop_quantity_+%","max":15,"min":15},{"id":"map_item_drop_rarity_+%","max":30,"min":30},{"id":"map_monsters_critical_strike_chance_+%","max":280,"min":280},{"id":"map_monsters_critical_strike_multiplier_+","max":38,"min":38}]

```json
{"k":"MapMonsterCriticalStrikesAndDamageLabyrinth2","n":"MapMonsterCriticalStrikesAndDamageLabyrinth2","cat":"repoe_mods","src":"repoe_poe2/mods.json","stats":[{"id":"map_item_drop_quantity_+%","max":15,"min":15},{"id":"map_item_drop_rarity_+%","max":30,"min":30},{"id":"map_monsters_critical_strike_chance_+%","max":280,"min":280},{"id":"map_monsters_critical_strike_multiplier_+","max":38,"min":38}],"domain":"area","gen":"unique","lvl":1}
```

### 28. MapMonsterCriticalStrikesAndDamageLabyrinth3

- Match score: `105`
- `k`: MapMonsterCriticalStrikesAndDamageLabyrinth3
- `n`: MapMonsterCriticalStrikesAndDamageLabyrinth3
- `cat`: repoe_mods
- `src`: repoe_poe2/mods.json
- `lvl`: 1
- `gen`: unique
- `domain`: area
- `stats`: [{"id":"map_item_drop_quantity_+%","max":15,"min":15},{"id":"map_item_drop_rarity_+%","max":30,"min":30},{"id":"map_monsters_critical_strike_chance_+%","max":380,"min":380},{"id":"map_monsters_critical_strike_multiplier_+","max":43,"min":43}]

```json
{"k":"MapMonsterCriticalStrikesAndDamageLabyrinth3","n":"MapMonsterCriticalStrikesAndDamageLabyrinth3","cat":"repoe_mods","src":"repoe_poe2/mods.json","stats":[{"id":"map_item_drop_quantity_+%","max":15,"min":15},{"id":"map_item_drop_rarity_+%","max":30,"min":30},{"id":"map_monsters_critical_strike_chance_+%","max":380,"min":380},{"id":"map_monsters_critical_strike_multiplier_+","max":43,"min":43}],"domain":"area","gen":"unique","lvl":1}
```

### 29. MapMonsterCriticalStrikesAndDamagePathOfEndurance

- Match score: `105`
- `k`: MapMonsterCriticalStrikesAndDamagePathOfEndurance
- `n`: MapMonsterCriticalStrikesAndDamagePathOfEndurance
- `cat`: repoe_mods
- `src`: repoe_poe2/mods.json
- `lvl`: 1
- `gen`: unique
- `domain`: area
- `stats`: [{"id":"map_item_drop_quantity_+%","max":0,"min":0},{"id":"map_item_drop_rarity_+%","max":0,"min":0},{"id":"map_monsters_critical_strike_chance_+%","max":400,"min":400},{"id":"map_monsters_critical_strike_multiplier_+","max":45,"min":45}]

```json
{"k":"MapMonsterCriticalStrikesAndDamagePathOfEndurance","n":"MapMonsterCriticalStrikesAndDamagePathOfEndurance","cat":"repoe_mods","src":"repoe_poe2/mods.json","stats":[{"id":"map_item_drop_quantity_+%","max":0,"min":0},{"id":"map_item_drop_rarity_+%","max":0,"min":0},{"id":"map_monsters_critical_strike_chance_+%","max":400,"min":400},{"id":"map_monsters_critical_strike_multiplier_+","max":45,"min":45}],"domain":"area","gen":"unique","lvl":1}
```

### 30. MapMonsterCriticalStrikesAndDamageSynthesis2

- Match score: `105`
- `k`: MapMonsterCriticalStrikesAndDamageSynthesis2
- `n`: MapMonsterCriticalStrikesAndDamageSynthesis2
- `cat`: repoe_mods
- `src`: repoe_poe2/mods.json
- `lvl`: 49
- `gen`: synthesis_a
- `domain`: synthesis_a
- `stats`: [{"id":"map_item_drop_quantity_+%","max":16,"min":16},{"id":"map_item_drop_rarity_+%","max":9,"min":9},{"id":"map_pack_size_+%","max":6,"min":6},{"id":"map_monsters_critical_strike_chance_+%","max":200,"min":151},{"id":"map_monsters_critical_strike_multiplier_+","max":30,"min":26}]

```json
{"k":"MapMonsterCriticalStrikesAndDamageSynthesis2","n":"MapMonsterCriticalStrikesAndDamageSynthesis2","cat":"repoe_mods","src":"repoe_poe2/mods.json","stats":[{"id":"map_item_drop_quantity_+%","max":16,"min":16},{"id":"map_item_drop_rarity_+%","max":9,"min":9},{"id":"map_pack_size_+%","max":6,"min":6},{"id":"map_monsters_critical_strike_chance_+%","max":200,"min":151},{"id":"map_monsters_critical_strike_multiplier_+","max":30,"min":26}],"domain":"synthesis_a","gen":"synthesis_a","weights":[{"tag":"default","weight":1}],"lvl":49}
```

### 31. MapMonsterCriticalStrikesAndDamageSynthesis3

- Match score: `105`
- `k`: MapMonsterCriticalStrikesAndDamageSynthesis3
- `n`: MapMonsterCriticalStrikesAndDamageSynthesis3
- `cat`: repoe_mods
- `src`: repoe_poe2/mods.json
- `lvl`: 68
- `gen`: synthesis_a
- `domain`: synthesis_a
- `stats`: [{"id":"map_item_drop_quantity_+%","max":16,"min":16},{"id":"map_item_drop_rarity_+%","max":9,"min":9},{"id":"map_pack_size_+%","max":6,"min":6},{"id":"map_monsters_critical_strike_chance_+%","max":250,"min":201},{"id":"map_monsters_critical_strike_multiplier_+","max":35,"min":31}]

```json
{"k":"MapMonsterCriticalStrikesAndDamageSynthesis3","n":"MapMonsterCriticalStrikesAndDamageSynthesis3","cat":"repoe_mods","src":"repoe_poe2/mods.json","stats":[{"id":"map_item_drop_quantity_+%","max":16,"min":16},{"id":"map_item_drop_rarity_+%","max":9,"min":9},{"id":"map_pack_size_+%","max":6,"min":6},{"id":"map_monsters_critical_strike_chance_+%","max":250,"min":201},{"id":"map_monsters_critical_strike_multiplier_+","max":35,"min":31}],"domain":"synthesis_a","gen":"synthesis_a","weights":[{"tag":"default","weight":1}],"lvl":68}
```

### 32. MapMonsterCriticalStrikesAndDamageSynthesis4

- Match score: `105`
- `k`: MapMonsterCriticalStrikesAndDamageSynthesis4
- `n`: MapMonsterCriticalStrikesAndDamageSynthesis4
- `cat`: repoe_mods
- `src`: repoe_poe2/mods.json
- `lvl`: 73
- `gen`: synthesis_a
- `domain`: synthesis_a
- `stats`: [{"id":"map_item_drop_quantity_+%","max":16,"min":16},{"id":"map_item_drop_rarity_+%","max":9,"min":9},{"id":"map_pack_size_+%","max":6,"min":6},{"id":"map_monsters_critical_strike_chance_+%","max":300,"min":251},{"id":"map_monsters_critical_strike_multiplier_+","max":40,"min":36}]

```json
{"k":"MapMonsterCriticalStrikesAndDamageSynthesis4","n":"MapMonsterCriticalStrikesAndDamageSynthesis4","cat":"repoe_mods","src":"repoe_poe2/mods.json","stats":[{"id":"map_item_drop_quantity_+%","max":16,"min":16},{"id":"map_item_drop_rarity_+%","max":9,"min":9},{"id":"map_pack_size_+%","max":6,"min":6},{"id":"map_monsters_critical_strike_chance_+%","max":300,"min":251},{"id":"map_monsters_critical_strike_multiplier_+","max":40,"min":36}],"domain":"synthesis_a","gen":"synthesis_a","weights":[{"tag":"default","weight":1}],"lvl":73}
```

### 33. MapMonsterCriticalStrikesAndDamageSynthesis5

- Match score: `105`
- `k`: MapMonsterCriticalStrikesAndDamageSynthesis5
- `n`: MapMonsterCriticalStrikesAndDamageSynthesis5
- `cat`: repoe_mods
- `src`: repoe_poe2/mods.json
- `lvl`: 79
- `gen`: synthesis_a
- `domain`: synthesis_a
- `stats`: [{"id":"map_item_drop_quantity_+%","max":16,"min":16},{"id":"map_item_drop_rarity_+%","max":9,"min":9},{"id":"map_pack_size_+%","max":6,"min":6},{"id":"map_monsters_critical_strike_chance_+%","max":400,"min":301},{"id":"map_monsters_critical_strike_multiplier_+","max":45,"min":41}]

```json
{"k":"MapMonsterCriticalStrikesAndDamageSynthesis5","n":"MapMonsterCriticalStrikesAndDamageSynthesis5","cat":"repoe_mods","src":"repoe_poe2/mods.json","stats":[{"id":"map_item_drop_quantity_+%","max":16,"min":16},{"id":"map_item_drop_rarity_+%","max":9,"min":9},{"id":"map_pack_size_+%","max":6,"min":6},{"id":"map_monsters_critical_strike_chance_+%","max":400,"min":301},{"id":"map_monsters_critical_strike_multiplier_+","max":45,"min":41}],"domain":"synthesis_a","gen":"synthesis_a","weights":[{"tag":"default","weight":1}],"lvl":79}
```

### 34. MapMonsterCriticalStrikesAndDamageSynthesis_

- Match score: `105`
- `k`: MapMonsterCriticalStrikesAndDamageSynthesis_
- `n`: MapMonsterCriticalStrikesAndDamageSynthesis_
- `cat`: repoe_mods
- `src`: repoe_poe2/mods.json
- `lvl`: 1
- `gen`: synthesis_a
- `domain`: synthesis_a
- `stats`: [{"id":"map_item_drop_quantity_+%","max":16,"min":16},{"id":"map_item_drop_rarity_+%","max":9,"min":9},{"id":"map_pack_size_+%","max":6,"min":6},{"id":"map_monsters_critical_strike_chance_+%","max":150,"min":100},{"id":"map_monsters_critical_strike_multiplier_+","max":25,"min":20}]

```json
{"k":"MapMonsterCriticalStrikesAndDamageSynthesis_","n":"MapMonsterCriticalStrikesAndDamageSynthesis_","cat":"repoe_mods","src":"repoe_poe2/mods.json","stats":[{"id":"map_item_drop_quantity_+%","max":16,"min":16},{"id":"map_item_drop_rarity_+%","max":9,"min":9},{"id":"map_pack_size_+%","max":6,"min":6},{"id":"map_monsters_critical_strike_chance_+%","max":150,"min":100},{"id":"map_monsters_critical_strike_multiplier_+","max":25,"min":20}],"domain":"synthesis_a","gen":"synthesis_a","weights":[{"tag":"default","weight":1}],"lvl":1}
```

### 35. MapMonsterCriticalStrikesAndDamageUnique__1

- Match score: `105`
- `k`: MapMonsterCriticalStrikesAndDamageUnique__1
- `n`: MapMonsterCriticalStrikesAndDamageUnique__1
- `cat`: repoe_mods
- `src`: repoe_poe2/mods.json
- `lvl`: 1
- `gen`: unique
- `domain`: area
- `stats`: [{"id":"map_item_drop_quantity_+%","max":0,"min":0},{"id":"map_item_drop_rarity_+%","max":0,"min":0},{"id":"map_pack_size_+%","max":50,"min":50},{"id":"map_monsters_critical_strike_chance_+%","max":1000,"min":500},{"id":"map_monsters_critical_strike_multiplier_+","max":100,"min":60}]

```json
{"k":"MapMonsterCriticalStrikesAndDamageUnique__1","n":"MapMonsterCriticalStrikesAndDamageUnique__1","cat":"repoe_mods","src":"repoe_poe2/mods.json","stats":[{"id":"map_item_drop_quantity_+%","max":0,"min":0},{"id":"map_item_drop_rarity_+%","max":0,"min":0},{"id":"map_pack_size_+%","max":50,"min":50},{"id":"map_monsters_critical_strike_chance_+%","max":1000,"min":500},{"id":"map_monsters_critical_strike_multiplier_+","max":100,"min":60}],"domain":"area","gen":"unique","lvl":1}
```

### 36. NonCriticalDamageMultiplierUniqueHelmetInt7

- Match score: `105`
- `k`: NonCriticalDamageMultiplierUniqueHelmetInt7
- `n`: NonCriticalDamageMultiplierUniqueHelmetInt7
- `cat`: repoe_mods
- `src`: repoe_poe2/mods.json
- `lvl`: 1
- `gen`: unique
- `domain`: item
- `stats`: [{"id":"dummy_stat_display_nothing","max":0,"min":0}]

```json
{"k":"NonCriticalDamageMultiplierUniqueHelmetInt7","n":"NonCriticalDamageMultiplierUniqueHelmetInt7","cat":"repoe_mods","src":"repoe_poe2/mods.json","stats":[{"id":"dummy_stat_display_nothing","max":0,"min":0}],"domain":"item","gen":"unique","lvl":1}
```

### 37. NonCriticalStrikesDealNoDamageUnique__1

- Match score: `105`
- `k`: NonCriticalStrikesDealNoDamageUnique__1
- `n`: NonCriticalStrikesDealNoDamageUnique__1
- `cat`: repoe_mods
- `src`: repoe_poe2/mods.json
- `lvl`: 1
- `gen`: unique
- `domain`: item
- `stats`: [{"id":"non_critical_strikes_deal_no_damage","max":1,"min":1}]

```json
{"k":"NonCriticalStrikesDealNoDamageUnique__1","n":"NonCriticalStrikesDealNoDamageUnique__1","cat":"repoe_mods","src":"repoe_poe2/mods.json","stats":[{"id":"non_critical_strikes_deal_no_damage","max":1,"min":1}],"domain":"item","gen":"unique","lvl":1}
```

### 38. NonCriticalStrikesDealNoDamageUnique__2

- Match score: `105`
- `k`: NonCriticalStrikesDealNoDamageUnique__2
- `n`: NonCriticalStrikesDealNoDamageUnique__2
- `cat`: repoe_mods
- `src`: repoe_poe2/mods.json
- `lvl`: 1
- `gen`: unique
- `domain`: item
- `stats`: [{"id":"non_critical_strikes_deal_no_damage","max":1,"min":1}]

```json
{"k":"NonCriticalStrikesDealNoDamageUnique__2","n":"NonCriticalStrikesDealNoDamageUnique__2","cat":"repoe_mods","src":"repoe_poe2/mods.json","stats":[{"id":"non_critical_strikes_deal_no_damage","max":1,"min":1}],"domain":"item","gen":"unique","lvl":1}
```

### 39. PassageUniqueUlamanCriticalDamageBonus

- Match score: `105`
- `k`: PassageUniqueUlamanCriticalDamageBonus
- `n`: PassageUniqueUlamanCriticalDamageBonus
- `cat`: repoe_mods
- `src`: repoe_poe2/mods.json
- `lvl`: 1
- `gen`: unique
- `domain`: item
- `stats`: [{"id":"base_critical_strike_multiplier_+","max":25,"min":15}]

```json
{"k":"PassageUniqueUlamanCriticalDamageBonus","n":"PassageUniqueUlamanCriticalDamageBonus","cat":"repoe_mods","src":"repoe_poe2/mods.json","stats":[{"id":"base_critical_strike_multiplier_+","max":25,"min":15}],"domain":"item","gen":"unique","lvl":1}
```

### 40. SoulInfluenceReducedCriticalDamageAgainstYou

- Match score: `105`
- `k`: SoulInfluenceReducedCriticalDamageAgainstYou
- `n`: SoulInfluenceReducedCriticalDamageAgainstYou
- `cat`: pob_mod_item
- `src`: pob_data_poe2/ModItem.json

```json
{"k":"SoulInfluenceReducedCriticalDamageAgainstYou","n":"SoulInfluenceReducedCriticalDamageAgainstYou","cat":"pob_mod_item","src":"pob_data_poe2/ModItem.json","level":65}
```

### 41. TakeNoExtraDamageFromCriticalStrikesUnique__1

- Match score: `105`
- `k`: TakeNoExtraDamageFromCriticalStrikesUnique__1
- `n`: TakeNoExtraDamageFromCriticalStrikesUnique__1
- `cat`: repoe_mods
- `src`: repoe_poe2/mods.json
- `lvl`: 1
- `gen`: unique
- `domain`: item
- `stats`: [{"id":"self_take_no_extra_damage_from_critical_strikes","max":1,"min":1}]

```json
{"k":"TakeNoExtraDamageFromCriticalStrikesUnique__1","n":"TakeNoExtraDamageFromCriticalStrikesUnique__1","cat":"repoe_mods","src":"repoe_poe2/mods.json","stats":[{"id":"self_take_no_extra_damage_from_critical_strikes","max":1,"min":1}],"domain":"item","gen":"unique","lvl":1}
```

### 42. UniqueBowDamageFromLifeFlaskCharges1

- Match score: `105`
- `k`: UniqueBowDamageFromLifeFlaskCharges1
- `n`: UniqueBowDamageFromLifeFlaskCharges1
- `cat`: repoe_mods
- `src`: repoe_poe2/mods.json
- `lvl`: 1
- `gen`: unique
- `domain`: item
- `stats`: [{"id":"consume_%_of_maximum_life_flask_charges_on_bow_attack","max":10,"min":10},{"id":"bow_attacks_deal_added_physical_damage_equal_to_x%_of_life_flask_recovery_amount","max":10,"min":5}]

```json
{"k":"UniqueBowDamageFromLifeFlaskCharges1","n":"UniqueBowDamageFromLifeFlaskCharges1","cat":"repoe_mods","src":"repoe_poe2/mods.json","stats":[{"id":"consume_%_of_maximum_life_flask_charges_on_bow_attack","max":10,"min":10},{"id":"bow_attacks_deal_added_physical_damage_equal_to_x%_of_life_flask_recovery_amount","max":10,"min":5}],"domain":"item","gen":"unique","lvl":1}
```

### 43. UniqueConsumeManaFlaskChargesForChaosDamageOverTimeFinalOnSpellCast1

- Match score: `105`
- `k`: UniqueConsumeManaFlaskChargesForChaosDamageOverTimeFinalOnSpellCast1
- `n`: UniqueConsumeManaFlaskChargesForChaosDamageOverTimeFinalOnSpellCast1
- `cat`: repoe_mods
- `src`: repoe_poe2/mods.json
- `lvl`: 67
- `gen`: unique
- `domain`: item
- `stats`: [{"id":"consume_up_to_50%_mana_flask_charges_on_spell_cast_for_chaos_damage_over_time_+%_final_per_charge","max":2,"min":2},{"id":"feast_of_entropy_surge","max":1,"min":1}]

```json
{"k":"UniqueConsumeManaFlaskChargesForChaosDamageOverTimeFinalOnSpellCast1","n":"UniqueConsumeManaFlaskChargesForChaosDamageOverTimeFinalOnSpellCast1","cat":"repoe_mods","src":"repoe_poe2/mods.json","stats":[{"id":"consume_up_to_50%_mana_flask_charges_on_spell_cast_for_chaos_damage_over_time_+%_final_per_charge","max":2,"min":2},{"id":"feast_of_entropy_surge","max":1,"min":1}],"domain":"item","gen":"unique","lvl":67}
```

### 44. UniqueCriticalDamageBonusWhileShocked1

- Match score: `105`
- `k`: UniqueCriticalDamageBonusWhileShocked1
- `n`: UniqueCriticalDamageBonusWhileShocked1
- `cat`: repoe_mods
- `src`: repoe_poe2/mods.json
- `lvl`: 1
- `gen`: unique
- `domain`: item
- `stats`: [{"id":"critical_bonus_+%_final_while_shocked","max":25,"min":15}]

```json
{"k":"UniqueCriticalDamageBonusWhileShocked1","n":"UniqueCriticalDamageBonusWhileShocked1","cat":"repoe_mods","src":"repoe_poe2/mods.json","stats":[{"id":"critical_bonus_+%_final_while_shocked","max":25,"min":15}],"domain":"item","gen":"unique","lvl":1}
```

### 45. UniqueCriticalMultiplierPerPowerCharge1

- Match score: `105`
- `k`: UniqueCriticalMultiplierPerPowerCharge1
- `n`: UniqueCriticalMultiplierPerPowerCharge1
- `cat`: repoe_mods
- `src`: repoe_poe2/mods.json
- `lvl`: 1
- `gen`: unique
- `domain`: item
- `stats`: [{"id":"critical_strike_multiplier_+_per_power_charge","max":12,"min":12}]

```json
{"k":"UniqueCriticalMultiplierPerPowerCharge1","n":"UniqueCriticalMultiplierPerPowerCharge1","cat":"repoe_mods","src":"repoe_poe2/mods.json","stats":[{"id":"critical_strike_multiplier_+_per_power_charge","max":12,"min":12}],"domain":"item","gen":"unique","lvl":1}
```

### 46. UniqueHazardCriticalDamage1

- Match score: `105`
- `k`: UniqueHazardCriticalDamage1
- `n`: UniqueHazardCriticalDamage1
- `cat`: repoe_mods
- `src`: repoe_poe2/mods.json
- `lvl`: 1
- `gen`: unique
- `domain`: item
- `stats`: [{"id":"hazard_critical_strike_multiplier_+","max":50,"min":50}]

```json
{"k":"UniqueHazardCriticalDamage1","n":"UniqueHazardCriticalDamage1","cat":"repoe_mods","src":"repoe_poe2/mods.json","stats":[{"id":"hazard_critical_strike_multiplier_+","max":50,"min":50}],"domain":"item","gen":"unique","lvl":1}
```

### 47. UniqueMutatedVaalCastSpeedIfCriticalStrikeDealtRecently

- Match score: `105`
- `k`: UniqueMutatedVaalCastSpeedIfCriticalStrikeDealtRecently
- `n`: UniqueMutatedVaalCastSpeedIfCriticalStrikeDealtRecently
- `cat`: repoe_mods
- `src`: repoe_poe2/mods.json
- `lvl`: 1
- `gen`: unique
- `domain`: item
- `stats`: [{"id":"cast_speed_+%_if_have_crit_recently","max":15,"min":-15}]

```json
{"k":"UniqueMutatedVaalCastSpeedIfCriticalStrikeDealtRecently","n":"UniqueMutatedVaalCastSpeedIfCriticalStrikeDealtRecently","cat":"repoe_mods","src":"repoe_poe2/mods.json","stats":[{"id":"cast_speed_+%_if_have_crit_recently","max":15,"min":-15}],"domain":"item","gen":"unique","lvl":1}
```

### 48. UniqueReducedCriticalDamageTakenWhileChilled1

- Match score: `105`
- `k`: UniqueReducedCriticalDamageTakenWhileChilled1
- `n`: UniqueReducedCriticalDamageTakenWhileChilled1
- `cat`: repoe_mods
- `src`: repoe_poe2/mods.json
- `lvl`: 1
- `gen`: unique
- `domain`: item
- `stats`: [{"id":"enemy_hit_critical_strike_chance_+%_against_self_while_chilled","max":-35,"min":-50}]

```json
{"k":"UniqueReducedCriticalDamageTakenWhileChilled1","n":"UniqueReducedCriticalDamageTakenWhileChilled1","cat":"repoe_mods","src":"repoe_poe2/mods.json","stats":[{"id":"enemy_hit_critical_strike_chance_+%_against_self_while_chilled","max":-35,"min":-50}],"domain":"item","gen":"unique","lvl":1}
```

### 49. UniqueTakeNoExtraDamageFromCriticalStrikes1

- Match score: `105`
- `k`: UniqueTakeNoExtraDamageFromCriticalStrikes1
- `n`: UniqueTakeNoExtraDamageFromCriticalStrikes1
- `cat`: repoe_mods
- `src`: repoe_poe2/mods.json
- `lvl`: 1
- `gen`: unique
- `domain`: item
- `stats`: [{"id":"self_take_no_extra_damage_from_critical_strikes","max":1,"min":1}]

```json
{"k":"UniqueTakeNoExtraDamageFromCriticalStrikes1","n":"UniqueTakeNoExtraDamageFromCriticalStrikes1","cat":"repoe_mods","src":"repoe_poe2/mods.json","stats":[{"id":"self_take_no_extra_damage_from_critical_strikes","max":1,"min":1}],"domain":"item","gen":"unique","lvl":1}
```

### 50. BossMinionFlaskChargeIncrease100

- Match score: `80`
- `k`: BossMinionFlaskChargeIncrease100
- `n`: BossMinionFlaskChargeIncrease100
- `cat`: repoe_mods
- `src`: repoe_poe2/mods.json
- `lvl`: 1
- `gen`: unique
- `domain`: monster
- `stats`: [{"id":"monster_slain_flask_charges_granted_+%","max":100,"min":100}]

```json
{"k":"BossMinionFlaskChargeIncrease100","n":"BossMinionFlaskChargeIncrease100","cat":"repoe_mods","src":"repoe_poe2/mods.json","stats":[{"id":"monster_slain_flask_charges_granted_+%","max":100,"min":100}],"domain":"monster","gen":"unique","lvl":1}
```

### 51. BossMinionFlaskChargeIncrease150

- Match score: `80`
- `k`: BossMinionFlaskChargeIncrease150
- `n`: BossMinionFlaskChargeIncrease150
- `cat`: repoe_mods
- `src`: repoe_poe2/mods.json
- `lvl`: 1
- `gen`: unique
- `domain`: monster
- `stats`: [{"id":"monster_slain_flask_charges_granted_+%","max":150,"min":150}]

```json
{"k":"BossMinionFlaskChargeIncrease150","n":"BossMinionFlaskChargeIncrease150","cat":"repoe_mods","src":"repoe_poe2/mods.json","stats":[{"id":"monster_slain_flask_charges_granted_+%","max":150,"min":150}],"domain":"monster","gen":"unique","lvl":1}
```

### 52. BossMinionFlaskChargeIncrease200

- Match score: `80`
- `k`: BossMinionFlaskChargeIncrease200
- `n`: BossMinionFlaskChargeIncrease200
- `cat`: repoe_mods
- `src`: repoe_poe2/mods.json
- `lvl`: 1
- `gen`: unique
- `domain`: monster
- `stats`: [{"id":"monster_slain_flask_charges_granted_+%","max":200,"min":200}]

```json
{"k":"BossMinionFlaskChargeIncrease200","n":"BossMinionFlaskChargeIncrease200","cat":"repoe_mods","src":"repoe_poe2/mods.json","stats":[{"id":"monster_slain_flask_charges_granted_+%","max":200,"min":200}],"domain":"monster","gen":"unique","lvl":1}
```

### 53. BossMinionFlaskChargeIncrease250

- Match score: `80`
- `k`: BossMinionFlaskChargeIncrease250
- `n`: BossMinionFlaskChargeIncrease250
- `cat`: repoe_mods
- `src`: repoe_poe2/mods.json
- `lvl`: 1
- `gen`: unique
- `domain`: monster
- `stats`: [{"id":"monster_slain_flask_charges_granted_+%","max":250,"min":250}]

```json
{"k":"BossMinionFlaskChargeIncrease250","n":"BossMinionFlaskChargeIncrease250","cat":"repoe_mods","src":"repoe_poe2/mods.json","stats":[{"id":"monster_slain_flask_charges_granted_+%","max":250,"min":250}],"domain":"monster","gen":"unique","lvl":1}
```

### 54. BossMinionFlaskChargeIncrease300

- Match score: `80`
- `k`: BossMinionFlaskChargeIncrease300
- `n`: BossMinionFlaskChargeIncrease300
- `cat`: repoe_mods
- `src`: repoe_poe2/mods.json
- `lvl`: 1
- `gen`: unique
- `domain`: monster
- `stats`: [{"id":"monster_slain_flask_charges_granted_+%","max":300,"min":300}]

```json
{"k":"BossMinionFlaskChargeIncrease300","n":"BossMinionFlaskChargeIncrease300","cat":"repoe_mods","src":"repoe_poe2/mods.json","stats":[{"id":"monster_slain_flask_charges_granted_+%","max":300,"min":300}],"domain":"monster","gen":"unique","lvl":1}
```

### 55. BossMinionFlaskChargeIncrease350

- Match score: `80`
- `k`: BossMinionFlaskChargeIncrease350
- `n`: BossMinionFlaskChargeIncrease350
- `cat`: repoe_mods
- `src`: repoe_poe2/mods.json
- `lvl`: 1
- `gen`: unique
- `domain`: monster
- `stats`: [{"id":"monster_slain_flask_charges_granted_+%","max":350,"min":350}]

```json
{"k":"BossMinionFlaskChargeIncrease350","n":"BossMinionFlaskChargeIncrease350","cat":"repoe_mods","src":"repoe_poe2/mods.json","stats":[{"id":"monster_slain_flask_charges_granted_+%","max":350,"min":350}],"domain":"monster","gen":"unique","lvl":1}
```

### 56. BossMinionFlaskChargeIncrease400

- Match score: `80`
- `k`: BossMinionFlaskChargeIncrease400
- `n`: BossMinionFlaskChargeIncrease400
- `cat`: repoe_mods
- `src`: repoe_poe2/mods.json
- `lvl`: 1
- `gen`: unique
- `domain`: monster
- `stats`: [{"id":"monster_slain_flask_charges_granted_+%","max":400,"min":400}]

```json
{"k":"BossMinionFlaskChargeIncrease400","n":"BossMinionFlaskChargeIncrease400","cat":"repoe_mods","src":"repoe_poe2/mods.json","stats":[{"id":"monster_slain_flask_charges_granted_+%","max":400,"min":400}],"domain":"monster","gen":"unique","lvl":1}
```

### 57. BossMinionFlaskChargeIncrease50

- Match score: `80`
- `k`: BossMinionFlaskChargeIncrease50
- `n`: BossMinionFlaskChargeIncrease50
- `cat`: repoe_mods
- `src`: repoe_poe2/mods.json
- `lvl`: 1
- `gen`: unique
- `domain`: monster
- `stats`: [{"id":"monster_slain_flask_charges_granted_+%","max":50,"min":50}]

```json
{"k":"BossMinionFlaskChargeIncrease50","n":"BossMinionFlaskChargeIncrease50","cat":"repoe_mods","src":"repoe_poe2/mods.json","stats":[{"id":"monster_slain_flask_charges_granted_+%","max":50,"min":50}],"domain":"monster","gen":"unique","lvl":1}
```

### 58. ChargeBonusPowerChargeOnCrit

- Match score: `80`
- `k`: ChargeBonusPowerChargeOnCrit
- `n`: ChargeBonusPowerChargeOnCrit
- `cat`: repoe_mods
- `src`: repoe_poe2/mods.json
- `lvl`: 1
- `gen`: unique
- `domain`: item
- `stats`: [{"id":"add_power_charge_on_critical_strike_%","max":20,"min":20}]

```json
{"k":"ChargeBonusPowerChargeOnCrit","n":"ChargeBonusPowerChargeOnCrit","cat":"repoe_mods","src":"repoe_poe2/mods.json","stats":[{"id":"add_power_charge_on_critical_strike_%","max":20,"min":20}],"domain":"item","gen":"unique","lvl":1}
```

### 59. HandWrapsUniqueImpaleOnCriticalHit1

- Match score: `80`
- `k`: HandWrapsUniqueImpaleOnCriticalHit1
- `n`: HandWrapsUniqueImpaleOnCriticalHit1
- `cat`: repoe_mods
- `src`: repoe_poe2/mods.json
- `lvl`: 1
- `gen`: unique
- `domain`: item
- `stats`: [{"id":"deal_thorns_damage_on_melee_crit","max":1,"min":1}]

```json
{"k":"HandWrapsUniqueImpaleOnCriticalHit1","n":"HandWrapsUniqueImpaleOnCriticalHit1","cat":"repoe_mods","src":"repoe_poe2/mods.json","stats":[{"id":"deal_thorns_damage_on_melee_crit","max":1,"min":1}],"domain":"item","gen":"unique","lvl":1}
```

### 60. HandWrapsUniqueMutatedVaalPoisonDurationIfConsumedFrenzyChargeRecently

- Match score: `80`
- `k`: HandWrapsUniqueMutatedVaalPoisonDurationIfConsumedFrenzyChargeRecently
- `n`: HandWrapsUniqueMutatedVaalPoisonDurationIfConsumedFrenzyChargeRecently
- `cat`: repoe_mods
- `src`: repoe_poe2/mods.json
- `lvl`: 1
- `gen`: suffix
- `domain`: item
- `stats`: [{"id":"damage_+%_per_poison_up_to_75%","max":35,"min":20},{"id":"poison_reflected_to_self","max":1,"min":1}]

```json
{"k":"HandWrapsUniqueMutatedVaalPoisonDurationIfConsumedFrenzyChargeRecently","n":"HandWrapsUniqueMutatedVaalPoisonDurationIfConsumedFrenzyChargeRecently","cat":"repoe_mods","src":"repoe_poe2/mods.json","stats":[{"id":"damage_+%_per_poison_up_to_75%","max":35,"min":20},{"id":"poison_reflected_to_self","max":1,"min":1}],"domain":"item","gen":"suffix","weights":[{"tag":"default","weight":0}],"lvl":1}
```

### 61. HarvestAlternateWeaponQualityLocalCriticalStrikeChance__

- Match score: `80`
- `k`: HarvestAlternateWeaponQualityLocalCriticalStrikeChance__
- `n`: HarvestAlternateWeaponQualityLocalCriticalStrikeChance__
- `cat`: repoe_mods
- `src`: repoe_poe2/mods.json
- `lvl`: 1
- `gen`: unique
- `domain`: item
- `stats`: [{"id":"local_quality_does_not_increase_damage","max":1,"min":1},{"id":"local_critical_strike_chance_+%_per_4%_quality","max":1,"min":1}]

```json
{"k":"HarvestAlternateWeaponQualityLocalCriticalStrikeChance__","n":"HarvestAlternateWeaponQualityLocalCriticalStrikeChance__","cat":"repoe_mods","src":"repoe_poe2/mods.json","stats":[{"id":"local_quality_does_not_increase_damage","max":1,"min":1},{"id":"local_critical_strike_chance_+%_per_4%_quality","max":1,"min":1}],"domain":"item","gen":"unique","lvl":1}
```

### 62. PhysAddedAsChaosWithMaxPowerChargesUnique__1

- Match score: `80`
- `k`: PhysAddedAsChaosWithMaxPowerChargesUnique__1
- `n`: PhysAddedAsChaosWithMaxPowerChargesUnique__1
- `cat`: repoe_mods
- `src`: repoe_poe2/mods.json
- `lvl`: 1
- `gen`: unique
- `domain`: item
- `stats`: [{"id":"non_skill_base_physical_damage_%_to_gain_as_chaos_while_at_maximum_power_charges","max":12,"min":8}]

```json
{"k":"PhysAddedAsChaosWithMaxPowerChargesUnique__1","n":"PhysAddedAsChaosWithMaxPowerChargesUnique__1","cat":"repoe_mods","src":"repoe_poe2/mods.json","stats":[{"id":"non_skill_base_physical_damage_%_to_gain_as_chaos_while_at_maximum_power_charges","max":12,"min":8}],"domain":"item","gen":"unique","lvl":1}
```

### 63. TamedMonsterCritDamage

- Match score: `80`
- `k`: TamedMonsterCritDamage
- `n`: TamedMonsterCritDamage
- `cat`: repoe_mods
- `src`: repoe_poe2/mods.json
- `lvl`: 1
- `gen`: unique
- `domain`: monster
- `stats`: [{"id":"base_critical_strike_multiplier_+","max":150,"min":150}]

```json
{"k":"TamedMonsterCritDamage","n":"TamedMonsterCritDamage","cat":"repoe_mods","src":"repoe_poe2/mods.json","stats":[{"id":"base_critical_strike_multiplier_+","max":150,"min":150}],"domain":"monster","gen":"unique","weights":[{"tag":"default","weight":0}],"lvl":1}
```

### 64. UltimatumUniqueMapExtraCriticalRolls

- Match score: `80`
- `k`: UltimatumUniqueMapExtraCriticalRolls
- `n`: UltimatumUniqueMapExtraCriticalRolls
- `cat`: repoe_mods
- `src`: repoe_poe2/mods.json
- `lvl`: 1
- `gen`: unique
- `domain`: area
- `stats`: [{"id":"map_ultimatum_unique_map_boss_extra_critical_rolls","max":1,"min":1}]

```json
{"k":"UltimatumUniqueMapExtraCriticalRolls","n":"UltimatumUniqueMapExtraCriticalRolls","cat":"repoe_mods","src":"repoe_poe2/mods.json","stats":[{"id":"map_ultimatum_unique_map_boss_extra_critical_rolls","max":1,"min":1}],"domain":"area","gen":"unique","lvl":1}
```

### 65. UltimatumUniqueMapLoseCharges

- Match score: `80`
- `k`: UltimatumUniqueMapLoseCharges
- `n`: UltimatumUniqueMapLoseCharges
- `cat`: repoe_mods
- `src`: repoe_poe2/mods.json
- `lvl`: 1
- `gen`: unique
- `domain`: area
- `stats`: [{"id":"map_ultimatum_unique_map_boss_lose_charges","max":1,"min":1}]

```json
{"k":"UltimatumUniqueMapLoseCharges","n":"UltimatumUniqueMapLoseCharges","cat":"repoe_mods","src":"repoe_poe2/mods.json","stats":[{"id":"map_ultimatum_unique_map_boss_lose_charges","max":1,"min":1}],"domain":"area","gen":"unique","lvl":1}
```

### 66. UniqueChanceForSpellCriticalHitsToBeLucky1

- Match score: `80`
- `k`: UniqueChanceForSpellCriticalHitsToBeLucky1
- `n`: UniqueChanceForSpellCriticalHitsToBeLucky1
- `cat`: repoe_mods
- `src`: repoe_poe2/mods.json
- `lvl`: 1
- `gen`: unique
- `domain`: item
- `stats`: [{"id":"spell_critical_hit_chance_%_for_lucky_damage","max":30,"min":15}]

```json
{"k":"UniqueChanceForSpellCriticalHitsToBeLucky1","n":"UniqueChanceForSpellCriticalHitsToBeLucky1","cat":"repoe_mods","src":"repoe_poe2/mods.json","stats":[{"id":"spell_critical_hit_chance_%_for_lucky_damage","max":30,"min":15}],"domain":"item","gen":"unique","lvl":1}
```

### 67. UniqueLoseXEnduranceChargesWhenYouDeflect1

- Match score: `80`
- `k`: UniqueLoseXEnduranceChargesWhenYouDeflect1
- `n`: UniqueLoseXEnduranceChargesWhenYouDeflect1
- `cat`: repoe_mods
- `src`: repoe_poe2/mods.json
- `lvl`: 1
- `gen`: unique
- `domain`: item
- `stats`: [{"id":"lose_X_endurance_charges_when_damaged_by_deflected_hit","max":1,"min":1}]

```json
{"k":"UniqueLoseXEnduranceChargesWhenYouDeflect1","n":"UniqueLoseXEnduranceChargesWhenYouDeflect1","cat":"repoe_mods","src":"repoe_poe2/mods.json","stats":[{"id":"lose_X_endurance_charges_when_damaged_by_deflected_hit","max":1,"min":1}],"domain":"item","gen":"unique","lvl":1}
```

### 68. UniqueMutatedVaalMinionDamageAndCritPerLife1

- Match score: `80`
- `k`: UniqueMutatedVaalMinionDamageAndCritPerLife1
- `n`: UniqueMutatedVaalMinionDamageAndCritPerLife1
- `cat`: repoe_mods
- `src`: repoe_poe2/mods.json
- `lvl`: 1
- `gen`: unique
- `domain`: item
- `stats`: [{"id":"life_degeneration_%_per_minute_not_in_grace","max":240,"min":240},{"id":"minion_damage_+%_per_100_max_life","max":7,"min":7},{"id":"minion_critical_strike_chance_+%_per_100_max_life","max":2,"min":2}]

```json
{"k":"UniqueMutatedVaalMinionDamageAndCritPerLife1","n":"UniqueMutatedVaalMinionDamageAndCritPerLife1","cat":"repoe_mods","src":"repoe_poe2/mods.json","stats":[{"id":"life_degeneration_%_per_minute_not_in_grace","max":240,"min":240},{"id":"minion_damage_+%_per_100_max_life","max":7,"min":7},{"id":"minion_critical_strike_chance_+%_per_100_max_life","max":2,"min":2}],"domain":"item","gen":"unique","lvl":1}
```

### 69. UniqueNonChannellingSpellLifeCostCritAndDamagePerLife1

- Match score: `80`
- `k`: UniqueNonChannellingSpellLifeCostCritAndDamagePerLife1
- `n`: UniqueNonChannellingSpellLifeCostCritAndDamagePerLife1
- `cat`: repoe_mods
- `src`: repoe_poe2/mods.json
- `lvl`: 1
- `gen`: unique
- `domain`: item
- `stats`: [{"id":"base_life_cost_+_with_non_channelling_spells_%_maximum_life","max":6,"min":6},{"id":"spell_critical_strike_chance_+%_per_100_max_life_with_non_channelling_skills","max":1,"min":1},{"id":"spell_damage_+%_per_100_max_life_with_non_channelling_skills","max":7,"min":7},{"id":"rathpith_surge","max":1,"min":1}]

```json
{"k":"UniqueNonChannellingSpellLifeCostCritAndDamagePerLife1","n":"UniqueNonChannellingSpellLifeCostCritAndDamagePerLife1","cat":"repoe_mods","src":"repoe_poe2/mods.json","stats":[{"id":"base_life_cost_+_with_non_channelling_spells_%_maximum_life","max":6,"min":6},{"id":"spell_critical_strike_chance_+%_per_100_max_life_with_non_channelling_skills","max":1,"min":1},{"id":"spell_damage_+%_per_100_max_life_with_non_channelling_skills","max":7,"min":7},{"id":"rathpith_surge","max":1,"min":1}],"domain":"item","gen":"unique","lvl":1}
```

### 70. UniquePowerChargeOnCritChance1

- Match score: `80`
- `k`: UniquePowerChargeOnCritChance1
- `n`: UniquePowerChargeOnCritChance1
- `cat`: repoe_mods
- `src`: repoe_poe2/mods.json
- `lvl`: 1
- `gen`: unique
- `domain`: item
- `stats`: [{"id":"add_power_charge_on_critical_strike_%","max":25,"min":25}]

```json
{"k":"UniquePowerChargeOnCritChance1","n":"UniquePowerChargeOnCritChance1","cat":"repoe_mods","src":"repoe_poe2/mods.json","stats":[{"id":"add_power_charge_on_critical_strike_%","max":25,"min":25}],"domain":"item","gen":"unique","lvl":1}
```

### 71. UniqueReducedExtraDamageFromCritsPerSocketable1

- Match score: `80`
- `k`: UniqueReducedExtraDamageFromCritsPerSocketable1
- `n`: UniqueReducedExtraDamageFromCritsPerSocketable1
- `cat`: repoe_mods
- `src`: repoe_poe2/mods.json
- `lvl`: 1
- `gen`: unique
- `domain`: item
- `stats`: [{"id":"local_base_self_critical_strike_multiplier_-%_per_rune_or_soul_core","max":20,"min":15}]

```json
{"k":"UniqueReducedExtraDamageFromCritsPerSocketable1","n":"UniqueReducedExtraDamageFromCritsPerSocketable1","cat":"repoe_mods","src":"repoe_poe2/mods.json","stats":[{"id":"local_base_self_critical_strike_multiplier_-%_per_rune_or_soul_core","max":20,"min":15}],"domain":"item","gen":"unique","lvl":1}
```

### 72. AccuracyRatingWithMaxFrenzyChargesUnique__1

- Match score: `70`
- `k`: AccuracyRatingWithMaxFrenzyChargesUnique__1
- `n`: AccuracyRatingWithMaxFrenzyChargesUnique__1
- `cat`: repoe_mods
- `src`: repoe_poe2/mods.json
- `lvl`: 1
- `gen`: unique
- `domain`: item
- `stats`: [{"id":"accuracy_rating_while_at_maximum_frenzy_charges","max":500,"min":400}]

```json
{"k":"AccuracyRatingWithMaxFrenzyChargesUnique__1","n":"AccuracyRatingWithMaxFrenzyChargesUnique__1","cat":"repoe_mods","src":"repoe_poe2/mods.json","stats":[{"id":"accuracy_rating_while_at_maximum_frenzy_charges","max":500,"min":400}],"domain":"item","gen":"unique","lvl":1}
```

### 73. AddedColdDamagePerFrenzyChargeEssence1

- Match score: `70`
- `k`: AddedColdDamagePerFrenzyChargeEssence1
- `n`: AddedColdDamagePerFrenzyChargeEssence1
- `cat`: pob_mod_item
- `src`: pob_data_poe2/ModItem.json

```json
{"k":"AddedColdDamagePerFrenzyChargeEssence1","n":"AddedColdDamagePerFrenzyChargeEssence1","cat":"pob_mod_item","src":"pob_data_poe2/ModItem.json","level":63}
```

### 74. AddedColdDamagePerFrenzyChargeEssenceQuiver1

- Match score: `70`
- `k`: AddedColdDamagePerFrenzyChargeEssenceQuiver1
- `n`: AddedColdDamagePerFrenzyChargeEssenceQuiver1
- `cat`: pob_mod_item
- `src`: pob_data_poe2/ModItem.json

```json
{"k":"AddedColdDamagePerFrenzyChargeEssenceQuiver1","n":"AddedColdDamagePerFrenzyChargeEssenceQuiver1","cat":"pob_mod_item","src":"pob_data_poe2/ModItem.json","level":63}
```

### 75. AddedColdDamagePerFrenzyChargeUnique__1

- Match score: `70`
- `k`: AddedColdDamagePerFrenzyChargeUnique__1
- `n`: AddedColdDamagePerFrenzyChargeUnique__1
- `cat`: repoe_mods
- `src`: repoe_poe2/mods.json
- `lvl`: 1
- `gen`: unique
- `domain`: item
- `stats`: [{"id":"minimum_added_cold_damage_per_frenzy_charge","max":12,"min":12},{"id":"maximum_added_cold_damage_per_frenzy_charge","max":14,"min":14}]

```json
{"k":"AddedColdDamagePerFrenzyChargeUnique__1","n":"AddedColdDamagePerFrenzyChargeUnique__1","cat":"repoe_mods","src":"repoe_poe2/mods.json","stats":[{"id":"minimum_added_cold_damage_per_frenzy_charge","max":12,"min":12},{"id":"maximum_added_cold_damage_per_frenzy_charge","max":14,"min":14}],"domain":"item","gen":"unique","lvl":1}
```

### 76. AddedColdDamagePerPowerChargeUnique__1

- Match score: `70`
- `k`: AddedColdDamagePerPowerChargeUnique__1
- `n`: AddedColdDamagePerPowerChargeUnique__1
- `cat`: repoe_mods
- `src`: repoe_poe2/mods.json
- `lvl`: 1
- `gen`: unique
- `domain`: item
- `stats`: [{"id":"spell_minimum_added_cold_damage_per_power_charge","max":10,"min":10},{"id":"spell_maximum_added_cold_damage_per_power_charge","max":20,"min":20}]

```json
{"k":"AddedColdDamagePerPowerChargeUnique__1","n":"AddedColdDamagePerPowerChargeUnique__1","cat":"repoe_mods","src":"repoe_poe2/mods.json","stats":[{"id":"spell_minimum_added_cold_damage_per_power_charge","max":10,"min":10},{"id":"spell_maximum_added_cold_damage_per_power_charge","max":20,"min":20}],"domain":"item","gen":"unique","lvl":1}
```

### 77. AddedColdDamagePerPowerChargeUnique__2

- Match score: `70`
- `k`: AddedColdDamagePerPowerChargeUnique__2
- `n`: AddedColdDamagePerPowerChargeUnique__2
- `cat`: repoe_mods
- `src`: repoe_poe2/mods.json
- `lvl`: 1
- `gen`: unique
- `domain`: item
- `stats`: [{"id":"spell_minimum_added_cold_damage_per_power_charge","max":50,"min":50},{"id":"spell_maximum_added_cold_damage_per_power_charge","max":70,"min":70}]

```json
{"k":"AddedColdDamagePerPowerChargeUnique__2","n":"AddedColdDamagePerPowerChargeUnique__2","cat":"repoe_mods","src":"repoe_poe2/mods.json","stats":[{"id":"spell_minimum_added_cold_damage_per_power_charge","max":50,"min":50},{"id":"spell_maximum_added_cold_damage_per_power_charge","max":70,"min":70}],"domain":"item","gen":"unique","lvl":1}
```

### 78. AddedLightningDamagePerPowerChargeUnique__1

- Match score: `70`
- `k`: AddedLightningDamagePerPowerChargeUnique__1
- `n`: AddedLightningDamagePerPowerChargeUnique__1
- `cat`: repoe_mods
- `src`: repoe_poe2/mods.json
- `lvl`: 1
- `gen`: unique
- `domain`: item
- `stats`: [{"id":"minimum_added_lightning_damage_to_spells_per_power_charge","max":3,"min":3},{"id":"maximum_added_lightning_damage_to_spells_per_power_charge","max":9,"min":9}]

```json
{"k":"AddedLightningDamagePerPowerChargeUnique__1","n":"AddedLightningDamagePerPowerChargeUnique__1","cat":"repoe_mods","src":"repoe_poe2/mods.json","stats":[{"id":"minimum_added_lightning_damage_to_spells_per_power_charge","max":3,"min":3},{"id":"maximum_added_lightning_damage_to_spells_per_power_charge","max":9,"min":9}],"domain":"item","gen":"unique","lvl":1}
```

### 79. AddedPhysicalDamagePerEnduranceChargeUnique__1

- Match score: `70`
- `k`: AddedPhysicalDamagePerEnduranceChargeUnique__1
- `n`: AddedPhysicalDamagePerEnduranceChargeUnique__1
- `cat`: repoe_mods
- `src`: repoe_poe2/mods.json
- `lvl`: 1
- `gen`: unique
- `domain`: item
- `stats`: [{"id":"minimum_added_physical_damage_per_endurance_charge","max":5,"min":5},{"id":"maximum_added_physical_damage_per_endurance_charge","max":8,"min":8}]

```json
{"k":"AddedPhysicalDamagePerEnduranceChargeUnique__1","n":"AddedPhysicalDamagePerEnduranceChargeUnique__1","cat":"repoe_mods","src":"repoe_poe2/mods.json","stats":[{"id":"minimum_added_physical_damage_per_endurance_charge","max":5,"min":5},{"id":"maximum_added_physical_damage_per_endurance_charge","max":8,"min":8}],"domain":"item","gen":"unique","lvl":1}
```

### 80. AdditionalChainWhileAtMaxFrenzyChargesUnique___1

- Match score: `70`
- `k`: AdditionalChainWhileAtMaxFrenzyChargesUnique___1
- `n`: AdditionalChainWhileAtMaxFrenzyChargesUnique___1
- `cat`: repoe_mods
- `src`: repoe_poe2/mods.json
- `lvl`: 1
- `gen`: unique
- `domain`: item
- `stats`: [{"id":"num_of_additional_chains_at_max_frenzy_charges","max":1,"min":1}]

```json
{"k":"AdditionalChainWhileAtMaxFrenzyChargesUnique___1","n":"AdditionalChainWhileAtMaxFrenzyChargesUnique___1","cat":"repoe_mods","src":"repoe_poe2/mods.json","stats":[{"id":"num_of_additional_chains_at_max_frenzy_charges","max":1,"min":1}],"domain":"item","gen":"unique","lvl":1}
```

### 81. AdditionalPhysicalDamageReductionPerSiphoningChargeUnique__1

- Match score: `70`
- `k`: AdditionalPhysicalDamageReductionPerSiphoningChargeUnique__1
- `n`: AdditionalPhysicalDamageReductionPerSiphoningChargeUnique__1
- `cat`: repoe_mods
- `src`: repoe_poe2/mods.json
- `lvl`: 1
- `gen`: unique
- `domain`: item
- `stats`: [{"id":"dummy_stat_display_nothing","max":1,"min":1}]

```json
{"k":"AdditionalPhysicalDamageReductionPerSiphoningChargeUnique__1","n":"AdditionalPhysicalDamageReductionPerSiphoningChargeUnique__1","cat":"repoe_mods","src":"repoe_poe2/mods.json","stats":[{"id":"dummy_stat_display_nothing","max":1,"min":1}],"domain":"item","gen":"unique","lvl":1}
```

### 82. AlloyCastSpeedDamageAsExtraColdHybrid1

- Match score: `70`
- `k`: AlloyCastSpeedDamageAsExtraColdHybrid1
- `n`: AlloyCastSpeedDamageAsExtraColdHybrid1
- `cat`: pob_mod_item
- `src`: pob_data_poe2/ModItem.json

```json
{"k":"AlloyCastSpeedDamageAsExtraColdHybrid1","n":"AlloyCastSpeedDamageAsExtraColdHybrid1","cat":"pob_mod_item","src":"pob_data_poe2/ModItem.json","level":65}
```

### 83. AlloyCastSpeedDamageAsExtraColdHybridOneHand1

- Match score: `70`
- `k`: AlloyCastSpeedDamageAsExtraColdHybridOneHand1
- `n`: AlloyCastSpeedDamageAsExtraColdHybridOneHand1
- `cat`: pob_mod_item
- `src`: pob_data_poe2/ModItem.json

```json
{"k":"AlloyCastSpeedDamageAsExtraColdHybridOneHand1","n":"AlloyCastSpeedDamageAsExtraColdHybridOneHand1","cat":"pob_mod_item","src":"pob_data_poe2/ModItem.json","level":65}
```

### 84. AlloyFlaskChargesPerSecond1

- Match score: `70`
- `k`: AlloyFlaskChargesPerSecond1
- `n`: AlloyFlaskChargesPerSecond1
- `cat`: pob_mod_item
- `src`: pob_data_poe2/ModItem.json

```json
{"k":"AlloyFlaskChargesPerSecond1","n":"AlloyFlaskChargesPerSecond1","cat":"pob_mod_item","src":"pob_data_poe2/ModItem.json","level":45}
```

### 85. AssassinCoinPrefixCriticalStrikeChance1

- Match score: `70`
- `k`: AssassinCoinPrefixCriticalStrikeChance1
- `n`: AssassinCoinPrefixCriticalStrikeChance1
- `cat`: repoe_mods
- `src`: repoe_poe2/mods.json
- `lvl`: 1
- `gen`: prefix
- `domain`: assassin_coin
- `stats`: [{"id":"critical_strike_chance_+%","max":12,"min":6}]

```json
{"k":"AssassinCoinPrefixCriticalStrikeChance1","n":"AssassinCoinPrefixCriticalStrikeChance1","cat":"repoe_mods","src":"repoe_poe2/mods.json","stats":[{"id":"critical_strike_chance_+%","max":12,"min":6}],"domain":"assassin_coin","gen":"prefix","weights":[{"tag":"default","weight":1}],"lvl":1}
```

### 86. AssassinCoinPrefixCriticalStrikeChance2

- Match score: `70`
- `k`: AssassinCoinPrefixCriticalStrikeChance2
- `n`: AssassinCoinPrefixCriticalStrikeChance2
- `cat`: repoe_mods
- `src`: repoe_poe2/mods.json
- `lvl`: 1
- `gen`: prefix
- `domain`: assassin_coin
- `stats`: [{"id":"critical_strike_chance_+%","max":20,"min":10}]

```json
{"k":"AssassinCoinPrefixCriticalStrikeChance2","n":"AssassinCoinPrefixCriticalStrikeChance2","cat":"repoe_mods","src":"repoe_poe2/mods.json","stats":[{"id":"critical_strike_chance_+%","max":20,"min":10}],"domain":"assassin_coin","gen":"prefix","weights":[{"tag":"default","weight":1}],"lvl":1}
```

### 87. AssassinCoinPrefixCriticalStrikeMultiplier1

- Match score: `70`
- `k`: AssassinCoinPrefixCriticalStrikeMultiplier1
- `n`: AssassinCoinPrefixCriticalStrikeMultiplier1
- `cat`: repoe_mods
- `src`: repoe_poe2/mods.json
- `lvl`: 1
- `gen`: prefix
- `domain`: assassin_coin
- `stats`: [{"id":"base_critical_strike_multiplier_+","max":20,"min":12}]

```json
{"k":"AssassinCoinPrefixCriticalStrikeMultiplier1","n":"AssassinCoinPrefixCriticalStrikeMultiplier1","cat":"repoe_mods","src":"repoe_poe2/mods.json","stats":[{"id":"base_critical_strike_multiplier_+","max":20,"min":12}],"domain":"assassin_coin","gen":"prefix","weights":[{"tag":"default","weight":1}],"lvl":1}
```

### 88. AssassinCoinPrefixCriticalStrikeMultiplier2

- Match score: `70`
- `k`: AssassinCoinPrefixCriticalStrikeMultiplier2
- `n`: AssassinCoinPrefixCriticalStrikeMultiplier2
- `cat`: repoe_mods
- `src`: repoe_poe2/mods.json
- `lvl`: 1
- `gen`: prefix
- `domain`: assassin_coin
- `stats`: [{"id":"base_critical_strike_multiplier_+","max":28,"min":18}]

```json
{"k":"AssassinCoinPrefixCriticalStrikeMultiplier2","n":"AssassinCoinPrefixCriticalStrikeMultiplier2","cat":"repoe_mods","src":"repoe_poe2/mods.json","stats":[{"id":"base_critical_strike_multiplier_+","max":28,"min":18}],"domain":"assassin_coin","gen":"prefix","weights":[{"tag":"default","weight":1}],"lvl":1}
```

### 89. AttackAndCastSpeedPerFrenzyChargeUniqueBootsDex4

- Match score: `70`
- `k`: AttackAndCastSpeedPerFrenzyChargeUniqueBootsDex4
- `n`: AttackAndCastSpeedPerFrenzyChargeUniqueBootsDex4
- `cat`: repoe_mods
- `src`: repoe_poe2/mods.json
- `lvl`: 1
- `gen`: unique
- `domain`: item
- `stats`: [{"id":"attack_and_cast_speed_+%_per_frenzy_charge","max":-4,"min":-4}]

```json
{"k":"AttackAndCastSpeedPerFrenzyChargeUniqueBootsDex4","n":"AttackAndCastSpeedPerFrenzyChargeUniqueBootsDex4","cat":"repoe_mods","src":"repoe_poe2/mods.json","stats":[{"id":"attack_and_cast_speed_+%_per_frenzy_charge","max":-4,"min":-4}],"domain":"item","gen":"unique","lvl":1}
```

### 90. AttackCriticalStrikeChance1

- Match score: `70`
- `k`: AttackCriticalStrikeChance1
- `n`: AttackCriticalStrikeChance1
- `cat`: pob_mod_item
- `src`: pob_data_poe2/ModItem.json

```json
{"k":"AttackCriticalStrikeChance1","n":"AttackCriticalStrikeChance1","cat":"pob_mod_item","src":"pob_data_poe2/ModItem.json","level":5}
```

### 91. AttackCriticalStrikeChance2

- Match score: `70`
- `k`: AttackCriticalStrikeChance2
- `n`: AttackCriticalStrikeChance2
- `cat`: pob_mod_item
- `src`: pob_data_poe2/ModItem.json

```json
{"k":"AttackCriticalStrikeChance2","n":"AttackCriticalStrikeChance2","cat":"pob_mod_item","src":"pob_data_poe2/ModItem.json","level":20}
```

### 92. AttackCriticalStrikeChance3

- Match score: `70`
- `k`: AttackCriticalStrikeChance3
- `n`: AttackCriticalStrikeChance3
- `cat`: pob_mod_item
- `src`: pob_data_poe2/ModItem.json

```json
{"k":"AttackCriticalStrikeChance3","n":"AttackCriticalStrikeChance3","cat":"pob_mod_item","src":"pob_data_poe2/ModItem.json","level":30}
```

### 93. AttackCriticalStrikeChance4

- Match score: `70`
- `k`: AttackCriticalStrikeChance4
- `n`: AttackCriticalStrikeChance4
- `cat`: pob_mod_item
- `src`: pob_data_poe2/ModItem.json

```json
{"k":"AttackCriticalStrikeChance4","n":"AttackCriticalStrikeChance4","cat":"pob_mod_item","src":"pob_data_poe2/ModItem.json","level":44}
```

### 94. AttackCriticalStrikeChance5

- Match score: `70`
- `k`: AttackCriticalStrikeChance5
- `n`: AttackCriticalStrikeChance5
- `cat`: pob_mod_item
- `src`: pob_data_poe2/ModItem.json

```json
{"k":"AttackCriticalStrikeChance5","n":"AttackCriticalStrikeChance5","cat":"pob_mod_item","src":"pob_data_poe2/ModItem.json","level":58}
```

### 95. AttackCriticalStrikeChance6

- Match score: `70`
- `k`: AttackCriticalStrikeChance6
- `n`: AttackCriticalStrikeChance6
- `cat`: pob_mod_item
- `src`: pob_data_poe2/ModItem.json

```json
{"k":"AttackCriticalStrikeChance6","n":"AttackCriticalStrikeChance6","cat":"pob_mod_item","src":"pob_data_poe2/ModItem.json","level":72}
```

### 96. AttackCriticalStrikeMultiplier1

- Match score: `70`
- `k`: AttackCriticalStrikeMultiplier1
- `n`: AttackCriticalStrikeMultiplier1
- `cat`: pob_mod_item
- `src`: pob_data_poe2/ModItem.json

```json
{"k":"AttackCriticalStrikeMultiplier1","n":"AttackCriticalStrikeMultiplier1","cat":"pob_mod_item","src":"pob_data_poe2/ModItem.json","level":8}
```

### 97. AttackCriticalStrikeMultiplier2

- Match score: `70`
- `k`: AttackCriticalStrikeMultiplier2
- `n`: AttackCriticalStrikeMultiplier2
- `cat`: pob_mod_item
- `src`: pob_data_poe2/ModItem.json

```json
{"k":"AttackCriticalStrikeMultiplier2","n":"AttackCriticalStrikeMultiplier2","cat":"pob_mod_item","src":"pob_data_poe2/ModItem.json","level":21}
```

### 98. AttackCriticalStrikeMultiplier3

- Match score: `70`
- `k`: AttackCriticalStrikeMultiplier3
- `n`: AttackCriticalStrikeMultiplier3
- `cat`: pob_mod_item
- `src`: pob_data_poe2/ModItem.json

```json
{"k":"AttackCriticalStrikeMultiplier3","n":"AttackCriticalStrikeMultiplier3","cat":"pob_mod_item","src":"pob_data_poe2/ModItem.json","level":31}
```

### 99. AttackCriticalStrikeMultiplier4

- Match score: `70`
- `k`: AttackCriticalStrikeMultiplier4
- `n`: AttackCriticalStrikeMultiplier4
- `cat`: pob_mod_item
- `src`: pob_data_poe2/ModItem.json

```json
{"k":"AttackCriticalStrikeMultiplier4","n":"AttackCriticalStrikeMultiplier4","cat":"pob_mod_item","src":"pob_data_poe2/ModItem.json","level":45}
```

### 100. AttackCriticalStrikeMultiplier5

- Match score: `70`
- `k`: AttackCriticalStrikeMultiplier5
- `n`: AttackCriticalStrikeMultiplier5
- `cat`: pob_mod_item
- `src`: pob_data_poe2/ModItem.json

```json
{"k":"AttackCriticalStrikeMultiplier5","n":"AttackCriticalStrikeMultiplier5","cat":"pob_mod_item","src":"pob_data_poe2/ModItem.json","level":59}
```

### 101. AttackCriticalStrikeMultiplier6

- Match score: `70`
- `k`: AttackCriticalStrikeMultiplier6
- `n`: AttackCriticalStrikeMultiplier6
- `cat`: pob_mod_item
- `src`: pob_data_poe2/ModItem.json

```json
{"k":"AttackCriticalStrikeMultiplier6","n":"AttackCriticalStrikeMultiplier6","cat":"pob_mod_item","src":"pob_data_poe2/ModItem.json","level":74}
```

### 102. AttackDamageLeechPerFrenzyChargeUnique__1

- Match score: `70`
- `k`: AttackDamageLeechPerFrenzyChargeUnique__1
- `n`: AttackDamageLeechPerFrenzyChargeUnique__1
- `cat`: repoe_mods
- `src`: repoe_poe2/mods.json
- `lvl`: 1
- `gen`: unique
- `domain`: item
- `stats`: [{"id":"dummy_stat_display_nothing","max":50,"min":50}]

```json
{"k":"AttackDamageLeechPerFrenzyChargeUnique__1","n":"AttackDamageLeechPerFrenzyChargeUnique__1","cat":"repoe_mods","src":"repoe_poe2/mods.json","stats":[{"id":"dummy_stat_display_nothing","max":50,"min":50}],"domain":"item","gen":"unique","lvl":1}
```

### 103. AvoidElementalDamagePerFrenzyChargeUnique__1

- Match score: `70`
- `k`: AvoidElementalDamagePerFrenzyChargeUnique__1
- `n`: AvoidElementalDamagePerFrenzyChargeUnique__1
- `cat`: repoe_mods
- `src`: repoe_poe2/mods.json
- `lvl`: 1
- `gen`: unique
- `domain`: item
- `stats`: [{"id":"avoid_elemental_damage_%_per_frenzy_charge","max":2,"min":2}]

```json
{"k":"AvoidElementalDamagePerFrenzyChargeUnique__1","n":"AvoidElementalDamagePerFrenzyChargeUnique__1","cat":"repoe_mods","src":"repoe_poe2/mods.json","stats":[{"id":"avoid_elemental_damage_%_per_frenzy_charge","max":2,"min":2}],"domain":"item","gen":"unique","lvl":1}
```

### 104. BaseUnarmedCriticalStrikeChanceUnique__1

- Match score: `70`
- `k`: BaseUnarmedCriticalStrikeChanceUnique__1
- `n`: BaseUnarmedCriticalStrikeChanceUnique__1
- `cat`: repoe_mods
- `src`: repoe_poe2/mods.json
- `lvl`: 1
- `gen`: unique
- `domain`: item
- `stats`: [{"id":"base_melee_critical_strike_chance_while_unarmed_%","max":700,"min":700}]

```json
{"k":"BaseUnarmedCriticalStrikeChanceUnique__1","n":"BaseUnarmedCriticalStrikeChanceUnique__1","cat":"repoe_mods","src":"repoe_poe2/mods.json","stats":[{"id":"base_melee_critical_strike_chance_while_unarmed_%","max":700,"min":700}],"domain":"item","gen":"unique","lvl":1}
```

### 105. BaseUnarmedCriticalStrikeChanceUnique__2

- Match score: `70`
- `k`: BaseUnarmedCriticalStrikeChanceUnique__2
- `n`: BaseUnarmedCriticalStrikeChanceUnique__2
- `cat`: repoe_mods
- `src`: repoe_poe2/mods.json
- `lvl`: 1
- `gen`: unique
- `domain`: item
- `stats`: [{"id":"base_melee_critical_strike_chance_while_unarmed_%","max":110,"min":10}]

```json
{"k":"BaseUnarmedCriticalStrikeChanceUnique__2","n":"BaseUnarmedCriticalStrikeChanceUnique__2","cat":"repoe_mods","src":"repoe_poe2/mods.json","stats":[{"id":"base_melee_critical_strike_chance_while_unarmed_%","max":110,"min":10}],"domain":"item","gen":"unique","lvl":1}
```

### 106. BeltImplicitIncreasedCharmChargesGained1

- Match score: `70`
- `k`: BeltImplicitIncreasedCharmChargesGained1
- `n`: BeltImplicitIncreasedCharmChargesGained1
- `cat`: repoe_mods
- `src`: repoe_poe2/mods.json
- `lvl`: 55
- `gen`: unique
- `domain`: item
- `stats`: [{"id":"charm_charges_gained_+%","max":30,"min":20}]

```json
{"k":"BeltImplicitIncreasedCharmChargesGained1","n":"BeltImplicitIncreasedCharmChargesGained1","cat":"repoe_mods","src":"repoe_poe2/mods.json","stats":[{"id":"charm_charges_gained_+%","max":30,"min":20}],"domain":"item","gen":"unique","lvl":55}
```

### 107. BeltImplicitIncreasedFlaskChargesGained1

- Match score: `70`
- `k`: BeltImplicitIncreasedFlaskChargesGained1
- `n`: BeltImplicitIncreasedFlaskChargesGained1
- `cat`: repoe_mods
- `src`: repoe_poe2/mods.json
- `lvl`: 18
- `gen`: unique
- `domain`: item
- `stats`: [{"id":"flask_charges_gained_+%","max":30,"min":20}]

```json
{"k":"BeltImplicitIncreasedFlaskChargesGained1","n":"BeltImplicitIncreasedFlaskChargesGained1","cat":"repoe_mods","src":"repoe_poe2/mods.json","stats":[{"id":"flask_charges_gained_+%","max":30,"min":20}],"domain":"item","gen":"unique","lvl":18}
```

### 108. BeltImplicitReducedCharmChargesUsed1

- Match score: `70`
- `k`: BeltImplicitReducedCharmChargesUsed1
- `n`: BeltImplicitReducedCharmChargesUsed1
- `cat`: repoe_mods
- `src`: repoe_poe2/mods.json
- `lvl`: 39
- `gen`: unique
- `domain`: item
- `stats`: [{"id":"charm_charges_used_+%","max":-10,"min":-15}]

```json
{"k":"BeltImplicitReducedCharmChargesUsed1","n":"BeltImplicitReducedCharmChargesUsed1","cat":"repoe_mods","src":"repoe_poe2/mods.json","stats":[{"id":"charm_charges_used_+%","max":-10,"min":-15}],"domain":"item","gen":"unique","lvl":39}
```

### 109. BeltImplicitReducedFlaskChargesUsed1

- Match score: `70`
- `k`: BeltImplicitReducedFlaskChargesUsed1
- `n`: BeltImplicitReducedFlaskChargesUsed1
- `cat`: repoe_mods
- `src`: repoe_poe2/mods.json
- `lvl`: 50
- `gen`: unique
- `domain`: item
- `stats`: [{"id":"flask_charges_used_+%","max":-10,"min":-15}]

```json
{"k":"BeltImplicitReducedFlaskChargesUsed1","n":"BeltImplicitReducedFlaskChargesUsed1","cat":"repoe_mods","src":"repoe_poe2/mods.json","stats":[{"id":"flask_charges_used_+%","max":-10,"min":-15}],"domain":"item","gen":"unique","lvl":50}
```

### 110. BeltIncreasedCharmChargesGained1

- Match score: `70`
- `k`: BeltIncreasedCharmChargesGained1
- `n`: BeltIncreasedCharmChargesGained1
- `cat`: pob_mod_item
- `src`: pob_data_poe2/ModItem.json

```json
{"k":"BeltIncreasedCharmChargesGained1","n":"BeltIncreasedCharmChargesGained1","cat":"pob_mod_item","src":"pob_data_poe2/ModItem.json","level":2}
```

### 111. BeltIncreasedCharmChargesGained2

- Match score: `70`
- `k`: BeltIncreasedCharmChargesGained2
- `n`: BeltIncreasedCharmChargesGained2
- `cat`: pob_mod_item
- `src`: pob_data_poe2/ModItem.json

```json
{"k":"BeltIncreasedCharmChargesGained2","n":"BeltIncreasedCharmChargesGained2","cat":"pob_mod_item","src":"pob_data_poe2/ModItem.json","level":16}
```

### 112. BeltIncreasedCharmChargesGained3

- Match score: `70`
- `k`: BeltIncreasedCharmChargesGained3
- `n`: BeltIncreasedCharmChargesGained3
- `cat`: pob_mod_item
- `src`: pob_data_poe2/ModItem.json

```json
{"k":"BeltIncreasedCharmChargesGained3","n":"BeltIncreasedCharmChargesGained3","cat":"pob_mod_item","src":"pob_data_poe2/ModItem.json","level":32}
```

### 113. BeltIncreasedCharmChargesGained4

- Match score: `70`
- `k`: BeltIncreasedCharmChargesGained4
- `n`: BeltIncreasedCharmChargesGained4
- `cat`: pob_mod_item
- `src`: pob_data_poe2/ModItem.json

```json
{"k":"BeltIncreasedCharmChargesGained4","n":"BeltIncreasedCharmChargesGained4","cat":"pob_mod_item","src":"pob_data_poe2/ModItem.json","level":48}
```

### 114. BeltIncreasedCharmChargesGained5

- Match score: `70`
- `k`: BeltIncreasedCharmChargesGained5
- `n`: BeltIncreasedCharmChargesGained5
- `cat`: pob_mod_item
- `src`: pob_data_poe2/ModItem.json

```json
{"k":"BeltIncreasedCharmChargesGained5","n":"BeltIncreasedCharmChargesGained5","cat":"pob_mod_item","src":"pob_data_poe2/ModItem.json","level":70}
```

### 115. BeltIncreasedCharmChargesGained6

- Match score: `70`
- `k`: BeltIncreasedCharmChargesGained6
- `n`: BeltIncreasedCharmChargesGained6
- `cat`: pob_mod_item
- `src`: pob_data_poe2/ModItem.json

```json
{"k":"BeltIncreasedCharmChargesGained6","n":"BeltIncreasedCharmChargesGained6","cat":"pob_mod_item","src":"pob_data_poe2/ModItem.json","level":81}
```

### 116. BeltIncreasedFlaskChargesGained1

- Match score: `70`
- `k`: BeltIncreasedFlaskChargesGained1
- `n`: BeltIncreasedFlaskChargesGained1
- `cat`: pob_mod_item
- `src`: pob_data_poe2/ModItem.json

```json
{"k":"BeltIncreasedFlaskChargesGained1","n":"BeltIncreasedFlaskChargesGained1","cat":"pob_mod_item","src":"pob_data_poe2/ModItem.json","level":2}
```

### 117. BeltIncreasedFlaskChargesGained2

- Match score: `70`
- `k`: BeltIncreasedFlaskChargesGained2
- `n`: BeltIncreasedFlaskChargesGained2
- `cat`: pob_mod_item
- `src`: pob_data_poe2/ModItem.json

```json
{"k":"BeltIncreasedFlaskChargesGained2","n":"BeltIncreasedFlaskChargesGained2","cat":"pob_mod_item","src":"pob_data_poe2/ModItem.json","level":16}
```

### 118. BeltIncreasedFlaskChargesGained3_____

- Match score: `70`
- `k`: BeltIncreasedFlaskChargesGained3_____
- `n`: BeltIncreasedFlaskChargesGained3_____
- `cat`: pob_mod_item
- `src`: pob_data_poe2/ModItem.json

```json
{"k":"BeltIncreasedFlaskChargesGained3_____","n":"BeltIncreasedFlaskChargesGained3_____","cat":"pob_mod_item","src":"pob_data_poe2/ModItem.json","level":32}
```

### 119. BeltIncreasedFlaskChargesGained4

- Match score: `70`
- `k`: BeltIncreasedFlaskChargesGained4
- `n`: BeltIncreasedFlaskChargesGained4
- `cat`: pob_mod_item
- `src`: pob_data_poe2/ModItem.json

```json
{"k":"BeltIncreasedFlaskChargesGained4","n":"BeltIncreasedFlaskChargesGained4","cat":"pob_mod_item","src":"pob_data_poe2/ModItem.json","level":48}
```

### 120. BeltIncreasedFlaskChargesGained5_

- Match score: `70`
- `k`: BeltIncreasedFlaskChargesGained5_
- `n`: BeltIncreasedFlaskChargesGained5_
- `cat`: pob_mod_item
- `src`: pob_data_poe2/ModItem.json

```json
{"k":"BeltIncreasedFlaskChargesGained5_","n":"BeltIncreasedFlaskChargesGained5_","cat":"pob_mod_item","src":"pob_data_poe2/ModItem.json","level":70}
```

## Rune mods

- Source: `build_knowledge/compact/rune_mod_index.json`
- Matches included: `2`

### 1. Atziri's Soul Core of Alacrity

- Match score: `35`
- `k`: Atziri's Soul Core of Alacrity
- `n`: Atziri's Soul Core of Alacrity
- `cat`: pob_mod_runes
- `src`: pob_data_poe2/ModRunes.json

```json
{"k":"Atziri's Soul Core of Alacrity","n":"Atziri's Soul Core of Alacrity","cat":"pob_mod_runes","src":"pob_data_poe2/ModRunes.json"}
```

### 2. Greater Rune of Alacrity

- Match score: `35`
- `k`: Greater Rune of Alacrity
- `n`: Greater Rune of Alacrity
- `cat`: pob_mod_runes
- `src`: pob_data_poe2/ModRunes.json

```json
{"k":"Greater Rune of Alacrity","n":"Greater Rune of Alacrity","cat":"pob_mod_runes","src":"pob_data_poe2/ModRunes.json"}
```

## Uniques

- Source: `build_knowledge/compact/unique_index.json`
- Matches included: `1`

### 1. Enezun's Charge

- Match score: `35`
- `id`: Enezun's Charge
- `k`: 209
- `n`: Enezun's Charge
- `cat`: repoe_uniques
- `src`: repoe_poe2/uniques.json

```json
{"k":"209","n":"Enezun's Charge","cat":"repoe_uniques","src":"repoe_poe2/uniques.json","id":"Enezun's Charge","item_class":"Wand"}
```

## Misc

- Source: `build_knowledge/compact/misc_index.json`
- Matches included: `120`

### 1. You take {0}% increased Extra Damage from [Critical|Critical Hits] while you have no Power Charges

- Match score: `210`
- `k`: You take {0}% increased Extra Damage from [Critical|Critical Hits] while you have no Power Charges
- `n`: You take {0}% increased Extra Damage from [Critical|Critical Hits] while you have no Power Charges
- `cat`: repoe_stats_by_file
- `src`: repoe_poe2/stats_by_file.json

```json
{"k":"You take {0}% increased Extra Damage from [Critical|Critical Hits] while you have no Power Charges","n":"You take {0}% increased Extra Damage from [Critical|Critical Hits] while you have no Power Charges","cat":"repoe_stats_by_file","src":"repoe_poe2/stats_by_file.json"}
```

### 2. You take {0}% reduced Extra Damage from [Critical|Critical Hits] while you have no Power Charges

- Match score: `210`
- `k`: You take {0}% reduced Extra Damage from [Critical|Critical Hits] while you have no Power Charges
- `n`: You take {0}% reduced Extra Damage from [Critical|Critical Hits] while you have no Power Charges
- `cat`: repoe_stats_by_file
- `src`: repoe_poe2/stats_by_file.json

```json
{"k":"You take {0}% reduced Extra Damage from [Critical|Critical Hits] while you have no Power Charges","n":"You take {0}% reduced Extra Damage from [Critical|Critical Hits] while you have no Power Charges","cat":"repoe_stats_by_file","src":"repoe_poe2/stats_by_file.json"}
```

### 3. {0}% Global [CriticalDamageBonus|Critical Damage Bonus] while you have no Frenzy Charges

- Match score: `210`
- `k`: {0}% Global [CriticalDamageBonus|Critical Damage Bonus] while you have no Frenzy Charges
- `n`: {0}% Global [CriticalDamageBonus|Critical Damage Bonus] while you have no Frenzy Charges
- `cat`: repoe_stats_by_file
- `src`: repoe_poe2/stats_by_file.json

```json
{"k":"{0}% Global [CriticalDamageBonus|Critical Damage Bonus] while you have no Frenzy Charges","n":"{0}% Global [CriticalDamageBonus|Critical Damage Bonus] while you have no Frenzy Charges","cat":"repoe_stats_by_file","src":"repoe_poe2/stats_by_file.json"}
```

### 4. {0}% increased [CriticalDamageBonus|Critical Damage Bonus] if you've consumed a [Charges|Power Charge] [Recently]

- Match score: `210`
- `k`: {0}% increased [CriticalDamageBonus|Critical Damage Bonus] if you've consumed a [Charges|Power Charge] [Recently]
- `n`: {0}% increased [CriticalDamageBonus|Critical Damage Bonus] if you've consumed a [Charges|Power Charge] [Recently]
- `cat`: repoe_stats_by_file
- `src`: repoe_poe2/stats_by_file.json

```json
{"k":"{0}% increased [CriticalDamageBonus|Critical Damage Bonus] if you've consumed a [Charges|Power Charge] [Recently]","n":"{0}% increased [CriticalDamageBonus|Critical Damage Bonus] if you've consumed a [Charges|Power Charge] [Recently]","cat":"repoe_stats_by_file","src":"repoe_poe2/stats_by_file.json"}
```

### 5. {0}% increased [CriticalDamageBonus|Critical Damage Bonus] if you've consumed a [Charges|Power Charge] in the past 8 seconds

- Match score: `210`
- `k`: {0}% increased [CriticalDamageBonus|Critical Damage Bonus] if you've consumed a [Charges|Power Charge] in the past 8 seconds
- `n`: {0}% increased [CriticalDamageBonus|Critical Damage Bonus] if you've consumed a [Charges|Power Charge] in the past 8 seconds
- `cat`: repoe_stats_by_file
- `src`: repoe_poe2/stats_by_file.json

```json
{"k":"{0}% increased [CriticalDamageBonus|Critical Damage Bonus] if you've consumed a [Charges|Power Charge] in the past 8 seconds","n":"{0}% increased [CriticalDamageBonus|Critical Damage Bonus] if you've consumed a [Charges|Power Charge] in the past 8 seconds","cat":"repoe_stats_by_file","src":"repoe_poe2/stats_by_file.json"}
```

### 6. {0}% increased [CriticalDamageBonus|Critical Damage Bonus] if you've gained a [Charges|Power Charge] [Recently]

- Match score: `210`
- `k`: {0}% increased [CriticalDamageBonus|Critical Damage Bonus] if you've gained a [Charges|Power Charge] [Recently]
- `n`: {0}% increased [CriticalDamageBonus|Critical Damage Bonus] if you've gained a [Charges|Power Charge] [Recently]
- `cat`: repoe_stats_by_file
- `src`: repoe_poe2/stats_by_file.json

```json
{"k":"{0}% increased [CriticalDamageBonus|Critical Damage Bonus] if you've gained a [Charges|Power Charge] [Recently]","n":"{0}% increased [CriticalDamageBonus|Critical Damage Bonus] if you've gained a [Charges|Power Charge] [Recently]","cat":"repoe_stats_by_file","src":"repoe_poe2/stats_by_file.json"}
```

### 7. {0}% increased [CriticalDamageBonus|Critical Damage Bonus] per [Charges|Power Charge]

- Match score: `210`
- `k`: {0}% increased [CriticalDamageBonus|Critical Damage Bonus] per [Charges|Power Charge]
- `n`: {0}% increased [CriticalDamageBonus|Critical Damage Bonus] per [Charges|Power Charge]
- `cat`: repoe_stats_by_file
- `src`: repoe_poe2/stats_by_file.json

```json
{"k":"{0}% increased [CriticalDamageBonus|Critical Damage Bonus] per [Charges|Power Charge]","n":"{0}% increased [CriticalDamageBonus|Critical Damage Bonus] per [Charges|Power Charge]","cat":"repoe_stats_by_file","src":"repoe_poe2/stats_by_file.json"}
```

### 8. {0}% reduced [CriticalDamageBonus|Critical Damage Bonus] if you've consumed a [Charges|Power Charge] [Recently]

- Match score: `210`
- `k`: {0}% reduced [CriticalDamageBonus|Critical Damage Bonus] if you've consumed a [Charges|Power Charge] [Recently]
- `n`: {0}% reduced [CriticalDamageBonus|Critical Damage Bonus] if you've consumed a [Charges|Power Charge] [Recently]
- `cat`: repoe_stats_by_file
- `src`: repoe_poe2/stats_by_file.json

```json
{"k":"{0}% reduced [CriticalDamageBonus|Critical Damage Bonus] if you've consumed a [Charges|Power Charge] [Recently]","n":"{0}% reduced [CriticalDamageBonus|Critical Damage Bonus] if you've consumed a [Charges|Power Charge] [Recently]","cat":"repoe_stats_by_file","src":"repoe_poe2/stats_by_file.json"}
```

### 9. {0}% reduced [CriticalDamageBonus|Critical Damage Bonus] if you've consumed a [Charges|Power Charge] in the past 8 seconds

- Match score: `210`
- `k`: {0}% reduced [CriticalDamageBonus|Critical Damage Bonus] if you've consumed a [Charges|Power Charge] in the past 8 seconds
- `n`: {0}% reduced [CriticalDamageBonus|Critical Damage Bonus] if you've consumed a [Charges|Power Charge] in the past 8 seconds
- `cat`: repoe_stats_by_file
- `src`: repoe_poe2/stats_by_file.json

```json
{"k":"{0}% reduced [CriticalDamageBonus|Critical Damage Bonus] if you've consumed a [Charges|Power Charge] in the past 8 seconds","n":"{0}% reduced [CriticalDamageBonus|Critical Damage Bonus] if you've consumed a [Charges|Power Charge] in the past 8 seconds","cat":"repoe_stats_by_file","src":"repoe_poe2/stats_by_file.json"}
```

### 10. {0}% reduced [CriticalDamageBonus|Critical Damage Bonus] if you've gained a [Charges|Power Charge] [Recently]

- Match score: `210`
- `k`: {0}% reduced [CriticalDamageBonus|Critical Damage Bonus] if you've gained a [Charges|Power Charge] [Recently]
- `n`: {0}% reduced [CriticalDamageBonus|Critical Damage Bonus] if you've gained a [Charges|Power Charge] [Recently]
- `cat`: repoe_stats_by_file
- `src`: repoe_poe2/stats_by_file.json

```json
{"k":"{0}% reduced [CriticalDamageBonus|Critical Damage Bonus] if you've gained a [Charges|Power Charge] [Recently]","n":"{0}% reduced [CriticalDamageBonus|Critical Damage Bonus] if you've gained a [Charges|Power Charge] [Recently]","cat":"repoe_stats_by_file","src":"repoe_poe2/stats_by_file.json"}
```

### 11. {0}% reduced [CriticalDamageBonus|Critical Damage Bonus] per [Charges|Power Charge]

- Match score: `210`
- `k`: {0}% reduced [CriticalDamageBonus|Critical Damage Bonus] per [Charges|Power Charge]
- `n`: {0}% reduced [CriticalDamageBonus|Critical Damage Bonus] per [Charges|Power Charge]
- `cat`: repoe_stats_by_file
- `src`: repoe_poe2/stats_by_file.json

```json
{"k":"{0}% reduced [CriticalDamageBonus|Critical Damage Bonus] per [Charges|Power Charge]","n":"{0}% reduced [CriticalDamageBonus|Critical Damage Bonus] per [Charges|Power Charge]","cat":"repoe_stats_by_file","src":"repoe_poe2/stats_by_file.json"}
```

### 12. 3% more [Spell|Spell] Damage per [Charges|Power Charge]
Gain [Charges|Power Charges] instead of [Charges|Frenzy Charges]

- Match score: `175`
- `k`: 3% more [Spell|Spell] Damage per [Charges|Power Charge]
Gain [Charges|Power Charges] instead of [Charges|Frenzy Charges]
- `n`: 3% more [Spell|Spell] Damage per [Charges|Power Charge]
Gain [Charges|Power Charges] instead of [Charges|Frenzy Charges]
- `cat`: repoe_stats_by_file
- `src`: repoe_poe2/stats_by_file.json

```json
{"k":"3% more [Spell|Spell] Damage per [Charges|Power Charge]\nGain [Charges|Power Charges] instead of [Charges|Frenzy Charges]","n":"3% more [Spell|Spell] Damage per [Charges|Power Charge]\nGain [Charges|Power Charges] instead of [Charges|Frenzy Charges]","cat":"repoe_stats_by_file","src":"repoe_poe2/stats_by_file.json"}
```

### 13. [Minion|Minions] have {0}% increased [Critical|Critical Hit Chance] per Maximum [Charges|Power Charge] you have

- Match score: `175`
- `k`: [Minion|Minions] have {0}% increased [Critical|Critical Hit Chance] per Maximum [Charges|Power Charge] you have
- `n`: [Minion|Minions] have {0}% increased [Critical|Critical Hit Chance] per Maximum [Charges|Power Charge] you have
- `cat`: repoe_stats_by_file
- `src`: repoe_poe2/stats_by_file.json

```json
{"k":"[Minion|Minions] have {0}% increased [Critical|Critical Hit Chance] per Maximum [Charges|Power Charge] you have","n":"[Minion|Minions] have {0}% increased [Critical|Critical Hit Chance] per Maximum [Charges|Power Charge] you have","cat":"repoe_stats_by_file","src":"repoe_poe2/stats_by_file.json"}
```

### 14. [Minion|Minions] have {0}% reduced [Critical|Critical Hit Chance] per Maximum [Charges|Power Charge] you have

- Match score: `175`
- `k`: [Minion|Minions] have {0}% reduced [Critical|Critical Hit Chance] per Maximum [Charges|Power Charge] you have
- `n`: [Minion|Minions] have {0}% reduced [Critical|Critical Hit Chance] per Maximum [Charges|Power Charge] you have
- `cat`: repoe_stats_by_file
- `src`: repoe_poe2/stats_by_file.json

```json
{"k":"[Minion|Minions] have {0}% reduced [Critical|Critical Hit Chance] per Maximum [Charges|Power Charge] you have","n":"[Minion|Minions] have {0}% reduced [Critical|Critical Hit Chance] per Maximum [Charges|Power Charge] you have","cat":"repoe_stats_by_file","src":"repoe_poe2/stats_by_file.json"}
```

### 15. Damaging [Attack|Attacks] which do not already consume [Charges|Endurance Charges] consume an [Charges|Endurance Charges] if able to [Critical|Critically Hit]

- Match score: `175`
- `k`: Damaging [Attack|Attacks] which do not already consume [Charges|Endurance Charges] consume an [Charges|Endurance Charges] if able to [Critical|Critically Hit]
- `n`: Damaging [Attack|Attacks] which do not already consume [Charges|Endurance Charges] consume an [Charges|Endurance Charges] if able to [Critical|Critically Hit]
- `cat`: repoe_stats_by_file
- `src`: repoe_poe2/stats_by_file.json

```json
{"k":"Damaging [Attack|Attacks] which do not already consume [Charges|Endurance Charges] consume an [Charges|Endurance Charges] if able to [Critical|Critically Hit]","n":"Damaging [Attack|Attacks] which do not already consume [Charges|Endurance Charges] consume an [Charges|Endurance Charges] if able to [Critical|Critically Hit]","cat":"repoe_stats_by_file","src":"repoe_poe2/stats_by_file.json"}
```

### 16. Gain [Charges|Power Charges] instead of [Charges|Frenzy Charges]
Gain [Charges|Frenzy Charges] instead of [Charges|Endurance Charges]
Gain [Charges|Endurance Charges] instead of [Charges|Power Charges]

- Match score: `175`
- `k`: Gain [Charges|Power Charges] instead of [Charges|Frenzy Charges]
Gain [Charges|Frenzy Charges] instead of [Charges|Endurance Charges]
Gain [Charges|Endurance Charges] instead of [Charges|Power Charges]
- `n`: Gain [Charges|Power Charges] instead of [Charges|Frenzy Charges]
Gain [Charges|Frenzy Charges] instead of [Charges|Endurance Charges]
Gain [Charges|Endurance Charges] instead of [Charges|Power Charges]
- `cat`: repoe_stats_by_file
- `src`: repoe_poe2/stats_by_file.json

```json
{"k":"Gain [Charges|Power Charges] instead of [Charges|Frenzy Charges]\nGain [Charges|Frenzy Charges] instead of [Charges|Endurance Charges]\nGain [Charges|Endurance Charges] instead of [Charges|Power Charges]","n":"Gain [Charges|Power Charges] instead of [Charges|Frenzy Charges]\nGain [Charges|Frenzy Charges] instead of [Charges|Endurance Charges]\nGain [Charges|Endurance Charges] instead of [Charges|Power Charges]","cat":"repoe_stats_by_file","src":"repoe_poe2/stats_by_file.json"}
```

### 17. Gain a [Charges|Power Charge] on [Critical|Critical Hit]

- Match score: `175`
- `k`: Gain a [Charges|Power Charge] on [Critical|Critical Hit]
- `n`: Gain a [Charges|Power Charge] on [Critical|Critical Hit]
- `cat`: repoe_stats_by_file
- `src`: repoe_poe2/stats_by_file.json

```json
{"k":"Gain a [Charges|Power Charge] on [Critical|Critical Hit]","n":"Gain a [Charges|Power Charge] on [Critical|Critical Hit]","cat":"repoe_stats_by_file","src":"repoe_poe2/stats_by_file.json"}
```

### 18. Gain a [Flask] Charge when you deal a [Critical|Critical Hit] while at maximum Frenzy Charges

- Match score: `175`
- `k`: Gain a [Flask] Charge when you deal a [Critical|Critical Hit] while at maximum Frenzy Charges
- `n`: Gain a [Flask] Charge when you deal a [Critical|Critical Hit] while at maximum Frenzy Charges
- `cat`: repoe_stats_by_file
- `src`: repoe_poe2/stats_by_file.json

```json
{"k":"Gain a [Flask] Charge when you deal a [Critical|Critical Hit] while at maximum Frenzy Charges","n":"Gain a [Flask] Charge when you deal a [Critical|Critical Hit] while at maximum Frenzy Charges","cat":"repoe_stats_by_file","src":"repoe_poe2/stats_by_file.json"}
```

### 19. Gain up to maximum [Charges|Endurance Charges] when you take a [Critical|Critical Hit]

- Match score: `175`
- `k`: Gain up to maximum [Charges|Endurance Charges] when you take a [Critical|Critical Hit]
- `n`: Gain up to maximum [Charges|Endurance Charges] when you take a [Critical|Critical Hit]
- `cat`: repoe_stats_by_file
- `src`: repoe_poe2/stats_by_file.json

```json
{"k":"Gain up to maximum [Charges|Endurance Charges] when you take a [Critical|Critical Hit]","n":"Gain up to maximum [Charges|Endurance Charges] when you take a [Critical|Critical Hit]","cat":"repoe_stats_by_file","src":"repoe_poe2/stats_by_file.json"}
```

### 20. Increased [Critical|Critical Hit] Chance with [Charges|Power Charge]@{0}%

- Match score: `175`
- `k`: Increased [Critical|Critical Hit] Chance with [Charges|Power Charge]@{0}%
- `n`: Increased [Critical|Critical Hit] Chance with [Charges|Power Charge]@{0}%
- `cat`: repoe_stats_by_file
- `src`: repoe_poe2/stats_by_file.json

```json
{"k":"Increased [Critical|Critical Hit] Chance with [Charges|Power Charge]@{0}%","n":"Increased [Critical|Critical Hit] Chance with [Charges|Power Charge]@{0}%","cat":"repoe_stats_by_file","src":"repoe_poe2/stats_by_file.json"}
```

### 21. Lose all Power Charges on [Critical|Critical Hit]

- Match score: `175`
- `k`: Lose all Power Charges on [Critical|Critical Hit]
- `n`: Lose all Power Charges on [Critical|Critical Hit]
- `cat`: repoe_stats_by_file
- `src`: repoe_poe2/stats_by_file.json

```json
{"k":"Lose all Power Charges on [Critical|Critical Hit]","n":"Lose all Power Charges on [Critical|Critical Hit]","cat":"repoe_stats_by_file","src":"repoe_poe2/stats_by_file.json"}
```

### 22. Minimum Endurance Charges equal to Maximum while stationary
Minimum Frenzy Charges equal to Maximum while stationary
Minimum Power Charges equal to Maximum while stationary

- Match score: `175`
- `k`: Minimum Endurance Charges equal to Maximum while stationary
Minimum Frenzy Charges equal to Maximum while stationary
Minimum Power Charges equal to Maximum while stationary
- `n`: Minimum Endurance Charges equal to Maximum while stationary
Minimum Frenzy Charges equal to Maximum while stationary
Minimum Power Charges equal to Maximum while stationary
- `cat`: repoe_stats_by_file
- `src`: repoe_poe2/stats_by_file.json

```json
{"k":"Minimum Endurance Charges equal to Maximum while stationary\nMinimum Frenzy Charges equal to Maximum while stationary\nMinimum Power Charges equal to Maximum while stationary","n":"Minimum Endurance Charges equal to Maximum while stationary\nMinimum Frenzy Charges equal to Maximum while stationary\nMinimum Power Charges equal to Maximum while stationary","cat":"repoe_stats_by_file","src":"repoe_poe2/stats_by_file.json"}
```

### 23. More [Critical|Critical Hit] chance on [Charges|Power Charge] Consumption@{0}%

- Match score: `175`
- `k`: More [Critical|Critical Hit] chance on [Charges|Power Charge] Consumption@{0}%
- `n`: More [Critical|Critical Hit] chance on [Charges|Power Charge] Consumption@{0}%
- `cat`: repoe_stats_by_file
- `src`: repoe_poe2/stats_by_file.json

```json
{"k":"More [Critical|Critical Hit] chance on [Charges|Power Charge] Consumption@{0}%","n":"More [Critical|Critical Hit] chance on [Charges|Power Charge] Consumption@{0}%","cat":"repoe_stats_by_file","src":"repoe_poe2/stats_by_file.json"}
```

### 24. More [Critical|Critical Hit] Chance with [Charges|Power Charge]@{0}%

- Match score: `175`
- `k`: More [Critical|Critical Hit] Chance with [Charges|Power Charge]@{0}%
- `n`: More [Critical|Critical Hit] Chance with [Charges|Power Charge]@{0}%
- `cat`: repoe_stats_by_file
- `src`: repoe_poe2/stats_by_file.json

```json
{"k":"More [Critical|Critical Hit] Chance with [Charges|Power Charge]@{0}%","n":"More [Critical|Critical Hit] Chance with [Charges|Power Charge]@{0}%","cat":"repoe_stats_by_file","src":"repoe_poe2/stats_by_file.json"}
```

### 25. Reduced [Critical|Critical Hit] Chance with [Charges|Power Charge]@{0}%

- Match score: `175`
- `k`: Reduced [Critical|Critical Hit] Chance with [Charges|Power Charge]@{0}%
- `n`: Reduced [Critical|Critical Hit] Chance with [Charges|Power Charge]@{0}%
- `cat`: repoe_stats_by_file
- `src`: repoe_poe2/stats_by_file.json

```json
{"k":"Reduced [Critical|Critical Hit] Chance with [Charges|Power Charge]@{0}%","n":"Reduced [Critical|Critical Hit] Chance with [Charges|Power Charge]@{0}%","cat":"repoe_stats_by_file","src":"repoe_poe2/stats_by_file.json"}
```

### 26. Supported Skills have {0}% to [CriticalDamageBonus|Critical Damage Bonus] per Power Charge when used by Traps

- Match score: `175`
- `k`: Supported Skills have {0}% to [CriticalDamageBonus|Critical Damage Bonus] per Power Charge when used by Traps
- `n`: Supported Skills have {0}% to [CriticalDamageBonus|Critical Damage Bonus] per Power Charge when used by Traps
- `cat`: repoe_stats_by_file
- `src`: repoe_poe2/stats_by_file.json

```json
{"k":"Supported Skills have {0}% to [CriticalDamageBonus|Critical Damage Bonus] per Power Charge when used by Traps","n":"Supported Skills have {0}% to [CriticalDamageBonus|Critical Damage Bonus] per Power Charge when used by Traps","cat":"repoe_stats_by_file","src":"repoe_poe2/stats_by_file.json"}
```

### 27. Supported Skills will consume a [Charges|Power Charge] on use if possible
Supported Skills have {0}% less chance to [Critical|Critically Hit] when consuming [Charges|Power Charges]

- Match score: `175`
- `k`: Supported Skills will consume a [Charges|Power Charge] on use if possible
Supported Skills have {0}% less chance to [Critical|Critically Hit] when consuming [Charges|Power Charges]
- `n`: Supported Skills will consume a [Charges|Power Charge] on use if possible
Supported Skills have {0}% less chance to [Critical|Critically Hit] when consuming [Charges|Power Charges]
- `cat`: repoe_stats_by_file
- `src`: repoe_poe2/stats_by_file.json

```json
{"k":"Supported Skills will consume a [Charges|Power Charge] on use if possible\nSupported Skills have {0}% less chance to [Critical|Critically Hit] when consuming [Charges|Power Charges]","n":"Supported Skills will consume a [Charges|Power Charge] on use if possible\nSupported Skills have {0}% less chance to [Critical|Critically Hit] when consuming [Charges|Power Charges]","cat":"repoe_stats_by_file","src":"repoe_poe2/stats_by_file.json"}
```

### 28. Supported Skills will consume a [Charges|Power Charge] on use if possible
Supported Skills have {0}% more chance to [Critical|Critically Hit] when consuming [Charges|Power Charges]

- Match score: `175`
- `k`: Supported Skills will consume a [Charges|Power Charge] on use if possible
Supported Skills have {0}% more chance to [Critical|Critically Hit] when consuming [Charges|Power Charges]
- `n`: Supported Skills will consume a [Charges|Power Charge] on use if possible
Supported Skills have {0}% more chance to [Critical|Critically Hit] when consuming [Charges|Power Charges]
- `cat`: repoe_stats_by_file
- `src`: repoe_poe2/stats_by_file.json

```json
{"k":"Supported Skills will consume a [Charges|Power Charge] on use if possible\nSupported Skills have {0}% more chance to [Critical|Critically Hit] when consuming [Charges|Power Charges]","n":"Supported Skills will consume a [Charges|Power Charge] on use if possible\nSupported Skills have {0}% more chance to [Critical|Critically Hit] when consuming [Charges|Power Charges]","cat":"repoe_stats_by_file","src":"repoe_poe2/stats_by_file.json"}
```

### 29. You take {0}% increased Extra Damage from [Critical|Critical Hits] per Endurance Charge

- Match score: `175`
- `k`: You take {0}% increased Extra Damage from [Critical|Critical Hits] per Endurance Charge
- `n`: You take {0}% increased Extra Damage from [Critical|Critical Hits] per Endurance Charge
- `cat`: repoe_stats_by_file
- `src`: repoe_poe2/stats_by_file.json

```json
{"k":"You take {0}% increased Extra Damage from [Critical|Critical Hits] per Endurance Charge","n":"You take {0}% increased Extra Damage from [Critical|Critical Hits] per Endurance Charge","cat":"repoe_stats_by_file","src":"repoe_poe2/stats_by_file.json"}
```

### 30. You take {0}% reduced Extra Damage from [Critical|Critical Hits] per Endurance Charge

- Match score: `175`
- `k`: You take {0}% reduced Extra Damage from [Critical|Critical Hits] per Endurance Charge
- `n`: You take {0}% reduced Extra Damage from [Critical|Critical Hits] per Endurance Charge
- `cat`: repoe_stats_by_file
- `src`: repoe_poe2/stats_by_file.json

```json
{"k":"You take {0}% reduced Extra Damage from [Critical|Critical Hits] per Endurance Charge","n":"You take {0}% reduced Extra Damage from [Critical|Critical Hits] per Endurance Charge","cat":"repoe_stats_by_file","src":"repoe_poe2/stats_by_file.json"}
```

### 31. {0}% [Critical|Critical Hit] Chance while at maximum Power Charges

- Match score: `175`
- `k`: {0}% [Critical|Critical Hit] Chance while at maximum Power Charges
- `n`: {0}% [Critical|Critical Hit] Chance while at maximum Power Charges
- `cat`: repoe_stats_by_file
- `src`: repoe_poe2/stats_by_file.json

```json
{"k":"{0}% [Critical|Critical Hit] Chance while at maximum Power Charges","n":"{0}% [Critical|Critical Hit] Chance while at maximum Power Charges","cat":"repoe_stats_by_file","src":"repoe_poe2/stats_by_file.json"}
```

### 32. {0}% chance to gain a [Charges|Power Charge] on [Critical|Critical Hit]

- Match score: `175`
- `k`: {0}% chance to gain a [Charges|Power Charge] on [Critical|Critical Hit]
- `n`: {0}% chance to gain a [Charges|Power Charge] on [Critical|Critical Hit]
- `cat`: repoe_stats_by_file
- `src`: repoe_poe2/stats_by_file.json

```json
{"k":"{0}% chance to gain a [Charges|Power Charge] on [Critical|Critical Hit]","n":"{0}% chance to gain a [Charges|Power Charge] on [Critical|Critical Hit]","cat":"repoe_stats_by_file","src":"repoe_poe2/stats_by_file.json"}
```

### 33. {0}% chance to gain a [Flask] Charge when you deal a [Critical|Critical Hit] while at maximum Frenzy Charges

- Match score: `175`
- `k`: {0}% chance to gain a [Flask] Charge when you deal a [Critical|Critical Hit] while at maximum Frenzy Charges
- `n`: {0}% chance to gain a [Flask] Charge when you deal a [Critical|Critical Hit] while at maximum Frenzy Charges
- `cat`: repoe_stats_by_file
- `src`: repoe_poe2/stats_by_file.json

```json
{"k":"{0}% chance to gain a [Flask] Charge when you deal a [Critical|Critical Hit] while at maximum Frenzy Charges","n":"{0}% chance to gain a [Flask] Charge when you deal a [Critical|Critical Hit] while at maximum Frenzy Charges","cat":"repoe_stats_by_file","src":"repoe_poe2/stats_by_file.json"}
```

### 34. {0}% Chance to gain up to maximum [Charges|Endurance Charges] when you take a [Critical|Critical Hit]

- Match score: `175`
- `k`: {0}% Chance to gain up to maximum [Charges|Endurance Charges] when you take a [Critical|Critical Hit]
- `n`: {0}% Chance to gain up to maximum [Charges|Endurance Charges] when you take a [Critical|Critical Hit]
- `cat`: repoe_stats_by_file
- `src`: repoe_poe2/stats_by_file.json

```json
{"k":"{0}% Chance to gain up to maximum [Charges|Endurance Charges] when you take a [Critical|Critical Hit]","n":"{0}% Chance to gain up to maximum [Charges|Endurance Charges] when you take a [Critical|Critical Hit]","cat":"repoe_stats_by_file","src":"repoe_poe2/stats_by_file.json"}
```

### 35. {0}% Global [CriticalDamageBonus|Critical Damage Bonus] while you have a Frenzy Charge

- Match score: `175`
- `k`: {0}% Global [CriticalDamageBonus|Critical Damage Bonus] while you have a Frenzy Charge
- `n`: {0}% Global [CriticalDamageBonus|Critical Damage Bonus] while you have a Frenzy Charge
- `cat`: repoe_stats_by_file
- `src`: repoe_poe2/stats_by_file.json

```json
{"k":"{0}% Global [CriticalDamageBonus|Critical Damage Bonus] while you have a Frenzy Charge","n":"{0}% Global [CriticalDamageBonus|Critical Damage Bonus] while you have a Frenzy Charge","cat":"repoe_stats_by_file","src":"repoe_poe2/stats_by_file.json"}
```

### 36. {0}% increased [Critical|Critical Hit] Chance while
you have a [Charges|Power Charge]

- Match score: `175`
- `k`: {0}% increased [Critical|Critical Hit] Chance while
you have a [Charges|Power Charge]
- `n`: {0}% increased [Critical|Critical Hit] Chance while
you have a [Charges|Power Charge]
- `cat`: repoe_stats_by_file
- `src`: repoe_poe2/stats_by_file.json

```json
{"k":"{0}% increased [Critical|Critical Hit] Chance while\nyou have a [Charges|Power Charge]","n":"{0}% increased [Critical|Critical Hit] Chance while\nyou have a [Charges|Power Charge]","cat":"repoe_stats_by_file","src":"repoe_poe2/stats_by_file.json"}
```

### 37. {0}% less [Critical|Critical Hit] Chance while
you have a [Charges|Power Charge]

- Match score: `175`
- `k`: {0}% less [Critical|Critical Hit] Chance while
you have a [Charges|Power Charge]
- `n`: {0}% less [Critical|Critical Hit] Chance while
you have a [Charges|Power Charge]
- `cat`: repoe_stats_by_file
- `src`: repoe_poe2/stats_by_file.json

```json
{"k":"{0}% less [Critical|Critical Hit] Chance while\nyou have a [Charges|Power Charge]","n":"{0}% less [Critical|Critical Hit] Chance while\nyou have a [Charges|Power Charge]","cat":"repoe_stats_by_file","src":"repoe_poe2/stats_by_file.json"}
```

### 38. {0}% more [Critical|Critical Hit] Chance while
you have a [Charges|Power Charge]

- Match score: `175`
- `k`: {0}% more [Critical|Critical Hit] Chance while
you have a [Charges|Power Charge]
- `n`: {0}% more [Critical|Critical Hit] Chance while
you have a [Charges|Power Charge]
- `cat`: repoe_stats_by_file
- `src`: repoe_poe2/stats_by_file.json

```json
{"k":"{0}% more [Critical|Critical Hit] Chance while\nyou have a [Charges|Power Charge]","n":"{0}% more [Critical|Critical Hit] Chance while\nyou have a [Charges|Power Charge]","cat":"repoe_stats_by_file","src":"repoe_poe2/stats_by_file.json"}
```

### 39. {0}% reduced [Critical|Critical Hit] Chance while
you have a [Charges|Power Charge]

- Match score: `175`
- `k`: {0}% reduced [Critical|Critical Hit] Chance while
you have a [Charges|Power Charge]
- `n`: {0}% reduced [Critical|Critical Hit] Chance while
you have a [Charges|Power Charge]
- `cat`: repoe_stats_by_file
- `src`: repoe_poe2/stats_by_file.json

```json
{"k":"{0}% reduced [Critical|Critical Hit] Chance while\nyou have a [Charges|Power Charge]","n":"{0}% reduced [Critical|Critical Hit] Chance while\nyou have a [Charges|Power Charge]","cat":"repoe_stats_by_file","src":"repoe_poe2/stats_by_file.json"}
```

### 40. {0}% to [CriticalDamageBonus|Critical Damage Bonus] per Power Charge when used by Traps

- Match score: `175`
- `k`: {0}% to [CriticalDamageBonus|Critical Damage Bonus] per Power Charge when used by Traps
- `n`: {0}% to [CriticalDamageBonus|Critical Damage Bonus] per Power Charge when used by Traps
- `cat`: repoe_stats_by_file
- `src`: repoe_poe2/stats_by_file.json

```json
{"k":"{0}% to [CriticalDamageBonus|Critical Damage Bonus] per Power Charge when used by Traps","n":"{0}% to [CriticalDamageBonus|Critical Damage Bonus] per Power Charge when used by Traps","cat":"repoe_stats_by_file","src":"repoe_poe2/stats_by_file.json"}
```

### 41. [Bleeding] you inflict deals damage {0}% faster per [Charges|Frenzy Charge]

- Match score: `140`
- `k`: [Bleeding] you inflict deals damage {0}% faster per [Charges|Frenzy Charge]
- `n`: [Bleeding] you inflict deals damage {0}% faster per [Charges|Frenzy Charge]
- `cat`: repoe_stats_by_file
- `src`: repoe_poe2/stats_by_file.json

```json
{"k":"[Bleeding] you inflict deals damage {0}% faster per [Charges|Frenzy Charge]","n":"[Bleeding] you inflict deals damage {0}% faster per [Charges|Frenzy Charge]","cat":"repoe_stats_by_file","src":"repoe_poe2/stats_by_file.json"}
```

### 42. [Buff] duration is {0} second per [Charges|Frenzy Charge] consumed

- Match score: `140`
- `k`: [Buff] duration is {0} second per [Charges|Frenzy Charge] consumed
- `n`: [Buff] duration is {0} second per [Charges|Frenzy Charge] consumed
- `cat`: repoe_stats_by_file
- `src`: repoe_poe2/stats_by_file.json

```json
{"k":"[Buff] duration is {0} second per [Charges|Frenzy Charge] consumed","n":"[Buff] duration is {0} second per [Charges|Frenzy Charge] consumed","cat":"repoe_stats_by_file","src":"repoe_poe2/stats_by_file.json"}
```

### 43. [Buff] duration is {0} seconds per [Charges|Frenzy Charge] consumed

- Match score: `140`
- `k`: [Buff] duration is {0} seconds per [Charges|Frenzy Charge] consumed
- `n`: [Buff] duration is {0} seconds per [Charges|Frenzy Charge] consumed
- `cat`: repoe_stats_by_file
- `src`: repoe_poe2/stats_by_file.json

```json
{"k":"[Buff] duration is {0} seconds per [Charges|Frenzy Charge] consumed","n":"[Buff] duration is {0} seconds per [Charges|Frenzy Charge] consumed","cat":"repoe_stats_by_file","src":"repoe_poe2/stats_by_file.json"}
```

### 44. [Buff] duration is {0} seconds per [Charges|Power Charge] Consumed

- Match score: `140`
- `k`: [Buff] duration is {0} seconds per [Charges|Power Charge] Consumed
- `n`: [Buff] duration is {0} seconds per [Charges|Power Charge] Consumed
- `cat`: repoe_stats_by_file
- `src`: repoe_poe2/stats_by_file.json

```json
{"k":"[Buff] duration is {0} seconds per [Charges|Power Charge] Consumed","n":"[Buff] duration is {0} seconds per [Charges|Power Charge] Consumed","cat":"repoe_stats_by_file","src":"repoe_poe2/stats_by_file.json"}
```

### 45. [Buff] duration per [Charges|Frenzy Charge]@{0}s

- Match score: `140`
- `k`: [Buff] duration per [Charges|Frenzy Charge]@{0}s
- `n`: [Buff] duration per [Charges|Frenzy Charge]@{0}s
- `cat`: repoe_stats_by_file
- `src`: repoe_poe2/stats_by_file.json

```json
{"k":"[Buff] duration per [Charges|Frenzy Charge]@{0}s","n":"[Buff] duration per [Charges|Frenzy Charge]@{0}s","cat":"repoe_stats_by_file","src":"repoe_poe2/stats_by_file.json"}
```

### 46. [Buff] duration per [Charges|Power Charge]@{0}s

- Match score: `140`
- `k`: [Buff] duration per [Charges|Power Charge]@{0}s
- `n`: [Buff] duration per [Charges|Power Charge]@{0}s
- `cat`: repoe_stats_by_file
- `src`: repoe_poe2/stats_by_file.json

```json
{"k":"[Buff] duration per [Charges|Power Charge]@{0}s","n":"[Buff] duration per [Charges|Power Charge]@{0}s","cat":"repoe_stats_by_file","src":"repoe_poe2/stats_by_file.json"}
```

### 47. [Buff] grants {0} to {1} Added [Sword] [Attack|Attack] [Physical] damage per [Charges|Frenzy Charge] Consumed, up to your maximum [Charges|Frenzy Charges]

- Match score: `140`
- `k`: [Buff] grants {0} to {1} Added [Sword] [Attack|Attack] [Physical] damage per [Charges|Frenzy Charge] Consumed, up to your maximum [Charges|Frenzy Charges]
- `n`: [Buff] grants {0} to {1} Added [Sword] [Attack|Attack] [Physical] damage per [Charges|Frenzy Charge] Consumed, up to your maximum [Charges|Frenzy Charges]
- `cat`: repoe_stats_by_file
- `src`: repoe_poe2/stats_by_file.json

```json
{"k":"[Buff] grants {0} to {1} Added [Sword] [Attack|Attack] [Physical] damage per [Charges|Frenzy Charge] Consumed, up to your maximum [Charges|Frenzy Charges]","n":"[Buff] grants {0} to {1} Added [Sword] [Attack|Attack] [Physical] damage per [Charges|Frenzy Charge] Consumed, up to your maximum [Charges|Frenzy Charges]","cat":"repoe_stats_by_file","src":"repoe_poe2/stats_by_file.json"}
```

### 48. [Flask|Flasks] gain {1} Charges when you take a [Critical|Critical Hit]

- Match score: `140`
- `k`: [Flask|Flasks] gain {1} Charges when you take a [Critical|Critical Hit]
- `n`: [Flask|Flasks] gain {1} Charges when you take a [Critical|Critical Hit]
- `cat`: repoe_stats_by_file
- `src`: repoe_poe2/stats_by_file.json

```json
{"k":"[Flask|Flasks] gain {1} Charges when you take a [Critical|Critical Hit]","n":"[Flask|Flasks] gain {1} Charges when you take a [Critical|Critical Hit]","cat":"repoe_stats_by_file","src":"repoe_poe2/stats_by_file.json"}
```

### 49. [Gain] {0}% of [Lightning|Lightning] Damage as [Chaos|Chaos] Damage per [Charges|Power Charge]

- Match score: `140`
- `k`: [Gain] {0}% of [Lightning|Lightning] Damage as [Chaos|Chaos] Damage per [Charges|Power Charge]
- `n`: [Gain] {0}% of [Lightning|Lightning] Damage as [Chaos|Chaos] Damage per [Charges|Power Charge]
- `cat`: repoe_stats_by_file
- `src`: repoe_poe2/stats_by_file.json

```json
{"k":"[Gain] {0}% of [Lightning|Lightning] Damage as [Chaos|Chaos] Damage per [Charges|Power Charge]","n":"[Gain] {0}% of [Lightning|Lightning] Damage as [Chaos|Chaos] Damage per [Charges|Power Charge]","cat":"repoe_stats_by_file","src":"repoe_poe2/stats_by_file.json"}
```

### 50. [Gain] {0}% of [Physical] Damage as Extra [Chaos] Damage while at maximum [Charges|Power Charges]

- Match score: `140`
- `k`: [Gain] {0}% of [Physical] Damage as Extra [Chaos] Damage while at maximum [Charges|Power Charges]
- `n`: [Gain] {0}% of [Physical] Damage as Extra [Chaos] Damage while at maximum [Charges|Power Charges]
- `cat`: repoe_stats_by_file
- `src`: repoe_poe2/stats_by_file.json

```json
{"k":"[Gain] {0}% of [Physical] Damage as Extra [Chaos] Damage while at maximum [Charges|Power Charges]","n":"[Gain] {0}% of [Physical] Damage as Extra [Chaos] Damage while at maximum [Charges|Power Charges]","cat":"repoe_stats_by_file","src":"repoe_poe2/stats_by_file.json"}
```

### 51. [Gain] {0}% of Damage as Extra [Fire] Damage if you've consumed an [Charges|Endurance Charge] in the past 8 seconds

- Match score: `140`
- `k`: [Gain] {0}% of Damage as Extra [Fire] Damage if you've consumed an [Charges|Endurance Charge] in the past 8 seconds
- `n`: [Gain] {0}% of Damage as Extra [Fire] Damage if you've consumed an [Charges|Endurance Charge] in the past 8 seconds
- `cat`: repoe_stats_by_file
- `src`: repoe_poe2/stats_by_file.json

```json
{"k":"[Gain] {0}% of Damage as Extra [Fire] Damage if you've consumed an [Charges|Endurance Charge] in the past 8 seconds","n":"[Gain] {0}% of Damage as Extra [Fire] Damage if you've consumed an [Charges|Endurance Charge] in the past 8 seconds","cat":"repoe_stats_by_file","src":"repoe_poe2/stats_by_file.json"}
```

### 52. [Gain] {0}% of Damage as Extra [Fire] Damage per [Charges|Endurance Charge] consumed [Recently]

- Match score: `140`
- `k`: [Gain] {0}% of Damage as Extra [Fire] Damage per [Charges|Endurance Charge] consumed [Recently]
- `n`: [Gain] {0}% of Damage as Extra [Fire] Damage per [Charges|Endurance Charge] consumed [Recently]
- `cat`: repoe_stats_by_file
- `src`: repoe_poe2/stats_by_file.json

```json
{"k":"[Gain] {0}% of Damage as Extra [Fire] Damage per [Charges|Endurance Charge] consumed [Recently]","n":"[Gain] {0}% of Damage as Extra [Fire] Damage per [Charges|Endurance Charge] consumed [Recently]","cat":"repoe_stats_by_file","src":"repoe_poe2/stats_by_file.json"}
```

### 53. [Lightning|Lightning] damage per [Charges|Power Charge]@{0}–{1}

- Match score: `140`
- `k`: [Lightning|Lightning] damage per [Charges|Power Charge]@{0}–{1}
- `n`: [Lightning|Lightning] damage per [Charges|Power Charge]@{0}–{1}
- `cat`: repoe_stats_by_file
- `src`: repoe_poe2/stats_by_file.json

```json
{"k":"[Lightning|Lightning] damage per [Charges|Power Charge]@{0}–{1}","n":"[Lightning|Lightning] damage per [Charges|Power Charge]@{0}–{1}","cat":"repoe_stats_by_file","src":"repoe_poe2/stats_by_file.json"}
```

### 54. [Spell|Spells] which do not already consume [Charges|Power Charges] consume a [Charges|Power Charge] if able to deal {0}% less Damage

- Match score: `140`
- `k`: [Spell|Spells] which do not already consume [Charges|Power Charges] consume a [Charges|Power Charge] if able to deal {0}% less Damage
- `n`: [Spell|Spells] which do not already consume [Charges|Power Charges] consume a [Charges|Power Charge] if able to deal {0}% less Damage
- `cat`: repoe_stats_by_file
- `src`: repoe_poe2/stats_by_file.json

```json
{"k":"[Spell|Spells] which do not already consume [Charges|Power Charges] consume a [Charges|Power Charge] if able to deal {0}% less Damage","n":"[Spell|Spells] which do not already consume [Charges|Power Charges] consume a [Charges|Power Charge] if able to deal {0}% less Damage","cat":"repoe_stats_by_file","src":"repoe_poe2/stats_by_file.json"}
```

### 55. [Spell|Spells] which do not already consume [Charges|Power Charges] consume a [Charges|Power Charge] if able to deal {0}% more Damage

- Match score: `140`
- `k`: [Spell|Spells] which do not already consume [Charges|Power Charges] consume a [Charges|Power Charge] if able to deal {0}% more Damage
- `n`: [Spell|Spells] which do not already consume [Charges|Power Charges] consume a [Charges|Power Charge] if able to deal {0}% more Damage
- `cat`: repoe_stats_by_file
- `src`: repoe_poe2/stats_by_file.json

```json
{"k":"[Spell|Spells] which do not already consume [Charges|Power Charges] consume a [Charges|Power Charge] if able to deal {0}% more Damage","n":"[Spell|Spells] which do not already consume [Charges|Power Charges] consume a [Charges|Power Charge] if able to deal {0}% more Damage","cat":"repoe_stats_by_file","src":"repoe_poe2/stats_by_file.json"}
```

### 56. [Strike|Strikes] {0} time per [Charges|Frenzy Charge] Consumed, with {1}% more Attack Speed

- Match score: `140`
- `k`: [Strike|Strikes] {0} time per [Charges|Frenzy Charge] Consumed, with {1}% more Attack Speed
- `n`: [Strike|Strikes] {0} time per [Charges|Frenzy Charge] Consumed, with {1}% more Attack Speed
- `cat`: repoe_stats_by_file
- `src`: repoe_poe2/stats_by_file.json

```json
{"k":"[Strike|Strikes] {0} time per [Charges|Frenzy Charge] Consumed, with {1}% more Attack Speed","n":"[Strike|Strikes] {0} time per [Charges|Frenzy Charge] Consumed, with {1}% more Attack Speed","cat":"repoe_stats_by_file","src":"repoe_poe2/stats_by_file.json"}
```

### 57. [Strike|Strikes] {0} times per [Charges|Frenzy Charge] Consumed, with {1}% more Attack Speed

- Match score: `140`
- `k`: [Strike|Strikes] {0} times per [Charges|Frenzy Charge] Consumed, with {1}% more Attack Speed
- `n`: [Strike|Strikes] {0} times per [Charges|Frenzy Charge] Consumed, with {1}% more Attack Speed
- `cat`: repoe_stats_by_file
- `src`: repoe_poe2/stats_by_file.json

```json
{"k":"[Strike|Strikes] {0} times per [Charges|Frenzy Charge] Consumed, with {1}% more Attack Speed","n":"[Strike|Strikes] {0} times per [Charges|Frenzy Charge] Consumed, with {1}% more Attack Speed","cat":"repoe_stats_by_file","src":"repoe_poe2/stats_by_file.json"}
```

### 58. Avoid Elemental Damage from Hits while you have Frenzy Charges

- Match score: `140`
- `k`: Avoid Elemental Damage from Hits while you have Frenzy Charges
- `n`: Avoid Elemental Damage from Hits while you have Frenzy Charges
- `cat`: repoe_stats_by_file
- `src`: repoe_poe2/stats_by_file.json

```json
{"k":"Avoid Elemental Damage from Hits while you have Frenzy Charges","n":"Avoid Elemental Damage from Hits while you have Frenzy Charges","cat":"repoe_stats_by_file","src":"repoe_poe2/stats_by_file.json"}
```

### 59. Buff duration is {0} seconds per [Charges|Power Charge] Consumed

- Match score: `140`
- `k`: Buff duration is {0} seconds per [Charges|Power Charge] Consumed
- `n`: Buff duration is {0} seconds per [Charges|Power Charge] Consumed
- `cat`: repoe_stats_by_file
- `src`: repoe_poe2/stats_by_file.json

```json
{"k":"Buff duration is {0} seconds per [Charges|Power Charge] Consumed","n":"Buff duration is {0} seconds per [Charges|Power Charge] Consumed","cat":"repoe_stats_by_file","src":"repoe_poe2/stats_by_file.json"}
```

### 60. Buff duration per [Charges|Power Charge]@{0}s

- Match score: `140`
- `k`: Buff duration per [Charges|Power Charge]@{0}s
- `n`: Buff duration per [Charges|Power Charge]@{0}s
- `cat`: repoe_stats_by_file
- `src`: repoe_poe2/stats_by_file.json

```json
{"k":"Buff duration per [Charges|Power Charge]@{0}s","n":"Buff duration per [Charges|Power Charge]@{0}s","cat":"repoe_stats_by_file","src":"repoe_poe2/stats_by_file.json"}
```

### 61. Buff grants {0} to {1} Added [Quarterstaff|Quarterstaff] [Attack|Attack] [Lightning|Lightning] damage per [Charges|Power Charge] Consumed, up to your maximum [Charges|Power Charges]

- Match score: `140`
- `k`: Buff grants {0} to {1} Added [Quarterstaff|Quarterstaff] [Attack|Attack] [Lightning|Lightning] damage per [Charges|Power Charge] Consumed, up to your maximum [Charges|Power Charges]
- `n`: Buff grants {0} to {1} Added [Quarterstaff|Quarterstaff] [Attack|Attack] [Lightning|Lightning] damage per [Charges|Power Charge] Consumed, up to your maximum [Charges|Power Charges]
- `cat`: repoe_stats_by_file
- `src`: repoe_poe2/stats_by_file.json

```json
{"k":"Buff grants {0} to {1} Added [Quarterstaff|Quarterstaff] [Attack|Attack] [Lightning|Lightning] damage per [Charges|Power Charge] Consumed, up to your maximum [Charges|Power Charges]","n":"Buff grants {0} to {1} Added [Quarterstaff|Quarterstaff] [Attack|Attack] [Lightning|Lightning] damage per [Charges|Power Charge] Consumed, up to your maximum [Charges|Power Charges]","cat":"repoe_stats_by_file","src":"repoe_poe2/stats_by_file.json"}
```

### 62. Can [Attack] as though using a [Quarterstaff] while both of your hand slots are empty
[UnarmedAttack|Unarmed Attacks] that would use an [Equipped] [Quarterstaff]'s damage have:
• Base [UnarmedDamage|Unarmed] [Physical] damage replaced with damage based on their Skill Level
• 1% more [Attack] Speed per 75 [ItemEvasion|Item Evasion] on [EquipArmour|Equipped Armour Items]
• +0.1% to [Critical|Critical Hit Chance] per 10 [ItemEnergyShield|Item Energy Shield] on [EquipArmour|Equipped Armour Items]

- Match score: `140`
- `k`: Can [Attack] as though using a [Quarterstaff] while both of your hand slots are empty
[UnarmedAttack|Unarmed Attacks] that would use an [Equipped] [Quarterstaff]'s damage have:
• Base [UnarmedDamage|Unarmed] [Physical] damage replaced with damage based on their Skill Level
• 1% more [Attack] Speed per 75 [ItemEvasion|Item Evasion] on [EquipArmour|Equipped Armour Items]
• +0.1% to [Critical|Critical Hit Chance] per 10 [ItemEnergyShield|Item Energy Shield] on [EquipArmour|Equipped Armour Items]
- `n`: Can [Attack] as though using a [Quarterstaff] while both of your hand slots are empty
[UnarmedAttack|Unarmed Attacks] that would use an [Equipped] [Quarterstaff]'s damage have:
• Base [UnarmedDamage|Unarmed] [Physical] damage replaced with damage based on their Skill Level
• 1% more [Attack] Speed per 75 [ItemEvasion|Item Evasion] on [EquipArmour|Equipped Armour Items]
• +0.1% to [Critical|Critical Hit Chance] per 10 [ItemEnergyShield|Item Energy Shield] on [EquipArmour|Equipped Armour Items]
- `cat`: repoe_stats_by_file
- `src`: repoe_poe2/stats_by_file.json

```json
{"k":"Can [Attack] as though using a [Quarterstaff] while both of your hand slots are empty\n[UnarmedAttack|Unarmed Attacks] that would use an [Equipped] [Quarterstaff]'s damage have:\n• Base [UnarmedDamage|Unarmed] [Physical] damage replaced with damage based on their Skill Level\n• 1% more [Attack] Speed per 75 [ItemEvasion|Item Evasion] on [EquipArmour|Equipped Armour Items]\n• +0.1% to [Critical|Critical Hit Chance] per 10 [ItemEnergyShield|Item Energy Shield] on [EquipArmour|Equipped Armour Items]","n":"Can [Attack] as though using a [Quarterstaff] while both of your hand slots are empty\n[UnarmedAttack|Unarmed Attacks] that would use an [Equipped] [Quarterstaff]'s damage have:\n• Base [UnarmedDamage|Unarmed] [Physical] damage replaced with damage based on their Skill Level\n• 1% more [Attack] Speed per 75 [ItemEvasion|Item Evasion] on [EquipArmour|Equipped Armour Items]\n• +0.1% to...[trimmed]
```

### 63. Cold Snap grants Power Charges instead of Frenzy Charges when Enemies die in its Area
Cold Snap's Cooldown can be bypassed by Power Charges instead of Frenzy Charges

- Match score: `140`
- `k`: Cold Snap grants Power Charges instead of Frenzy Charges when Enemies die in its Area
Cold Snap's Cooldown can be bypassed by Power Charges instead of Frenzy Charges
- `n`: Cold Snap grants Power Charges instead of Frenzy Charges when Enemies die in its Area
Cold Snap's Cooldown can be bypassed by Power Charges instead of Frenzy Charges
- `cat`: repoe_stats_by_file
- `src`: repoe_poe2/stats_by_file.json

```json
{"k":"Cold Snap grants Power Charges instead of Frenzy Charges when Enemies die in its Area\nCold Snap's Cooldown can be bypassed by Power Charges instead of Frenzy Charges","n":"Cold Snap grants Power Charges instead of Frenzy Charges when Enemies die in its Area\nCold Snap's Cooldown can be bypassed by Power Charges instead of Frenzy Charges","cat":"repoe_stats_by_file","src":"repoe_poe2/stats_by_file.json"}
```

### 64. Consumes all [Charges|Endurance Charges] to increase [Warcry] duration by {0}% per charge

- Match score: `140`
- `k`: Consumes all [Charges|Endurance Charges] to increase [Warcry] duration by {0}% per charge
- `n`: Consumes all [Charges|Endurance Charges] to increase [Warcry] duration by {0}% per charge
- `cat`: repoe_stats_by_file
- `src`: repoe_poe2/stats_by_file.json

```json
{"k":"Consumes all [Charges|Endurance Charges] to increase [Warcry] duration by {0}% per charge","n":"Consumes all [Charges|Endurance Charges] to increase [Warcry] duration by {0}% per charge","cat":"repoe_stats_by_file","src":"repoe_poe2/stats_by_file.json"}
```

### 65. Damage per [Charges|Power Charge] Consumed@{0}

- Match score: `140`
- `k`: Damage per [Charges|Power Charge] Consumed@{0}
- `n`: Damage per [Charges|Power Charge] Consumed@{0}
- `cat`: repoe_stats_by_file
- `src`: repoe_poe2/stats_by_file.json

```json
{"k":"Damage per [Charges|Power Charge] Consumed@{0}","n":"Damage per [Charges|Power Charge] Consumed@{0}","cat":"repoe_stats_by_file","src":"repoe_poe2/stats_by_file.json"}
```

### 66. Damaging [Attack|Attacks] which do not already consume [Charges|Endurance Charges] consume an [Charges|Endurance Charges] if able to [Gain] {0}% of damage as [Chaos] damage

- Match score: `140`
- `k`: Damaging [Attack|Attacks] which do not already consume [Charges|Endurance Charges] consume an [Charges|Endurance Charges] if able to [Gain] {0}% of damage as [Chaos] damage
- `n`: Damaging [Attack|Attacks] which do not already consume [Charges|Endurance Charges] consume an [Charges|Endurance Charges] if able to [Gain] {0}% of damage as [Chaos] damage
- `cat`: repoe_stats_by_file
- `src`: repoe_poe2/stats_by_file.json

```json
{"k":"Damaging [Attack|Attacks] which do not already consume [Charges|Endurance Charges] consume an [Charges|Endurance Charges] if able to [Gain] {0}% of damage as [Chaos] damage","n":"Damaging [Attack|Attacks] which do not already consume [Charges|Endurance Charges] consume an [Charges|Endurance Charges] if able to [Gain] {0}% of damage as [Chaos] damage","cat":"repoe_stats_by_file","src":"repoe_poe2/stats_by_file.json"}
```

### 67. Damaging [Attack|Attacks] which do not already consume [Charges|Endurance Charges] consume an [Charges|Endurance Charges] if able to deal {0}% less Damage

- Match score: `140`
- `k`: Damaging [Attack|Attacks] which do not already consume [Charges|Endurance Charges] consume an [Charges|Endurance Charges] if able to deal {0}% less Damage
- `n`: Damaging [Attack|Attacks] which do not already consume [Charges|Endurance Charges] consume an [Charges|Endurance Charges] if able to deal {0}% less Damage
- `cat`: repoe_stats_by_file
- `src`: repoe_poe2/stats_by_file.json

```json
{"k":"Damaging [Attack|Attacks] which do not already consume [Charges|Endurance Charges] consume an [Charges|Endurance Charges] if able to deal {0}% less Damage","n":"Damaging [Attack|Attacks] which do not already consume [Charges|Endurance Charges] consume an [Charges|Endurance Charges] if able to deal {0}% less Damage","cat":"repoe_stats_by_file","src":"repoe_poe2/stats_by_file.json"}
```

### 68. Damaging [Attack|Attacks] which do not already consume [Charges|Endurance Charges] consume an [Charges|Endurance Charges] if able to deal {0}% more Damage

- Match score: `140`
- `k`: Damaging [Attack|Attacks] which do not already consume [Charges|Endurance Charges] consume an [Charges|Endurance Charges] if able to deal {0}% more Damage
- `n`: Damaging [Attack|Attacks] which do not already consume [Charges|Endurance Charges] consume an [Charges|Endurance Charges] if able to deal {0}% more Damage
- `cat`: repoe_stats_by_file
- `src`: repoe_poe2/stats_by_file.json

```json
{"k":"Damaging [Attack|Attacks] which do not already consume [Charges|Endurance Charges] consume an [Charges|Endurance Charges] if able to deal {0}% more Damage","n":"Damaging [Attack|Attacks] which do not already consume [Charges|Endurance Charges] consume an [Charges|Endurance Charges] if able to deal {0}% more Damage","cat":"repoe_stats_by_file","src":"repoe_poe2/stats_by_file.json"}
```

### 69. Deals {0} to {1} base [Lightning|Lightning] Damage per [Charges|Power Charge] removed

- Match score: `140`
- `k`: Deals {0} to {1} base [Lightning|Lightning] Damage per [Charges|Power Charge] removed
- `n`: Deals {0} to {1} base [Lightning|Lightning] Damage per [Charges|Power Charge] removed
- `cat`: repoe_stats_by_file
- `src`: repoe_poe2/stats_by_file.json

```json
{"k":"Deals {0} to {1} base [Lightning|Lightning] Damage per [Charges|Power Charge] removed","n":"Deals {0} to {1} base [Lightning|Lightning] Damage per [Charges|Power Charge] removed","cat":"repoe_stats_by_file","src":"repoe_poe2/stats_by_file.json"}
```

### 70. Deals {0}% more damage when Consuming a [Charges|Frenzy Charge]

- Match score: `140`
- `k`: Deals {0}% more damage when Consuming a [Charges|Frenzy Charge]
- `n`: Deals {0}% more damage when Consuming a [Charges|Frenzy Charge]
- `cat`: repoe_stats_by_file
- `src`: repoe_poe2/stats_by_file.json

```json
{"k":"Deals {0}% more damage when Consuming a [Charges|Frenzy Charge]","n":"Deals {0}% more damage when Consuming a [Charges|Frenzy Charge]","cat":"repoe_stats_by_file","src":"repoe_poe2/stats_by_file.json"}
```

### 71. Duration per [Charges|Endurance Charge] Consumed@{0}%

- Match score: `140`
- `k`: Duration per [Charges|Endurance Charge] Consumed@{0}%
- `n`: Duration per [Charges|Endurance Charge] Consumed@{0}%
- `cat`: repoe_stats_by_file
- `src`: repoe_poe2/stats_by_file.json

```json
{"k":"Duration per [Charges|Endurance Charge] Consumed@{0}%","n":"Duration per [Charges|Endurance Charge] Consumed@{0}%","cat":"repoe_stats_by_file","src":"repoe_poe2/stats_by_file.json"}
```

### 72. Flicker Strike and Vigilant Strike's Cooldown can be bypassed by Power Charges instead of Frenzy or Endurance Charges

- Match score: `140`
- `k`: Flicker Strike and Vigilant Strike's Cooldown can be bypassed by Power Charges instead of Frenzy or Endurance Charges
- `n`: Flicker Strike and Vigilant Strike's Cooldown can be bypassed by Power Charges instead of Frenzy or Endurance Charges
- `cat`: repoe_stats_by_file
- `src`: repoe_poe2/stats_by_file.json

```json
{"k":"Flicker Strike and Vigilant Strike's Cooldown can be bypassed by Power Charges instead of Frenzy or Endurance Charges","n":"Flicker Strike and Vigilant Strike's Cooldown can be bypassed by Power Charges instead of Frenzy or Endurance Charges","cat":"repoe_stats_by_file","src":"repoe_poe2/stats_by_file.json"}
```

### 73. For each colour of Socketed Support Gem that is most numerous, gain:
•Red: [Hit|Hits] against you have no [CriticalDamageBonus|Critical Damage Bonus]
•Blue: Skills have {1}% less cost
•Green: {2}% less Movement Speed Penalty from using Skills while Moving

- Match score: `140`
- `k`: For each colour of Socketed Support Gem that is most numerous, gain:
•Red: [Hit|Hits] against you have no [CriticalDamageBonus|Critical Damage Bonus]
•Blue: Skills have {1}% less cost
•Green: {2}% less Movement Speed Penalty from using Skills while Moving
- `n`: For each colour of Socketed Support Gem that is most numerous, gain:
•Red: [Hit|Hits] against you have no [CriticalDamageBonus|Critical Damage Bonus]
•Blue: Skills have {1}% less cost
•Green: {2}% less Movement Speed Penalty from using Skills while Moving
- `cat`: repoe_stats_by_file
- `src`: repoe_poe2/stats_by_file.json

```json
{"k":"For each colour of Socketed Support Gem that is most numerous, gain:\n•Red: [Hit|Hits] against you have no [CriticalDamageBonus|Critical Damage Bonus]\n•Blue: Skills have {1}% less cost\n•Green: {2}% less Movement Speed Penalty from using Skills while Moving","n":"For each colour of Socketed Support Gem that is most numerous, gain:\n•Red: [Hit|Hits] against you have no [CriticalDamageBonus|Critical Damage Bonus]\n•Blue: Skills have {1}% less cost\n•Green: {2}% less Movement Speed Penalty from using Skills while Moving","cat":"repoe_stats_by_file","src":"repoe_poe2/stats_by_file.json"}
```

### 74. For each colour of Socketed Support Gem that is most numerous, gain:
•Red: [Hit|Hits] against you have no [CriticalDamageBonus|Critical Damage Bonus]
•Blue: Skills have {1}% less cost
•Green: {2}% more Movement Speed Penalty from using Skills while Moving

- Match score: `140`
- `k`: For each colour of Socketed Support Gem that is most numerous, gain:
•Red: [Hit|Hits] against you have no [CriticalDamageBonus|Critical Damage Bonus]
•Blue: Skills have {1}% less cost
•Green: {2}% more Movement Speed Penalty from using Skills while Moving
- `n`: For each colour of Socketed Support Gem that is most numerous, gain:
•Red: [Hit|Hits] against you have no [CriticalDamageBonus|Critical Damage Bonus]
•Blue: Skills have {1}% less cost
•Green: {2}% more Movement Speed Penalty from using Skills while Moving
- `cat`: repoe_stats_by_file
- `src`: repoe_poe2/stats_by_file.json

```json
{"k":"For each colour of Socketed Support Gem that is most numerous, gain:\n•Red: [Hit|Hits] against you have no [CriticalDamageBonus|Critical Damage Bonus]\n•Blue: Skills have {1}% less cost\n•Green: {2}% more Movement Speed Penalty from using Skills while Moving","n":"For each colour of Socketed Support Gem that is most numerous, gain:\n•Red: [Hit|Hits] against you have no [CriticalDamageBonus|Critical Damage Bonus]\n•Blue: Skills have {1}% less cost\n•Green: {2}% more Movement Speed Penalty from using Skills while Moving","cat":"repoe_stats_by_file","src":"repoe_poe2/stats_by_file.json"}
```

### 75. For each colour of Socketed Support Gem that is most numerous, gain:
•Red: [Hit|Hits] against you have no [CriticalDamageBonus|Critical Damage Bonus]
•Blue: Skills have {1}% more cost
•Green: {2}% less Movement Speed Penalty from using Skills while Moving

- Match score: `140`
- `k`: For each colour of Socketed Support Gem that is most numerous, gain:
•Red: [Hit|Hits] against you have no [CriticalDamageBonus|Critical Damage Bonus]
•Blue: Skills have {1}% more cost
•Green: {2}% less Movement Speed Penalty from using Skills while Moving
- `n`: For each colour of Socketed Support Gem that is most numerous, gain:
•Red: [Hit|Hits] against you have no [CriticalDamageBonus|Critical Damage Bonus]
•Blue: Skills have {1}% more cost
•Green: {2}% less Movement Speed Penalty from using Skills while Moving
- `cat`: repoe_stats_by_file
- `src`: repoe_poe2/stats_by_file.json

```json
{"k":"For each colour of Socketed Support Gem that is most numerous, gain:\n•Red: [Hit|Hits] against you have no [CriticalDamageBonus|Critical Damage Bonus]\n•Blue: Skills have {1}% more cost\n•Green: {2}% less Movement Speed Penalty from using Skills while Moving","n":"For each colour of Socketed Support Gem that is most numerous, gain:\n•Red: [Hit|Hits] against you have no [CriticalDamageBonus|Critical Damage Bonus]\n•Blue: Skills have {1}% more cost\n•Green: {2}% less Movement Speed Penalty from using Skills while Moving","cat":"repoe_stats_by_file","src":"repoe_poe2/stats_by_file.json"}
```

### 76. For each colour of Socketed Support Gem that is most numerous, gain:
•Red: [Hit|Hits] against you have no [CriticalDamageBonus|Critical Damage Bonus]
•Blue: Skills have {1}% more cost
•Green: {2}% more Movement Speed Penalty from using Skills while Moving

- Match score: `140`
- `k`: For each colour of Socketed Support Gem that is most numerous, gain:
•Red: [Hit|Hits] against you have no [CriticalDamageBonus|Critical Damage Bonus]
•Blue: Skills have {1}% more cost
•Green: {2}% more Movement Speed Penalty from using Skills while Moving
- `n`: For each colour of Socketed Support Gem that is most numerous, gain:
•Red: [Hit|Hits] against you have no [CriticalDamageBonus|Critical Damage Bonus]
•Blue: Skills have {1}% more cost
•Green: {2}% more Movement Speed Penalty from using Skills while Moving
- `cat`: repoe_stats_by_file
- `src`: repoe_poe2/stats_by_file.json

```json
{"k":"For each colour of Socketed Support Gem that is most numerous, gain:\n•Red: [Hit|Hits] against you have no [CriticalDamageBonus|Critical Damage Bonus]\n•Blue: Skills have {1}% more cost\n•Green: {2}% more Movement Speed Penalty from using Skills while Moving","n":"For each colour of Socketed Support Gem that is most numerous, gain:\n•Red: [Hit|Hits] against you have no [CriticalDamageBonus|Critical Damage Bonus]\n•Blue: Skills have {1}% more cost\n•Green: {2}% more Movement Speed Penalty from using Skills while Moving","cat":"repoe_stats_by_file","src":"repoe_poe2/stats_by_file.json"}
```

### 77. Gain a Frenzy Charge for each Enemy you hit with a [Critical|Critical Hit]

- Match score: `140`
- `k`: Gain a Frenzy Charge for each Enemy you hit with a [Critical|Critical Hit]
- `n`: Gain a Frenzy Charge for each Enemy you hit with a [Critical|Critical Hit]
- `cat`: repoe_stats_by_file
- `src`: repoe_poe2/stats_by_file.json

```json
{"k":"Gain a Frenzy Charge for each Enemy you hit with a [Critical|Critical Hit]","n":"Gain a Frenzy Charge for each Enemy you hit with a [Critical|Critical Hit]","cat":"repoe_stats_by_file","src":"repoe_poe2/stats_by_file.json"}
```

### 78. Gain a Frenzy Charge on [Critical|Critical Hit]

- Match score: `140`
- `k`: Gain a Frenzy Charge on [Critical|Critical Hit]
- `n`: Gain a Frenzy Charge on [Critical|Critical Hit]
- `cat`: repoe_stats_by_file
- `src`: repoe_poe2/stats_by_file.json

```json
{"k":"Gain a Frenzy Charge on [Critical|Critical Hit]","n":"Gain a Frenzy Charge on [Critical|Critical Hit]","cat":"repoe_stats_by_file","src":"repoe_poe2/stats_by_file.json"}
```

### 79. Gain a Frenzy Charge on reaching Maximum Power Charges

- Match score: `140`
- `k`: Gain a Frenzy Charge on reaching Maximum Power Charges
- `n`: Gain a Frenzy Charge on reaching Maximum Power Charges
- `cat`: repoe_stats_by_file
- `src`: repoe_poe2/stats_by_file.json

```json
{"k":"Gain a Frenzy Charge on reaching Maximum Power Charges","n":"Gain a Frenzy Charge on reaching Maximum Power Charges","cat":"repoe_stats_by_file","src":"repoe_poe2/stats_by_file.json"}
```

### 80. Gain a Power Charge for each Enemy you hit with a [Critical|Critical Hit]

- Match score: `140`
- `k`: Gain a Power Charge for each Enemy you hit with a [Critical|Critical Hit]
- `n`: Gain a Power Charge for each Enemy you hit with a [Critical|Critical Hit]
- `cat`: repoe_stats_by_file
- `src`: repoe_poe2/stats_by_file.json

```json
{"k":"Gain a Power Charge for each Enemy you hit with a [Critical|Critical Hit]","n":"Gain a Power Charge for each Enemy you hit with a [Critical|Critical Hit]","cat":"repoe_stats_by_file","src":"repoe_poe2/stats_by_file.json"}
```

### 81. Gain a Power Charge on [Critical|Critical Hit]

- Match score: `140`
- `k`: Gain a Power Charge on [Critical|Critical Hit]
- `n`: Gain a Power Charge on [Critical|Critical Hit]
- `cat`: repoe_stats_by_file
- `src`: repoe_poe2/stats_by_file.json

```json
{"k":"Gain a Power Charge on [Critical|Critical Hit]","n":"Gain a Power Charge on [Critical|Critical Hit]","cat":"repoe_stats_by_file","src":"repoe_poe2/stats_by_file.json"}
```

### 82. Gain a Power Charge on [Melee] [Critical|Critical Hit]

- Match score: `140`
- `k`: Gain a Power Charge on [Melee] [Critical|Critical Hit]
- `n`: Gain a Power Charge on [Melee] [Critical|Critical Hit]
- `cat`: repoe_stats_by_file
- `src`: repoe_poe2/stats_by_file.json

```json
{"k":"Gain a Power Charge on [Melee] [Critical|Critical Hit]","n":"Gain a Power Charge on [Melee] [Critical|Critical Hit]","cat":"repoe_stats_by_file","src":"repoe_poe2/stats_by_file.json"}
```

### 83. Gain a Power Charge on Non-[Critical|Critical Hit]

- Match score: `140`
- `k`: Gain a Power Charge on Non-[Critical|Critical Hit]
- `n`: Gain a Power Charge on Non-[Critical|Critical Hit]
- `cat`: repoe_stats_by_file
- `src`: repoe_poe2/stats_by_file.json

```json
{"k":"Gain a Power Charge on Non-[Critical|Critical Hit]","n":"Gain a Power Charge on Non-[Critical|Critical Hit]","cat":"repoe_stats_by_file","src":"repoe_poe2/stats_by_file.json"}
```

### 84. Gain an Endurance Charge on [Critical|Critical Hit]

- Match score: `140`
- `k`: Gain an Endurance Charge on [Critical|Critical Hit]
- `n`: Gain an Endurance Charge on [Critical|Critical Hit]
- `cat`: repoe_stats_by_file
- `src`: repoe_poe2/stats_by_file.json

```json
{"k":"Gain an Endurance Charge on [Critical|Critical Hit]","n":"Gain an Endurance Charge on [Critical|Critical Hit]","cat":"repoe_stats_by_file","src":"repoe_poe2/stats_by_file.json"}
```

### 85. Gain an Endurance Charge on [Melee] [Critical|Critical Hit]

- Match score: `140`
- `k`: Gain an Endurance Charge on [Melee] [Critical|Critical Hit]
- `n`: Gain an Endurance Charge on [Melee] [Critical|Critical Hit]
- `cat`: repoe_stats_by_file
- `src`: repoe_poe2/stats_by_file.json

```json
{"k":"Gain an Endurance Charge on [Melee] [Critical|Critical Hit]","n":"Gain an Endurance Charge on [Melee] [Critical|Critical Hit]","cat":"repoe_stats_by_file","src":"repoe_poe2/stats_by_file.json"}
```

### 86. Gain an Endurance Charge on Bow [Critical|Critical Hit]

- Match score: `140`
- `k`: Gain an Endurance Charge on Bow [Critical|Critical Hit]
- `n`: Gain an Endurance Charge on Bow [Critical|Critical Hit]
- `cat`: repoe_stats_by_file
- `src`: repoe_poe2/stats_by_file.json

```json
{"k":"Gain an Endurance Charge on Bow [Critical|Critical Hit]","n":"Gain an Endurance Charge on Bow [Critical|Critical Hit]","cat":"repoe_stats_by_file","src":"repoe_poe2/stats_by_file.json"}
```

### 87. Gain an Endurance Charge when you take a [Critical|Critical Hit]

- Match score: `140`
- `k`: Gain an Endurance Charge when you take a [Critical|Critical Hit]
- `n`: Gain an Endurance Charge when you take a [Critical|Critical Hit]
- `cat`: repoe_stats_by_file
- `src`: repoe_poe2/stats_by_file.json

```json
{"k":"Gain an Endurance Charge when you take a [Critical|Critical Hit]","n":"Gain an Endurance Charge when you take a [Critical|Critical Hit]","cat":"repoe_stats_by_file","src":"repoe_poe2/stats_by_file.json"}
```

### 88. Gain an Endurance Charge, Frenzy Charge, and Power Charge when you use a Vaal Skill

- Match score: `140`
- `k`: Gain an Endurance Charge, Frenzy Charge, and Power Charge when you use a Vaal Skill
- `n`: Gain an Endurance Charge, Frenzy Charge, and Power Charge when you use a Vaal Skill
- `cat`: repoe_stats_by_file
- `src`: repoe_poe2/stats_by_file.json

```json
{"k":"Gain an Endurance Charge, Frenzy Charge, and Power Charge when you use a Vaal Skill","n":"Gain an Endurance Charge, Frenzy Charge, and Power Charge when you use a Vaal Skill","cat":"repoe_stats_by_file","src":"repoe_poe2/stats_by_file.json"}
```

### 89. Gain {0} [Flask] Charges when you deal a [Critical|Critical Hit]

- Match score: `140`
- `k`: Gain {0} [Flask] Charges when you deal a [Critical|Critical Hit]
- `n`: Gain {0} [Flask] Charges when you deal a [Critical|Critical Hit]
- `cat`: repoe_stats_by_file
- `src`: repoe_poe2/stats_by_file.json

```json
{"k":"Gain {0} [Flask] Charges when you deal a [Critical|Critical Hit]","n":"Gain {0} [Flask] Charges when you deal a [Critical|Critical Hit]","cat":"repoe_stats_by_file","src":"repoe_poe2/stats_by_file.json"}
```

### 90. If Diamond [Flask] Charges are consumed, {0}% increased [Critical|Critical Hit] Chance

- Match score: `140`
- `k`: If Diamond [Flask] Charges are consumed, {0}% increased [Critical|Critical Hit] Chance
- `n`: If Diamond [Flask] Charges are consumed, {0}% increased [Critical|Critical Hit] Chance
- `cat`: repoe_stats_by_file
- `src`: repoe_poe2/stats_by_file.json

```json
{"k":"If Diamond [Flask] Charges are consumed, {0}% increased [Critical|Critical Hit] Chance","n":"If Diamond [Flask] Charges are consumed, {0}% increased [Critical|Critical Hit] Chance","cat":"repoe_stats_by_file","src":"repoe_poe2/stats_by_file.json"}
```

### 91. If Diamond [Flask] Charges are consumed, {0}% reduced [Critical|Critical Hit] Chance

- Match score: `140`
- `k`: If Diamond [Flask] Charges are consumed, {0}% reduced [Critical|Critical Hit] Chance
- `n`: If Diamond [Flask] Charges are consumed, {0}% reduced [Critical|Critical Hit] Chance
- `cat`: repoe_stats_by_file
- `src`: repoe_poe2/stats_by_file.json

```json
{"k":"If Diamond [Flask] Charges are consumed, {0}% reduced [Critical|Critical Hit] Chance","n":"If Diamond [Flask] Charges are consumed, {0}% reduced [Critical|Critical Hit] Chance","cat":"repoe_stats_by_file","src":"repoe_poe2/stats_by_file.json"}
```

### 92. If Poisonous Concoction or Explosive Concoction consume Charges from a Sulphur Flask, Enemies Killed by their Hits have {0}% chance to Explode, dealing 10% of their Life as Physical Damage

- Match score: `140`
- `k`: If Poisonous Concoction or Explosive Concoction consume Charges from a Sulphur Flask, Enemies Killed by their Hits have {0}% chance to Explode, dealing 10% of their Life as Physical Damage
- `n`: If Poisonous Concoction or Explosive Concoction consume Charges from a Sulphur Flask, Enemies Killed by their Hits have {0}% chance to Explode, dealing 10% of their Life as Physical Damage
- `cat`: repoe_stats_by_file
- `src`: repoe_poe2/stats_by_file.json

```json
{"k":"If Poisonous Concoction or Explosive Concoction consume Charges from a Sulphur Flask, Enemies Killed by their Hits have {0}% chance to Explode, dealing 10% of their Life as Physical Damage","n":"If Poisonous Concoction or Explosive Concoction consume Charges from a Sulphur Flask, Enemies Killed by their Hits have {0}% chance to Explode, dealing 10% of their Life as Physical Damage","cat":"repoe_stats_by_file","src":"repoe_poe2/stats_by_file.json"}
```

### 93. Immortal Call increases Duration without removing Endurance Charges

- Match score: `140`
- `k`: Immortal Call increases Duration without removing Endurance Charges
- `n`: Immortal Call increases Duration without removing Endurance Charges
- `cat`: repoe_stats_by_file
- `src`: repoe_poe2/stats_by_file.json

```json
{"k":"Immortal Call increases Duration without removing Endurance Charges","n":"Immortal Call increases Duration without removing Endurance Charges","cat":"repoe_stats_by_file","src":"repoe_poe2/stats_by_file.json"}
```

### 94. Increased [SkillSpeed|Skill Speed] with [Charges|Frenzy Charge]@{0}%

- Match score: `140`
- `k`: Increased [SkillSpeed|Skill Speed] with [Charges|Frenzy Charge]@{0}%
- `n`: Increased [SkillSpeed|Skill Speed] with [Charges|Frenzy Charge]@{0}%
- `cat`: repoe_stats_by_file
- `src`: repoe_poe2/stats_by_file.json

```json
{"k":"Increased [SkillSpeed|Skill Speed] with [Charges|Frenzy Charge]@{0}%","n":"Increased [SkillSpeed|Skill Speed] with [Charges|Frenzy Charge]@{0}%","cat":"repoe_stats_by_file","src":"repoe_poe2/stats_by_file.json"}
```

### 95. Increases to [Attack] Speed apply to [CriticalDamageBonus|Critical Damage Bonus]

- Match score: `140`
- `k`: Increases to [Attack] Speed apply to [CriticalDamageBonus|Critical Damage Bonus]
- `n`: Increases to [Attack] Speed apply to [CriticalDamageBonus|Critical Damage Bonus]
- `cat`: repoe_stats_by_file
- `src`: repoe_poe2/stats_by_file.json

```json
{"k":"Increases to [Attack] Speed apply to [CriticalDamageBonus|Critical Damage Bonus]","n":"Increases to [Attack] Speed apply to [CriticalDamageBonus|Critical Damage Bonus]","cat":"repoe_stats_by_file","src":"repoe_poe2/stats_by_file.json"}
```

### 96. Less duration when consuming a [Charges|Power Charge]@{0}%

- Match score: `140`
- `k`: Less duration when consuming a [Charges|Power Charge]@{0}%
- `n`: Less duration when consuming a [Charges|Power Charge]@{0}%
- `cat`: repoe_stats_by_file
- `src`: repoe_poe2/stats_by_file.json

```json
{"k":"Less duration when consuming a [Charges|Power Charge]@{0}%","n":"Less duration when consuming a [Charges|Power Charge]@{0}%","cat":"repoe_stats_by_file","src":"repoe_poe2/stats_by_file.json"}
```

### 97. Lose {0} [Charges|Endurance Charge] when you take Damage from a [Deflect|Deflected] [Hit]

- Match score: `140`
- `k`: Lose {0} [Charges|Endurance Charge] when you take Damage from a [Deflect|Deflected] [Hit]
- `n`: Lose {0} [Charges|Endurance Charge] when you take Damage from a [Deflect|Deflected] [Hit]
- `cat`: repoe_stats_by_file
- `src`: repoe_poe2/stats_by_file.json

```json
{"k":"Lose {0} [Charges|Endurance Charge] when you take Damage from a [Deflect|Deflected] [Hit]","n":"Lose {0} [Charges|Endurance Charge] when you take Damage from a [Deflect|Deflected] [Hit]","cat":"repoe_stats_by_file","src":"repoe_poe2/stats_by_file.json"}
```

### 98. Lose {0} [Charges|Endurance Charges] when you take Damage from a [Deflect|Deflected] [Hit]

- Match score: `140`
- `k`: Lose {0} [Charges|Endurance Charges] when you take Damage from a [Deflect|Deflected] [Hit]
- `n`: Lose {0} [Charges|Endurance Charges] when you take Damage from a [Deflect|Deflected] [Hit]
- `cat`: repoe_stats_by_file
- `src`: repoe_poe2/stats_by_file.json

```json
{"k":"Lose {0} [Charges|Endurance Charges] when you take Damage from a [Deflect|Deflected] [Hit]","n":"Lose {0} [Charges|Endurance Charges] when you take Damage from a [Deflect|Deflected] [Hit]","cat":"repoe_stats_by_file","src":"repoe_poe2/stats_by_file.json"}
```

### 99. More [ElementalDamage|Elemental Damage] granted per [Charges|Power Charge]@{0}%

- Match score: `140`
- `k`: More [ElementalDamage|Elemental Damage] granted per [Charges|Power Charge]@{0}%
- `n`: More [ElementalDamage|Elemental Damage] granted per [Charges|Power Charge]@{0}%
- `cat`: repoe_stats_by_file
- `src`: repoe_poe2/stats_by_file.json

```json
{"k":"More [ElementalDamage|Elemental Damage] granted per [Charges|Power Charge]@{0}%","n":"More [ElementalDamage|Elemental Damage] granted per [Charges|Power Charge]@{0}%","cat":"repoe_stats_by_file","src":"repoe_poe2/stats_by_file.json"}
```

### 100. More [SkillSpeed|Skill Speed] on [Charges|Frenzy Charge] Consumption@{0}%

- Match score: `140`
- `k`: More [SkillSpeed|Skill Speed] on [Charges|Frenzy Charge] Consumption@{0}%
- `n`: More [SkillSpeed|Skill Speed] on [Charges|Frenzy Charge] Consumption@{0}%
- `cat`: repoe_stats_by_file
- `src`: repoe_poe2/stats_by_file.json

```json
{"k":"More [SkillSpeed|Skill Speed] on [Charges|Frenzy Charge] Consumption@{0}%","n":"More [SkillSpeed|Skill Speed] on [Charges|Frenzy Charge] Consumption@{0}%","cat":"repoe_stats_by_file","src":"repoe_poe2/stats_by_file.json"}
```

### 101. More [SkillSpeed|Skill Speed] with [Charges|Frenzy Charge]@{0}%

- Match score: `140`
- `k`: More [SkillSpeed|Skill Speed] with [Charges|Frenzy Charge]@{0}%
- `n`: More [SkillSpeed|Skill Speed] with [Charges|Frenzy Charge]@{0}%
- `cat`: repoe_stats_by_file
- `src`: repoe_poe2/stats_by_file.json

```json
{"k":"More [SkillSpeed|Skill Speed] with [Charges|Frenzy Charge]@{0}%","n":"More [SkillSpeed|Skill Speed] with [Charges|Frenzy Charge]@{0}%","cat":"repoe_stats_by_file","src":"repoe_poe2/stats_by_file.json"}
```

### 102. More Damage if [Charges|Frenzy Charge] Consumed@{0}%

- Match score: `140`
- `k`: More Damage if [Charges|Frenzy Charge] Consumed@{0}%
- `n`: More Damage if [Charges|Frenzy Charge] Consumed@{0}%
- `cat`: repoe_stats_by_file
- `src`: repoe_poe2/stats_by_file.json

```json
{"k":"More Damage if [Charges|Frenzy Charge] Consumed@{0}%","n":"More Damage if [Charges|Frenzy Charge] Consumed@{0}%","cat":"repoe_stats_by_file","src":"repoe_poe2/stats_by_file.json"}
```

### 103. More Damage if [Charges|Power Charge] Consumed@{0}%

- Match score: `140`
- `k`: More Damage if [Charges|Power Charge] Consumed@{0}%
- `n`: More Damage if [Charges|Power Charge] Consumed@{0}%
- `cat`: repoe_stats_by_file
- `src`: repoe_poe2/stats_by_file.json

```json
{"k":"More Damage if [Charges|Power Charge] Consumed@{0}%","n":"More Damage if [Charges|Power Charge] Consumed@{0}%","cat":"repoe_stats_by_file","src":"repoe_poe2/stats_by_file.json"}
```

### 104. More Damage per [Charges|Frenzy Charge] Consumed@{0}%

- Match score: `140`
- `k`: More Damage per [Charges|Frenzy Charge] Consumed@{0}%
- `n`: More Damage per [Charges|Frenzy Charge] Consumed@{0}%
- `cat`: repoe_stats_by_file
- `src`: repoe_poe2/stats_by_file.json

```json
{"k":"More Damage per [Charges|Frenzy Charge] Consumed@{0}%","n":"More Damage per [Charges|Frenzy Charge] Consumed@{0}%","cat":"repoe_stats_by_file","src":"repoe_poe2/stats_by_file.json"}
```

### 105. More Damage per [Charges|Power Charge] Consumed@{0}%

- Match score: `140`
- `k`: More Damage per [Charges|Power Charge] Consumed@{0}%
- `n`: More Damage per [Charges|Power Charge] Consumed@{0}%
- `cat`: repoe_stats_by_file
- `src`: repoe_poe2/stats_by_file.json

```json
{"k":"More Damage per [Charges|Power Charge] Consumed@{0}%","n":"More Damage per [Charges|Power Charge] Consumed@{0}%","cat":"repoe_stats_by_file","src":"repoe_poe2/stats_by_file.json"}
```

### 106. More damage when Consuming [Charges|Frenzy Charge]@{0}%

- Match score: `140`
- `k`: More damage when Consuming [Charges|Frenzy Charge]@{0}%
- `n`: More damage when Consuming [Charges|Frenzy Charge]@{0}%
- `cat`: repoe_stats_by_file
- `src`: repoe_poe2/stats_by_file.json

```json
{"k":"More damage when Consuming [Charges|Frenzy Charge]@{0}%","n":"More damage when Consuming [Charges|Frenzy Charge]@{0}%","cat":"repoe_stats_by_file","src":"repoe_poe2/stats_by_file.json"}
```

### 107. More duration when consuming a [Charges|Power Charge]@{0}%

- Match score: `140`
- `k`: More duration when consuming a [Charges|Power Charge]@{0}%
- `n`: More duration when consuming a [Charges|Power Charge]@{0}%
- `cat`: repoe_stats_by_file
- `src`: repoe_poe2/stats_by_file.json

```json
{"k":"More duration when consuming a [Charges|Power Charge]@{0}%","n":"More duration when consuming a [Charges|Power Charge]@{0}%","cat":"repoe_stats_by_file","src":"repoe_poe2/stats_by_file.json"}
```

### 108. Phase Run increases Duration without removing Frenzy Charges

- Match score: `140`
- `k`: Phase Run increases Duration without removing Frenzy Charges
- `n`: Phase Run increases Duration without removing Frenzy Charges
- `cat`: repoe_stats_by_file
- `src`: repoe_poe2/stats_by_file.json

```json
{"k":"Phase Run increases Duration without removing Frenzy Charges","n":"Phase Run increases Duration without removing Frenzy Charges","cat":"repoe_stats_by_file","src":"repoe_poe2/stats_by_file.json"}
```

### 109. Recharges {0} Charge when you deal a [Critical|Critical Hit]

- Match score: `140`
- `k`: Recharges {0} Charge when you deal a [Critical|Critical Hit]
- `n`: Recharges {0} Charge when you deal a [Critical|Critical Hit]
- `cat`: repoe_stats_by_file
- `src`: repoe_poe2/stats_by_file.json

```json
{"k":"Recharges {0} Charge when you deal a [Critical|Critical Hit]","n":"Recharges {0} Charge when you deal a [Critical|Critical Hit]","cat":"repoe_stats_by_file","src":"repoe_poe2/stats_by_file.json"}
```

### 110. Recharges {0} Charge when you take a [Critical|Critical Hit]

- Match score: `140`
- `k`: Recharges {0} Charge when you take a [Critical|Critical Hit]
- `n`: Recharges {0} Charge when you take a [Critical|Critical Hit]
- `cat`: repoe_stats_by_file
- `src`: repoe_poe2/stats_by_file.json

```json
{"k":"Recharges {0} Charge when you take a [Critical|Critical Hit]","n":"Recharges {0} Charge when you take a [Critical|Critical Hit]","cat":"repoe_stats_by_file","src":"repoe_poe2/stats_by_file.json"}
```

### 111. Recharges {0} Charges when you deal a [Critical|Critical Hit]

- Match score: `140`
- `k`: Recharges {0} Charges when you deal a [Critical|Critical Hit]
- `n`: Recharges {0} Charges when you deal a [Critical|Critical Hit]
- `cat`: repoe_stats_by_file
- `src`: repoe_poe2/stats_by_file.json

```json
{"k":"Recharges {0} Charges when you deal a [Critical|Critical Hit]","n":"Recharges {0} Charges when you deal a [Critical|Critical Hit]","cat":"repoe_stats_by_file","src":"repoe_poe2/stats_by_file.json"}
```

### 112. Recharges {0} Charges when you take a [Critical|Critical Hit]

- Match score: `140`
- `k`: Recharges {0} Charges when you take a [Critical|Critical Hit]
- `n`: Recharges {0} Charges when you take a [Critical|Critical Hit]
- `cat`: repoe_stats_by_file
- `src`: repoe_poe2/stats_by_file.json

```json
{"k":"Recharges {0} Charges when you take a [Critical|Critical Hit]","n":"Recharges {0} Charges when you take a [Critical|Critical Hit]","cat":"repoe_stats_by_file","src":"repoe_poe2/stats_by_file.json"}
```

### 113. Skills that have consumed a [Charges|Frenzy Charge] [Gain] {0}% of Damage as Extra [Cold] Damage

- Match score: `140`
- `k`: Skills that have consumed a [Charges|Frenzy Charge] [Gain] {0}% of Damage as Extra [Cold] Damage
- `n`: Skills that have consumed a [Charges|Frenzy Charge] [Gain] {0}% of Damage as Extra [Cold] Damage
- `cat`: repoe_stats_by_file
- `src`: repoe_poe2/stats_by_file.json

```json
{"k":"Skills that have consumed a [Charges|Frenzy Charge] [Gain] {0}% of Damage as Extra [Cold] Damage","n":"Skills that have consumed a [Charges|Frenzy Charge] [Gain] {0}% of Damage as Extra [Cold] Damage","cat":"repoe_stats_by_file","src":"repoe_poe2/stats_by_file.json"}
```

### 114. Skills that have consumed a [Charges|Frenzy Charge] [Gain] {0}% of Damage as Extra [Fire] Damage

- Match score: `140`
- `k`: Skills that have consumed a [Charges|Frenzy Charge] [Gain] {0}% of Damage as Extra [Fire] Damage
- `n`: Skills that have consumed a [Charges|Frenzy Charge] [Gain] {0}% of Damage as Extra [Fire] Damage
- `cat`: repoe_stats_by_file
- `src`: repoe_poe2/stats_by_file.json

```json
{"k":"Skills that have consumed a [Charges|Frenzy Charge] [Gain] {0}% of Damage as Extra [Fire] Damage","n":"Skills that have consumed a [Charges|Frenzy Charge] [Gain] {0}% of Damage as Extra [Fire] Damage","cat":"repoe_stats_by_file","src":"repoe_poe2/stats_by_file.json"}
```

### 115. Skills that have consumed a [Charges|Frenzy Charge] [Gain] {0}% of Damage as Extra [Lightning] Damage

- Match score: `140`
- `k`: Skills that have consumed a [Charges|Frenzy Charge] [Gain] {0}% of Damage as Extra [Lightning] Damage
- `n`: Skills that have consumed a [Charges|Frenzy Charge] [Gain] {0}% of Damage as Extra [Lightning] Damage
- `cat`: repoe_stats_by_file
- `src`: repoe_poe2/stats_by_file.json

```json
{"k":"Skills that have consumed a [Charges|Frenzy Charge] [Gain] {0}% of Damage as Extra [Lightning] Damage","n":"Skills that have consumed a [Charges|Frenzy Charge] [Gain] {0}% of Damage as Extra [Lightning] Damage","cat":"repoe_stats_by_file","src":"repoe_poe2/stats_by_file.json"}
```

### 116. Socketed Gems are Supported by Level {0} Power Charge On Critical

- Match score: `140`
- `k`: Socketed Gems are Supported by Level {0} Power Charge On Critical
- `n`: Socketed Gems are Supported by Level {0} Power Charge On Critical
- `cat`: repoe_stats_by_file
- `src`: repoe_poe2/stats_by_file.json

```json
{"k":"Socketed Gems are Supported by Level {0} Power Charge On Critical","n":"Socketed Gems are Supported by Level {0} Power Charge On Critical","cat":"repoe_stats_by_file","src":"repoe_poe2/stats_by_file.json"}
```

### 117. Socketed Skills deal {0}% more
damage per [Charges|Power Charge] Consumed

- Match score: `140`
- `k`: Socketed Skills deal {0}% more
damage per [Charges|Power Charge] Consumed
- `n`: Socketed Skills deal {0}% more
damage per [Charges|Power Charge] Consumed
- `cat`: repoe_stats_by_file
- `src`: repoe_poe2/stats_by_file.json

```json
{"k":"Socketed Skills deal {0}% more\ndamage per [Charges|Power Charge] Consumed","n":"Socketed Skills deal {0}% more\ndamage per [Charges|Power Charge] Consumed","cat":"repoe_stats_by_file","src":"repoe_poe2/stats_by_file.json"}
```

### 118. Supported Skills [Consume] a [Charges|Frenzy Charge] on use to [ArmourBreak|Break Armour] equal to {0}% of [Physical|Physical Damage] dealt

- Match score: `140`
- `k`: Supported Skills [Consume] a [Charges|Frenzy Charge] on use to [ArmourBreak|Break Armour] equal to {0}% of [Physical|Physical Damage] dealt
- `n`: Supported Skills [Consume] a [Charges|Frenzy Charge] on use to [ArmourBreak|Break Armour] equal to {0}% of [Physical|Physical Damage] dealt
- `cat`: repoe_stats_by_file
- `src`: repoe_poe2/stats_by_file.json

```json
{"k":"Supported Skills [Consume] a [Charges|Frenzy Charge] on use to [ArmourBreak|Break Armour] equal to {0}% of [Physical|Physical Damage] dealt","n":"Supported Skills [Consume] a [Charges|Frenzy Charge] on use to [ArmourBreak|Break Armour] equal to {0}% of [Physical|Physical Damage] dealt","cat":"repoe_stats_by_file","src":"repoe_poe2/stats_by_file.json"}
```

### 119. Supported Skills [Gain] {0}% of Damage as Extra [Cold] Damage if a [Charges|Frenzy Charge] was [Consume|Consumed]

- Match score: `140`
- `k`: Supported Skills [Gain] {0}% of Damage as Extra [Cold] Damage if a [Charges|Frenzy Charge] was [Consume|Consumed]
- `n`: Supported Skills [Gain] {0}% of Damage as Extra [Cold] Damage if a [Charges|Frenzy Charge] was [Consume|Consumed]
- `cat`: repoe_stats_by_file
- `src`: repoe_poe2/stats_by_file.json

```json
{"k":"Supported Skills [Gain] {0}% of Damage as Extra [Cold] Damage if a [Charges|Frenzy Charge] was [Consume|Consumed]","n":"Supported Skills [Gain] {0}% of Damage as Extra [Cold] Damage if a [Charges|Frenzy Charge] was [Consume|Consumed]","cat":"repoe_stats_by_file","src":"repoe_poe2/stats_by_file.json"}
```

### 120. Supported Skills consume a [Charges|Power Charge] on use
Supported Skills have {0}% less duration when consuming a [Charges|Power Charge]

- Match score: `140`
- `k`: Supported Skills consume a [Charges|Power Charge] on use
Supported Skills have {0}% less duration when consuming a [Charges|Power Charge]
- `n`: Supported Skills consume a [Charges|Power Charge] on use
Supported Skills have {0}% less duration when consuming a [Charges|Power Charge]
- `cat`: repoe_stats_by_file
- `src`: repoe_poe2/stats_by_file.json

```json
{"k":"Supported Skills consume a [Charges|Power Charge] on use\nSupported Skills have {0}% less duration when consuming a [Charges|Power Charge]","n":"Supported Skills consume a [Charges|Power Charge] on use\nSupported Skills have {0}% less duration when consuming a [Charges|Power Charge]","cat":"repoe_stats_by_file","src":"repoe_poe2/stats_by_file.json"}
```

## Index match summary

| Index | Status | Included matches |
|---|---|---:|
| Passive key nodes | OK | 120 |
| Passive full compact | OK | 120 |
| Passive edges | OK | 0 |
| Gems and skills | OK | 120 |
| Item bases/classes | OK | 120 |
| Mods and affixes | OK | 120 |
| Rune mods | OK | 2 |
| Uniques | OK | 1 |
| Misc | OK | 120 |
