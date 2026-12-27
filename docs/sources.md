# Third-party sources

These files are kept on disk but not in Git (see `.gitignore`). They are large, and
NXP restricts sharing its content. Update this list when you add or replace a file.

Sizes are in bytes, so you can check a file you download again.

## Datasheets/

| File | Document | Revision | Size |
|---|---|---|---|
| `IMX8MPCEC(Rev. 2).pdf` | i.MX 8M Plus Applications Processor Datasheet for Consumer Products | Rev. 2, 02/2023 | 3190517 |
| `IMX8MPHDG.pdf` | i.MX 8M Plus Hardware Developer's Guide | Rev. 1.2, 14 January 2026 | 1171036 |
| `PCA9450.pdf` | PCA9450 power management IC data sheet | Rev. 2.3, 8 July 2024 | 1417137 |

## References/8MPLUS-BB/

NXP's base board for the i.MX 8M Plus EVK. Revisions are taken from the file names.
Product page: <https://www.nxp.com/design/design-center/development-boards-and-designs/8MPLUSLPD4-EVK>

| File | Contents | Revision | Size |
|---|---|---|---|
| `SPF-46370_B1.pdf` | Schematic, PDF | B1 | 1101130 |
| `SCH-46370_B1.DSN` | Schematic, design file | B1 | 4151808 |
| `SCH-46370_B1_BOM.xlsx` | Bill of materials | B1 | 32058 |
| `LAY-46370_B.brd` | PCB layout | B | 23748484 |
| `REF-46370_B.pdf` | Component placement drawing | B | 1797483 |
| `GRB-46370_B.zip` | Gerber and drill files, also unpacked in `GRB-46370/` | B | 1610245 |

## References/Dev-kit-KiCAD/

A KiCad import of `LAY-46370_B.brd`. Recreate it by importing that file in KiCad.
