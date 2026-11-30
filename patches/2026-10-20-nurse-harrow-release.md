---
id: patches.2026-10-20-nurse-harrow-release
title: October 20, 2026 — Nurse Harrow release
domain: patches
topics: [hero-release, nurse-harrow, abilities, historical]
current_as_of: "2026-10-20"
evidence_status: source_verified_with_official_release_confirmation
sources:
  - steam.news.nurse-harrow-release.1846651706696737
  - github.deadlock-data.gameplay.8788b74b81cf
  - github.deadlock-data.english.8788b74b81cf
  - github.deadlock-data.gameplay.5b2911aa55e6
  - github.deadlock-data.gameplay.1bf84519057d
  - github.deadlock-data.gameplay.d0daefbd8aa9
  - github.deadlock-data.gameplay.7ae7edbd88b0
  - github.deadlock-data.gameplay.10114d540dcb
  - github.deadlock-data.gameplay.6fbbce438e61
  - github.deadlock-data.gameplay.8d49c7a4d98a
  - github.deadlock-data.gameplay.b71cd330d1a8
  - github.deadlock-data.gameplay.4956969a852d
---

# October 20, 2026 — Nurse Harrow Release

Valve's [‘Shh... This Won't Hurt a Bit.’ announcement](https://store.steampowered.com/news/app/1422450/view/1846651706696737?l=english), published October 20 at **20:59:53 UTC**, confirms Nurse Harrow's availability and introduces Leech Therapy, Wretched Vapors, Healing Needles, and Lurking Terrors. It establishes release timing and names, not the complete numerical configuration or every runtime interaction.

The [Nurse Harrow record](../heroes/nurse-harrow/nurse-harrow.md) uses **client 6801 / source revision 11151951**, the first reviewed complete Nurse configuration after the official post. The upstream commit followed the Steam post by 9 minutes 18 seconds. The embedded `VersionTime` has no declared timezone; client 6801 is not an exact launch-day configuration pin.

## Client Chronology and Limits

- Clients 6793, 6794, 6795, and 6796 retain the same selectable but incomplete Nurse placeholder with null `Type`, empty `BoundAbilities`, and no Nurse ability records/cards. Do not treat those values as released configuration.
- The selected JSON transition from 6793 to 6794 changes only `generic-data.json` (`StreetBrawl`); 6794 and 6795 selected JSON are identical; 6795 to 6796 changes only an English Violet ability-description string. None changes Nurse's placeholder.
- Client 6801 supplies four numbered Nurse abilities, their cards/descriptions, and a supporting leech NPC record. Other same-export changes include unrelated NPC, item, convar, Street Brawl, resource-lookup, and localization changes; they are not attributed to Nurse.
- Clients 6802 and 6803 have the same 13 selected JSON datasets as 6801. Client 6805 changes unrelated item records/cards and English text; clients 6806 and 6807 add no selected JSON changes. Nurse's hero, ability, card, leech NPC, and Nurse-related English fields are unchanged through client 6807.
- No `2026-10-20` raw changelog was found in the reviewed source trees at clients 6801 or 6807. No raw note or undocumented balance claim is fabricated.

The YAML preserves generated client data and localized game text from the pinned sources; neither is independent runtime verification. No corpus-wide baseline is advanced.
