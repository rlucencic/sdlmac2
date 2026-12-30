# sdlmac2 to-do

## Roadmap (2026-12-30)

- [ ] Calibrate `CPU_SCALE` against real LC and Mac II Speedometer benchmarks.
- [ ] Test 24-bit Millions of Colours with MODE32 on Mac II.
- [ ] Add 68851 PMMU support (for Mac II virtual memory / A/UX).
- [x] Add LocalTalk / Ethernet NuBus card. (Done 2026-12-30: SCC Channel B SDLC LocalTalk over UDP `127.0.0.1:2336` (`MAC2_LT_PORT`/`MAC2_LT_PEER`) and DP8390/NS8390 NuBus Ethernet card in slot `$A` backed by `usernet` in `esp32mac2/chips.c` + `ii.c` and `sdlmac2`.)
