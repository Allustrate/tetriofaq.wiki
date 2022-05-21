欢迎浏览 TETR.IO 的 FAQ！该项目首先由 Discord 用户 Tenchi [在游戏官方 Discord 服务器上请求](https://github.com/tetrio/issues/issues/241)，该用户同时也撰写了 FAQ 最初的几个条目。此后，FAQ 逐渐扩大到今天的规模。

# 其他资源
即使本 FAQ 欢迎任何形式的增补（方法见下），但我们不打算让本 FAQ 包括所有方面的问题。如果本 FAQ 不能回答你的问题，请尝试浏览以下网站：
* [Tenchi 的 TETR.IO STATS FAQ](https://tetrio.team2xh.net/?t=faq)
* [TETR.IO 官方 Discord](https://l.tetr.io/discord) 中的 "bb" 机器人，及其附属的 [FAQ 条目](https://discord.comc/channels/673303546107658242/898101282009657364)（本 FAQ 的英文原版引用了其中的大量内容。

此外，还有一些概括性资源。之后的文章内也许会引用来自这些网站的内容。
* [Tetris Wiki](https://tetris.wiki) - 尤其是其中的 [TETR.IO](https://tetris.wiki/TETR.IO) 条目与 [TETR.IO Badges](https://tetris.wiki/TETR.IO/Badges) 两篇条目。
* [俄罗斯方块中文维基](https://tetris.huijiwiki.com)有上述两个条目的中文翻译版本（[TETR.IO](https://tetris.huijiwiki.com/TETR.IO)、[TETR.IO 徽章](https://tetris.huijiwiki.com/p/3562)）
* [four.lol](https://four.lol) - 该网站的搜索引擎特别好用，但由于 Cloudflare 防火墙，中国大陆用户无法正常访问。
* [four.lol 的茶服镜像版本](https://teatube.cn:4) - 之后可能会以该镜像版本翻译。该镜像未得到 Four 站原作者授权，所以...
* [Hard Drop Wiki](https://harddrop.com/wiki) - 内容详尽，但条目质量没那么好。

# 前言/有关 FAQ 本身的问题
> 人家问[[“怎么改头像”|Personalization#profile-pictures]]时，只要回“看账户设置”就行了，为啥还要写这么多？

创建这一 FAQ 项目是为了**启发式**地回答一些没人提过的问题。这里的有些问题甚至很难在日常的交流中碰到。我（指 Zaptor，译者注）之前也常在论坛潜水，我们不能无视它们，所以就有了这个 FAQ 来满足这些“潜水员”的需求。

想象这么一个情况：问题里的玩家在传头像时碰到了 TETR.IO 的涩图检测机制并想绕开它。如果之前你这样回答的话，这个玩家肯定会回来问更复杂的问题。但是本 FAQ 详细介绍了 [[上传头像的过程|Personalization#my-profile-picture-isnt-nsfw]]。或许，提问的玩家会顺带浏览右边的目录，以此了解 [[如何修改背景图片|Personalization#built-in-backgrounds]]。即使这个问题与他的需求无关，但他可能也有一丝疑惑——没提出来罢了。

下面的 **[[四十多条 FAQ|Home#table-of-contents]]** 旨在提供详细且正确的解答。这一“先入为主”的精神对 Zaptor 来说尤其重要，毕竟有了 `.f` 这个指令（该指令用于在 Discord 调出 bb bot 的 FAQ，译者注），他也没有义务回答更多后续的问题。

TETR.IO 上有许多反复出现的问题，有了本 FAQ，bb bot 的 `.f` 指令就更能提高回答这些问题的效率了。但这一 FAQ Wiki 本身也可单独供玩家浏览。打“左转两次”的时间固然比“[[.f zspins|Mechanics#zs-spins]]”要长，但后者能提供更详细的信息，包括 `.gif` 动图。动图也是本 FAQ 要比纯文字内容更好的原因之一。

总之，本 FAQ 不仅能解答你的问题，还会给你详细的图文解释。即使你不用 bb bot，通过浏览器的[搜索自动填充功能](https://media.discordapp.net/attachments/674421736162197515/835709579195056138/faq.mp4)，你也能更快找到想要的答案。

> 这些内容*真的*太多了，我解释 DAS 和 ARR 的时间甚至比你解释 SDF 还快。所以...之后会考虑删减[[这些内容|Mechanics#handling]]吗？
会的。我之前也注意到类似的反馈，但我不想进一步缩减内容。我估计大部分玩家已经看过游戏里的**选项设置的介绍**，这些介绍已经够简单直白了，所以提问的人肯定更深地了解相关的机制。即使有些内容可能太过啰嗦，FAQ 全文将*尽可能*详细地介绍相关内容。

# 目录
你可以点击展开右边目录的**所有内容**，或者浏览下方的目录总表。如果你熟悉 bb 快捷指令，或者想要知道每个条目对应的 `.f` 指令，我们也贴心地把它们附在了条目名旁边：
* **[[Mechanics]]** (`mechanics`)
    * *[[TETRA LEAGUE|Mechanics#tetra-league]]*
        * [[Rating Deviation|Mechanics#rating-deviation]] (`rd`)
        * [[Rank Cutoffs|Mechanics#rank-cutoffs]] (`rankcutoffs`)
    * *[[Handling|Mechanics#handling]]* (`handling`)
        * [[Auto Repeat Rate|Mechanics#auto-repeat-rate]] (`arr`)
        * [[Delayed Auto Shift|Mechanics#delayed-auto-shift]] (`das`)
        * [[DAS Cut Delay|Mechanics#das-cut-delay]] (`dcd`)
        * [[Soft Drop Factor|Mechanics#soft-drop-factor]] (`sdf`)
            * [[Sonic Drop|Mechanics#sonic-drop]] (`sonicdrop`)
    * *[[Super Rotation System|Mechanics#super-rotation-system]]*
        * [[ZS Spins|Mechanics#zs-spins]] (`zspins`)
    * *[[/set Command usage|Mechanics#set-command-usage]]*
        * [[Automatic solutions|Mechanics#automatic-solutions]] (`setgen`)
        * [[Manual reference|Mechanics#manual-reference]] (`setgenman`)
    * *[[In general|Mechanics#in-general]]*
        * [[Fire|Mechanics#fire]] (`fire`)
        * [[Character System|Mechanics#character-system]] (`characters`)
        * [[Badges|Mechanics#badges]] (`secretgrade`)
* **[[Personalization]]** (`personalization`)
    * *[[Profile Customization|Personalization#profile-customization]]*
        * [[Registration|Personalization#registration]] (`register`)
            * [[Logging Into Your Account|Personalization#logging-into-your-account]] (`login`)
                * [[Resetting a Password|Personalization#resetting-a-password]]
            * [[Anonymous Registration|Personalization#anonymous-registration]] (`registeranon`)
        * [[Profile Pictures|Personalization#profile-pictures]] (`pfp`)
            * [[My Profile Picture Isn't NSFW!|Personalization#my-profile-picture-isnt-nsfw]] (`notnsfw`)
        * [[Reporting a TETR.IO User|Personalization#reporting-a-tetrio-user]] (`report`)
            * [[Appealing an ingame ban/Getting "support"|Personalization#appealing-an-ingame-bangetting-support]] (`support`)
        * [[Tiers of Supporter|Personalization#tiers-of-supporter]] (`supporter`)
        * [[Who gets verified?|Personalization#who-gets-verified]] (`verified`)
    * *[[Custom Assets|Personalization#custom-assets]]*
        * [[Built-in Backgrounds|Personalization#built-in-backgrounds]] (`custombg`)
            * [[Troubleshooting|Personalization#troubleshooting]]
        * [[Custom Skins|Personalization#custom-skins]] (`customskins`)
    * *[[Stock Assets|Personalization#stock-assets]]* (`stockassets`)
        * [[Music|Personalization#music]] (`music`)
        * [[Fonts|Personalization#fonts]] (`fonts`)
        * [[Sound Effects|Personalization#sound-effects]] (`sfx`)
        * [[Backgrounds|Personalization#backgrounds]] (`backgrounds`)
* **[[Terminology]]** (`terminology`)
    * *[[Ingame symbolism|Terminology#ingame-symbolism]]*
        * [[SOLO options|Terminology#solo-options]] (`soloptions`)
            * [["PRO MODE"|Terminology#pro-mode]] (`promode`)
            * [["STRIDE MODE"|Terminology#stride-mode]] (`stridemode`)
        * [[Zen Levels|Terminology#zen-levels]] (`zenlevels`)
        * [[Network icons|Terminology#network-icons]] (`icons`)
    * *[[Common terms|Terminology#common-terms]]*
        * [["Plonker"|Terminology#plonker]] (`plonk`)
        * [["Strider"|Terminology#strider]] (`strider`)
* **[[Troubleshooting]]** (`troubleshooting`)
    * *[[Configuration|Troubleshooting#configuration]]*
        * [[TETR.IO->Discord Account Linking|Troubleshooting#tetrio-discord-account-linking]] (`link`)
        * [[Controllers|Troubleshooting#controllers]] (`controller`)
    * *[[TETR.IO Desktop Specific Troubleshooting|Troubleshooting#tetrio-desktop-specific-troubleshooting]]*
        * [[Dedicated Graphics|Troubleshooting#dedicated-graphics]] (`dgpu`)
        * [[Broken Installer|Troubleshooting#broken-installer]] (`installstuck`)
        * [[Installation Locations|Troubleshooting#installation-locations]] (`installpaths`)
    * *[[Replays|Troubleshooting#replays]]* (`replays`)
        * [[Online Custom Room Replays|Troubleshooting#online-custom-room-replays]]
    * *[[Mobile Support|Troubleshooting#mobile-support]]* (`mobile`)

# 贡献
我（指 ZaptorZap）*没有必要*把这个项目开源，所以没有这么做。如果你有好点子或者想要优化本 FAQ，请联系 Zaptor 本人。即使没有 Github 账户，贡献也十分容易。

<details>
<summary>贡献方式：</summary>

## 简易贡献方式
截至我写这篇 FAQ 的时候，我估计你有七成以上概率是被别人发的链接带到这里的。如果他恰巧是这个项目的维护者，而你想要增补问题，或是发现了内容错误，请直接向这名维护者提出。换言之，就是像几乎所有人下意识的行为一样：**多提问题。**当然，提问题前最好还是要仔细看看这篇 FAQ 和其他相关的网站————或许你可以在这儿/那儿找到答案。

## 进阶贡献方式
当然，现在对该项目最直接的贡献方式与其他 Github 项目完全相同：fork 本项目、用你的用户名新建一个文件夹、往里面创建 `.md` 文件，在里面写上新增内容、在主 branch 提交 pull request。这样，你就能相对直接地贡献本项目，而我不需要做太多额外的工作了。

提交 pull request 后，我会基于最小分类原则，将你的内容与现有 FAQ 内容合并。同时，我也会检查语法、格式与连续性。（老实讲，我认为这类 FAQ 得有高标准的语言，所以我会仔细检查你的编辑）。完事之后，你的内容就能显示在项目的 Wiki 页面了。整个流程应该会在一天之内完成（可能会更久）。
（以上内容适用于英文原版 FAQ，中文 FAQ 的贡献方式待定）

</details>

# 作者
* 英文原版由 ZaptorZap（ZaptorZap#0405）牵头撰写
    * ZaptorZap 负责维护每条来自 bb 的 FAQ 条目，相应的，这些初创的条目归他所有
* 中文版由 Allustrate（Allustrate#8075）翻译完成
* 特别感谢
    * Zudo#0800 - 仅次于 ZaptorZap 的贡献者，贡献了若干 bb FAQ.
        * 他可能在编辑时就在本条目加了一些东西。
    * spoon for making the command to begin with