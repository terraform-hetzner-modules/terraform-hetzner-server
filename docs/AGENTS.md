# AGENTS.md - `terraform-hetzner-server`

`terraform-hetzner-server` manages one Hetzner Cloud server, optional placement and network attachments. It is MIT licensed.
See `docs/CONTRIBUTING.md` for the development and release process.

## Repository tasks

Run these commands from the module root. Use the same engine for initialization, validation and testing.
Repeat the engine checks with `tofu` in place of `terraform`. Initialize and validate all four examples, both submodules, `tests/setup/` and each directory under `tests/fixtures/` separately.

| Task                         | Command                                                   |
| ---------------------------- | --------------------------------------------------------- |
| Check formatting             | `terraform fmt -check -recursive`                         |
| Initialize without a backend | `terraform init -backend=false -input=false`              |
| Validate the configuration   | `terraform validate`                                      |
| Run native tests             | `terraform test`                                          |
| Update the README tables     | `terraform-docs -c .github/linters/.terraform-docs.yml .` |
| Full gate before a commit    | `pre-commit run --all-files`                              |

Regenerate each submodule README with the same terraform-docs command, replacing the final `.` with its module path.
Run the full gate before every commit and run it again after a hook modifies files, until two runs in a row are clean.

## Conventions

- Edit this file, `docs/AGENTS.md`. The root `AGENTS.md` is a symbolic link to it.
- Commits are Conventional Commits: a header, objective bullet points of the changes, one paragraph giving the reason, and footers only for `Fixes #<issue>`,
  `Closes #<issue>` and `BREAKING CHANGE:`. Lines wrap at 72 columns, and no message carries an AI co-author trailer. The scopes are listed in
  `docs/CONTRIBUTING.md`.
- Commit locally as you go. Never push, tag, release or publish without explicit authorization for that act.
- Ask before adding any dependency, with its version, license, transitive cost and the standard-library alternative.
- Documents describe the project as it is. Maintainer history and decision narratives do not belong in this repository.
- Keep the Registry README in plain Markdown. Include a self-contained Usage example and link runnable examples.
  Generate the reference tables and provider coverage as described under "Development checks" in `docs/CONTRIBUTING.md`. Never hand-edit their output.
- American English throughout.

## Readable code

A person has to be able to read and audit everything here.

- Write for the next reader. Plain beats clever, and nothing is abstracted before a second use needs it.
- One function does one thing, and its name says what. Nest at most three levels deep and return early.
- Comments explain why, not what.
- Keep changes small enough to review in one sitting. Nothing is merged until a person has read and understood it.
- Indent with two spaces in data, configuration, shell and web files, and with four in other programming languages. Use tabs only where a tool requires them.
- For everything else, follow the Google Style Guides, or the language's community standard where Google has none.

## Module interfaces and tests

- Use native HCL and HashiCorp's Terraform style guide. Keep provider configuration and credentials in the calling root.
  Each independently initialized fixture declares its engine requirements and provider sources.
- Keep image selection separate from an explicit image name or ID. Use either an existing placement group or a managed group.
  With `create_server = false`, skip lookups, group creation and network attachments and return null server outputs.
- Preserve the v1 cloud-init payload byte for byte. Raw `user_data` takes precedence. Keep rendering controlled by
  `cloud_init_enabled` so unknown payloads never determine counts.
- Choose one network interface per server. Inline networks are available at boot. Keyed `network_attachments` follow
  server creation and require exactly one network or subnet ID each. Use their output when callers need completed attachments.
- Stage new Terraform files before testing directory discovery. Use native tests with a mocked `hcloud` provider
  and the real `cloudinit` provider for local payload rendering.
  Keep live acceptance separate and leave infrastructure changes to the owner.

## Security review rules

- No secret is accepted as a flag or passed as a process argument, and none is written to a log.
- TLS verification is never disabled to get past a failure.
- Downloaded executables are verified against a trusted hash or signature before they run; no code evaluates a constructed command string.
- Use synthetic user data in fixtures. Keep the rendered cloud-init payload sensitive. Keep state and lock files out of this module.
- Never quote anything from the gitignored `secrets/` directory in commits or issues.

## Layout

- The root holds the public module in `main.tf`, `locals.tf`, `variables.tf`, `outputs.tf` and `versions.tf`.
- `.github/` holds CI, linter settings, dependency updates, ownership and issue templates.
- `docs/` holds contributor and upgrade guidance, planned work, resource ownership in `ARCHITECTURE.md` and the generated `SCHEMA.md`.
- `modules/placement-group/` manages placement groups. `modules/snapshot/` owns manual snapshots and has its own schema report.
- `examples/basic/` and `examples/full/` cover server settings. `examples/network-attachments/` and `examples/snapshot/` show independent resources.
- `tests/setup/` renders the v1 payload. `tests/fixtures/` covers compatibility, computed user data and computed network attachments.
