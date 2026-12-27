# Vesperhold qualification plan

## Required evidence before integration

| Gate | Acceptance criteria |
| --- | --- |
| Engine import | No parsing, import, or runtime errors in the qualified test run |
| Combat behavior | Attacks release once at contact; recovery and interruption follow game rules |
| Character presentation | Equipment remains attached and readable at idle, windup, impact and recovery |
| Enemy tactics | Movement respects navigation and encounter limits; telegraphs precede damage |
| Dungeon topology | Seed replay is reproducible; critical paths, keys, locked gates, and exits are reachable |
| Gameplay regression | Representative routes, character classes, and combat scenarios complete as expected |
| Asset handoff | Blender and Godot agree that exported assets meet required geometry, rig and clip contracts |
| Release evidence | Commit, engine versions, test outcomes, logs, and known issues are recorded |

## Local development candidate

A separately developed qualification candidate has exercised headless gameplay, seeded route validation, and cross-engine asset checks. Its source changes are **not represented as merged into this GitHub branch**. Reconcile upstream and candidate histories before introducing their implementation or CI scripts here.

Headless test results cannot establish animation quality, input feel, real-device frame rate, or complete absence of intermittent engine shutdown diagnostics. Review those separately.

## Continuous integration policy

When CI is introduced on the actual project branch:

- Run headless Godot tests on pull requests and main-branch changes.
- Run Blender asset validation with the documented compatible engine version.
- Pin action versions and verify downloaded engine archives with trusted checksums.
- Minimize repository permissions; do not expose credentials to untrusted workflow code.
- Publish test evidence as workflow artifacts and require reviewed, passing checks before merging.

## Manual playtest

Review character attack poses, shield and weapon alignment, enemy telegraph clarity, co-op controls, dungeon progression, performance, and save/load behavior on target hardware. Log reproducible defects with the relevant version, seed, and steps.

## Current status

This document establishes acceptance criteria. It is documentation-only, not evidence of a successful CI run on upstream `main`.
