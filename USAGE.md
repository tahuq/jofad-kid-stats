# Using jofad-kid-stats

This usage guide shows how to run jofad-kid-stats on JSON Web Tokens, from a one-off kid stats check to a step in a CI job.

```sh
python -m jofad-kid-stats sample.jwt
```

From code:

```python
from main import run

code = run(["--stop", "sample.jwt"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Command-line options

| Option | Effect |
|---|---|
| `--from-stdin` | take input on standard input |
| `--no-output` | only the exit status matters |
| `--first N` | check only the first N tokens |
| `--apply` | write fixes to a new file |
| `--stop` | halt after the first failing check |
