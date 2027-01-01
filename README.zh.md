![Fury's Command Center](docs/images/banner.png)

# Fury's Command Center

[English](README.md) | [Deutsch](README.de.md) | [Français](README.fr.md) | [Español](README.es.md) | [Русский](README.ru.md) | [日本語](README.jp.md) | **简体中文**

**网站：** 指南、视频和更新内容。[toolset.furyous.me](https://toolset.furyous.me/addons/commandcenter.html)（英文）

*本文是英文 README 的机器翻译。如有出入，以英文原文为准。插件会按你的游戏客户端语言显示文字。*

**关于 AI：** 这个插件的代码是在 AI 的协助下，按照我的设计和指示编写的。每个版本发布前，我都会在自己的公会里进游戏测试，并由我负责维护。

<!-- md-only -->
**Fury 的所有插件集中在一处，需要你处理的事一目了然。**
<!-- /md-only -->

等待中的公会申请、银行警报、还没完成的委托、快满的背包：怎样不打开五个窗口就看到这一切？Command Center 把它们放在一条小小的图标条和一个窗口里。点击一个图标，对应的插件就会直接在那件事的位置打开。

它适用于你拥有的任何 Fury 插件。没有它，Fury 的插件也能正常工作。

**视频教程：** 在我的视频里看看一切是怎么运作的。[在 YouTube 上观看](https://youtube.com/live/1C1KLd0rbt4)。

## 你需要什么

你需要两个小型库。它们是免费的，没有它们插件无法加载。请在 Minion 中逐个搜索并安装。

- [LibAddonMenu-2.0](https://www.esoui.com/downloads/info7-LibAddonMenu.html)（版本 43 或更新）。它用来生成设置页面。
- [LibFury](https://www.esoui.com/downloads/info5161-LibFury.html)（2026.12.29.08 或更新）。里面是 Fury 所有插件共用的外观、弹窗和设置窗口。

本插件为键盘和鼠标设计。没有为手柄模式制作或测试。

## 最初的五分钟

1. 安装插件和两个库，然后启动游戏。
2. 登录。图标条在屏幕顶部。游玩时它一直在那里，战斗中会隐藏。
3. 在聊天中输入 `/fury` 并按回车。窗口会打开。
4. 第一次时，**从这里开始** 引导也会打开。跟着它走，大约需要两分钟。
5. 拖动图标条上的紫色线条，把它放到你喜欢的位置。

图标条一开始就是开启的。安装 Command Center 本身就是你选择使用它。如果你有其他 Fury 插件，它们最重要的磁贴也从一开始就在图标条上。Command Center 自己的磁贴、其他所有磁贴和收件箱一开始都是关闭的。

## “从这里开始”引导

“从这里开始”是一个简短的指南，里面就是插件真正的开关。你在指南里设置的内容会真的生效。共 6 步，大约 2 分钟。

- 第一次打开窗口时，它会自动打开。
- **返回**、**下一步** 和 **跳过** 在底部。**跳过** 会永久关闭指南，X 只是暂时关闭。点击圆点可以跳到任意一步。
- 标有 **(推荐)** 的开关只是提示。在你点击之前它们保持关闭。
- 最后一步显示什么打开了，什么没打开。
- 第一步和最后一步各有一个介绍视频的按钮。
- 想再看一次？点击窗口标题栏中的 **从这里开始**，或输入 `/fury start`。

6 个步骤：

1. **欢迎使用 Fury's Command Center**：一条小小的图标条显示哪些事需要你。点击图标就能直接过去。
2. **试用磁贴**：一个磁贴统计一件需要你处理的事，比如邮件或背包已满。
3. **你的图标条，由你做主**：选择图标条何时显示、放在哪里。
4. **选择你的磁贴**：开启你关心的磁贴。有些已经开启。
5. **大窗口**：输入 /fury，在一份清单里看到所有需要你处理的事。
6. **设置完成**：干得好。这是目前的情况。

## 图标条

图标条是一条小小的图标栏，你可以把它放在屏幕任何位置，横排或竖排都行。你的 Fury 插件按 A 到 Z 排在上面。上面的每个图标叫做一个 **磁贴**。一个磁贴统计一件需要你处理的事。

- 把 **鼠标停** 在磁贴上，可以看到它统计的是什么。
- **左键点击** 磁贴：对应插件会直接在那件事的位置打开。
- **右键点击** 磁贴：打开该插件的设置。
- **Shift+点击** 磁贴：一个小菜单，包含磁贴的额外选项、“隐藏直到有变化”、把它从图标条移除，以及图标条自身的选项。
- **右键点击 Command Center 自己的图标**（第一个）可打开图标条的快捷菜单：锁定、横排或竖排、每个插件一个图标、隐藏。
- 没有事要做的磁贴会变暗。显示数字的磁贴在等你处理。
- 没有磁贴的插件可以在图标条上放一个普通按钮，这样仍能从那里打开它。
- 拖动紫色线条来移动图标条。放好后把它锁定。
- 游玩时它一直显示，战斗中会隐藏。两者都可以更改。

**隐藏直到有变化。** 看到了一个数字，但现在不想处理？Shift+点击该磁贴并选择 **隐藏直到有变化**。在数字变化之前，该磁贴会一直隐藏。在窗口中“需要你处理”下的某一行上点右键也可以做到。**重新显示隐藏的图块** 在图标条的快捷菜单里。

**每个插件一个图标（可选）。** 图标条可以不按磁贴显示，而是每个 Fury 插件显示一个图标，并显示其中需要你处理的事的数量。有紧急事项的插件会带一个圆环和“!”。把鼠标停在图标上可看到列表，每行都有自己的按钮。**用文字写出最上面的项目** 会把最紧急的事写在这一排的末尾。两者一开始都是关闭的。

## 窗口

输入 `/fury`，或点击图标条上 Command Center 自己的图标。拖动任意边缘可调整大小。它有三个标签页。

- **舰桥：** 所有 Fury 插件中需要你处理的事，集中在一个列表里。最紧急的在前，用文字和图标标为 紧急 或 待办。每行都有一个按钮，带你去正确的地方。下面的 **须知** 列出只做报告的磁贴。旁边的 **即将到来** 显示未来 7 天：重置、公会交易员更换、这个角色的研究和骑术训练。顶部：你的金币、背包、银行和重置倒计时。还有一行说明自你上次查看以来有什么新内容。
- **插件：** 你拥有的每个 Fury 插件一张卡片。每行说明它在关注什么，数字带颜色，比如“2 个待处理申请”或“2 个角色有 4 个委托未完成”。顶部显示“一切正常”或有几项需要你处理。小小的“打开”和“设置”链接。卡片下方：你还没有的 Fury 插件，每个都有一个按钮通往它的 ESOUI 页面。
- **收件箱：** 你没在看的时候发生的事。见下文。

## 磁贴显示什么

每个插件添加自己的磁贴。标有“一开始就开启”的磁贴在安装后立即开启。其他磁贴一开始都是关闭的。在 Command Center 设置 > 磁贴 中以该插件名称命名的框里，或在“从这里开始”指南的第 4 步，开启或关闭磁贴。

- **内置（不需要其他插件）：** 背包快满、装备需要修理、武器充能不足、未读邮件、货币接近上限、可以进行骑术训练、有可用的技能点。七个全部一开始关闭。安装 Fury's Inventory Toolset 时不显示背包空间，安装 Fury's Character Toolset 时不显示骑术和技能点，所以不会重复显示。
- **Fury's Account Sync：** 未同步的账号（一开始就开启），以及上次同步的时间。
- **Fury's Character Toolset：** 今天还开着的委托（一开始就开启）、剩余的每日奋进，以及“为你准备好”：空闲的研究位、骑术训练、每日奖励、可用的技能点和剩余的每周任务。
- **Fury's Guild Toolset：** 待处理的申请、新的银行警报、该警告或降级的成员、新的银行跳槽者、待复查的自动操作以及尚未出价的商人竞标（全部一开始就开启）。还有公会银行、不活跃成员、关注的玩家加入、抽奖、待处理的周年纪念和本周商人销售额。
- **Fury's Inventory Toolset：** 背包或银行空间不足、材料快用完、所有角色的金币，以及即将结束的上架物品。
- **Fury's Quality of Life：** Quality of Life 需要你处理，以及战斗日志已开启。
- **Fury's Tank Toolset：** 抗性超过上限。

## 收件箱（可选）

磁贴统计的是现在需要你处理的事。收件箱保留你没在看的时候发生的事的列表：自动降级、关注的玩家加入、研究完成。图标条上 Command Center 的图标会显示有多少未读。每行保留 14 天，最多 100 行。在 Command Center 设置 > 收件箱，或在 从这里开始 引导中开启。用 `/fury inbox` 打开。

## 隐身模式（可选）

用于上课、直播和屏幕共享。一个开关就能让所有 Fury 插件把你列出的账号和角色写成“已隐藏”，金币显示为圆点。开启期间会显示“隐身已开启”标记。

1. 打开 Command Center 设置 > 隐身模式。
2. 在框中输入要隐藏的账号和角色，每行一个。
3. 用那里的开关、`/fury stealth`、它的按键，或图标条上的隐身按钮（在同一个框里开启这个按钮）来开启。

它只覆盖 Fury 的插件。它无法隐藏游戏自身的界面（公会名册、好友列表、邮件、角色选择、插件列表和按键绑定列表）、其他作者的插件、你的聊天或游戏外的程序。共享屏幕前请自行检查这些。

## 设置

用窗口里的齿轮、设置 > 插件 > Fury's Command Center，或 `/fury settings` 打开。每个部分都有自己的框。点击框即可展开。

- **图标条：** 显示它、没有鼠标指针时也显示、战斗中隐藏、没有磁贴的插件的按钮、每个插件一个图标、用文字写出最上面的项目、隐藏空磁贴、横排或竖排、更大的图标、锁定和重置位置。
- **日期和时间：** 所有 Fury 插件使用 24 小时制时钟。
- **收件箱：** 保留来自 Fury 插件的消息，以及打开收件箱。
- **隐身模式：** 开关、要隐藏的名字、隐藏金币和图标条按钮。
- **聊天消息：** Fury 插件在聊天中输出多少行：全部、仅重要的，或无。
- **主题：** Fury主题 或 ESO主题，可用于你的所有 Fury 插件或仅此插件。更改在重新加载界面后生效；插件会先询问。
- **磁贴：** 一个框用于内置磁贴，你拥有的每个 Fury 插件各一个框。

设置为整台电脑保存一份，位于 `SavedVariables/FurysCommandCenter.lua`。

## 命令和按键

`/fcc` 与 `/fury` 作用相同。

- `/fury` 在上次使用的标签页上打开或关闭 Command Center
- `/fury start` 从这里开始 引导
- `/fury bridge`、`/fury addons`、`/fury inbox` 打开对应的标签页
- `/fury strip` 显示或隐藏图标条
- `/fury stealth` 开启或关闭隐身模式
- `/fury settings` 设置页面
- `/fury demo` 在图标条上放四个测试磁贴，用来试用。重新加载界面后消失。“从这里开始”指南里有这个按钮。

**按键：** 按 Esc，点击 **控制**，然后点击 **Fury's Addons**。在 **Fury's Addons** 下有窗口、图标条和隐身模式各一个按键。一开始都没有绑定按键。

## 常见问题

**怎样移动图标条？** 拖动它的紫色线条。右键点击 Command Center 自己的图标（第一个）可打开图标条的选项：锁定、改为竖排或隐藏。

**磁贴显示 0 并且变暗。** 那里没有需要你处理的事。如果不想看到它，请在 Command Center 设置 > 图标条 中开启 **隐藏没有内容的磁贴**。

**有个磁贴不见了，但我没有关闭它。** 你可能选了 **隐藏直到有变化**。它的数字变化后会回来。要立即恢复，右键点击 Command Center 自己的图标并选择 **重新显示隐藏的图块**。

**我看不到图标条。** 请检查 Command Center 设置 > 图标条 中的 **显示图标条** 是否开启，或输入 `/fury strip`。只要 **战斗中隐藏图标条** 开启，战斗中它就会隐藏。如果 **没有鼠标指针时也显示图标条** 关闭，它只在鼠标指针出现时显示（打开一个菜单）。

**我没有其他 Fury 插件。它有用吗？** 有用。在“从这里开始”指南的第 4 步开启你想要的内置磁贴（背包、修理、武器充能、邮件、货币上限、骑术、技能点）。

**我以前用过 Fury's Addons Menu。** Command Center 能做它做过的所有事，而且更多。Addons Menu 已停止维护：你可以卸载它。

<!-- md-only -->
## 下载

[ESOUI](https://www.esoui.com/downloads/info5131.html) 或 Minion。手动安装时，把 `FurysCommandCenter` 文件夹复制到 `Documents/Elder Scrolls Online/live/AddOns/`。

## 给插件作者

这一部分面向开发者，完整内容见[英文 README](README.md#for-addon-authors)。

## Fury 的更多插件

- [Fury's Account Sync](https://www.esoui.com/downloads/info5106.html)：让这台电脑上的其他账号和主账号保持一致：设置、按键、插件设置和配置。
- [Fury's Addon Test Bench](https://www.esoui.com/downloads/info5329-FurysAddonTestBench.html)（Alpha）：给插件作者和好奇的人：哪个插件在报错，哪个在耗时间。
- [Fury's Armory Toolset](https://www.esoui.com/downloads/info5236-FurysArmory.html)：比军械库栏位更多的配置：技能、技能栏、属性、装备和勇士点数的方案数量不限，按一步一步的清单载入。
- [Fury's Character Toolset](https://www.esoui.com/downloads/info5078.html)：所有角色在一个面板上：技能线、制造、研究、每日委托、钱包和装备。
- [Fury's DPS Toolset](https://www.esoui.com/downloads/info5271-FurysDPSToolset.html)（Beta）：给 DPS：显示下一个技能的循环条、每场战斗后的循环回放，以及告诉你先改什么的两张表。
- [Fury's Guild Toolset](https://www.esoui.com/downloads/info5063.html)：公会官员的工具箱：银行警报、成员和不活跃报告、商人每周总数、抽奖、活动报名和招募。
- [Fury's Healer Toolset](https://www.esoui.com/downloads/info5265.html)（Beta）：给治疗：一眼看清队伍增益、队伍需要什么的警报，以及每场战斗和每次死亡的分析。
- [Fury's Inventory Toolset](https://www.esoui.com/downloads/info5099.html)：你拥有的每件物品都在一个列表里，涵盖所有角色、银行和房屋，并可导出到 Excel。
- [Fury's Quality of Life](https://www.esoui.com/downloads/info5115.html)：一个装满小帮手的插件：替你做的杂事、及时的警报、更少的确认窗口、自己的条和窗口，以及有记忆的聊天。
- [Fury's Tank Toolset](https://www.esoui.com/downloads/info5134-FurysTankTools.html)：给坦克：目标没被嘲讽时的警告、带计时的嘲讽列表、仪表、你的减伤与上限的对比，以及你保存的每场战斗的完整分析。

全部在 ESOUI 和 Minion 上免费提供。

<!-- md-only -->
## 许可证

在 PolyForm Noncommercial License 1.0.0 下，可免费用于非商业目的并分享（见 [LICENSE](LICENSE)）。出售或任何其他商业用途需要作者另行授权。

欢迎在这里的 Issues 中提交错误报告和想法。
<!-- /md-only -->

## Disclaimer

This Add-on is not created by, affiliated with or sponsored by ZeniMax Media Inc. or its affiliates. The Elder Scrolls® and related logos are registered trademarks or trademarks of ZeniMax Media Inc. in the United States and/or other countries. All rights reserved.
