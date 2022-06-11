Most of these were designed for use when looking at an NPC, so assume the "item" attribute of the parameters is set to the NPC.
```
description: the item's description

attire: list clothing worn and visible

posture: say the NPC's posture

restraint

insult

ifNaked

ifPosture

ifRestraint

ifBare:[body part]
```
These need the name of the NPC
```
ifBP:[char name]:[body part] - true if the NPC has hat body part

bpAdjective:[char name]:[body part] - get a brief phrase for the given body part. The four below are basically shortcuts to this.

cock:[char name]

tits:[char name]

pussy:[char name]

ass:[char name]

covering:[char name]:[body part] - outer clothing

arouse:[char name]:[amt] - increases arousal by that
```



