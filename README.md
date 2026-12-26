# Hardware Inventory Collector v2

## Quick start

1. Extract the whole folder (do not run it from inside the ZIP).
2. Double-click `Iniciar-Recolector.cmd` (or `Ejecutar_Inventario.bat`).
3. Accept the administrator permission prompt.
4. Pick full or quick inventory from the menu.
5. The HTML report opens automatically when the collection finishes.

## Overview

Hardware Inventory Collector is a standalone Windows hardware inventory
agent that collects reliable information from Windows computers and
exports it as JSON and HTML. It feeds an inventory platform rather than
replacing it.

## Starting the tools

On real machines, double-click the `.cmd` launcher instead of opening the
`.ps1` scripts directly:

- **`Iniciar-Recolector.cmd`** on field equipment — launches `Bootstrap.ps1`,
  which requests administrator elevation and opens `Start-Inventory.ps1`'s
  menu.
- **`Iniciar-Administracion.cmd`** on the support machine — launches
  `Start-Administration.ps1`'s menu directly.

The `.ps1` scripts are not meant to be double-clicked (or run via Windows'
"Run with PowerShell") directly in Windows: PowerShell's default execution
policy blocks unsigned scripts, and — depending on how the window was
opened — an unhandled error can close the console before anyone can read
it. The `.cmd` files exist specifically to avoid both problems: they set
`-ExecutionPolicy Bypass` for that single process and use `%~dp0` so they
work regardless of which drive letter the folder ends up on (e.g. a USB
stick), and every menu script blocks with `Read-Host` on both normal exit
and on error, so the window never disappears before its message can be
read.

### Collector menu (`Start-Inventory.ps1`)

The menu text is in Spanish, as shown to field technicians:

| Option | Action |
| --- | --- |
| 1 | Full inventory |
| 2 | Quick inventory |
| 3 | Windows health diagnostic |
| 4 | Open the results folder |
| 5 | Open the latest inventory report |
| 6 | Open the latest health diagnostic |
| 7 | Open the logs folder |
| 8 | Exit |
| 9 | Change this visit's context (Dirección / Departamento / Técnico) |
| 10 | Storage diagnostic |

## Folders

- `Output\Equipos Obtenidos\`: one subfolder per collected machine, named
  `<Hostname> - <DisplayName>` when a display name is known, holding its JSON
  and HTML artifacts. The path is set by `OutputDirectory` in `config.json`.
- `Logs`: execution logs.
- `Modules`: internal PowerShell modules.
- `Config\Organizations`: organization packages (see below).

Collections made before host folders moved under `Equipos Obtenidos` can be
migrated once with `Move-InventoryHostFolders.ps1`. It is destructive on a
real fleet: run it with `-WhatIf` first to preview every move and rename.

## Modes

- **Quick:** computer, Windows, CPU, RAM, network and storage.
- **Full:** adds graphics, expansion slots, TPM, Secure Boot, BitLocker,
  connected peripherals and devices reporting errors.

RAM collection records the module form factor and the chassis type; USB and
SD devices are ignored when determining the disk type and the total disk
capacity.

## Configuration

`config.json` turns output formats and sections on or off without changing
the code.

## Compatibility

- Windows 10
- Windows 11
- Windows PowerShell 5.1 or later

Run as administrator whenever possible.

## Session-aware inventory records

Hardware inventory preserves the existing `SchemaVersion 2.0` JSON and also
creates an import-ready `*-record.json` artifact. The record carries a
versioned collection ID, strong asset identity candidates, and the shared session
context required to consolidate results from many computers.

Before a collection journey, update `CollectionSession` in `config.json`:

```json
{
  "CollectionSession": {
    "SessionId": "SES-20260803-AM-RH",
    "OrganizationId": "ORG-001",
    "ProfileId": "basic-inventory",
    "Technician": "Brandon"
  }
}
```

The launcher builds a `CollectionSession` from that block once at startup and
forwards only the resolved `SessionId` to both full and quick inventory modes.
`OrganizationId`, `ProfileId` and `Technician` are session-only context — they
are never passed to the collector or stored on the `CollectionRecord`. When no
real `SessionId` is configured, the launcher generates one automatically. When
running the collector directly, only the session id is available as a
parameter:

```powershell
powershell.exe -NoProfile -ExecutionPolicy Bypass `
  -File .\Collector_Hardware_Inventory.ps1 `
  -Mode Full `
  -SessionId "SES-20260803-AM-RH"
```

`SES-UNASSIGNED` remains the backward-compatible default, but those records must
be reviewed before institutional consolidation — running without a real session
id prints a warning. See [`docs/API_CONTRACT.md`](docs/API_CONTRACT.md) and
[`docs/INSTITUTIONAL_EXCEL_MAPPING.md`](docs/INSTITUTIONAL_EXCEL_MAPPING.md).

## Excel consolidation

