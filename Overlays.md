# Overlay header?
For most of the ROM, there are apparently segments' headers describing their VRAM mapping, size, number, and internal name.

Their current ImHex pattern is as follows
```c++
struct SegmentHeader {
    type::Magic<"MWo2"> signature;
    be u32 segmentNumber;
    be type::Hex<u32> vramStart;
    be type::Size<u32> segmentSizeMaybe;
    be u32 unk01;
    be type::Hex<u32> vramEndMaybe;
    be u64 pad02;
    char segmentName[32];
};
```
Only reference I've seen of this is a mention of "MWo2 Files" is at this archived forum comment by "Zoinkity" about an unreleased N64 game (https://assemblergames.org/viewtopic.php?t=28810&start=20#p425765)

Here's a sample of one of these headers

<img width="779" height="205" alt="Sample segment info" src="https://github.com/user-attachments/assets/9eee1495-23ee-4ab3-abc9-4af4fa275cf8" />

These can be seen loading into memory with pj64d's DMA Logger, in this case during the start of the game's intro sequence

<img width="466" height="381" alt="Various instances of MWo2 segments being loaded into memory" src="https://github.com/user-attachments/assets/c95c63e1-9ac4-4e39-8e8e-2bef97f4e2bf" />

In order, the sectors shown in the image are:
- loadandsavebg
- intro
- gamecode

As we can see, the "gamecode" segment's vram address in the DMA log matches it's "vramStart" value on the header

## Memory map general view
~~Do note that the segments in the same group (same vramStart) do overlap heavily with other groups. That's currently causing linker errors (multiple definitions)~~ (Solution was to use the "symbol_name_format" option on each segment)

<img width="600" height="795" alt="sector_vram_ranges" src="https://github.com/user-attachments/assets/4a2089e9-8bd8-4d54-9872-39d54d68e067" />
