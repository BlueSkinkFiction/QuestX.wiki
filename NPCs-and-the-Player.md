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




### Customising  NPCs (non-descriptive)

You can override `getIntimateRating` to have an erotic actor have a fetish for a body part. Have it return a number for a recognised body part, or false for anything else. This NPC will find kissing his feet especially arousing.

    getIntimateRating:function(bpName) {
      if (bpName === "foot") return 5;
      return false;
    },

As a guideline, a woman with `willingToExpose` of 3 will refuse to go in a very public area in a bikini, will be reluctant with `willingToExpose` of 4 and happy to do so at 5. At 8 or 9 she will be reluctant in a thong, but at 11 will be happy naked anywhere.

You can override the `getWillingToExpose` function for more power.
