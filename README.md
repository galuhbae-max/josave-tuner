# ⚡ JOSAVE TUNER — Professional Honda Motorcycle ECU Studio

<p align="center">
  <img src="app_icon.png" width="130" height="130" alt="JOSAVE TUNER logo" />
</p>

<p align="center">
  <b>A professional Honda motorcycle ECM remapping and flashing studio using K-Line (ISO 14230 / KWP2000).</b><br>
  Supports both <b>stock file reading (Flash Read / ROM Dump)</b> and <b>remapped file writing (Flash Write)</b> for all generations of <b>Keihin</b> and <b>Shindengen</b> ECUs.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/.NET-Framework%204.0%2B-blue.svg" alt=".NET Framework" />
  <img src="https://img.shields.io/badge/Protocol-K--Line%20ISO%2014230-brightgreen.svg" alt="Protocol" />
  <img src="https://img.shields.io/badge/Hardware-FTDI%20FT232R%20%2F%20COM-orange.svg" alt="Hardware" />
  <img src="https://img.shields.io/badge/Database-265%2B%20Models-purple.svg" alt="Database" />
  <img src="https://img.shields.io/badge/Tests-21%2F21%20Passed%20(100%25)-success.svg" alt="Tests" />
  <img src="https://img.shields.io/badge/Status-Production%20Ready-green.svg" alt="Status" />
</p>

---

## 🌟 Key Features

### 1. 📥 ECM Flash Read / ROM Dump
* Read and back up the original binary (`.BIN`) file from an ECM before tuning.
* Supports **Keihin** ECUs (64 KB and 96 KB ROM) and **Shindengen** ECUs (512 KB V850 / RH850 / RH850B flash ROM).
* Read files are verified byte-for-byte and can be opened in TunerPro for table editing.

### 2. 📤 ECM Flash Write and Automatic Recovery
* Automatically calculates and decodes the **dynamic seed-key** for each ECU.
* Decodes **Shindengen write and recovery keys** through the signature block.
* **Fast Write Mode at 62,500 baud** enables fast, secure flashing.
* Manages sector erasure and block writing, with checksum verification to help prevent ECU lockups and file corruption.

### 3. 🔌 Automatic USB Tuning-Cable Detection and Dual Status
* Detects an **FT232R USB UART / COM port** in real time when the tuning cable is connected to a computer.
* Clearly distinguishes between two connection states:
  * 🟢 **USB cable status:** Reports when the cable is connected and displays its serial number.
  * 🟡/🟢 **Vehicle ECM status:** Reports when the cable is connected to the motorcycle and the ignition is switched on with 12 V power available.

### 4. 🔧 ECM Diagnostics and Adaptations
* **Clear DTCs:** Clears stored diagnostic trouble codes and the flashing engine warning light using command `72 05 60 01 28`.
* **Reset ECM:** Resets fuel compensation and sensor-learning values using command `72 05 60 03 26`.
* **Reset Shindengen flash counter:** Returns the flash count to zero.

### 5. 🛠 Tuner Tools Suite
* **Unlock TunerPro XDF and ADX files:** Removes passwords using CryptoAPI (MD5 + RC4) and deletes the `<openpassword>` and `<modifypassword>` tags, allowing tuning tables to be opened.
* **Convert `.ACG` and `.ECU` files to `.BIN`:** Decrypts ROM files protected with Rijndael (AES) and restores them to standard binary format.
* **Calculate and repair checksums automatically:** Fixes BIN checksums for Keihin (8-bit) and Shindengen (32-bit little-endian) ECUs without connecting to an ECU.

