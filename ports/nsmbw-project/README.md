# mkwcat/nsmbw-project changes (the "mkwchars" mod build)

`extra-characters/` is a `git format-patch` series (20 patches, source only) on top of
[mkwcat/nsmbw-project](https://github.com/mkwcat/nsmbw-project) commit `fc2af9d`
("daCastleKokoopaDemo2nd_c: Expand for 8 players"). It adds the extra playable characters
(Sonic, Shadow, Rayman, Wario, Waluigi, Rosalina, Daisy, Toadsworth, Toadella) as skins on the 8
player types, their icons, voices and save slots, and the 27 MB US archive heap in
`riivolution/mkwcat-nsmbw.xml`. Design notes: `d_static/d_player_model/d_extra_chara.h`.

Not in the repo (bring your own, never commit): the character packs' models, textures and sound banks
(`assets/Object/Ex*.arc/`, `assets/ExChara/`, `assets/Sound/*_DS.*`, `*_RS.*`), the built arc and
`ports/wiicompiled/mod_builds/`.

## Build (any OS)

1. Source:

       git clone https://github.com/mkwcat/nsmbw-project third_party/nsmbw-project
       cd third_party/nsmbw-project
       git checkout -b extra-characters fc2af9d
       git am ../../ports/nsmbw-project/extra-characters/*.patch

2. Put the pack assets under `assets/` as listed above (copy them from the Mac checkout).
3. Build the mod with mkwcat's clang fork (`tools/clang/`), as nsmbw-project's own README says.
   The result is the `mkwcat-nsmbw` Riivolution folder (XML + `mkwcat-nsmbw.arc`).
4. Bake it into a recomp build, from this repo with `third_party/NSMBWiicompiled` prepared from
   `ports/wiicompiled/upstream-macos-us.patch`:

       python3 -I tools/mod_build.py <path to the mkwcat-nsmbw folder> --name mkwchars

   then configure and build NSMBWiicompiled as for any mod build (docs/mods.md, section 6c).
   The exe and the arc must always ship together: mod_build bakes the arc's layout into the exe.

Mac reference build: online build tag "mod mkwchars", nsmbw-project at `31eb853` (patch 0020).
Windows: not built or tested yet.
