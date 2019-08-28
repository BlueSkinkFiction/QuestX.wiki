To determine how attracted an NPC is to another, call the `attractionTo` function, with the target as a parameter.

To _control_ the attraction, you can either use a number of track it, or a function. You can mix and match, and have an NPC use a number for some targets and a function for others. For functions, give the NPC a function called "attraction_" plus the name of the target, and have it return the number. What you do beyond that is up to you.

The simpler method is to track it with a number. Just use `modifyAttraction` whenever it changes, with the target and amount (which can be negative) as parameters.

The attraction defaults to zero, but you can add a `baseAttraction` function to set a base attraction; this will be called the first time the attraction is used.

A simple example of `baseAttraction` for an NPC attracted to men, and not attracted to women:

```
  baseAttraction = function(target) {
    this["attraction_" + target.name] = target.isFemale ? -50 : 50;
  }
```

This can easily be modified to have an NPC more attracted to guys with big dicks and blond hair or whatever.

That said, to have an NPC feel an attraction to a certain right from the start, the easiest way is to call `modifyAttraction` for that target in the `setup` function.

The `getInstantAttraction` function should return a value from -5 to 10 indicating how attracted the character is from the appearance alone, i.e., ignoring any past history, but taking into account what the target is wearing.

The default function is really quite complicated...

```
  res.getInstantAttraction = function(target) {
    const attact = target.isFemale ? this.attactedToWomen : this.attactedToMen
    return Math.floor(Math.log((target.getExposure() + 15) * (attact - 0) * target.appearance + 1) * 2 - 5);  // 0 - 24
    
  }
```

If you have characters who are not conventionally male or female, you have a bit of extra work to do with your `baseAttraction` (if you use it) and `getInstantAttraction` functions, but beyond that, all should be good.
