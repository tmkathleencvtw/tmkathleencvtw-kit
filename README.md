# tmkathleencvtw-kit

Sort a folder of files into per-type subfolders.

Small, dependency-free Python utility package generated for day-to-day file chores.
Standard library only — no third-party imports.

## Install

```bash
pip install -e .
```

## Usage

```bash
python -m tmkathleencvtw_kit.cli --help
```

```python
from tmkathleencvtw_kit.core import TmkathleencvtwTool

tool = TmkathleencvtwTool()
print(tool)
```

## Layout

```
tmkathleencvtw_kit/
  __init__.py
  core.py
  cli.py
tests/
  test_core.py
```

## License

MIT © 2026 tmkathleencvtw
