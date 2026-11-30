## v2.4.0 (2026-11-30)

### ✨ New Features

- detect the target from the peripherals linker script *(Frantisek Hrbata - f4c5445)*
- add the --target option *(Frantisek Hrbata - ac79d55)*

### 🐛 Bug Fixes

- use the ELF file passed to memorymap.get() *(Frantisek Hrbata - 21ff65a)*
- report input sections without ELF symbols as symbols *(Frantisek Hrbata - 9f55ac5)*
- accept the load address of an output section in the map file *(Frantisek Hrbata - 6a1c524)*
- assign the ULP memory at address 0x0 to RTC SLOW *(Frantisek Hrbata - 51c9bbf)*
- do not warn when the map file has no target *(Frantisek Hrbata - 53bd653)*
- report sections with the same abbreviated name under full names *(Frantisek Hrbata - efa537a)*
- use the ELF file located next to the map file *(Frantisek Hrbata - cb30dbf)*
- Declare the license without deprecated metadata *(Peter Dragun - eebabe4)*


## v2.3.2 (2026-09-30)

### 🐛 Bug Fixes

- set soft_wrap explicitly for the console *(Frantisek Hrbata - c369017)*
- use the full flash address window for esp32s31 *(Frantisek Hrbata - 4de3fde)*
- do not report the external RAM total size *(Frantisek Hrbata - d6c30a0)*
- pass the reference memory map to ignore_flash_size *(Frantisek Hrbata - 511a782)*
- do not count overlapping memory regions twice *(Frantisek Hrbata - 4ee528d)*
- use bus base address for esp32h4 flash and external RAM *(Frantisek Hrbata - 62dc546)*


## v2.3.1 (2026-08-13)

### 🐛 Bug Fixes

- require esp-pylib 1.1.3 to keep the output file ANSI-free *(Frantisek Hrbata - cd4cb26)*


## v2.3.0 (2026-08-11)

### ✨ New Features

- migrate esp-idf-size to esp-pylib *(Vojtech Piroch - 2eea850)*

### 🐛 Bug Fixes

- write the output file only after the report is generated *(Frantisek Hrbata - b74b906)*


## v2.2.1 (2026-05-07)

### 🐛 Bug Fixes

- route external RAM sections by name to avoid flash/PSRAM overlap *(Frantisek Hrbata - 2dad66a)*


## v2.2.0 (2026-04-27)

### ✨ New Features

- initial esp32s31 support *(Frantisek Hrbata - 0ca6c51)*

### 🐛 Bug Fixes

- **ci**: remove checkout of PR head in dangerjs workflow *(Frantisek Hrbata - 09e97b0)*
- validate that project_description.json matches the analyzed map file *(Frantisek Hrbata - a83d7fd)*


## v2.1.0 (2025-12-08)

### New Features

- add total_size field into the json2 output format

## v2.0.0 (2025-09-19)

### BREAKING CHANGE

- NG is now default. Remove --ng flags and ESP_IDF_SIZE_NG env var.
Update imports from esp_idf_size.ng to esp_idf_size. Output formats may differ.

### New Features

- Dropped --legacy mode and made .ng implementation default behaviour

## v1.7.1 (2025-06-03)

### Bug Fixes

- bump python to 3.13 in release_pypi.yml

## v1.7.0 (2025-06-03)

### New Features

- add option to ignore total flash size from linker script
- adjust esp32h4 chip info description
- initial esp32h21 support

### Bug Fixes

- **ng**: exclude the total flash size from the report by default
- open the map file using UTF-8 encoding
- add a note about total memory type sizes reported in summary
- adjust memory type used size when removing unused sections

## v1.6.1 (2024-11-08)

### Bug Fixes

- add support for external RAM memory type for esp32p4
- cross reference table with empty symbol name
- input section address not within output section range

### Code Refactoring

- **ci**: update esp-idf-size legacy tests to pytest

## v1.6.0 (2024-09-10)

### New Features

- add archives' dependencies report

### Bug Fixes

- update the memory type ranges for the esp32c5
- handle archive paths that contain spaces

## v1.5.0 (2024-06-17)

### New Features

- **ng**: add filtering for archives, files, and symbols in table and CSV formats
- **ng**: initial support for memorymap API

### Bug Fixes

- correctly handle DIRAM and overflows reports

## v1.4.0 (2024-05-20)

### New Features

- **ng**: support for projects built with enabled LTO
- **ng**: initial version of ELF/DWARF parser
- add --unify option allowing to aggregate size information

### Bug Fixes

- **ng**: handle output sections with no content in map file
- **ng**: fix line enumeration in link map file parser
- **ng**: remove console width limit
- **ng**: fix map and elf file detection
- **ng**: fix memory map trimming for diff output

## v1.3.0 (2024-04-15)

### New Features

- **ng**: add support for output format sorting
- **esp32c61**: basic size support

### Bug Fixes

- **ng**: input section address not within output section range
- do not account noinit sections into total image size
- account only output sections with ".flash" string into flash memory
- account SRAM1 into IRAM size on esp32

## v1.2.0 (2024-03-18)

### New Features

- **ng**: add explicit bytes support

## v1.1.1 (2024-02-07)

### Bug Fixes

- **ng**: correctly set input section stage in linker map parser
- **ng**: provide more verbose error message when parsed map file validation fails

## v1.1.0 (2024-01-31)

### New Features

- **esp32c5**: base support of esp32c5

## v1.0.3 (2024-01-05)

### Bug Fixes

- **ng**: handle alignment/fill in section validation
