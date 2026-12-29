# POD HD500 / HD500X Model Packs Unlock

Unlock the **HD Metal**, **HD Vintage**, and **HD Bass** model packs on the Line 6 POD HD500X and POD HD500 (firmware 2.62).

The extra amps and cabs are already present in the official 2.62 firmware; they are only hidden by license checks. This repository contains:

- `POD_HD500X_2.62_ModelPacks_Unlocked.phf` - custom 2.62 firmware for the POD HD500X with the unit-side model-pack check removed.
- `POD_HD500_2.62_ModelPacks_Unlocked.phf` - custom 2.62 firmware for the POD HD500 with the unit-side model-pack check removed.
- `POD HD500X Edit.exe` - copy of HD500X Edit 2.27 with the PC-side model-pack check removed.

The pedal works normally and all pack amps/cabs are available on the unit. The custom Edit is only needed if you want to edit presets that use those pack models on a PC with the HD500X, because the official Edit has a separate license check.

**Testing status:**

- **POD HD500X 2.62:** tested on hardware with the custom firmware and custom Edit; works.
- **POD HD500 2.62:** firmware validated offline (container, chunks, checksums and diff against the official firmware), but **not tested on a real HD500**. No custom HD500 Edit is included yet.

---

## What you need

- A POD HD500 or POD HD500X (use the matching firmware file).
- A Windows PC with Line6 Central (or Line 6 Updater, depending on your installed Line 6 software).
- A USB cable and the original power supply.
- Your presets/setlists backed up first.

> **Important:** back up anything you care about before flashing. The HD500 firmware image has only been validated offline, so treat it as untested on hardware. Community modifications are always at your own risk.

---

## 1. Flash the pedal

1. Close HD500X Edit / HD500 Edit, any DAW, and any audio application using the POD.
2. Disconnect audio cables from the POD and connect it to the PC via USB.
3. Open **Line6 Central**, select your POD HD500 or POD HD500X, and install the matching `.phf` using the offline/file update option:
   - POD HD500X: `POD_HD500X_2.62_ModelPacks_Unlocked.phf`
   - POD HD500: `POD_HD500_2.62_ModelPacks_Unlocked.phf`
4. Wait for the update to finish and the pedal to reboot.

Do not flash the HD500X file on an HD500 or the HD500 file on an HD500X.

### Required step after flashing

Perform a **Global Settings Reset**:

1. Disconnect the USB cable and power the pedal off.
2. Power the pedal back on while holding the **Left Arrow** on the 4-way navigation pad.
3. Recalibrate the expression pedal if needed.

If you skip this step, USB communication with Edit can be extremely slow and look like freezes or timeouts.

After this, the HD Metal, HD Vintage, and HD Bass amps and cabs should be available on the pedal alongside the standard models.

---

## 2. Use the custom Edit on PC (HD500X)

The official **POD HD500X Edit** still thinks the model packs are not licensed, so it may hide the pack models or substitute them in presets. Use the custom executable when editing pack-based presets:

1. Install the official POD HD500X Edit 2.27 if you have not already done so.
2. Copy the official installation folder (`C:\Program Files (x86)\Line6\POD HD500X Edit`) to a writable location, for example your Desktop.
3. In that copy, replace `POD HD500X Edit.exe` with the custom `POD HD500X Edit.exe` from this repository.
4. Keep the `res` folder next to the executable and run the copy.

Your original installation remains untouched. Only run one copy of Edit (and no other app using the POD) at a time.

**POD HD500:** no custom HD500 Edit is included yet. If the official HD500 Edit hides the pack models on a PC, it may have its own license check that is separate from the pedal; that has not been patched or tested here.

---

## Troubleshooting

- **Edit is extremely slow, freezes, or shows `Operation timed out` / invalid preset warnings:** perform the Global Settings Reset again and recalibrate the expression pedal. Check that the USB cable is fully seated and connected directly to a rear USB port (avoid hubs).
- **Pack models do not appear in the official HD500X Edit:** expected. Use the custom HD500X Edit executable.
- **Pack models do not appear on the pedal:** confirm the correct custom firmware for your unit was actually installed and that the pedal reports firmware 2.62. Try the Global Settings Reset again.

---

## Reverting

To go back to stock:

1. Flash the official Line 6 2.62 firmware for your unit (HD500 or HD500X) with Line6 Central.
2. Perform the Global Settings Reset again.
3. Use the original Edit executable from your untouched installation folder.

---

## Notes

- This is an unofficial community modification and is not affiliated with or endorsed by Line 6 or Yamaha.
- The firmware and Edit files remain the property of their respective owners.
- No hardware modification is required.
- The modification does not change how much DSP each model uses.
- The unlock works on the pedal itself; the custom Edit is only for PC editing.
- The HD500 firmware image was validated offline only and has not been tested on a real HD500.

SHA-256 checksums:

```text
7660B77024FE0387F98A23FCC49D76AD6166337228A6AFE03CEB252AAAAC8C86  POD_HD500X_2.62_ModelPacks_Unlocked.phf
15377E91FB0410C42107BE11D7464FD827F6A231DACD25381ED7194B643CB9C0  POD_HD500_2.62_ModelPacks_Unlocked.phf
B2AB3048F1DA99A45C13BA3524E5A044FC532D897B3C4C4FC8066A7931734EDA  POD HD500X Edit.exe
```
