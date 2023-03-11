You can ask an NPC to do pretty much anything, just prefix the command with the NPC's name and a comma.

> MARY,KISS MY MOUTH

Quest 6 has a `getAgreement` attribute that is used to decide whether the NPC wants to actually do it. Quest X uses that to do some of the work, but the fine control is down to you, the author.

Each of these functions should return `true` if the character is willing to follow the instruction and `false` otherwise. If it returns `false` it must also give a message indicating refusal, but it is good to do so anyway.

Will the character remove the given garment? This is the default, and is going to befine for most NPCs, but you should copy it into your NPCs so you can modify the text.
```
  getAgreementRemove = function(options) {
    const agreement = this.getWillingToRemove(options.item);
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

You could have the middle one, `erotica.RELUCTANT` a yes only if the NPC is aroused.
```
  getAgreementRemove = function(options) {
    const agreement = this.getWillingToRemove(options.item);
    if (agreement === erotica.HAPPY) {
      msg("'Sure thing!'");
      return true;
    }
    if (agreement === erotica.RELUCTANT) {
      if (this.arousal > 50) {
        msg("'I guess...'");
        return true;
      }
      else {
        msg("'I don't think so.'");
        return false;
      }
    }
    msg("'No way!'");
    return false;
  }
```

Will the character remove the given garment from _another_ character? This character will always agree!

```
  res.getAgreementRemoveOther = function(options) {
    return true;
  }
```

The important attributes of "options" are "item", "target", "targetWilling", "targetNoChoice"

Will the character go in the given direction? This version has the character always agree unless they feel they are under-dressed:

```
  res.getAgreementGo = function(options) {
    const agreement = this.getWillingToGo(options.exit.dir);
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

Most characters will not be so compliant... This version will only have the character go if they are sufficiently dressed (as before) and are friends with the player. It uses the text process to give some variation to the responses.

```
  res.getAgreementGo = function(options) {
    if (!this.isFriend) {
      msg("'{random:Stop telling me what to do:You're not the boss of me}.'");
      return falsee;
    }
    const agreement = this.getWillingToGo(options.exit.dir);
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

This function will have the character assume any posture the player asks!

```
  getAgreementPosture:function(options) {
    return true;
  }
```

The "name" attribute of "options" is the name of the posture, as below. The first five have an object, the rest do not.

```
siton
standon
reclineoon
straddle
bendoverfurniture

kneel
bendover
sit
liefacedown
lieback
crawl
```