`Export-InventoryWorkbook.ps1` consolidates every `*-record.json` under
`config.json`'s `Consolidation.RecordsPath` into a single regenerated
`.xlsx` workbook (`Consolidado.xlsx`, with the `Inventario`, `Pendientes`
and `Resumen` sheets), using the
[ImportExcel](https://github.com/dfinke/ImportExcel) module. If the module is
missing, the tool offers to install it
(`Install-Module ImportExcel -Scope CurrentUser -Force`). Repeat collections
of the same machine are deduplicated, and the workbook records the collection
date and technician; HOSTNAME and OBSERVACIONES are hawico-only columns. See
[`docs/EXCEL_ENGINE.md`](docs/EXCEL_ENGINE.md) for the MVP scope, the
columns available today vs. pending, and the regeneration policy.

## Local administration

`Import-InventoryRecords.ps1` imports every `*-record.json` under
`config.json`'s `Administration.RecordsPath` into a local, plain-JSON asset
store (`Administracion/`), assigning the permanent `AssetId` for the first
time, matching returning equipment by serial/UUID, and sorting each record
into `NuevosEquipos`, `EquiposActualizados`, `PosiblesDuplicados`,
`Conflictos` or `ErroresRecoleccion`. `Start-Administration.ps1` ties import,
an HTML report, manual conflict review and the consolidated Excel export
into one menu — the actual administration interface. See
[`docs/ADMINISTRATION.md`](docs/ADMINISTRATION.md) for the storage format,
the import trays, the menu, and why there is no SQLite dependency yet.

## Organization packages

`config.json.CollectionSession.OrganizationId`/`ProfileId` can point at a real
package under `Config/Organizations/<organizationId>/` (a usable
`org-example` package with a `basic-inventory` profile ships in the repo).
When no organization is pinned, the launcher auto-detects the available
package. `Start-Inventory.ps1` resolves the active profile's manual fields from
that package and only falls back to `config.json.ManualFields` when no
organization is configured. The package catalog drives the Dirección →
Departamento selection during manual capture (cascading or flat), and the
Dirección / Departamento / Técnico values are reused across a visit's
equipment. See [`docs/ORGANIZATION_PACKAGES.md`](docs/ORGANIZATION_PACKAGES.md)
for the package layout and what is loaded but not consumed yet (custom
fields).

## Windows health diagnostic

The read-only Windows Performance Health Check is available from option **3**
of `Start-Inventory.ps1` or directly:

```powershell
powershell.exe -NoProfile -ExecutionPolicy Bypass `
  -File .\Collector_Windows_HealthCheck.ps1 `
  -Mode Diagnostic
```

For a shorter provider smoke test, override the sample duration with the minimum
validated value:

```powershell
powershell.exe -NoProfile -ExecutionPolicy Bypass `
  -File .\Collector_Windows_HealthCheck.ps1 `
  -Mode Diagnostic `
  -SampleDurationSeconds 10
```

The collector writes differentiated `*-health.json`, `*-health.html`, and
`*-health.log` artifacts. It never runs repair or optimization commands. A provider
failure is reported as partial evidence instead of being treated as a healthy value.

Run the Windows-only integration acceptance test on a Windows 10 and a Windows 11
target after installing Pester:

```powershell
Invoke-Pester -Path .\Tests\WindowsHealthIntegration.Tests.ps1 -Output Detailed
```

The architecture, contract, scoring rules, privacy policy, and phased roadmap are
defined in [`docs/HEALTH_CHECK.md`](docs/HEALTH_CHECK.md).

## Storage diagnostic

Option **10** of `Start-Inventory.ps1` (or `Collector_Storage_Diagnostic.ps1`)
runs a standalone storage diagnostic. SMART data comes from WMI
`FailurePredictData` first, with `smartctl` as a fallback (including `-d sat`
for RAID and passthrough disks). The results are aggregated into a worst-of
health summary with findings STO-006 to STO-012, using thresholds configurable
in `config.json`, and they also appear in the health check metrics and the full
inventory report. Design notes live under
[`openspec/changes/storage-diagnostics/`](openspec/changes/storage-diagnostics/).

## Network inventory

The collector maps physical Ethernet and Wi-Fi adapters, including disconnected
interfaces when `IncludeDisconnectedAdapters` is enabled. Physical adapters take
priority over Hyper-V virtual ones for the consolidated IP/MAC. The HTML
dashboard renders one card per adapter and distinguishes active and inactive
interfaces.

## Peripheral inventory

Full mode collects the present PnP devices and groups them into separate areas
for USB and docks, Bluetooth, audio, cameras, keyboards, mice, HID controllers,
displays, printers, removable storage, ports, biometrics, smart cards and
sensors.

The `IncludePeripherals` option in `config.json` turns this collection off. The
collector excludes host controllers, root hubs and known virtual devices to
reduce duplicates and noise, but keeps the PnP identifier for diagnostics.

## Version history

See [`CHANGELOG.md`](CHANGELOG.md) for current changes. Earlier launcher fixes:

### Version 2.0.4

Fixed the exception `No se encuentra la propiedad Count en este objeto`
("The property Count cannot be found on this object").

PowerShell can automatically unwrap a single-item collection into a single
object. The memory, storage, processor, graphics and expansion modules now force
their results into arrays with `@(...)`.

Error reporting was also improved to show the real file and line of the failing
module instead of only pointing at the call from `Start-Inventory.ps1`.

### Version 2.0.3

Fixed the error:

`El término '.\Bootstrap.ps1' no se reconoce...`
("The term '.\Bootstrap.ps1' is not recognized...")

The launchers now use the absolute path from `%~dp0`, so they work even when
Windows or UAC changes the working directory.

Extract the whole ZIP before running it.

### Version 2.0.2

Startup now uses `Bootstrap.ps1` and PowerShell with `-NoExit`.

This keeps the elevated console open even when an error happens before the menu
loads.

Startup errors are saved automatically to:

`Logs\startup-error.txt`

For additional diagnostics, run:

`Ejecutar_Modo_Diagnostico.bat`

### Version 2.0.1

Fixed the elevated startup so the window no longer closes without showing
errors.

Use `Ejecutar_Inventario.bat`. If a startup error occurs, the window stays open
and shows the affected file and line.

`Diagnostico.ps1` is also included to check paths, the PowerShell version and
the essential files.
