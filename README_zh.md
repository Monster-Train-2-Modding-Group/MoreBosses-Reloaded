# 更多首领形态

[![GitHub Release](https://img.shields.io/github/v/release/Monster-Train-2-Modding-Group/MoreBosses-Reloaded?color=4CAF50&label=latest)](https://github.com/Monster-Train-2-Modding-Group/MoreBosses-Reloaded/releases)
[![Trainworks Reloaded](https://img.shields.io/badge/framework-Trainworks--Reloaded-blue?logo=github)](https://github.com/Monster-Train-2-Modding-Group/Trainworks-Reloaded)
[![License](https://img.shields.io/github/license/Monster-Train-2-Modding-Group/MoreBosses-Reloaded?color=lightgrey)](https://github.com/Monster-Train-2-Modding-Group/MoreBosses-Reloaded/blob/main/LICENSE)
[![Donate](https://img.shields.io/badge/Ko--Fi-brandonandzeus-F16061?color=F16061&logo=ko-fi&style=flat&labelColor=?color=4E4E4E&logoColor=FFFFFF)](https://ko-fi.com/brandonandzeus)

支持的语言: [English](https://github.com/Monster-Train-2-Modding-Group/MoreBosses-Reloaded/blob/main/README.md) | 简体中文

本模组为《怪物火车 2》增添了一些飞行首领的新形态。

![icon](https://raw.githubusercontent.com/Monster-Train-2-Modding-Group/MoreBosses-Reloaded/main/icon.png)

## 目前已做的形态

我们目前做了 2 个新的首领形态：
* [阿尔基翁（灵魂粉碎者）](https://github.com/lostone-zc/MoreBosses-Reloaded-Chinese/wiki/Arkion-Soul-Crusher)
* [凯尔（禁忌进食）](https://github.com/lostone-zc/MoreBosses-Reloaded-Chinese/wiki/Cael-Forbidden-Harvest)

## 实机截图

![map](https://raw.githubusercontent.com/Monster-Train-2-Modding-Group/MoreBosses-Reloaded/main/screenshots/battle_node_and_sin.jpg)
<sub>新的图标和战斗信息</sub>

![intro](https://raw.githubusercontent.com/Monster-Train-2-Modding-Group/MoreBosses-Reloaded/main/screenshots/battle_intro1.jpg)
<sub>禁用泰坦试炼</sub>

![intro2](https://raw.githubusercontent.com/Monster-Train-2-Modding-Group/MoreBosses-Reloaded/main/screenshots/battle_intro2.jpg)
<sub>启用泰坦试炼</sub>

![intro2](https://raw.githubusercontent.com/Monster-Train-2-Modding-Group/MoreBosses-Reloaded/main/screenshots/battle_with_enemy.jpg)
<sub>新的神选敌人</sub>


未来会制作更多的首领形态！

**NightmareClan（由 NightmareMods 制作）—— 不兼容**
（本节内容由 Google 翻译）
此模组目前与 NightmareClan (v0.7.1) 不兼容。

由于 NightmareClan 替换了所有原版“第 6 环”（Ring 6）的关卡场景（使用了 `"override": "replace"` 而非 `"override": "clone"`），并且无条件地重写了 `RunState.Setup`，强制限定只能从其自带的 Boss 或 6 个原版场景中进行选择，这导致其他模组所定义的“第 6 环”Boss 无法在游戏流程中出现。

鉴于“灵魂粉碎者阿基恩”（Soul Crusher Arkion）仍能被正常选中，我不会在代码层面将其标记为“不兼容”，以确保模组仍可加载。不过，我希望这一不兼容问题能得到修复，因为它会影响到未来任何想要添加新“第 6 环”Boss 的模组。

**致 NightmareClan 作者：**

我未能找到您的联系方式或代码仓库链接，无法直接向您反馈此问题。建议您在模组的 README 文件或 Thunderstore 平台的 `websiteUrl` 中添加联系方式（最好是 GitHub 链接）。此外，还有几个问题值得关注：

*   关于“第 6 环”场景：您可以通过更规范的方式解决此问题，无需使用 Harmony 补丁。具体做法是：在 `game_objects` 中定义一个 `battle_node_icon` 游戏对象（[示例参考](https://github.com/Monster-Train-2-Modding-Group/MoreBosses-Reloaded/blob/main/MoreBosses-Reloaded.Plugin/json/scenarios/CaelForbiddenHarvest.json#L207)），并将其与您场景中的 `prefab` 关联；同时创建独立的“第 6 环”场景（或使用 `"override": "clone"` 并配合 `clone_id`）。这样可以让 Trainworks 框架自动处理注册流程，而无需直接替换原版资源池，也不必通过打补丁的方式进行“打补丁式”的修复。您可以参考本模组中的场景定义方式，了解如何正确地添加新场景。 * Trainworks 内部机制：对 Trainworks-Reloaded 内部组件（如 `ScenarioPipeline`、`GameObjectCardArtDecorator`、`RelicDataRegister`）进行补丁修改，将在后续的框架更新中失效（详情请参阅 [Issue 112](https://github.com/Monster-Train-2-Modding-Group/Trainworks-Reloaded/issues/112)）。此类补丁现已不再必要——相关问题属于框架本身的缺陷，且已被修复；您只需将模组的依赖项更新至新版本的框架即可。未来，若发现问题，强烈建议直接反馈（报告 Bug），而非自行对框架打补丁；这样我们能够从源头修复问题，让所有模组开发者都能从中受益。

* 记录簿（Logbook）UI 变更：请勿将针对记录簿 UI 的修改包含在阵营模组（Clan Mod）中。这样做会与专门修复记录簿的模组产生冲突，迫使玩家不得不在“使用您的阵营模组”与“拥有正常的记录簿功能”之间做出取舍。如果您希望保留这些修改，请将其拆分为一个独立的、可选的模组。

如果您在进行上述迁移时需要帮助，欢迎前往 Shiny Shoe Discord 服务器中的 `#mt2-modding` 频道进行咨询（邀请链接可在 Thunderstore 社区页面找到）。