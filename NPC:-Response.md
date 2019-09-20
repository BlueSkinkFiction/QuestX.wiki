Every NPC should response in their own way. Generally what you see in the examples are the defaults.

Any command has three persons involed:

- The boss, the person requesting the action
- The actor, the person doing the the action
- The target, the person it is happening to

Some times all three will be the same, for example for JUMP, but they could all be different, for example, JOANNA, KISS KYLE. For a command, the boss will always be the player, but there might be other times someone else is the boss.



### Bodypart interactions

This is for grope, lick, kiss, smack and suck. There are a lot of responses, as ideally there would be one per body part per action per character per situation (is the character willing, eager, unwilling or disgusted; tied up, forced or free; etc.). That would be over 700 responses per character! The default responses currently has just 15 for grope, by lumping stuff together in generic responses.

The way the system works is it looks in the character's "responses" attribute for the first response that fits the situation.

verb, calculates a "rating" based on that, indicating how happy the target is about this. It various from less than 15 (horrified) to perhaps 50 or more (very keen), with around 15 being the threshold for willing.

The system then goes though each entry in its "responses" array until it find a match and does that one. To create you own responses, then, you need to add them to the array _before_ the defaults. The best way to do that is to create your own array, concatenate the default one to that, and give that to your NPC.

```
const maryRespones = [
  // ...
]
Mary.responses = maryRespones.concat(erotica.defaultResponses)
```

So what does a response look like? Glad you asked... A response is a dictionary with two or three key-values. It must have a "test" function that returns a Boolean value; it should return `true` if this response is applicable. It can have a "script" function that will be run if this response is used, and it can have a "msg" string that will be displayed if this response is used. It must have one of either "script" or "msg", but it can have both (in which case "script" gets done first).

All three will be sent a dictionary with a set of name-value pairs defining the situation.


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

