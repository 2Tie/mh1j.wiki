From startup, the crt0 clears ram then jumps to Start, where the metrowerks (overlay) and adx (audio, filesystem) libraries get set up.

YN is the first overlay loaded and ran, which sets up the IRX drivers and updates the PS2 kernel if needed, and then the DNAS_INS overlay is loaded to check for the presence of a network patch on the memory card (which is applied if present). Finally, the SELECT overlay is loaded which covers the boot screens, main menus, and character creation.

If the player chose to connect online, DNAS_INS handles the entirety of the DNAS server connection, then during the handoff to the game server it gets swapped to DNAS_NET, which handles all the game packets and some online features.

Lobby Select, Minegarde, and Kokoto are all handled by the LOBBY overlay, while the quests are handled by GAME.