### 6. 📚 Comprehensive ECM Database with 265+ Models
Includes a searchable database of more than 265 Honda motorcycle models from Thailand and across Asia, with instant search:
* **Wave Series:** Wave 110i (all years and part codes KWW, K03, K58, K1M), Wave 125i (windshield, Whale, LED, S4 K73, K34), Super Cub 110
* **Automatic Series:** PCX 150 (KZY, K36, K97), PCX 160 (K1Z), Click 110i, Click 125i (KZR, K59, K60), Click 160 (K2S), Scoopy i (KYT, K16, K2F), Zoomer-X, Lead 125 (K12, K2T), Giorno+ (K3M), ADV 150, ADV 160, Forza 300, Forza 350 (K1B)
* **Sport Series:** MSX 125 / SF (K26, K26-B01, 901), CBR 150R (KPP, K45, K45R), CBR 250R/300R, CBR 500R/650R, CB 650F, CRF 250/300, Sonic 125i, Monkey 125, Dax 125, CT 125

---

## 🖥 Project Architecture

```text
josave-tuner/
│
├── JosaveTuner.exe            # Ready-to-use GUI (Modern Dark Automotive Studio)
├── HondaFlashCLI.exe          # Command-line tool for terminal use
├── HondaFlashCore.cs          # Core protocol engine (K-Line, ISO 14230, crypto, FTDI driver)
├── EcmDatabase.cs             # Database of 265+ ECM models
├── HondaFlashForm.cs          # GUI source (Windows Forms with auto-resizing and hot-plug detection)
├── HondaFlashCLI.cs           # CLI source code
├── honda_flash.py             # Cross-platform Python source
├── TestRunner.cs              # 21 automated unit and integration tests
├── ecm_database.json          # ECM database in standard JSON format
├── DOCUMENTATION.md           # Detailed K-Line protocol and mathematical documentation
├── build.bat                  # Automated build and test script
├── ftd2xx.dll                 # FTDI Direct D2XX driver (32-bit / 64-bit compatible)
├── FTD2XX_NET.dll             # .NET wrapper for the FTDI driver
├── app.ico                    # High-resolution application icon
└── app_icon.png               # 3D metallic studio badge logo
```

---

## 🔌 K-Line Cable Hardware Pinout

Standard Honda 4-pin DLC tuning cable:

```text
         [ Honda 4-Pin DLC Connector ]
              ┌───────────────┐
              │  (1)     (2)  │
              │  (3)     (4)  │
              └───────┬───────┘
                      │
  ┌─────┬─────────────────────────────────────┬──────────────────────┐
  │ Pin │ Signal                              │ Connection           │
  ├─────┼─────────────────────────────────────┼──────────────────────┤
  │ (1) │ K-Line (data transmission)          │ K-Line wire          │
  │ (2) │ Ground (GND)                        │ Negative terminal (-)│
  │ (3) │ Battery +12 V (ignition power)      │ Positive supply (+12V)│
  │ (4) │ SCS (Service Check Short - optional)│ Leave unconnected    │
  └─────┴─────────────────────────────────────┴──────────────────────┘
```

> [!IMPORTANT]
> To communicate with the vehicle’s ECM, switch the ignition to ON or supply 12 V power to the ECM so its MCU can start and respond to K-Line signals.

---

## 🛠 Build Instructions

The Windows C# compiler (`csc.exe`) can be used directly, with no additional software installation required:

### Build the GUI application (`JosaveTuner.exe`)

```powershell
C:\Windows\Microsoft.NET\Framework64\v4.0.30319\csc.exe /nologo /target:winexe /win32icon:app.ico /out:JosaveTuner.exe /r:FTD2XX_NET.dll /r:System.Windows.Forms.dll /r:System.Drawing.dll HondaFlashCore.cs EcmDatabase.cs HondaFlashForm.cs
```

### Build the CLI application (`HondaFlashCLI.exe`)

```powershell
C:\Windows\Microsoft.NET\Framework64\v4.0.30319\csc.exe /nologo /target:exe /win32icon:app.ico /out:HondaFlashCLI.exe /r:FTD2XX_NET.dll HondaFlashCore.cs EcmDatabase.cs HondaFlashCLI.cs
```

