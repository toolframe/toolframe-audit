# Releasing toolframe-audit

The distribution name is `toolframe-audit`. The version is defined in `pyproject.toml`.
Release tags must exactly match `v<project.version>`. Ordinary CI never uploads
packages. The manual `publish.yml` workflow reruns validation and publishes only
artifacts produced by that successful run.

## Validate

Run from the repository with Python 3.14.7 and uv 0.12.8:

```sh
python3.14 scripts/validate_release.py --output build/release-dist
```

The output directory and its `-pypi` sibling must be new or empty. The latter
holds a manifest of selected PyPI package versions and wheel SHA-256 hashes.
Ubuntu resolves compatible stable releases and verifies the candidate wheel
and sdist in fresh consumer environments. macOS and the latest SDK check
consume the same candidate and verified PyPI wheels. The minimum SDK check uses
the declared lower bound. Its SQLite provider and the Core application's provider
come from the same selection as the latest SDK check, or an earlier compatible
release if the SDK constraints require one. When two checks select the same
version, their wheel hashes must match. Before upload, the publish job checks
the wheel and sdist against the producer’s `SHA256SUMS` and rejects extra files.

Ubuntu checks the package against the current compatible SDK. Five Core
worker scenarios use a separate selection that honors Core’s SDK requirement. They
install the candidate Audit wheel with the SQLite and authentication plugins
and the outbox producer fixture in disposable applications. A skipped test
fails package validation. The macOS job installs the same validated wheel and
checks its version, imports, and declared entry points.

Publish any newly required SDK version before the plugin. Compatible Core or SDK
updates alone do not require a plugin release. The coordinated order and native CLI channels are documented in
[Toolframe's release guide](https://github.com/toolframe/toolframe-core/blob/main/docs/releasing.md).

## Trusted Publishers

Create a GitHub environment named `pypi`. On PyPI, configure a normal or
pending Trusted Publisher with these values:

| Field | Value |
| --- | --- |
| Project | `toolframe-audit` |
| GitHub owner | `toolframe` |
| GitHub repository | `toolframe-audit` |
| Workflow filename | `publish.yml` |
| Environment | `pypi` |

If publishing from another owner, use that actual owner in the publisher binding.
Follow [PyPI's Trusted Publishing guide](https://docs.pypi.org/trusted-publishers/using-a-publisher/).
Only the publishing job receives `id-token: write`; no PyPI API-token secret is
needed. Configure environment reviewers and release-tag protections as appropriate.

## Publish and verify

After the release commit and matching tag are available remotely, manually run
`publish.yml` at the matching `v<project.version>` tag to publish to PyPI.
A branch or mismatched tag is rejected. Downloaded files are the artifacts from
that run; the publishing job does not rebuild them. Published files cannot be
replaced under the same version.

After PyPI publication, verify a clean installation:

```sh
uv venv --python 3.14.7 build/consumer
uv pip install --python build/consumer/bin/python 'toolframe-audit==0.2.1'
uv pip check --python build/consumer/bin/python
```

Test the specific artifact with dependencies from PyPI. Local artifact checks
alone do not demonstrate that the published package resolves correctly from
PyPI. Keep logs, hashes and exact revisions in CI artifacts or ignored local
evidence directories.
