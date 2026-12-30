# POD HD Family Model Packs Unlock

Unlock the **HD Metal**, **HD Vintage**, and **HD Bass** model packs on Line 6 POD HD family devices running firmware **2.62**.

The extra amps and cabs are already present in the official 2.62 firmware; they are only hidden by license checks. This repository contains custom firmware with the unit-side model-pack check removed:

- `POD_HD500X_2.62_ModelPacks_Unlocked.phf` - POD HD500X
- `POD_HD500_2.62_ModelPacks_Unlocked.phf` - POD HD500
- `POD_HD_Pro_2.62_ModelPacks_Unlocked.phf` - POD HD Pro
- `POD_HD_Desktop_2.62_ModelPacks_Unlocked.phf` - POD HD Desktop
- `POD_HD_Pro_X_2.62_ModelPacks_Unlocked.phf` - POD HD Pro X

The pedal works normally and all pack amps/cabs are available on the unit. The custom Edit is only needed if you want to edit presets that use those pack models on a PC with the HD500X, because the official HD500X Edit has a separate license check.

**Testing status:**

- **POD HD500X 2.62:** tested on hardware with the custom firmware and custom Edit; works.
- **POD HD500, POD HD Pro, POD HD Desktop, POD HD Pro X 2.62:** firmware validated offline (container, chunks, checksums and diff against the matching official firmware), but **not tested on real hardware**.
- No custom Edit is included for HD500, HD Pro, HD Desktop or HD Pro X. Their official Edit applications may have separate license checks; that has not been patched or tested here.

---

## What you need

- A POD HD500X, HD500, HD Pro, HD Desktop or HD Pro X (use the matching firmware file).
- A Windows PC with Line6 Central (or Line 6 Updater, depending on your installed Line 6 software).
- A USB cable and the original power supply.
- Your presets/setlists backed up first.

> **Important:** back up anything you care about before flashing. Only the HD500X image has been tested on hardware. The other four images have only been validated offline, so treat them as untested on hardware. Community modifications are always at your own risk.

---

## 1. Flash the pedal

1. Close Edit, any DAW, and any audio application using the POD.
2. Disconnect audio cables from the POD and connect it to the PC via USB.
3. Open **Line6 Central**, select your POD HD model, and install the matching `.phf` using the offline/file update option:
   - POD HD500X: `POD_HD500X_2.62_ModelPacks_Unlocked.phf`
   - POD HD500: `POD_HD500_2.62_ModelPacks_Unlocked.phf`
   - POD HD Pro: `POD_HD_Pro_2.62_ModelPacks_Unlocked.phf`
   - POD HD Desktop: `POD_HD_Desktop_2.62_ModelPacks_Unlocked.phf`
   - POD HD Pro X: `POD_HD_Pro_X_2.62_ModelPacks_Unlocked.phf`
4. Wait for the update to finish and the pedal to reboot.

Never flash a firmware image made for a different POD HD model.

### Required step after flashing

Perform a **Global Settings Reset**:

1. Disconnect the USB cable and power the pedal off.
2. Power the pedal back on while holding the **Left Arrow** on the 4-way navigation pad.
3. Recalibrate the expression pedal if applicable.

If you skip this step, USB communication with Edit can be extremely slow and look like freezes or timeouts.

After this, the HD Metal, HD Vintage, and HD Bass amps and cabs should be available on the pedal alongside the standard models. The pedal's Model Packs menu may appear empty because of how the unit-side check is bypassed; the pack amps and cabs still work.

---

## 2. Use the custom Edit on PC (HD500X)

The official **POD HD500X Edit** still thinks the model packs are not licensed, so it may hide the pack models or substitute them in presets. Use the custom executable when editing pack-based presets:

1. Install the official POD HD500X Edit 2.27 if you have not already done so.
2. Copy the official installation folder (`C:\Program Files (x86)\Line6\POD HD500X Edit`) to a writable location, for example your Desktop.
3. In that copy, replace `POD HD500X Edit.exe` with the custom `POD HD500X Edit.exe` from this repository.
4. Keep the `res` folder next to the executable and run the copy.

Your original installation remains untouched. Only run one copy of Edit (and no other app using the POD) at a time.

**HD500 / HD Pro / HD Desktop / HD Pro X:** no custom Edit is included. If the official Edit hides the pack models on a PC, it may have its own license check separate from the pedal.

---

## Troubleshooting

- **Edit is extremely slow, freezes, or shows `Operation timed out` / invalid preset warnings:** perform the Global Settings Reset again and recalibrate the expression pedal. Check that the USB cable is fully seated and connected directly to a rear USB port (avoid hubs).
- **Pack models do not appear in the official HD500X Edit:** expected. Use the custom HD500X Edit executable.
- **Pack models do not appear on the pedal:** confirm the correct custom firmware for your exact model was installed and that the pedal reports firmware 2.62. Try the Global Settings Reset again.
- **Model Packs menu on the pedal looks empty:** expected with this unit-side bypass; test the pack amps/cabs in the amp/cab model list.

---

## Reverting

To go back to stock:

1. Flash the official Line 6 2.62 firmware for your exact POD HD model with Line6 Central.
2. Perform the Global Settings Reset again.
3. Use the original Edit executable from your untouched installation folder.

---

## Notes

- This is an unofficial community modification and is not affiliated with or endorsed by Line 6 or Yamaha.
- The firmware and Edit files remain the property of their respective owners.
- No hardware modification is required.
- The modification does not change how much DSP each model uses.
- The unlock works on the pedal itself; the custom Edit is only for PC editing.
- HD500, HD Pro, HD Desktop and HD Pro X firmware images were validated offline only and have not been tested on real hardware.

SHA-256 checksums:

```text
7660B77024FE0387F98A23FCC49D76AD6166337228A6AFE03CEB252AAAAC8C86  POD_HD500X_2.62_ModelPacks_Unlocked.phf
15377E91FB0410C42107BE11D7464FD827F6A231DACD25381ED7194B643CB9C0  POD_HD500_2.62_ModelPacks_Unlocked.phf
ECA229C9735684D29DF5B49D1B1F019512693C0BDDE5D86723DEA68D17830B4D  POD_HD_Pro_2.62_ModelPacks_Unlocked.phf
DA2A1661CB71DCA26954EB541EA328E9B5A8EB9F72965AD9F969C44B04D53AA8  POD_HD_Desktop_2.62_ModelPacks_Unlocked.phf
8AD841A244EC9EC074148E9BFA48463EE9240430EE01162CB8D8D6E3158C71FC  POD_HD_Pro_X_2.62_ModelPacks_Unlocked.phf
B2AB3048F1DA99A45C13BA3524E5A044FC532D897B3C4C4FC8066A7931734EDA  POD HD500X Edit.exe
```
