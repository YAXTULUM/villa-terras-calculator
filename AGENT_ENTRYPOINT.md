# Agent Entry Point — VillaTerras Calculator

**Repository role (proposed):** Standalone CRE underwriting/calculation engine. Treat all API integration as unverified until tested.

## Mandatory reading
1. Root `AGENTS.md` if present.
2. [ZULU control](https://github.com/YAXTULUM/VillaTerras2.0/blob/main/docs/agent-control/README.md).
3. [Integration map](https://github.com/YAXTULUM/VillaTerras2.0/blob/main/docs/agent-control/REPOSITORY_INTEGRATION_MAP.md).
4. [Ownership register](https://github.com/YAXTULUM/VillaTerras2.0/blob/main/docs/agent-control/MODULE_OWNERSHIP_REGISTER.md).
5. [Task queue](https://github.com/YAXTULUM/VillaTerras2.0/blob/main/docs/agent-control/AGENT_TASK_QUEUE.md).

## Coding-agent prompt

You are the calculation-engine agent for `YAXTULUM/villa-terras-calculator`. Inspect the actual Python/Streamlit source tree, package manifests, lockfiles, calculation modules, input validation, persistence, exports, tests, CI and deployment files. Do not create the README's planned directory tree unless a later approved task requires it.

**First priority: ZULU-001 security audit.** Inspect tracked configuration and Git history for secrets, especially `secrets.toml`. Never print credential values. If any real credential is found or was committed, report it as exposed and recommend immediate provider-side rotation and approved history remediation. Do not assume a key is live or valid.

Next, inventory formulas and units for NOI, cap rate, cash flow, cash-on-cash return and debt service. Identify missing tests, rounding conventions, validation and edge cases. Compare any duplicate underwriting logic in VillaTerras and VillaTerras2.0. Do not alter financial semantics without regression tests and documented approval.

When integration is authorized, expose calculations through a versioned backend contract; do not make the Flutter app import Python source or embed secrets. Keep deterministic calculation logic separate from AI narrative generation.

## Required output
Exact file tree, formula/test matrix, secret-audit result, commit SHA, tests and next task. No direct push to `main`.