# hardware
```mermaid
flowchart TD

HW[/hardware\]
DMXboards([DMX boards])
   DBRXTX[DMXboard RXTX]
   DBCTDMX[Cybertubes DMX board]
RGBXstrip([RGBX-Strip boards])
   UFOmain[UFO main]
   CTmain[Cybertubes main]
LC1main[LC1 main]
GUIs([GUI boards])
  GUISSD1306[GUI SSD1306]

HW --> DMXboards
   DMXboards --> DBRXTX
   DMXboards --> DBCTDMX
HW --> RGBXstrip
   RGBXstrip ---> UFOmain
   RGBXstrip ---> CTmain
HW --> LC1main[LC1 main]
HW --> GUIs
   GUIs --> GUISSD1306


```