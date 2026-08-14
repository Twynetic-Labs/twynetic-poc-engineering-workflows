# Twynetic POC Engineering Workflows

## Purpose

This repository is the organization-level reusable workflow layer for the GitHub Actions POC. It centralizes CI and security policy so consuming repositories call shared workflows instead of duplicating workflow logic. Consumers retain their own event triggers and pass only required configuration.

## Current Reusable Workflows

### `python-ci.yml`

`.github/workflows/python-ci.yml` is invoked with `workflow_call`. It accepts an optional `python-version` input, which defaults to Python 3.11. Its `python-ci` job runs on `ubuntu-latest`, has `contents: read` permission, and uses `uv` to run:

```text
uv sync --locked
uv run black --check .
uv run ruff check .
uv run pytest -ra
```

Locked synchronization reproduces the consumer's `uv.lock`; Black checks formatting, Ruff checks lint rules, and Pytest executes the test suite.

### `security.yml`

`.github/workflows/security.yml` is also invoked with `workflow_call`. It defines independent `pip-audit`, Bandit, Trivy, and Zizmor jobs. Each current job has read-only `contents: read` permission, which is the least privilege required by the workflow as written.

| Scanner | Actual current behavior |
| --- | --- |
| `pip-audit` | Sets up Python 3.11 and `uv`, runs `uv sync --locked`, then runs `uvx pip-audit --strict`. |
| Bandit | Sets up Python 3.11 and runs `uvx bandit -r src -ll -ii`. |
| Trivy | Runs a filesystem scan for vulnerabilities, misconfigurations, and secrets. It evaluates `HIGH,CRITICAL`, returns exit code 1 for findings, ignores unfixed findings, and skips `.venv` and `__pycache__`. |
| Zizmor | Audits the consumer's GitHub Actions workflow security. |

The Bandit scanner command is:

```text
bandit -r src -ll -ii
```

`-ll` excludes Low-severity findings and `-ii` excludes Low-confidence findings. The workflow's Trivy action is SHA-pinned to `b6643a29fecd7f34b3597bc6acb0a98b03d33ff8` and its Zizmor action is SHA-pinned to `e673c3917a1aef3c65c972347ed84ccd013ecda4`. The checkout, Python setup, and uv setup actions currently use version tags rather than commit SHAs.

## Why Reusable Workflows

Reusable workflows provide organization-wide consistency, centralized policy, less duplicated YAML, easier maintenance, and a controlled rollout path. Consumer repositories only call the reusable workflow and configure their own triggers or supported inputs.

```text
Central reusable workflows
	|
	+---- twynetic-poc-python
	|
	+---- twynetic-poc-python-consumer
	|
	+---- future Twynetic repositories
```

## Security Hardening Performed

The POC deliberately included validation findings and remediation:

- Bandit behavior was verified with its existing threshold: a Low-severity `B602` `shell=True` finding was excluded by `-ll`, while the Medium-severity, High-confidence unsafe-pickle `B301` finding was detected. The Bandit command was not changed.
- Unsafe pickle usage was intentionally introduced in a consumer validation scenario. Bandit detected it, the security check failed, and the vulnerability was removed before later validation passed.
- An invalid Trivy action reference was found during testing. Central commit `c7e065a` corrected it and pinned the Trivy action to an immutable SHA.
- Zizmor identified mutable `@main` reusable-workflow references in a consumer. The consumer validation then changed those references to immutable commit SHAs, including central revision `c7e065aaadee2ec08762f543963ee107dd7c8cc5` for Python CI.

These were POC validation findings, not hidden failures. Immutable references prevent a moved branch or tag from silently changing a reviewed workflow or action revision.

## Validation

The reusable workflows were consumed by multiple repositories: `Twynetic-Labs/twynetic-poc-python` and `Twynetic-Labs/twynetic-poc-python-consumer`.

The POC records a final successful consumer validation for Python CI, pip-audit, Bandit, Trivy, and Zizmor. Local Git history verifies the consumer validation, remediation, pinning, and merge commits; it does not contain individual hosted GitHub Actions run IDs or logs.

## Current Scope

Implemented:

- Reusable Python CI workflow.
- Reusable Python security workflow.

Future phases, not missing implementation bugs:

- Container-release workflow.
- Deployment workflow.
- GPU and on-premises workflow.

## Handbook Alignment

| Handbook area | POC alignment |
| --- | --- |
| Centralized reusable workflows | Implemented through `workflow_call`. |
| Pinned Actions | Trivy and Zizmor are SHA-pinned; remaining actions need a broader pinning policy. |
| Security scanning | pip-audit, Bandit, Trivy, and Zizmor are implemented. |
| Least privilege | Current jobs declare `contents: read`. |
| Versioned reusable workflows | Consumer validation demonstrated immutable SHA references; organization-wide versioning policy remains pending. |
| Test/consumer rollout | Validated through the original POC and a second consumer repository. |

## Important Production Note

This repository currently represents the POC reusable workflow layer. Organization-wide rollout still requires review of governance, branch protection/rulesets, ownership, dependency automation, container release, deployment, and production SAST selection. The organization-wide standard is not yet fully finalized.

For the complete cross-repository POC record, see [docs/github-actions-poc.md](../twynetic-poc-python/docs/github-actions-poc.md).