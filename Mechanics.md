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

# 操作参数
操作参数可调整持续按键时方块的移动属性。玩家可在 CONFIG 设置选单中 HANDLING 部分调整操作参数。下面将简要介绍游戏中可供调整的操作参数。
*参见:*
* [25Pi25 的 YouTube 视频](https://www.youtube.com/watch?v=rKQZdRu6_g0 "How to properly set your TETR.Io Handling!") - 简要提供了调整操作参数的建议。
* [这个 `.gif` 图片](https://cdn.discordapp.com/attachments/813901028394795078/871859207605985300/DAS_and_ARR.gif) - 原作者不明，但在 TETR.IO 社区广为流传。
* Tenchi 的 FAQ 中关于 TETR.IO 与 Jstris 参数的差异
    * 简而言之，满足以下公式：
    > `TETR.IO ARR = Jstris ARR`->**`TETR.IO DAS = Jstris DAS + Jstris ARR`**

## 移动重复延迟<sup>[Auto Repeat Rate]</sup>
移动重复延迟（`[A]`uto `[R]`epeat `[R]`ate<!--行吧我就保留你这格式了，算你厉害。 - xb--><!-- you may take my bold, but yer never taking my bracket design language!!! -->（越低越快，零为瞬移）：ARR 影响方块在持续按下向左或向右时，方块移动的速率。当 ARR 为零时，方块在 DAS 充能完毕后就会撞墙，这样极大提升了操作速度，因此有人将零 ARR 称为“最优” ARR。然而，其性能几乎只有在[极简操作](https://tetris.huijiwiki.com/p/3456 "极简操作 - 俄罗斯方块中文而维基")下才能得到完全发挥。

## 自动移动延迟<sup>[Delayed Auto Shift]</sup>
自动移动延迟（`[D]`elayed `[A]`uto `[S]`hift（越低越快）：ARR 生效前需要持续按下方向键的时间。简而言之：

 > **Let the bass kick O-----o-o-o-o-o-o-o-o-o-o**
* O和第一个o之间的等待时间可理解为 DAS
* 后续的 o 之间的重复时间可理解为 ARR。

上文来自[俄罗斯方块中文导航]([https://farter.cn/nav)。

“最优” DAS 因人而异，可通过 HANDLING 章节的 TEST 按钮来测试 DAS 是否趁手。

## DAS 打断延迟<sup>[DAS Cut Delay]</sup>
`[D]`AS `[C]`ut `[D]`elay（越高越慢，若为零则不生效）：作为一项较复杂的实验性参数，高端玩家很少特意使用 DCD。
DAS 打断将在以下情况下生效，打断期间内，DAS 无法充能：
1. 方块旋转：
> <img width="203" height="222" src="https://user-images.githubusercontent.com/64891705/153951912-55dc0c8f-199f-412c-9c36-5fd0b5f3f30d.gif">
2. 新方块生成
> <img width="202" height="239" src="https://user-images.githubusercontent.com/64891705/153951952-e8c4ef71-05b3-4162-bb4b-c1409ec44b99.gif">

发生上述两种操作时，**DAS 停止充能**一段时间，这段时间即为 DCD。DCD 主要针对 0ARR 环境，旨在让 DAS 充能的情况下完成特定的极简操作。该参数也可以避免操作失误。

> [➔ A common value for it would be around 1 or 2 frames.](https://tetr.io/about/patchnotes/#chlog_5_0_0)

## 软降倍率<sup>[Soft Drop Factor]</sup>
> 其实应该叫软降速率倍率的……但是太拗口了。

`[S]`oft `[D]`rop `[F]`actor（越高越快，♾️是瞬降）：该参数控制方块在按下软降时，方块降落的速度。该参数并不一定要乘上当前的重力，毕竟零重力下方块还是可以软降。（小学数学：零乘任何数都是零，即使是无穷大）
推荐将这一参数设置为 ♾️。毕竟需要大量软降的堆叠只能算是[半完整堆叠](https://tetris.huijiwiki.com/p/3451)。
如果你觉得高 SDF 有悖常识，甚至要把它设置到 20X 甚至更低，那你的问题可能出在别的地方。<!--啥呀这-->

### 瞬降
如果想要做 T-Spin 或者其他“不锁定的硬降”，就把 SDF 拉到 ♾️ 吧！这样，一按下软降，方块就会马上落到堆叠上面了。

![](https://cdn.discordapp.com/attachments/673303546564968566/897711015981113404/unknown.png)

# 超级旋转系统<sup>[Super Rotation System]</sup>
"SRS"，也即`[S]`uper `[R]`otation `[S]`ystem，超级旋转系统，是现代方块通用的旋转系统。

与其他旋转系统，如 TGM 系列中的 ARS 一样，SRS 控制了方块在堆叠中旋转的方式。

相较于其他旋转系统，SRS 在方块的扭转等方面有若干特性，下面的几个链接将带你了解这些特殊的扭转特性：
* 俄罗斯方块中文维基的这些内容：
1. [TETR.IO 的 180 度踢墙](https://tetris.huijiwiki.com/wiki/TETR.IO#180度踢墙)
2. [SRS+](https://tetris.huijiwiki.com/wiki/TETR.IO#SRS.2B)
3. [SRS](https://tetris.huijiwiki.com/wiki/SRS)

## S-Spin 与 Z-Spin
<img align="right" width="232" height="230" src="https://files.catbox.moe/cvoofj.gif">
<img align="right" width="232" height="230" src="https://files.catbox.moe/yau2oj.gif">

> 红左绿右，有墙则反。 ——xb 自编的记忆口诀。

新玩家可能较难理解 S-Spin 与 Z-Spin，因为 SRS 的制作并没有太多考虑，只是给“对称”下了几个反常的定义。正是这些定义让新玩家常常无法完成 S-Spin 与 Z-Spin。

**如果没有墙，完成 Z-Spin** 需要从初始朝向**逆时针**旋转一次，软降，然后再用**逆时针**把方块塞进去。

> 大多数左手旋转玩家把 Z 键设为逆时针的按键，所以 **Z-Spin** 需要按两次 **Z** 键 ——Zaptor 的助记法。

反之，若两边都有墙（如 gif 的后半部分），就需要**顺时针**旋转两次了。

**如果没有墙，完成 S-Spin** 需要从初始朝向**顺时针**旋转一次，软降，然后再用**顺时针**把方块塞进去。

> 大多数新手只会使用上键顺时针单向旋转，所以 S-Spin 对新玩家可能“更简单”。

反之，若两边都有墙（如 gif 的后半部分），就需要**逆时针**旋转两次了。

# /set 指令用法
游戏内的 `/set` 指令有多种使用场合，大部分由社区玩家开发。下面提供了其中主要指令的用法，这样你就不用在游戏中花时间翻找指令列表了。

## 自动填充
以下方式按对游戏底层代码的影响程度排列，从低到高：
* [Zudo](https://kagar.in/ "Zudo 的个人主页")的 [Autohost 项目](https://gitlab.com/Zudo/autohost/ "源码仓库 -- 不推荐一般用户访问")有若干房间预设的代码。可参照该[游戏内 bot](https://ch.tetr.io/u/autohost) 的[使用方式](https://gitlab.com/Zudo/autohost/-/wikis/Get-Started)。设定好房间之后，使用代码 `!savepreset <name>` 即可保存。日后可使用 `!preset <name>` 或 `!delpreset <name>` 来使用或删除这些预设。该项目自带一些预设，可使用 `!preset` 浏览。
* [Zutatensuppe](https://github/com/Zutatensuppe "Zutatensuppe 的 Github 用户页)的自定义 JavaScript 书签：[快速指南 1](https://github.com/Zutatensuppe/tetrio-preset)、[快速指南 2](https://www.reddit.com/r/Tetris/comments/r3o5w3/preset_tool_for_custom_multiplayer_room_settings/)。两篇指南中都有该项目的源代码。
* [aznguy.mp4](http://aznguy.com "aznguy.mp4 的主页")的控制台解决方案：将夏磊代码复制到浏览器的开发者工具中（默认通过 `F12` 打开），以将该房间的属性输入到控制台中。该方法对游戏底层代码影响交大，且需要输入大量额外默认的定义。因此，该方法只适用于从零新建 `/set` 预设的情况。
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
