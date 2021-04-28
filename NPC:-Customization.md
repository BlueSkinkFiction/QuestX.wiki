
### Descriptive

A good author will want distinctive characters, right? So there are a lot of ways to customize an NPC. We will start with descriptions.

NPCs can be given an "appearance" attribute, from 0 to 10, with 4 being somewhat plain, and 7 the default. This will determine how other NPCs are attracted to them.

NPCs can be given a size attribute, also from 0 to 10, with 3 being a typical woman, 7 a typical man. This can be used to determine if an NPC can get into certain garments.
    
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

You can also give body parts a description which will appear if the player looks at that body part.

    bodyPartDescs:{
      tit:'She has huge melons.',
      thigh:'Her legs go on for miles!',
    },



### Various other attributes

Most of these are not currently used, but are set by the random NPC generator, so may get used at some point.

attribute|type|comment
---|---|---
eyeColor|string|
hairColor|string|
hairLength|int|From 0 to 10
skinTone|string|optional
size|int|From 0 to 10
appearance|int|From 0 to 10
cock|int|From 1 to 5
bust|int|From 1 to 5
hasHugeBoobs|boolean|optional
hasHugeCock|boolean|optional

Note that actors default to having proper names. Set properName to true otherwise.


# Tracking State

Some values will change over the course of the game. These range from 0 to 100, rather than the usual 0 to 10, as more fine control is expected, particularly when changing them - you might want how an NPC is attracted to another to just go up a tiny bit in a certain situation.

### Arousal

To determine how aroused a character is, use the `getArousal` function. By default, this accesses the `arousal` attribute so to change arousal, just modify that. Alternatively, give your own `getArousal` function.

Arousal is updated each turn via "updateArousal", which will cause a 10% decrease but a increase depending on the instane attraction of other NPCs near by (well, three of them at most, and it takes time).

Use "arousalBomb", with a rating from 1 to 10, when anb NPC does something special, to increase the arousal of other NPCs here.

### Reputation

This is how much of a bitch or creep everyone else things the character is. Starts at zero, and goes up, with the character getting increasingy disliked.


### getIntimateRating

You can override `getIntimateRating` to have an erotic actor have a fetish for a body part. Have it return a number for a recognised body part, or false for anything else. This NPC will find kissing his feet especially arousing.

    getIntimateRating:function(bpName) {
      if (bpName === "foot") return 5;
      return false;
    },

### willingToExpose

As a guideline, a woman with `willingToExpose` of 3 will refuse to go in a very public area in a bikini, will be reluctant with `willingToExpose` of 4 and happy to do so at 5. At 8 or 9 she will be reluctant in a thong, but at 11 will be happy naked anywhere.

You can override the `getWillingToExpose` function for more power.

### Alternative bodies

The system defaults to simple male and female bodies, but is readily adaptable to other schemes. Create your character as normal, then set the attributes "hasCock", "hasPussy" and "hasTits" as desired.

For more unusual schemes, you can override the "hasBodyPart" function for full control. This allows you to add new and novel body parts to a character.

If you are using alternative body schemes, you should give your NPCs custom "getInstantAttraction" functions too, as by default this assumes male and female.


### attactedToWomen, attactedToMen, slutty, exhibitionist, kinky, dirtyTalk

These are all ratings from 0 to 5. Use "attactedToWomen" and "attactedToMen" to set up basic attraction to male and female (0 would be some degree of revulsion, 2 indifference). Default to 4.

"slutty" is how eagerly he or she will have sex, "exhibitionist" how eager to strip, "kinky" how eager to do kinky stuff and "dirtyTalk" how eager to talk about sex. These all default to two.


