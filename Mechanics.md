该章节将介绍 TETR.IO 内部的一些机制。

# 四连联盟<sup>[TETRA LEAGUE]</sup>
四连联盟是 TETR.IO 的排位模式，供所有玩家免费游玩，只需注册账号并达到 10 级即可参与。联盟的赛制十分简单——与相似技能的另一名玩家单挑，但部分玩家可能会好奇联盟底层的工作原理与技术参数。
*参见:*
* Tenchi FAQ 的以下条目：
    1. [定段机制](https://tetrio.team2xh.net/?t=faq#decide-rank)
    2. [定级赛后仍无段位](https://tetrio.team2xh.net/?t=faq#placement)
    3. [碰到 TR 相差太多的对手](https://tetrio.team2xh.net/?t=faq#rank-match)
    4. [对手的段位不合实力](https://tetrio.team2xh.net/?t=faq#inconsistent-ranks)

也许 Wiki 上 TETR.IO 的相关内容也能帮到你
* [TETR.IO - 俄罗斯方块中文维基](https://tetris.huijiwiki.com/wiki/TETR.IO#.E5.9B.9B.E8.BF.9E.E8.81.94.E7.9B.9FO)

## 评分偏差值<sup>[Rating Deviation]</sup>
RD 是 Glicko 评分的 **±** 号之后的数字，其全称是 **Rating Deviation**，也即偏差值。
偏差值体现了“你 Glicko-2 评分不确定的程度，越低越好”（游戏内文本）。

一场排位赛后，偏差值*通常*会降低，但也有*增高*的情况。
据 osk，偏差值不会低于 60，但也有一些玩家拿到过 58 的偏差值。
偏差值在达到是 349 之后就不会继续增长。

偏差值会在连续七天未进行排位比赛后，以每天一点的固定速率增加。可在四连频道个人用户页 `https://ch.tetr.io/u/[username]` 中查看你是否处于“不活跃状态”。若你的 Glicko 段位分旁边有 ↗ 的符号，则说明你有一周没打排位了。

## 段位划分
若想查看 TETR.IO 每个段位的最低分数要求，可前往 [Tenchi 的 "TETR.IO STATS"](https://tetrio.team2xh.net/?t=ranks)。
该网站每六小时更新一次段位切线，但游戏内的切线实时变化，所以该页面上的信息**仅供参考**。

若想查看实时切线，可前往四连频道用户页 `https://ch.tetr.io/u/[username]` 的 TETRA LEAGUE 部分。如果你有段位，发挥数据下方会有一个粗略的进度条，显示你的全球排名、升段所需的排名与*保持当前段位*所需的最低排名。

# Handling
Handling controls how your pieces interact with your sustained input to any of the movement keys. They have a dedicated section in the titular HANDLING section of the ingame CONFIG. Below are some short descriptions of these values.
*also see:*
* [25Pi25's YouTube video](https://www.youtube.com/watch?v=rKQZdRu6_g0 "How to properly set your TETR.IO Handling!") summarizing how to set your handling.
* [This instinctual `.gif` file](https://cdn.discordapp.com/attachments/813901028394795078/871859207605985300/DAS_and_ARR.gif) everyone keeps sharing to which I cannot attribute to anyone at this point.
* Tenchi's FAQ on the difference between TETR.IO and Jstris handling
    * A commonly suggested workaround if changing between the two games is really simple, just do some quick addition:
    > `TETR.IO ARR = Jstris ARR`->**`TETR.IO DAS = Jstris DAS + Jstris ARR`**
## Auto Repeat Rate
`[A]`uto `[R]`epeat `[R]`ate<!-- you may take my bold, but yer never taking my bracket design language!!! -->(lower is faster: 0 is instantaneous): This slider controls how quickly pieces move around while holding the left or right movement keys. It's well known that an "optimal" ARR is 0: when ARR is this value, pieces teleport instantly upon DAS charge, allowing for extremely fast play. Good [finesse](https://tetrio.team2xh.net/?t=faq#finesse "Tenchi's FAQ on finesse") is a must-have if using this handling, however!

## Delayed Auto Shift
`[D]`elayed `[A]`uto `[S]`hift(lower is faster): This slider controls how long you hold the left or right movement keys before engaging ARR. To put it simply: 
* DAS is how long you hold L/R before the piece goes brrrr
* ARR is how *quickly* the piece goes brrrr. 

Optimal DAS values largely differ from player to player, so experiment around with different ones! *(hint: you may test your current handling settings from the TEST button in the top right of the HANDLING section)*

## DAS Cut Delay
`[D]`AS `[C]`ut `[D]`elay(higher is slower: 0 disables the system): An experimental and complicated handling setting, DAS Cut Delay hasn't seen much use in professional play. DAS Cut Delay introduces a set of pauses to active DAS, every time one of the two following actions occur:
1. A piece is rotated: 

> <img width="203" height="222" src="https://user-images.githubusercontent.com/64891705/153951912-55dc0c8f-199f-412c-9c36-5fd0b5f3f30d.gif">

2. A piece is spawned: 

> <img width="202" height="239" src="https://user-images.githubusercontent.com/64891705/153951952-e8c4ef71-05b3-4162-bb4b-c1409ec44b99.gif">

If either of these actions occur, **DAS is "paused"**, or "cut" for the amount of frames DCD is configured to. It primarily targets 0ARR play, and aims to make certain finesse moves possible while keeping DAS charged, as well as reducing possible misdrops.

> [➔ A common value for it would be around 1 or 2 frames.](https://tetr.io/about/patchnotes/#chlog_5_0_0)

## Soft Drop Factor
`[S]`oft `[D]`rop `[F]`actor(higher is faster: ♾️ is instantaneous): This slider controlshow quickly your piece will soft drop, given you are holding the soft drop key. It doesn't necessarily multiply current gravity, as you can still soft drop in zero gravity.(0 times anything, even infinity, equals 0)
An optimal value for this would be ♾️, as stacks that require partial soft drops to tuck pieces in is just *not a good stack.* If this functionality is a dealbreaker for you, limiting yourself to 20X or lower, then you have bigger issues to worry about.

### Sonic Drop
To execute a "hard drop without placing the piece", such as those extremely fast T-Spins, turn this slider in the CONFIG to ♾️! Then, use your soft drop key as normal: the piece will rocket down to the bottom instantly now!

![](https://cdn.discordapp.com/attachments/673303546564968566/897711015981113404/unknown.png)

# Super Rotation System
"SRS", or, as this anagram expands to, "`[S]`uper `[R]`otation `[S]`ystem", is the driving force behind how the game handles rotations that intersect the stack. This system has some seemingly inconsistent and unconventional behaviors, especially for certain tucks, so here's some illustrations on such spins.
*also see:*
* The Tetris Wiki on
1. [TETR.IO's 180 kicks](https://tetris.wiki/TETR.IO#180_Kicks)
2. [SRS+](https://tetris.wiki/TETR.IO#SRS.2B)
3. [SRS in general](https://tetris.wiki/Super_Rotation_System)
* [The Hard Drop Wiki on SRS](https://harddrop.com/wiki/SRS)

## ZS Spins
<img align="right" width="232" height="230" src="https://files.catbox.moe/cvoofj.gif">
<img align="right" width="232" height="230" src="https://files.catbox.moe/yau2oj.gif">

Z and S tucks can be confusing to new players, since they rely on impulsively developed rotation systems which carry somewhat unconventional definitions of symmetry; this system, known as SRS, is likely why you're failing to execute successful Z or S spins.

**To execute a wall-less Z spin**, starting from the spawn position, press the **counter clockwise** rotation key, then soft drop and press the **counter clockwise** rotation key once more: (here's an easy way to remember this, assuming you have the default guideline controls: press the **"z"** key twice to **z** spin)
If there is any walls spanning across both sides, as shown in the second half of this gif, simply reverse the rotations and *press the neutral **clockwise** rotation key twice*, instead.

**To execute a wall-less S spin**, starting from the spawn position, press the **clockwise** rotation key, soft drop, and press the **clockwise** rotation key once again: (many new players default to *only* rotating clockwise, as the only feasible key to rotate is the up arrow key, next to all other movement keys. This is why S spins may appear "easier" to a new user.)
Assuming two walls exists, such as the one shown in the second half of this gif, simply reverse the rotations and *press the opposite **counter clockwise** rotation key twice*, instead.

# /set Command Usage
The ingame `/set` command has plenty of valid use case scenarios, but at the end of the day, it still is what you make out of it. That said, here's a bunch of reference to make the most out of this command, without straining your hands typing a preset out manually!

## Automatic Solutions
First, we'll go over automated solutions, from least intrusive to most:
* [Zudo](https://kagar.in/ "Zudo's homepage")'s [Autohost project](https://gitlab.com/Zudo/autohost/ "Source repository -- unrecommended for casual users") includes several commands for room presets. Please refer to this [ingame bot](https://ch.tetr.io/u/autohost)'s [documentation to get started](https://gitlab.com/Zudo/autohost/-/wikis/Get-Started). Once you have your room configured the way you like, use the command `!savepreset <name>`  to save it as a preset. You can then load the settings in the future with `!preset <name>`, or delete them with `!delpreset <name>`. There are a handful of built-in presets that you can view by simply running `!preset`.
* [Zutatensuppe](https://github.com/Zutatensuppe "Zutatensuppe's Github profile")'s custom JavaScript bookmarklet: a quick how-to guide is included both [here](https://github.com/Zutatensuppe/tetrio-preset) and [here](https://www.reddit.com/r/Tetris/comments/r3o5w3/preset_tool_for_custom_multiplayer_room_settings/), alongside source code for the bookmarklet itself.
* [aznguy.mp4](http://aznguy.com/ "aznguy.mp4's homepage")'s console solution: paste the following code into your browser's devtools, accessible by using `F12` in most scenarios(including TETR.IO desktop), to dump your current room's properties into the console. This is a bit of a blunt solution, and it will include lots of extra definitions that would otherwise be assumed(as default settings), so only use this as an inbetween while creating `/set` presets from scratch!
```js
var configs = document.getElementsByClassName("room_config_item")
var cmd = '/set '

for(let i = 0; i<configs.length; i++) {
    var v = configs[i]
    var datIdx = v.getAttribute('data-index')
    if(datIdx&&datIdx.match(/.{4}./)) {
        cmd+=${datIdx}=${v.value=='on'?v.checked+0:v.value};\

    }
}
console.log(cmd)
```

## Manual reference
Here's some pointers if you'd like to avoid the automated solutions and instead create your own:
* [aznguy.mp4](http://aznguy.com/ "aznguy.mp4's homepage")'s list of `/set` attributes: as pinned in #tetrio on the official TETR.IO Discord server, it's also available [on Tenchi's FAQ](https://tetrio.team2xh.net/?t=faq#commands).
* [ZaptorZap](https://github.com/ZaptorZap/tetriofaq "ZaptorZap's github profile")'s `.txt` file of complete `/set` presets: it's always nice to learn by example, so here's a five for one deal! Download it [here](https://cdn.discordapp.com/attachments/763146093655359488/917684858099232798/tetrio_multiplayer_rule_presets.txt) (if you have suggestions for new presets, feel free to direct message ZaptorZap#0405 about them!)
As well as these resources, here's some more specific advice: note that `/set` presets **are bound by TETR.IO's 512 character chat limit**. If a `/set` preset calls for more than this limit, either split it up into two halves or try to truncate defaults settings out.

# In general
Here are some otherwise hard to categorize mechanics. They're often misunderstood or not understood at all.

## Fire
The "fire bar" effect triggers when you build up enough "fire points" to cause it. You can accumulate fire points by clearing a large spike, keeping a large back to back chain up, or, by koing people (koing people is the most effective way to build fire points.). You also steal fire points from the people you've ko'd; you can see how filled your ko'd user's fire bar was by looking at the little percentage sign next to their name. This whole system is entirely cosmetic, and can be disabled from the settings.

## Character System
First revealed in mid-November 2020 and developed since, the prototyped "Character System" is planned to be TETR.IO's "Beta" feature.
* For Character System conversation, please check out the *#Official Character System Thread* in [the TETR.IO Discord server](https://l.tetr.io/discord). It forks off from #lobby.
* Otherwise, [this supplementary FAQ](https://docs.google.com/document/d/1gRX1lorozF2NeJqgdkGyqrqkD-dD0wjYRimNQHGPj0w/edit) created by [TwoQuantumBits](https://2qb.carrd.co/ "TwoQuantumBits's webpage") may be of use.
* The above links to [this in-depth, but slightly less dated, unofficial documentation](https://docs.google.com/spreadsheets/d/1LjoLa3cXIp9vhmNoadk2PWRyFHFnYlOfnavs3Ga2gis/edit#gid=353436719) created by [SigmaZero](https://www.youtube.com/channel/UC9Qal7IJul-6iC3YvYZ4Q1A "SigmaZero's linked YouTube page") on the system.
* If you're still skeptical to the validity of these pages, [here's documentation by osk himself](https://characters.osk.sh/). **Please note that this documentation is wildly out of date!**

## Badges
Badges are simple graphics placed on a specific and registered user's userpage or player card signifying that user's achievements. If you're looking for your first badge, go for [the "Secret Grade" badge](https://tetris.wiki/TETR.IO_Badges#Secret_Grade)! You can attain this badge with the solo custom game mode, with gravity disabled. If you take your time, you'll likely get it first try!
