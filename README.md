# Anvil

Sandboxed analysis runner for the [Citadel](https://github.com/sltcnb/citadel) pipeline. Runs heavy analyzers behind one typed contract and chains them in a DAG.

Tools like capa, FLOSS, oletools and exiftool each have their own arguments, output format and failure modes. Anvil puts them behind a single module contract so the pipeline calls them the same way and gets back `ForensicEvent` objects with `artifact_type: module_finding`. Modules run under resource limits with a seccomp profile, and can be cancelled mid-run.

## Install

```bash
pip install git+https://github.com/sltcnb/anvil
pip install git+https://github.com/sltcnb/citadel-contracts
```

Python 3.11 or newer. Individual modules need their underlying tool on `PATH`; a module whose tool is missing reports that rather than failing the run.

## Modules

| Module | Wraps |
|---|---|
| `pe_analysis` | PE header, section and import triage |
| `capa` | Mandiant capa capability detection |
| `floss` | FLOSS obfuscated string extraction |
| `strings`, `strings_analysis` | String extraction and scoring |
| `oletools`, `ole_analysis` | OLE and Office document macros |
| `exiftool` | Embedded metadata |
| `de4dot` | .NET deobfuscation |
| `malwoverview` | Multi-source reputation lookup |
| `grep_search` | Pattern sweep across case evidence |
| `access_log_analysis` | Web server log analysis |

Each module is a `*_module.py` file at the repo root declaring a
`MODULE_DESCRIPTION`. Modules are discovered at runtime rather than from a
static list, so the authoritative set for a running platform comes from the
Citadel API:

```bash
curl -s "$CITADEL_API/modules" | jq '.[].key'
```

Anvil is a library and installs no console script.

## Writing a module

Subclass the module contract from [citadel-contracts](https://github.com/sltcnb/citadel-contracts) and declare your parameters. Results are validated against `result.schema.json` before they leave the process, so a module that returns the wrong shape fails loudly rather than writing junk to the timeline.

```python
from citadel_contracts.module import BaseModule

class MyModule(BaseModule):
    key = "my_module"

    def run(self, target, params):
        return {"findings": [...]}
```

## Chaining

`pipeline.py` runs modules as a DAG, so a module can consume what an earlier one produced (unpack an archive, then scan the contents, then pull metadata from what matched).

## Sandboxing

Each run is bounded by CPU time, memory, process count and output size, with a seccomp profile applied. Redis carries the queue, the cancel flags and the streamed logs.

## Tests

```bash
pip install pytest jsonschema
pip install git+https://github.com/sltcnb/citadel-contracts
pytest -q
```

## License

[PolyForm Noncommercial 1.0.0](LICENSE). Run, modify and self-host it for any noncommercial purpose. Commercial use needs written authorization from the copyright holder; see [LICENSING.md](LICENSING.md).

This is a source-available license, not an OSI-approved open source license.

## Related

[Citadel](https://github.com/sltcnb/citadel) · [Sluice](https://github.com/sltcnb/sluice) dispatches module runs · [Augur](https://github.com/sltcnb/augur) for intel on what you find · [citadel-contracts](https://github.com/sltcnb/citadel-contracts)
