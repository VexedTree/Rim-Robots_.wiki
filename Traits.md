There are currently only two traits added by the mod, but they carry complex social networks and exceptions depending on the other pawns traits, how many bionics the pawn has, who is considered "notFlesh", etc.

The traits check `compatibility > isFlesh` and determine if a pawn is mechanical or biological depending on if the value returns true or false, `compatibility` is used by HAR, so any HAR race that has it and outlines `isFlesh = false` will be automatically considered mechanical to the traits.
If the line is not defined by the modder it defaults to `true`.

There is no Automatonophile trait; instead, Body Modder acts as such with a simple social boost towards robot pawns.

**The following describes all the interactions**:

--------------------------------->

**Anthropophobia**: Hatred / "love" of all biological humanlike pawns. Any pawn with this trait will have a -25 social malice against pawns that are defined as `isFlesh = true`. 

**Automatonophobia**: Hatred of all mechanical humanlike pawns. Any pawn with this trait will have a -25 social malice against pawns that are defined as `isFlesh = false`. 

--------------------------------->

**Anthropophobe v. Anthropophile**: If you have robots with these two traits they will aptly hate each other, with a median -20 malice against one another.

**Anthropophobe v. ghost-in-a-shell**: Anthropophobes will lose their hatred towards a biological pawn if the pawn has 12+ implants, and the pawn vice versa.

--------------------------------->

**Transhumanists**: Transhumanists will have a +25 social bonus towards robots, and robots will like transhumanists in return with a +15 social bonus.

**Transhumanist v. Anthropophobe**: Transhumanists will not hate Anthropophobes, but Anthropophobes will still hate transhumanists until they can achieve their synthetic form. 

**Transhumanist Automatonophobe**: Transhumanists can very rarely spawn with the Automatonophobe trait, this will nullify the social bonus towards robots.