---
title: "Mortal Shell II v1.19: Resolve on Hold Attacks and Unfound Path Fixes"
heading: "v1.19 (December 18): Relearn Resolve, Then Retry the Blocked Dungeon"
description: "Mortal Shell II v1.19 (December 18, 2026): hold attacks spend Resolve only at full charge, and the Unfound Path door and Third Flame blockers are fixed. Retest in order."
category: mechanics
keyword: "mortal shell 2 v1.19 resolve hold attack Unfound Path"
status: official
preRelease: false
order: 1
updatedAt: "2026-12-20"
cover: "/images/ms2-hot-4.webp"
coverAlt: "Mortal Shell II combat scene used to check hold-attack Resolve and dungeon fixes after v1.19"
sources:
  - status: official
    sourceUrl: "https://steamcommunity.com/app/2584270/allnews/"
    sourceDate: "2026-12-18"
    gameVersion: "v1.19"
    lastChecked: "2026-12-20"
    note: "Cold Symmetry's December 18, 2026 bi-weekly patch notes, mirrored by several outlets. Used for the named fixes only."
  - status: community
    sourceUrl: "https://coilr.org/game/2584270/updates"
    sourceDate: "2026-12-18"
    gameVersion: "v1.19"
    lastChecked: "2026-12-20"
    note: "Patch-note mirror listing the hold-attack Resolve rule, projectile fixes, dungeon gates and combat fixes on December 18, 2026."
  - status: community
    sourceUrl: "https://jeu.video/article/mortal-shell-2-patch-119"
    sourceDate: "2026-12-18"
    gameVersion: "v1.19"
    lastChecked: "2026-12-20"
    note: "Reports the full-charge Resolve rule and the Unfound Path door and Third Flame fixes, with new VFX for empowered attacks."
---

<figure>
  <img src="/images/ms2-hot-4.webp" alt="Mortal Shell II combat scene used to check hold-attack Resolve and dungeon fixes after v1.19" width="1600" height="900" loading="lazy" decoding="async" />
  <figcaption>v1.19 changes when a hold attack spends Resolve and fixes two named Unfound Path blockers. Record the installed build before judging an older routine.</figcaption>
</figure>

**v1.19 is the current version boundary, not the December 8 Hotfix 3.** The notes are dated December 18, 2026. If you are returning to a save made on 1.000.018 or earlier, confirm the installed build first, then retest the specific interaction that sent you looking for a patch note. The [Hotfix 3 save-and-retest guide](/mortal-shell-2-hotfix-3-save-and-retest/) still owns the backup routine and the 1.000.018 fix list; this page owns what changed ten days later. The [Shell selection guide](/shell-selection-guide/) remains the place to decide which Shell fits an obstacle — v1.19 did not republish a Shell tier list.

## The hold-attack Resolve rule changed

The most practical change in v1.19 concerns the resource you spend on a charged attack. Read it as two separate behaviours, because the notes fix both:

- **Spending:** a hold attack now consumes Resolve **only when it is fully charged**. A new visual effect marks the attack as empowered, so you can see on screen whether the hit will spend the resource.
- **Generating:** hold attacks that cost no Resolve now generate Resolve again. The earlier bug stopped that generation; the fix restores it.

The consequence is a timing decision rather than a damage buff. If you release early, you keep Resolve for your next ability; if you hold to the full-charge effect, you spend it and get the empowered hit. There is no published damage multiplier in these notes, so do not treat the new VFX as a number. Test one guard with an early release and one with a full charge before you rebuild a combat routine around it.

## Elemental projectiles and the unblocked dungeon

Elemental shots received a creation and targeting fix, and their spawn points were adjusted on the Axe and Dagger and the Iconoclast Shells. If a shot failed to appear or went wide before December 18, retry the same target on the new build before changing your build. The notes also fix a problem where Tiel's shadow clone sometimes failed to despawn.

For **The Unfound Path**, the patch names two concrete blockers and a save-state fix:

| Blocker on the older build | What v1.19 changes | First check after updating |
| --- | --- | --- |
| A door could stay shut if you backtracked after purifying corruption | The door state is corrected | Backtrack to the door after clearing corruption and try it again |
| The Third Flame could stay dark even with all secrets lit | The flame is corrected | Revisit the flame if every secret was lit but it did not activate |
| Door state could be lost in several places, including Zen Fortress | Door state saving is fixed | Recheck a gate you previously had to re-trigger after a load |
| The Holding Cell pit crossing | The crossing is fixed after beating Rabid Grisha | Retry the crossing after that fight rather than reloading repeatedly |

## Combat and interface fixes worth a retest

The remaining fixes are smaller but affect what you report as "still broken":

- **Sariel mini-boss:** the notes address a case where it stayed inactive after a shadow dodge; check it again with the new build before assuming the stasis interaction is unchanged.
- **Beacons:** enemies should leave you alone at Beacons. If they did not before, retest that specific spot.
- **Bleeding effects:** effects that persisted past expiry are fixed, and the notes connect this to long-fight performance without publishing a number.
- **Enemy health bars:** preloaded to reduce stutter when enemies appear. This is a presentation fix, not a change to enemy health.
- **HUD and prompts:** with HUD visibility on Dynamic, large item notifications now stay on screen; the Night Mode icon stays clear of the item slot at higher UI scales; the Play Lute prompt uses your game language.
- **Xbox achievements:** check progress for Shells, weapons and sidearms again if those achievements previously failed to unlock after the update.

## A short retest order for v1.19

This order is editorial guidance built from the shipped notes, not a developer-prescribed procedure. Keep the pre-update save copy from the Hotfix 3 guide untouched until the checks below are done.

1. Install v1.19 and record the build from the title screen before testing.
2. Test one hold attack with an early release and one at the full-charge VFX; confirm whether Resolve was spent.
3. Retry one elemental shot on a target where it previously failed to appear.
4. In The Unfound Path, revisit the backtrack door, the Third Flame and the Zen Fortress gate state.
5. Check the Beacon behaviour and the Sariel mini-boss once each.
6. On Xbox, recheck the Shell, weapon and sidearm achievement progress.
7. Only then decide whether an older routine is still valid; do not carry a pre-v1.19 assumption into a new comparison.

## What v1.19 does not settle

The notes do not publish damage numbers, Resolve cost values, drop rates, exact AI timings or a complete ability table. The Solomon update delay is still referenced in the Knowledge Stone tooltip from Hotfix 3; v1.19 gives no new date. If a guide assigns a numeric multiplier to the full-charge VFX or promises a specific dungeon route after the fix, it is going beyond the published notes. For the earlier November and October passes, use the [Hotfix 3 guide](/mortal-shell-2-hotfix-3-save-and-retest/) and the site's patch-history pages; keep each version's conclusion with its own build. For the December 21 one-million-copies milestone and the confirmed early-2027 major-update boundary, see the [milestone and roadmap guide](/mortal-shell-2-one-million-sales-and-early-2027-update/).
