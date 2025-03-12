# Ed Pegg Jr's Busy Beaver Turmite Challenge #

What turmite runs the longest before becoming predictable?

## Current Status ##

|        | 2-color|3-color|4-color|5-color|6-color|
|:-------|:-------|:------|:------|:------|:------|
|1-state| 9,977 steps<br><code>{{{1,2,0}, {0,8,0}}}</code><br>Langton's Ant | 67,620,060 +10 steps<br><code>{{{1,2,0}, {2,1,0}, {0,4,0}}}</code><br>Hutton/Pegg<br><a href='EdPeggsBusyBeaverTurmiteChallenge#Unresolved_1-state_3-color_relative_movement_turmites'>9 unresolved</a> | 96,557,145,085 steps<br><code>{{{1,4,0}, {2,1,0}, {3,2,0}, {0,4,0}}}</code><br>Rosie Fay<br><a href='EdPeggsBusyBeaverTurmiteChallenge#Unresolved_1-state_4-color_relative_movement_turmites'>91 unresolved</a> | ~217,782,000,000 steps<br><code>{{{1,2,0}, {2,4,0}, {3,4,0}, {4,4,0}, {0,8,0}}}</code><br>Ed Pegg Jr<br> <a href='UnresolvedTurmites1States5Colors'>612 unresolved</a> | ~10,660,000,000,000 steps<br><code>{{{1,2,0}, {2,4,0}, {3,4,0}, {4,4,0}, {5,4,0}, {0,8,0}}}</code><br>CatsAreFluffy<br> |
|2-state| 9,533,133,147,000 +2,000 steps<br><code>{{{0,1,1}, {0,4,0}}</code>,<br><code>{{1,4,0}, {1,2,1}}}</code><br>Mark Jeronimus<br><a href='UnresolvedTurmites2States2Colors'>570 unresolved</a> | 1.9*10^61 steps<br><code>{{{1,1,1}, {0,8,1}, {1,1,0}}</code>,<br><code>{{2,8,0}, {1,1,0}, {1,1,1}}}</code><br>Georgi Gochev | ??? | ??? |  ??? |
|3-state| ??? |  ??? | ??? |  ??? |  ??? |
|4-state| ??? |  ??? |  ??? | ??? |  ??? |

<h2>Resolved Turmites</h2>

<h3>Resolved 1-state 3-color relative movement turmites</h3>

Turmites (1-state 3-color) that last more than 2 million steps. There are <a href='EdPeggsBusyBeaverTurmiteChallenge#Unresolved_1-state_3-color_relative_movement_turmites'>9 unresolved 1s3c turmites</a>.<br>

| code | outcome| image |
|:-----|:-------|:-----:|
| <code>{{{1,2,0}, {2,1,0}, {0,4,0}}}</code> | Highway at 67,620,060 +10<br>by Hutton/Pegg | <a href='http://gollygang.github.io/ruletablerepository/downloads/t13r120210040.png'><img src='http://gollygang.github.io/ruletablerepository/downloads/t13r120210040_small.png' /></a> |
| <code>{{{1,4,0}, {2,2,0}, {1,8,0}}}</code> | Langton switchback at 18,492,093<br>by Ed Pegg Jr | <a href='http://gollygang.github.io/ruletablerepository/downloads/t13r140220180.png'><img src='http://gollygang.github.io/ruletablerepository/downloads/t13r140220180_small.png' /></a>  |
| <code>{{{1,2,0}, {2,4,0}, {0,8,0}}}</code> | Highway at 2,670,085<br>by Ed Pegg Jr | <a href='http://gollygang.github.io/ruletablerepository/downloads/t13r120240080.png'><img src='http://gollygang.github.io/ruletablerepository/downloads/t13r120240080_small.png' /></a> |

<h3>Resolved 1-state 4-color relative movement turmites</h3>

Turmites (1-state 4-color) that last more than a billion steps, or that have interesting behavior (high-period highways, traps/wedges, islands, nice patterns). There are <a href='EdPeggsBusyBeaverTurmiteChallenge#Unresolved_1-state_4-color_relative_movement_turmites'>91 unresolved 1s4c turmites</a>.<br>

| code | outcome | image |
|:-----|:--------|:-----:|
| <code>{{{1,4,0}, {2,2,0}, {3,8,0}, {0,8,0}}}</code> | Highway at 6,650,200,000 <br>by Georgi Gochev | <img src='http://gollygang.github.io/ruletablerepository/downloads/t14r140220380080_small.png' />  |
| <code>{{{1,2,0}, {2,8,0}, {3,1,0}, {1,4,0}}}</code> | Wedge at 5,928,300,000 <br>by Georgi Gochev | <img src='http://gollygang.github.io/ruletablerepository/downloads/t14r120280310140_small.png' />  |
| <code>{{{1,4,0}, {2,2,0}, {3,2,0}, {2,8,0}}}</code> | Highway at 4,915,000,000 <br>by Georgi Gochev | <img src='http://gollygang.github.io/ruletablerepository/downloads/t14r140220320280_small.png' />  |
| <code>{{{1,2,0}, {2,4,0}, {3,2,0}, {3,1,0}}}</code> | Dual Highway at 4,391,220,000 +10000<br>by Dean Hickerson | <a href='http://gollygang.github.io/ruletablerepository/downloads/t14r120240320310.png'><img src='http://gollygang.github.io/ruletablerepository/downloads/t14r120240320310_small.png' /></a>  |
| <code>{{{1,2,0}, {2,4,0}, {3,4,0}, {0,8,0}}}</code> | Highway at 1,589,104,000 +1,000 | <a href='http://gollygang.github.io/ruletablerepository/downloads/t14r120240340080.png'><img src='http://gollygang.github.io/ruletablerepository/downloads/t14r120240340080_small.png' /></a> |
| <code>{{{1,4,0}, {2,2,0}, {3,8,0}, {0,2,0}}}</code> | Highway at 1,468,709,000 +1000<br>by Ed Pegg Jr | <a href='http://gollygang.github.io/ruletablerepository/downloads/t14r140220380020.png'><img src='http://gollygang.github.io/ruletablerepository/downloads/t14r140220380020_small.png' /></a>  |
| <code>{{{1,2,0}, {2,4,0}, {3,2,0}, {0,1,0}}}</code> | Highway at 1,167,460,000 <br>by Georgi Gochev | <img src='http://gollygang.github.io/ruletablerepository/downloads/t14r120240320010_small.png' />  |
| <code>{{{1,2,0}, {2,2,0}, {3,4,0}, {0,8,0}}}</code> | Period-185,236 highway at 255,062,383<br>By Ed Pegg Jr | <a href='http://gollygang.github.io/ruletablerepository/downloads/t14r120220340080.png'><img src='http://gollygang.github.io/ruletablerepository/downloads/t14r120220340080_small.png' /></a> |
| <code>{{{1,2,0}, {2,2,0}, {3,4,0}, {0,4,0}}}</code> | Period-327,776 highway at 148,555,690<br>By Ed Pegg Jr | <a href='http://gollygang.github.io/ruletablerepository/downloads/t14r120220340040.png'><img src='http://gollygang.github.io/ruletablerepository/downloads/t14r120220340040_small.png' /></a>  |
| <code>{{{1,2,0}, {2,2,0}, {3,2,0}, {1,8,0}}}</code> | Period-964 highway, saltus 6,6, at 23,954,482,122<br>by Rosie Fay | |
| <code>{{{1,4,0}, {2,1,0}, {3,2,0}, {0,4,0}}}</code> | Period-174 highway, saltus -2,0, at 96,557,145,085<br>by Rosie Fay | |

<h3>Resolved 1-state 5-color relative movement turmites</h3>

