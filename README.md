# More Bosses Reloaded

[![GitHub Release](https://img.shields.io/github/v/release/Monster-Train-2-Modding-Group/MoreBosses-Reloaded?color=4CAF50&label=latest)](https://github.com/Monster-Train-2-Modding-Group/MoreBosses-Reloaded/releases)
[![Trainworks Reloaded](https://img.shields.io/badge/framework-Trainworks--Reloaded-blue?logo=github)](https://github.com/Monster-Train-2-Modding-Group/Trainworks-Reloaded)
[![License](https://img.shields.io/github/license/Monster-Train-2-Modding-Group/MoreBosses-Reloaded?color=lightgrey)](https://github.com/Monster-Train-2-Modding-Group/MoreBosses-Reloaded/blob/main/LICENSE)
[![Donate](https://img.shields.io/badge/Ko--Fi-brandonandzeus-F16061?color=F16061&logo=ko-fi&style=flat&labelColor=?color=4E4E4E&logoColor=FFFFFF)](https://ko-fi.com/brandonandzeus)

Support language: English | [简体中文](https://github.com/Monster-Train-2-Modding-Group/MoreBosses-Reloaded/blob/main/README_zh.md)

A Mod featuring more flying boss variants for Monster Train 2

![icon](https://raw.githubusercontent.com/Monster-Train-2-Modding-Group/MoreBosses-Reloaded/main/icon.png)

## Current Variants

We currently have 2 new boss variants:

* [Arkion Variant (Soul Crusher)](https://github.com/Monster-Train-2-Modding-Group/MoreBosses-Reloaded/wiki/Arkion-Soul-Crusher)
* [Cael Variant (Forbidden Harvest)](https://github.com/Monster-Train-2-Modding-Group/MoreBosses-Reloaded/wiki/Cael-Forbidden-Harvest)

## Screenshots

![map](https://raw.githubusercontent.com/Monster-Train-2-Modding-Group/MoreBosses-Reloaded/main/screenshots/battle_node_and_sin.jpg)
<sub>New map icon and battle information</sub>

![intro](https://raw.githubusercontent.com/Monster-Train-2-Modding-Group/MoreBosses-Reloaded/main/screenshots/battle_intro1.jpg)
<sub>Scenario Non Titan Trial</sub>

![intro2](https://raw.githubusercontent.com/Monster-Train-2-Modding-Group/MoreBosses-Reloaded/main/screenshots/battle_intro2.jpg)
<sub>Scenario Titan Trial Variant</sub>

![intro2](https://raw.githubusercontent.com/Monster-Train-2-Modding-Group/MoreBosses-Reloaded/main/screenshots/battle_with_enemy.jpg)
<sub>New Chosen enemy variants with their own effects.</sub>

New Boss Variants coming soon!

## Compatibility Note

**NightmareClan (by NightmareMods) — Incompatible**

This mod is currently incompatible with NightmareClan (v0.7.1).

Because NightmareClan replaces all vanilla Ring 6 scenarios ("override": "replace" instead of "override": "clone") and unconditionally overrides `RunState.Setup` to pick only from its own boss or its 6 cloned vanilla scenarios, any other Ring 6 boss defined by any other mod is prevented from appearing in a run.

Since Soul Crusher Arkion still gets selected, I will not mark the mod as incompatible in code so that it still loads. However, I would like to see this incompatibility fixed since it affects any future mod that wishes to add new Ring 6 bosses.

### Note to the NightmareClan author

I couldn't find contact info or a repository link to report this directly. Please consider adding contact info—or preferably a GitHub link—to your mod's README or thunderstore websiteUrl, as there are a few other issues worth flagging:

* Ring 6 Scenarios: You can resolve this cleanly without Harmony patches by defining a `battle_node_icon` game object [example](https://github.com/Monster-Train-2-Modding-Group/MoreBosses-Reloaded/blob/main/MoreBosses-Reloaded.Plugin/json/scenarios/CaelForbiddenHarvest.json#L207) in `game_objects` and linking that with the `prefab` in your Scenario and creating standalone Ring 6 scenarios (or using "override": "clone" with clone_id), letting Trainworks handle registration instead of replacing the vanilla pool and haphazardly patching around it. Feel free to use this mod's scenarios as a reference of how to define a new Scenario correctly.

* Trainworks Internals: Patching Trainworks-Reloaded internals (`ScenarioPipeline`, `GameObjectCardArtDecorator`, `RelicDataRegister`) will break in an upcoming framework update (See [Issue 112](https://github.com/Monster-Train-2-Modding-Group/Trainworks-Reloaded/issues/112) for details). The latter patch is no longer necessary this was a bug caught and fixed with the framework, just update your mods dependencies to a newer version of the framework. In the future it is highly recommended to report bugs instead of patching the framework as we can fix issues so that all modders benefit.

* Logbook UI Changes: Please do not bundle Logbook UI changes inside a clan mod. Doing so conflicts with dedicated Clan Logbook fixer mods and forces players to choose between your clan and a working logbook. If you want to keep those changes, please split those changes into a separate optional mod.

Feel free to reach out in #mt2-modding on the Shiny Shoe Discord (invite link on the Thunderstore community page) if you'd like assistance migrating any of this.
