# NVSmoothPro

**NVSmoothPro** is a lightweight, standalone Windows utility that applies an optimized global profile to NVIDIA drivers alongside system-level performance tweaks in a single workflow, designed to eliminate micro-stuttering, stabilize *frametimes*, and improve overall gaming smoothness.

It communicates directly with the native driver library (`nvapi64.dll`), so it **does not require NVIDIA Profile Inspector** or any third-party software to be installed.

<img width="1408" height="768" alt="NVSmooth v1 0" src="https://github.com/user-attachments/assets/48c6dd7d-2cc2-46da-bbfa-d5ec8292bfb8" />
<img width="1396" height="887" alt="LookAhead Steering Controller NVSmooth" src="https://github.com/user-attachments/assets/d627934e-805c-47b5-83b1-f1b4bb06aa26" />

### What's Changed in NVSmoothPro v1.5

- **Rebranded to NVSmoothPro:** Updated window title, window class (`NVSmoothProWindowClass`), and registry backup path (`HKCU\Software\NVSmoothPro\BackupState`).
- **Fixed Status Text Overlap:** Bounded status and sub-status text inside dedicated `RectF` areas with `StringTrimmingEllipsisCharacter` and `StringFormatFlagsNoWrap` so long `.exe` names no longer overlap the progress percentage or card border.
- **Ultimate Performance & Core Parking (100%):** Locates or duplicates the **Ultimate Performance** (*Prestazioni eccellenti*) power plan from `HKLM\SYSTEM\CurrentControlSet\Control\Power\User\PowerSchemes`, sets minimum unparked cores to `100%`, and activates the plan during `APPLY PROFILE`.
- **Unified `RESTORE DEFAULT`:** Reverts NVIDIA base profile settings, restores **Balanced** (*Bilanciato*) power with `5%` Core Parking, restores Auto Game Mode and pointer settings, and cleans up saved IFEO high-priority (`CpuPriorityClass = 3`) entries.
- **Clearer Failure Details:** Added more descriptive error feedback when a system step fails.

---

## Key Features

* **Zero Dependencies:** Single ready-to-use executable file (`NVSmoothPro.exe`).
* **Safe & Verifiable:** Executable digitally signed by the author (`Igor Borgacci (ilborga70)`).
* **Combined Driver & OS Tuning:** Applies 29 NVIDIA DRS settings (28 DWORD parameters + binary block), **Ultimate Performance** power plan with `100%` active cores, **Auto Game Mode**, **1:1 pointer precision** (pointer acceleration disabled), and persistent **High Priority** (`CpuPriorityClass = 3`) for selected game executables.
* **One-Click Full Rollback:** `RESTORE DEFAULT` reverts the NVIDIA base profile, restores the **Balanced** power scheme (`5%` Core Parking), reverts OS/pointer tweaks, and removes saved IFEO priority entries.
* **Broad Compatibility:** Works on all NVIDIA GPUs on Windows 10/11 (64-bit). On older cards (e.g., GTX series without DLSS support), the tool automatically applies all compatible optimizations while safely ignoring RTX-only parameters.

---

## Driver & System Optimizations Applied

| Setting / Feature | Applied Value | In-Game & System Benefit |
| :--- | :--- | :--- |
| **Shader Disk Cache Size** | `100 GB` | Prevents continuous shader deletion and recompilation, eliminating *shader compilation stutter*. |
| **Vertical Sync + Tear Control** | `Force On` + `Adaptive` | Eliminates screen *tearing* when reaching monitor refresh rate and instantly disables V-Sync if FPS drops below the threshold, preventing abrupt framerate halving. |
| **Power Management Mode** | `Prefer Maximum Performance` | Keeps GPU clock speeds stable, preventing micro-stutters caused by power state transitions (*P-States*). |
| **Global G-SYNC / VRR** | `Disabled` | Works alongside Adaptive V-Sync and eliminates *VRR flicker* (brightness flickering) on OLED and VA panels. |
| **Preferred Refresh Rate** | `Highest Available` | Forces applications to always use the maximum refresh rate supported by your monitor. |
| **FRL Low Latency** | `On` | Reduces the render queue and keeps input lag to a minimum when hitting the frame rate cap. |
| **DLSS Overrides (RTX Only)** | `Quality Preset` + `Latest` | Forces the latest driver-level DLSS libraries (SR, RR, FG) in Quality mode to lower GPU load and stabilize frametimes. |
| **Power Plan & Core Parking** | `Ultimate Performance` + `100%` Min Cores | Activates the *Ultimate Performance* (*Prestazioni eccellenti*) scheme and prevents CPU cores from parking (`100%` active) during `APPLY PROFILE`. |
| **Auto Game Mode & Pointer** | `Enabled` + `1:1` (`MouseSpeed = 0`) | Enables Windows Auto Game Mode and disables pointer acceleration for consistent raw input. |
| **Game CPU Priority (IFEO)** | `CpuPriorityClass = 3` (`High`) | Persists High CPU priority for `.exe` targets added via **ADD GAME (.EXE) FOR HIGH PRIORITY**. |

---

## How to Use

1. Download the latest release (`NVSmoothPro_v1.5.zip`) from the **[Releases](../../releases)** section.
2. Extract the archive and close any running games or 3D applications.
3. Right-click **`NVSmoothPro.exe`** and select **Run as administrator** (accepting the Windows UAC prompt).
4. Click **APPLY PROFILE** to apply all NVIDIA driver settings, power plan / Core Parking changes, OS tweaks, and saved game priorities in a single sequence, or use **ADD GAME (.EXE) FOR HIGH PRIORITY** to register game executables.
5. Wait until the progress bar reaches `100%` and displays the completion status.

> **Windows SmartScreen Note:** Because this is an independent executable with a digital certificate, Windows may display a warning on first launch. Click **"More info"** -> **"Run anyway"** (you can verify the `Igor Borgacci (ilborga70)` digital signature in the file Properties).

---

## Restoring Default Settings

To revert all changes applied by **NVSmoothPro**:
1. Run **`NVSmoothPro.exe`** as **Administrator** and click **RESTORE DEFAULT** to reset the NVIDIA base profile, restore the **Balanced** power plan (`5%` Core Parking), revert Auto Game Mode and pointer settings, and remove saved IFEO priority entries.
2. Optionally, open the **NVIDIA Control Panel** -> **Manage 3D settings** -> **Global Settings** -> **Restore** and click **Apply** to double-check driver defaults.

---

### 🔬 Is this file 100% safe?
Yes! If you are worried about security, the file has been analyzed on Jotti's malware scan with 0/13 scanners reporting malware, meaning major antivirus engines found no threats.

### 🔒 Antivirus False Positives
Heuristic alerts on standalone system utilities are typically caused by registry and power-management operations or packer/compiler signatures. You can inspect the source code and verify the file hash or scan report directly.

🔗 **Check the full safety report here:** [Jotti's Malware Scan Report](https://virusscan.jotti.org/it-IT/filescanjob/4socxgq6uk)

<img width="936" height="511" alt="NVSmoothPro_Jotti_Clean" src="https://github.com/user-attachments/assets/a7531ddf-cdf2-44d2-b1ce-655823d5fab4" />

---

## Author

Created and optimized by **Igor Borgacci (`ilborga70`)**.
