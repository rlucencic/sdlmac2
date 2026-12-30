# sdlmac2 to-do

## Roadmap (2026-12-30)

- [x] Calibrate `CPU_SCALE` against real LC and Mac II Speedometer benchmarks. (Done 2026-12-30: split into `CPU_SCALE_LC = 512` (16-bit bus, Speedometer ~2.5) and `CPU_SCALE_II = 352` (32-bit bus, Speedometer ~3.7, 1.45× LC) in `esp32mac2/mac.c`.)
- [x] Test 24-bit Millions of Colours with MODE32 on Mac II. (Done 2026-12-30: verified Mac II + 68851 PMMU boots System 7.5.5 cleanly in 32-bit space (`PC $40803746`, `Ticks` advancing, 0 errors), audited `jmfb.c` 24-bit packed-RGB `$F9000000` aperture + RGB565 renderer, and updated `sdlmac2` Mac II monitor labels.)
- [x] Add 68851 PMMU support (for Mac II virtual memory / A/UX). (Done 2026-12-30: added `M68K_PMMU` + `m68k_set_pmmu()` in `esp32emu/musashi`, wired Mac II `pmmu` config bypassing HMMU 24-bit translation in `esp32mac2/ii.c` + `mac.c`, and added `MMU` (`HMMU` / `68851 PMMU`) setup choice in `sdlmac2`.)
- [x] Add LocalTalk / Ethernet NuBus card. (Done 2026-12-30: SCC Channel B SDLC LocalTalk over UDP `127.0.0.1:2336` (`MAC2_LT_PORT`/`MAC2_LT_PEER`) and DP8390/NS8390 NuBus Ethernet card in slot `$A` backed by `usernet` in `esp32mac2/chips.c` + `ii.c` and `sdlmac2`.)
