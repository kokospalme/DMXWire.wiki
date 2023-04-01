# hardware
```mermaid
flowchart TD

HW([hardware])
DMXboards([DMX boards])
   DBRXTX[DMXboard RXTX]
   DBCTDMX[Cybertubes DMX board]
RGBXstrip([RGBX-Strip boards])
   UFOmain[UFO main]
   CTmain[Cybertubes main]
LC1main[LC1 main]
GUIs([GUI boards])
  GUISSD1306[GUI SSD1306]


HW --- DMXboards
   DMXboards --- DBRXTX
   DMXboards --- DBCTDMX
HW --- RGBXstrip
   RGBXstrip --- UFOmain
   RGBXstrip --- CTmain
HW ---- LC1main
HW --- GUIs
   GUIs --- GUISSD1306

```

# Projects

```mermaid
flowchart TD

PRO([projects])
   CT([Cybertrubes])
   UFOS([Ufos])
   LC1([Lichtcontroller/LC1])
   GLCL([GlowingColumns/GLC])
   STRVL([Stairville Umbau])
   PAR64([Par64 Umbau])
   RXTX([RXTX Steckdose])
   FIRE23([Firepot2023])

HW([hardware])
   DMXboards([DMX boards])
      DBRXTX[DMXboard RXTX]
      DBCTDMX[Cybertubes DMX board]
   RGBXstrip([RGBX-Strip boards])
      UFOmain[UFO main]
      CTmain[Cybertubes main]
   LC1main[LC1 main]
   GUIs([GUI boards])
      GUISSD1306[GUI SSD1306]

PRO --- CT
   CT --- DBCTDMX
   CT --- CTmain
PRO --- UFOS
   UFOS --- UFOmain
   UFOS --- DBCTDMX
PRO --- LC1
PRO --- GLCL
PRO --- STRVL
PRO --- PAR64
PRO --- RXTX
PRO --- FIRE23




```