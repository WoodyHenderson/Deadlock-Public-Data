---
id: hero.nurse-harrow
title: Nurse Harrow
domain: heroes
topics: [hero, abilities, release]
aliases: []
summary: First reviewed complete Nurse Harrow configuration from client 6801 after the October 20 availability post; not an exact launch-day pin.
snapshot_id: deadlock-data-client-6801
current_as_of: "2026-10-20"
evidence_status: source_verified_with_official_release_confirmation
sources:
  - github.deadlock-data.gameplay.8788b74b81cf
  - github.deadlock-data.english.8788b74b81cf
  - github.deadlock-data.gameplay.5b2911aa55e6
  - github.deadlock-data.gameplay.4956969a852d
  - steam.news.nurse-harrow-release.1846651706696737
---

# Nurse Harrow

Valve's [October 20 announcement](https://store.steampowered.com/news/app/1422450/view/1846651706696737?l=english) was published at **20:59:53 UTC** and says Nurse Harrow joins the streets of Manhattan that day. It introduces Leech Therapy, Wretched Vapors, Healing Needles, and Lurking Terrors; the post is not a full numerical specification or runtime test.

This record uses the first reviewed complete Nurse configuration after the announcement: **client 6801 / source revision 11151951**. Its upstream source commit was recorded at 21:09:11Z, 9 minutes 18 seconds after the Steam post. Client 6802 and 6803 have the same selected JSON as 6801; later client 6805/6807 changes do not alter Nurse-specific data. The embedded `VersionTime` timezone is undeclared, so no exact launch-day configuration is asserted.

Clients 6793 through 6796 contain a selectable but incomplete Nurse placeholder: `Type` is null, `BoundAbilities` is empty, and no Nurse ability records/cards are present. Those provisional fields are retained only as a pre-release comparison and are not used as released values.

Generated client fields and localized descriptions are configuration evidence, not independent runtime tests.

## Base Stats

| Stat | Value |
| --- | ---: |
| Maximum health | 730 |
| Health regeneration | 0/s |
| Move speed | 6.8m/s |
| Sprint bonus | 2.5m/s |
| Stamina | 3 |
| Light / heavy melee | 50 / 116 |

## Per-Boon Growth

Configured `LevelScaling` fields from client 6801; source keys and values are preserved without deriving a live-match growth formula.

| Source field | Value per boon |
| --- | ---: |
| `BulletDamage` | 0.37436 |
| `MaxHealth` | 32.0 |
| `PowerIncreases` | 1 |
| `TechPower` | 1.1 |
| `LightMeleeDamage` | 1.58 |
| `HeavyMeleeDamage` | 3.6656 |
| `DPS` | 0.98517 |
| `SustainedDPS` | 0.6773 |

## Weapon

- Bullet damage: **14.858**
- Rounds/s: **2.6316**; magazine: **11**; reload: **1.9s**
- Projectile speed: **508.0m/s**; falloff: **19.99–57.51m**
- Source DPS: **39.1**; sustained: **26.881**

## Abilities

### 1. Leech Therapy

Internal key: `ability_nurse_leech_therapy`.

<!-- ability-descriptions:start -->
**Description** (pinned English game text):

> Throw a jar of leeches that attach to enemies, dealing spirit damage over time and eating away at the duration of enemy buffs.

> Harrow can pick up leeches after they finish feeding, healing her for the health drained and permanently granting regeneration and fire rate.
> 25% of your leech stacks are lost on death.

**Upgrade descriptions** (where supplied by the source):

