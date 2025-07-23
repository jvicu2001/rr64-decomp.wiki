# Overlay header ?
For most of the ROM, there are apparently segment's headers describing their VRAM mapping, size, number, and internal name.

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
