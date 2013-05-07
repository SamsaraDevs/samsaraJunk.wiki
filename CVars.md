Sometimes people like certain settings over another. Sometimes people want a pretty vanilla experience, other times they wanna go balls-out crazy. After TerminusEst13 discovered the magic of archivecvar and consolecommand, he started making all sorts of cvars. After ijon joined, the number of cvars shot up dramatically.

Basically what we're saying is that we're giant cvar whores.

#Serverside

**samsara\_banjetpack**: Since Duke's jetpack can very easily break maps, there's a CVar to disable them. Set to 1 to disable jetpacks, replacing them with 8x boot damage.<br />
**samsara\_banwolfmove**: Because people bitched about Wolfenstein movement being too hard to deal with, there's a CVar to disable it. Set to 1 to make Blazko's feet as icy as everyone else's.<br />
**samsara\_nocustomgravity**: Similar story with SO's and Ranger's lower gravity. Set to 1 to un-floatify them.<br />
**samsara\_jumpmod**: Hexen should have this value set to 9 (it needs it), and Strife should have it set to -8 (otherwise maps can be broken via jumping). Everything else should have it at 0. Or maybe you could go 100 and sv\_gravity 100 to go full retard.<br />
**samsara\_permault**: Determines whether slot 7 pickups respect sv\_weaponstay or not.<br />
**samsara\_lmsult**: Determines whether you get your slot 7 in LMS.<br />
**samsara\_lmslife**: Changes how much health and armor you spawn with in LMS. Setting it to 0 gives you 100 health only. 1 gives 100 health and 100 armor, 2 gives 200 health and armor, and so on, up to 5.<br />
**samsara\_peoplediewhentheyarekilled**: You die. You explode. A value of 1 makes a 512 damage, 384 radius explosions; 2 makes 1024/768 explosions; 3 makes 8192/2048 explosions. Defaults to 0.<br />
**samsara\_armormode**: If at 0, normal armor spawns. If at 1, Quake-style armor spawns instead. Defaults to 0.<br />
**samsara\_chainsawstart**: If at 1, you get your Slot 1 on spawn. If at 2, it also comes with full ammo. Defaults to 0.<br />
**samsara\_uniquestart**: If at 1, you get a unique on enter, If at 2, you get all your uniques at enter. If at 3, you get a unique on all spawns. If at 4, you get all your uniques on all spawns. Defaults to 0.<br />
**samsara\_punchdrunk**: If at 1, all your non-fist weapons are stripped on enter. If at 2, all your non-fist weapons are stripped whenever you spawn. Defaults to 0.<br />
**samsara\_nohealthcap**: As the name suggests, this removes the 100/200 health cap on characters, allowing them to max out their health as high as they want. Useful for slaughtermaps, or just for a little extra lastability. Note that Corvus'/Parias' health inventory items are not carryable anymore in this mode, for obvious reasons.<br />
**samsara\_nomonologues**: Don't wanna wade through a giant paragraph, just wanna meet the boss and kick ass? Switch this to 1, and there'll be no more boss yammerings.

#Clientside

**samsara\_cl\_printpickup**: In case you liked the old behaviour, setting this 1 causes pickup messages to be Print'd, rather than Log'd.<br />
**samsara\_cl\_expparticles**: Controls how many particles Ranger's exposives spew out. 0 means "use default". Use a negative number to disable them altogether.<br />
**samsara\_cl\_norecoil**: Controls whether Ranger's weapons recoil.<br />
**samsara\_cl\_sinerecoil**: Controls whether Ranger's downward recoil movement uses a sine wave, rather than a parabola.<br />
**samsara\_cl\_weaponhud**: Controls whether the weapon bar at the top of your screen appears. Defaults to 1.<br />
**samsara\_cl\_vanilladoom**: If set to 1, disables the smoother weapon animations for Doomguy.<br />
**samsara\_cl\_wolfmove**: If set to 1, enables classic movement on B.J. and any addon characters that use his movement style.<br />
