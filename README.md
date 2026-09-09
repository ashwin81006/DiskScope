# DiskScope

DiskScope is a disk space analyzer for Windows. It helps you see what files and folders are taking up space on your computer using an interactive desktop GUI with charts and tables.

The project is divided into two parts:
- **Backend (C++)**: A multithreaded directory scanner using Windows APIs to quickly scan folders and save the result as a JSON file.
- **Frontend (Python / PyQt6)**: A desktop application that reads the scan result and displays the data in tree views, tables, and pie charts.

---

## Features

- **Multithreaded Directory Scanning**: Uses C++ and the Win32 API (`FindFirstFileW` / `FindNextFileW`) with worker threads to scan folders faster than standard recursive scripts.
- **Interactive Dark Theme GUI**: Built with PyQt6 with a custom dark theme.
- **Storage Pie Chart**: Uses Matplotlib to display space distribution. Clicking on a slice opens a details tab for that folder.
- **Tree and Table Views**: Browse through directories to see sizes, file counts, folder counts, and timestamps.
- **Top Files List**: A dedicated tab showing the 50 largest files found during the scan.
- **Search and Filters**: Filter results by type (all, files, folders, or items > 100MB) or search by filename.
- **File Actions**: Basic file management from the app (Open, Show in File Explorer, Rename, Delete, and Copy Path).

---

## Tech Stack

- **C++17** (Win32 API, multithreading)
- **Python 3.10+**
- **PyQt6** (Desktop UI)
- **Matplotlib** (Charts)

---

## Project Structure

```text
DiskScope/
├── cpp_engine/
│   ├── main.cpp         # Scanner entry point
│   ├── scanner.cpp      # Multithreaded directory traversal and JSON output
│   └── scanner.h        # Node structure definition
├── frontend/
│   ├── main.py          # App entry point and theme setup
│   ├── ui/
│   │   └── main_window.py # Main window (tree, table, charts, file operations)
│   ├── controllers/     # Controller connecting UI to background scan worker
│   ├── workers/         # Background QThread worker running scanner.exe
│   └── models/          # Data models
├── app.manifest         # Windows administrator privilege manifest
├── app.rc               # Resource script to embed the manifest
├── requirements.txt     # Python dependencies
└── README.md
```

---

## How to Run

### 1. Prerequisites

Make sure you have the following installed:
- Python 3.10 or higher
- A C++ compiler such as MinGW (`g++`)
- Windows 10 or 11

### 2. Clone the Repository

```bash
git clone https://github.com/ashwin81006/DiskScope.git
cd DiskScope
```

### 3. Install Python Dependencies

```bash
pip install -r requirements.txt
```

### 4. Create the Output Folder

The scanner saves scan results to `output/scan_result.json`. Make sure the folder exists:

```bash
mkdir output
```

### 5. Compile the C++ Scanner

Compile `scanner.exe` in the root of the project using `g++`:

```bash
g++ -O3 -std=c++17 cpp_engine/main.cpp cpp_engine/scanner.cpp -o scanner.exe
```

*(Optional) If you want to enable administrator privileges to scan protected system folders:*
```bash
windres app.rc -O coff -o app.res
g++ -O3 -std=c++17 cpp_engine/main.cpp cpp_engine/scanner.cpp app.res -o scanner.exe
```
*Note: If you build with the manifest, you will need to run your terminal as Administrator.*

### 6. Run the Application

```bash
python frontend/main.py
```

Click **SELECT FOLDER** in the top bar to choose a folder or drive to scan.

---

## Notes

- **Empty Output Folder**: If a scan fails to load, ensure the `output` directory exists in the project root.
- **Permissions**: Scanning the entire `C:\` drive may encounter Windows permission restrictions on certain system folders unless the app is run as Administrator.
