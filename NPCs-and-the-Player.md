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


### Other attributes

#### `isFemale`

A Boolean, `isFemale`, determines gender. It is set when the template is called. It is used by some internal functions, but these can be overriden for unconventional genders.

#### `attactedToMen` and `attactedToWomen`

Similar two integers, `attactedToMen` and `attactedToWomen` give a starting point for attraction, but the functions that use them can be overriden. These two default to 4, and can range from 0 (phobic) to 5 (obsessive), with 2 being indifference.

#### `appearance`

The `appearance` attribute is also an integer, and can range from 0, pig ugly, to 4, plain, up to 10, swimwear model. Defaults to 7.