Turmites (1-state 5-color) that last more than a billion steps, or that have interesting behavior (high-period highways, traps/wedges, islands, nice patterns). There are <b>574</b> unresolved turmites listed at the subpage, <a href='UnresolvedTurmites1States5Colors'>UnresolvedTurmites1States5Colors</a>.<br>

| code | outcome | image |
|:-----|:--------|:-----:|
| <code>{{{1,2,0}, {2,4,0}, {3,4,0}, {4,4,0}, {0,8,0}}}</code> | Highway at 217,782,000,000 +10,000,000<br>by Ed Pegg Jr<br>Part of Langton's Ant series | |
| <code>{{{1,4,0}, {2,2,0}, {3,8,0}, {4,8,0}, {3,2,0}}}</code> | highway at 869,794,833<br>by Ed Pegg Jr | |
| <code>{{{1,2,0}, {2,2,0}, {3,4,0}, {4,2,0}, {4,1,0}}}</code> | double highway at 775,686,809<br>by Ed Pegg Jr | |
| <code>{{{1,2,0}, {2,2,0}, {3,4,0}, {4,1,0}, {0,1,0}}}</code> | highway 499,990,000<br>by Ed Pegg Jr | |
| <code>{{{1,2,0}, {2,1,0}, {3,2,0}, {4,8,0}, {0,4,0}}}</code> | highway at 485,664,513<br>by Ed Pegg Jr | |
| <code>{{{1,4,0}, {2,1,0}, {3,2,0}, {4,1,0}, {2,4,0}}}</code> | highway at 148,978,433<br>by Ed Pegg Jr | |
| <code>{{{1,2,0}, {2,1,0}, {3,4,0}, {4,4,0}, {4,1,0}}}</code> | double highway at 136,800,000<br>by Georgi Gochev | |
| <code>{{{1,2,0}, {2,4,0}, {3,4,0}, {4,2,0}, {1,8,0}}}</code> | trap at 35,300,000<br>by Ed Pegg Jr | |
| <code>{{{1,2,0},{2,1,0},{3,2,0},{4,8,0},{2,2,0}}}</code> | highway at 1301538189, period 98, saltus 0,2<br>by Rosie Fay | |
| <code>{{{1,2,0},{2,1,0},{3,4,0},{4,1,0},{2,2,0}}}</code> | highway at 276757358, period 88, saltus 2,0<br>by Rosie Fay | |
| <code>{{{1,2,0},{2,1,0},{3,4,0},{4,1,0},{3,2,0}}}</code> | highway at 2002120074, period 144, saltus 0,-2<br>by Rosie Fay | |
| <code>{{{1,2,0},{2,1,0},{3,8,0},{4,2,0},{4,1,0}}}</code> | highway at 5472298682, period 42, saltus -1,-1<br>by Rosie Fay | |
| <code>{{{1,2,0},{2,2,0},{3,1,0},{4,8,0},{0,1,0}}}</code> | highway at 1441545729, period 96, saltus -2,2<br>by Rosie Fay | |
| <code>{{{1,2,0},{2,2,0},{3,2,0},{4,1,0},{0,8,0}}}</code> | highway at 7071821517, period 1519, saltus 6,13<br>by Rosie Fay | |
| <code>{{{1,2,0},{2,2,0},{3,2,0},{4,4,0},{1,8,0}}}</code> | highway at 3281052733, period 140, saltus 0,2<br>by Rosie Fay | |
| <code>{{{1,2,0},{2,2,0},{3,2,0},{4,8,0},{0,2,0}}}</code> | highway at 8817704078, period 332, saltus -2,2<br>by Rosie Fay | |
| <code>{{{1,2,0},{2,2,0},{3,2,0},{4,8,0},{1,1,0}}}</code> | highway at 231822155, period 112, saltus -2,0<br>by Rosie Fay | |
| <code>{{{1,2,0},{2,2,0},{3,4,0},{4,8,0},{0,8,0}}}</code> | highway at 74190635, period 80, saltus -2,0<br>by Rosie Fay | |
| <code>{{{1,2,0},{2,2,0},{3,8,0},{4,2,0},{1,1,0}}}</code> | highway at 169779758, period 92, saltus 2,0<br>by Rosie Fay | |
| <code>{{{1,2,0},{2,4,0},{3,1,0},{4,1,0},{3,8,0}}}</code> | highway at 9772987, period 49, saltus -2,1<br>by Rosie Fay | |
| <code>{{{1,2,0},{2,4,0},{3,1,0},{4,4,0},{0,1,0}}}</code> | highway at 138843634, period 124, saltus 0,2<br>by Rosie Fay | |
| <code>{{{1,2,0},{2,4,0},{3,2,0},{4,2,0},{1,8,0}}}</code> | highway at 2412646, period 110, saltus 2,0<br>by Rosie Fay | |
| <code>{{{1,2,0},{2,4,0},{3,4,0},{4,8,0},{0,2,0}}}</code> | highway at 1002391344, period 4953, saltus 12,-17<br>by Rosie Fay | |
| <code>{{{1,2,0},{2,4,0},{3,8,0},{4,2,0},{0,2,0}}}</code> | highway at 9731529411, period 179, saltus 2,1<br>by Rosie Fay | |
| <code>{{{1,2,0},{2,8,0},{3,2,0},{4,4,0},{0,4,0}}}</code> | highway at 4893974676, period 322274, saltus -107,9<br>by Rosie Fay | |
| <code>{{{1,2,0},{2,8,0},{3,2,0},{4,4,0},{1,1,0}}}</code> | highway at 11955373, period 76, saltus 2,0<br>by Rosie Fay | |
| <code>{{{1,2,0},{2,8,0},{3,4,0},{4,2,0},{0,2,0}}}</code> | highway at 272516201, period 106, saltus 0,-2<br>by Rosie Fay | |
| <code>{{{1,2,0},{2,8,0},{3,4,0},{4,4,0},{1,1,0}}}</code> | highway at 733269276, period 208, saltus 2,0<br>by Rosie Fay | |
| <code>{{{1,4,0},{2,1,0},{3,1,0},{4,1,0},{2,2,0}}}</code> | highway at 8708075614, period 53, saltus -1,0<br>by Rosie Fay | |
| <code>{{{1,4,0},{2,1,0},{3,1,0},{4,2,0},{2,8,0}}}</code> | highway at 11283153, period 33, saltus -1,0<br>by Rosie Fay | |
| <code>{{{1,4,0},{2,2,0},{3,1,0},{4,1,0},{0,8,0}}}</code> | highway at 3130206318, period 94, saltus 0,2<br>by Rosie Fay | |
| <code>{{{1,4,0},{2,2,0},{3,1,0},{4,8,0},{2,8,0}}}</code> | highway at 7486624993, period 162, saltus 0,-2<br>by Rosie Fay | |
| <code>{{{1,4,0},{2,2,0},{3,2,0},{4,1,0},{0,2,0}}}</code> | highway at 66301186, period 102, saltus 2,0<br>by Rosie Fay | |
| <code>{{{1,4,0},{2,2,0},{3,2,0},{4,1,0},{1,8,0}}}</code> | highway at 4925873, period 78, saltus -2,0<br>by Rosie Fay | |
| <code>{{{1,4,0},{2,2,0},{3,2,0},{4,8,0},{0,4,0}}}</code> | highway at 28208033, period 190, saltus 0,2<br>by Rosie Fay | |
| <code>{{{1,4,0},{2,2,0},{3,4,0},{4,2,0},{1,1,0}}}</code> | highway at 512935190, period 396, saltus -3,3<br>by Rosie Fay | |
| <code>{{{1,4,0},{2,2,0},{3,4,0},{4,8,0},{1,8,0}}}</code> | highway at 238613221, period 144, saltus 2,0<br>by Rosie Fay | |
| <code>{{{1,4,0},{2,4,0},{3,2,0},{4,1,0},{0,4,0}}}</code> | highway at 119832858, period 270, saltus -2,0<br>by Rosie Fay | |
| <code>{{{1,4,0},{2,4,0},{3,2,0},{4,1,0},{3,8,0}}}</code> | highway at 119950543, period 57, saltus -1,0<br>by Rosie Fay | |
| <code>{{{1,4,0},{2,4,0},{3,2,0},{4,2,0},{0,8,0}}}</code> | highway at 928283721, period 248, saltus 0,-2<br>by Rosie Fay | |
| <code>{{{1,2,0},{2,1,0},{3,2,0},{4,4,0},{3,1,0}}}</code> | double highway at ~3423000<br>by Rosie Fay | |
| <code>{{{1,2,0},{2,1,0},{3,2,0},{4,8,0},{4,1,0}}}</code> | double highway at ~653M<br>by Rosie Fay | |
| <code>{{{1,2,0},{2,1,0},{3,8,0},{4,1,0},{3,4,0}}}</code> | double highway at ~45M<br>by Rosie Fay | |
| <code>{{{1,2,0},{2,1,0},{3,8,0},{4,4,0},{1,1,0}}}</code> | wedge at ~21M<br>by Rosie Fay | |
| <code>{{{1,2,0},{2,2,0},{3,2,0},{4,8,0},{4,1,0}}}</code> | double highway at ~4283M<br>by Rosie Fay | |
| <code>{{{1,2,0},{2,4,0},{3,1,0},{4,1,0},{1,1,0}}}</code> | double highway at ~730M<br>by Rosie Fay | |
| <code>{{{1,2,0},{2,4,0},{3,2,0},{4,1,0},{3,1,0}}}</code> | double highway at ~4391M<br>by Rosie Fay | |
| <code>{{{1,2,0},{2,4,0},{3,8,0},{4,8,0},{1,8,0}}}</code> | diamond at 0<br>by Rosie Fay | |
| <code>{{{1,2,0},{2,8,0},{3,2,0},{4,1,0},{3,4,0}}}</code> | double highway at ~155M<br>by Rosie Fay | |

