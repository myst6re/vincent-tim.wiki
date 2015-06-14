Possible values in the meta file for tex format (used in Final Fantasy VII and VIII):

## Mandatory

* version: 1 (ff7), 2 (ff8)
* hasAlpha: 1 or 0
* fourBitsPerIndex: 1 or 0

## Optionnal (with default values)

* unknown1: 0
* hasColorKey: 1 if there is a color key array
* unknown2: same as _hasAlpha_
* unknown3: **VARIES**
* minBitsPerColor: 4
* maxBitsPerColor: 8
* minAlphaBits: 4 if _hasAlpha_, 0 else
* maxAlphaBits: 8
* minBitsPerPixel: 32 if there are palettes, 8 else
* maxBitsPerPixel: 32
* unknown4: 0
* nbPalettes: depends of the palette file and nbColorsPerPalette1
* nbColorsPerPalette1: 16 if _fourBitsPerIndex_, 256 else
* bitDepth: 16 (non paletted), 8 (_fourBitsPerIndex_ is 0) or 4 (_fourBitsPerIndex_ is 1)
* pitch: 0
* unknown5: 0
* hasPal: depends if the palette file exists
* bitsPerIndex: 8 if the palette file exists, 0 else
* indexedTo8bit: 1 if the palette file exists, 0 else
* paletteSize: nbColorsPerPalette1 * nbPalettes
* nbColorsPerPalette2: nbColorsPerPalette1
* runtimeData1: 0
* bitsPerPixel: 8 if paletted, 16 else
* bytesPerPixel: 1 if paletted, 2 else
* hasColorKeyArray: 0
* runtimeData2: 0
* referenceAlpha: 255
* runtimeData3: 4
* unknown6: 0
* paletteIndex: 0
* runtimeData4: 0
* runtimeData5: 0
* unknown7: **VARIES**
* unknown8: **VARIES**
* unknown9: **VARIES**
* unknown10: **VARIES**
* [only for version >= 2] unknown11: **VARIES**

### Pixel format

Always 0 if paletted, the following values else:

* nbRedBits1: 5
* nbGreenBits1: 5
* nbBlueBits1: 5
* nbAlphaBits1: 1
* redBitmask: 0x1F
* greenBitmask: 0x3E0
* blueBitmask: 0x7C00
* alphaBitmask: 0x8000
* redShift: 0
* greenShift: 5
* blueShift: 10
* alphaShift: 15
* nbRedBits2: 3
* nbGreenBits2: 3
* nbBlueBits2: 3
* nbAlphaBits2: 7
* redMax: 31
* greenMax: 31
* blueMax: 31
* alphaMax: 1