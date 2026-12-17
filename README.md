# jofad-kid-stats

jofad-kid-stats exists because kid stats on JSON Web Tokens kept going wrong in our scripts.

Kid stats checks for JSON Web Tokens (python, single file, no dependencies)


## Documentation

- [Usage guide](./USAGE.md): commands, flags and exit codes
- [Design notes](./DESIGN.md): scope and the decisions behind the output format
- [FAQ](./FAQ.md): common questions about kid stats
- [Changelog](./CHANGELOG.md): what changed in each release
- [Examples](./EXAMPLES.md): sample inputs and the reports they produce
- [Releases](https://github.com/tahuq/jofad-kid-stats/releases) and [wiki](https://github.com/tahuq/jofad-kid-stats/wiki)

## The problem

Base64url drops padding, so standard base64 decoders may fail. That alone justifies a check. Add the fact that exp, nbf and iat are seconds since the epoch, not milliseconds.

## Setup

```sh
pip install git+https://github.com/tahuq/jofad-kid-stats
```

Zero dependencies; requires Python 3.10 or newer.

## Quick start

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

## Checks

- HS256 and RS256 confusion lets a public key be used as an HMAC secret.
- The payload is only encoded, not encrypted, unless it is a JWE.
- Alg none must be rejected, or anyone can forge a token.
- Clock skew between issuer and verifier needs a small leeway.

## Common questions

**Why not a full framework?**
This is meant to be dropped into a script without adding a dependency tree.

**Same input, same output?**
Yes, byte for byte.

**Large inputs?**
It reads tokens incrementally, so memory use stays low.


## Not supported

Regional variants are recognised but not normalised.

## Reporting issues

Open an issue with the smallest token that shows the problem.

## Reference

Base64url drops padding, so standard base64 decoders may fail. Exp, nbf and iat are seconds since the epoch, not milliseconds. HS256 and RS256 confusion lets a public key be used as an HMAC secret. The payload is only encoded, not encrypted, unless it is a JWE. Alg none must be rejected, or anyone can forge a token. Clock skew between issuer and verifier needs a small leeway.

## Example run

```
[FIXABLE] jofad-kid-stats token=1 base64url drops padding, so standard base64 decoders may fai
[FIXABLE] jofad-kid-stats token=2 exp, nbf and iat are seconds since the epoch, not millisecon
[WARN] jofad-kid-stats token=3 HS256 and RS256 confusion lets a public key be used as an HM
[WARN] jofad-kid-stats token=4 the payload is only encoded, not encrypted, unless it is a J
[OK] jofad-kid-stats token=5 alg none must be rejected, or anyone can forge a token
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Unclear input is flagged rather than interpreted. Results on stdout, errors on stderr. Everything is a command-line option.

## Releases

- 0.1.0 published as a GitHub release.
