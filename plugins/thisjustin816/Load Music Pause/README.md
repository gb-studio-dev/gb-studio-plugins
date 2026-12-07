# Load Music Pause

Loading a saved game can cause a kernel panic when a music timer interrupt runs while GB Studio restores the song's ROM bank and track pointer. The interrupt can read the saved bank with the old pointer and read the wrong music data. [GB Studio issue #1694](https://github.com/chrismaltby/gb-studio/issues/1694)

The plugin pauses music updates while the engine restores the save. A successful load restarts the saved track or leaves music stopped, as recorded in the save. A failed load restores the pre-load pause flag. Existing saves remain compatible. The fix builds on [Joel J Games' write-up for GB Studio 4.1.3](https://joelj.itch.io/fall-from-space/devlog/1595517/gb-studio-kernel-panic-on-load-fix-hardware-emulator).

## Stop Music workaround

Without the plugin, put Stop Music before every Save Data and Load Data event, followed by Play Music. This works only when every save and load is bracketed. A save created while music played still restores a live track, and bracketing the events restarts the song at every save.

## Compatibility

Use this plugin with GB Studio 4.3.x only. It replaces the entire `engine/src/core/load_save.c` file and conflicts with other plugins that replace that file.
