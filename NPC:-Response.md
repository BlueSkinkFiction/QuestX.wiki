Every NPC should response in their own way. Generally what you see in the examples are the defaults.

### Bodypart interactions

This is for grope, lick, kiss, smack and suck. There are a lot of responses, as ideally there would be one per body part per action per character per situation (is the character willing, eager, unwilling or disgusted; tied up, forced or free; etc.). That would be over 700 responses per character! The default responses currently has just 15 for grope, by lumping stuff together in generic responses.

The way the system works is it looks in the character's "responsesToActions" attribute for the relevent verb, calculates a "rating" based on that, indicating how happy the target is about this. It various from less than 15 (horrified) to perhaps 50 or more (very keen), with around 15 being the threshold for willing.

The system then goes though each entry in its "responses" array until it find a match and does that one. To create you own responses, then, you need to add them to the array _before_ the defaults.

```
chr.responsesToActions.grope.responses.unshift(myNewResponse)
```

So what does a response look like? Glad you asked... A response is a dictionary with the following key-values

name|type|comment
---|---|---
test|function|If present, this will be called and the response will be used if this returns true. Takes parameters: rating, char, target, bodypart
rating|number|If there is no "test" attribute, this is used instead. This response will only be used if the calculated rating is this or less
reputation|number|If present and if the character doing the action is the player, the player's reputation will be increased by this amount. Note that a high reputation indicates the player is a sex pest!
attraction|number|If present, the attraction the target feels towards the character doing the action will be modified by this amount (a negative value will cause the attraction to decrease)
msg|string|This is the text the player will see
script|function|If present, this script will be run, with the following parameters: char, this, bodypart, side. The script is run before the reputation and attraction are modified and the message shown

The bare minimum is a "msg" attribute and either "rating" or "test".






### Having garment removed

Response when a garment is removed by another character, how does this character respond?

```
  // character has no choice, but is still okay with it
  res.respondToUndressNoChoiceHappy = function(char, garment) {
    this.arousal += 5
    return "{nv:char:rip:true} {nm:garment:the} off {nm:target:the}."
  }

  // character has no choice, and is not happy about it
  res.respondToUndressNoChoiceUnhappy = function(char, garment) {
    this.modifyAttactionTo(char, -15)
    return "{nv:char:rip:true} {nm:garment:the} off {nm:target:the}."
  }

  // character could stop it, but chooses not to
  res.respondToUndressWilling = function(char, garment) {
    this.arousal += 5
    return "{nv:char:pull:true} {nm:garment:the} off {nm:target:the}."
  }

  // character stops it
  res.respondToUndressRefusal = function(char, garment) {
    this.modifyAttactionTo(char, -5)
    return "{nv:char:try:true} to pull {nm:garment:the} off {nm:target:the}, but {nm:target:the} is having none of it."
  }
```

