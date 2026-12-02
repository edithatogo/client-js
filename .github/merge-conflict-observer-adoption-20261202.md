# Source-only merge-conflict observer adoption

## Scope and source

This caller applies to `edithatogo/client-js` on `master`, starting from
commit `8c236ebd8aeb3194addd1eb345ba3f0ef0c9c521` and tree `76fe010644493a683467090b336a4ade48465fa7`. It belongs to the
repositories-with-open-PRs cohort; no assertion that every current PR is
conflict-free is made.

This maintenance caller applies only to this SMART on FHIR JavaScript client fork. Browser and Node APIs, authorization behavior, FHIR mappings, dependency versions and generated distribution files retain their existing scope. No FHIR server, patient resource, authentication flow, browser application or application dependency installation is used.

Both central references select
`edithatogo/repository-standards@815472862ddc38564816363f1d7d98a9a83306dd`. The reusable workflow
has Git blob `8f05c4e0f48445c1c45da0027a9f3541a2dd49f2`. The caller grants
only `contents: read` and `pull-requests: read`, with no local checkout, steps
or inherited secrets. The shared job checks out its fixed central source
without persisted credentials, reads current metadata and may acquire bounded
public Git objects to prepare at most two isolated proposals within 12 minutes.
Repository writes, PR publication, merging, model execution and automatic
consumer acceptance remain outside that authority.

PR changes, default-branch pushes, eligible workflow wake-ups, daily checks and
manual invocation request reconciliation. The three reconciliation workflow
names are excluded from self-triggering. Serial GitHub concurrency may coalesce
pending events and does not promise a separate run for every event.

## Ownership and source validation

Complete current open-PR file inventories were checked: #4 (`f3f9cb819606`), #3 (`57dfee7d3a2a`), #2 (`b5233235246f`). None of the prepared
paths overlaps them. Existing workflows, native source, settings, required checks
and scientific or data controls are preserved.

Preparation used only exact root/GitHub/workflow tree metadata and the small
applicable text files. Native Git independently reconstructed every changed
ancestor's original tree identity before creating the scoped maintenance tree.
Unchanged subtree and blob identities are retained without acquiring their
payloads. This is a bounded source view, not a complete working checkout.

The caller passed actionlint 1.7.12 and offline/pedantic Zizmor 1.31.1. Exact
canonical-source/caller checks retain the same 16 rejected source, permission,
execution, checkout, timeout and event-boundary negative controls. The
prepared files passed the existing pinned Gitleaks 8.30.1 staged scanner in a
disposable source view, using the unchanged shared configuration. Repository
ignore files and inline allowances cannot waive that check. This does not
claim full-history privacy or native application-suite qualification.

The existing NodeJS matrix runs npm ci --legacy-peer-deps, npm run build --if-present and npm test on Node 18/20/22; Browser Tests builds and runs npm run nightwatch. Those native application checks are not run in this bounded source view and remain required where selected by repository CI. No full-history privacy or runtime compatibility result is inferred from caller validation. Open PR #3 owns the proposed PR template, which is not treated as merged guidance.

## Integration and rollback

- [x] Prepare the scoped source change and exact tree/file evidence.
- [ ] Recheck the latest default head and active PR paths before publication.
- [ ] Pass applicable checks and integrate through the normal repository process.
- [ ] Observe a receiving-default-branch run before reporting deployment complete.

Rollback removes this caller. No upstream contribution, local-computer
installation, runtime migration, data release or additional authority is implied.

## Applicable source context

- [README.md](https://github.com/edithatogo/client-js/blob/8c236ebd8aeb3194addd1eb345ba3f0ef0c9c521/README.md)
- [package.json](https://github.com/edithatogo/client-js/blob/8c236ebd8aeb3194addd1eb345ba3f0ef0c9c521/package.json)
- [.nvmrc](https://github.com/edithatogo/client-js/blob/8c236ebd8aeb3194addd1eb345ba3f0ef0c9c521/.nvmrc)
- [.github/workflows/browser.yml](https://github.com/edithatogo/client-js/blob/8c236ebd8aeb3194addd1eb345ba3f0ef0c9c521/.github/workflows/browser.yml)
- [.github/workflows/node.yml](https://github.com/edithatogo/client-js/blob/8c236ebd8aeb3194addd1eb345ba3f0ef0c9c521/.github/workflows/node.yml)
- [.github/workflows/privacy-secrets.yml](https://github.com/edithatogo/client-js/blob/8c236ebd8aeb3194addd1eb345ba3f0ef0c9c521/.github/workflows/privacy-secrets.yml)
