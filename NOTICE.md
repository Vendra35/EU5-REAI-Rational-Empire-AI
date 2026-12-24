# Notice: what the MIT License does not cover

Europa Universalis V is a game by Paradox Interactive. This mod is made with the
game's modding support, and some of its files are copies of the game's own files,
or are written from them, so that the mod can change one object of the game or keep
the game's own behaviour beside its changes. Those copies, and every part of any file
that comes from the game's files, belong to Paradox Interactive. They are NOT
licensed under the MIT License in `LICENSE`; they are here only so that the mod
works as a mod of the game. The MIT License covers the author's own work.

Files that are largely copies of the game's own files, or of parts of them (found by
comparing every line against the installed game, version 1.4):

- `in_game/common/international_organizations/zz_REAI_independence_movement.txt` (the game's independence movement, with one clause added)
- `in_game/common/generic_actions/zz_REAI_parliament_addon.txt`
- `in_game/common/generic_actions/REAI_papal_claim.txt`
- `in_game/common/casus_belli/REAI_papal_claim.txt`
- `in_game/events/DHE/00_REAI_flavor_*.txt` (the game's own historical events, each with REAI's change)
- `in_game/common/hegemons/*.txt` (the game's five hegemonies, and REAI's twenty regional ones written from their bodies)
- `in_game/common/casus_belli/hegemon.txt`
- `in_game/gui/diplomacy_lateralview.gui` (the game's diplomacy panel, with its hegemony rows changed)
- `in_game/common/script_values/REAI_hegemony_values.txt`
- `in_game/common/scripted_triggers/REAI_hegemony_triggers.txt`
- `main_menu/gfx/interface/hegemony/reai_*.dds` (the game's five hegemony icons under the names of the regional titles)

Other files hold some lines of the game's own as well. Whatever in any file comes
from the game is Paradox Interactive's, whether or not the file is listed above.

## Images

The images in this repository (`.dds`, `.png`) are not covered by the MIT License
either. Some were made with AI image tools, and the source of others is not
recorded; they are here only for the mod's own use.

## Another author's work

The clause REAI adds to `in_game/common/international_organizations/zz_REAI_independence_movement.txt` (an independent country joins a subject's independence movement only with antagonism above 50 towards its overlord) is the rule of the Workshop mod 'Fix the Endless Independence War' (https://steamcommunity.com/sharedfiles/filedetails/?id=3672842038), as the file's own header says, applied to the current game's body.
