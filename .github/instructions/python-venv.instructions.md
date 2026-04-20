---
applyTo: "**"
---

## Python Virtual Environment Rules

These rules apply whenever working in a Python project or running any Python-related command.

### Before running any Python command

1. **Check if a virtual environment exists** — do not assume:
   ```sh
   find . -name "activate" -path "*/bin/activate" -not -path "*/.git/*" -not -path "*/node_modules/*"
   ```
2. **Locate it** — the venv may not be in the project root. In monorepos (e.g. `backend/` + `frontend/`), it will likely be inside a subdirectory. Use the `find` result to determine the correct path.
3. **Activate it once** before running any Python commands in that terminal session:
   ```sh
   source <path>/bin/activate
   ```
4. **Run all subsequent commands** in the same activated session — do not re-activate between commands.

### New terminal session

When a new terminal session is opened in a Python project, **activating the virtual environment is the first action** before anything else.

### Absolute path rule

**Never** invoke Python or pip using absolute paths into the venv directly:

```sh
# WRONG
venv/bin/python script.py
/path/to/project/venv/bin/pip install ...

# CORRECT
source venv/bin/activate
python script.py
pip install ...
```

### If no virtual environment is found

Report this to the user — do not proceed by falling back to the system Python. Ask whether to create one or if the venv is located elsewhere.
