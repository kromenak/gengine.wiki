Though GK3 was only ever released in English, there was some effort made to make the engine localizable. This page explains what would be involved in localizing the game to support a new language.

# Locale Prefixes
Each asset that is localized has a single letter prefixed to the asset to identify the language. For example "ESTRINGS.TXT" is the English localization of that asset.

Though the game only shipped with English (E), here's a reasonable idea of prefixes to use for common languages:
|Language|Prefix|
|--------|------|
|English |E     |
|French  |F     |
|Italian |I     |
|German  |G     |
|Spanish |S     |

# How to Add a New Localization
To localize the game, you would need to add variants of localized assets for the desired locale. For example, if there is an "ESTRINGS.TXT", and you want to make a French localization, you would need to create an "FSTRINGS.TXT" file that is modified to have French translations in it.

To enable the game to find the new files, you should put them in the `Assets` folder.

At runtime, the game needs to know which localization to use. One way to do this is to modify the `GK3.ini` file. In the future, an in-game options dropdown may be added.

# Assets to Localize
Here is a list of known assets that would require localization. One way to go about localizing the game is to extract the English versions of these assets (using the `Extract` console command in either G-Engine or the original GK3), modify them to be localized, and then put copies in the Assets folder.

* ESTRINGS.TXT
* ESIDNEY.TXT
* ESIDNEYEMAIL.TXT
* All *.YAK files (this is the big one that would take a lot of time).

These assets seem like they *should* be localized, but aren't. However, logic could be added to enable these to be localized in non-English languages.
* KEYBOARD.TXT
* SIDSEARCH.TXT
* All *.HTML files