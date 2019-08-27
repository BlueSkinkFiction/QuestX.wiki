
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



### Agreement

These control whether the NPC is willing to do as the player asks. This is a feature of standard Quest 6, but there is more to it here. Each function should return `true` if the character is willing to follow the instruction and `false` otherwise. If it returns `false` it must also give a message indicating refusal, but it is good to do so anyway.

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

### Responses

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




### Other

You can override `getIntimateRating` to have an erotic actor have a fetish for a body part. Have it return a number for a recognised body part, or false for anything else. This NPC will find kissing his feet especially arousing.

    getIntimateRating:function(bpName) {
      if (bpName === "foot") return 5;
      return false;
    },

As a guideline, a woman with `willingToExpose` of 3 will refuse to go in a very public area in a bikini, will be reluctant with `willingToExpose` of 4 and happy to do so at 5. At 8 or 9 she will be reluctant in a thong, but at 11 will be happy naked anywhere.

You can override the `getWillingToExpose` function for more power.
