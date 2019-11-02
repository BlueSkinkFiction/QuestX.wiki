QuestX introduces various positions. There are three categories, the first associated with furniture, the second with bondage and the third just on their own.

A character's posture is set in their `posture` attribute. If this is bondage, the `restraint` attribute will contain the device's name. If it is furniture, the `postureFurniture` will contain the name of the furniture.

If a character is reclining, he can ROLL OVER. The system will try to make transitions natural, so if the character goes from reclining to laying face down, it will say she rolls over.


### Bondage and free

Characters can also assume positions without furniture:
```
standing
kneeling
bending over
sitting
facedown
reclining
on ? hands and knees
```

You can add additional postures by adding to this array: `erotica.POSITIONS_LIST`. a posture is a dictionary, which looks like this:

```
  {
    cmd:'crawl', desc:'on # hands and knees', pattern:'crawl|get on hands and knees', 
    canComeOver:function(actor, target, bp) {
      if (["head", "face", "upperback", "lowerback", "buttock", "ass", "thigh"].includes(bp)) return true
      return falsemsg("You can't while " + target.pronouns.subjective + " on " + target.pronouns.poss_adj + " hands and knees.")
    },
    getAssumePostureDescription:function(actor) {
      return nounVerb(actor, "go", true) + " down on " + actor.pronouns.poss_adj + " hands and knees."
    },
  },
```


### Furniture

Furniture is handled differently (because of how it is handled in Quest 6). 

EROTIC_FURNITURE extends FURNITURE to allow "bend over", "straddle" and "lie face down on", in addition to "sitting", "standing" and "reclining".

The corresponding positions are:
```
sitting
standing
reclining
bendover
straddle
facedown
```

Furniture can be made like this:

```
createItem("table", MADE_OF(materials.wood), EROTIC_FURNITURE({stand:true, bendover:true}), SURFACE(), {
  loc:"lounge",
});

createItem("chair", MADE_OF(materials.plastic), EROTIC_FURNITURE({sit:true, straddle:true}), SURFACE(), {
  loc:"lounge",
  res.hidesWhenSitting = ["buttocks", "lowerback"]
});

createItem("bed", MADE_OF(materials.wood), EROTIC_FURNITURE({recline:true, sit:true}), {
  loc:"bedroom",
});
```
Note that characters can lie face down on the bed as well as face up as it is flagged for reclining.