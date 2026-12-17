# Ace Attorney Trilogy 3DS HD

Unofficial Azahar texture overlay for the US Nintendo 3DS release of Phoenix Wright: Ace Attorney Trilogy (title ID `0004000000138F00`). This is an update for the existing **Steam HD 0.4.0 preview**, not a standalone HD pack or a playable game.

The private preview updates 25 textures: R13 Maya, Gumshoe and facial repairs; the follow-up Maya eye-box fix; and the detention-room border, Desirée dialogue accent and Pearl crying-seam fixes. The experimental gray-text contrast tweak is not included.

## Install

1. Confirm the existing Steam HD 0.4.0 preview is installed for the US 3DS title. Use your own copy of the game.
2. Close Azahar and back up the title-specific `load/textures/0004000000138F00` directory outside `load`.
3. Extract the overlay ZIP into Azahar's configured user folder so the archive's `load` merges with the existing one. Replace only the files in the ZIP; keep all other HD pack files.
4. Leave custom textures enabled and reopen the game. To revert, close Azahar and restore the backed-up textures. The overlay does not contain or touch saves or settings.

## Verification and credits

The combined archive was checked against its source overlays; hashes are in [manifest.json](manifest.json). The component files were verified after installation on Thor, but the combined ZIP has not been replayed through every affected scene.

Based on local HD work built on [Akoi89's Ace Attorney Trilogy 3DS: Steam Enhanced](https://github.com/Akoi89/aat-3ds-steam-enhanced). Ace Attorney and the original artwork belong to Capcom. Not affiliated with Capcom or Azahar.

The repository tracks documentation and checksums, not game dumps, saves, executables or the full HD preview. The draft ZIP contains modified textures derived from game artwork. Review redistribution rights before making the draft or repository public.

