# SteamworksPy Custom Fork Changelog

This fork of SteamworksPy contains several stability fixes and workarounds specifically designed to support the **LazyEngine** and other complex Python environments (like PyInstaller-compiled binaries).

## Changes Applied

### 1. Library Preloading Fixes
- Added explicit `cdll.LoadLibrary` for `libsteam_api.dylib` on macOS to fix library resolution issues.
- Added `os.add_dll_directory` for Windows (Python 3.8+) to ensure dependencies of `SteamworksPy(64).dll` are correctly resolved.
- Added explicit preloading of `steam_api.dll` / `steam_api64.dll` on Windows before loading the wrapper DLL, which prevents "module not found" errors when the DLLs are located in a PyInstaller `_MEIPASS` directory.

### 2. AppID Resolution
- Improved the `steam_appid.txt` lookup logic. It now correctly checks `sys._MEIPASS` when running from a frozen PyInstaller bundle.
- Added fallback support to read the AppID from the `STEAM_APP_ID` environment variable if the text file is missing.

### 3. Steam Input ctypes Workaround
- Modified the return type of `GetDigitalActionData` in `methods.py` from the struct `InputDigitalActionData_t` to a simple `c_uint16`. 
- **Reason:** On certain ABIs (like some x86_64 and ARM platforms), Python's `ctypes` fails to correctly return small structs by value. Since `InputDigitalActionData_t` is exactly 2 bytes (two 1-byte boolean fields), mapping it to a 16-bit integer successfully retrieves the state without causing segfaults or garbage data.

### 4. Interface Trimming
- Temporarily disabled (commented out) `MicroTxn` and `Input` wrapper classes in `__init__.py` to prevent initialization errors or unused overhead, as Steam Input is currently handled directly via raw ctypes calls or through alternative wrappers in LazyEngine.
- Removed several Workshop dependency-related callback bindings from `methods.py` and `structs.py` to streamline the API and prevent unresolved callback crashes.

### 5. Type Hinting / Argtypes
- Added missing `argtypes` and `restype` definitions to numerous methods in `methods.py` (e.g., `GetAchievement`, `GetStatInt`, `SetStatFloat`, `ClearAchievement`). This prevents segmentation faults that occur when `ctypes` guesses the wrong argument sizes (e.g., passing 64-bit pointers as 32-bit integers).
