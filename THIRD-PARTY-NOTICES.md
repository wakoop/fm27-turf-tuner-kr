# Third-party notices

## Season Recap KR

The DLL compiles in shared code (`공용코드/FM27Core/Game/`: the binding-tree reader `GameReader.cs`, property discovery
`TypeProperties.cs`, the hidden-value filter `HiddenValues.cs` and game text helpers `GameText.cs`) that is adapted from
Season Recap KR v0.5.4. It is only used to tell whether a career is open and whether a match or a day is being processed, so the update card stays out of the way.

```
MIT License

Copyright (c) 2026 Season Review contributors

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```

## Fonts

The DLL embeds **Paperlogy** (Medium and Bold): Copyright © 2024 PT&. Redesigned by Lee Juim.
Source: https://freesentation.blog/paperlogyfont. SIL Open Font License 1.1. When the fonts are not already on the PC they are
unpacked to the mod's data folder `fonts/` together with the license text `Paperlogy-OFL.txt`.

## Football Manager 27

The DLL contains `colours.bin`, the 128×32 colours of the game's own pitch colour table (`T_SDM_GEN_Pitch_XS_01_A_LUT`).
The mod needs the original colours to change them, and only uses them when the game shows the same table.
Football Manager 27 and its content belong to Sports Interactive and SEGA. This mod is unofficial.

## Reference

The unofficial pitch patch `FM27_DeepGreen_V16.2_TurfOnly` was consulted to learn which material values draw the FM27 pitch.
The code of this mod was written anew.
