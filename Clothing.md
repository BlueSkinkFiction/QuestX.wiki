What is an adult story without characters undressing?

Garments are created as normal, but you must use the following slots:

> foot, calf, knee, thigh, hip, buttock, hand, wrist, arm, shoulder, lowerback, upperback, midriff, chest, nipple, cleavage, neck, head, nose, mouth, crotch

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

For convenience, you can use these templates, which all inherit from WEARABLE (or use the [wardrobe](https://github.com/BlueSkinkFiction/QuestX/wiki/Wardrobe)). Some take a parameter to allow some variation (and for a dress, you need to specify the slots).

```
Swimwear
BRIEFS
HALTER
SWIMSUIT(int height up the back)
SWIM_SHORTS(Boolean long)

Underwear
THONG
BRA
PANTIES
BOXERS

Footwear
BOOTS(int height)
SHOES

Other
TEE_SHIRT(boolean low-cut)
VEST_TOP(boolean cropped)
BUTTONED_SHIRT(boolean cropped)
SKIRT(int length)
SHORTS(Boolean long)
PANTS
DRESS(slots)
JACKET(int length)
```

You may want to use these but override the values as required. For example, a tee-shirt with the lower part ripped off:

```
createItem("teeshirt_ripped", MADE_OF(materials.cloth), TEE_SHIRT(),
  {
    alias:"ripped tee-shirt",
    examine:"A white tee-shirt, with pretty much all the lower half ripped away.",
    colours:"black;white",
    image:"teeshirt_white",
    slots:["chest", "cleavage", "nipple", "upperback", "shoulder"],
  }
);
```

Or a vest used as underwear:

```
createItem("vest", MADE_OF(materials.cloth), VEST_TOP(),
  {
    examine:"A white vest.",
    layer:3,
  }
);
```

Note that pairs stay together; a pair of shoes in one object. If you take off a shoe, they both come off. 

You can give a garment a `getRevealing` function, returning a value from 0 to 5, if it is revealing (such as a mesh shirt). 5 is the same as not wearing it at all, whilst 0 is probably not significant. This could change dynamically, say depending on how wet the character is. Currently this is only used when determining the nudity rating with `getExposure`.


### Bikinis

It is natural to refer to a bikini as a single item, but also as two different items. Use the `createBikiniEnsemble` function to link the two parts. This will hide the briefs, and have the halter pretend to be the complete bikini when they are together.
```
createBikiniEnsemble(halter, briefs)
```

The halter's description needs to go into `examineThis` rather than `examine`, whilst a description for the whole bikini should be in `examineBikini`. You can also give the halter a `bikiniAlias` attribute.

The player should be able to examine, get and drop the bikini as a set, and they should appear as one thing in descriptions.