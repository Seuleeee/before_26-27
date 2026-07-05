# before-26-27

## uv setup guide
This project is set up for Python 3.12+ and uses uv to manage the environment and dependencies.

## 1. Install uv

### Windows
If you use PowerShell:

```powershell
winget install --id=astral-sh.uv -e
```

Or:

```powershell
powershell -ExecutionPolicy ByPass -c "irm https://astral.sh/uv/install.ps1 | iex"
```

### Linux

```bash
curl -LsSf https://astral.sh/uv/install.sh | sh
```

### macOS

```bash
curl -LsSf https://astral.sh/uv/install.sh | sh
```

Verify the installation:

```bash
uv --version
```

## 2. Create and activate a virtual environment

From the project root:

```bash
uv venv
```

### Windows
PowerShell:

```powershell
.venv\Scripts\Activate.ps1
```

Command Prompt:

```bat
.venv\Scripts\activate.bat
```

### Linux and macOS

```bash
source .venv/bin/activate
```

## 3. Install dependencies

This project already declares dependencies in pyproject.toml. To install them into the environment:

```bash
uv sync
```

## 4. Add or remove packages with uv

To add a package:

```bash
uv add numpy
```

To add a development-only package:

```bash
uv add --dev pytest
```

To remove a package:

```bash
uv remove numpy
```

When you add or remove packages, uv updates pyproject.toml and the lock file automatically.

## 5. Manage pyproject.toml

The project metadata and dependency list are stored in pyproject.toml.

Typical workflow:

```bash
uv add package-name
uv sync
```

If you want to edit pyproject.toml manually, make sure to refresh the environment with:

```bash
uv sync
```

## 6. Run the included files

Run the main example script:

```bash
uv run python main.py
```

If you want to run another Python file in the project:

```bash
uv run python path/to/file.py
```

If you need Jupyter for notebooks:

```bash
uv run jupyter notebook
```

## 7. Useful uv commands

```bash
uv sync          # install dependencies from pyproject.toml
uv run python    # run Python in the project environment
uv add <pkg>     # add a dependency
uv remove <pkg>  # remove a dependency
uv lock          # create or update the lock file
```
