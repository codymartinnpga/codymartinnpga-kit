# codymartinnpga-kit

Validate JSON files and print a normalized form.

Small, dependency-free Python utility package generated for day-to-day file chores.
Standard library only — no third-party imports.

## Install

```bash
pip install -e .
```

## Usage

```bash
python -m codymartinnpga_kit.cli --help
```

```python
from codymartinnpga_kit.core import CodymartinnpgaTool

tool = CodymartinnpgaTool()
print(tool)
```

## Layout

```
codymartinnpga_kit/
  __init__.py
  core.py
  cli.py
tests/
  test_core.py
```

## License

MIT © 2026 codymartinnpga
