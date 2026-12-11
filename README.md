# Git patches for muse-gadget-sdk for HK Chinese support

1. Git clone muse-gadget-sdk repo
2. Copy a patch by commit SHA, e.g. be0773ab.diff, into the muse-gadget-sdk repo.
3. `git apply <patch file>`.
4. Re-generate the embedded font - `cd esp32/ && sh tools/muse/gen_cjk_noto_font.sh`
5. Enable CJK support with `idf.py menuconfig`, i.e., `CONFIG_MUSE_CJK_FONT=y` and `CONFIG_MUSE_CJK_FONT_NOTO=y`.
6. Build and Flash with `tools/muse/board.sh`.
