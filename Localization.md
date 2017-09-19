# **Localization**

If you would like to help with localization then here is the information you'll need.

### [Rupee Replacer Localization Files](https://github.com/trigger-death/TerrariaRupeeReplacer/tree/master/TerrariaRupeeReplacer/Resources/Content/Localizations) | [About Terraria Localization Files](https://github.com/trigger-death/TerrariaLocalizationPacker/wiki/About-Localization-Files)

## Goal

The goal of the localization files is to replace every instance or use of the word 'coin' where necessary. This also extends to mentioning 'copper', 'silver', 'gold', and 'platinum' when talking about coins.

**[Terraria.Localization.Content.en-US.RupeeReplacer.json](https://github.com/trigger-death/TerrariaRupeeReplacer/blob/master/TerrariaRupeeReplacer/Resources/Content/Localizations/Terraria.Localization.Content.en-US.RupeeReplacer.json?ts=4)** is the main file that others should be based off of. Note, some translations may have different dialog that mentions coins not present in the English translation. Although the English translations make use of `{$Rupee._}` macros inplace of all uses of the word rupee, it is not relevant to do so in other translations, especially if the currently defined macros for 'rupee' do not fit the grammar of the sentence.

## Color Macros
Although these macros are not defined in the current translation files. They are defined in code upon loading <u>RupeeConfig.xml</u>. These macros are directly copied from the rupee color macros in `RupeeColors`.

Macro|Output
:-|:-
`{$Rupee.Copper}`|Uppercase copper rupee color
`{$Rupee.Silver}`|Uppercase silver rupee color
`{$Rupee.Gold}`|Uppercase gold rupee color
`{$Rupee.Platinum}`|Uppercase platinum rupee color
`{$Rupee.copper}`|Lowercase copper rupee color
`{$Rupee.silver}`|Lowercase silver rupee color
`{$Rupee.gold}`|Lowercase gold rupee color
`{$Rupee.platinum}`|Lowercase platinum rupee color

### More Grammar Options

If you believe there is a need for another grammar macro for colors for your language then please include that when presenting changes to localization. These macros can be programmed in afterwards.

## Submitting Corrections

Corrections can be submitted here on GitHub, or on the [Terraria Forums post](https://forums.terraria.org/index.php?threads/rupee-replacer-change-coins-into-rupees-vanilla-tmodloader.61916/).