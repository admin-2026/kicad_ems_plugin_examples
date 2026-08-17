# KiCad EMS Plugin — Examples

Example KiCad boards for the [Antenna Designer plugin](https://github.com/admin-2026/kicad_ems_plugin_pub),
a pcbnew plugin with an embedded FDTD solver for simulating PCB antennas
(S11, impedance, radiation patterns) without leaving the board editor.

Each folder here is one board. Open it in pcbnew, click the plugin button
on the toolbar, and enjoy the simulation.

## Requirements

- KiCad 9.0 or later
- The Antenna Designer plugin installed from the
  [`dist/` folder of the plugin repo](https://github.com/admin-2026/kicad_ems_plugin_pub)
  (Windows `.zip` / Linux `.tar.gz`, each with an installer)

The FDTD solver ships with the plugin — nothing else to install.

## Examples

- **`nrf_dev_board/`** — An nRF USB dev board with an on-board 2.4 GHz antenna.
