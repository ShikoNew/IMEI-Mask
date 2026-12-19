# IMEI Mask

An LSPosed module designed to hide (mask) the IMEI number from selected apps and system processes.

> **Important:** This is **strictly a software mask** and nothing more. The module does not modify modem partitions (EFS/NVRAM) or the real IMEI number visible to your mobile carrier.

---

## ✨ Features

* **3 masking levels** (including basic masking).
* **Hide IMEI** from selected apps and system services.
* **Experimental `getprop` spoofing** for selected properties to further mislead the system.

---

## 📋 Requirements & Installation

Installation requires the latest version of **LSPosed**, which you can download from the official repository:
👉 [https://github.com/lsposed/lsposed](https://github.com/lsposed/lsposed)

1. Download and install the **IMEI Mask** module.
2. Enable the module in the **LSPosed** manager.
3. Select the target apps in the module's **Scope**.
4. Reboot your device.

---

## ⚙️ System-level Masking

To mask the IMEI at the system level (e.g., for ADB/shell queries):

1. In the module's LSPosed **Scope**, add the **`com.android.shell`** package.
2. For better reliability, you can also grant root (**`su`**) permissions to the module.
3. **Reboot your device** for the changes to take effect.

---

## ⚠️ Disclaimer

This module operates strictly in RAM (at the Android API level) and is intended for privacy and testing purposes only. Disabling the module or rebooting without it restores all original values.
