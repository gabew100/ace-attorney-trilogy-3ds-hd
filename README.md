# Ace Attorney Trilogy 3DS HD for Azahar

Play **Phoenix Wright: Ace Attorney Trilogy** with sharper artwork and dialogue text while keeping the **3DS dual-screen layout and touch controls**. This unofficial HD pack is for the **US Nintendo 3DS release running in Azahar**, especially on dual-screen handhelds like the AYN Thor. If you already play the Steam edition and don't want the 3DS layout, you don't need this mod.

### What changes

- HD artwork based on the Steam Enhanced pack, with 25 visual fixes integrated. These include fixes for Maya's eye, Desirée's accented **é**, a white border in the detention room, and a seam in Pearl's crying animation.
- The original cases, gameplay, and dual-screen interface stay the same. This isn't a PC port or a standalone game and doesn't include a ROM or saves.

**What you need:** Azahar, your own copy of the US 3DS game (title ID `0004000000138F00`), and both ZIPs from [v1.0.0](../../releases/tag/v1.0.0).

## Install the full pack

For a fresh install or an upgrade to v1.0.0, download **both** `AAT-3DS-HD-Full-Part-1-of-2.zip` and `AAT-3DS-HD-Full-Part-2-of-2.zip` from [the release](../../releases/tag/v1.0.0). They're ordinary ZIPs: extract both to the same place; don't join them first. The two files are split to fit GitHub's release-file limit. Check the SHA-256 values in [FULL-PACK-SHA256.json](../../releases/download/v1.0.0/FULL-PACK-SHA256.json).

1. Close the game and Azahar. Locate your configured Azahar user folder.
2. Back up any existing `load/textures/0004000000138F00` and `load/mods/0004000000138F00` directories outside `load`. Move the originals out before a fresh install so older texture overrides cannot conflict.
3. Extract both ZIPs into that same Azahar user folder. Merge their `load` directories. In the result, `load/textures/0004000000138F00/pack.json` and `load/mods/0004000000138F00/exefs/code.ips` should be directly below the user folder.
4. Enable custom textures. Start with texture preloading off. Launch the game and check a dialogue scene and the Court Record.

To revert, close Azahar, remove only the two title-specific directories installed above, and restore your backups. Saves are outside `load`.

## Smaller update for existing installations

The separate **Thor visual fixes preview** draft is only for people who already installed the full Steam HD 0.4.0 preview. With Azahar closed and your texture directory backed up, extract that ZIP into the user folder and overwrite only the included texture files. You don't need this overlay if you've installed both new full-pack ZIPs.

The update includes R13 Maya, Gumshoe and facial repairs, the follow-up Maya eye-box fix, and fixes for the detention-room border, Desirée's dialogue accent, and the seam in Pearl's crying animation. The experimental gray-text contrast change isn't included. See [manifest.json](manifest.json) for individual overlay hashes.

## Verification and credits

The complete bundle was checked for readable ZIP entries, all 25 source texture hashes, and the expected unchanged runtime mods. The bundled build has not received a fresh in-game playthrough on the Thor.

Based on local HD work built on [Akoi89's Ace Attorney Trilogy 3DS: Steam Enhanced](https://github.com/Akoi89/aat-3ds-steam-enhanced). Ace Attorney and the original artwork belong to Capcom. Not affiliated with Capcom or Azahar.

The private release assets contain modified game artwork and a modified game resource archive. Review redistribution rights and the actual assets before making a release public. No game ROM, saves, device files, or account information are included.

