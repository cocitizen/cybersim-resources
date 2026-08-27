# CyberSim resources contributor map

This repository owns current facilitation materials, their editable sources, and frozen resource releases.

CyberSim-UI is the default home for system-wide and ambiguously owned project knowledge. In a unified checkout, start with `../CyberSim-UI/AGENTS.md`. System decisions and planned work live in `../CyberSim-UI/docs/decisions.md` and `../CyberSim-UI/docs/cybersim-backlog.md`. If only this repository is available, use the corresponding files in the `cocitizen/CyberSim-UI` repository.

Resource-specific workflow remains authoritative here. Begin with `README.md`; use `RELEASES.md` only when freezing a resource packet for a specific event or milestone.

## Working conventions

- Before starting: identify the intended result, affected repositories, relevant constraints, and verification method.
- If pausing: preserve recoverable work and record what remains and the next action in the active backlog item or pull request.
- If finishing: verify exports and source files together, describe any checks not performed, and update durable documentation whose truth changed.
- Use each scenario's `current/` directory for approved printable files and `source/` for editable originals. Preserve stable filenames and use `_archive/` sparingly.
- Ask whether a scenario or resource change also alters application behavior, public website claims, or a system decision. Record compatible application scenario revisions when known.
- Do not publish a GitHub Release, upload files, or distribute materials without explicit authorization.
- Do not commit temporary exports, duplicate drafts, local backups, secrets, or private conversation/session state.

There is no general automated test suite for document resources. Perform proportionate visual, content, export, and print checks and record what was checked in the active work item.
