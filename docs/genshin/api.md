# Enka.Network API - Genshin Impact

Use `client.GetPlayerInfo(ctx, uid)` for the public player card and
`client.GetProfile(ctx, uid)` when you also need individual builds. Both
return a `*genshin.Profile`. This guide uses the JSON names accepted by
[the Go models](../../client/genshin/models.go); see the
[client example](../../examples/genshin/main.go) for the request itself.

- [Data structure overview](#data-structure-overview)
- [Profile and player info](#profile-and-player-info)
- [Characters](#characters)
- [Weapons and artifacts](#weapons-and-artifacts)
- [Property IDs and formulas](#property-ids-and-formulas)
- [Icons and localizations](#icons-and-localizations)

## Data structure overview

A reduced, synthetic response showing the two showcase lists:

```json
{
  "uid": "123456789",
  "ttl": 60,
  "playerInfo": {
    "nickname": "Example",
    "level": 52,
    "worldLevel": 7,
    "showAvatarInfoList": [{"avatarId": 101, "level": 80}]
  },
  "avatarInfoList": [{
    "avatarId": 101,
    "propMap": {"4001": {"type": 4001, "val": "80"}},
    "fightPropMap": {"20": 0.25, "2001": 1250},
    "talentIdList": [501, 502],
    "skillLevelMap": {"310": 6},
    "equipList": [
      {
        "itemId": 42,
        "weapon": {"level": 70, "affixMap": {"12": 1}},
        "flat": {
          "nameTextMapHash": "234",
          "weaponStats": [{"appendPropId": "FIGHT_PROP_BASE_ATTACK", "statValue": 400}]
        }
      },
      {
        "itemId": 43,
        "reliquary": {"level": 9, "mainPropId": 1},
        "flat": {
          "equipType": "EQUIP_BRACER",
          "setNameTextMapHash": 567,
          "reliquaryMainstat": {"mainPropId": "FIGHT_PROP_HP", "statValue": 1500},
          "reliquarySubStats": [{"appendPropId": "FIGHT_PROP_ATTACK", "statValue": 16}]
        }
      }
    ]
  }]
}
```

## Profile and player info

- Keep `uid` as a string. `ttl` counts seconds; `profile.CacheTTL()` gives a
  Go duration. An optional `owner` describes a linked Enka account, not the
  in-game player card.
- [PlayerInfo](../../models/player.go) contains the nickname, signature,
  Adventure Rank (`level`), `worldLevel`, name card and achievement count.
- `playerInfo.showAvatarInfoList` contains previews. Join by `avatarId`,
  not by slice position. The top-level `avatarInfoList` is absent from the
  info-only response and may be empty or hidden even on a full profile.
  Check its length before indexing.

## Characters

Each `genshin.AvatarInfo` has its own level, distinct from Adventure Rank.
Read `PropMap["4001"].Val` as a string. Count the unlocked constellations
with `len(avatar.TalentIDList)`, not by taking the highest ID.

`skillDepotId` selects the skill set. `skillLevelMap` is keyed by skill ID,
while `proudSkillExtraLevelMap` uses proud skill IDs for bonus levels. Resolve
the corresponding proud skill before adding its bonus; the keys aren't interchangeable.
`inherentProudSkillList` lists unlocked passives, and the optional
`fetterInfo.expLevel` is friendship level.

## Weapons and artifacts

In `avatar.EquipList`, inspect the optional `Weapon` and `Reliquary`
pointers rather than assuming a slot order. `ItemID` identifies the item.
`Flat` holds its display data. Since its Go type is `any`, decoding the
profile with `encoding/json` does **not** populate a `FlatWeapon` directly.
For example, to read a weapon's stats from an API response, use the
preserved item JSON so numeric hashes never pass through `float64`:

```go
// Imports: "encoding/json" and "github.com/kirinyoku/enkanetwork-go/client/genshin".
func weaponStats(item genshin.Equip) ([]genshin.WeaponStat, error) {
    if item.Weapon == nil {
        return nil, nil
    }
    var data struct {
        Flat genshin.FlatWeapon `json:"flat"`
    }
    if err := json.Unmarshal(item.Raw, &data); err != nil {
        return nil, err
    }
    return data.Flat.WeaponStats, nil
}
```

- **Weapon:** `level` and `promoteLevel` track enhancement and ascension.
  The values in `affixMap` are zero-based: a value of 1 means refinement
  rank 2. A missing map supplies no rank. Each `weaponStats` entry pairs
  a property name (`appendPropId`) with a `statValue`.
- **Artifact:** `reliquary.level` starts at 1, so display it as
  `+(level - 1)` when present. Its numeric `mainPropId` and
  `appendPropIdList` refer to data records, not the amounts to display.
  Decode `flat` as `genshin.FlatReliquary` for the slot (`equipType`),
  `reliquaryMainstat` and `reliquarySubStats`.
  Group equipped pieces by `setId` when available. Resolve the matching
  set bonus rules from game data: a set name alone does not tell you
  which effects are active.

## Property IDs and formulas

`FightPropMap` uses **string** keys and numeric values. Use a two-value
map lookup to distinguish missing stats from zero.

| Key | Meaning | Example |
| --- | --- | --- |
| `"2000"`, `"2001"`, `"2002"` | Total HP, ATK, DEF | Read ATK directly from `"2001"` (1250 above). |
| `"4"` | Base ATK | Different from total ATK; don't add it to `"2001"`. |
| `"20"`, `"22"`, `"23"` | CRIT Rate, CRIT DMG, Energy Recharge | Multiply a ratio by 100 for display: 0.25 becomes 25%. |

The ratio conversion is for those combat properties, not a blanket rule
for equipment `statValue` fields. See Enka's [property reference][api]
for the full list and the separate string names used by equipment.

## Icons and localizations

Look up `avatarId` in [character metadata][characters] for character and
skill icon names. Equipment supplies `flat.icon` directly. Use an icon
name in `https://enka.network/ui/<icon>.png`.

For translated labels, look up the character's `NameTextMapHash` or
equipment's `nameTextMapHash` and `setNameTextMapHash` in the desired
language in [the localization table][loc]. Use the decimal string as
the lookup key: [models.StringNumber](../../models/flexible.go) accepts
both a number and a quoted number.

[api]: https://github.com/EnkaNetwork/API-docs/blob/master/docs/gi/api.md#fightprop
[characters]: https://github.com/EnkaNetwork/API-docs/blob/master/store/characters.json
[loc]: https://github.com/EnkaNetwork/API-docs/blob/master/store/loc.json
