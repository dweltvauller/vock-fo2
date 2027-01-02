# Changelog

## WIP
- Louise (Redding): partially delivered
- Big Jesus Mordino (New Reno): lip-sync

## v1.16
- Now requires RPU 2.4.35 (v1.0 to v1.15 are for RPU 2.4.34)
- Added voices: Aldo (Klamath), Doc Jones (Vault 15), Chip (San Francisco), Painless Doc Johnson (Redding), Sheila (The Den), Quartermaster (Navarro), Vice President Bird (Enclave Oil Rig), Rose (Modoc), Great Ananias (The Den)
- Added holodisk narration: Military Base Level 2 (Military Base), Word List (Enclave Oil Rig), Sierra Depot Experimental Log, Sierra Depot Medical Log (Sierra Army Depot)
- Talking-head fixes: Sheila, Vice President Bird, Rebecca Dyer, Painless Doc Johnson, Badger, Merk, Louise, Zeke (see [TALKING_HEADS_FIXES.md](TALKING_HEADS_FIXES.md))
- The Sacred Head's talking head is now seen from below, looking up at it (new camera, picked on Discord)
- THAT fixes: Sergeant Cat Jules, Abbey Merchant (see [THAT_FIXES.md](THAT_FIXES.md))
- Valerie (Vault City) no longer holds a wrench in her talking head before you bring her the wrench and multi-tool; she has it from the next talk on
- Fixed clicks, bumps and robotic-sounding moments in over 200 voiced lines. The ACM encoder overloaded on loud peaks and added short clicks that were not in the recordings; those lines are re-encoded without them
- Added short silence and fades to over 150 lines that started or stopped too abruptly (mostly Skeeter, Keith, Jenny and Paul), which also removes a small tick at the start of some of them; lip-sync is shifted to match
- Updated all scripts and dialogue to RPU 2.4.35, including its fixes. Chad (Broken Hills) can now surrender and confess after the fight at the caravan center, with his voice
- Fixed Chad standing still instead of attacking after you accuse him (RPU script bug, [#425](https://github.com/BGforgeNet/Fallout2_Restoration_Project/pull/425)); his shout for help is now voiced
- Fixed Chad (Broken Hills) having no voice when he catches you in his house
- Fixed a crash in RPU 2.4.35 when asking Happy Harry (Vault City) for the village guns (RPU script bug, [#424](https://github.com/BGforgeNet/Fallout2_Restoration_Project/pull/424))
- Fixed the Brain (Gecko) repeating another character's last line if you took his talisman before he told you about the reactor part (RPU script bug, [#427](https://github.com/BGforgeNet/Fallout2_Restoration_Project/pull/427))
- Fixed Darlin' Nikki (New Reno) treating players with no family as rivals, so her porn star, prizefighter and generic greetings never played, and floating "Error" at female porn stars (RPU script bugs, [#418](https://github.com/BGforgeNet/Fallout2_Restoration_Project/pull/418), [#422](https://github.com/BGforgeNet/Fallout2_Restoration_Project/pull/422))
- Fixed Lil' Jesus Mordino (New Reno) saying only the first half of eight floats, and saying nothing when a male porn star sneaks past him (RPU script bugs, [#419](https://github.com/BGforgeNet/Fallout2_Restoration_Project/pull/419))
- Fixed Mynoc (Arroyo) going back to "the bridge guard" after your second talk instead of keeping his name (RPU script bug, [#421](https://github.com/BGforgeNet/Fallout2_Restoration_Project/pull/421))
- Party members you can't see no longer cheer at the Cat's Paw (Goris on his way back to Vault 13 used to float a "*Grunt*" over an empty spot)
- Fixed Sergeant Cat Jules floating "Error" when he has a broken limb (RPU script bug, [#413](https://github.com/BGforgeNet/Fallout2_Restoration_Project/pull/413))
- Fixed Merk offering the Dr. Henry papers job again on the NCR Council map, moving you outside and reopening the finished quest (RPU script bug, [#415](https://github.com/BGforgeNet/Fallout2_Restoration_Project/pull/415))
- Added Portuguese, and updated the other eight translations to RPU 2.4.35
- Voices now play in every language for the lines that were missing them, mostly in German and Spanish and for the THAT characters
- About 450 lines per language that used to show in English, or as "Error" on older versions of Fallout 2 CE, are now translated

## v1.15
- Added voices: Don (Slaver Camp), Private Dobbs (Sierra Army Depot), Merk (NCR), Sergeant Granite (Enclave Oil Rig), Badger (San Francisco), Marjorie Reed (New Reno), Happy Harry (Vault City), Darion (Vault 15), Doc Holliday (Broken Hills), Frankie (The Den)
- Added holodisk narration: Westin's holodisk (NCR)
- Fixed voice audio being slightly out of phase in all voiced lines (re-encoded every ACM)
- New `vock-fo2.ini` (goes in the `mods` folder): set `PostEndgameFloats=0` under `[Additions]` to turn off the non-vanilla post-endgame easter-egg floats from Arthur, Skeeter, Vegeir, Happy Harry, Sergeant Granite and Frankie, or change how often they play with `PostEndgameSeconds`
- Post-endgame floats from Arthur, Skeeter and Vegeir now play whenever you are close to them, even while sneaking or standing behind them
- Darion now greets you with a different taunt for neutral and bad karma (new lines by C. Jared Castor); set `DarionKarmaLines=0` under `[Additions]` in `vock-fo2.ini` to keep the original line for every karma
- The Sacred Head (special encounter) now talks in the dialogue window with its own talking head, rendered from medicaledical's 3D model, instead of floating text; set `SacredHead=0` under `[Additions]` in `vock-fo2.ini` to keep the RPU floats
- Fixed the Sacred Head never saying "DIE!" when you try to steal from it (RPU script bug, [#426](https://github.com/BGforgeNet/Fallout2_Restoration_Project/pull/426))
- Kurisu, King Arthur, Amanda and Old Joe now show the night wasteland background when talked to at night (19:00-05:59), like the other outdoor talking heads
- Talking-head fixes: Francis, AHS-9, Jenny, Big Jesus Mordino, Valerie, Lao Chou, Tyler, Merk, Badger, Frankie (see [TALKING_HEADS_FIXES.md](TALKING_HEADS_FIXES.md))
- THAT fixes: Louis Salvatore, Stuart Little, Matthew, Dragon, Stark (see [THAT_FIXES.md](THAT_FIXES.md))

## v1.14
- Added voices: Peterson (Abbey), Joseph (Vault 13), Krom (Umbra Tribe), Zaius (Broken Hills), Flick (The Den), Rebecca Dyer (The Den)
- Fixed Francis audio track crossover bug
- Removed AI voices: Morlis (Arroyo), Sally Dunton (Klamath), Bridgekeeper (Special Encounter), per community poll
- THAT fixes: Miss Kitty (see [THAT_FIXES.md](THAT_FIXES.md))
- Talking-head fixes: Ardin Buckner, Big Jesus Mordino, John Bishop, Miss Kitty, Merk, Doctor Schreber, Gruthar, Francis, T-Ray, Arthur Pendragon, Frank Horrigan, Sajag (see [TALKING_HEADS_FIXES.md](TALKING_HEADS_FIXES.md))
- Fixed Sheriff Dumont (NCR) never praising the player for talking Officer Jack into surrendering (RPU script bug, [#395](https://github.com/BGforgeNet/Fallout2_Restoration_Project/pull/395))

## v1.13
- Added voices: Ann (Vault City), Tubby (The Den), Chuck & Buck Dunton (Klamath), Vortis (NCR)

## v1.12
- Added voices: Hank (Gecko), Chrissy (Broken Hills), Old Joe (Vault City), Arthur Pendragon (Special Encounter), Vegeir (Ghost Farm)
- Fixed Kaga sometimes not starting the Talking Head menu or spawning too far away for combat

## v1.11
- Added voices: Lydia (Vault City), Francis (Broken Hills)
- Fixed Talking Head bugs related to Don and Kurisu (head was not displayed)

## v1.10
- Fixed several bugs related to text concatenation and audio misplacement

## v1.9
- Added voices: Chad (Broken Hills), Christopher Wright (New Reno)

## v1.8
- Added voices: Skeeter (Gecko)

## v1.7
- Added voices: Torr Buckner (Klamath), Keith Wright (New Reno), Brother Paul (Abbey)

## v1.6
- Added voices: Kaga (Special Encounter), Zomak (Gecko), Eric (Broken Hills)

## v1.5
- Multilanguage support (resolved)

## v1.4
- Multilanguage support (not working, see v1.5)

## v1.3
- Added voice: Jenny (Klamath)
- VOCK script updated for better lip-sync quality

## v1.2
- Fixed Morlis line where it calls the PC name (skips name)
- Some RPU lines were missing, I was using vanilla msg files

## v1.1
- Added voices for float messages (some aren't working, this is an engine problem)
- Updated phonemes to produce better quality mouth movements
- Added AI voice: Arthur Pendragon (Special Encounter)

## v1.0
- Added AI voices: Morlis (Arroyo), Sally Dunton (Klamath), Bridgekeeper (Special Encounter)

---

*For full cast and contributor links, see [CREDITS.md](CREDITS.md).*

*For the fixes vock-fo2 makes to the THAT voices, see [THAT_FIXES.md](THAT_FIXES.md).*

*For the fixes vock-fo2 makes to the Talking Heads portraits, see [TALKING_HEADS_FIXES.md](TALKING_HEADS_FIXES.md).*
