# Changelog

## Unreleased

### Added

- Connected peripheral inventory for USB, Bluetooth, audio, cameras, input
  devices, displays, printers, removable storage and specialized PnP classes.
- Peripheral summary and category-specific areas in the HTML dashboard.
- `IncludePeripherals` configuration switch and JSON schema version 2.1.
- RAM module form factor (`FormFactor` / `FormFactorName`: DIMM, SODIMM, ...)
  in `Memory.Modules`.
- Chassis type from `Win32_SystemEnclosure` (`ChassisTypes`, `ChassisTypeName`,
  `ChassisCategory`: Laptop / Desktop / Desconocido) in `Computer`.

### Fixed

- Consolidado.xlsx `TIPO DISCO` no longer counts USB/SD/MMC devices (such as
  the collector pendrive) as installed disks, and `DISCO (GB)` no longer sums
  their capacity.

## v0.5.0

### Added

-   Modular collector
-   JSON export
-   HTML report

### Fixed

-   Compatibility improvements
-   Optional WMI properties
