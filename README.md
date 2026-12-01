# NVSmoothPro

**NVSmoothPro** is a lightweight, standalone Windows utility that applies an optimized global profile to NVIDIA drivers in a single click, designed to eliminate micro-stuttering, stabilize *frametimes*, and improve overall gaming smoothness.

It communicates directly with the native driver library (`nvapi64.dll`), so it **does not require NVIDIA Profile Inspector** or any third-party software to be installed.

<img width="1408" height="768" alt="NVSmooth v1 0" src="https://github.com/user-attachments/assets/48c6dd7d-2cc2-46da-bbfa-d5ec8292bfb8" />
<img width="1396" height="887" alt="LookAhead Steering Controller NVSmooth" src="https://github.com/user-attachments/assets/d627934e-805c-47b5-83b1-f1b4bb06aa26" />

### What's Changed in NVSmoothPro v1.5

- **Rebranded to NVSmoothPro:** Updated window title, window class (`NVSmoothProWindowClass`), and registry backup path (`HKCU\Software\NVSmoothPro\BackupState`).
- **Fixed Status Text Overlap:** Bounded status and sub-status text inside dedicated `RectF` areas with `StringTrimmingEllipsisCharacter` and `StringFormatFlagsNoWrap` so long `.exe` names no longer overlap the progress percentage or card border.
- **Ultimate Performance & Core Parking (100%):** Locates or duplicates the **Ultimate Performance** (*Prestazioni eccellenti*) power plan from `HKLM\SYSTEM\CurrentControlSet\Control\Power\User\PowerSchemes`, sets minimum unparked cores to `100%`, and activates the plan during `APPLY PROFILE`.
- **Unified `RESTORE DEFAULT`:** Reverts NVIDIA base profile settings, restores **Balanced** (*Bilanciato*) power with `5%` Core Parking, restores Auto Game Mode and pointer settings, and cleans up saved IFEO high-priority (`CpuPriorityClass = 3`) entries.
- **Clearer Failure Details:** Added more descriptive error feedback when a system step fails.


## Key Features

* **Zero Dependencies:** Single ready-to-use executable file (`NVSmoothPro.exe`).
* **Safe & Verifiable:** Executable digitally signed by the author (`Igor Borgacci (ilborga70)`).
* **Broad Compatibility:** Works on all NVIDIA GPUs on Windows 10/11 (64-bit). On older cards (e.g., GTX series without DLSS support), the tool automatically applies all compatible optimizations while safely ignoring RTX-only parameters.

---

## Driver Optimizations Applied

| Setting | Applied Value | In-Game Benefit |
| :--- | :--- | :--- |
| **Shader Disk Cache Size** | `100 GB` | Prevents continuous shader deletion and recompilation, eliminating *shader compilation stutter*. |
| **Vertical Sync + Tear Control** | `Force On` + `Adaptive` | Eliminates screen *tearing* when reaching monitor refresh rate and instantly disables V-Sync if FPS drops below the threshold, preventing abrupt framerate halving. |
| **Power Management Mode** | `Prefer Maximum Performance` | Keeps GPU clock speeds stable, preventing micro-stutters caused by power state transitions (*P-States*). |
| **Global G-SYNC / VRR** | `Disabled` | Works alongside Adaptive V-Sync and eliminates *VRR flicker* (brightness flickering) on OLED and VA panels. |
| **Preferred Refresh Rate** | `Highest Available` | Forces applications to always use the maximum refresh rate supported by your monitor. |
| **FRL Low Latency** | `On` | Reduces the render queue and keeps input lag to a minimum when hitting the frame rate cap. |
| **DLSS Overrides (RTX Only)** | `Quality Preset` + `Latest` | Forces the latest driver-level DLSS libraries (SR, RR, FG) in Quality mode to lower GPU load and stabilize frametimes. |

---

## How to Use

1. Download the latest release (`NVSmoothPro_v1.5.zip`) from the **[Releases](../../releases)** section.
2. Extract the archive and close any running games or 3D applications.
3. Double-click **`NVSmoothPro.exe`** and accept the Windows User Account Control (UAC) prompt.
4. Wait for the confirmation message *"Profilo applicato con successo!"* (Profile applied successfully!).

> **Windows SmartScreen Note:** Because this is an independent executable with a self-signed digital certificate, Windows may display a warning on first launch. Click **"More info"** -> **"Run anyway"** (you can verify the `Igor Borgacci (ilborga70)` digital signature in the file Properties).

---

## Restoring Default Settings

If you ever wish to revert to the standard NVIDIA configuration:
1. Open the **NVIDIA Control Panel** (right-click on your Desktop).
2. Go to **Manage 3D settings** -> **Global Settings** tab.
3. Click the **Restore** button and confirm with **Apply**.

---

### 🔬 Is this file 100% safe?
Yes! If you are worried about security, the file has been fully analyzed on Jotti's malware scan. The results show 0/13 scanners reporting malware, meaning top antiviruses like Kaspersky, BitDefender, and Avast found absolutely nothing.

### 🔒 Antivirus False Positives
Since the file was compiled using Win-PS2EXE, any alerts are due to the nature of the compiler wrapper. Don't worry — the code has been reviewed by IT experts and has been found to be completely safe and clean.

🔗 **Check the full safety report here:** [Jotti's Malware Scan Report](https://virusscan.jotti.org/it-IT/filescanjob/4socxgq6uk)

<img width="936" height="511" alt="NVSmoothPro_Jotti_Clean" src="https://github.com/user-attachments/assets/a7531ddf-cdf2-44d2-b1ce-655823d5fab4" />

---

## Author

Created and optimized by **Igor Borgacci (`ilborga70`)**.
