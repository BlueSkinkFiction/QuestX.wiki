
### Descriptive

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

Set `hasHugeBoobs` to true to give an NPC huge boobs (must have "tit" bodypart). Set `hasHugeCock` to true to give an NPC a huge cock (must have "cock" bodypart). Hey, it's framework for adult games, what were you expecting?



### Arousal

Some values will change over the course of the game. These range from 0 to 100, rather than the usual 0 to 10, as more fine control is expected, particularly when changing them - you might want how an NPC is attracted to another to just go up a tiny bit in a certain situation.

To determine how aroused a character is, use the `getArousal` function. By default, this accesses the `arousal` attribute so to change arousal, just modify that. Alternatively, give your own `getArousal` function.


### Attraction

To determine how attracted an NPC is to another, call the `attractionTo` function, with the target as a parameter.

To control the attraction, you can either use a number of track it, or a function. You can mix and match, and have an NPC use a number for some targets and a function for others. For functions, give the NPC a function called "attraction_" plus the name of the target, and have it return the number. What you do beyond that is up to you.

The simpler method is to track it with a number. Just use `modifyAttraction` whenever it changes, with the target and amount (which can be negative) as parameters.

The attraction defaults to zero, but you can add an `instantAttraction` function to give a base attraction; this will be called the first time the attraction is used.

A simple example of `instantAttraction` for an NPC attracted to men, and not attracted to women:

```
  instantAttraction = function(target) {
    this["attraction_" + target.name] = target.isFemale ? -50 : 50;
  }
```

This can easily be modified to have an NPC more attracted to guys with big dicks and blond hair or whatever.

That said, to have an NPC feel an attraction to a certain right from the start, the easiest way is to call `modifyAttraction` for that target in the `setup` function.


### Other

You can override `getIntimateRating` to have an erotic actor have a fetish for a body part. Have it return a number for a recognised body part, or false for anything else. This NPC will find kissing his feet especially arousing.

    getIntimateRating:function(bpName) {
      if (bpName === "foot") return 5;
      return false;
    },

As a guideline, a woman with `willingToExpose` of 3 will refuse to go in a very public area in a bikini, will be reluctant with `willingToExpose` of 4 and happy to do so at 5. At 8 or 9 she will be reluctant in a thong, but at 11 will be happy naked anywhere.

You can override the `getWillingToExpose` function for more power.
