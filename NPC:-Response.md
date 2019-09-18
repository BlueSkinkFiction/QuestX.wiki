Every NPC should response in their own way. Generally what you see in the examples are the defaults.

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

