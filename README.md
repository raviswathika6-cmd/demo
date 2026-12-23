# demo

Playwright automation scripts (`web.py` and `playwrite.py`).

## Installation

### Prerequisites

- Python 3

### Steps

1. Clone the repository:

   ```bash
   git clone <repository-url>
   cd demo
   ```

2. Install the Playwright Python package:

   ```bash
   pip install playwright
   ```

3. Install the Chromium browser binaries:

   ```bash
   playwright install chromium
   ```

## Project Setup

### 1. Create and activate a virtual environment

```bash
python3 -m venv .venv
source .venv/bin/activate
```

On Windows (PowerShell):

```powershell
.venv\Scripts\Activate.ps1
```

### 2. Install dependencies

```bash
pip install playwright
playwright install chromium
```

### 3. Run the automation scripts

Both `web.py` and `playwrite.py` launch Chromium (`headless=False`), navigate to W3Schools, and save screenshots to the `screenshots/` directory:

```bash
python web.py
```

or:

```bash
python playwrite.py
```
