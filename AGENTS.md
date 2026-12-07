# Contributor and agent instructions

- Read the project README and applicable AGENTS.md before changing files.
- Respect the user's approved scope. Explain proposed actions and obtain permission before starting each new stage; approval for a stage covers its described actions.
- The medical IoT project has completed approved Stage 6 gateway validation, bounded Redis Streams admission and MQTT acknowledgement/recovery tests. Stage 7 and later stages require explicit permission; cloud deployment remains unapproved.
- Keep credentials, private keys, local environment files, generated data, and patient data out of Git.
- Preserve existing files and user changes. Do not rename projects without permission.
- Use short-lived work branches and focused commits. Review staged changes before committing.
- Explain non-obvious decisions in comments or documentation and verify changes with appropriate checks.
- Report what changed, how it was verified, and unresolved limitations honestly.

## Portfolio structure

- This repository is the entry point; each project directory is an independent repository tracked as a Git submodule.
- Commit and push child changes before updating their recorded commit in this parent repository.
- Preserve submodule paths, including existing spaces and spelling.