- **Tier 1:** Leeches drain stamina and restore it to you on pickup
- **Tier 2:** -10s Cooldown +4 Spirit Power Per Leech
- **Tier 3:** +1m Radius +0.3 Spirit Scaling +8 Max Leech Stacks
Description source: [`github.deadlock-data.english.8788b74b81cf`](https://raw.githubusercontent.com/deadlock-wiki/deadlock-data/8788b74b81cf42ead8564cda307465f7a96a243b/data/localizations/english.json). Bracketed controls denote bindable actions, not default keys. Canonical YAML retains original text and localization keys.
<!-- ability-descriptions:end -->

Behavior flags: `BehaviorProjectile`, `BehaviorDisplaysDamageImpact`, `BehaviorCanHealPlayers`, `BehaviorProjectileFiredAsBullet`, `BehaviorCanSetQuickCast`, `BehaviorDontInterruptSlideOnCast`.

| Card field | Base value |
| --- | ---: |
| Damage Per Second | 23 (+0.19 per spirit) |
| Buff Duration Drain Per Second | 0.65 |

Upgrade deltas:
- Tier 1: `{"LeechStaminaDrain":0.3}`
- Tier 2: `{"AbilityCooldown":-10,"SpiritPowerPerLeechStack":4}`
- Tier 3: `{"MaxLeechBonusStacks":8,"DPS":{"Value":0,"Scale":{"Value":0.3,"Type":"spirit"}},"Radius":1}`

### 2. Wretched Vapors

Internal key: `ability_nurse_adrenaline_rush`.

<!-- ability-descriptions:start -->
**Description** (pinned English game text):

> Crack open a vial to release an ethereal vapor onto yourself or an ally that causes a rush, then a crash.
> Specter Rush: While it lasts, increases the speed of all actions and temporarily numbs all incoming damage creating looming specters.
> Specter Crash: When the vapors wear off, all actions are slower and any remaining specters deal their delayed damage plus extra damage.
> Incoming healing will prioritize removing specters first, preventing them from dealing damage.

**Upgrade descriptions** (where supplied by the source):

- **Tier 1:** -15s Cooldown +7m Cast Range
- **Tier 2:** +1s Duration +20% Healing Effectiveness
- **Tier 3:** +15% Rush Speed Dispels non-ult debuffs
Description source: [`github.deadlock-data.english.8788b74b81cf`](https://raw.githubusercontent.com/deadlock-wiki/deadlock-data/8788b74b81cf42ead8564cda307465f7a96a243b/data/localizations/english.json). Bracketed controls denote bindable actions, not default keys. Canonical YAML retains original text and localization keys.
<!-- ability-descriptions:end -->

Behavior flags: `BehaviorAllowAltCast`, `BehaviorCanSetQuickCast`, `BehaviorDontInterruptSlideOnCast`, `BehaviorUseInstantCastUnitTargetUi`, `BehaviorAllowSelfCast`.

| Card field | Base value |
| --- | ---: |
| Rush Speed | 25 (+0.06 per spirit) |
| Duration | 4 (+1 per duration) |
| Extra Damage Taken | 30 |
| Crash Duration | 4 |
| Crash Slowdown | 20 |

Upgrade deltas:
- Tier 1: `{"AbilityCooldown":-15,"AbilityCastRange":7}`
- Tier 2: `{"AbilityDuration":1,"HealingEffectivenessPercent":20,"HealAmpRegenPercent":20}`
- Tier 3: `{"RushTimeScaleBonusPercent":15,"DispelDebuffs":1}`

### 3. Healing Needles

Internal key: `ability_nurse_healing_needles`.

<!-- ability-descriptions:start -->
**Description** (pinned English game text):

> Load your weapon with a full clip of syringes that heal allies. Dealing damage recovers charges, and each leech you have collected slowly restores them.
> Reloading spends a charge for a fresh clip.
> Unused syringes are refunded as a partial charge. Recast to put them away.

**Upgrade descriptions** (where supplied by the source):

- **Tier 1:** +1 Max Charge
- **Tier 2:** +20 Heal Per Shot Shots restore 0.6 stamina
- **Tier 3:** +0.4 Spirit Scaling Shots extend non-ultimate buff durations by 6%, up to their max duration
Description source: [`github.deadlock-data.english.8788b74b81cf`](https://raw.githubusercontent.com/deadlock-wiki/deadlock-data/8788b74b81cf42ead8564cda307465f7a96a243b/data/localizations/english.json). Bracketed controls denote bindable actions, not default keys. Canonical YAML retains original text and localization keys.
<!-- ability-descriptions:end -->

Behavior flags: `BehaviorNoTarget`, `BehaviorDisplaysDamageImpact`, `BehaviorDontInterruptSlideOnCast`, `BehaviorDoNotAllowSpamProc`.

| Card field | Base value |
| --- | ---: |
| Heal Per Shot | 25 (+0.2 per spirit) |
| Headshot Heal Bonus | 15 |
| Charge Per Leech | 0.15 |
| Stamina Per Shot | 0 |

Upgrade deltas:
- Tier 1: `{"AbilityCharges":1}`
- Tier 2: `{"StaminaRestorePerHit":0.6,"HealRegen":20}`
- Tier 3: `{"HealRegen":{"Value":0,"Scale":{"Value":0.4,"Type":"spirit"}},"BuffExtendPercentPerShot":6}`

### 4. Lurking Terrors

Internal key: `ability_nurse_fear`.

<!-- ability-descriptions:start -->
**Description** (pinned English game text):

> Open your bag and reveal the horrors you carry inside, dealing spirit damage over time to enemies in front of you. Enemies looking at you build up terror and cannot use stamina or movement abilities. At max terror, they flee in fear away from you.
> Each leech you have collected adds fear duration.
> Enemies facing away from you take 50% damage unless feared.

**Upgrade descriptions** (where supplied by the source):

- **Tier 2:** -20% Move Speed and Fire Rate +30 DPS
- **Tier 3:** +3s Channel Time +0.5 Spirit Scaling Immune to damage while channeling
Description source: [`github.deadlock-data.english.8788b74b81cf`](https://raw.githubusercontent.com/deadlock-wiki/deadlock-data/8788b74b81cf42ead8564cda307465f7a96a243b/data/localizations/english.json). Bracketed controls denote bindable actions, not default keys. Canonical YAML retains original text and localization keys.
<!-- ability-descriptions:end -->

Behavior flags: `BehaviorChannelled`, `BehaviorNoTarget`, `BehaviorDisplaysDamageImpact`, `BehaviorShowCastRangeAsSatSphereWhileCasting`, `BehaviorDontInterruptSlideOnCast`, `BehaviorDisplaysDamageImpact`.

| Card field | Base value |
| --- | ---: |
| Damage Per Second | 60 (+0.3 per spirit) |
| Fear Duration | 2.2 (+1 per duration) |
| Fear Buildup Time | 1.3 |
| Fear Duration Per Leech | 0.1 (+1 per duration) |
| Move Speed | 30 |
| Fire Rate | 30 |

Upgrade deltas:
- Tier 1: `{"AbilityCooldown":-50}`
- Tier 2: `{"SlowPercent":20,"FireRateSlow":20,"DPS":30}`
- Tier 3: `{"ChannelDamageImmune":1,"AbilityChannelTime":3.0,"DPS":{"Value":0,"Scale":{"Value":0.5,"Type":"spirit"}}}`

## Supporting Client Record

The YAML preserves the generated `npc_nurse_leech` record as supporting data. It is not a fifth numbered ability, independent runtime evidence, or map-placement claim.

## Data Boundaries

- Valve's October 20 post establishes availability; client 6801 is the first reviewed complete post-release configuration, not an exact launch-day stat sheet.
- The client-6793 through client-6796 Nurse placeholder has no bound abilities or ability cards; its provisional values are not used as release stats.
- Nurse's hero, ability, card, leech NPC, and Nurse-related English data remain identical through client 6807. Later item/localization changes are outside Nurse's record.
- No October 20 raw changelog was found in the reviewed upstream source trees. No raw patch file or undocumented balance-change claim is created.
- The October 20 release pin does not advance the corpus-wide baseline.

Release evidence: [`steam.news.nurse-harrow-release.1846651706696737`](https://store.steampowered.com/news/app/1422450/view/1846651706696737?l=english).
Client data: [`github.deadlock-data.gameplay.8788b74b81cf`](https://github.com/deadlock-wiki/deadlock-data/tree/8788b74b81cf42ead8564cda307465f7a96a243b/data/json).
