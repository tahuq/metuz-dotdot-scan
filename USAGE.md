# Using metuz-dotdot-scan

This usage guide shows how to run metuz-dotdot-scan on file paths, from a one-off dotdot scan check to a step in a CI job.

```sh
python -m metuz-dotdot-scan sample.path
```

From code:

```python
from main import run

code = run(["--stop", "sample.path"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Command-line options

| Option | Effect |
|---|---|
| `--json` | emit a JSON array of findings |
| `--from-stdin` | take input on standard input |
| `--first N` | check only the first N paths |
