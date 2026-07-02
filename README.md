# Windows Setup Guide

This guide will help you build and run the DPI Engine on Windows. Follow these steps exactly.

---

## Using Visual Studio Code

### Step 1: Install VS Code

1. Download from: https://code.visualstudio.com/
2. Install with default options

### Step 2: Install Extensions

1. Open VS Code
2. Click Extensions icon (left sidebar) or press `Ctrl+Shift+X`
3. Search and install:
   - **C/C++** (by Microsoft)
   - **C/C++ Extension Pack** (by Microsoft)

### Step 3: Install a Compiler

Follow **Option 2** above to install MinGW-w64, then continue here.

### Step 4: Open the Project

1. **File → Open Folder**
2. Select the `packet_analyzer` folder

### Step 5: Create Build Task

1. Press `Ctrl+Shift+P`
2. Type "Tasks: Configure Task" and select it
3. Select "Create tasks.json file from template"
4. Select "Others"
5. Replace content with:

```json
{
    "version": "2.0.0",
    "tasks": [
        {
            "label": "Build DPI Engine",
            "type": "shell",
            "command": "g++",
            "args": [
                "-std=c++17",
                "-O2",
                "-I", "include",
                "-o", "dpi_engine.exe",
                "src/dpi_mt.cpp",
                "src/pcap_reader.cpp",
                "src/packet_parser.cpp",
                "src/sni_extractor.cpp",
                "src/types.cpp"
            ],
            "group": {
                "kind": "build",
                "isDefault": true
            },
            "problemMatcher": ["$gcc"]
        }
    ]
}
```

6. Save the file

### Step 6: Build

Press `Ctrl+Shift+B` to build

### Step 7: Run

Open terminal in VS Code (`Ctrl+``) and run:

```cmd
.\dpi_engine.exe test_dpi.pcap output.pcap
```

---

## Troubleshooting

### Error: 'g++' is not recognized

**Cause:** MinGW not installed or not in PATH

**Fix:**
1. Make sure you installed MinGW-w64 (Option 2, Step 1)
2. Make sure you added to PATH (Option 2, Step 2)
3. Restart your computer
4. Open NEW terminal and try again

### Error: 'cl' is not recognized

**Cause:** Visual Studio compiler not in PATH

**Fix:**
1. Open "Developer Command Prompt for VS 2022" (search in Start Menu)
2. Navigate to project folder
3. Run the build command from there

### Error: Cannot find include file

**Cause:** Wrong directory or missing -I flag

**Fix:**
Make sure you're in the `packet_analyzer` folder:
```cmd
cd C:\full\path\to\packet_analyzer
dir include
```
You should see the .h files listed.

### Error: undefined reference to `std::thread`

**Cause:** Threading library not linked (MinGW)

**Fix:** Add `-pthread` flag:
```cmd
g++ -std=c++17 -pthread -O2 -I include -o dpi_engine.exe ...
```

### Program runs but crashes immediately

**Cause:** Missing input file

**Fix:** Make sure test_dpi.pcap exists:
```cmd
dir test_dpi.pcap
```

If missing, create it:
```cmd
python generate_test_pcap.py
```

(Requires Python installed)

### Error: Cannot open output file

**Cause:** Permission denied or file in use

**Fix:** 
1. Close any program that might have output.pcap open
2. Try a different output filename:
   ```cmd
   dpi_engine.exe test_dpi.pcap result.pcap
   ```

---

### Run Commands

```cmd
# Basic run
dpi_engine.exe input.pcap output.pcap

# With blocking
dpi_engine.exe input.pcap output.pcap --block-app YouTube --block-ip 192.168.1.50

# Custom thread count
dpi_engine.exe input.pcap output.pcap --lbs 4 --fps 4
```

---

## Getting Wireshark Captures

To test with real traffic:

1. Download Wireshark: https://www.wireshark.org/download.html

2. Install and open Wireshark

3. Select your network interface (usually "Wi-Fi" or "Ethernet")

4. Browse some websites for 30 seconds

5. Press the red square to stop capture

6. **File → Save As** → Choose "Wireshark/tcpdump/... - pcap"

7. Save as `my_capture.pcap`

8. Run DPI engine on it:
   ```cmd
   dpi_engine.exe my_capture.pcap filtered.pcap
   ```

---

