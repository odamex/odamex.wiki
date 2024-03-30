# DeHackEd

Odamex supports DeHackEd patches, as well as modern extensions such as BEX, DEHEXTRA, and MBF21.

DeHackEd was originally the name of an editor that generated patches that would modify the behavior of the original Doom. Today, the term “DeHackEd” is more commonly used to refer to the patches themselves. Traditionally, DeHackEd patches were loaded along with custom WAD files. However, modern wads typically include the DeHackEd lump, named "DEHACKED", as part of the wad file. Odamex supports both methods.

The Odamex Team recommends the following tools for creating and editing DeHackEd files:
* [WhackEd4](https://www.teamhellspawn.com/exl/whacked4/) for editing DeHackEd files
* DecoHack, as part of [DoomTools](https://mtrop.github.io/DoomTools/) suite, to write DeHackEd files as a scriptable DECORATE-like file

# BEX

The BEX format is an extension standard for DeHackEd patches introduced by the Boom source port. The main advantages of the BEX format are the ability to give actions to frames that had no action in the original Doom EXE, and strings are not limited in length to that of the original message, a limit imposed by the way DeHackEd originally patched the executable file. BEX introduces friendly mnemonics to help make changing a thing's bits and state actions more intuitive, and also allows the user to specify a custom par time for their maps.

Read more about [BEX](https://doomwiki.org/wiki/BEX) at doomwiki.org.

More information regarding BEX can be found via [Enjay’s DeHackEd information and tutorials](https://aspectsweb.co.uk/dehacked/bex01.html) page.

# DEHEXTRA

DEHEXTRA, also known as DeHackEd Extended or DeHackEd Extra, is an extension for DeHackEd patches. It provides a significant increase in the number of things and sprites that can be utilized, in addition to the inclusion of 2,910 new states or codepointers. These can be utilized for new map object types, new non-replacing monsters and decorations, or to add additional frames to existing things for smoother animations.

Odamex version 10.0.0 and later supports DEHEXTRA.

Read more about [DEHEXTRA](https://doomwiki.org/wiki/DEHEXTRA) at doomwiki.org.

# MBF21 Extensions

The [MBF21 specification](https://github.com/kraflab/mbf21) adds new DeHackEd codepointers, with up to 8 customizable args. This allows modders to feature custom weapons and monsters easily.

Odamex version 10.0.0 and later supports MBF21.

Read more about [MBF21](https://doomwiki.org/wiki/MBF21) at doomwiki.org.