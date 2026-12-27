---
id: TASK-18
title: Let Node, npm and Git decide which certificates to trust
status: Done
assignee:
  - '@claude'
created_date: '2026-12-27T14:28:12Z'
updated_date: '2026-12-27T14:37:45Z'
field_updated_at:
  content: '2026-12-27T14:37:45.237Z'
  status: '2026-12-27T14:37:45.237Z'
labels: []
dependencies: []
references:
  - https://github.com/MrLesk/groma.md/pull/302
modified_files:
  - .github/workflows/check.yml
  - .github/workflows/groma-demo.yml
  - CONTRIBUTING.md
  - README.md
  - action.yml
  - comparison.mjs
  - examples/pages.yml
  - examples/pull-request.yml
  - package.json
  - prepare-trust.mjs
  - publish/action.yml
  - publish/publish.mjs
  - test/fixtures/certificate-trust/README.md
  - test/fixtures/certificate-trust/compromised-cas.json
  - test/fixtures/certificate-trust/incident-server-aaa.pem
  - test/fixtures/certificate-trust/incident-server-emudhra.pem
  - test/fixtures/certificate-trust/other-registry-ca.pem
  - test/fixtures/certificate-trust/other-registry-server.pem
  - test/fixtures/certificate-trust/registry-ca.pem
  - test/fixtures/certificate-trust/registry-server-key.pem
  - test/fixtures/certificate-trust/registry-server.pem
  - test/fixtures/certificate-trust/rejected-registry-ca.pem
  - test/fixtures/certificate-trust/trusted-compromised-cas.pem
  - test/fixtures/certificate-trust/trusted-registry-ca.pem
  - test/publication-trust.test.mjs
  - test/publish.test.mjs
  - test/trust.test.mjs
  - test/workflow-node-trust.test.mjs
  - trust-bootstrap.cjs
type: chore
ordinal: 18000
workflow_history:
  - at: '2026-12-27T14:28:12Z'
    status: In Progress
  - at: '2026-12-27T14:34:33Z'
    checked: {ac: [1, 3, 4, 5]}
  - at: '2026-12-27T14:37:45Z'
    from: In Progress
    status: Done
    checked: {ac: [2]}
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Since the certificate incident of October 2026 the Action carries its own certificate filter, forces exact Node and npm versions and changes the certificate settings of Git. Alex decided that Groma is not responsible for updating the software of its users. Node, npm and Git already maintain their own list of trusted certificates and read the private certificates that a user configures. The filter also copies about 300 lines of script into every workflow example. Groma removes the same filter in https://github.com/MrLesk/groma.md/pull/302.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 The Action, the publisher, the workflows and the examples contain no certificate step, no certificate settings and no forced npm version. Pinned action versions stay.
- [x] #2 The Action installs the chosen Groma version with plain npm and runs its installed launcher on Linux, macOS and Windows.
- [x] #3 Workflows copied from an older example, including their certificate step, still build and publish without edits.
- [x] #4 The publisher still sends its token only as the header for the GitHub server and keeps the Git settings it inherits.
- [x] #5 README and CONTRIBUTING describe the Action without certificate handling and tell people with an older example what they can delete.
<!-- AC:END -->

## Implementation Plan

<!-- SECTION:PLAN:BEGIN -->
1. Delete the two certificate scripts, their step in both Actions and the inline copy in the workflows and examples, with every certificate setting.
2. Install Groma with plain npm in action.yml. Keep GROMA_CLI, because groma.mjs starts the launcher with Node and Node cannot start the npm wrapper on Windows (TASK-12).
3. Let the publisher and the comparison pass the inherited environment to Git. The publisher only adds its token header after the Git settings that the workflow already passes.
4. Remove the tests and fixtures of the filter. Move the one check that protects remaining behavior (inherited Git settings and the token header) to test/publish.test.mjs.
5. Update README, CONTRIBUTING and engines.node.
6. Run the unit tests, then the real steps of check.yml and publish/action.yml locally, also in the environment that the certificate step of an older example leaves behind.
<!-- SECTION:PLAN:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
Decisions
- Node is the floating major 26 in both Actions and in check.yml. npm is the one that comes with Node.
- The check that fetch and push URL are the same is gone. It only stopped a push URL rewrite from going around the filter, which selected its certificates for the fetch URL. A local test with two servers shows that Git does not send the token header of the publisher to the other server.
- The own check of GIT_CONFIG_COUNT is gone. Git reports a wrong count itself: "bogus count in GIT_CONFIG_COUNT". The value -1 becomes 0 in the publisher and then the header is missing, but every earlier Git command of such a job already stops.
- engines.node is >=24, the value before TASK-11. The tests also pass on Node 20.19.6 on macOS, but Node 20 does not expand the pattern test/*.test.mjs itself, and cmd on Windows does not either.

Evidence
- npm run check: 33 of 33 pass on Node 24.13.0 and 26.15.1. Before the change 62 tests ran, with 6 failures on 24.13.0 and 5 on 26.15.1, all in the deleted test/trust.test.mjs.
- Criterion 1: search for certificate words and versions finds only the README sentence and the Git settings in test/groma.test.mjs. All YAML files parse without anchors. The pinned action versions are the same as before; actions/github-script is no longer used.
- Criterion 2 (open until CI): the release-smoke job of check.yml passes locally on macOS with Groma 0.7.8 from npm, with its exact shell text. With a Windows path from npm root the step writes C:\npm\...\node_modules/groma.md/cli.cjs unchanged. Linux and Windows need the Check workflow.
- Criterion 3: the same job and the store and link steps of the publisher pass after the certificate step of the v1.2.2 example and of the example on main (the same since v1.2.3), with NODE_OPTIONS=--use-openssl-ca.
- Criterion 4: 12 inherited Git settings stay, the header becomes number 13, and Git resolves it only for https://github.com. The token is in no command line. The new unit test fails when the count is ignored.
- Criterion 5: README names what people with an older example can delete. CONTRIBUTING has no certificate or npm version text.

Limit
- Before this change the Action also gave Node the certificates of the operating system. A self-hosted runner whose company certificate is only installed there must now set NODE_USE_SYSTEM_CA=1 or NODE_EXTRA_CA_CERTS. Workflows with the old certificate step still export it.

- Criterion 2: the Check workflow of https://github.com/MrLesk/groma.md-action/pull/16 passes on Linux, macOS and Windows. Its release-smoke job installs Groma 0.7.8 with plain npm and runs a scan, an export and a comparison.
<!-- SECTION:NOTES:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
The Action, the publisher and the examples no longer filter certificates or force an npm version. Node, npm and Git use their own settings again. Workflows copied from an older example keep working, and the README says what they can delete.
<!-- SECTION:FINAL_SUMMARY:END -->
