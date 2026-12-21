---
title: "Mortal Shell II Hotfix 3: Back Up Your Save and Retest 1.000.018"
heading: "Hotfix 3 (1.000.018): Back Up the Save, Then Retest in Order"
description: "Mortal Shell II Hotfix 3 landed December 8, 2026. Back up a local save first, then retest the Shell, Tarstone, boss AI and Photo Mode fixes in a recorded order."
category: mechanics
keyword: "mortal shell 2 hotfix 3 1.000.018"
status: official
preRelease: false
order: 1
updatedAt: "2026-12-14"
cover: "/images/ms2-hot-3.webp"
coverAlt: "Mortal Shell II combat scene used to check Shell and Tarstone behavior after Hotfix 3"
sources:
  - status: official
    sourceUrl: "https://steamcozy.com/news/1851095567592453.html"
    sourceDate: "2026-12-08"
    gameVersion: "Hotfix 3 / PS5 1.000.018"
    lastChecked: "2026-12-14"
    note: "Mirror of the official Cold Symmetry Hotfix 3 notes dated December 8, 2026. Used for the named fix categories only."
  - status: official
    sourceUrl: "https://updatecrazy.com/mortal-shell-2-update-1-000-018-patch-notes"
    sourceDate: "2026-12-09"
    gameVersion: "1.000.018"
    lastChecked: "2026-12-14"
    note: "Mirror of the December 9 patch-notes write-up, including the pre-update save-backup advisory for PS5, Xbox and PC."
---

<figure>
  <img src="/images/ms2-hot-3.webp" alt="Mortal Shell II combat scene used to check Shell and Tarstone behavior after Hotfix 3" width="1600" height="900" loading="lazy" decoding="async" />
  <figcaption>Hotfix 3 changes named Shell abilities, Tarstones and encounter behaviour. Record the installed build before judging whether an older routine still works.</figcaption>
</figure>

**Hotfix 3 is the current version boundary, not the November 16 hotfix.** The PS5 build is labelled **1.000.018**, the notes are dated **December 8–9, 2026**, and the same pass is described for PC and Xbox Series X|S. If you are returning to a save made on 1.000.017, do two things before drawing any conclusion: make one untouched copy of your save, then retest the specific interaction that sent you looking for a patch note. This page covers the backup and the retest order. A later pass, [v1.19 on December 18](/mortal-shell-2-v1-19-resolve-and-unfound-path/), changed the hold-attack Resolve rule and fixed two Unfound Path blockers; keep this page's 1.000.018 conclusions with that build. The [November 16 Tarstone reset guide](/rotten-autumn-tarstone-build-reset/) still explains the earlier Fusillade Stone and Lazlo aiming changes; the [Shell selection guide](/shell-selection-guide/) remains the place to decide which Shell fits an obstacle.

The pre-update advice that travels with these notes is unusually specific: the game saves progress locally, so back it up first. On PS5, upload the save to PS Plus cloud storage; on Xbox Series X, stay online so the save syncs to the cloud; on PC, make sure Steam Cloud is enabled or copy the save folder somewhere safe. Treat that as a precaution, not as a promise that a patch repairs every damaged file.

## Back up the save before you update

Use the platform you actually play on. Do not mix instructions from a different platform, and do not delete anything while deciding which copy is current.

1. Close the game fully so no write is in flight.
2. Record the build you have installed and the last time you saw a successful save.
3. On PS5, upload the save to PS Plus cloud storage before installing 1.000.018.
4. On Xbox Series X, leave the console online and let the cloud sync finish.
5. On PC, confirm Steam Cloud is enabled, or copy the save folder to a separate location.
6. Install the update, let the client finish, and restart once before testing anything.
7. Keep the pre-update copy untouched until you have confirmed the interactions you care about.

If two copies show different timestamps, stop and compare them before choosing one. Picking the wrong side of a cloud conflict can replace the file you meant to preserve.

## What Hotfix 3 actually names

The published notes group their fixes into categories. Reading them as categories rather than as a ranking keeps the retest honest: a Shell named more often needed more fixes, not a higher damage tier.

- **Shells and combat:** Gragu's Devourer ability now works as described; weapon switching is possible while Smert's Last Vow is active; enemies search your last known position instead of following Tiel while he is in the shadows; sprinting after pressing L3 immediately after moving the left stick was fixed.
- **Tarstones and items:** the Knowledge Stone description now reflects the Solomon update delay; the Black Fleece Tarstone can be used with Smert's Last Vow.
- **Bosses and enemies:** the Lady of the Woods AI was reworked (issues that stopped her attacking, cancelling abilities or shooting while stunned, among others); the Sariel mini-boss can gain stasis stacks again; spider enemy placement that could leave an enemy stuck on a roof was corrected.
- **Levels, dungeons, Photo Mode, UI, localization, Adaptive Difficulty and stability** are also listed as touched areas.

