Not really an adult thing, but it was part of a game I was already creating, so I am including it here. This allows you to give objects a material of construction. It then becomes destructible, using BURN (if a source of fire is available, set `firesource` to true on an object to make it so), SMASH and SHRED, and when destroyed, it will leave some appropriate remains. Obviously erotic applications when clothing is destroyed!

Materials:
```
  paper
  cloth
  pvc
  leather
  ceramic
  glass
  wood
  stone
  metal
  rubber
```
Some example uses:

```
createItem("dildo", MADE_OF(materials.rubber), TAKEABLE(), {
  loc:"table",
});

createItem("jug", MADE_OF(materials.ceramic), TAKEABLE(), {
  loc:"lounge",
});

createItem("whip", MADE_OF(materials.leather), TAKEABLE(), {
  loc:"table",
});
```
Be careful; if the player can destroy a vital item that could make the game unwinnable.