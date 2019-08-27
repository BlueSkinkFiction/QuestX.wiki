Use the ACTOR template to create NPCs and the player object. Most of QuestX applies to both.

For the player, you need to give two Booleans, the first set to `true` if the player is female or `false` if male. The second attribute must be `true` to indicate this is the player. For NPCs, just set the first Boolean to indicate the sex of the NPC.

This example creates a female player object.

```
createItem("me",
  ACTOR(true, true), {
    loc:"lounge", 
    regex:/^me|myself|player$/, 
    examine:function() {
      msg("You are wearing {attire}. {ifposture:You are {posture}.}", {tpItem:this});
    },
  }
);
```

### Bodyparts

You can also give your player and NPC unconventional sexual characteristics by controlling exactly what bodyparts they have. This is done by overriding the hasBodyPart function. In this example, Claude is a lady-boy:

```
createItem("Claude",
  ACTOR(), {
    loc:"lounge", 
    properName:true,
    examine: "A cool dude... with boobs.",
    hasBodyPart:function(bp) {
      if (typeof bp !== "string") bp = bp.name;
      if (bp === "pussy") return false;
      if (bp.notStd) return false;
      return true;
    },
  }
);
```

The first line of the function allows the function to be sent both the bodypart and its name, so must always be present. You should then have a line for each bodypart the character does _not_ have - in this case just "pussy", but you could have as many lines as required (remember they are in the singular, so "tit" not "tits"). The third line says the character has no non-standard body parts, and the last line says the character has everything else.

Non-standard bodyparts? What is that about? Well, you might have characters with wings, horns or a tail. These are built-in non-standards bodyparts.

```
createItem("Gabriel",
  ACTOR(), {
    loc:"lounge", 
    properName:true,
    examine: "An angel!",
    hasBodyPart:function(bp) {
      if (typeof bp !== "string") bp = bp.name;
      if (bp === "pussy") return false;
      if (bp === "tit") return false;
      if (bp === "wing") return true;
      if (bp.notStd) return false;
      return true;
    },
  }
);
```

Gabriel is a male angel, so not tits or pussy, but we have to "opt-in" for wings as they are non-standard.


### Custom bodyparts

You can create your own bodypart, using the BODYPART template. Suppose you have aliens with a bony crest on their head:

```
createItem("crest", BODY_PART(0, false, /crest|ridge/), {notStd:true});
```

The `0` indicates this is a body part the alien has no taboo with people seeing or touching. The `false` indicates it is not something it has two of. The bit between the slashes is the regular expression use to match this object; each alternative is separated by a vertical bar.

Suppose the ridge is erotic; the alien has no problem with it being seen, but very much objects if strangers touch it. We can increase the number, perhaps to 4, to represent the taboo on touching, and then override `getExposureRating` to return `0` when it is just about being seen.

```
createItem("mouth", BODY_PART(3, false, /mouth|lips?/), {
  getExposureRating:function(char) { return 0; }
});
```

There are other options too, but it gets complicated...


### Customising NPCs (descriptive)

A good author will want distinctive characters, right? So there are a lot of ways to customize an NPC. We will start with descriptions.
    
You can override `getDefaultBodyPartAdjective` to give the character a default description for all bodyparts (say "green" for a sexy green alien, like Gamora). The player might then see "You kiss her green arm."

    getDefaultBodyPartAdjective:function() {
      return "green";
    },

You can override `bodyPartAdjectives` (a dictionary, not a function, note) to give a specific body part an adjective. Could also be done dynamically, say to reflect the erection (though that might get done another way at some point).

    bodyPartAdjectives:{
      tit:"pert",
      lowerback:"tattooed",
    },

Now the player might see "You kiss her tattooed lower back."

Set `hasHugeBoobs` to true to give an NPC huge boobs (must have "tit" bodypart).

Set `hasHugeCock` to true to give an NPC a huge cock (must have "cock" bodypart).



### Customising NPCs (agreement)

These control whether the NPC is willing to do as the player asks. This is a feature of standard Quest 6, but there is more to it here. Each function should return `true` if the character is willing to follow the instruction and `false` otherwise. If it returns `false` it must also give a message indicating refusal.

Will the character remove the given garment?
```
  getAgreementRemove = function(obj) {
    const agreement = this.getWillingToRemove(obj);
    if (agreement === erotica.HAPPY) {
      msg("'Sure thing!'");
      return true;
    }
    if (agreement === erotica.RELUCTANT) {
      msg("'I guess...'");
      return true;
    }
    msg("'No way!'");
    return false;
  }
```
Will the character remove the given garment from another character? This character will always agree!
```
  res.getAgreementRemoveOther = function(garment, target, targetWilling, targetNoChoice) {
    return true;
  }
```
Will the character go in the given direction? This version has the character always agree unless they are undressed; most characters will not be so compliant...
```
  res.getAgreementGo = function(dir) {
    const agreement = this.getWillingToGo(dir);
    if (agreement === erotica.HAPPY) {
      msg("'Sure thing!'");
      return true;
    }
    if (agreement === erotica.RELUCTANT) {
      msg("'I guess...'");
      return true;
    }
    msg("'No way am I going out there like this!'");
    return false;
  }
```

### Customising NPCs (responses)

How does the character respond when things happen to them?

Response when a garment is removed by another character, and this character can do nothing to stop it (tied up or whatever):
```
  respondToUndressNoChoice = function(char, garment) {
    msg(nounVerb(char, "rip", true) + " " + garment.byname({article:DEFINITE}) + " off " + this.byname({article:DEFINITE}) + ".");
  }
```
Response when a garment is removed by another character, and this character is okay with that:
```
  respondToUndressWilling = function(char, garment) {
    msg(nounVerb(char, "pull", true) + " " + garment.byname({article:DEFINITE}) + " off " + this.byname({article:DEFINITE}) + ".");
  }
```
Response when another character tries to remove a garment from this character, and this character prevents it:
```
  respondToUndressRefusal = function(char, garment) {
    msg(nounVerb(char, "try", true) + " to pull " + garment.byname({article:DEFINITE}) + " off " + this.byname({article:DEFINITE}) + ", but " + this.byname({article:DEFINITE}) + " is having none of it.");
  }
```




### Customising  NPCs (other)

You can override `getIntimateRating` to have an erotic actor have a fetish for a body part. Have it return a number for a recognised body part, or false for anything else. This NPC will find kissing his feet especially arousing.

    getIntimateRating:function(bpName) {
      if (bpName === "foot") return 5;
      return false;
    },

As a guideline, a woman with `willingToExpose` of 3 will refuse to go in a very public area in a bikini, will be reluctant with `willingToExpose` of 4 and happy to do so at 5. At 8 or 9 she will be reluctant in a thong, but at 11 will be happy naked anywhere.

You can override the `getWillingToExpose` function for more power.
