Every NPC should response in their own way.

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