The notes do not publish damage numbers, drop rates, exact AI timings or a complete ability table. Nothing here supports a claim that a Shell became stronger or weaker. For the earlier October 30 fix pass, use the [Rotten Autumn Hotfix 1 guide](/mortal-shell-2-rotten-autumn-hotfix-1-guide/); for a specific weapon-switch or stance problem, the [Smert Slayer Punch page](/smert-fight-stance-slayer-punch/) covers its own interaction.

## Symptom, first check and retest table

| Symptom you remember | What to check first on 1.000.018 | What a useful retest tells you |
| --- | --- | --- |
| An ability did nothing when activated | Gragu's Devourer with your usual opening | The ability produces its described effect in the same situation twice |
| You could not swap weapons mid-ability | Smert's Last Vow, then a weapon switch | The switch completes while the ability is active |
| Enemies kept following a shadow instead of you | Tiel entering the shadows in a controlled pull | Enemies search your last known position instead |
| Sprint failed right after a stick movement | L3 immediately after moving the left stick | Sprint starts on the same input sequence |
| A Tarstone seemed blocked by an active ability | Black Fleece Tarstone with Smert's Last Vow | The combination is usable from your current state |
| A boss stalled or behaved inconsistently | Lady of the Woods in a repeated attempt | The encounter progresses through its intended phases |
| A mini-boss never built stasis | Sariel in a fresh attempt | Stasis stacks accumulate again |
| An enemy was unreachable in a level | The reported spider placement area | The enemy can be engaged on the normal route |

Each row is a check you can run, not a developer-prescribed procedure. Change one variable at a time and write down the build beside the result.

## Ordered retest after the update

1. Confirm 1.000.018 is installed and the client is no longer downloading.
2. Verify your pre-update save copy exists and is untouched.
3. Open the save and note the region, Shell, weapon and Tarstones you actually have equipped.
4. Retest the single interaction that brought you here, using the same approach you used before the patch.
5. If it now behaves as described, run it once more to rule out a one-off state.
6. Only then move to a second item from the table above.
7. If a setting changed on installation, check the [Adaptive Difficulty guide](/mortal-shell-2-adaptive-difficulty-toggle-guide/) and the [Night Mode guide](/mortal-shell-2-night-mode-guide/) before assuming a gameplay change.
8. Record result, build and date. Do not overwrite earlier notes from 1.000.017; the comparison is the point.

## Common failure causes and the recovery order

- **Testing the wrong build.** A client still downloading, or a console that has not restarted, produces results that look like an unresolved bug. Check the installed version first.
- **Blaming a fix for an unrelated system.** Photo Mode, UI text and localization changes sit in the same notes as combat fixes. A display issue is not evidence about Shell abilities.
- **Carrying an old setup forward without checking it.** If the update changed a description or a setting, read the current in-game text before copying an older note.
- **Repeating a broken attempt.** Restart once after installation, then change one variable. Repeated identical attempts mostly add noise.
- **Assuming a fix repairs every old save.** The notes describe behaviour changes and a backup advisory. They do not claim that damaged files are restored.

Recovery order: confirm the build, confirm the backup, restart, re-read the in-game description, retest one interaction, then escalate to a support report with platform, version, last successful save time and the exact input sequence. Keep the pre-update copy until that process is complete.

## What still holds and what changed

Still holds: choosing a Shell by the ability needed for a concrete obstacle, comparing one variable at a time, reading the purchased upgrade rather than assuming it is active, and keeping dated notes about which build produced a result. Those routines are independent of any single patch.

What changed is the version boundary and a set of named interactions. The [Shell selection guide](/shell-selection-guide/) now points at this December hotfix as the current build, and the [Tarstone reset guide](/rotten-autumn-tarstone-build-reset/) stays the detailed record of the November 16 changes. A patch note is a statement about the build it shipped with; it is not a universal rule for every later build, and it is not a tier list.

## Questions this page answers

**Is 1.000.018 on every platform?** The PS5 build carries that label, and the December 8–9 notes describe the same pass for PC and Xbox Series X|S. Check the version your own client reports rather than copying a label from another platform.

**Do I have to back up on PC if Steam Cloud is on?** The advisory says to make sure Steam Cloud is enabled or copy the save folder. Cloud support is a feature label, not a published conflict-resolution policy for this game; one untouched local copy is still the safer reference.

**Does this hotfix change which Shell I should use?** No tier list or complete ability number set was published. Use the decision table in the [Shell selection guide](/shell-selection-guide/) and retest the specific interaction listed above.
