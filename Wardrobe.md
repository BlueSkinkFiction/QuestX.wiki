The wardrobe.js file offers a quick way to create clothing.

### createGarment

The primary function is `erotica.createGarment`, which should be sent the prototype, the name of the location the garment should be created at (if that is an NPC, it will be set to be worn), the color and some other options. The garment is returned.

So, for example, to give the NPC Joanna a red tee-shirt, we can do:

```
const garment = erotica.createGarment("teeshirt_black", "Joanna", "red")
```

By default, the word "black" in the prototype is replaced by a color, which, if a string list, is picked at random. If color is omitted then a random color is picked from a default list for that garment (the "colors" attribute). That behavior can be modified for any garment with a `variFunc` attribute (currently only swimsuit_yellow_panel and teeshirt_black_with_logo), which takes the color, so could add logos or whatever.

The garment will be named from the NPC followed by an underscore followed by the prototype name with the color replaced, so for the above, that would be "Joanna_teeshirt_red". If there is no location or the location is not the player or an NPC that part is left off. A number may be appended to ensure the name is unique, as normal for clones.

Instead of a string for color, you can set a bunch of attributes in a dictionary.

```
const garment = erotica.createGarment("teeshirt_black", "Joanna", {color:"red", listAlias:'Tight red tee-shirt'})
```


### Outfit

You can give an NPC a whole outfit with `erotica.createOutfit`. It wants the name of the NPC and an array of items. Each member of the array should be the prototype and the color. You can also add a dictionary of attributes that will be given to the garment.

```
erotica.createOutfit('Joanna', [
    ['thong_black', 'black'],
    ['bra_black', 'black'],
    ['dress_split', {color:"red", listAlias:'Hot red dress'}],
    ['heels', 'black'],
])
```

### Swimwear

You can use the following functions to create random swimwear. To give swimwear to a character, say Joanna:

```
erotica.createSwimwear("Joanna")
```

The function will use "isFemale" to decide whether to give the character male of female swimwear. For added variation, try:

```
erotica.createSwimwear("Joanna", true)
```

This will give a chance of the character wearing something over the top, such as a tee-shirt.

If the gender of the character is not so simple, or you are creating swimwear for a location, not a character, use these:

```
erotica.createBikini("lounge")
erotica.createSwimwearF("lounge")         // 65% bikini, 35% swimsuit
erotica.createSwimwearF("Joanna", true)   // 65% bikini, 35% swimsuit; ca. 20% chance of tee-shirt/skirt/shorts too
erotica.createSwimwearM("lounge")
erotica.createSwimwearM("Clive", true)   // 15% chance of tee-shirt too
```

None of these functions return anything.


### Prototypes

Item with black in the name should support various colors.

```
- Footwear
boots_ankle
boots_calf
boots_thigh
heels
sandals
trainers
shoes
pumps

- Underwear
thong_black
thong_fuckme_black
thong_loveheart
panties_black
briefs_black
boxers_black
thong_black_m
thong_black_m_huge
bra_black
sports_bra
thick_tights_black
socks_black
stockings_black
fishnet_stockings
corset_black

- Casual wear
jacket_black
teeshirt_black
teeshirt_black_with_logo
teeshirt_slut_black
teeshirt_ripped
pullover_shirt_black
croptop_black
vesttop_black
blouse_black
shirt_black
skirt_floral
skirt_black
denim_skirt
mini_skirt
micro_skirt
daisy_dukes
jeans
ripped_jeans
leggings_black
pants_black

- Dresses
dress_strapless
dress_micro
dress_short
dress_side
dress_split
dress_long
dress_goth
dress_pvc_red
dress_mesh
dress_gauze
maid_outfit

- Swimwear
posing_pouch
shorts_black
briefs_black_m
swimsuit_black_scooped
thong_black_sw
swimsuit_black
swimsuit_yellow_panel
halter_black
bandeau_black
briefs_black_sw
sling_black
sling_red
halter_minimal_black
halter_us
briefs_us

- Leatherwear
leather_corset
leather_belt_skirt
leather_thong_m
leather_thong
leather_halter
leather_dress
leather_mini_skirt
leather_collar

- Miscellany...
thong_sequined
halter_leopard
catsuit
loin_cloth
belt_black
tassels
bowtie_black
tie_black
```

As an aside, you can get a list of current object in the game, which will include this lot, with:
```
for (const k of w) debugmsg(w[k].name])

