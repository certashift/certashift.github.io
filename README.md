# CertaShift — branded Pages publisher

Public website: [certashift.github.io](https://certashift.github.io/) (deployment is verified separately).

This is a deployment-only Apache-2.0 repository for the free GitHub organization named **certashift**. The [canonical CertaShift project](https://github.com/certashift/certashift) owns the engineering source, technical handbook and engineering tickets; the original project board remains with its owner. The engineering repository transferred to the organization on 2026-12-24 JST without changing its repository ID or history. During migration stabilization, the publisher still reads reviewed website assets from protected engineering main. No duplicate website source, paid service, domain registration or external credential is needed.

## Architecture

    Canonical issue -> reviewed PR -> protected main
                            |
                            v
    Publisher workflow -> validate website + fixtures + tests
                            |
                            v
    Exact source SHA -> scoped Pages artifact -> github-pages
                            |
                            v
                    certashift.github.io

The workflow reads only the canonical public main branch with no persistent checkout credentials; validates the exact checkout; copies only website files, LICENSE, NOTICE and source.json to the artifact. `source.json` records the canonical repository (`certashift/certashift`), source commit, publisher commit and Actions run. The workflow checks all four fields before staging an artifact. PRs validate but cannot upload or deploy. The protected github-pages environment permits main only. Pages deployment permissions are isolated to the deployment job. Actions are pinned to verified revisions.

## Development policy

- Publisher changes require a local open issue and a feature-branch PR, using a separate line such as Refs #1 or Closes #1. The linked-issue validator rejects missing, closed or invalid references.
- Required CI gate must pass. No direct pushes, forced updates or main deletion; squash-only merges and all conversations resolved.
- A separate peer-review rule requires independent approval, except the temporary exact-owner PR-only review exception. Remove the exception when another trusted maintainer can review changes. Never bypass mandatory PR/CI rules.
- Until a separately reviewed website-source migration is complete, website content changes belong to the canonical engineering repository through its existing tickets and protected PR workflow. Do not duplicate or hand-edit the rendered website here.

## Publish and verify

The workflow runs on publisher main pushes, daily to refresh reviewed canonical main, or an explicit workflow dispatch on main. There are no inputs allowing an arbitrary source branch. A failed validation does not publish. To roll back, revert the relevant source change through a ticket and reviewed PR, then dispatch the publisher from main. The default free GitHub-hosted runner and public GitHub Pages are used; no paid compute or commercial production service is configured.

After each publishing change merges, verify the [Actions run](https://github.com/certashift/certashift.github.io/actions), website root, all four sections and [source.json](https://certashift.github.io/source.json). The canonical rollout is tracked in [issue #29](https://github.com/certashift/certashift/issues/29). Initial branded deployment was verified in publisher issue [#1](https://github.com/certashift/certashift.github.io/issues/1). The organization checkout and provenance correction is tracked separately in [#3](https://github.com/certashift/certashift.github.io/issues/3). Verify that the manifest repository is `certashift/certashift` and both commit IDs match the reviewed revisions in the successful run.

The source project explicitly credits Bijux Atlas in its NOTICE and provenance documentation. No copied Atlas implementation is claimed. The site describes pre-alpha research; it is not a production verifier or a performance claim.
