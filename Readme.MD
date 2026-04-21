# MEMBER 01 
# MBR Integrity Verifier and Recovery Tool

A Python-based digital forensics utility for reading, verifying, and recovering
Master Boot Record (MBR) data from forensic disk images and live physical disks.

---

## 1. Tool Overview

This tool provides raw sector-level access to disk structures critical in forensic
investigations — the Master Boot Record, Primary GPT Header, and Backup GPT Header.
The disk reading module (`core/disk_reader.py`) forms the foundation of the entire
tool. It handles all low-level I/O, extracting 512-byte sectors from forensic images
or live Windows physical drives and returning raw bytes for analysis by other modules.

Split forensic image formats (`.001` through `.00N`) as produced by FTK Imager are
fully supported. Segments are automatically detected and reassembled transparently —
no manual joining or preprocessing is required.

All functions follow a strict no-print, no-GUI rule. Every function returns raw bytes
only. Display and interpretation are handled by the GUI layer.

---

## 2. Installation Instructions

**Step 1 — Install Python 3.10 or higher**

Download from https://www.python.org/downloads/ and during installation make sure
to check "Add Python to PATH".

Verify the installation by opening a terminal and running:

```
python --version
```

**Step 2 — Set up the project folder**

Ensure the following structure exists on your machine:

```
DFProject/
├── core/
│   ├── __init__.py
│   └── disk_reader.py
├── images/
│   ├── clean_mbr.001
│   ├── clean_mbr.002
│   └── ... (through .018)
├── tests/
│   └── test_disk_reader.py
└── main.py
```

**Step 3 — Place forensic image segments**

Copy all split image segments into the `images/` folder. The tool will automatically
detect all numbered segments and read across them in order.

**Step 4 — No packages to install**

This module uses only Python's built-in standard library. There is nothing to install
via pip.

---

## 3. Dependencies and Prerequisites

This module has no external dependencies. It relies entirely on the following
Python standard library modules which come pre-installed with Python:

- `os` — file path resolution and size calculation
- `sys` — platform detection for live disk access
- `glob` — segment file discovery
- `struct` — reserved for binary parsing extensions

**Python 3.10 or higher is required.** Earlier versions will fail due to the use of
modern type hint syntax (`list[str]`, `dict`, etc.).

For live physical disk acquisition on Windows, the tool must be run with
Administrator privileges. No additional drivers or packages are needed.

---

## 4. Execution Steps

**Running the test suite (recommended first step):**

```
cd DFProject
python tests/test_disk_reader.py
```

This will run six tests covering segment detection, MBR reading, GPT header reading,
backup GPT reading, live disk access, and error handling. All results are printed
with PASS/FAIL indicators.

**Using the module in code:**

```python
from core.disk_reader import read_mbr_from_image

mbr = read_mbr_from_image("images/clean_mbr.001")
# mbr is exactly 512 raw bytes
```

**Live disk access on Windows (must run PowerShell as Administrator):**

```python
from core.disk_reader import read_mbr_from_live

mbr = read_mbr_from_live(drive_number=0)
# 0 = PhysicalDrive0, 1 = PhysicalDrive1, and so on
```

**Getting image metadata:**

```python
from core.disk_reader import get_image_info

info = get_image_info("images/clean_mbr.001")
# Returns total size, sector count, segment list, and split flag
```

---

## 5. Platform Compatibility

**Windows 10 / 11 (64-bit) — Fully supported**
All features work including live physical disk acquisition via `\\.\PhysicalDriveN`.
Administrator privileges are required for live disk access only.

**Linux — Partially supported**
Forensic image reading works fully. For live disk access, pass the raw device path
directly to `read_mbr_from_image()` instead of using `read_mbr_from_live()`:

```python
mbr = read_mbr_from_image("/dev/sda")
```

Root privileges may be required depending on device permissions.

**macOS — Partially supported**
Same as Linux. Use the device path approach:

```python
mbr = read_mbr_from_image("/dev/disk0")
```

`read_mbr_from_live()` will raise an `OSError` on non-Windows platforms by design.

---

## 6. Troubleshooting

**`FileNotFoundError` when running the test**
The image path in `tests/test_disk_reader.py` is set to `images/clean_mbr.001`.
Make sure your segment files are inside a folder named `images/` at the project root
and that the file is named exactly `clean_mbr.001`.

**`ValueError: only got N bytes`**
One or more image segments are missing or corrupted. Confirm that all 18 segments
are present in the `images/` folder and that none of them are 0 bytes in size.
Re-export the image from FTK Imager if segments are damaged.

**`PermissionError: Access denied to \\.\PhysicalDrive0`**
The script is not running with Administrator privileges. Close PowerShell, right-click
it, select "Run as administrator", navigate back to the project folder, and re-run
the test.

**`FileNotFoundError` on `\\.\PhysicalDrive0`**
The drive index may be wrong. Open Disk Management (`diskmgmt.msc`) to confirm which
physical drive number corresponds to the disk you want to read, then pass that number
to `read_mbr_from_live()`.

**`OSError: only supported on Windows`**
You called `read_mbr_from_live()` on Linux or macOS. Use `read_mbr_from_image()`
with the raw device path instead, as described in the Platform Compatibility section.

**Segments not being detected automatically**
The auto-detection looks for files sharing the same base name with purely numeric
extensions (`.001`, `.002`, etc.). If your files use a different naming convention,
rename them to follow this pattern or pass each path manually.