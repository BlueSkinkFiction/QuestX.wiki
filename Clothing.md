What is an adult story without characters undressing? Actually, I might have gone over board on this side, but it is pretty comprehensive.

Garments are created as normal, but with WEARABLE_X, instead of WEARABLE.

You must use the following slots:

> foot, calf, knee, thigh, hip, buttock, hand, wrist, arm, shoulder, lowerback, upperback, midriff, chest, nipple, cleavage, neck, head, nose, mouth, crotch, groin

For more exotic NPCs, you can also include tail, wing, horn (and any bodypart you have created yourself).

The layers are:

```
1 - jewellery
2 - underwear and swimwear
3 - tights
4 - trousers/slacks/shirts
5 - dress/skirt
6 - warm wear
8 - jacket footwear hat
10 - overcoat
```

For convenience, you can use these templates, which all inherit from WEARABLE_X (or alternatively use the [wardrobe](https://github.com/BlueSkinkFiction/QuestX/wiki/Wardrobe)). Some take a parameter to allow some variation (and for a dress, you need to specify the slots).

```
Generic
WEARABLE_THAT_PULLS_DOWN
WEARABLE_THAT_PULLS_UP
WEARABLE_THAT_UNFASTENS

Swimwear
BRIEFS
BRIEFS_M
HALTER
SWIMSUIT(int height up the back)
SWIM_SHORTS(Boolean long)
SLING_BIKINI
THONG_SW

Underwear
THONG
THONG_M (a thong design for a guy)
BRA
CORSET
PANTIES
BOXERS
UNDERPANTS
TIGHTS
HOSE(int height) (i.e., socks and stockings)

Footwear
BOOTS(int height)
SHOES(string short name)

Casual
TEE_SHIRT(boolean low-cut)
VEST_TOP(boolean cropped)
SHORTS(boolean long)
DAISY_DUKES

Smart
BUTTONED_SHIRT(boolean cropped)
JACKET(int length)
SKIRT(int length)
PANTS(string short name)
DRESS(array slots, boolean overhead)
JUMPSUIT(boolean cleaveageHidden)

Other
PASTIES
COLLAR
LOIN_CLOTH
TIE
```

You may want to use these but override the values as required. For example, a tee-shirt with the lower part ripped off could be done like this:

```
createItem("teeshirt_ripped", TEE_SHIRT(), {
  alias:"ripped tee-shirt",
  examine:"A white tee-shirt, with pretty much all the lower half ripped away.",
  colours:"black;white",
  image:"teeshirt_white",
  slots:["chest", "cleavage", "nipple", "upperback", "shoulder"],
});
```

Or a vest used as underwear:

```
createItem("vest", VEST_TOP(), {
  examine:"A white vest.",
  layer:3,
});
```

### Materials

Items have a "strength" attribute that determines how easily they can be ripped off.

```
1: easily, a shirt maybe
2: tough, like cords of a bikini
3: need to be cut, eg bra straps
4: not so easy to cut, light leather
5: tough to cut, heavy duty clothing
10: indestructible!
```

The strength is derived from the material of construction, if not otherwise specified, which in turn is cloth if not specified. The material must be given _after_ the garment type. For example:


```
createItem("leather_mini_skirt", SKIRT(0), MADE_OF(materials.leather), {
  alias:"leather mini-skirt",
  examine:"A tight black leather skirt, hardly covering the legs at all",
})
```


### Notes

Pairs stay together; a pair of shoes is one object. If you take off a shoe, they both come off. Shoes and boots should get call "a pair of ..." when listed if you use the templates above.

You can give a garment a `getRevealing` function, returning a value from 0 to 5, if it is revealing (such as a mesh shirt). 5 is the same as not wearing it at all, whilst 0 is probably not significant. This could change dynamically, say depending on how wet the character is. Currently this is only used when determining the nudity rating with `getExposure`.

Pants, panties, boxers, briefs and thongs can all be pulled down around the ankles. Swimsuits can be pulled down to the waist, and then the ankles. Vest-tops, tee-shirts, bras and halters can be pulled up around the neck, and skirts and dresses up around the waist. Buttoned shirts and jackets can be unfastened.

You can flag a skirt as "wrapSkirt" (i.e., set that attribute to true) to indicate it unfastens completely down one side. You can flag briefs as "sideTie". A halter and jumpsuit can be given a "fastenVerb", either "fasten" or "tie" or, for a jumpsuit, "zip". A halter can also be flagged fastenFront, and have "fastenStyle" set to "strapless", "halter" or "bra" (default). A dress can be flagged as "strapless". These will help determine if the item can be fully removed when tied up.

### Exposure

Use the `getExposure` function to get an indicate of how bare a character is, from 0 to 24. As a guide:

```
     Exposure for women
     24 - naked
     20 - thong
     18 - bikini briefs or thonged bikini
     13 - mesh t-shirt over bikini briefs
     8 - bikini
     7 - mesh t-shirt over bikini
     6 - swimsuit or t-shirt over bikini
     4 - daisy dukes and t-shirt
     0 - shoes, jeans, t-shirt
     
     Exposure for men
     24 - naked
     16 - thong
     6 - briefs
     4 - swimshorts
     0 - shorts and t-shirt
```

### Clothing-related Functions

There are various functions on NPCs that relate to clothing:

* getWearing(): Gets all garments worn as array
* getWearingVisible(): Gets garments worn that can be seen as array
* getOuterWearable(slot, considerBondage): Gets the outermost garment (or bondage equipment) covering the given slot
* getWearingUnslotted(): Gets all garments without slots that are worn as array
* isNaked(ignoreFootwear): Returns `true` if NPC is naked
* dressUp(garmentName1, garmentName2...): Removes the NPC's clothing, replacing it with the given item names
* firstToRemove(): Get the garment the NPC would remove first
* clothingTypeOnlyFor(garmentType, ignoreFootwear): Returns `true` if everything the NPC is wearing is of the given type
* clothingTypeIncludesFor(garmentType, ignoreFootwear): Returns `true` if at least one thing the NPC is wearing is of the given type
* testCostume(garmentsArray, ignoreFootwear): Returns `true` if the NPC is wearing exactly the items listed
* getExposure(): Returns a rating from how naked the NPC feels, from 0 to 24
* getExposureWithout(garment): Returns a rating from how naked the NPC would feel without the given garment, from 0 to 24
* getWillingToRemove(garment): Returns a rating for how the NPC would feel about removing the given garment; erotica.REFUSE, erotica.RELUCTANT or erotica.HAPPY


### Agenda

You can give an NPC new agenda items

agenda.removeGarment: Remove one item, which can be specified. If it is, it does not check what else is worn.

agenda.strip: Remove one item per turn until naked.

agenda.stripTo: Remove one item per turn until the next item is the one specified (which is not taken off).

agenda.stripToN: Remove one item per turn until wearing specified number (which is not taken off).

agenda.wearGarment: Wear one item. It does not check what else is worn.

agenda.wearCostume: Wear each item in list, one garment per turn. It does not check what else is worn.

agenda.posture: Not clothing, but still. Can bendover, straddle, siton, reclineon, standon, kneel, bendover, sit, liefacedown, lieback, crawl


