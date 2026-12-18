# KiCad External Library

Shared KiCad symbols, footprints and 3D models.

## Directory structure

- Conn: general connectors (pin headers, XT30, XT60, etc.)
- Conn_Card: memory card connectors
- USB: USB connectors
- Diode: diodes
- Inductor: inductor footprints and local 3D models
- Sensor: sensor symbols and footprints (including Adafruit 4692)
- ADC: analog-to-digital converter symbols
- Driver_FET: MOSFET gate driver symbols
- Logic: logic IC symbols
- Logo: logos and source artwork
- MCU/ESP: ESP chips, modules and development boards (other MCU families can be added under MCU)
- MCU/RaspberryPi: Raspberry Pi board footprints
- Converter: power converter modules
- Mechanical: mounting holes and other mechanical PCB features
- Package: reusable package footprints independent of device function
- Switch: switches

Each library uses a category-named `*.kicad_sym` file for symbols, a category-named `*.pretty/` directory for footprints, and `3d/` for local models, where applicable. Register the symbol and footprint libraries using their file/directory base names as nicknames (e.g. ESP, Package, Conn_Card). Draft footprints in `Conn/drafts/` are not registered.

## Project layout

```
board/
    KicadExternalLib/
    EFLM_biped_control_board/
        EFLM_biped_control_board.kicad_pro
        EFLM_biped_control_board.kicad_sch
        EFLM_biped_control_board.kicad_pcb
```

Use project-relative library paths such as `${KIPRJMOD}/../KicadExternalLib/MCU/ESP/ESP.pretty`. Local 3D models also use paths relative to `${KIPRJMOD}`. KiCad standard-library models retain their KiCad environment-variable references.
