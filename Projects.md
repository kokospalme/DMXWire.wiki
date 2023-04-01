# hardware
```mermaid
flowchart TD

HW([hardware])
LC1main[LC1 main]
STRVLmain[Stairville RGB+/main]
DRVboards([LED driver boards])
   STRVLrgb[Stairville Driver RGB]
   STRVLdrv[Stairville Driver]
DMXboards([DMX boards])
   DBRXTX[DMXboard RXTX]
   DBCTDMX[Cybertubes DMX board]
RGBXstrip([RGBX-Strip boards])
   UFOmain[UFO main]
   CTmain[Cybertubes main]
GUIs([GUI boards])
  GUISSD1306[GUI SSD1306]

HW ---- LC1main
HW ---- STRVLmain
HW --- DRVboards
DRVboards --- STRVLrgb
DRVboards --- STRVLdrv
HW --- DMXboards
   DMXboards --- DBRXTX
   DMXboards --- DBCTDMX
HW --- RGBXstrip
   RGBXstrip --- UFOmain
   RGBXstrip --- CTmain
HW --- GUIs
   GUIs --- GUISSD1306

```

# Projects

```mermaid
flowchart TD

PRO([projects])
   CT([Cybertubes])
   UFOS([Ufos])
   LC1([Lichtcontroller/LC1])
   GLCL([GlowingColumns/GLC])
   STRVL([Stairville Umbau])
   PAR64([Par64 Umbau])
   RXTX([RXTX Steckdose])
   FIRE23([Firepot2023])

STRVLmain[Stairville RGB+/main]
STRVLrgb[Stairville Driver RGB]
STRVLdrv[Stairville Driver]
DBRXTX[DMXboard RXTX]
DBCTDMX[Cybertubes DMX board]
UFOmain[UFO main]
CTmain[Cybertubes main]
LC1main[LC1 main]
GUISSD1306[GUI SSD1306]

PRO --- CT
   CT --- DBCTDMX
   CT --- CTmain
PRO --- UFOS
   UFOS --- UFOmain
   UFOS --- DBCTDMX
PRO --- LC1
   LC1 --- LC1main
   LC1 --- DBRXTX
   LC1 --- future:USBboard
PRO --- GLCL
   GLCL --- DBCTDMX
   GLCL --- GUISSD1306
PRO --- STRVL
   STRVL --- STRVLmain
   STRVL --- STRVLdrv
PRO --- PAR64
PRO --- RXTX
PRO --- FIRE23




```