### Or build and run all tests in one step

```powershell
.\build.bat
```

---

## 🧪 Automated Test Suite Results

Run the test suite using `TestRunner.exe`:

```text
===============================================================================
  JOSAVE TUNER - COMPREHENSIVE AUTOMATED TEST SUITE (K-LINE & FLASH ENGINE)
===============================================================================

[TEST] Checksum: 8-Bit Honda 2's Complement                         ... PASS
[TEST] Checksum: Keihin 8-Bit Total Checksum Auto-Fix               ... PASS
[TEST] Checksum: Shindengen 32-Bit Word Checksum Auto-Fix           ... PASS
[TEST] Crypto: Ar6 Table Mapping                                    ... PASS
[TEST] Crypto: ArG Stream Transformation                            ... PASS
[TEST] Crypto: Shindengen Write Key Calculation                     ... PASS
[TEST] Crypto: Shindengen Recovery Key Calculation                  ... PASS
[TEST] Database: 265+ Model Records Verification                    ... PASS
[TEST] Database: Lookup by Part Code & ECM ID                       ... PASS
[TEST] K-Line Diag: Connect & Query ECM ID (Keihin)                 ... PASS
[TEST] K-Line Diag: Connect & Query ECM ID (Shindengen)             ... PASS
[TEST] K-Line Diag: Query Flash Write Counter                       ... PASS
[TEST] K-Line Diag: Clear Diagnostic Trouble Codes (DTC)            ... PASS
[TEST] K-Line Diag: Reset ECM Adaptations                           ... PASS
[TEST] K-Line Diag: Reset Flash Counter (Shindengen)                ... PASS
[TEST] Flash Read (Dump): Keihin 64KB ROM Byte-for-Byte Verification ... PASS
[TEST] Flash Read (Dump): Shindengen ROM (Multi-Block) Byte Verify  ... PASS
[TEST] Flash Write: Keihin 64KB Flash Erase & Block Write Verify    ... PASS
[TEST] Flash Write: Shindengen Flash Erase & Block Write Verify     ... PASS
[TEST] Tools: TunerPro XDF/ADX Password Cleaner                     ... PASS
[TEST] Tools: Encrypted ACG / ECU Decryption Engine                 ... PASS

===============================================================================
  TEST RESULTS SUMMARY: 21 Passed, 0 Failed (100% Success Rate)
===============================================================================
```

---

## 💻 Command-Line Usage (CLI)

```powershell
# Check the connection and read ECM information
.\HondaFlashCLI.exe info

# Read the original ROM file from the ECM
.\HondaFlashCLI.exe read stock_backup.bin

# Write a remapped file to the ECM (high-speed mode)
.\HondaFlashCLI.exe write tuned_map.bin --fast

# Clear diagnostic trouble codes (DTCs)
.\HondaFlashCLI.exe clear-dtc

# Reset the ECM
.\HondaFlashCLI.exe reset-ecm

# Reset the Shindengen flash counter
.\HondaFlashCLI.exe reset-flash

# Repair the checksum in a BIN file
.\HondaFlashCLI.exe fix-checksum my_map.bin

# Unlock a TunerPro XDF / ADX file
.\HondaFlashCLI.exe unlock-xdf locked_definition.xdf

# Convert an .ACG or .ECU file to .BIN
.\HondaFlashCLI.exe convert-acg encrypted_rom.acg
.\HondaFlashCLI.exe convert-ecu encrypted_rom.ecu

# Search the model database
.\HondaFlashCLI.exe list-db Wave
```

---

## 📄 Disclaimer

* This software is intended for education, research, and engine performance tuning on race tracks or in closed-course environments.
* Fuel and ignition table adjustments can significantly affect safety and engine service life. Verify every BIN file before writing it to an ECU.

---

<p align="center">
  <b>⚡ JOSAVE TUNER — Built with precision for motorcycle tuners and developers.</b>
</p>