## Introduction
One of the most common suggestions for EternalTags is to implement redeemable tags for players to use and redistribute throughout the plugin. Although this is a very good suggestion, it's been intentionally avoided so the plugin isn't bloated. The primary functionality is  to handle the equipping/removing of tags. Displaying and Redeeming tags is reliant on other plugins.

Here I have compiled a list of Plugins which can be used to give players redeemable tags.

### Vouchers (Oribuin)
https://github.com/Oribuin/Vouchers/wiki

This is the **personal recommendation** which was designed with EternalTags in mind, the plugin has a good amount of flexibility with how it can be used and has a very similar syntax to [DeluxeMenus](https://www.spigotmc.org/resources/deluxemenus.11734/), Additionally, the first time installation comes with Example Files to show how it can be used

**Create a file within the /vouchers/ folder and add this anywhere in the file. Change as neccessary**
```yml
eternaltags-smiley:
  item:
    material: NAME_TAG
    name: '&f&l<#FFD700^-^&f&l>'
    lore:
      - ' &7| &fRight click to unlock'
      - ' &7| &fthe &eSmiley &ftag!'
      - ''
    amount: 1
    glow: true
  deny-commands:
    - '[message] &cYou already have this tag unlocked.'
  requirements:
    hasnt-unlocked:
      type: '!permission'
      input: 'eternaltags.tags.smiley_face'
  commands:
    - '[console] lp user %player_name% permission set eternaltags.tags.smiley_face true'
    - '[console] tags set %player_name% smiley_face'
```

### RoseLoot
https://www.spigotmc.org/resources/roseloot.101979/

This is a premium plugin which is incredibly useful at creating vouchers while also providing a plethora of functionality outside of vouchers (Adding custom drops to any loot table in minecraft), With these additional features you can create a much more advanced system within redeemable vouchers. Add weather, world or biome conditions for everything.

The cost for this is the premium price and a higher level of complexity with configuration, luckily, the support team for the plugin are very good at handling whatever issues you have.
```yml
todo :3333
```


