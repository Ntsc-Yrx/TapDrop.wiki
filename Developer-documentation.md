# 中文
https://ntsc.blog.luogu.org/tapdrop-gao-ji-kai-fa-zhi-na
# ENGLISH


![](https://i.imgtg.com/2022/10/07/pvCcK.png)

**TAP! DROP(Tap! Drop)** is the third installment in the DROP series of music games, also known as TDP (tdp).

TDP is released on the following platforms:
- [DEV)] (http://aerfaying.com/).
- [PRI]()
- [Shadow Pigeon (officially)] (https://codingclip.com/project/663).
- [Jeopardy (Latest)] (https://www.ccw.site/detail/63b13315a3e44c0baf0488d2?inviteCode=yZew8OoMqoWhNYoh).

# First, **_Track_Spectrum** list development
![](https://i.imgtg.com/2022/10/06/peQEb.png)  

Format: 'identifier' + 'other'

Uniform format: identifier + branch identifier + id + parameter

**Identifier**

| Identifier | Interpret |
| :----------: | :----------: |
| t | The transformation of the track |
| a | Track adding/removing |
| n | The appearance of various notes |
| c | Variations of decorative notes (-) |
|l (lowercase L) | the increase/decrease / variation of the decorative shaft |
|s |note tempo |
|p  | Decision line change (-) |
|v | data variable (x) |
|w | display text (-) |
|b | Background effect (-) |

Note that there are decorative notes/tracks, no decorative decision lines!

Detailed explanation (combined with examples
## n

> Tdp has been implemented, Te has been implemented

---
`n/tap/1/2`  
Summon a TAP, which runs in mode of 1 and runs along the track with ID 2

`n/hold/1/1/20`  
Summon a hold, run in mode 1, run along a track with ID 2, and a length of 20

**Note Type**

| Identifier | Interpret |
| :----------: | :----------: |
| tap/sudden | Normal note |
| hold/keep | Press and hold |
| flick/break | Red key |
|drag/touch | Yellow key |

## n (new standard to be implemented in the future)

---

`n/0/tap/1/2`  
Summon a TAP note that runs in 1 mode and runs along the track with ID 2

`n/0/hold/1/2/20`  
Summon a hold note, run in a mode of 1, run along a track with id 2, and a length of 20

`n/1/tap/1/2/60`  
Special summons a TAP note, runs in mode 1, runs along a track with id 2, and is summoned 60 units from the start of the run

`n/1/hold/1/2/60/200`  
Special summons a hold note, runs in mode 1, runs along a track with id 2, and the head summons at a position 60 units from the start of the run, with a length (duration) of 200ms

`n/2/flick/1`  
Special summons a decorative flick note with an id of 1 (does not conflict with other IDs).


| Run as | Interpret |
| :----------: | :----------: |
|1| Linear
|2 |
|3| Gradually faster 
|4| Gradually slowing down
|5 |
|6| 


## c

---

> Tdp has been implemented, Te has not


> warning! The clock part has not yet been implemented, it has been confirmed that it will be updated in the future,

'c/del/1'  
Remove the decorative note with ID 1

`c/clock/1/8`  
Make the decorative note with ID 1 centered on the left endpoint facing the 8 o'clock direction

`c/change/1/3`
The decorative note with ID 1 is converted into a solid note, and the corresponding key is track ID3 (the ID is still valid and is managed by the C command, not the track).

'c/mot/2/para/x/y/a/-5/ '  

The decorative note with command id 2 moves linearly along the 'y=ax²' parabolic orbit with x,y as the vertices, starting from the parabolic vertices and performing x-5 transformations (i.e., leftward motion) each time

**Other usages**Same as 'l'

## a

---

> Tdp has been implemented, Te has been implemented

`a/+/1`--new:`a/+/1/d`   
Add a track with id 1,--new: bound to key D (both case and case are treated as the same key).

`a/-/1`  
Delete the track with ID 1

Note! The track ID is bound to the keys and the relationship is as follows

1~8 corresponds to DFJKSLGH (which keybindings can be specified in the future)  

Future features:

`a/link/2/1/60`  
The track with ID 2 will be strongly bound to the decision line with ID 1, and the distance from the midpoint to the decision line of the track and the decision line will be 60 units

> distinguish between strong binding and convict binding.
Strong binding and position binding bind the coordinates of the track with the coordinates of the decision line. Decision binding, that is, the note on this track is allowed to be eliminated when it is in contact with the decision line. 

`a/delink/2/1`  
Unbinding, ibid.

## t

---

> Tdp has been implemented, Te has been implemented

`t/1`  
The variable orbit is mode1

See below for detailed modes

| mode | Interpret |
| :----------: | :----------: |
|1| vertical
|2 | freely
|3| across
|4| Upper and lower fusion
|5 |
|6| Strike the judgment line
|7 | Horizontal freedom
|8| Reverse Lateral Free
|9 | Reverse horizontal

`t/0/1/moveto/x/y/90`  
Customize the transform track so that the orbit with ID 1 moves nonlinearly to x,y and nonlinearly rotates to 90

`t/0/1/move/x/`  
Customize the transform track so that the track with ID 1 moves non-linear x (x or y automatically adjusts depending on the direction).

## l

---
> Tdp has been implemented, Te has not

Decorative tracks are not affected by the 't' (i.e. not affected by the 'change' broadcast).

`l/add/1`  
Add a decorative track with ID 1 (does not conflict with the track) Default orientation: vertical

'l/del/1'  
Delete the decorative track with ID 1 (does not conflict with the track).

'l/mot/all/move/x/y/noline/0.1/ '  
Command all decorative rails to move to x,y, nonlinear motion with a velocity of 0.1

'l/mot/2/move/x/y/line/1/ '  
The decorative rail with command ID 2 moves to x,y, linear motion, and moves to the destination within 1s

`l/mot/2/move/rand/rand/line/1 `  
The decorative rail with command ID 2 moves to a random position (guaranteed inside the stage), moves linearly, and moves to the destination within 1s

'l/mot/2/rotateto/90/r/line/0/ ' 
The decorative rail with command id 2 rotates to the right to 90, linear motion, within 0s (only 0s is supported).

'l/mot/2/rotateto/90/r/noline/0.1/ ' 
The decorative rail with command id 2 rotates to the right (only to the right is supported) to 90, moving nonlinearly, with a velocity of 0.1

`l/mot/2/rotate/-5/t/10/ `  

The decorative rail with command ID 2 rotates -5 to the right (i.e., 5 to the left) each time at t (seconds) intervals of t (seconds) and 10 times

> warning! The EFE part has not yet been implemented, and it has been confirmed that it will be updated in the future, which is expected to be before November

'l/efe/2/bil/... ' 
The decorative track with command ID 2 performs special effects
The effects and additional parameters are as follows

| Effect Code | Explains | | parameters
| :----------: | :----------: | :----------: |
| bil | Blinking | .. /interval time (seconds) / number of flashes
| clear | Clear all effect |
| shd | Afterimage | .. / Interval time (seconds) / Number of afterimages (clone body).
| gho| virtual image | .. / degree of change (-100~100, positive number is gradual imaginary) / number of changes
|col| color brightness |. .. / Color (0~250) / Brightness (-100~100).

In some special calls that may be supported in the future, you may be able to transform the decoration track to a circular shape!

## s

---

> warning! Please use carefully!
> Tdp has been implemented, Te has not

`s/6`  
Set the speed to 6 (6 units of movement per SC moment). 
`s/0`  
Pause time
`s/6/1`  
Set the tempo of the note on the track with ID 1 to 6 (6 units of movement per sc moment).

> **Note** If you have standard notes during the time pause period, that's bad! (There will be overlapping notes, unless you wish to) use 'n/1/. .. See 'n (New Standard)'

## S (New Standard)

---

> warning! Please use carefully!

> Tdp is not implemented, Te is not implemented

`s/128`  

Set BPM to 128

`s/0`  

Pause time (does not pause the song)

`s/128/1`  

Set the BPM of notes located on the track with id 1 to 128 

> **Note** If you have standard notes during the time pause period, that's bad! (There will be overlapping notes, unless you wish to) use 'n/1/. .. See 'n (New Standard)'

## p

---

> Tdp is not implemented, Te is not implemented

`p/add/1`  

Add a decision line with ID 1 (default direction: horizontal).

`p/link/1/3`  

Bind the id1 decision line to the track decision with idan 3

`p/delink/1`  

Unbind the ID1 decision line from all track decisions



`p/shape/1/2`  

Switch the id1 decision line to shape 2

See below for styling tables

| Modeling code | Interpret |
| :----------: | :----------: |
| 1| Decision line |
|2| Flick-like short decision line |

**Other syntax**Same as 'l'

> **Note** When the decision line is bound to a track, the decision line will follow the movement when the track moves, ensuring that it is perpendicular to the track. During this time, the decision line is still controlled by the p command. 

---

**Special Notes**

Since each action only occupies one sc moment, multiple actions can be used at the same time!

> attention! Since rubbing all the l effects with your bare hands is too wasteful, you can go to [TDP Template Library] (https://www.bilibili.com/video/BV16v4y1u7gR) to use templates shared by others, you can also contribute your own templates, thank you for your support!

Latest warning: Using too many commands at once will cause noticeable stuttering!

## v

---

> Tdp is not implemented, Te is not implemented

'v/set/8/10'  

Set variable 8 to 8

`v/add/8/-3/tme/t`

Increase variable 8 by -3 by cyclic tme times with an interval of t

`v/spe/8/id*2+time`

Set the value of variable 8 to the expression

**Expression can contain the following**

| Content | Interpret |
| :----------: | :----------: |
| Numbers | numbers |
| | 、- 、 / , *, ^| operator signs
|time| variable, the current timer
| id|id, the content changes with the variable using the object|
| x, y, | coordinates, which take effect when a variable is referenced by a decision line/track/note object|
| dynamic reading | for scores, combos, cnt_all, cnt_success, cnt_prefect, | pairs of scores/combos/notes that have appeared/notes that have been hit/notes that have been hit perfectly, etc
| Cos, sin, etc. + numeric| mathematical functions (usage: e.g cos90, sin15)|

## w

---

> Tdp has been implemented, Te is implemented

'w/x/y/size/sth'
Print text, default white, only support numbers, letters, some symbols. Pseudonyms may be supported in the future.
(If the song background uses stamp technology, Chinese characters can be supported, and colors can be customized)

## b

---

> Tdp has been implemented, Te has not


'b/exa/1'
Apply a template 1 effect to the background

| Template ID | Interpret |
| :----------: | :----------: |
| 1| Blinking |
|2| Zoom in and quickly zoom out of the |
|4| Quickly shake |
|4| Rapidly rotate for 1 week |

'B/EFE/...'
Custom effects, undeveloped

## More

**3D mode (SPECIAL)**
> Tdp has been implemented, Te has not

`sys/3d/on`

Turn on 3D mode (manifested in the perspective change of note size/fall/vertical track and decision line).

3D mode allows you to define multiple horizontal tracks, allowing notes to appear from above or below, creating a sense of 3D vertigo, but also to go to higher technical content and more complex commands, which will also cause a certain amount of computational burden on the runner, so it is only supported when t/1 is enabled. 

**Proxy Note Collection**

> Tdp has been implemented, Te has not

`sys/auto/on`


Turn on proxy note collection

**Storehouse**

> Tdp is not implemented, Te is not implemented

Use the custom command: 'lib/library id/ .. (parameters)' Apply your library

Each user can publish public or private libraries (CCW only), each with a unique ID

The essence of the library is to package multiple basic commands into a single custom command that supports passing in parameters.


* The closure and depth of the opponent is their biggest shortcoming. *



