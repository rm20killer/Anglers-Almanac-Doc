---
draft: false
tags:
  - Idea
  - Rod
title: Fishing Rod Overhaul
---

## Overview
- **Basic Fishing Rod:** Easy early-game craft with fixed starter stats.
- **Fishing Rod Workbench:** Crafted for better rods; lets players customize rods using 4 parts that modify stats.

## Workbench Parts
- **Rod (Blank):** Base `Control`, `Difficulty`, `Stamina`, and `EntityPullStrength`.
- **String (Line):** `Forgiveness`, `FishWeightMul`, and `Difficulty`.
- **Bobber (Float):** `RarityMul`, `CatchSpeed`, `SizeSkew`, and biome/zone modifiers.
- **Spindle (Reel):** `Control`, `Stamina`, `CatchSpeed`, and `Fishing_Power`.

## How It Works
- Parts combine and clamp into final `RodStats` and `FishingModifier.Modifiers`, with a live stat preview in the workbench UI.
- Swapping a part returns the old part to the player.
