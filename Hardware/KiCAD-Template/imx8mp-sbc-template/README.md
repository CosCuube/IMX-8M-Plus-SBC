# i.MX 8M Plus SBC schematic template (KiCad 10)

## Start a project from it

**File > New Project from Template**, browse to the folder that contains `imx8mp-sbc-template`, pick it, and give the project a name. Or copy the folder and open the `.kicad_pro` file.

## What is set up

- **15 sheets.** Sheet 1 is the block diagram. Sheets 2 to 14 follow section 6.1 of `PROJECT-PLAN.md`. Sheet 15 is an addition: it holds every peripheral ball of the processor, so pin conflicts and bank voltages can be checked in one place.
- **Buses.** Aliases are in Schematic Setup > Bus Alias Definitions. On a sheet, right-click a bus and unfold a signal from it. To add a signal, edit the alias once and both sheets get it.
- **Net classes.** Assigned by net name patterns. Track widths and gaps are deliberately not set, so they inherit Default until the stack-up is calculated in Stage 3. The BGA escape rule belongs in a PCB custom rule area, not in a net class.
- **Rails.** Power symbols in `libs/SBC_Power.kicad_sym`. Use KiCad's own `GND` and `PWR_FLAG`.
- **Title block.** Board name, revision, date and author are text variables in Schematic Setup, so one edit updates every sheet. Status and "Compare with" are per sheet, in Page Settings (comments 3 and 2).
- **Part fields.** Manufacturer, MPN, Alt MPN, Rating and Source are offered on every symbol and included in the parts list.
- **Stricter checks.** A global label used only once, and four-way junctions, now give ERC warnings.

## Naming rules

- `_P` / `_N` for differential pairs only. `_B` for active low.
- Signals are named from the processor's side.
- A renamed net can lose its net class. Check after renaming.

## Changing the scope

To drop an interface, delete its block on sheet 1 and the matching sheet pins and labels on sheet 15.
