# Honkai: Star Rail profile response

This page describes the response decoded by the [`hsr` client](../../client/hsr/client.go). Call `GetProfile(ctx, uid)` with a nine-digit UID. The client requests `GET /hsr/uid/{uid}` from Enka.Network. See the [Go example](../../examples/hsr/main.go) for client configuration, timeouts, and error handling.

## Response structure

Property names below use the JSON spelling. Optional objects and lists may be absent, so check pointers before reading nested fields.

```text
Profile
├── uid, region, ttl
├── owner
└── detailInfo
    ├── nickname, uid, level, worldLevel, headIcon
    ├── privacySettingInfo, recordInfo
    └── avatarDetailList[]
        ├── avatarId, level, promotion, rank
        ├── skillTreeList[]
        ├── equipment
        │   └── _flat.props[]
        └── relicList[]
            ├── mainAffixId, subAffixList[]
            └── _flat.props[], _flat.setID, _flat.setName
```

## Player profile and showcase

| JSON field | Meaning |
| --- | --- |
| `uid` | Account UID as a string. By contrast, `detailInfo.uid` is decoded as an integer. |
| `region` | Server region. |
| `ttl` | Seconds before upstream data can refresh. Requests made before then still count toward the API rate limit. |
| `owner` | Optional [linked Enka account](../enka/api.md#owner), not the in-game player record. |
| `detailInfo.level` / `worldLevel` | Trailblaze Level / Equilibrium Level. |
| `detailInfo.headIcon` | Profile icon ID. |
| `detailInfo.recordInfo` | Optional achievement, collection, and challenge records. |
| `detailInfo.avatarDetailList` | Characters returned for the public showcase. An absent or empty list is not evidence of an empty roster. |

## Characters and traces

- `avatarId` identifies the character. `level` and `promotion` are the character’s current level and ascension stage.
- `rank` is the Eidolon rank, not the character’s rarity.
- Each entry in `skillTreeList` gives a trace node’s `pointId` and `level`. Use the node ID for lookups, not its position in the list.
- `equipment` and `relicList` describe the attached build when present. They need not be present for every showcased character.

## Light Cones

The Light Cone is the avatar’s optional `equipment` object. `tid` identifies its template, `level` and `promotion` describe its progress, and `rank` is its Superimposition rank.

The optional `equipment._flat` object contains a `name` text key and the `props` list. Each property pairs a stat identifier such as `BaseHP` with its numeric `value`.

## Relics

| JSON field | Meaning |
| --- | --- |
| `tid` / `type` / `level` | Relic template ID, slot/type discriminator, and upgrade level. |
| `mainAffixId` | Main-stat affix ID. |
| `subAffixList[]` | Sub-stat entries. Each carries an `affixId` and the upstream `cnt` and `step` fields. |
| `_flat.props[]` | Available stat identifiers and values, such as `HPDelta`. |
| `_flat.setID` / `setName` | Set ID and set-name text key. These fields do not give active set bonus totals. |

## Definitions, icons, and localization

A relic template `tid`, a relic `affixId`, and a flattened property `type` are not interchangeable. Look up static definitions in [Enka’s Honkai: Star Rail data store](https://github.com/EnkaNetwork/API-docs/tree/master/store/hsr). Its `avatars.json`, `weapons.json`, `tree.json`, and `ranks.json` provide game data. For relic affixes, find the relic’s `MainAffixGroup` and `SubAffixGroup` in `relics.json` first, then look up the affix ID in that group in `affixes.json`.

Use static definitions for display names and icon references rather than showing raw numeric IDs to users. For example, avatar entries have an `AvatarSideIconPath`, and weapon entries have an `ImagePath`. Resolve these paths relative to `https://enka.network`. Treat `equipment._flat.name` and `relicList[]._flat.setName` as text keys, not localized strings. Keep these keys as strings to avoid losing precision when a decimal key exceeds JavaScript’s safe integer range.

## Stat values and formulas

The Go client returns upstream property values without calculating final combat stats. A flattened Light Cone property such as `BaseHP` and a relic property such as `HPDelta` are inputs, not final character HP. A relic’s affix fields alone do not represent the complete stat or set bonus. Read `_flat.props` to display returned equipment values; full stat calculations belong in the caller and also need static game data.

The profile and several nested models preserve raw JSON and unknown fields in `Raw` and `Extra`. The [checked-in profile fixture](../../client/hsr/testdata/profile.json) shows the response shape without requiring a live request.
