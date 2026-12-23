# Dependency audit: 2026-12-23

Tracking: [brkpplr/todoist-api#2](https://github.com/brkpplr/todoist-api/issues/2).
Review by 2027-01-22.

GitHub Dependabot returned zero. The source imports `requests`, but there is
no dependency manifest or lockfile. Latest PyPI `requests` 2.34.2 returned
zero from `pip-audit` and OSV; the installed version remains unverified.
The README mentions `todoist-python`, but source does not import it. Keep the
issue open until actual runtime dependencies are declared and auditable.
