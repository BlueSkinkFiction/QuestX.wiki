Okay, this is quite complicated. The problem is that there is potential a huge number of combinations here: every NPC; every body part; every verb; every emotional state of the NPC, etc. It is not practical to do that, so we need some short cuts, and that is done by lumping responses together. To achieve that, the responses are arranged in a kind of tree structure, allowing more branching in more important areas and limited branching in areas we are not so bothered with.

The problem then is how the author adds her own entries...

The way the system works is it looks in the "erotica.defaultResponses" array (in responsesX.js) for the first response that fits the situation.

Before hand it calculates a "rating" based on  how happy the target is about this. It various from less than -15 (horrified) to perhaps 50 or more (very keen), with around 15 being the threshold for willing.

This is partly based on a penalty on how intimate the body part is, and the target's "bpIntimateFactor", which is based om the attraction - the more intimate the body part and the more repulsed by the character the greater the penalty.

The system then goes though each entry in the array until it find a match and does that one.

### Custom Responses

To create you own responses, then, you need to add them to the array. As this is actually an array of arrays of arrays, that is potentially quite complicated, so you should probably use `util.addResponse`. This takes three parameters; the route to the destination, the data itself and the array (i.e., erotica.defaultResponses). Here is an example:

```
util.addResponse(
  ["suck", "target not tied up", "happy", "cock"],
  {
    test:function(p) { return p.actor.name === "Joanna" && p.target.arousal > 90 },
    msg:"Joanna giggles as {nv:target:come} in her mouth, letting some cum dribble down her chin.",
  }, 
  erotica.defaultResponses
)
```

So the second line is the route. It tells Quest to place this inside the "suck" section. Within that, in the "target not tied up"; within that, in the "happy"; within that, in the "cock". Within that section this response will get added at the top. Note that if we then add another response at the same place, it will then be inserted at the top, so will take priority.

The data is a dictionary with a "test" and either a "msg" or a "script" (or both). The test is a function that is to return true if this response is to be used. In this example it is specific to the character "Joanna". It can have a "script" function that will be run if this response is used, and it can have a "msg" string that will be displayed if this response is used. It must have one of either "script" or "msg", but it can have both (in which case "script" gets done first).

The "test" and "script" functions will be sent dictionaries with these attributes:

name|type|comment
---|---|---
boss|NPC|Whose idea this is, usually the player
actor|NPC|Who is doing it
target|NPC|Who it is happening to
action|string|What is happening, grope, smack, etc.
rating|number|An indicator of how happy the target is for this to happen; above zero is good, and could get to 50 or more
garment|item|The garment involved or covering the bodypart
bodypart|item|The bodypart involved
side|string|Left, right or nothing
bpadj|string|The adjective for the bodypart
bpname|string|Bodypart name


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

