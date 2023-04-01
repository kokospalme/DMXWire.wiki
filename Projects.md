# hardware
```mermaid
flowchart LR

HW([hardware])
LC1main[LC1 main]
STRVLmain[Stairville RGB+/main]
DRVboards([LED driver boards])
   STRVLrgb[Stairville Driver RGB]
   STRVLdrv[Stairville Driver]
DMXboards([DMX boards])
   DMXRXTX[DMXboard RXTX]
   DMXCTDMX[Cybertubes DMX board]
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
   DMXboards --- DMXRXTX
   DMXboards --- DMXCTDMX
   DMXCTDMX -.Variante von .-> DMXRXTX
HW --- RGBXstrip
   RGBXstrip --- UFOmain
   RGBXstrip --- CTmain
HW --- GUIs
   GUIs --- GUISSD1306

```

# Projects

```mermaid
flowchart LR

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
DMXRXTX[DMXboard RXTX]
DMXCTDMX[Cybertubes DMX board]
UFOmain[UFO main]
CTmain[Cybertubes main]
LC1main[LC1 main]
GUISSD1306[GUI SSD1306]

PRO --- CT
   CT --- DMXCTDMX
   CT --- CTmain
PRO --- UFOS
   UFOS --- UFOmain
   UFOS --- DMXCTDMX
PRO --- LC1
   LC1 --- LC1main
   LC1 --- DMXRXTX
   LC1 --- future:USBboard
PRO --- RXTX
   RXTX --- GUISSD1306
   RXTX --- DMXRXTX
PRO --- GLCL
   GLCL --- DMXCTDMX
   GLCL --- GUISSD1306
PRO --- STRVL
   STRVL -. Variante von .-> PAR64
   STRVL --- DMXCTDMX
   STRVL --- STRVLmain
   STRVL --- STRVLrgb  
PRO --- PAR64
   PAR64 --- DMXCTDMX
   PAR64 --- STRVLmain
   PAR64 --- STRVLdrv
PRO --- FIRE23
   FIRE23 -. Variante von.-> PAR64
   FIRE23 --- DMXCTDMX
   FIRE23 --- STRVLmain
   FIRE23 --- STRVLdrv

```