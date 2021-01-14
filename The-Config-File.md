# NOTE: This represents the config of the latest plugin version (currently v1.3b). You may be missing lines/features if you are on an older plugin version.

## The reload message
### reload-message
 - This is the text that pops up in chat after the plugin has reloaded.
 - The parameter "reload-message" accepts a string with mc color codes (&a&l)
 - Default: "&a&lReloaded Skyla's Potion Disabler!"

## Brewing options
### enabled
 - This boolean value decides whether brewing stand refueling is enabled
 - Must be set to either "true" or "false"
 - Default: false

## Splash potion options
### enabled
 - A boolean that enables/disables splash (must be true/false)
 - Default: false
### delete-item
 - A boolean that decides whether delete the item after attempted use (must be true/false)
 - Default: false
### disable-dispensers
 - A boolean that enables/disables splash potion usage in dispensers (must be true/false)
 - Default: true
### disable-weakness
 - A boolean that enables/disables splash potions of weakness specifically (must be 
 - true/false)
 - Set this to false if you want your players to cure zombie villagers
 - Default: false
### deny-use-messages
- A list of strings that randomly display when you try and use a splash potion (You can add as many as you want!)
- Format:
 - "- [your text here]"
- Defaults:
 - "Splash potions are disabled!"
 - "You can't do that!"
### item-deletion-message
- The message that displays if the item is deleted on attempted use
- Default: "They are gone..."
- Note: this parameter can only be one message (unlike the deny use messages)

## Lingering potion options
### enabled
 - A boolean that enables/disables lingering (must be true/false)
 - Default: false
### delete-item
 - A boolean that decides whether delete the item after attempted use (must be true/false)
 - Default: false
### disable-dispensers
 - A boolean that enables/disables lingering potion usage in dispensers (must be true/false)
 - Default: true
### deny-use-messages
- A list of strings that randomly display when you try and use a splash potion (You can add as many as you want!)
- Format:
 - "- [your text here]"
- Defaults:
 - "Lingering potions are disabled!"
 - "You can't do that!"
### item-deletion-message
- The message that displays if the item is deleted on attempted use
- Default: "They are gone..."
- Note: this parameter can only be one message (unlike the deny use messages)

## Drinkable potion options
###
