# Luanti Console Edition

A controller-focused Android edition of [Luanti](https://github.com/luanti-org/luanti), based on Luanti 5.18.1 and tuned for the RG34XXSP. It uses the separate Android package ID `org.luanti.consoleedition` so it can sit alongside the official Luanti app.

**Latest release:** [Download v19 for arm64-v8a](https://github.com/icameronrb/Luanti-Console-Edition/releases/latest)

## Console-focused changes

- D-pad navigation for menus, forms, inventory categories, and item lists.
- Inventory cursor navigation with automatic scrolling to keep the selected item visible.
- **L1/R1** switch the top inventory category row; **L2/R2** switch the bottom row.
- Matching shoulder and trigger labels appear at the corners of the inventory category rows.
- Debug HUD is off by default. Memory settings are tuned for the RG34XXSP's 1 GB of RAM.
- RG34XXSP gameplay mapping: L2 places and R2 digs; L1/R1 change hotbar items.

## RG34XXSP controls

| Control | Menus | Gameplay |
| --- | --- | --- |
| D-pad | Navigate and select | Up zooms, Down drops, Left toggles fly, Right takes a screenshot |
| A | Confirm | Jump; interact with focused inventory slots |
| B | Back | Sneak |
| Select | Back | Minimap |
| Start | Back | Pause |
| L1 / R1 | Change pages / top inventory categories | Previous / next hotbar item |
| Left stick | — | Move |
| Right stick | — | Look |
| L2 / R2 | Bottom inventory categories | Place / dig |

## Download

Download the **arm64-v8a APK** from [Releases](https://github.com/icameronrb/Luanti-Console-Edition/releases). The v19 build is intended for the RG34XXSP and other 64-bit ARM Android devices.

## Source and license

This project is based on the open-source Luanti game engine. Luanti is distributed under the GNU LGPL v2.1 or later. See the [license](LICENSE) and the v19 release assets for the build and corresponding source snapshot.
