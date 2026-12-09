# FalbaTech firmware

Ready-to-flash firmware and manuals for FalbaTech keyboards. Gotowe firmware i instrukcje do klawiatur FalbaTech.

Since 9.12.2026 every FalbaTech keyboard uses a **nice!nano v2** compatible controller: firmware for those is in [falbatech/zmk-vial releases](https://github.com/falbatech/zmk-vial/releases/latest) (ZMK + Vial). This repository keeps firmware for **older** keyboards with **RP2040** and **ATmega32u4** (Pro Micro, Teensy 2.0) controllers, built with [Vial](https://get.vial.today) (QMK).

## RP2040 (`.uf2`)

Hold BOOT (or double-tap RESET) while plugging in, an RPI-RP2 drive appears, copy the file. Split keyboards: same file on both halves.

| Keyboard | Firmware | Manual (EN / PL) |
|---|---|---|
| Redox FT | [both halves](https://github.com/falbatech/firmware/releases/download/rp2040/redox_ft_rp2040.uf2), [solo left](https://github.com/falbatech/firmware/releases/download/rp2040/redox_ft_solo_left_rp2040.uf2), [solo right](https://github.com/falbatech/firmware/releases/download/rp2040/redox_ft_solo_right_rp2040.uf2) | [EN](manuals/RedoxFT_Vial_Manual_EN.pdf) / [PL](manuals/RedoxFT_Vial_Instrukcja_PL.pdf), [EN](manuals/RedoxFT_Solo_Vial_Manual_EN.pdf) / [PL](manuals/RedoxFT_Solo_Vial_Instrukcja_PL.pdf) (solo) |
| Sofle FT | [with encoders](https://github.com/falbatech/firmware/releases/download/rp2040/sofle_ft_rp2040.uf2), [without encoders](https://github.com/falbatech/firmware/releases/download/rp2040/sofle_ft_noenc_rp2040.uf2) | [EN](manuals/SofleFT_Vial_Manual_EN.pdf) / [PL](manuals/SofleFT_Vial_Instrukcja_PL.pdf) |
| ErgoDash FT A | [both halves](https://github.com/falbatech/firmware/releases/download/rp2040/ergodash_ft_a_rp2040.uf2), [solo left](https://github.com/falbatech/firmware/releases/download/rp2040/ergodash_ft_a_solo_left_rp2040.uf2), [solo right](https://github.com/falbatech/firmware/releases/download/rp2040/ergodash_ft_a_solo_right_rp2040.uf2) | [EN](manuals/ErgoDashFT_A_Vial_Manual_EN.pdf) / [PL](manuals/ErgoDashFT_A_Vial_Instrukcja_PL.pdf), [EN](manuals/ErgoDashFT_Solo_Vial_Manual_EN.pdf) / [PL](manuals/ErgoDashFT_Solo_Vial_Instrukcja_PL.pdf) (solo) |
| ErgoDash FT B | [both halves](https://github.com/falbatech/firmware/releases/download/rp2040/ergodash_ft_b_rp2040.uf2), [solo left](https://github.com/falbatech/firmware/releases/download/rp2040/ergodash_ft_b_solo_left_rp2040.uf2), [solo right](https://github.com/falbatech/firmware/releases/download/rp2040/ergodash_ft_b_solo_right_rp2040.uf2) | [EN](manuals/ErgoDashFT_B_Vial_Manual_EN.pdf) / [PL](manuals/ErgoDashFT_B_Vial_Instrukcja_PL.pdf), [EN](manuals/ErgoDashFT_Solo_Vial_Manual_EN.pdf) / [PL](manuals/ErgoDashFT_Solo_Vial_Instrukcja_PL.pdf) (solo) |
| Atreus42 FT | [uf2](https://github.com/falbatech/firmware/releases/download/rp2040/atreus42_ft_rp2040.uf2) | [EN](manuals/Atreus42FT_Vial_Manual_EN.pdf) / [PL](manuals/Atreus42FT_Vial_Instrukcja_PL.pdf) |
| Atreus62 FT | [uf2](https://github.com/falbatech/firmware/releases/download/rp2040/atreus62_ft_rp2040.uf2) | [EN](manuals/Atreus62FT_Vial_Manual_EN.pdf) / [PL](manuals/Atreus62FT_Vial_Instrukcja_PL.pdf) |
| Corne FT | [both halves](https://github.com/falbatech/firmware/releases/download/rp2040/corne_ft_rp2040.uf2) | [EN](manuals/CorneFT_Vial_Manual_EN.pdf) / [PL](manuals/CorneFT_Vial_Instrukcja_PL.pdf) |
| Corne mini FT | [both halves](https://github.com/falbatech/firmware/releases/download/rp2040/corne_mini_ft_rp2040.uf2) | none |
| Lets Split FT | [both halves](https://github.com/falbatech/firmware/releases/download/rp2040/lets_split_ft_rp2040.uf2), [solo left](https://github.com/falbatech/firmware/releases/download/rp2040/lets_split_ft_solo_left_rp2040.uf2), [solo right](https://github.com/falbatech/firmware/releases/download/rp2040/lets_split_ft_solo_right_rp2040.uf2), [Frog Style](https://github.com/falbatech/firmware/releases/download/rp2040/lets_split_ft_frog_rp2040.uf2) | [EN](manuals/LetsSplitFT_Vial_Manual_EN.pdf) / [PL](manuals/LetsSplitFT_Vial_Instrukcja_PL.pdf) |
| Minidox FT | [both halves](https://github.com/falbatech/firmware/releases/download/rp2040/minidox_ft_rp2040.uf2) | none |
| YamPAD FT | [uf2](https://github.com/falbatech/firmware/releases/download/rp2040/yampad_ft_rp2040.uf2) | none |

## ATmega32u4 / Pro Micro (`.hex`)

Flash with [QMK Toolbox](https://qmk.fm/toolbox): open the file, tick Auto-Flash, short RST to GND once (some controllers need two quick resets). Split keyboards: same file on both halves unless left/right files are listed. ErgoDox FT: Teensy 2.0 in the right half only.

| Keyboard | Firmware | Manual (EN / PL) |
|---|---|---|
| Redox FT | [both halves](https://github.com/falbatech/firmware/releases/download/atmega32u4/redox_ft_atmega32u4.hex) | [EN](manuals/RedoxFT_Vial_Manual_EN.pdf) / [PL](manuals/RedoxFT_Vial_Instrukcja_PL.pdf) |
| Sofle FT | [both halves](https://github.com/falbatech/firmware/releases/download/atmega32u4/sofle_ft_atmega32u4.hex) | [EN](manuals/SofleFT_Vial_Manual_EN.pdf) / [PL](manuals/SofleFT_Vial_Instrukcja_PL.pdf) |
| ErgoDash FT A | [both halves](https://github.com/falbatech/firmware/releases/download/atmega32u4/ergodash_ft_a_atmega32u4.hex) | [EN](manuals/ErgoDashFT_A_Vial_Manual_EN.pdf) / [PL](manuals/ErgoDashFT_A_Vial_Instrukcja_PL.pdf) |
| ErgoDash FT B | [both halves](https://github.com/falbatech/firmware/releases/download/atmega32u4/ergodash_ft_b_atmega32u4.hex) | [EN](manuals/ErgoDashFT_B_Vial_Manual_EN.pdf) / [PL](manuals/ErgoDashFT_B_Vial_Instrukcja_PL.pdf) |
| ErgoDox FT (Teensy 2.0) | [hex](https://github.com/falbatech/firmware/releases/download/atmega32u4/ergodox_ft_teensy2.hex) | [EN](manuals/ErgoDoxFT_Vial_Manual_EN.pdf) / [PL](manuals/ErgoDoxFT_Vial_Instrukcja_PL.pdf) |
| Atreus42 FT | [hex](https://github.com/falbatech/firmware/releases/download/atmega32u4/atreus42_ft_atmega32u4.hex) | [EN](manuals/Atreus42FT_Vial_Manual_EN.pdf) / [PL](manuals/Atreus42FT_Vial_Instrukcja_PL.pdf) |
| Atreus62 FT | [hex](https://github.com/falbatech/firmware/releases/download/atmega32u4/atreus62_ft_atmega32u4.hex) | [EN](manuals/Atreus62FT_Vial_Manual_EN.pdf) / [PL](manuals/Atreus62FT_Vial_Instrukcja_PL.pdf) |
| Corne FT | [both halves](https://github.com/falbatech/firmware/releases/download/atmega32u4/corne_ft_atmega32u4.hex) | [EN](manuals/CorneFT_Vial_Manual_EN.pdf) / [PL](manuals/CorneFT_Vial_Instrukcja_PL.pdf) |
| Corne mini FT | [both halves](https://github.com/falbatech/firmware/releases/download/atmega32u4/corne_mini_ft_atmega32u4.hex) | none |
| Lets Split FT | [both halves](https://github.com/falbatech/firmware/releases/download/atmega32u4/lets_split_ft_atmega32u4.hex), [solo left](https://github.com/falbatech/firmware/releases/download/atmega32u4/lets_split_ft_solo_left_atmega32u4.hex), [solo right](https://github.com/falbatech/firmware/releases/download/atmega32u4/lets_split_ft_solo_right_atmega32u4.hex), [Frog Style, left](https://github.com/falbatech/firmware/releases/download/atmega32u4/lets_split_ft_frog_left_atmega32u4.hex), [Frog Style, right](https://github.com/falbatech/firmware/releases/download/atmega32u4/lets_split_ft_frog_right_atmega32u4.hex) | [EN](manuals/LetsSplitFT_Vial_Manual_EN.pdf) / [PL](manuals/LetsSplitFT_Vial_Instrukcja_PL.pdf) |
| Minidox FT | [both halves](https://github.com/falbatech/firmware/releases/download/atmega32u4/minidox_ft_atmega32u4.hex) | none |
| YamPAD FT | [hex](https://github.com/falbatech/firmware/releases/download/atmega32u4/yampad_ft_atmega32u4.hex) | none |
| Zyra FT | [both halves](https://github.com/falbatech/firmware/releases/download/atmega32u4/zyra_ft_atmega32u4.hex) | none |

## Help

contact@falba.tech

## License

The firmware is built from [Vial](https://github.com/vial-kb/vial-qmk) / QMK, licensed GPL-2.0-or-later.