<h3>Resolved 2-state 2-color relative movement turmites</h3>

Turmites (2-state 2-color) that last more than a billion steps, or that have interesting behavior (high-period highways, traps/wedges, islands, nice patterns). There are <a href='UnresolvedTurmites2States2Colors'>570 unresolved 2c2c turmites</a>.<br>

|  code  | outcome | image |
|:-------|:--------|:-----:|
| <code>{{{0,1,1}, {0,4,0}}, {{1,4,0}, {1,2,1}}}</code> <br><br> <code>{{{1,4,0}, {0,1,1}}, {{0,4,0}, {1,2,1}}}</code> | Highway at 9,533,133,147,000 +2,000<br>by Mark Jeronimus | <a href='http://gollygang.github.io/ruletablerepository/downloads/t22r011040140121.png'><img src='http://gollygang.github.io/ruletablerepository/downloads/t22r011040140121_small.png' /></a> <a href='http://gollygang.github.io/ruletablerepository/downloads/t22r011040140121_detail.png'><img src='http://gollygang.github.io/ruletablerepository/downloads/t22r011040140121_detail_small.png' /></a> |
| <code>{{{1,2,0}, {0,1,1}}, {{0,2,0}, {1,2,1}}}</code> | Highway at 3,511,330,000,000 +10,000,000<br>First time highway detected at 39 millions.<br>by Georgi Gochev | <a href='http://gollygang.github.io/ruletablerepository/downloads/t22r120011020121.png'><img src='http://gollygang.github.io/ruletablerepository/downloads/t22r120011020121_small.png' /></a>  |
| <code>{{{1,2,1}, {0,8,1}}, {{1,8,1}, {0,1,0}}}</code> | Highway at 8,362,028,000 +1000<br>by Mark Jeronimus.<br>Slightly modified version of a rule by Georgi Gochev | <a href='http://gollygang.github.io/ruletablerepository/downloads/t22r121081181010.png'><img src='http://gollygang.github.io/ruletablerepository/downloads/t22r121081181010_small.png' /></a>  |
| <code>{{{1,2,1}, {0,8,0}}, {{1,2,0}, {0,1,0}}}</code><br>Mirror version:<br><code>{{{1,8,1}, {0,2,0}}, {{1,8,0}, {0,1,0}}}</code> | Wedge at 7,734,883,000  +1,000<br>By Georgi Gochev | <a href='http://gollygang.github.io/ruletablerepository/downloads/t22r121080120010.png'><img src='http://gollygang.github.io/ruletablerepository/downloads/t22r121080120010_small.png' /></a>  |
| <code>{{{0,2,1}, {1,2,0}}, {{1,8,1}, {0,4,0}}}</code> | Highway at 3,133,860,000 +10,000<br>by Ed Pegg Jr | <a href='http://gollygang.github.io/ruletablerepository/downloads/t22r021120181040.png'><img src='http://gollygang.github.io/ruletablerepository/downloads/t22r021120181040_small.png' /></a> |
| <code>{{{0,4,1}, {0,1,1}}, {{1,2,1}, {0,1,0}}}</code><br>Rotated version:<br><code>{{{1,2,0}, {0,1,1}}, {{0,4,0}, {0,1,0}}}</code> | Trapped at 1,457,592,964 +2 <br>by Mark Jeronimus | <a href='http://gollygang.github.io/ruletablerepository/downloads/t22r041011121010.png'><img src='http://gollygang.github.io/ruletablerepository/downloads/t22r041011121010_small.png' /></a> <a href='http://gollygang.github.io/ruletablerepository/downloads/t22r041011121010v.png'><img src='http://gollygang.github.io/ruletablerepository/downloads/t22r041011121010v_small.png' /></a>  |
| <code>{{{0,1,1}, {1,1,1}}, {{1,2,0}, {0,1,1}}}</code><br><code>{{{1,2,1}, {0,1,0}}, {{0,1,0}, {1,1,0}}}</code> | Highway at 1,368,150,000 +1,000 <br>by Mark Jeronimus | <a href='http://gollygang.github.io/ruletablerepository/downloads/t22r011111120011.png'><img src='http://gollygang.github.io/ruletablerepository/downloads/t22r011111120011_small.png' /></a>  |
| <code>{{{1,2,1}, {0,2,0}}, {{1,1,0}, {1,8,0}}}</code> | Highway at 1,347,724,200 +1,000 <br>by Mark Jeronimus| <a href='http://gollygang.github.io/ruletablerepository/downloads/t22r121020110180.png'><img src='http://gollygang.github.io/ruletablerepository/downloads/t22r121020110180_small.png' /></a>  |
| <code>{{{1,4,0}, {0,2,1}}, {{1,1,0}, {0,1,1}}}</code> | Highway at 1,229,154,000 +1,000 <br>by Mark Jeronimus | <a href='http://gollygang.github.io/ruletablerepository/downloads/t22r140021110011.png'><img src='http://gollygang.github.io/ruletablerepository/downloads/t22r140021110011_small.png' /></a>  |
| <code>{{{1,2,0}, {0,8,1}}, {{1,8,0}, {1,2,0}}}</code><br>Mirrored version:<br><code>{{{1,2,1}, {1,8,1}}, {{1,8,1}, {0,2,0}}}</code> | Trapped at 1,119,960,690 +100 <br>by Mark Jeronimus| <a href='http://gollygang.github.io/ruletablerepository/downloads/t22r120081180120.png'><img src='http://gollygang.github.io/ruletablerepository/downloads/t22r120081180120_small.png' /></a> <a href='http://gollygang.github.io/ruletablerepository/downloads/t22r120081180120v.png'><img src='http://gollygang.github.io/ruletablerepository/downloads/t22r120081180120v_small.png' /></a>  |
| <code>{{{1,2,1}, {0,1,1}}, {{1,2,0}, {0,8,1}}}</code><br>Mirror version:<br><code>{{{1,8,1}, {0,1,1}}, {{1,8,0}, {0,2,1}}}</code> | wedge at 838,149,257 | <img src='http://gollygang.github.io/ruletablerepository/downloads/{{1,2,1},{0,1,1}},{{1,2,0},{0,8,1}}}.png' /> |
| <code>{{{1,1,1}, {0,2,1}}, {{1,2,1}, {0,1,0}}}</code><br>Mirrored version:<br><code>{{{1,1,1}, {0,8,1}}, {{1,8,1}, {0,1,0}}}</code><br>Rotated version:<br><code>{{{1,2,0}, {0,1,1}}, {{1,1,0}, {0,2,0}}}</code><br>Rotated mirrored version:<br><code>{{{1,8,0}, {0,1,1}}, {{1,1,0}, {0,8,0}}}</code> | Double highway at 238,951,300 +100<br>By Georgi Gochev | <a href='http://gollygang.github.io/ruletablerepository/downloads/t22r111081181010.png'><img src='http://gollygang.github.io/ruletablerepository/downloads/t22r111081181010_small.png' /></a>  |
| <code>{{{0,1,1}, {1,2,0}}, {{1,2,0}, {0,2,1}}}</code><br><code>{{{1,2,1}, {0,2,0}}, {{0,1,0}, {1,2,1}}}</code> | Spiral after chaos,<br>at 140,900,000 +100,000<br>Independently by Ed Pegg Jr and Mark Jeronimus | <a href='http://gollygang.github.io/ruletablerepository/downloads/t22r121020010121.png'><img src='http://gollygang.github.io/ruletablerepository/downloads/t22r121020010121_small.png' /></a>  |
| <code>{{{1,2,1}, {0,8,1}}, {{1,4,0}, {1,1,0}}}</code><br><code>{{{1,4,1}, {1,1,1}}, {{1,2,0}, {0,8,0}}}</code> | Langton switchback at 70,500,000 +100,000<br>By Georgi Gochev | <a href='http://gollygang.github.io/ruletablerepository/downloads/t22r121081140110.png'><img src='http://gollygang.github.io/ruletablerepository/downloads/t22r121081140110_small.png' /></a> |
| <code>{{{1,2,1}, {0,4,0}}, {{0,1,0}, {1,1,1}}}</code><br><code>{{{0,1,1}, {1,1,0}}, {{1,2,0}, {0,4,1}}</code>| wedge at 67,689,229 | <img src='http://gollygang.github.io/ruletablerepository/downloads/{{{1,2,1},{0,4,0}},{{0,1,0},{1,1,1}}}.png' /> |
| <code>{{{1,2,0}, {1,4,1}}, {{1,1,0}, {0,4,1}}}</code> | Highway at gen 63,278,000 +1000<br>(Period = 87512)<br>by Ed Pegg Jr | <a href='http://gollygang.github.io/ruletablerepository/downloads/t22r120141110041.png'><img src='http://gollygang.github.io/ruletablerepository/downloads/t22r120141110041_small.png' /></a>  |
| <code>{{{1,4,1}, {0,1,0}}, {{1,2,0}, {1,1,1}}}</code> | Double highway at 36,104,340 +20<br>This rule produces islands<br>connected to the mainland by highways, but, by 36M generations, the mainland has grown to reach the islands.<br>by Mark Jeronimus | <a href='http://gollygang.github.io/ruletablerepository/downloads/t22r141010120111.png'><img src='http://gollygang.github.io/ruletablerepository/downloads/t22r141010120111_small.png' /></a> |
| <code>{{{0,2,1}, {1,1,0}}, {{1,1,0}, {1,1,1}}}</code> | Quadruple highway at 1,799,000 +1,000<br>Likes quadruple highways<br>by Ed Pegg | <a href='http://gollygang.github.io/ruletablerepository/downloads/t22r021110110111.png'><img src='http://gollygang.github.io/ruletablerepository/downloads/t22r021110110111_small.png' /></a>  |
| <code>{{{1,2,1}, {0,8,1}}, {{1,2,1}, {1,1,0}}}</code><br><code>{{{1,2,0}, {1,1,1}}, {{1,2,0}, {0,8,0}}}</code> | Trapped in a complex shape at 1,132,000 +1000<br>An exhaustive search indicates this is the most<br>complex trap possible for all 2s2c turmites<br>starting in an empty world, and up to 10 billion<br>gens. by Mark Jeronimus | <img src='http://gollygang.github.io/ruletablerepository/downloads/t22r121081121110.png' /> |

<h3>Resolved 2-state 3-color relative movement turmites</h3>

|  code | outcome | image |
|:------|:--------|:-----:|
| <code>{{{1,1,1}, {0,8,1}, {1,1,0}}, {{2,8,0}, {1,1,0}, {1,1,1}}}</code> | Diagonal highway at 1.9*10^61 steps<br>(19 333 473 344 990 976 752<br>614 231 423 479 612 677 954<br>364 906 857 285 205 055 952)<br>by Georgi Gochev | <img src='http://www.mathpuzzle.com/{{{1,1,1},{0,8,1},{1,1,0}},{{2,8,0},{1,1,0},{1,1,1}}}.jpg' /> |

<h3>Langton's Ant Series</h3>
Does anyone understand why these work? Can someone calculate numbers for more in the series?<br>
<br>
<table><thead><th> <code>{{{1,2,0}, {0,8,0}}}</code> </th><th> Langton's Ant: 9,977 steps before making a highway.</th><th> </th><th> <b>Best known for 1s2c</b> </th></thead><tbody>
<tr><td> <code>{{{1,2,0}, {2,4,0}, {0,8,0}}}</code> </td><td> Highway at 2,670,085<br>by Ed Pegg Jr </td><td> <a href='http://gollygang.github.io/ruletablerepository/downloads/t13r120240080.png'><img src='http://gollygang.github.io/ruletablerepository/downloads/t13r120240080_small.png' /></a>  </td><td> Beaten by 2 other 1s3c turmites </td></tr>
<tr><td> <code>{{{1,2,0}, {2,4,0}, {3,4,0}, {0,8,0}}}</code> </td><td> Highway at 1,589,104,000 +1,000<br>by Ed Pegg Jr </td><td> <a href='http://gollygang.github.io/ruletablerepository/downloads/t14r120240340080.png'><img src='http://gollygang.github.io/ruletablerepository/downloads/t14r120240340080_small.png' /></a> </td><td> Beaten by 4 other 1s4c turmites </td></tr>
<tr><td> <code>{{{1,2,0}, {2,4,0}, {3,4,0}, {4,4,0}, {0,8,0}}}</code> </td><td> Highway at 217,782,000,000 +10,000,000<br>by Ed Pegg Jr </td><td>  </td><td> <b>Best known for 1s5c</b> </td></tr>
<tr><td> <code>{{{1,2,0}, {2,4,0}, {3,4,0}, {4,4,0}, {5,4,0}, {0,8,0}}}</code> </td><td> Highway at 10,660,000,000,000 +7,688,209,095<br>by CatsAreFluffy </td><td>  </td><td> <b>Best known for 1s6c</b> </td></tr>
<tr><td> <code>{{{1,2,0}, {2,4,0}, {3,4,0}, {4,4,0}, {5,4,0}, {6,4,0}, {0,8,0}}}</code> </td><td> Highway at 263,760,000,000,000 +7,447,861,499<br>by CatsAreFluffy </td><td>  </td><td> <b>Best known for 1s6c</b> </td></tr></tbody></table>

<h2>Unresolved Turmites</h2>

<h3>Unresolved 1-state 3-color relative movement turmites</h3>

There are currently <b>9</b> unresolved 1-state 3-color turmites. The image below shows the state of the first eight rules after 20 million steps.<br>
<br>
<img src='http://www.mathpuzzle.com/t13unresolved.gif' />

<table><thead><th> <code>{{{1,2,0}, {2,1,0}, {0,8,0}}}</code> </th><th> Still chaotic at 10 billion steps. </th></thead><tbody>
<tr><td> <code>{{{1,2,0}, {2,1,0}, {1,8,0}}}</code> </td><td> Still chaotic at 749,869,528,065<br>See also: <code>{{{1,2,0}, {2,1,0}, {3,8,0}, {2,1,0}}}</code> </td></tr>
<tr><td> <code>{{{1,2,0}, {2,2,0}, {1,8,0}}}</code> </td><td> Still chaotic at 10 billion steps. <br>See also: <code>{{{1,2,0}, {2,2,0}, {3,8,0}, {2,2,0}}}</code> </td></tr>
<tr><td> <code>{{{1,2,0}, {2,8,0}, {0,2,0}}}</code> </td><td> Still chaotic at 10 billion steps. </td></tr>
<tr><td> <code>{{{1,2,0}, {2,8,0}, {0,8,0}}}</code> </td><td> Still chaotic at 10 billion steps. </td></tr>
<tr><td> <code>{{{1,2,0}, {2,8,0}, {1,1,0}}}</code> </td><td> Still chaotic at 10 billion steps.<br>See also: <code>{{{1,2,0}, {2,8,0}, {3,1,0}, {2,8,0}}}</code> </td></tr>
<tr><td> <code>{{{1,4,0}, {2,1,0}, {0,2,0}}}</code> </td><td> Still chaotic at 10 billion steps. </td></tr>
<tr><td> <code>{{{1,4,0}, {2,2,0}, {0,1,0}}}</code> </td><td> Still chaotic at 10 billion steps. </td></tr>
<tr><td> <code>{{{1,4,0}, {2,2,0}, {1,1,0}}}</code> </td><td> Binary counting highways at 2,717,308,080 +10 and at ~10 trillion steps but expected to be unpredictable again after that -- Tim Hutton<br>See also: <code>{{{1,4,0}, {2,2,0}, {3,1,0}, {2,2,0}}}</code><br><img src='http://gollygang.github.io/ruletablerepository/downloads/t13r140220110_progress10trln.png' /> </td></tr></tbody></table>

<h3>Unresolved 1-state 4-color relative movement turmites</h3>

There are currently <b>94</b> unresolved 1s4c turmites. Behavior is still chaotic after the given number of steps run. If you run any of these for longer, and they don't resolve, put in your number of steps.<br>
<br>
The population numbers are not the same as the area (number of unique visited cells), and as such will be on average 25% too low if a rule creates cells of state 0 within it's hull.<br>
<br>
All have been run to at least 100,000,000,000 generations or until resolved. x,y coordinates below are with respect to a turmite which starts facing 1,0.
<table><thead><th> code </th><th> steps run </th><th> notes </th></thead><tbody>
<tr><td> <code>{{{1,2,0}, {2,1,0}, {3,1,0}, {0,8,0}}}</code> </td><td> Still chaotic at 100,000,000,000 </td><td> <a href='http://gollygang.github.io/ruletablerepository/downloads/t14r120210310080.png'><img src='http://gollygang.github.io/ruletablerepository/downloads/t14r120210310080_small.png' /></a> </td></tr>
<tr><td> <code>{{{1,2,0}, {2,1,0}, {3,1,0}, {1,8,0}}}</code> </td><td> Still chaotic at 100,000,000,000 </td><td> <a href='http://gollygang.github.io/ruletablerepository/downloads/t14r120210310180.png'><img src='http://gollygang.github.io/ruletablerepository/downloads/t14r120210310180_small.png' /></a> </td></tr>
<tr><td> <code>{{{1,2,0}, {2,1,0}, {3,1,0}, {2,8,0}}}</code> </td><td> 100,000,000,000  </td><td>  </td></tr>
<tr><td> <code>{{{1,2,0}, {2,1,0}, {3,2,0}, {0,4,0}}}</code> </td><td> 100,000,000,000  </td><td>   </td></tr>
<tr><td> <code>{{{1,2,0}, {2,1,0}, {3,2,0}, {0,8,0}}}</code> </td><td> 100,000,000,000  </td><td>  </td></tr>
<tr><td> <code>{{{1,2,0}, {2,1,0}, {3,2,0}, {1,4,0}}}</code> </td><td> 100,000,000,000  </td><td>   </td></tr>
<tr><td> <code>{{{1,2,0}, {2,1,0}, {3,2,0}, {1,8,0}}}</code> </td><td> 100,000,000,000  </td><td>  </td></tr>
<tr><td> <code>{{{1,2,0}, {2,1,0}, {3,4,0}, {0,1,0}}}</code> </td><td> 100,000,000,000  </td><td>  </td></tr>
<tr><td> <code>{{{1,2,0}, {2,1,0}, {3,4,0}, {0,2,0}}}</code> </td><td> 100,000,000,000  </td><td>  </td></tr>
<tr><td> <code>{{{1,2,0}, {2,1,0}, {3,4,0}, {0,4,0}}}</code> </td><td> 100,000,000,000  </td><td>  </td></tr>
<tr><td> <code>{{{1,2,0}, {2,1,0}, {3,4,0}, {0,8,0}}}</code> </td><td> 100,000,000,000  </td><td>  </td></tr>
<tr><td> <code>{{{1,2,0}, {2,1,0}, {3,4,0}, {1,1,0}}}</code> </td><td> 4,000,000,000,000  </td><td> "Submarine Turmite"<br><a href='http://gollygang.github.io/ruletablerepository/downloads/t14r120210340110.png'><img src='http://www.mathpuzzle.com/countsub.gif' /></a><br> -- Population 2106 -- very slow growth, internal slow Turing machine</td></tr>
<tr><td> <code>{{{1,2,0}, {2,1,0}, {3,4,0}, {1,8,0}}}</code> </td><td> 100,000,000,000  </td><td>   </td></tr>
<tr><td> <code>{{{1,2,0}, {2,1,0}, {3,8,0}, {0,1,0}}}</code> </td><td> 100,000,000,000  </td><td>  </td></tr>
<tr><td> <code>{{{1,2,0}, {2,1,0}, {3,8,0}, {0,2,0}}}</code> </td><td> Still chaotic at 509,528,543,745<br>Area = ~209,799,168 </td><td> <a href='http://gollygang.github.io/ruletablerepository/downloads/t14r120210380020.png'><img src='http://gollygang.github.io/ruletablerepository/downloads/t14r120210380020_small.png' /></a> </td></tr>
<tr><td> <code>{{{1,2,0}, {2,1,0}, {3,8,0}, {0,4,0}}}</code> </td><td> 100,000,000,000  </td><td>  </td></tr>
<tr><td> <code>{{{1,2,0}, {2,1,0}, {3,8,0}, {0,8,0}}}</code> </td><td> 100,000,000,000  </td><td>   </td></tr>
<tr><td> <code>{{{1,2,0}, {2,1,0}, {3,8,0}, {1,1,0}}}</code> </td><td> 100,000,000,000  </td><td>  </td></tr>
<tr><td> <code>{{{1,2,0}, {2,1,0}, {3,8,0}, {1,2,0}}}</code> </td><td> 100,000,000,000  </td><td>  </td></tr>
<tr><td> <code>{{{1,2,0}, {2,1,0}, {3,8,0}, {1,4,0}}}</code> </td><td> 100,000,000,000  </td><td>  </td></tr>
<tr><td> <code>{{{1,2,0}, {2,1,0}, {3,8,0}, {1,8,0}}}</code> </td><td> 1,180,000,000,000  </td><td> Lots of ternary counting.  </td></tr>
<tr><td> <code>{{{1,2,0}, {2,1,0}, {3,8,0}, {2,2,0}}}</code> </td><td> 100,000,000,000  </td><td>  </td></tr>
<tr><td> <code>{{{1,2,0}, {2,1,0}, {3,8,0}, {3,1,0}}}</code> </td><td> 100,000,000,000  </td><td>At ~24,188,000,000, starts building 2 diametrically opposed wedges.</td></tr>
<tr><td> <code>{{{1,2,0}, {2,2,0}, {3,1,0}, {0,8,0}}}</code> </td><td> 100,000,000,000  </td><td>  </td></tr>
<tr><td> <code>{{{1,2,0}, {2,2,0}, {3,1,0}, {1,4,0}}}</code> </td><td> 100,000,000,000  </td><td>  </td></tr>
<tr><td> <code>{{{1,2,0}, {2,2,0}, {3,1,0}, {1,8,0}}}</code> </td><td> 100,000,000,000  </td><td>  </td></tr>
<tr><td> <code>{{{1,2,0}, {2,2,0}, {3,1,0}, {2,4,0}}}</code> </td><td> 100,000,000,000  </td><td>After ~90,600,000,000, builds 2 diametrically opposed highways. One is 5 wide and has rows of periods 1, 3, 5; 2/3 of the y=+1 row is always irregular. The other is 11 wide and has rows of periods 1, 2, 4, 6; half of the y=+1 row is always irregular.</td></tr>
<tr><td> <code>{{{1,2,0}, {2,2,0}, {3,1,0}, {2,8,0}}}</code> </td><td> 100,000,000,000  </td><td> <a href='http://gollygang.github.io/ruletablerepository/downloads/t14r120220310280.png'><img src='http://gollygang.github.io/ruletablerepository/downloads/t14r120220310280_small.png' /></a> </td></tr>
<tr><td> <code>{{{1,2,0}, {2,2,0}, {3,2,0}, {1,8,0}}}</code> </td><td> 100,000,000,000  </td><td>Highway, preperiod 23954482122; period 964; saltus 6,6.</td></tr>
<tr><td> <code>{{{1,2,0}, {2,2,0}, {3,2,0}, {2,8,0}}}</code> </td><td> 100,000,000,000  </td><td>  </td></tr>
<tr><td> <code>{{{1,2,0}, {2,2,0}, {3,4,0}, {0,1,0}}}</code> </td><td> 100,000,000,000  </td><td>  </td></tr>
<tr><td> <code>{{{1,2,0}, {2,2,0}, {3,4,0}, {1,1,0}}}</code> </td><td> 100,000,000,000  </td><td>  </td></tr>
<tr><td> <code>{{{1,2,0}, {2,2,0}, {3,8,0}, {0,8,0}}}</code> </td><td> 100,000,000,000<br>symmetric, well-known rule  </td><td> <a href='http://gollygang.github.io/ruletablerepository/downloads/t14r120220380080.png'><img src='http://gollygang.github.io/ruletablerepository/downloads/t14r120220380080_small.png' /></a> </td></tr>
<tr><td> <code>{{{1,2,0}, {2,2,0}, {3,8,0}, {1,1,0}}}</code> </td><td> 100,000,000,000  </td><td>  </td></tr>
<tr><td> <code>{{{1,2,0}, {2,2,0}, {3,8,0}, {1,8,0}}}</code> </td><td> 100,000,000,000  </td><td>  </td></tr>
<tr><td> <code>{{{1,2,0}, {2,2,0}, {3,8,0}, {2,1,0}}}</code> </td><td> 100,000,000,000  </td><td>  </td></tr>
<tr><td> <code>{{{1,2,0}, {2,2,0}, {3,8,0}, {3,1,0}}}</code> </td><td> 100,000,000,000  </td><td>  </td></tr>
<tr><td> <code>{{{1,2,0}, {2,4,0}, {3,1,0}, {0,8,0}}}</code> </td><td> 100,000,000,000  </td><td>  </td></tr>
<tr><td> <code>{{{1,2,0}, {2,4,0}, {3,1,0}, {1,8,0}}}</code> </td><td> 100,000,000,000  </td><td>  </td></tr>
<tr><td> <code>{{{1,2,0}, {2,4,0}, {3,1,0}, {2,8,0}}}</code> </td><td> 100,000,000,000  </td><td>  </td></tr>
<tr><td> <code>{{{1,2,0}, {2,4,0}, {3,2,0}, {0,8,0}}}</code> </td><td> 100,000,000,000  </td><td>  </td></tr>
<tr><td> <code>{{{1,2,0}, {2,4,0}, {3,2,0}, {2,1,0}}}</code> </td><td> 100,000,000,000  </td><td>   </td></tr>
<tr><td> <code>{{{1,2,0}, {2,4,0}, {3,4,0}, {0,2,0}}}</code> </td><td> 100,000,000,000  </td><td>   </td></tr>
<tr><td> <code>{{{1,2,0}, {2,4,0}, {3,8,0}, {0,1,0}}}</code> </td><td> 100,000,000,000  </td><td>  </td></tr>
<tr><td> <code>{{{1,2,0}, {2,4,0}, {3,8,0}, {1,1,0}}}</code> </td><td> 100,000,000,000  </td><td>  </td></tr>
<tr><td> <code>{{{1,2,0}, {2,4,0}, {3,8,0}, {2,1,0}}}</code> </td><td> 100,000,000,000  </td><td>  </td></tr>
<tr><td> <code>{{{1,2,0}, {2,8,0}, {3,1,0}, {0,1,0}}}</code> </td><td> 100,000,000,000  </td><td>  </td></tr>
<tr><td> <code>{{{1,2,0}, {2,8,0}, {3,1,0}, {0,2,0}}}</code> </td><td> 100,000,000,000  </td><td>  </td></tr>
<tr><td> <code>{{{1,2,0}, {2,8,0}, {3,1,0}, {0,4,0}}}</code> </td><td> Still chaotic at 100,000,000,000<br>Area = ~16,608,000 </td><td> <a href='http://gollygang.github.io/ruletablerepository/downloads/t14r120280310040.png'><img src='http://gollygang.github.io/ruletablerepository/downloads/t14r120280310040_small.png' /></a> </td></tr>
<tr><td> <code>{{{1,2,0}, {2,8,0}, {3,1,0}, {0,8,0}}}</code> </td><td> 100,000,000,000  </td><td>  </td></tr>
<tr><td> <code>{{{1,2,0}, {2,8,0}, {3,1,0}, {1,1,0}}}</code> </td><td> 100,000,000,000  </td><td>  </td></tr>
<tr><td> <code>{{{1,2,0}, {2,8,0}, {3,1,0}, {1,8,0}}}</code> </td><td> 100,000,000,000  </td><td>  </td></tr>
<tr><td> <code>{{{1,2,0}, {2,8,0}, {3,2,0}, {0,1,0}}}</code> </td><td> 100,000,000,000  </td><td>  </td></tr>
<tr><td> <code>{{{1,2,0}, {2,8,0}, {3,2,0}, {0,2,0}}}</code> </td><td> 100,000,000,000  </td><td>  </td></tr>
<tr><td> <code>{{{1,2,0}, {2,8,0}, {3,2,0}, {0,4,0}}}</code> </td><td> 100,000,000,000  </td><td>  </td></tr>
<tr><td> <code>{{{1,2,0}, {2,8,0}, {3,2,0}, {1,2,0}}}</code> </td><td> 100,000,000,000  </td><td>  </td></tr>
<tr><td> <code>{{{1,2,0}, {2,8,0}, {3,2,0}, {1,8,0}}}</code> </td><td> 100,000,000,000  </td><td>  </td></tr>
<tr><td> <code>{{{1,2,0}, {2,8,0}, {3,2,0}, {2,1,0}}}</code> </td><td> 100,000,000,000  </td><td>  </td></tr>
<tr><td> <code>{{{1,2,0}, {2,8,0}, {3,2,0}, {3,1,0}}}</code> </td><td> 100,000,000,000  </td><td>  </td></tr>
<tr><td> <code>{{{1,2,0}, {2,8,0}, {3,4,0}, {0,2,0}}}</code> </td><td> 100,000,000,000  </td><td>  </td></tr>
<tr><td> <code>{{{1,2,0}, {2,8,0}, {3,4,0}, {1,1,0}}}</code> </td><td> 100,000,000,000  </td><td>   </td></tr>
<tr><td> <code>{{{1,2,0}, {2,8,0}, {3,8,0}, {0,1,0}}}</code> </td><td> 100,000,000,000  </td><td>  </td></tr>
<tr><td> <code>{{{1,2,0}, {2,8,0}, {3,8,0}, {0,2,0}}}</code> </td><td> Still chaotic at 100,000,000,000  </td><td> <a href='http://gollygang.github.io/ruletablerepository/downloads/t14r120280380020.png'><img src='http://gollygang.github.io/ruletablerepository/downloads/t14r120280380020_small.png' /></a> </td></tr>
<tr><td> <code>{{{1,2,0}, {2,8,0}, {3,8,0}, {0,4,0}}}</code> </td><td> 100,000,000,000  </td><td>  </td></tr>
<tr><td> <code>{{{1,2,0}, {2,8,0}, {3,8,0}, {0,8,0}}}</code> </td><td> 100,000,000,000  </td><td>  </td></tr>
<tr><td> <code>{{{1,2,0}, {2,8,0}, {3,8,0}, {1,1,0}}}</code> </td><td> 100,000,000,000  </td><td>  </td></tr>
<tr><td> <code>{{{1,2,0}, {2,8,0}, {3,8,0}, {1,2,0}}}</code> </td><td> 100,000,000,000  </td><td>  </td></tr>
<tr><td> <code>{{{1,2,0}, {2,8,0}, {3,8,0}, {2,1,0}}}</code> </td><td> 100,000,000,000  </td><td>  </td></tr>
<tr><td> <code>{{{1,2,0}, {2,8,0}, {3,8,0}, {2,2,0}}}</code> </td><td> 100,000,000,000  </td><td>  </td></tr>
<tr><td> <code>{{{1,4,0}, {2,1,0}, {3,1,0}, {0,2,0}}}</code> </td><td> 100,000,000,000  </td><td>  </td></tr>
<tr><td> <code>{{{1,4,0}, {2,1,0}, {3,1,0}, {1,2,0}}}</code> </td><td> 100,000,000,000  </td><td>   </td></tr>
<tr><td> <code>{{{1,4,0}, {2,1,0}, {3,1,0}, {2,2,0}}}</code> </td><td> 1,816,220,995,841  </td><td> <a href='http://gollygang.github.io/ruletablerepository/downloads/t14r140210310220.png'><img src='http://gollygang.github.io/ruletablerepository/downloads/t14r140210310220_small.png' /></a><br>Binary counting, makes width-4 extrusions out of the main hull;<br>see bottom at gens 41633 to 42084. -- Dean Hickerson<br>First big counter: ? - 803.43 billion.<br>Second big counter: 1.3~1.4 trillion - 1.600 trillion.<br>Third big counter: ~1.75 trillion - ~1.763 trillion.<br>Fourth big counter: ~1.78 trillion - (expected) 7*10<sup>33</sup>.<br>Short counters are easily spotted in the <a href='http://gollygang.github.io/ruletablerepository/downloads/t14r140210310220_counterspots.jpg'>cell visit count map</a> </td></tr>
<tr><td> <code>{{{1,4,0}, {2,1,0}, {3,2,0}, {0,1,0}}}</code> </td><td> 100,000,000,000  </td><td>  </td></tr>
<tr><td> <code>{{{1,4,0}, {2,1,0}, {3,2,0}, {0,2,0}}}</code> </td><td> 100,000,000,000  </td><td>  </td></tr>
<tr><td> <code>{{{1,4,0}, {2,1,0}, {3,2,0}, {0,4,0}}}</code> </td><td> 100,000,000,000  </td><td>Highway, preperiod 96557145085; period 174; saltus -2,0.</td></tr>
<tr><td> <code>{{{1,4,0}, {2,1,0}, {3,2,0}, {1,1,0}}}</code> </td><td> 100,000,000,000  </td><td>  </td></tr>
<tr><td> <code>{{{1,4,0}, {2,1,0}, {3,2,0}, {1,2,0}}}</code> </td><td> 14,310,000,000,000 </td><td> <a href='http://gollygang.github.io/ruletablerepository/downloads/t14r140210320120.png'><img src='http://gollygang.github.io/ruletablerepository/downloads/t14r140210320120_small.png' /></a> (click for counting details)<br>This rule loves <i>ternary</i> counters inside it's hull.<br>First counter: from ~2,871,000 to ~1,868,000,000.<br>Second counter: from 1,870,924,000 to (projected) 14.6 trillion. </td></tr>
<tr><td> <code>{{{1,4,0}, {2,1,0}, {3,2,0}, {1,4,0}}}</code> </td><td> 100,000,000,000  </td><td>  </td></tr>
<tr><td> <code>{{{1,4,0}, {2,2,0}, {3,1,0}, {0,1,0}}}</code> </td><td> 100,000,000,000  </td><td>  </td></tr>
<tr><td> <code>{{{1,4,0}, {2,2,0}, {3,1,0}, {0,2,0}}}</code> </td><td> 100,000,000,000  </td><td>  </td></tr>
<tr><td> <code>{{{1,4,0}, {2,2,0}, {3,1,0}, {1,1,0}}}</code> </td><td> 100,000,000,000  </td><td>  </td></tr>
<tr><td> <code>{{{1,4,0}, {2,2,0}, {3,1,0}, {1,2,0}}}</code> </td><td> 100,000,000,000  </td><td>  </td></tr>
<tr><td> <code>{{{1,4,0}, {2,2,0}, {3,1,0}, {1,4,0}}}</code> </td><td> 100,000,000,000  </td><td>  </td></tr>
<tr><td> <code>{{{1,4,0}, {2,2,0}, {3,2,0}, {0,1,0}}}</code> </td><td> 100,000,000,000  </td><td>  </td></tr>
<tr><td> <code>{{{1,4,0}, {2,2,0}, {3,2,0}, {0,8,0}}}</code> </td><td> 100,000,000,000  </td><td>  </td></tr>
<tr><td> <code>{{{1,4,0}, {2,2,0}, {3,2,0}, {1,8,0}}}</code> </td><td> 100,000,000,000  </td><td>  </td></tr>
<tr><td> <code>{{{1,4,0}, {2,2,0}, {3,4,0}, {1,1,0}}}</code> </td><td> 100,000,000,000  </td><td>  </td></tr>
<tr><td> <code>{{{1,4,0}, {2,2,0}, {3,8,0}, {1,2,0}}}</code> </td><td> 100,000,000,000  </td><td>  </td></tr>
<tr><td> <code>{{{1,4,0}, {2,2,0}, {3,8,0}, {1,8,0}}}</code> </td><td> 100,000,000,000  </td><td>  </td></tr>
<tr><td> <code>{{{1,4,0}, {2,2,0}, {3,8,0}, {2,1,0}}}</code> </td><td> 100,000,000,000  </td><td>  </td></tr>
<tr><td> <code>{{{1,4,0}, {2,4,0}, {3,2,0}, {0,1,0}}}</code> </td><td> 100,000,000,000  </td><td>  </td></tr>
<tr><td> <code>{{{1,4,0}, {2,4,0}, {3,2,0}, {1,1,0}}}</code> </td><td> 100,000,000,000  </td><td>  </td></tr>
<tr><td> <code>{{{1,4,0}, {2,4,0}, {3,2,0}, {2,1,0}}}</code> </td><td> 100,000,000,000  </td><td>   </td></tr></tbody></table>

<h3>Unresolved 1-state 5-color relative movement turmites</h3>

There are <b>612</b> turmites listed at <a href='UnresolvedTurmites1States5Colors'>UnresolvedTurmites1States5Colors</a>.<br>
<br>
I've run the first six of the list for 20 trillion steps. Here's step 20 trillion, and 20T+1. At around 21.5 trillion, I had a power failure.
<br>
CatsAreFluffy ran those six for around 852 trillion steps.
<br>
<img src='http://www.mathpuzzle.com/t15s20T.gif' />
<img src='http://www.mathpuzzle.com/t15s20T+1.gif' />

<table><thead><th> <code>{{{1,2,0}, {2,2,0}, {3,4,0}, {4,4,0}, {4,1,0}}}</code> </th><th> still working after 1 trillion </th><th> </th></thead><tbody></tbody></table>

<h3>Unresolved 2-state 2-color relative movement turmites</h3>

The list of <b>570</b> 2s2c turmites is at <a href='UnresolvedTurmites2States2Colors'>UnresolvedTurmites2States2Colors</a>. All have been run to 1.6 billion steps. Listed below are interesting runs for over 500 billion, all others should go to the subpage.<br>
<br>
<table><thead><th> <code>{{{1,2,0}, {1,8,1}}, {{1,8,1}, {0,8,0}}}</code> </th><th> Still chaotic at 1,021,280,049,658<br>Area = ~209,174,272 </th><th> <a href='http://gollygang.github.io/ruletablerepository/downloads/t22r120181181080.png'><img src='http://gollygang.github.io/ruletablerepository/downloads/t22r120181181080_small.png' /></a> </th></thead><tbody>
<tr><td> <code>{{{1,2,1}, {0,4,0}}, {{1,8,1}, {1,8,0}}}</code> </td><td> Still chaotic at 567,287,499,009<br>Area = ~216,398,592</td><td> <a href='http://gollygang.github.io/ruletablerepository/downloads/t22r121040181180.png'><img src='http://gollygang.github.io/ruletablerepository/downloads/t22r121040181180_small.png' /></a> </td></tr>
<tr><td> <code>{{{1,2,1}, {0,2,0}}, {{1,4,1}, {0,1,0}}}</code> </td><td> Still chaotic at 305,795,580,179<br>Area = ~180,359,552 </td><td> <a href='http://gollygang.github.io/ruletablerepository/downloads/t22r121020141010.png'><img src='http://gollygang.github.io/ruletablerepository/downloads/t22r121020141010_small.png' /></a> </td></tr>
<tr><td> <code>{{{1,1,1}, {0,2,0}}, {{1,2,0}, {0,1,1}}}</code> </td><td> Still chaotic at 113,486,027,265<br>Area = ~175,178,368 </td><td> <a href='http://gollygang.github.io/ruletablerepository/downloads/t22r111020120011.png'><img src='http://gollygang.github.io/ruletablerepository/downloads/t22r111020120011_small.png' /></a></td></tr>
<tr><td> <code>{{{1,2,1}, {1,8,1}}, {{1,1,0}, {0,4,0}}}</code> </td><td> Still chaotic at 21,536,408,833<br>Makes highways <i>within</i> it's hull, then corrupts them.<br>by Mark Jeronimus </td><td> <a href='http://gollygang.github.io/ruletablerepository/downloads/t22r121181110040.png'><img src='http://gollygang.github.io/ruletablerepository/downloads/t22r121181110040_small.png' /></a>  </td></tr>
<tr><td> <code>{{{0,4,1}, {0,4,1}}, {{1,2,1}, {0,2,0}}}</code><br>Rotated version:<br><code>{{{1,2,0}, {0,2,1}}, {{0,4,0}, {0,4,0}}}</code> </td><td> Still chaotic at 41,759,302,342 (when its range was x=-15128~21201 y=-15935~13083, if started facing 1,0).<br>Maze-like and fractal-like structures.<br>The maze corridors are actually highways allowing<br>the turmite to travel vast distances surprisingly fast for a turmite with no "straight forward/no turn" rule.<br>by Mark Jeronimus. Also ran to 9 billion by Ed Pegg. </td><td> <a href='http://gollygang.github.io/ruletablerepository/downloads/t22r041041121020a.png'><img src='http://gollygang.github.io/ruletablerepository/downloads/t22r041041121020a_small.png' /></a> <a href='http://gollygang.github.io/ruletablerepository/downloads/t22r041041121020.png'><img src='http://gollygang.github.io/ruletablerepository/downloads/t22r041041121020_small.png' /></a> <a href='http://gollygang.github.io/ruletablerepository/downloads/t22r041041121020v.png'><img src='http://gollygang.github.io/ruletablerepository/downloads/t22r041041121020v_small.png' /></a> <a href='http://gollygang.github.io/ruletablerepository/downloads/t22r041041121020b.png'><img src='http://gollygang.github.io/ruletablerepository/downloads/t22r041041121020b_small.png' /></a> </td></tr>
<tr><td> <code>{{{0,2,1}, {0,2,1}}, {{1,2,0}, {1,8,1}}}</code> </td><td> Still chaotic at 100,000,000,000, at which time its area is 37422 and its range is x=-119~110 y=-112~109.<br>Slowest growing rule by a long shot.<br>Growth ratio, approx: 2700*ln(x/168000)<br>by Mark Jeronimus </td><td> <a href='http://gollygang.github.io/ruletablerepository/downloads/t22r021021120181.png'><img src='http://gollygang.github.io/ruletablerepository/downloads/t22r021021120181_small.png' /></a> </td></tr>
<tr><td> <code>{{{0,1,1}, {0,4,0}}, {{1,2,0}, {1,4,1}}}</code><br><code>{{{0,1,1}, {0,4,0}}, {{1,8,0}, {1,4,1}}}</code><br><code>{{{0,2,1}, {1,4,0}}, {{1,4,1}, {0,1,0}}}</code><br><code>{{{0,8,1}, {1,4,0}}, {{1,4,1}, {0,1,0}}}</code><br><code>{{{1,2,1}, {1,4,0}}, {{0,1,0}, {0,4,1}}}</code><br><code>{{{1,4,0}, {0,1,1}}, {{0,2,0}, {1,4,1}}}</code><br><code>{{{1,4,0}, {0,1,1}}, {{0,8,0}, {1,4,1}}}</code><br><code>{{{1,8,1}, {1,4,0}}, {{0,1,0}, {0,4,1}}}</code><br>'Oddly' rotated versions:<br><code>{{{0,1,1}, {1,4,0}}, {{1,4,1}, {0,2,0}}}</code><br><code>{{{0,1,1}, {1,4,0}}, {{1,4,1}, {0,8,0}}}</code><br><code>{{{0,2,1}, {0,4,0}}, {{1,1,0}, {1,4,1}}}</code><br><code>{{{0,8,1}, {0,4,0}}, {{1,1,0}, {1,4,1}}}</code><br><code>{{{1,1,1}, {1,4,0}}, {{0,2,0}, {0,4,1}}}</code><br><code>{{{1,1,1}, {1,4,0}}, {{0,8,0}, {0,4,1}}}</code><br><code>{{{1,4,0}, {0,2,1}}, {{0,1,0}, {1,4,1}}}</code><br><code>{{{1,4,0}, {0,8,1}}, {{0,1,0}, {1,4,1}}}</code> </td><td> Infinitely growing spiral with constantly<br>changing random interior.<br>by Mark Jeronimus<br>Ed Pegg says -- I don't think this<br>one counts as resolved, unless there is a proof.</td><td> <img src='http://gollygang.github.io/ruletablerepository/downloads/t22r011140141080.png' />  </td></tr>