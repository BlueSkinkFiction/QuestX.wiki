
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






### Other

You can override `getIntimateRating` to have an erotic actor have a fetish for a body part. Have it return a number for a recognised body part, or false for anything else. This NPC will find kissing his feet especially arousing.

    getIntimateRating:function(bpName) {
      if (bpName === "foot") return 5;
      return false;
    },

As a guideline, a woman with `willingToExpose` of 3 will refuse to go in a very public area in a bikini, will be reluctant with `willingToExpose` of 4 and happy to do so at 5. At 8 or 9 she will be reluctant in a thong, but at 11 will be happy naked anywhere.

You can override the `getWillingToExpose` function for more power.
