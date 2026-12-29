# Chat History - ace-run (sase-264.1.2--mon-3)

- **TIMESTAMP:** 2026-12-28 12:03:37 EST
- **MODEL:** codex/gpt-6.3-astra
- **AGENT:** sase-264.1.2--mon-3

## Prompt

sase monitor start --command 'gh run watch 52318855821 --repo sase-org/sase --interval 60 --compact --exit-status' --reason 'Resume watching the approved 0.20.0 rehearsal on release/v0.20.0-2 after confirming mode and SHA from the identity log.'

## Response

sase: running unwrapped (no profile (monitor.tool_wrap is verify))
Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0-2 Release · 52318855821
Triggered via workflow_dispatch about 10 minutes ago

JOBS
✓ identity in 1m39s (ID 161808113955)
✓ build in 42s (ID 161809190486)
* exercise-legs (macos-latest, wheel) (ID 161809679198)
✓ qualify-prepare in 27s (ID 161809679240)
* exercise-legs (macos-latest, sdist) (ID 161809679330)
✓ exercise-legs (ubuntu-latest, wheel) in 1m10s (ID 161809679493)
✓ exercise-legs (ubuntu-latest, sdist) in 53s (ID 161809679507)
- stash in 0s (ID 161809681642)
✓ qualify-ci / prepare in 24s (ID 161810032353)
- qualify-ci / release-core-floor-smoke (ID 161810035966)
- qualify-ci / docs-build (ID 161810036330)
* qualify-ci / build-core / build-core (ID 161810354150)
  * Build macro LSP

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
build: .github#4

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0THcyawAAAADUCpVJMwbaSKnc2oA7hiO+Q08xRURHRTE3MTYARWRnZQ==
build: .github#7

! Failed to restore: Cache service responded with 400
build: .github#24

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-prepare: .github#9

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, wheel): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, sdist): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / prepare: .github#10

Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0-2 Release · 52318855821
Triggered via workflow_dispatch about 11 minutes ago

JOBS
✓ identity in 1m39s (ID 161808113955)
✓ build in 42s (ID 161809190486)
* exercise-legs (macos-latest, wheel) (ID 161809679198)
✓ qualify-prepare in 27s (ID 161809679240)
* exercise-legs (macos-latest, sdist) (ID 161809679330)
✓ exercise-legs (ubuntu-latest, wheel) in 1m10s (ID 161809679493)
✓ exercise-legs (ubuntu-latest, sdist) in 53s (ID 161809679507)
- stash in 0s (ID 161809681642)
✓ qualify-ci / prepare in 24s (ID 161810032353)
- qualify-ci / release-core-floor-smoke (ID 161810035966)
- qualify-ci / docs-build (ID 161810036330)
* qualify-ci / build-core / build-core (ID 161810354150)
  * Build macro LSP

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
build: .github#4

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0THcyawAAAADUCpVJMwbaSKnc2oA7hiO+Q08xRURHRTE3MTYARWRnZQ==
build: .github#7

! Failed to restore: Cache service responded with 400
build: .github#24

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-prepare: .github#9

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, wheel): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, sdist): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / prepare: .github#10

Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0-2 Release · 52318855821
Triggered via workflow_dispatch about 12 minutes ago

JOBS
✓ identity in 1m39s (ID 161808113955)
✓ build in 42s (ID 161809190486)
* exercise-legs (macos-latest, wheel) (ID 161809679198)
✓ qualify-prepare in 27s (ID 161809679240)
* exercise-legs (macos-latest, sdist) (ID 161809679330)
✓ exercise-legs (ubuntu-latest, wheel) in 1m10s (ID 161809679493)
✓ exercise-legs (ubuntu-latest, sdist) in 53s (ID 161809679507)
- stash in 0s (ID 161809681642)
✓ qualify-ci / prepare in 24s (ID 161810032353)
- qualify-ci / release-core-floor-smoke (ID 161810035966)
- qualify-ci / docs-build (ID 161810036330)
* qualify-ci / build-core / build-core (ID 161810354150)
  * Build macro LSP

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
build: .github#4

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0THcyawAAAADUCpVJMwbaSKnc2oA7hiO+Q08xRURHRTE3MTYARWRnZQ==
build: .github#7

! Failed to restore: Cache service responded with 400
build: .github#24

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-prepare: .github#9

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, wheel): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, sdist): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / prepare: .github#10

Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0-2 Release · 52318855821
Triggered via workflow_dispatch about 13 minutes ago

JOBS
✓ identity in 1m39s (ID 161808113955)
✓ build in 42s (ID 161809190486)
* exercise-legs (macos-latest, wheel) (ID 161809679198)
✓ qualify-prepare in 27s (ID 161809679240)
* exercise-legs (macos-latest, sdist) (ID 161809679330)
✓ exercise-legs (ubuntu-latest, wheel) in 1m10s (ID 161809679493)
✓ exercise-legs (ubuntu-latest, sdist) in 53s (ID 161809679507)
- stash in 0s (ID 161809681642)
✓ qualify-ci / prepare in 24s (ID 161810032353)
- qualify-ci / release-core-floor-smoke (ID 161810035966)
- qualify-ci / docs-build (ID 161810036330)
✓ qualify-ci / build-core / build-core in 9m15s (ID 161810354150)
* qualify-ci / perf-floors (ID 161816065027)
  * Run actions/checkout@v4
* qualify-ci / lint (ID 161816065042)
  * Run actions/checkout@v4
* qualify-ci / ace-page-group-isolation (ID 161816065045)
* qualify-ci / visual-test (ID 161816065056)
  * Run actions/checkout@v4
* qualify-ci / tutorial-tests (ID 161816065122)
  * Run actions/checkout@v4
* qualify-ci / test (3.13) (ID 161816066041)
  * Run actions/checkout@v4
* qualify-ci / test (3.12) (ID 161816066105)
  * Run actions/checkout@v4
* qualify-ci / test (3.14) (ID 161816066115)
  * Run actions/checkout@v4
- qualify-ci / test-shard in 0s (ID 161816067693)

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
build: .github#4

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0THcyawAAAADUCpVJMwbaSKnc2oA7hiO+Q08xRURHRTE3MTYARWRnZQ==
build: .github#7

! Failed to restore: Cache service responded with 400
build: .github#24

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-prepare: .github#9

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, wheel): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, sdist): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / prepare: .github#10

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / build-core / build-core: .github#5

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0xHkyawAAAAB1LhA16FqMQ4N5vCludTqHU1RCRURHRTAzMDcARWRnZQ==
qualify-ci / build-core / build-core: .github#7

! Failed to restore: Cache service responded with 400
qualify-ci / build-core / build-core: .github#25

Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0-2 Release · 52318855821
Triggered via workflow_dispatch about 14 minutes ago

JOBS
✓ identity in 1m39s (ID 161808113955)
✓ build in 42s (ID 161809190486)
* exercise-legs (macos-latest, wheel) (ID 161809679198)
✓ qualify-prepare in 27s (ID 161809679240)
* exercise-legs (macos-latest, sdist) (ID 161809679330)
✓ exercise-legs (ubuntu-latest, wheel) in 1m10s (ID 161809679493)
✓ exercise-legs (ubuntu-latest, sdist) in 53s (ID 161809679507)
- stash in 0s (ID 161809681642)
✓ qualify-ci / prepare in 24s (ID 161810032353)
- qualify-ci / release-core-floor-smoke (ID 161810035966)
- qualify-ci / docs-build (ID 161810036330)
✓ qualify-ci / build-core / build-core in 9m15s (ID 161810354150)
* qualify-ci / perf-floors (ID 161816065027)
  * Run slow tests
* qualify-ci / lint (ID 161816065042)
  * Bootstrap SDD sidecars
* qualify-ci / ace-page-group-isolation (ID 161816065045)
  * Run ACE shared-page isolation lane
* qualify-ci / visual-test (ID 161816065056)
  * Check TUI screenshots
✓ qualify-ci / tutorial-tests in 1m8s (ID 161816065122)
* qualify-ci / test (3.13) (ID 161816066041)
  * Run tests
* qualify-ci / test (3.12) (ID 161816066105)
  * Run tests (coverage leg)
* qualify-ci / test (3.14) (ID 161816066115)
  * Run tests
- qualify-ci / test-shard in 0s (ID 161816067693)

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
build: .github#4

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0THcyawAAAADUCpVJMwbaSKnc2oA7hiO+Q08xRURHRTE3MTYARWRnZQ==
build: .github#7

! Failed to restore: Cache service responded with 400
build: .github#24

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-prepare: .github#9

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, wheel): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, sdist): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / prepare: .github#10

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / build-core / build-core: .github#5

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0xHkyawAAAAB1LhA16FqMQ4N5vCludTqHU1RCRURHRTAzMDcARWRnZQ==
qualify-ci / build-core / build-core: .github#7

! Failed to restore: Cache service responded with 400
qualify-ci / build-core / build-core: .github#25

Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0-2 Release · 52318855821
Triggered via workflow_dispatch about 15 minutes ago

JOBS
✓ identity in 1m39s (ID 161808113955)
✓ build in 42s (ID 161809190486)
* exercise-legs (macos-latest, wheel) (ID 161809679198)
✓ qualify-prepare in 27s (ID 161809679240)
* exercise-legs (macos-latest, sdist) (ID 161809679330)
✓ exercise-legs (ubuntu-latest, wheel) in 1m10s (ID 161809679493)
✓ exercise-legs (ubuntu-latest, sdist) in 53s (ID 161809679507)
- stash in 0s (ID 161809681642)
✓ qualify-ci / prepare in 24s (ID 161810032353)
- qualify-ci / release-core-floor-smoke (ID 161810035966)
- qualify-ci / docs-build (ID 161810036330)
✓ qualify-ci / build-core / build-core in 9m15s (ID 161810354150)
* qualify-ci / perf-floors (ID 161816065027)
  * Run slow tests
* qualify-ci / lint (ID 161816065042)
  * Lint
✓ qualify-ci / ace-page-group-isolation in 1m26s (ID 161816065045)
* qualify-ci / visual-test (ID 161816065056)
  * Check TUI screenshots
✓ qualify-ci / tutorial-tests in 1m8s (ID 161816065122)
* qualify-ci / test (3.13) (ID 161816066041)
  * Run tests
* qualify-ci / test (3.12) (ID 161816066105)
  * Run tests (coverage leg)
* qualify-ci / test (3.14) (ID 161816066115)
  * Run tests
- qualify-ci / test-shard in 0s (ID 161816067693)

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
build: .github#4

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0THcyawAAAADUCpVJMwbaSKnc2oA7hiO+Q08xRURHRTE3MTYARWRnZQ==
build: .github#7

! Failed to restore: Cache service responded with 400
build: .github#24

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-prepare: .github#9

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, wheel): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, sdist): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / prepare: .github#10

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / build-core / build-core: .github#5

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0xHkyawAAAAB1LhA16FqMQ4N5vCludTqHU1RCRURHRTAzMDcARWRnZQ==
qualify-ci / build-core / build-core: .github#7

! Failed to restore: Cache service responded with 400
qualify-ci / build-core / build-core: .github#25

Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0-2 Release · 52318855821
Triggered via workflow_dispatch about 16 minutes ago

JOBS
✓ identity in 1m39s (ID 161808113955)
✓ build in 42s (ID 161809190486)
* exercise-legs (macos-latest, wheel) (ID 161809679198)
✓ qualify-prepare in 27s (ID 161809679240)
* exercise-legs (macos-latest, sdist) (ID 161809679330)
✓ exercise-legs (ubuntu-latest, wheel) in 1m10s (ID 161809679493)
✓ exercise-legs (ubuntu-latest, sdist) in 53s (ID 161809679507)
- stash in 0s (ID 161809681642)
✓ qualify-ci / prepare in 24s (ID 161810032353)
- qualify-ci / release-core-floor-smoke (ID 161810035966)
- qualify-ci / docs-build (ID 161810036330)
✓ qualify-ci / build-core / build-core in 9m15s (ID 161810354150)
* qualify-ci / perf-floors (ID 161816065027)
  * Run slow tests
* qualify-ci / lint (ID 161816065042)
  * Lint
✓ qualify-ci / ace-page-group-isolation in 1m26s (ID 161816065045)
* qualify-ci / visual-test (ID 161816065056)
  * Check TUI screenshots
✓ qualify-ci / tutorial-tests in 1m8s (ID 161816065122)
* qualify-ci / test (3.13) (ID 161816066041)
  * Run tests
* qualify-ci / test (3.12) (ID 161816066105)
  * Run tests (coverage leg)
* qualify-ci / test (3.14) (ID 161816066115)
  * Run tests
- qualify-ci / test-shard in 0s (ID 161816067693)

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
build: .github#4

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0THcyawAAAADUCpVJMwbaSKnc2oA7hiO+Q08xRURHRTE3MTYARWRnZQ==
build: .github#7

! Failed to restore: Cache service responded with 400
build: .github#24

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-prepare: .github#9

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, wheel): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, sdist): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / prepare: .github#10

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / build-core / build-core: .github#5

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0xHkyawAAAAB1LhA16FqMQ4N5vCludTqHU1RCRURHRTAzMDcARWRnZQ==
qualify-ci / build-core / build-core: .github#7

! Failed to restore: Cache service responded with 400
qualify-ci / build-core / build-core: .github#25

Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0-2 Release · 52318855821
Triggered via workflow_dispatch about 17 minutes ago

JOBS
✓ identity in 1m39s (ID 161808113955)
✓ build in 42s (ID 161809190486)
* exercise-legs (macos-latest, wheel) (ID 161809679198)
✓ qualify-prepare in 27s (ID 161809679240)
* exercise-legs (macos-latest, sdist) (ID 161809679330)
✓ exercise-legs (ubuntu-latest, wheel) in 1m10s (ID 161809679493)
✓ exercise-legs (ubuntu-latest, sdist) in 53s (ID 161809679507)
- stash in 0s (ID 161809681642)
✓ qualify-ci / prepare in 24s (ID 161810032353)
- qualify-ci / release-core-floor-smoke (ID 161810035966)
- qualify-ci / docs-build (ID 161810036330)
✓ qualify-ci / build-core / build-core in 9m15s (ID 161810354150)
* qualify-ci / perf-floors (ID 161816065027)
  * Run slow tests
* qualify-ci / lint (ID 161816065042)
  * Lint
✓ qualify-ci / ace-page-group-isolation in 1m26s (ID 161816065045)
* qualify-ci / visual-test (ID 161816065056)
  * Check TUI screenshots
✓ qualify-ci / tutorial-tests in 1m8s (ID 161816065122)
* qualify-ci / test (3.13) (ID 161816066041)
  * Run tests
* qualify-ci / test (3.12) (ID 161816066105)
  * Run tests (coverage leg)
* qualify-ci / test (3.14) (ID 161816066115)
  * Run tests
- qualify-ci / test-shard in 0s (ID 161816067693)

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
build: .github#4

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0THcyawAAAADUCpVJMwbaSKnc2oA7hiO+Q08xRURHRTE3MTYARWRnZQ==
build: .github#7

! Failed to restore: Cache service responded with 400
build: .github#24

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-prepare: .github#9

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, wheel): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, sdist): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / prepare: .github#10

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / build-core / build-core: .github#5

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0xHkyawAAAAB1LhA16FqMQ4N5vCludTqHU1RCRURHRTAzMDcARWRnZQ==
qualify-ci / build-core / build-core: .github#7

! Failed to restore: Cache service responded with 400
qualify-ci / build-core / build-core: .github#25

Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0-2 Release · 52318855821
Triggered via workflow_dispatch about 18 minutes ago

JOBS
✓ identity in 1m39s (ID 161808113955)
✓ build in 42s (ID 161809190486)
X exercise-legs (macos-latest, wheel) in 15m2s (ID 161809679198)
✓ qualify-prepare in 27s (ID 161809679240)
X exercise-legs (macos-latest, sdist) in 15m2s (ID 161809679330)
✓ exercise-legs (ubuntu-latest, wheel) in 1m10s (ID 161809679493)
✓ exercise-legs (ubuntu-latest, sdist) in 53s (ID 161809679507)
- stash in 0s (ID 161809681642)
✓ qualify-ci / prepare in 24s (ID 161810032353)
- qualify-ci / release-core-floor-smoke (ID 161810035966)
- qualify-ci / docs-build (ID 161810036330)
✓ qualify-ci / build-core / build-core in 9m15s (ID 161810354150)
* qualify-ci / perf-floors (ID 161816065027)
  * Run slow tests
* qualify-ci / lint (ID 161816065042)
  * Lint
✓ qualify-ci / ace-page-group-isolation in 1m26s (ID 161816065045)
* qualify-ci / visual-test (ID 161816065056)
  * Check TUI screenshots
✓ qualify-ci / tutorial-tests in 1m8s (ID 161816065122)
* qualify-ci / test (3.13) (ID 161816066041)
  * Run tests
* qualify-ci / test (3.12) (ID 161816066105)
  * Run tests (coverage leg)
* qualify-ci / test (3.14) (ID 161816066115)
  * Run tests
- qualify-ci / test-shard in 0s (ID 161816067693)
X exercise in 12s (ID 161818848062)
  X Merge the legs into one exercise observation

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
build: .github#4

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0THcyawAAAADUCpVJMwbaSKnc2oA7hiO+Q08xRURHRTE3MTYARWRnZQ==
build: .github#7

! Failed to restore: Cache service responded with 400
build: .github#24

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-prepare: .github#9

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, wheel): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, sdist): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / prepare: .github#10

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / build-core / build-core: .github#5

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0xHkyawAAAAB1LhA16FqMQ4N5vCludTqHU1RCRURHRTAzMDcARWRnZQ==
qualify-ci / build-core / build-core: .github#7

! Failed to restore: Cache service responded with 400
qualify-ci / build-core / build-core: .github#25

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise: .github#4

X Process completed with exit code 1.
exercise: .github#46

X exercise red: EXERCISE_RED(macos): macos-wheel evidence missing; macos-sdist evidence missing
exercise: .github#45

Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0-2 Release · 52318855821
Triggered via workflow_dispatch about 19 minutes ago

JOBS
✓ identity in 1m39s (ID 161808113955)
✓ build in 42s (ID 161809190486)
X exercise-legs (macos-latest, wheel) in 15m2s (ID 161809679198)
✓ qualify-prepare in 27s (ID 161809679240)
X exercise-legs (macos-latest, sdist) in 15m2s (ID 161809679330)
✓ exercise-legs (ubuntu-latest, wheel) in 1m10s (ID 161809679493)
✓ exercise-legs (ubuntu-latest, sdist) in 53s (ID 161809679507)
- stash in 0s (ID 161809681642)
✓ qualify-ci / prepare in 24s (ID 161810032353)
- qualify-ci / release-core-floor-smoke (ID 161810035966)
- qualify-ci / docs-build (ID 161810036330)
✓ qualify-ci / build-core / build-core in 9m15s (ID 161810354150)
* qualify-ci / perf-floors (ID 161816065027)
  * Run slow tests
* qualify-ci / lint (ID 161816065042)
  * Lint
✓ qualify-ci / ace-page-group-isolation in 1m26s (ID 161816065045)
* qualify-ci / visual-test (ID 161816065056)
  * Check TUI screenshots
✓ qualify-ci / tutorial-tests in 1m8s (ID 161816065122)
* qualify-ci / test (3.13) (ID 161816066041)
  * Run tests
* qualify-ci / test (3.12) (ID 161816066105)
  * Run tests (coverage leg)
* qualify-ci / test (3.14) (ID 161816066115)
  * Run tests
- qualify-ci / test-shard in 0s (ID 161816067693)
X exercise in 12s (ID 161818848062)
  X Merge the legs into one exercise observation

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
build: .github#4

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0THcyawAAAADUCpVJMwbaSKnc2oA7hiO+Q08xRURHRTE3MTYARWRnZQ==
build: .github#7

! Failed to restore: Cache service responded with 400
build: .github#24

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-prepare: .github#9

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, wheel): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, sdist): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / prepare: .github#10

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / build-core / build-core: .github#5

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0xHkyawAAAAB1LhA16FqMQ4N5vCludTqHU1RCRURHRTAzMDcARWRnZQ==
qualify-ci / build-core / build-core: .github#7

! Failed to restore: Cache service responded with 400
qualify-ci / build-core / build-core: .github#25

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise: .github#4

X Process completed with exit code 1.
exercise: .github#46

X exercise red: EXERCISE_RED(macos): macos-wheel evidence missing; macos-sdist evidence missing
exercise: .github#45

Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0-2 Release · 52318855821
Triggered via workflow_dispatch about 20 minutes ago

JOBS
✓ identity in 1m39s (ID 161808113955)
✓ build in 42s (ID 161809190486)
X exercise-legs (macos-latest, wheel) in 15m2s (ID 161809679198)
✓ qualify-prepare in 27s (ID 161809679240)
X exercise-legs (macos-latest, sdist) in 15m2s (ID 161809679330)
✓ exercise-legs (ubuntu-latest, wheel) in 1m10s (ID 161809679493)
✓ exercise-legs (ubuntu-latest, sdist) in 53s (ID 161809679507)
- stash in 0s (ID 161809681642)
✓ qualify-ci / prepare in 24s (ID 161810032353)
- qualify-ci / release-core-floor-smoke (ID 161810035966)
- qualify-ci / docs-build (ID 161810036330)
✓ qualify-ci / build-core / build-core in 9m15s (ID 161810354150)
* qualify-ci / perf-floors (ID 161816065027)
  * Run slow tests
* qualify-ci / lint (ID 161816065042)
  * Validate committed plans
✓ qualify-ci / ace-page-group-isolation in 1m26s (ID 161816065045)
* qualify-ci / visual-test (ID 161816065056)
  * Check TUI screenshots
✓ qualify-ci / tutorial-tests in 1m8s (ID 161816065122)
* qualify-ci / test (3.13) (ID 161816066041)
  * Run tests
* qualify-ci / test (3.12) (ID 161816066105)
  * Run tests (coverage leg)
* qualify-ci / test (3.14) (ID 161816066115)
  * Run tests
- qualify-ci / test-shard in 0s (ID 161816067693)
X exercise in 12s (ID 161818848062)
  X Merge the legs into one exercise observation

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
build: .github#4

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0THcyawAAAADUCpVJMwbaSKnc2oA7hiO+Q08xRURHRTE3MTYARWRnZQ==
build: .github#7

! Failed to restore: Cache service responded with 400
build: .github#24

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-prepare: .github#9

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, wheel): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, sdist): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / prepare: .github#10

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / build-core / build-core: .github#5

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0xHkyawAAAAB1LhA16FqMQ4N5vCludTqHU1RCRURHRTAzMDcARWRnZQ==
qualify-ci / build-core / build-core: .github#7

! Failed to restore: Cache service responded with 400
qualify-ci / build-core / build-core: .github#25

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise: .github#4

X Process completed with exit code 1.
exercise: .github#46

X exercise red: EXERCISE_RED(macos): macos-wheel evidence missing; macos-sdist evidence missing
exercise: .github#45

Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0-2 Release · 52318855821
Triggered via workflow_dispatch about 21 minutes ago

JOBS
✓ identity in 1m39s (ID 161808113955)
✓ build in 42s (ID 161809190486)
X exercise-legs (macos-latest, wheel) in 15m2s (ID 161809679198)
✓ qualify-prepare in 27s (ID 161809679240)
X exercise-legs (macos-latest, sdist) in 15m2s (ID 161809679330)
✓ exercise-legs (ubuntu-latest, wheel) in 1m10s (ID 161809679493)
✓ exercise-legs (ubuntu-latest, sdist) in 53s (ID 161809679507)
- stash in 0s (ID 161809681642)
✓ qualify-ci / prepare in 24s (ID 161810032353)
- qualify-ci / release-core-floor-smoke (ID 161810035966)
- qualify-ci / docs-build (ID 161810036330)
✓ qualify-ci / build-core / build-core in 9m15s (ID 161810354150)
* qualify-ci / perf-floors (ID 161816065027)
  * Run slow tests
✓ qualify-ci / lint in 7m58s (ID 161816065042)
✓ qualify-ci / ace-page-group-isolation in 1m26s (ID 161816065045)
* qualify-ci / visual-test (ID 161816065056)
  * Check TUI screenshots
✓ qualify-ci / tutorial-tests in 1m8s (ID 161816065122)
* qualify-ci / test (3.13) (ID 161816066041)
  * Run tests
* qualify-ci / test (3.12) (ID 161816066105)
  * Run tests (coverage leg)
* qualify-ci / test (3.14) (ID 161816066115)
  * Run tests
- qualify-ci / test-shard in 0s (ID 161816067693)
X exercise in 12s (ID 161818848062)
  X Merge the legs into one exercise observation

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
build: .github#4

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0THcyawAAAADUCpVJMwbaSKnc2oA7hiO+Q08xRURHRTE3MTYARWRnZQ==
build: .github#7

! Failed to restore: Cache service responded with 400
build: .github#24

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-prepare: .github#9

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, wheel): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, sdist): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / prepare: .github#10

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / build-core / build-core: .github#5

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0xHkyawAAAAB1LhA16FqMQ4N5vCludTqHU1RCRURHRTAzMDcARWRnZQ==
qualify-ci / build-core / build-core: .github#7

! Failed to restore: Cache service responded with 400
qualify-ci / build-core / build-core: .github#25

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/cache@v4, actions/checkout@v4, actions/download-artifact@v4, actions/setup-go@v5, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / lint: .github#2

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0qnsyawAAAACeIpW2r1nsQoF7nDQOsO6OQ08xRURHRTI4MDgARWRnZQ==
qualify-ci / lint: .github#7

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0qXsyawAAAAB9dbeWjpUlT7FLsBAo9ubpQ08xRURHRTI1MjEARWRnZQ==
qualify-ci / lint: .github#9

Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0-2 Release · 52318855821
Triggered via workflow_dispatch about 22 minutes ago

JOBS
✓ identity in 1m39s (ID 161808113955)
✓ build in 42s (ID 161809190486)
X exercise-legs (macos-latest, wheel) in 15m2s (ID 161809679198)
✓ qualify-prepare in 27s (ID 161809679240)
X exercise-legs (macos-latest, sdist) in 15m2s (ID 161809679330)
✓ exercise-legs (ubuntu-latest, wheel) in 1m10s (ID 161809679493)
✓ exercise-legs (ubuntu-latest, sdist) in 53s (ID 161809679507)
- stash in 0s (ID 161809681642)
✓ qualify-ci / prepare in 24s (ID 161810032353)
- qualify-ci / release-core-floor-smoke (ID 161810035966)
- qualify-ci / docs-build (ID 161810036330)
✓ qualify-ci / build-core / build-core in 9m15s (ID 161810354150)
* qualify-ci / perf-floors (ID 161816065027)
  * Run view-hints regression floor
✓ qualify-ci / lint in 7m58s (ID 161816065042)
✓ qualify-ci / ace-page-group-isolation in 1m26s (ID 161816065045)
* qualify-ci / visual-test (ID 161816065056)
  * Check TUI screenshots
✓ qualify-ci / tutorial-tests in 1m8s (ID 161816065122)
* qualify-ci / test (3.13) (ID 161816066041)
  * Run tests
* qualify-ci / test (3.12) (ID 161816066105)
  * Run tests (coverage leg)
* qualify-ci / test (3.14) (ID 161816066115)
  * Run tests
- qualify-ci / test-shard in 0s (ID 161816067693)
X exercise in 12s (ID 161818848062)
  X Merge the legs into one exercise observation

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
build: .github#4

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0THcyawAAAADUCpVJMwbaSKnc2oA7hiO+Q08xRURHRTE3MTYARWRnZQ==
build: .github#7

! Failed to restore: Cache service responded with 400
build: .github#24

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-prepare: .github#9

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, wheel): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, sdist): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / prepare: .github#10

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / build-core / build-core: .github#5

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0xHkyawAAAAB1LhA16FqMQ4N5vCludTqHU1RCRURHRTAzMDcARWRnZQ==
qualify-ci / build-core / build-core: .github#7

! Failed to restore: Cache service responded with 400
qualify-ci / build-core / build-core: .github#25

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/cache@v4, actions/checkout@v4, actions/download-artifact@v4, actions/setup-go@v5, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / lint: .github#2

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0qnsyawAAAACeIpW2r1nsQoF7nDQOsO6OQ08xRURHRTI4MDgARWRnZQ==
qualify-ci / lint: .github#7

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0qXsyawAAAAB9dbeWjpUlT7FLsBAo9ubpQ08xRURHRTI1MjEARWRnZQ==
qualify-ci / lint: .github#9

Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0-2 Release · 52318855821
Triggered via workflow_dispatch about 23 minutes ago

JOBS
✓ identity in 1m39s (ID 161808113955)
✓ build in 42s (ID 161809190486)
X exercise-legs (macos-latest, wheel) in 15m2s (ID 161809679198)
✓ qualify-prepare in 27s (ID 161809679240)
X exercise-legs (macos-latest, sdist) in 15m2s (ID 161809679330)
✓ exercise-legs (ubuntu-latest, wheel) in 1m10s (ID 161809679493)
✓ exercise-legs (ubuntu-latest, sdist) in 53s (ID 161809679507)
- stash in 0s (ID 161809681642)
✓ qualify-ci / prepare in 24s (ID 161810032353)
- qualify-ci / release-core-floor-smoke (ID 161810035966)
- qualify-ci / docs-build (ID 161810036330)
✓ qualify-ci / build-core / build-core in 9m15s (ID 161810354150)
* qualify-ci / perf-floors (ID 161816065027)
  * Run bead scaled-corpus benchmark (record-only 4x)
✓ qualify-ci / lint in 7m58s (ID 161816065042)
✓ qualify-ci / ace-page-group-isolation in 1m26s (ID 161816065045)
* qualify-ci / visual-test (ID 161816065056)
  * Check TUI screenshots
✓ qualify-ci / tutorial-tests in 1m8s (ID 161816065122)
* qualify-ci / test (3.13) (ID 161816066041)
  * Run tests
* qualify-ci / test (3.12) (ID 161816066105)
  * Run tests (coverage leg)
* qualify-ci / test (3.14) (ID 161816066115)
  * Run tests
- qualify-ci / test-shard in 0s (ID 161816067693)
X exercise in 12s (ID 161818848062)
  X Merge the legs into one exercise observation

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
build: .github#4

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0THcyawAAAADUCpVJMwbaSKnc2oA7hiO+Q08xRURHRTE3MTYARWRnZQ==
build: .github#7

! Failed to restore: Cache service responded with 400
build: .github#24

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-prepare: .github#9

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, wheel): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, sdist): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / prepare: .github#10

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / build-core / build-core: .github#5

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0xHkyawAAAAB1LhA16FqMQ4N5vCludTqHU1RCRURHRTAzMDcARWRnZQ==
qualify-ci / build-core / build-core: .github#7

! Failed to restore: Cache service responded with 400
qualify-ci / build-core / build-core: .github#25

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/cache@v4, actions/checkout@v4, actions/download-artifact@v4, actions/setup-go@v5, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / lint: .github#2

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0qnsyawAAAACeIpW2r1nsQoF7nDQOsO6OQ08xRURHRTI4MDgARWRnZQ==
qualify-ci / lint: .github#7

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0qXsyawAAAAB9dbeWjpUlT7FLsBAo9ubpQ08xRURHRTI1MjEARWRnZQ==
qualify-ci / lint: .github#9

Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0-2 Release · 52318855821
Triggered via workflow_dispatch about 24 minutes ago

JOBS
✓ identity in 1m39s (ID 161808113955)
✓ build in 42s (ID 161809190486)
X exercise-legs (macos-latest, wheel) in 15m2s (ID 161809679198)
✓ qualify-prepare in 27s (ID 161809679240)
X exercise-legs (macos-latest, sdist) in 15m2s (ID 161809679330)
✓ exercise-legs (ubuntu-latest, wheel) in 1m10s (ID 161809679493)
✓ exercise-legs (ubuntu-latest, sdist) in 53s (ID 161809679507)
- stash in 0s (ID 161809681642)
✓ qualify-ci / prepare in 24s (ID 161810032353)
- qualify-ci / release-core-floor-smoke (ID 161810035966)
- qualify-ci / docs-build (ID 161810036330)
✓ qualify-ci / build-core / build-core in 9m15s (ID 161810354150)
✓ qualify-ci / perf-floors in 11m19s (ID 161816065027)
✓ qualify-ci / lint in 7m58s (ID 161816065042)
✓ qualify-ci / ace-page-group-isolation in 1m26s (ID 161816065045)
* qualify-ci / visual-test (ID 161816065056)
  * Check TUI screenshots
✓ qualify-ci / tutorial-tests in 1m8s (ID 161816065122)
* qualify-ci / test (3.13) (ID 161816066041)
  * Run tests
* qualify-ci / test (3.12) (ID 161816066105)
  * Run tests (coverage leg)
* qualify-ci / test (3.14) (ID 161816066115)
  * Run tests
- qualify-ci / test-shard in 0s (ID 161816067693)
X exercise in 12s (ID 161818848062)
  X Merge the legs into one exercise observation

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
build: .github#4

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0THcyawAAAADUCpVJMwbaSKnc2oA7hiO+Q08xRURHRTE3MTYARWRnZQ==
build: .github#7

! Failed to restore: Cache service responded with 400
build: .github#24

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-prepare: .github#9

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, wheel): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, sdist): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / prepare: .github#10

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / build-core / build-core: .github#5

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0xHkyawAAAAB1LhA16FqMQ4N5vCludTqHU1RCRURHRTAzMDcARWRnZQ==
qualify-ci / build-core / build-core: .github#7

! Failed to restore: Cache service responded with 400
qualify-ci / build-core / build-core: .github#25

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / perf-floors: .github#2

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0eHwyawAAAADPqdPkDcuDQr7+BTMm1Ym2Q0gxQUEyMDMwODEzMDYwAEVkZ2U=
qualify-ci / perf-floors: .github#9

! Failed to restore: Cache service responded with 400
qualify-ci / perf-floors: .github#49

Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0-2 Release · 52318855821
Triggered via workflow_dispatch about 25 minutes ago

JOBS
✓ identity in 1m39s (ID 161808113955)
✓ build in 42s (ID 161809190486)
X exercise-legs (macos-latest, wheel) in 15m2s (ID 161809679198)
✓ qualify-prepare in 27s (ID 161809679240)
X exercise-legs (macos-latest, sdist) in 15m2s (ID 161809679330)
✓ exercise-legs (ubuntu-latest, wheel) in 1m10s (ID 161809679493)
✓ exercise-legs (ubuntu-latest, sdist) in 53s (ID 161809679507)
- stash in 0s (ID 161809681642)
✓ qualify-ci / prepare in 24s (ID 161810032353)
- qualify-ci / release-core-floor-smoke (ID 161810035966)
- qualify-ci / docs-build (ID 161810036330)
✓ qualify-ci / build-core / build-core in 9m15s (ID 161810354150)
✓ qualify-ci / perf-floors in 11m19s (ID 161816065027)
✓ qualify-ci / lint in 7m58s (ID 161816065042)
✓ qualify-ci / ace-page-group-isolation in 1m26s (ID 161816065045)
* qualify-ci / visual-test (ID 161816065056)
  * Check TUI screenshots
✓ qualify-ci / tutorial-tests in 1m8s (ID 161816065122)
* qualify-ci / test (3.13) (ID 161816066041)
  * Run tests
* qualify-ci / test (3.12) (ID 161816066105)
  * Run tests (coverage leg)
* qualify-ci / test (3.14) (ID 161816066115)
  * Run tests
- qualify-ci / test-shard in 0s (ID 161816067693)
X exercise in 12s (ID 161818848062)
  X Merge the legs into one exercise observation

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
build: .github#4

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0THcyawAAAADUCpVJMwbaSKnc2oA7hiO+Q08xRURHRTE3MTYARWRnZQ==
build: .github#7

! Failed to restore: Cache service responded with 400
build: .github#24

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-prepare: .github#9

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, wheel): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, sdist): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / prepare: .github#10

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / build-core / build-core: .github#5

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0xHkyawAAAAB1LhA16FqMQ4N5vCludTqHU1RCRURHRTAzMDcARWRnZQ==
qualify-ci / build-core / build-core: .github#7

! Failed to restore: Cache service responded with 400
qualify-ci / build-core / build-core: .github#25

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / perf-floors: .github#2

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0eHwyawAAAADPqdPkDcuDQr7+BTMm1Ym2Q0gxQUEyMDMwODEzMDYwAEVkZ2U=
qualify-ci / perf-floors: .github#9

! Failed to restore: Cache service responded with 400
qualify-ci / perf-floors: .github#49

Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0-2 Release · 52318855821
Triggered via workflow_dispatch about 26 minutes ago

JOBS
✓ identity in 1m39s (ID 161808113955)
✓ build in 42s (ID 161809190486)
X exercise-legs (macos-latest, wheel) in 15m2s (ID 161809679198)
✓ qualify-prepare in 27s (ID 161809679240)
X exercise-legs (macos-latest, sdist) in 15m2s (ID 161809679330)
✓ exercise-legs (ubuntu-latest, wheel) in 1m10s (ID 161809679493)
✓ exercise-legs (ubuntu-latest, sdist) in 53s (ID 161809679507)
- stash in 0s (ID 161809681642)
✓ qualify-ci / prepare in 24s (ID 161810032353)
- qualify-ci / release-core-floor-smoke (ID 161810035966)
- qualify-ci / docs-build (ID 161810036330)
✓ qualify-ci / build-core / build-core in 9m15s (ID 161810354150)
✓ qualify-ci / perf-floors in 11m19s (ID 161816065027)
✓ qualify-ci / lint in 7m58s (ID 161816065042)
✓ qualify-ci / ace-page-group-isolation in 1m26s (ID 161816065045)
* qualify-ci / visual-test (ID 161816065056)
  * Check TUI screenshots
✓ qualify-ci / tutorial-tests in 1m8s (ID 161816065122)
* qualify-ci / test (3.13) (ID 161816066041)
  * Run tests
* qualify-ci / test (3.12) (ID 161816066105)
  * Run tests (coverage leg)
* qualify-ci / test (3.14) (ID 161816066115)
  * Run tests
- qualify-ci / test-shard in 0s (ID 161816067693)
X exercise in 12s (ID 161818848062)
  X Merge the legs into one exercise observation

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
build: .github#4

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0THcyawAAAADUCpVJMwbaSKnc2oA7hiO+Q08xRURHRTE3MTYARWRnZQ==
build: .github#7

! Failed to restore: Cache service responded with 400
build: .github#24

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-prepare: .github#9

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, wheel): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, sdist): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / prepare: .github#10

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / build-core / build-core: .github#5

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0xHkyawAAAAB1LhA16FqMQ4N5vCludTqHU1RCRURHRTAzMDcARWRnZQ==
qualify-ci / build-core / build-core: .github#7

! Failed to restore: Cache service responded with 400
qualify-ci / build-core / build-core: .github#25

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / perf-floors: .github#2

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0eHwyawAAAADPqdPkDcuDQr7+BTMm1Ym2Q0gxQUEyMDMwODEzMDYwAEVkZ2U=
qualify-ci / perf-floors: .github#9

! Failed to restore: Cache service responded with 400
qualify-ci / perf-floors: .github#49

Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0-2 Release · 52318855821
Triggered via workflow_dispatch about 27 minutes ago

JOBS
✓ identity in 1m39s (ID 161808113955)
✓ build in 42s (ID 161809190486)
X exercise-legs (macos-latest, wheel) in 15m2s (ID 161809679198)
✓ qualify-prepare in 27s (ID 161809679240)
X exercise-legs (macos-latest, sdist) in 15m2s (ID 161809679330)
✓ exercise-legs (ubuntu-latest, wheel) in 1m10s (ID 161809679493)
✓ exercise-legs (ubuntu-latest, sdist) in 53s (ID 161809679507)
- stash in 0s (ID 161809681642)
✓ qualify-ci / prepare in 24s (ID 161810032353)
- qualify-ci / release-core-floor-smoke (ID 161810035966)
- qualify-ci / docs-build (ID 161810036330)
✓ qualify-ci / build-core / build-core in 9m15s (ID 161810354150)
✓ qualify-ci / perf-floors in 11m19s (ID 161816065027)
✓ qualify-ci / lint in 7m58s (ID 161816065042)
✓ qualify-ci / ace-page-group-isolation in 1m26s (ID 161816065045)
* qualify-ci / visual-test (ID 161816065056)
  * Check TUI screenshots
✓ qualify-ci / tutorial-tests in 1m8s (ID 161816065122)
* qualify-ci / test (3.13) (ID 161816066041)
  * Run tests
* qualify-ci / test (3.12) (ID 161816066105)
  * Run tests (coverage leg)
* qualify-ci / test (3.14) (ID 161816066115)
  * Run tests
- qualify-ci / test-shard in 0s (ID 161816067693)
X exercise in 12s (ID 161818848062)
  X Merge the legs into one exercise observation

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
build: .github#4

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0THcyawAAAADUCpVJMwbaSKnc2oA7hiO+Q08xRURHRTE3MTYARWRnZQ==
build: .github#7

! Failed to restore: Cache service responded with 400
build: .github#24

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-prepare: .github#9

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, wheel): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, sdist): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / prepare: .github#10

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / build-core / build-core: .github#5

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0xHkyawAAAAB1LhA16FqMQ4N5vCludTqHU1RCRURHRTAzMDcARWRnZQ==
qualify-ci / build-core / build-core: .github#7

! Failed to restore: Cache service responded with 400
qualify-ci / build-core / build-core: .github#25

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / perf-floors: .github#2

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0eHwyawAAAADPqdPkDcuDQr7+BTMm1Ym2Q0gxQUEyMDMwODEzMDYwAEVkZ2U=
qualify-ci / perf-floors: .github#9

! Failed to restore: Cache service responded with 400
qualify-ci / perf-floors: .github#49

Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0-2 Release · 52318855821
Triggered via workflow_dispatch about 28 minutes ago

JOBS
✓ identity in 1m39s (ID 161808113955)
✓ build in 42s (ID 161809190486)
X exercise-legs (macos-latest, wheel) in 15m2s (ID 161809679198)
✓ qualify-prepare in 27s (ID 161809679240)
X exercise-legs (macos-latest, sdist) in 15m2s (ID 161809679330)
✓ exercise-legs (ubuntu-latest, wheel) in 1m10s (ID 161809679493)
✓ exercise-legs (ubuntu-latest, sdist) in 53s (ID 161809679507)
- stash in 0s (ID 161809681642)
✓ qualify-ci / prepare in 24s (ID 161810032353)
- qualify-ci / release-core-floor-smoke (ID 161810035966)
- qualify-ci / docs-build (ID 161810036330)
✓ qualify-ci / build-core / build-core in 9m15s (ID 161810354150)
✓ qualify-ci / perf-floors in 11m19s (ID 161816065027)
✓ qualify-ci / lint in 7m58s (ID 161816065042)
✓ qualify-ci / ace-page-group-isolation in 1m26s (ID 161816065045)
* qualify-ci / visual-test (ID 161816065056)
  * Check TUI screenshots
✓ qualify-ci / tutorial-tests in 1m8s (ID 161816065122)
* qualify-ci / test (3.13) (ID 161816066041)
  * Run tests
* qualify-ci / test (3.12) (ID 161816066105)
  * Run tests (coverage leg)
* qualify-ci / test (3.14) (ID 161816066115)
  * Run tests
- qualify-ci / test-shard in 0s (ID 161816067693)
X exercise in 12s (ID 161818848062)
  X Merge the legs into one exercise observation

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
build: .github#4

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0THcyawAAAADUCpVJMwbaSKnc2oA7hiO+Q08xRURHRTE3MTYARWRnZQ==
build: .github#7

! Failed to restore: Cache service responded with 400
build: .github#24

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-prepare: .github#9

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, wheel): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, sdist): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / prepare: .github#10

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / build-core / build-core: .github#5

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0xHkyawAAAAB1LhA16FqMQ4N5vCludTqHU1RCRURHRTAzMDcARWRnZQ==
qualify-ci / build-core / build-core: .github#7

! Failed to restore: Cache service responded with 400
qualify-ci / build-core / build-core: .github#25

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / perf-floors: .github#2

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0eHwyawAAAADPqdPkDcuDQr7+BTMm1Ym2Q0gxQUEyMDMwODEzMDYwAEVkZ2U=
qualify-ci / perf-floors: .github#9

! Failed to restore: Cache service responded with 400
qualify-ci / perf-floors: .github#49

Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0-2 Release · 52318855821
Triggered via workflow_dispatch about 30 minutes ago

JOBS
✓ identity in 1m39s (ID 161808113955)
✓ build in 42s (ID 161809190486)
X exercise-legs (macos-latest, wheel) in 15m2s (ID 161809679198)
✓ qualify-prepare in 27s (ID 161809679240)
X exercise-legs (macos-latest, sdist) in 15m2s (ID 161809679330)
✓ exercise-legs (ubuntu-latest, wheel) in 1m10s (ID 161809679493)
✓ exercise-legs (ubuntu-latest, sdist) in 53s (ID 161809679507)
- stash in 0s (ID 161809681642)
✓ qualify-ci / prepare in 24s (ID 161810032353)
- qualify-ci / release-core-floor-smoke (ID 161810035966)
- qualify-ci / docs-build (ID 161810036330)
✓ qualify-ci / build-core / build-core in 9m15s (ID 161810354150)
✓ qualify-ci / perf-floors in 11m19s (ID 161816065027)
✓ qualify-ci / lint in 7m58s (ID 161816065042)
✓ qualify-ci / ace-page-group-isolation in 1m26s (ID 161816065045)
* qualify-ci / visual-test (ID 161816065056)
  * Check TUI screenshots
✓ qualify-ci / tutorial-tests in 1m8s (ID 161816065122)
* qualify-ci / test (3.13) (ID 161816066041)
  * Run tests
* qualify-ci / test (3.12) (ID 161816066105)
  * Run tests (coverage leg)
* qualify-ci / test (3.14) (ID 161816066115)
  * Run tests
- qualify-ci / test-shard in 0s (ID 161816067693)
X exercise in 12s (ID 161818848062)
  X Merge the legs into one exercise observation

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
build: .github#4

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0THcyawAAAADUCpVJMwbaSKnc2oA7hiO+Q08xRURHRTE3MTYARWRnZQ==
build: .github#7

! Failed to restore: Cache service responded with 400
build: .github#24

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-prepare: .github#9

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, wheel): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, sdist): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / prepare: .github#10

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / build-core / build-core: .github#5

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0xHkyawAAAAB1LhA16FqMQ4N5vCludTqHU1RCRURHRTAzMDcARWRnZQ==
qualify-ci / build-core / build-core: .github#7

! Failed to restore: Cache service responded with 400
qualify-ci / build-core / build-core: .github#25

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / perf-floors: .github#2

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0eHwyawAAAADPqdPkDcuDQr7+BTMm1Ym2Q0gxQUEyMDMwODEzMDYwAEVkZ2U=
qualify-ci / perf-floors: .github#9

! Failed to restore: Cache service responded with 400
qualify-ci / perf-floors: .github#49

Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0-2 Release · 52318855821
Triggered via workflow_dispatch about 31 minutes ago

JOBS
✓ identity in 1m39s (ID 161808113955)
✓ build in 42s (ID 161809190486)
X exercise-legs (macos-latest, wheel) in 15m2s (ID 161809679198)
✓ qualify-prepare in 27s (ID 161809679240)
X exercise-legs (macos-latest, sdist) in 15m2s (ID 161809679330)
✓ exercise-legs (ubuntu-latest, wheel) in 1m10s (ID 161809679493)
✓ exercise-legs (ubuntu-latest, sdist) in 53s (ID 161809679507)
- stash in 0s (ID 161809681642)
✓ qualify-ci / prepare in 24s (ID 161810032353)
- qualify-ci / release-core-floor-smoke (ID 161810035966)
- qualify-ci / docs-build (ID 161810036330)
✓ qualify-ci / build-core / build-core in 9m15s (ID 161810354150)
✓ qualify-ci / perf-floors in 11m19s (ID 161816065027)
✓ qualify-ci / lint in 7m58s (ID 161816065042)
✓ qualify-ci / ace-page-group-isolation in 1m26s (ID 161816065045)
* qualify-ci / visual-test (ID 161816065056)
  * Check TUI screenshots
✓ qualify-ci / tutorial-tests in 1m8s (ID 161816065122)
* qualify-ci / test (3.13) (ID 161816066041)
  * Run tests
* qualify-ci / test (3.12) (ID 161816066105)
  * Run tests (coverage leg)
* qualify-ci / test (3.14) (ID 161816066115)
  * Run tests
- qualify-ci / test-shard in 0s (ID 161816067693)
X exercise in 12s (ID 161818848062)
  X Merge the legs into one exercise observation

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
build: .github#4

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0THcyawAAAADUCpVJMwbaSKnc2oA7hiO+Q08xRURHRTE3MTYARWRnZQ==
build: .github#7

! Failed to restore: Cache service responded with 400
build: .github#24

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-prepare: .github#9

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, wheel): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, sdist): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / prepare: .github#10

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / build-core / build-core: .github#5

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0xHkyawAAAAB1LhA16FqMQ4N5vCludTqHU1RCRURHRTAzMDcARWRnZQ==
qualify-ci / build-core / build-core: .github#7

! Failed to restore: Cache service responded with 400
qualify-ci / build-core / build-core: .github#25

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / perf-floors: .github#2

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0eHwyawAAAADPqdPkDcuDQr7+BTMm1Ym2Q0gxQUEyMDMwODEzMDYwAEVkZ2U=
qualify-ci / perf-floors: .github#9

! Failed to restore: Cache service responded with 400
qualify-ci / perf-floors: .github#49

Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0-2 Release · 52318855821
Triggered via workflow_dispatch about 32 minutes ago

JOBS
✓ identity in 1m39s (ID 161808113955)
✓ build in 42s (ID 161809190486)
X exercise-legs (macos-latest, wheel) in 15m2s (ID 161809679198)
✓ qualify-prepare in 27s (ID 161809679240)
X exercise-legs (macos-latest, sdist) in 15m2s (ID 161809679330)
✓ exercise-legs (ubuntu-latest, wheel) in 1m10s (ID 161809679493)
✓ exercise-legs (ubuntu-latest, sdist) in 53s (ID 161809679507)
- stash in 0s (ID 161809681642)
✓ qualify-ci / prepare in 24s (ID 161810032353)
- qualify-ci / release-core-floor-smoke (ID 161810035966)
- qualify-ci / docs-build (ID 161810036330)
✓ qualify-ci / build-core / build-core in 9m15s (ID 161810354150)
✓ qualify-ci / perf-floors in 11m19s (ID 161816065027)
✓ qualify-ci / lint in 7m58s (ID 161816065042)
✓ qualify-ci / ace-page-group-isolation in 1m26s (ID 161816065045)
* qualify-ci / visual-test (ID 161816065056)
  * Check TUI screenshots
✓ qualify-ci / tutorial-tests in 1m8s (ID 161816065122)
* qualify-ci / test (3.13) (ID 161816066041)
  * Run tests
* qualify-ci / test (3.12) (ID 161816066105)
  * Run tests (coverage leg)
* qualify-ci / test (3.14) (ID 161816066115)
  * Run tests
- qualify-ci / test-shard in 0s (ID 161816067693)
X exercise in 12s (ID 161818848062)
  X Merge the legs into one exercise observation

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
build: .github#4

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0THcyawAAAADUCpVJMwbaSKnc2oA7hiO+Q08xRURHRTE3MTYARWRnZQ==
build: .github#7

! Failed to restore: Cache service responded with 400
build: .github#24

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-prepare: .github#9

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, wheel): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, sdist): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / prepare: .github#10

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / build-core / build-core: .github#5

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0xHkyawAAAAB1LhA16FqMQ4N5vCludTqHU1RCRURHRTAzMDcARWRnZQ==
qualify-ci / build-core / build-core: .github#7

! Failed to restore: Cache service responded with 400
qualify-ci / build-core / build-core: .github#25

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / perf-floors: .github#2

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0eHwyawAAAADPqdPkDcuDQr7+BTMm1Ym2Q0gxQUEyMDMwODEzMDYwAEVkZ2U=
qualify-ci / perf-floors: .github#9

! Failed to restore: Cache service responded with 400
qualify-ci / perf-floors: .github#49

Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0-2 Release · 52318855821
Triggered via workflow_dispatch about 33 minutes ago

JOBS
✓ identity in 1m39s (ID 161808113955)
✓ build in 42s (ID 161809190486)
X exercise-legs (macos-latest, wheel) in 15m2s (ID 161809679198)
✓ qualify-prepare in 27s (ID 161809679240)
X exercise-legs (macos-latest, sdist) in 15m2s (ID 161809679330)
✓ exercise-legs (ubuntu-latest, wheel) in 1m10s (ID 161809679493)
✓ exercise-legs (ubuntu-latest, sdist) in 53s (ID 161809679507)
- stash in 0s (ID 161809681642)
✓ qualify-ci / prepare in 24s (ID 161810032353)
- qualify-ci / release-core-floor-smoke (ID 161810035966)
- qualify-ci / docs-build (ID 161810036330)
✓ qualify-ci / build-core / build-core in 9m15s (ID 161810354150)
✓ qualify-ci / perf-floors in 11m19s (ID 161816065027)
✓ qualify-ci / lint in 7m58s (ID 161816065042)
✓ qualify-ci / ace-page-group-isolation in 1m26s (ID 161816065045)
* qualify-ci / visual-test (ID 161816065056)
  * Check TUI screenshots
✓ qualify-ci / tutorial-tests in 1m8s (ID 161816065122)
* qualify-ci / test (3.13) (ID 161816066041)
  * Run tests
* qualify-ci / test (3.12) (ID 161816066105)
  * Run tests (coverage leg)
* qualify-ci / test (3.14) (ID 161816066115)
  * Run tests
- qualify-ci / test-shard in 0s (ID 161816067693)
X exercise in 12s (ID 161818848062)
  X Merge the legs into one exercise observation

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
build: .github#4

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0THcyawAAAADUCpVJMwbaSKnc2oA7hiO+Q08xRURHRTE3MTYARWRnZQ==
build: .github#7

! Failed to restore: Cache service responded with 400
build: .github#24

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-prepare: .github#9

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, wheel): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, sdist): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / prepare: .github#10

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / build-core / build-core: .github#5

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0xHkyawAAAAB1LhA16FqMQ4N5vCludTqHU1RCRURHRTAzMDcARWRnZQ==
qualify-ci / build-core / build-core: .github#7

! Failed to restore: Cache service responded with 400
qualify-ci / build-core / build-core: .github#25

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / perf-floors: .github#2

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0eHwyawAAAADPqdPkDcuDQr7+BTMm1Ym2Q0gxQUEyMDMwODEzMDYwAEVkZ2U=
qualify-ci / perf-floors: .github#9

! Failed to restore: Cache service responded with 400
qualify-ci / perf-floors: .github#49

Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0-2 Release · 52318855821
Triggered via workflow_dispatch about 34 minutes ago

JOBS
✓ identity in 1m39s (ID 161808113955)
✓ build in 42s (ID 161809190486)
X exercise-legs (macos-latest, wheel) in 15m2s (ID 161809679198)
✓ qualify-prepare in 27s (ID 161809679240)
X exercise-legs (macos-latest, sdist) in 15m2s (ID 161809679330)
✓ exercise-legs (ubuntu-latest, wheel) in 1m10s (ID 161809679493)
✓ exercise-legs (ubuntu-latest, sdist) in 53s (ID 161809679507)
- stash in 0s (ID 161809681642)
✓ qualify-ci / prepare in 24s (ID 161810032353)
- qualify-ci / release-core-floor-smoke (ID 161810035966)
- qualify-ci / docs-build (ID 161810036330)
✓ qualify-ci / build-core / build-core in 9m15s (ID 161810354150)
✓ qualify-ci / perf-floors in 11m19s (ID 161816065027)
✓ qualify-ci / lint in 7m58s (ID 161816065042)
✓ qualify-ci / ace-page-group-isolation in 1m26s (ID 161816065045)
* qualify-ci / visual-test (ID 161816065056)
  * Check TUI screenshots
✓ qualify-ci / tutorial-tests in 1m8s (ID 161816065122)
* qualify-ci / test (3.13) (ID 161816066041)
  * Run tests
* qualify-ci / test (3.12) (ID 161816066105)
  * Run tests (coverage leg)
* qualify-ci / test (3.14) (ID 161816066115)
  * Run tests
- qualify-ci / test-shard in 0s (ID 161816067693)
X exercise in 12s (ID 161818848062)
  X Merge the legs into one exercise observation

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
build: .github#4

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0THcyawAAAADUCpVJMwbaSKnc2oA7hiO+Q08xRURHRTE3MTYARWRnZQ==
build: .github#7

! Failed to restore: Cache service responded with 400
build: .github#24

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-prepare: .github#9

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, wheel): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, sdist): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / prepare: .github#10

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / build-core / build-core: .github#5

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0xHkyawAAAAB1LhA16FqMQ4N5vCludTqHU1RCRURHRTAzMDcARWRnZQ==
qualify-ci / build-core / build-core: .github#7

! Failed to restore: Cache service responded with 400
qualify-ci / build-core / build-core: .github#25

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / perf-floors: .github#2

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0eHwyawAAAADPqdPkDcuDQr7+BTMm1Ym2Q0gxQUEyMDMwODEzMDYwAEVkZ2U=
qualify-ci / perf-floors: .github#9

! Failed to restore: Cache service responded with 400
qualify-ci / perf-floors: .github#49

Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0-2 Release · 52318855821
Triggered via workflow_dispatch about 35 minutes ago

JOBS
✓ identity in 1m39s (ID 161808113955)
✓ build in 42s (ID 161809190486)
X exercise-legs (macos-latest, wheel) in 15m2s (ID 161809679198)
✓ qualify-prepare in 27s (ID 161809679240)
X exercise-legs (macos-latest, sdist) in 15m2s (ID 161809679330)
✓ exercise-legs (ubuntu-latest, wheel) in 1m10s (ID 161809679493)
✓ exercise-legs (ubuntu-latest, sdist) in 53s (ID 161809679507)
- stash in 0s (ID 161809681642)
✓ qualify-ci / prepare in 24s (ID 161810032353)
- qualify-ci / release-core-floor-smoke (ID 161810035966)
- qualify-ci / docs-build (ID 161810036330)
✓ qualify-ci / build-core / build-core in 9m15s (ID 161810354150)
✓ qualify-ci / perf-floors in 11m19s (ID 161816065027)
✓ qualify-ci / lint in 7m58s (ID 161816065042)
✓ qualify-ci / ace-page-group-isolation in 1m26s (ID 161816065045)
* qualify-ci / visual-test (ID 161816065056)
  * Check TUI screenshots
✓ qualify-ci / tutorial-tests in 1m8s (ID 161816065122)
* qualify-ci / test (3.13) (ID 161816066041)
  * Run tests
* qualify-ci / test (3.12) (ID 161816066105)
  * Run tests (coverage leg)
* qualify-ci / test (3.14) (ID 161816066115)
  * Run tests
- qualify-ci / test-shard in 0s (ID 161816067693)
X exercise in 12s (ID 161818848062)
  X Merge the legs into one exercise observation

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
build: .github#4

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0THcyawAAAADUCpVJMwbaSKnc2oA7hiO+Q08xRURHRTE3MTYARWRnZQ==
build: .github#7

! Failed to restore: Cache service responded with 400
build: .github#24

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-prepare: .github#9

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, wheel): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, sdist): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / prepare: .github#10

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / build-core / build-core: .github#5

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0xHkyawAAAAB1LhA16FqMQ4N5vCludTqHU1RCRURHRTAzMDcARWRnZQ==
qualify-ci / build-core / build-core: .github#7

! Failed to restore: Cache service responded with 400
qualify-ci / build-core / build-core: .github#25

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / perf-floors: .github#2

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0eHwyawAAAADPqdPkDcuDQr7+BTMm1Ym2Q0gxQUEyMDMwODEzMDYwAEVkZ2U=
qualify-ci / perf-floors: .github#9

! Failed to restore: Cache service responded with 400
qualify-ci / perf-floors: .github#49

Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0-2 Release · 52318855821
Triggered via workflow_dispatch about 36 minutes ago

JOBS
✓ identity in 1m39s (ID 161808113955)
✓ build in 42s (ID 161809190486)
X exercise-legs (macos-latest, wheel) in 15m2s (ID 161809679198)
✓ qualify-prepare in 27s (ID 161809679240)
X exercise-legs (macos-latest, sdist) in 15m2s (ID 161809679330)
✓ exercise-legs (ubuntu-latest, wheel) in 1m10s (ID 161809679493)
✓ exercise-legs (ubuntu-latest, sdist) in 53s (ID 161809679507)
- stash in 0s (ID 161809681642)
✓ qualify-ci / prepare in 24s (ID 161810032353)
- qualify-ci / release-core-floor-smoke (ID 161810035966)
- qualify-ci / docs-build (ID 161810036330)
✓ qualify-ci / build-core / build-core in 9m15s (ID 161810354150)
✓ qualify-ci / perf-floors in 11m19s (ID 161816065027)
✓ qualify-ci / lint in 7m58s (ID 161816065042)
✓ qualify-ci / ace-page-group-isolation in 1m26s (ID 161816065045)
* qualify-ci / visual-test (ID 161816065056)
  * Check TUI screenshots
✓ qualify-ci / tutorial-tests in 1m8s (ID 161816065122)
* qualify-ci / test (3.13) (ID 161816066041)
  * Run tests
* qualify-ci / test (3.12) (ID 161816066105)
  * Run tests (coverage leg)
* qualify-ci / test (3.14) (ID 161816066115)
  * Run tests
- qualify-ci / test-shard in 0s (ID 161816067693)
X exercise in 12s (ID 161818848062)
  X Merge the legs into one exercise observation

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
build: .github#4

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0THcyawAAAADUCpVJMwbaSKnc2oA7hiO+Q08xRURHRTE3MTYARWRnZQ==
build: .github#7

! Failed to restore: Cache service responded with 400
build: .github#24

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-prepare: .github#9

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, wheel): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, sdist): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / prepare: .github#10

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / build-core / build-core: .github#5

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0xHkyawAAAAB1LhA16FqMQ4N5vCludTqHU1RCRURHRTAzMDcARWRnZQ==
qualify-ci / build-core / build-core: .github#7

! Failed to restore: Cache service responded with 400
qualify-ci / build-core / build-core: .github#25

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / perf-floors: .github#2

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0eHwyawAAAADPqdPkDcuDQr7+BTMm1Ym2Q0gxQUEyMDMwODEzMDYwAEVkZ2U=
qualify-ci / perf-floors: .github#9

! Failed to restore: Cache service responded with 400
qualify-ci / perf-floors: .github#49

Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0-2 Release · 52318855821
Triggered via workflow_dispatch about 37 minutes ago

JOBS
✓ identity in 1m39s (ID 161808113955)
✓ build in 42s (ID 161809190486)
X exercise-legs (macos-latest, wheel) in 15m2s (ID 161809679198)
✓ qualify-prepare in 27s (ID 161809679240)
X exercise-legs (macos-latest, sdist) in 15m2s (ID 161809679330)
✓ exercise-legs (ubuntu-latest, wheel) in 1m10s (ID 161809679493)
✓ exercise-legs (ubuntu-latest, sdist) in 53s (ID 161809679507)
- stash in 0s (ID 161809681642)
✓ qualify-ci / prepare in 24s (ID 161810032353)
- qualify-ci / release-core-floor-smoke (ID 161810035966)
- qualify-ci / docs-build (ID 161810036330)
✓ qualify-ci / build-core / build-core in 9m15s (ID 161810354150)
✓ qualify-ci / perf-floors in 11m19s (ID 161816065027)
✓ qualify-ci / lint in 7m58s (ID 161816065042)
✓ qualify-ci / ace-page-group-isolation in 1m26s (ID 161816065045)
* qualify-ci / visual-test (ID 161816065056)
  * Check TUI screenshots
✓ qualify-ci / tutorial-tests in 1m8s (ID 161816065122)
* qualify-ci / test (3.13) (ID 161816066041)
  * Run tests
* qualify-ci / test (3.12) (ID 161816066105)
  * Run tests (coverage leg)
* qualify-ci / test (3.14) (ID 161816066115)
  * Run tests
- qualify-ci / test-shard in 0s (ID 161816067693)
X exercise in 12s (ID 161818848062)
  X Merge the legs into one exercise observation

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
build: .github#4

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0THcyawAAAADUCpVJMwbaSKnc2oA7hiO+Q08xRURHRTE3MTYARWRnZQ==
build: .github#7

! Failed to restore: Cache service responded with 400
build: .github#24

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-prepare: .github#9

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, wheel): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, sdist): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / prepare: .github#10

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / build-core / build-core: .github#5

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0xHkyawAAAAB1LhA16FqMQ4N5vCludTqHU1RCRURHRTAzMDcARWRnZQ==
qualify-ci / build-core / build-core: .github#7

! Failed to restore: Cache service responded with 400
qualify-ci / build-core / build-core: .github#25

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / perf-floors: .github#2

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0eHwyawAAAADPqdPkDcuDQr7+BTMm1Ym2Q0gxQUEyMDMwODEzMDYwAEVkZ2U=
qualify-ci / perf-floors: .github#9

! Failed to restore: Cache service responded with 400
qualify-ci / perf-floors: .github#49

Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0-2 Release · 52318855821
Triggered via workflow_dispatch about 38 minutes ago

JOBS
✓ identity in 1m39s (ID 161808113955)
✓ build in 42s (ID 161809190486)
X exercise-legs (macos-latest, wheel) in 15m2s (ID 161809679198)
✓ qualify-prepare in 27s (ID 161809679240)
X exercise-legs (macos-latest, sdist) in 15m2s (ID 161809679330)
✓ exercise-legs (ubuntu-latest, wheel) in 1m10s (ID 161809679493)
✓ exercise-legs (ubuntu-latest, sdist) in 53s (ID 161809679507)
- stash in 0s (ID 161809681642)
✓ qualify-ci / prepare in 24s (ID 161810032353)
- qualify-ci / release-core-floor-smoke (ID 161810035966)
- qualify-ci / docs-build (ID 161810036330)
✓ qualify-ci / build-core / build-core in 9m15s (ID 161810354150)
✓ qualify-ci / perf-floors in 11m19s (ID 161816065027)
✓ qualify-ci / lint in 7m58s (ID 161816065042)
✓ qualify-ci / ace-page-group-isolation in 1m26s (ID 161816065045)
* qualify-ci / visual-test (ID 161816065056)
  * Check TUI screenshots
✓ qualify-ci / tutorial-tests in 1m8s (ID 161816065122)
* qualify-ci / test (3.13) (ID 161816066041)
  * Run tests
* qualify-ci / test (3.12) (ID 161816066105)
  * Run tests (coverage leg)
* qualify-ci / test (3.14) (ID 161816066115)
  * Run tests
- qualify-ci / test-shard in 0s (ID 161816067693)
X exercise in 12s (ID 161818848062)
  X Merge the legs into one exercise observation

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
build: .github#4

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0THcyawAAAADUCpVJMwbaSKnc2oA7hiO+Q08xRURHRTE3MTYARWRnZQ==
build: .github#7

! Failed to restore: Cache service responded with 400
build: .github#24

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-prepare: .github#9

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, wheel): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, sdist): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / prepare: .github#10

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / build-core / build-core: .github#5

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0xHkyawAAAAB1LhA16FqMQ4N5vCludTqHU1RCRURHRTAzMDcARWRnZQ==
qualify-ci / build-core / build-core: .github#7

! Failed to restore: Cache service responded with 400
qualify-ci / build-core / build-core: .github#25

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / perf-floors: .github#2

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0eHwyawAAAADPqdPkDcuDQr7+BTMm1Ym2Q0gxQUEyMDMwODEzMDYwAEVkZ2U=
qualify-ci / perf-floors: .github#9

! Failed to restore: Cache service responded with 400
qualify-ci / perf-floors: .github#49

Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0-2 Release · 52318855821
Triggered via workflow_dispatch about 39 minutes ago

JOBS
✓ identity in 1m39s (ID 161808113955)
✓ build in 42s (ID 161809190486)
X exercise-legs (macos-latest, wheel) in 15m2s (ID 161809679198)
✓ qualify-prepare in 27s (ID 161809679240)
X exercise-legs (macos-latest, sdist) in 15m2s (ID 161809679330)
✓ exercise-legs (ubuntu-latest, wheel) in 1m10s (ID 161809679493)
✓ exercise-legs (ubuntu-latest, sdist) in 53s (ID 161809679507)
- stash in 0s (ID 161809681642)
✓ qualify-ci / prepare in 24s (ID 161810032353)
- qualify-ci / release-core-floor-smoke (ID 161810035966)
- qualify-ci / docs-build (ID 161810036330)
✓ qualify-ci / build-core / build-core in 9m15s (ID 161810354150)
✓ qualify-ci / perf-floors in 11m19s (ID 161816065027)
✓ qualify-ci / lint in 7m58s (ID 161816065042)
✓ qualify-ci / ace-page-group-isolation in 1m26s (ID 161816065045)
✓ qualify-ci / visual-test in 25m14s (ID 161816065056)
✓ qualify-ci / tutorial-tests in 1m8s (ID 161816065122)
* qualify-ci / test (3.13) (ID 161816066041)
  * Run tests
* qualify-ci / test (3.12) (ID 161816066105)
  * Run tests (coverage leg)
* qualify-ci / test (3.14) (ID 161816066115)
  * Run tests
- qualify-ci / test-shard in 0s (ID 161816067693)
X exercise in 12s (ID 161818848062)
  X Merge the legs into one exercise observation

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
build: .github#4

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0THcyawAAAADUCpVJMwbaSKnc2oA7hiO+Q08xRURHRTE3MTYARWRnZQ==
build: .github#7

! Failed to restore: Cache service responded with 400
build: .github#24

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-prepare: .github#9

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, wheel): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, sdist): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / prepare: .github#10

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / build-core / build-core: .github#5

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0xHkyawAAAAB1LhA16FqMQ4N5vCludTqHU1RCRURHRTAzMDcARWRnZQ==
qualify-ci / build-core / build-core: .github#7

! Failed to restore: Cache service responded with 400
qualify-ci / build-core / build-core: .github#25

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / visual-test: .github#2

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0tX8yawAAAADkHNWlo52dTaRxUnfBWopgUEhYMzFFREdFMDYxOQBFZGdl
qualify-ci / visual-test: .github#9

! Failed to restore: Cache service responded with 400
qualify-ci / visual-test: .github#49

Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0-2 Release · 52318855821
Triggered via workflow_dispatch about 40 minutes ago

JOBS
✓ identity in 1m39s (ID 161808113955)
✓ build in 42s (ID 161809190486)
X exercise-legs (macos-latest, wheel) in 15m2s (ID 161809679198)
✓ qualify-prepare in 27s (ID 161809679240)
X exercise-legs (macos-latest, sdist) in 15m2s (ID 161809679330)
✓ exercise-legs (ubuntu-latest, wheel) in 1m10s (ID 161809679493)
✓ exercise-legs (ubuntu-latest, sdist) in 53s (ID 161809679507)
- stash in 0s (ID 161809681642)
✓ qualify-ci / prepare in 24s (ID 161810032353)
- qualify-ci / release-core-floor-smoke (ID 161810035966)
- qualify-ci / docs-build (ID 161810036330)
✓ qualify-ci / build-core / build-core in 9m15s (ID 161810354150)
✓ qualify-ci / perf-floors in 11m19s (ID 161816065027)
✓ qualify-ci / lint in 7m58s (ID 161816065042)
✓ qualify-ci / ace-page-group-isolation in 1m26s (ID 161816065045)
✓ qualify-ci / visual-test in 25m14s (ID 161816065056)
✓ qualify-ci / tutorial-tests in 1m8s (ID 161816065122)
* qualify-ci / test (3.13) (ID 161816066041)
  * Run tests
* qualify-ci / test (3.12) (ID 161816066105)
  * Run tests (coverage leg)
* qualify-ci / test (3.14) (ID 161816066115)
  * Run tests
- qualify-ci / test-shard in 0s (ID 161816067693)
X exercise in 12s (ID 161818848062)
  X Merge the legs into one exercise observation

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
build: .github#4

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0THcyawAAAADUCpVJMwbaSKnc2oA7hiO+Q08xRURHRTE3MTYARWRnZQ==
build: .github#7

! Failed to restore: Cache service responded with 400
build: .github#24

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-prepare: .github#9

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, wheel): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, sdist): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / prepare: .github#10

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / build-core / build-core: .github#5

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0xHkyawAAAAB1LhA16FqMQ4N5vCludTqHU1RCRURHRTAzMDcARWRnZQ==
qualify-ci / build-core / build-core: .github#7

! Failed to restore: Cache service responded with 400
qualify-ci / build-core / build-core: .github#25

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / visual-test: .github#2

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0tX8yawAAAADkHNWlo52dTaRxUnfBWopgUEhYMzFFREdFMDYxOQBFZGdl
qualify-ci / visual-test: .github#9

! Failed to restore: Cache service responded with 400
qualify-ci / visual-test: .github#49

Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0-2 Release · 52318855821
Triggered via workflow_dispatch about 41 minutes ago

JOBS
✓ identity in 1m39s (ID 161808113955)
✓ build in 42s (ID 161809190486)
X exercise-legs (macos-latest, wheel) in 15m2s (ID 161809679198)
✓ qualify-prepare in 27s (ID 161809679240)
X exercise-legs (macos-latest, sdist) in 15m2s (ID 161809679330)
✓ exercise-legs (ubuntu-latest, wheel) in 1m10s (ID 161809679493)
✓ exercise-legs (ubuntu-latest, sdist) in 53s (ID 161809679507)
- stash in 0s (ID 161809681642)
✓ qualify-ci / prepare in 24s (ID 161810032353)
- qualify-ci / release-core-floor-smoke (ID 161810035966)
- qualify-ci / docs-build (ID 161810036330)
✓ qualify-ci / build-core / build-core in 9m15s (ID 161810354150)
✓ qualify-ci / perf-floors in 11m19s (ID 161816065027)
✓ qualify-ci / lint in 7m58s (ID 161816065042)
✓ qualify-ci / ace-page-group-isolation in 1m26s (ID 161816065045)
✓ qualify-ci / visual-test in 25m14s (ID 161816065056)
✓ qualify-ci / tutorial-tests in 1m8s (ID 161816065122)
* qualify-ci / test (3.13) (ID 161816066041)
  * Run tests
* qualify-ci / test (3.12) (ID 161816066105)
  * Run tests (coverage leg)
* qualify-ci / test (3.14) (ID 161816066115)
  * Run tests
- qualify-ci / test-shard in 0s (ID 161816067693)
X exercise in 12s (ID 161818848062)
  X Merge the legs into one exercise observation

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
build: .github#4

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0THcyawAAAADUCpVJMwbaSKnc2oA7hiO+Q08xRURHRTE3MTYARWRnZQ==
build: .github#7

! Failed to restore: Cache service responded with 400
build: .github#24

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-prepare: .github#9

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, wheel): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, sdist): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / prepare: .github#10

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / build-core / build-core: .github#5

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0xHkyawAAAAB1LhA16FqMQ4N5vCludTqHU1RCRURHRTAzMDcARWRnZQ==
qualify-ci / build-core / build-core: .github#7

! Failed to restore: Cache service responded with 400
qualify-ci / build-core / build-core: .github#25

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / visual-test: .github#2

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0tX8yawAAAADkHNWlo52dTaRxUnfBWopgUEhYMzFFREdFMDYxOQBFZGdl
qualify-ci / visual-test: .github#9

! Failed to restore: Cache service responded with 400
qualify-ci / visual-test: .github#49

Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0-2 Release · 52318855821
Triggered via workflow_dispatch about 42 minutes ago

JOBS
✓ identity in 1m39s (ID 161808113955)
✓ build in 42s (ID 161809190486)
X exercise-legs (macos-latest, wheel) in 15m2s (ID 161809679198)
✓ qualify-prepare in 27s (ID 161809679240)
X exercise-legs (macos-latest, sdist) in 15m2s (ID 161809679330)
✓ exercise-legs (ubuntu-latest, wheel) in 1m10s (ID 161809679493)
✓ exercise-legs (ubuntu-latest, sdist) in 53s (ID 161809679507)
- stash in 0s (ID 161809681642)
✓ qualify-ci / prepare in 24s (ID 161810032353)
- qualify-ci / release-core-floor-smoke (ID 161810035966)
- qualify-ci / docs-build (ID 161810036330)
✓ qualify-ci / build-core / build-core in 9m15s (ID 161810354150)
✓ qualify-ci / perf-floors in 11m19s (ID 161816065027)
✓ qualify-ci / lint in 7m58s (ID 161816065042)
✓ qualify-ci / ace-page-group-isolation in 1m26s (ID 161816065045)
✓ qualify-ci / visual-test in 25m14s (ID 161816065056)
✓ qualify-ci / tutorial-tests in 1m8s (ID 161816065122)
* qualify-ci / test (3.13) (ID 161816066041)
  * Run tests
* qualify-ci / test (3.12) (ID 161816066105)
  * Run tests (coverage leg)
* qualify-ci / test (3.14) (ID 161816066115)
  * Run tests
- qualify-ci / test-shard in 0s (ID 161816067693)
X exercise in 12s (ID 161818848062)
  X Merge the legs into one exercise observation

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
build: .github#4

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0THcyawAAAADUCpVJMwbaSKnc2oA7hiO+Q08xRURHRTE3MTYARWRnZQ==
build: .github#7

! Failed to restore: Cache service responded with 400
build: .github#24

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-prepare: .github#9

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, wheel): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, sdist): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / prepare: .github#10

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / build-core / build-core: .github#5

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0xHkyawAAAAB1LhA16FqMQ4N5vCludTqHU1RCRURHRTAzMDcARWRnZQ==
qualify-ci / build-core / build-core: .github#7

! Failed to restore: Cache service responded with 400
qualify-ci / build-core / build-core: .github#25

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / visual-test: .github#2

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0tX8yawAAAADkHNWlo52dTaRxUnfBWopgUEhYMzFFREdFMDYxOQBFZGdl
qualify-ci / visual-test: .github#9

! Failed to restore: Cache service responded with 400
qualify-ci / visual-test: .github#49

Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0-2 Release · 52318855821
Triggered via workflow_dispatch about 43 minutes ago

JOBS
✓ identity in 1m39s (ID 161808113955)
✓ build in 42s (ID 161809190486)
X exercise-legs (macos-latest, wheel) in 15m2s (ID 161809679198)
✓ qualify-prepare in 27s (ID 161809679240)
X exercise-legs (macos-latest, sdist) in 15m2s (ID 161809679330)
✓ exercise-legs (ubuntu-latest, wheel) in 1m10s (ID 161809679493)
✓ exercise-legs (ubuntu-latest, sdist) in 53s (ID 161809679507)
- stash in 0s (ID 161809681642)
✓ qualify-ci / prepare in 24s (ID 161810032353)
- qualify-ci / release-core-floor-smoke (ID 161810035966)
- qualify-ci / docs-build (ID 161810036330)
✓ qualify-ci / build-core / build-core in 9m15s (ID 161810354150)
✓ qualify-ci / perf-floors in 11m19s (ID 161816065027)
✓ qualify-ci / lint in 7m58s (ID 161816065042)
✓ qualify-ci / ace-page-group-isolation in 1m26s (ID 161816065045)
✓ qualify-ci / visual-test in 25m14s (ID 161816065056)
✓ qualify-ci / tutorial-tests in 1m8s (ID 161816065122)
* qualify-ci / test (3.13) (ID 161816066041)
  * Run tests
* qualify-ci / test (3.12) (ID 161816066105)
  * Run tests (coverage leg)
* qualify-ci / test (3.14) (ID 161816066115)
  * Run tests
- qualify-ci / test-shard in 0s (ID 161816067693)
X exercise in 12s (ID 161818848062)
  X Merge the legs into one exercise observation

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
build: .github#4

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0THcyawAAAADUCpVJMwbaSKnc2oA7hiO+Q08xRURHRTE3MTYARWRnZQ==
build: .github#7

! Failed to restore: Cache service responded with 400
build: .github#24

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-prepare: .github#9

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, wheel): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, sdist): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / prepare: .github#10

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / build-core / build-core: .github#5

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0xHkyawAAAAB1LhA16FqMQ4N5vCludTqHU1RCRURHRTAzMDcARWRnZQ==
qualify-ci / build-core / build-core: .github#7

! Failed to restore: Cache service responded with 400
qualify-ci / build-core / build-core: .github#25

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / visual-test: .github#2

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0tX8yawAAAADkHNWlo52dTaRxUnfBWopgUEhYMzFFREdFMDYxOQBFZGdl
qualify-ci / visual-test: .github#9

! Failed to restore: Cache service responded with 400
qualify-ci / visual-test: .github#49

Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0-2 Release · 52318855821
Triggered via workflow_dispatch about 44 minutes ago

JOBS
✓ identity in 1m39s (ID 161808113955)
✓ build in 42s (ID 161809190486)
X exercise-legs (macos-latest, wheel) in 15m2s (ID 161809679198)
✓ qualify-prepare in 27s (ID 161809679240)
X exercise-legs (macos-latest, sdist) in 15m2s (ID 161809679330)
✓ exercise-legs (ubuntu-latest, wheel) in 1m10s (ID 161809679493)
✓ exercise-legs (ubuntu-latest, sdist) in 53s (ID 161809679507)
- stash in 0s (ID 161809681642)
✓ qualify-ci / prepare in 24s (ID 161810032353)
- qualify-ci / release-core-floor-smoke (ID 161810035966)
- qualify-ci / docs-build (ID 161810036330)
✓ qualify-ci / build-core / build-core in 9m15s (ID 161810354150)
✓ qualify-ci / perf-floors in 11m19s (ID 161816065027)
✓ qualify-ci / lint in 7m58s (ID 161816065042)
✓ qualify-ci / ace-page-group-isolation in 1m26s (ID 161816065045)
✓ qualify-ci / visual-test in 25m14s (ID 161816065056)
✓ qualify-ci / tutorial-tests in 1m8s (ID 161816065122)
* qualify-ci / test (3.13) (ID 161816066041)
  * Run tests
* qualify-ci / test (3.12) (ID 161816066105)
  * Run tests (coverage leg)
* qualify-ci / test (3.14) (ID 161816066115)
  * Run tests
- qualify-ci / test-shard in 0s (ID 161816067693)
X exercise in 12s (ID 161818848062)
  X Merge the legs into one exercise observation

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
build: .github#4

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0THcyawAAAADUCpVJMwbaSKnc2oA7hiO+Q08xRURHRTE3MTYARWRnZQ==
build: .github#7

! Failed to restore: Cache service responded with 400
build: .github#24

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-prepare: .github#9

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, wheel): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, sdist): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / prepare: .github#10

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / build-core / build-core: .github#5

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0xHkyawAAAAB1LhA16FqMQ4N5vCludTqHU1RCRURHRTAzMDcARWRnZQ==
qualify-ci / build-core / build-core: .github#7

! Failed to restore: Cache service responded with 400
qualify-ci / build-core / build-core: .github#25

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / visual-test: .github#2

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0tX8yawAAAADkHNWlo52dTaRxUnfBWopgUEhYMzFFREdFMDYxOQBFZGdl
qualify-ci / visual-test: .github#9

! Failed to restore: Cache service responded with 400
qualify-ci / visual-test: .github#49

Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0-2 Release · 52318855821
Triggered via workflow_dispatch about 45 minutes ago

JOBS
✓ identity in 1m39s (ID 161808113955)
✓ build in 42s (ID 161809190486)
X exercise-legs (macos-latest, wheel) in 15m2s (ID 161809679198)
✓ qualify-prepare in 27s (ID 161809679240)
X exercise-legs (macos-latest, sdist) in 15m2s (ID 161809679330)
✓ exercise-legs (ubuntu-latest, wheel) in 1m10s (ID 161809679493)
✓ exercise-legs (ubuntu-latest, sdist) in 53s (ID 161809679507)
- stash in 0s (ID 161809681642)
✓ qualify-ci / prepare in 24s (ID 161810032353)
- qualify-ci / release-core-floor-smoke (ID 161810035966)
- qualify-ci / docs-build (ID 161810036330)
✓ qualify-ci / build-core / build-core in 9m15s (ID 161810354150)
✓ qualify-ci / perf-floors in 11m19s (ID 161816065027)
✓ qualify-ci / lint in 7m58s (ID 161816065042)
✓ qualify-ci / ace-page-group-isolation in 1m26s (ID 161816065045)
✓ qualify-ci / visual-test in 25m14s (ID 161816065056)
✓ qualify-ci / tutorial-tests in 1m8s (ID 161816065122)
* qualify-ci / test (3.13) (ID 161816066041)
  * Run tests
* qualify-ci / test (3.12) (ID 161816066105)
  * Run tests (coverage leg)
* qualify-ci / test (3.14) (ID 161816066115)
  * Run tests
- qualify-ci / test-shard in 0s (ID 161816067693)
X exercise in 12s (ID 161818848062)
  X Merge the legs into one exercise observation

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
build: .github#4

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0THcyawAAAADUCpVJMwbaSKnc2oA7hiO+Q08xRURHRTE3MTYARWRnZQ==
build: .github#7

! Failed to restore: Cache service responded with 400
build: .github#24

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-prepare: .github#9

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, wheel): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, sdist): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / prepare: .github#10

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / build-core / build-core: .github#5

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0xHkyawAAAAB1LhA16FqMQ4N5vCludTqHU1RCRURHRTAzMDcARWRnZQ==
qualify-ci / build-core / build-core: .github#7

! Failed to restore: Cache service responded with 400
qualify-ci / build-core / build-core: .github#25

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / visual-test: .github#2

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0tX8yawAAAADkHNWlo52dTaRxUnfBWopgUEhYMzFFREdFMDYxOQBFZGdl
qualify-ci / visual-test: .github#9

! Failed to restore: Cache service responded with 400
qualify-ci / visual-test: .github#49

Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0-2 Release · 52318855821
Triggered via workflow_dispatch about 46 minutes ago

JOBS
✓ identity in 1m39s (ID 161808113955)
✓ build in 42s (ID 161809190486)
X exercise-legs (macos-latest, wheel) in 15m2s (ID 161809679198)
✓ qualify-prepare in 27s (ID 161809679240)
X exercise-legs (macos-latest, sdist) in 15m2s (ID 161809679330)
✓ exercise-legs (ubuntu-latest, wheel) in 1m10s (ID 161809679493)
✓ exercise-legs (ubuntu-latest, sdist) in 53s (ID 161809679507)
- stash in 0s (ID 161809681642)
✓ qualify-ci / prepare in 24s (ID 161810032353)
- qualify-ci / release-core-floor-smoke (ID 161810035966)
- qualify-ci / docs-build (ID 161810036330)
✓ qualify-ci / build-core / build-core in 9m15s (ID 161810354150)
✓ qualify-ci / perf-floors in 11m19s (ID 161816065027)
✓ qualify-ci / lint in 7m58s (ID 161816065042)
✓ qualify-ci / ace-page-group-isolation in 1m26s (ID 161816065045)
✓ qualify-ci / visual-test in 25m14s (ID 161816065056)
✓ qualify-ci / tutorial-tests in 1m8s (ID 161816065122)
* qualify-ci / test (3.13) (ID 161816066041)
  * Run tests
* qualify-ci / test (3.12) (ID 161816066105)
  * Run tests (coverage leg)
* qualify-ci / test (3.14) (ID 161816066115)
  * Run tests
- qualify-ci / test-shard in 0s (ID 161816067693)
X exercise in 12s (ID 161818848062)
  X Merge the legs into one exercise observation

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
build: .github#4

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0THcyawAAAADUCpVJMwbaSKnc2oA7hiO+Q08xRURHRTE3MTYARWRnZQ==
build: .github#7

! Failed to restore: Cache service responded with 400
build: .github#24

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-prepare: .github#9

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, wheel): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, sdist): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / prepare: .github#10

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / build-core / build-core: .github#5

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0xHkyawAAAAB1LhA16FqMQ4N5vCludTqHU1RCRURHRTAzMDcARWRnZQ==
qualify-ci / build-core / build-core: .github#7

! Failed to restore: Cache service responded with 400
qualify-ci / build-core / build-core: .github#25

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / visual-test: .github#2

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0tX8yawAAAADkHNWlo52dTaRxUnfBWopgUEhYMzFFREdFMDYxOQBFZGdl
qualify-ci / visual-test: .github#9

! Failed to restore: Cache service responded with 400
qualify-ci / visual-test: .github#49

Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0-2 Release · 52318855821
Triggered via workflow_dispatch about 47 minutes ago

JOBS
✓ identity in 1m39s (ID 161808113955)
✓ build in 42s (ID 161809190486)
X exercise-legs (macos-latest, wheel) in 15m2s (ID 161809679198)
✓ qualify-prepare in 27s (ID 161809679240)
X exercise-legs (macos-latest, sdist) in 15m2s (ID 161809679330)
✓ exercise-legs (ubuntu-latest, wheel) in 1m10s (ID 161809679493)
✓ exercise-legs (ubuntu-latest, sdist) in 53s (ID 161809679507)
- stash in 0s (ID 161809681642)
✓ qualify-ci / prepare in 24s (ID 161810032353)
- qualify-ci / release-core-floor-smoke (ID 161810035966)
- qualify-ci / docs-build (ID 161810036330)
✓ qualify-ci / build-core / build-core in 9m15s (ID 161810354150)
✓ qualify-ci / perf-floors in 11m19s (ID 161816065027)
✓ qualify-ci / lint in 7m58s (ID 161816065042)
✓ qualify-ci / ace-page-group-isolation in 1m26s (ID 161816065045)
✓ qualify-ci / visual-test in 25m14s (ID 161816065056)
✓ qualify-ci / tutorial-tests in 1m8s (ID 161816065122)
* qualify-ci / test (3.13) (ID 161816066041)
  * Run tests
* qualify-ci / test (3.12) (ID 161816066105)
  * Run tests (coverage leg)
* qualify-ci / test (3.14) (ID 161816066115)
  * Run tests
- qualify-ci / test-shard in 0s (ID 161816067693)
X exercise in 12s (ID 161818848062)
  X Merge the legs into one exercise observation

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
build: .github#4

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0THcyawAAAADUCpVJMwbaSKnc2oA7hiO+Q08xRURHRTE3MTYARWRnZQ==
build: .github#7

! Failed to restore: Cache service responded with 400
build: .github#24

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-prepare: .github#9

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, wheel): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, sdist): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / prepare: .github#10

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / build-core / build-core: .github#5

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0xHkyawAAAAB1LhA16FqMQ4N5vCludTqHU1RCRURHRTAzMDcARWRnZQ==
qualify-ci / build-core / build-core: .github#7

! Failed to restore: Cache service responded with 400
qualify-ci / build-core / build-core: .github#25

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / visual-test: .github#2

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0tX8yawAAAADkHNWlo52dTaRxUnfBWopgUEhYMzFFREdFMDYxOQBFZGdl
qualify-ci / visual-test: .github#9

! Failed to restore: Cache service responded with 400
qualify-ci / visual-test: .github#49

Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0-2 Release · 52318855821
Triggered via workflow_dispatch about 48 minutes ago

JOBS
✓ identity in 1m39s (ID 161808113955)
✓ build in 42s (ID 161809190486)
X exercise-legs (macos-latest, wheel) in 15m2s (ID 161809679198)
✓ qualify-prepare in 27s (ID 161809679240)
X exercise-legs (macos-latest, sdist) in 15m2s (ID 161809679330)
✓ exercise-legs (ubuntu-latest, wheel) in 1m10s (ID 161809679493)
✓ exercise-legs (ubuntu-latest, sdist) in 53s (ID 161809679507)
- stash in 0s (ID 161809681642)
✓ qualify-ci / prepare in 24s (ID 161810032353)
- qualify-ci / release-core-floor-smoke (ID 161810035966)
- qualify-ci / docs-build (ID 161810036330)
✓ qualify-ci / build-core / build-core in 9m15s (ID 161810354150)
✓ qualify-ci / perf-floors in 11m19s (ID 161816065027)
✓ qualify-ci / lint in 7m58s (ID 161816065042)
✓ qualify-ci / ace-page-group-isolation in 1m26s (ID 161816065045)
✓ qualify-ci / visual-test in 25m14s (ID 161816065056)
✓ qualify-ci / tutorial-tests in 1m8s (ID 161816065122)
* qualify-ci / test (3.13) (ID 161816066041)
  * Run tests
* qualify-ci / test (3.12) (ID 161816066105)
  * Run tests (coverage leg)
* qualify-ci / test (3.14) (ID 161816066115)
  * Run tests
- qualify-ci / test-shard in 0s (ID 161816067693)
X exercise in 12s (ID 161818848062)
  X Merge the legs into one exercise observation

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
build: .github#4

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0THcyawAAAADUCpVJMwbaSKnc2oA7hiO+Q08xRURHRTE3MTYARWRnZQ==
build: .github#7

! Failed to restore: Cache service responded with 400
build: .github#24

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-prepare: .github#9

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, wheel): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, sdist): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / prepare: .github#10

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / build-core / build-core: .github#5

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0xHkyawAAAAB1LhA16FqMQ4N5vCludTqHU1RCRURHRTAzMDcARWRnZQ==
qualify-ci / build-core / build-core: .github#7

! Failed to restore: Cache service responded with 400
qualify-ci / build-core / build-core: .github#25

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / visual-test: .github#2

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0tX8yawAAAADkHNWlo52dTaRxUnfBWopgUEhYMzFFREdFMDYxOQBFZGdl
qualify-ci / visual-test: .github#9

! Failed to restore: Cache service responded with 400
qualify-ci / visual-test: .github#49

Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0-2 Release · 52318855821
Triggered via workflow_dispatch about 49 minutes ago

JOBS
✓ identity in 1m39s (ID 161808113955)
✓ build in 42s (ID 161809190486)
X exercise-legs (macos-latest, wheel) in 15m2s (ID 161809679198)
✓ qualify-prepare in 27s (ID 161809679240)
X exercise-legs (macos-latest, sdist) in 15m2s (ID 161809679330)
✓ exercise-legs (ubuntu-latest, wheel) in 1m10s (ID 161809679493)
✓ exercise-legs (ubuntu-latest, sdist) in 53s (ID 161809679507)
- stash in 0s (ID 161809681642)
✓ qualify-ci / prepare in 24s (ID 161810032353)
- qualify-ci / release-core-floor-smoke (ID 161810035966)
- qualify-ci / docs-build (ID 161810036330)
✓ qualify-ci / build-core / build-core in 9m15s (ID 161810354150)
✓ qualify-ci / perf-floors in 11m19s (ID 161816065027)
✓ qualify-ci / lint in 7m58s (ID 161816065042)
✓ qualify-ci / ace-page-group-isolation in 1m26s (ID 161816065045)
✓ qualify-ci / visual-test in 25m14s (ID 161816065056)
✓ qualify-ci / tutorial-tests in 1m8s (ID 161816065122)
* qualify-ci / test (3.13) (ID 161816066041)
  * Run tests
* qualify-ci / test (3.12) (ID 161816066105)
  * Run tests (coverage leg)
* qualify-ci / test (3.14) (ID 161816066115)
  * Run tests
- qualify-ci / test-shard in 0s (ID 161816067693)
X exercise in 12s (ID 161818848062)
  X Merge the legs into one exercise observation

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
build: .github#4

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0THcyawAAAADUCpVJMwbaSKnc2oA7hiO+Q08xRURHRTE3MTYARWRnZQ==
build: .github#7

! Failed to restore: Cache service responded with 400
build: .github#24

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-prepare: .github#9

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, wheel): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, sdist): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / prepare: .github#10

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / build-core / build-core: .github#5

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0xHkyawAAAAB1LhA16FqMQ4N5vCludTqHU1RCRURHRTAzMDcARWRnZQ==
qualify-ci / build-core / build-core: .github#7

! Failed to restore: Cache service responded with 400
qualify-ci / build-core / build-core: .github#25

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / visual-test: .github#2

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0tX8yawAAAADkHNWlo52dTaRxUnfBWopgUEhYMzFFREdFMDYxOQBFZGdl
qualify-ci / visual-test: .github#9

! Failed to restore: Cache service responded with 400
qualify-ci / visual-test: .github#49

Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0-2 Release · 52318855821
Triggered via workflow_dispatch about 50 minutes ago

JOBS
✓ identity in 1m39s (ID 161808113955)
✓ build in 42s (ID 161809190486)
X exercise-legs (macos-latest, wheel) in 15m2s (ID 161809679198)
✓ qualify-prepare in 27s (ID 161809679240)
X exercise-legs (macos-latest, sdist) in 15m2s (ID 161809679330)
✓ exercise-legs (ubuntu-latest, wheel) in 1m10s (ID 161809679493)
✓ exercise-legs (ubuntu-latest, sdist) in 53s (ID 161809679507)
- stash in 0s (ID 161809681642)
✓ qualify-ci / prepare in 24s (ID 161810032353)
- qualify-ci / release-core-floor-smoke (ID 161810035966)
- qualify-ci / docs-build (ID 161810036330)
✓ qualify-ci / build-core / build-core in 9m15s (ID 161810354150)
✓ qualify-ci / perf-floors in 11m19s (ID 161816065027)
✓ qualify-ci / lint in 7m58s (ID 161816065042)
✓ qualify-ci / ace-page-group-isolation in 1m26s (ID 161816065045)
✓ qualify-ci / visual-test in 25m14s (ID 161816065056)
✓ qualify-ci / tutorial-tests in 1m8s (ID 161816065122)
* qualify-ci / test (3.13) (ID 161816066041)
  * Run tests
* qualify-ci / test (3.12) (ID 161816066105)
  * Run tests (coverage leg)
* qualify-ci / test (3.14) (ID 161816066115)
  * Run tests
- qualify-ci / test-shard in 0s (ID 161816067693)
X exercise in 12s (ID 161818848062)
  X Merge the legs into one exercise observation

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
build: .github#4

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0THcyawAAAADUCpVJMwbaSKnc2oA7hiO+Q08xRURHRTE3MTYARWRnZQ==
build: .github#7

! Failed to restore: Cache service responded with 400
build: .github#24

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-prepare: .github#9

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, wheel): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, sdist): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / prepare: .github#10

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / build-core / build-core: .github#5

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0xHkyawAAAAB1LhA16FqMQ4N5vCludTqHU1RCRURHRTAzMDcARWRnZQ==
qualify-ci / build-core / build-core: .github#7

! Failed to restore: Cache service responded with 400
qualify-ci / build-core / build-core: .github#25

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / visual-test: .github#2

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0tX8yawAAAADkHNWlo52dTaRxUnfBWopgUEhYMzFFREdFMDYxOQBFZGdl
qualify-ci / visual-test: .github#9

! Failed to restore: Cache service responded with 400
qualify-ci / visual-test: .github#49

Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0-2 Release · 52318855821
Triggered via workflow_dispatch about 51 minutes ago

JOBS
✓ identity in 1m39s (ID 161808113955)
✓ build in 42s (ID 161809190486)
X exercise-legs (macos-latest, wheel) in 15m2s (ID 161809679198)
✓ qualify-prepare in 27s (ID 161809679240)
X exercise-legs (macos-latest, sdist) in 15m2s (ID 161809679330)
✓ exercise-legs (ubuntu-latest, wheel) in 1m10s (ID 161809679493)
✓ exercise-legs (ubuntu-latest, sdist) in 53s (ID 161809679507)
- stash in 0s (ID 161809681642)
✓ qualify-ci / prepare in 24s (ID 161810032353)
- qualify-ci / release-core-floor-smoke (ID 161810035966)
- qualify-ci / docs-build (ID 161810036330)
✓ qualify-ci / build-core / build-core in 9m15s (ID 161810354150)
✓ qualify-ci / perf-floors in 11m19s (ID 161816065027)
✓ qualify-ci / lint in 7m58s (ID 161816065042)
✓ qualify-ci / ace-page-group-isolation in 1m26s (ID 161816065045)
✓ qualify-ci / visual-test in 25m14s (ID 161816065056)
✓ qualify-ci / tutorial-tests in 1m8s (ID 161816065122)
* qualify-ci / test (3.13) (ID 161816066041)
  * Run tests
* qualify-ci / test (3.12) (ID 161816066105)
  * Run tests (coverage leg)
* qualify-ci / test (3.14) (ID 161816066115)
  * Run tests
- qualify-ci / test-shard in 0s (ID 161816067693)
X exercise in 12s (ID 161818848062)
  X Merge the legs into one exercise observation

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
build: .github#4

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0THcyawAAAADUCpVJMwbaSKnc2oA7hiO+Q08xRURHRTE3MTYARWRnZQ==
build: .github#7

! Failed to restore: Cache service responded with 400
build: .github#24

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-prepare: .github#9

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, wheel): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, sdist): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / prepare: .github#10

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / build-core / build-core: .github#5

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0xHkyawAAAAB1LhA16FqMQ4N5vCludTqHU1RCRURHRTAzMDcARWRnZQ==
qualify-ci / build-core / build-core: .github#7

! Failed to restore: Cache service responded with 400
qualify-ci / build-core / build-core: .github#25

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / visual-test: .github#2

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0tX8yawAAAADkHNWlo52dTaRxUnfBWopgUEhYMzFFREdFMDYxOQBFZGdl
qualify-ci / visual-test: .github#9

! Failed to restore: Cache service responded with 400
qualify-ci / visual-test: .github#49

Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0-2 Release · 52318855821
Triggered via workflow_dispatch about 52 minutes ago

JOBS
✓ identity in 1m39s (ID 161808113955)
✓ build in 42s (ID 161809190486)
X exercise-legs (macos-latest, wheel) in 15m2s (ID 161809679198)
✓ qualify-prepare in 27s (ID 161809679240)
X exercise-legs (macos-latest, sdist) in 15m2s (ID 161809679330)
✓ exercise-legs (ubuntu-latest, wheel) in 1m10s (ID 161809679493)
✓ exercise-legs (ubuntu-latest, sdist) in 53s (ID 161809679507)
- stash in 0s (ID 161809681642)
✓ qualify-ci / prepare in 24s (ID 161810032353)
- qualify-ci / release-core-floor-smoke (ID 161810035966)
- qualify-ci / docs-build (ID 161810036330)
✓ qualify-ci / build-core / build-core in 9m15s (ID 161810354150)
✓ qualify-ci / perf-floors in 11m19s (ID 161816065027)
✓ qualify-ci / lint in 7m58s (ID 161816065042)
✓ qualify-ci / ace-page-group-isolation in 1m26s (ID 161816065045)
✓ qualify-ci / visual-test in 25m14s (ID 161816065056)
✓ qualify-ci / tutorial-tests in 1m8s (ID 161816065122)
* qualify-ci / test (3.13) (ID 161816066041)
  * Run tests
* qualify-ci / test (3.12) (ID 161816066105)
  * Run tests (coverage leg)
* qualify-ci / test (3.14) (ID 161816066115)
  * Run tests
- qualify-ci / test-shard in 0s (ID 161816067693)
X exercise in 12s (ID 161818848062)
  X Merge the legs into one exercise observation

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
build: .github#4

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0THcyawAAAADUCpVJMwbaSKnc2oA7hiO+Q08xRURHRTE3MTYARWRnZQ==
build: .github#7

! Failed to restore: Cache service responded with 400
build: .github#24

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-prepare: .github#9

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, wheel): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, sdist): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / prepare: .github#10

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / build-core / build-core: .github#5

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0xHkyawAAAAB1LhA16FqMQ4N5vCludTqHU1RCRURHRTAzMDcARWRnZQ==
qualify-ci / build-core / build-core: .github#7

! Failed to restore: Cache service responded with 400
qualify-ci / build-core / build-core: .github#25

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / visual-test: .github#2

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0tX8yawAAAADkHNWlo52dTaRxUnfBWopgUEhYMzFFREdFMDYxOQBFZGdl
qualify-ci / visual-test: .github#9

! Failed to restore: Cache service responded with 400
qualify-ci / visual-test: .github#49

Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0-2 Release · 52318855821
Triggered via workflow_dispatch about 53 minutes ago

JOBS
✓ identity in 1m39s (ID 161808113955)
✓ build in 42s (ID 161809190486)
X exercise-legs (macos-latest, wheel) in 15m2s (ID 161809679198)
✓ qualify-prepare in 27s (ID 161809679240)
X exercise-legs (macos-latest, sdist) in 15m2s (ID 161809679330)
✓ exercise-legs (ubuntu-latest, wheel) in 1m10s (ID 161809679493)
✓ exercise-legs (ubuntu-latest, sdist) in 53s (ID 161809679507)
- stash in 0s (ID 161809681642)
✓ qualify-ci / prepare in 24s (ID 161810032353)
- qualify-ci / release-core-floor-smoke (ID 161810035966)
- qualify-ci / docs-build (ID 161810036330)
✓ qualify-ci / build-core / build-core in 9m15s (ID 161810354150)
✓ qualify-ci / perf-floors in 11m19s (ID 161816065027)
✓ qualify-ci / lint in 7m58s (ID 161816065042)
✓ qualify-ci / ace-page-group-isolation in 1m26s (ID 161816065045)
✓ qualify-ci / visual-test in 25m14s (ID 161816065056)
✓ qualify-ci / tutorial-tests in 1m8s (ID 161816065122)
* qualify-ci / test (3.13) (ID 161816066041)
  * Run tests
* qualify-ci / test (3.12) (ID 161816066105)
  * Run tests (coverage leg)
* qualify-ci / test (3.14) (ID 161816066115)
  * Run tests
- qualify-ci / test-shard in 0s (ID 161816067693)
X exercise in 12s (ID 161818848062)
  X Merge the legs into one exercise observation

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
build: .github#4

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0THcyawAAAADUCpVJMwbaSKnc2oA7hiO+Q08xRURHRTE3MTYARWRnZQ==
build: .github#7

! Failed to restore: Cache service responded with 400
build: .github#24

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-prepare: .github#9

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, wheel): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, sdist): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / prepare: .github#10

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / build-core / build-core: .github#5

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0xHkyawAAAAB1LhA16FqMQ4N5vCludTqHU1RCRURHRTAzMDcARWRnZQ==
qualify-ci / build-core / build-core: .github#7

! Failed to restore: Cache service responded with 400
qualify-ci / build-core / build-core: .github#25

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / visual-test: .github#2

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0tX8yawAAAADkHNWlo52dTaRxUnfBWopgUEhYMzFFREdFMDYxOQBFZGdl
qualify-ci / visual-test: .github#9

! Failed to restore: Cache service responded with 400
qualify-ci / visual-test: .github#49

Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0-2 Release · 52318855821
Triggered via workflow_dispatch about 54 minutes ago

JOBS
✓ identity in 1m39s (ID 161808113955)
✓ build in 42s (ID 161809190486)
X exercise-legs (macos-latest, wheel) in 15m2s (ID 161809679198)
✓ qualify-prepare in 27s (ID 161809679240)
X exercise-legs (macos-latest, sdist) in 15m2s (ID 161809679330)
✓ exercise-legs (ubuntu-latest, wheel) in 1m10s (ID 161809679493)
✓ exercise-legs (ubuntu-latest, sdist) in 53s (ID 161809679507)
- stash in 0s (ID 161809681642)
✓ qualify-ci / prepare in 24s (ID 161810032353)
- qualify-ci / release-core-floor-smoke (ID 161810035966)
- qualify-ci / docs-build (ID 161810036330)
✓ qualify-ci / build-core / build-core in 9m15s (ID 161810354150)
✓ qualify-ci / perf-floors in 11m19s (ID 161816065027)
✓ qualify-ci / lint in 7m58s (ID 161816065042)
✓ qualify-ci / ace-page-group-isolation in 1m26s (ID 161816065045)
✓ qualify-ci / visual-test in 25m14s (ID 161816065056)
✓ qualify-ci / tutorial-tests in 1m8s (ID 161816065122)
* qualify-ci / test (3.13) (ID 161816066041)
  * Run tests
* qualify-ci / test (3.12) (ID 161816066105)
  * Run tests (coverage leg)
* qualify-ci / test (3.14) (ID 161816066115)
  * Run tests
- qualify-ci / test-shard in 0s (ID 161816067693)
X exercise in 12s (ID 161818848062)
  X Merge the legs into one exercise observation

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
build: .github#4

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0THcyawAAAADUCpVJMwbaSKnc2oA7hiO+Q08xRURHRTE3MTYARWRnZQ==
build: .github#7

! Failed to restore: Cache service responded with 400
build: .github#24

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-prepare: .github#9

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, wheel): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, sdist): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / prepare: .github#10

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / build-core / build-core: .github#5

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0xHkyawAAAAB1LhA16FqMQ4N5vCludTqHU1RCRURHRTAzMDcARWRnZQ==
qualify-ci / build-core / build-core: .github#7

! Failed to restore: Cache service responded with 400
qualify-ci / build-core / build-core: .github#25

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / visual-test: .github#2

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0tX8yawAAAADkHNWlo52dTaRxUnfBWopgUEhYMzFFREdFMDYxOQBFZGdl
qualify-ci / visual-test: .github#9

! Failed to restore: Cache service responded with 400
qualify-ci / visual-test: .github#49

Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0-2 Release · 52318855821
Triggered via workflow_dispatch about 55 minutes ago

JOBS
✓ identity in 1m39s (ID 161808113955)
✓ build in 42s (ID 161809190486)
X exercise-legs (macos-latest, wheel) in 15m2s (ID 161809679198)
✓ qualify-prepare in 27s (ID 161809679240)
X exercise-legs (macos-latest, sdist) in 15m2s (ID 161809679330)
✓ exercise-legs (ubuntu-latest, wheel) in 1m10s (ID 161809679493)
✓ exercise-legs (ubuntu-latest, sdist) in 53s (ID 161809679507)
- stash in 0s (ID 161809681642)
✓ qualify-ci / prepare in 24s (ID 161810032353)
- qualify-ci / release-core-floor-smoke (ID 161810035966)
- qualify-ci / docs-build (ID 161810036330)
✓ qualify-ci / build-core / build-core in 9m15s (ID 161810354150)
✓ qualify-ci / perf-floors in 11m19s (ID 161816065027)
✓ qualify-ci / lint in 7m58s (ID 161816065042)
✓ qualify-ci / ace-page-group-isolation in 1m26s (ID 161816065045)
✓ qualify-ci / visual-test in 25m14s (ID 161816065056)
✓ qualify-ci / tutorial-tests in 1m8s (ID 161816065122)
* qualify-ci / test (3.13) (ID 161816066041)
  * Run tests
* qualify-ci / test (3.12) (ID 161816066105)
  * Run tests (coverage leg)
* qualify-ci / test (3.14) (ID 161816066115)
  * Run tests
- qualify-ci / test-shard in 0s (ID 161816067693)
X exercise in 12s (ID 161818848062)
  X Merge the legs into one exercise observation

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
build: .github#4

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0THcyawAAAADUCpVJMwbaSKnc2oA7hiO+Q08xRURHRTE3MTYARWRnZQ==
build: .github#7

! Failed to restore: Cache service responded with 400
build: .github#24

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-prepare: .github#9

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, wheel): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, sdist): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / prepare: .github#10

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / build-core / build-core: .github#5

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0xHkyawAAAAB1LhA16FqMQ4N5vCludTqHU1RCRURHRTAzMDcARWRnZQ==
qualify-ci / build-core / build-core: .github#7

! Failed to restore: Cache service responded with 400
qualify-ci / build-core / build-core: .github#25

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / visual-test: .github#2

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0tX8yawAAAADkHNWlo52dTaRxUnfBWopgUEhYMzFFREdFMDYxOQBFZGdl
qualify-ci / visual-test: .github#9

! Failed to restore: Cache service responded with 400
qualify-ci / visual-test: .github#49

Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0-2 Release · 52318855821
Triggered via workflow_dispatch about 56 minutes ago

JOBS
✓ identity in 1m39s (ID 161808113955)
✓ build in 42s (ID 161809190486)
X exercise-legs (macos-latest, wheel) in 15m2s (ID 161809679198)
✓ qualify-prepare in 27s (ID 161809679240)
X exercise-legs (macos-latest, sdist) in 15m2s (ID 161809679330)
✓ exercise-legs (ubuntu-latest, wheel) in 1m10s (ID 161809679493)
✓ exercise-legs (ubuntu-latest, sdist) in 53s (ID 161809679507)
- stash in 0s (ID 161809681642)
✓ qualify-ci / prepare in 24s (ID 161810032353)
- qualify-ci / release-core-floor-smoke (ID 161810035966)
- qualify-ci / docs-build (ID 161810036330)
✓ qualify-ci / build-core / build-core in 9m15s (ID 161810354150)
✓ qualify-ci / perf-floors in 11m19s (ID 161816065027)
✓ qualify-ci / lint in 7m58s (ID 161816065042)
✓ qualify-ci / ace-page-group-isolation in 1m26s (ID 161816065045)
✓ qualify-ci / visual-test in 25m14s (ID 161816065056)
✓ qualify-ci / tutorial-tests in 1m8s (ID 161816065122)
* qualify-ci / test (3.13) (ID 161816066041)
  * Run tests
* qualify-ci / test (3.12) (ID 161816066105)
  * Run tests (coverage leg)
* qualify-ci / test (3.14) (ID 161816066115)
  * Run tests
- qualify-ci / test-shard in 0s (ID 161816067693)
X exercise in 12s (ID 161818848062)
  X Merge the legs into one exercise observation

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
build: .github#4

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0THcyawAAAADUCpVJMwbaSKnc2oA7hiO+Q08xRURHRTE3MTYARWRnZQ==
build: .github#7

! Failed to restore: Cache service responded with 400
build: .github#24

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-prepare: .github#9

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, wheel): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, sdist): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / prepare: .github#10

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / build-core / build-core: .github#5

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0xHkyawAAAAB1LhA16FqMQ4N5vCludTqHU1RCRURHRTAzMDcARWRnZQ==
qualify-ci / build-core / build-core: .github#7

! Failed to restore: Cache service responded with 400
qualify-ci / build-core / build-core: .github#25

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / visual-test: .github#2

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0tX8yawAAAADkHNWlo52dTaRxUnfBWopgUEhYMzFFREdFMDYxOQBFZGdl
qualify-ci / visual-test: .github#9

! Failed to restore: Cache service responded with 400
qualify-ci / visual-test: .github#49

Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0-2 Release · 52318855821
Triggered via workflow_dispatch about 57 minutes ago

JOBS
✓ identity in 1m39s (ID 161808113955)
✓ build in 42s (ID 161809190486)
X exercise-legs (macos-latest, wheel) in 15m2s (ID 161809679198)
✓ qualify-prepare in 27s (ID 161809679240)
X exercise-legs (macos-latest, sdist) in 15m2s (ID 161809679330)
✓ exercise-legs (ubuntu-latest, wheel) in 1m10s (ID 161809679493)
✓ exercise-legs (ubuntu-latest, sdist) in 53s (ID 161809679507)
- stash in 0s (ID 161809681642)
✓ qualify-ci / prepare in 24s (ID 161810032353)
- qualify-ci / release-core-floor-smoke (ID 161810035966)
- qualify-ci / docs-build (ID 161810036330)
✓ qualify-ci / build-core / build-core in 9m15s (ID 161810354150)
✓ qualify-ci / perf-floors in 11m19s (ID 161816065027)
✓ qualify-ci / lint in 7m58s (ID 161816065042)
✓ qualify-ci / ace-page-group-isolation in 1m26s (ID 161816065045)
✓ qualify-ci / visual-test in 25m14s (ID 161816065056)
✓ qualify-ci / tutorial-tests in 1m8s (ID 161816065122)
* qualify-ci / test (3.13) (ID 161816066041)
  * Run tests
* qualify-ci / test (3.12) (ID 161816066105)
  * Run tests (coverage leg)
* qualify-ci / test (3.14) (ID 161816066115)
  * Run tests
- qualify-ci / test-shard in 0s (ID 161816067693)
X exercise in 12s (ID 161818848062)
  X Merge the legs into one exercise observation

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
build: .github#4

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0THcyawAAAADUCpVJMwbaSKnc2oA7hiO+Q08xRURHRTE3MTYARWRnZQ==
build: .github#7

! Failed to restore: Cache service responded with 400
build: .github#24

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-prepare: .github#9

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, wheel): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, sdist): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / prepare: .github#10

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / build-core / build-core: .github#5

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0xHkyawAAAAB1LhA16FqMQ4N5vCludTqHU1RCRURHRTAzMDcARWRnZQ==
qualify-ci / build-core / build-core: .github#7

! Failed to restore: Cache service responded with 400
qualify-ci / build-core / build-core: .github#25

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / visual-test: .github#2

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0tX8yawAAAADkHNWlo52dTaRxUnfBWopgUEhYMzFFREdFMDYxOQBFZGdl
qualify-ci / visual-test: .github#9

! Failed to restore: Cache service responded with 400
qualify-ci / visual-test: .github#49

Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0-2 Release · 52318855821
Triggered via workflow_dispatch about 58 minutes ago

JOBS
✓ identity in 1m39s (ID 161808113955)
✓ build in 42s (ID 161809190486)
X exercise-legs (macos-latest, wheel) in 15m2s (ID 161809679198)
✓ qualify-prepare in 27s (ID 161809679240)
X exercise-legs (macos-latest, sdist) in 15m2s (ID 161809679330)
✓ exercise-legs (ubuntu-latest, wheel) in 1m10s (ID 161809679493)
✓ exercise-legs (ubuntu-latest, sdist) in 53s (ID 161809679507)
- stash in 0s (ID 161809681642)
✓ qualify-ci / prepare in 24s (ID 161810032353)
- qualify-ci / release-core-floor-smoke (ID 161810035966)
- qualify-ci / docs-build (ID 161810036330)
✓ qualify-ci / build-core / build-core in 9m15s (ID 161810354150)
✓ qualify-ci / perf-floors in 11m19s (ID 161816065027)
✓ qualify-ci / lint in 7m58s (ID 161816065042)
✓ qualify-ci / ace-page-group-isolation in 1m26s (ID 161816065045)
✓ qualify-ci / visual-test in 25m14s (ID 161816065056)
✓ qualify-ci / tutorial-tests in 1m8s (ID 161816065122)
* qualify-ci / test (3.13) (ID 161816066041)
  * Run tests
* qualify-ci / test (3.12) (ID 161816066105)
  * Run tests (coverage leg)
* qualify-ci / test (3.14) (ID 161816066115)
  * Run tests
- qualify-ci / test-shard in 0s (ID 161816067693)
X exercise in 12s (ID 161818848062)
  X Merge the legs into one exercise observation

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
build: .github#4

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0THcyawAAAADUCpVJMwbaSKnc2oA7hiO+Q08xRURHRTE3MTYARWRnZQ==
build: .github#7

! Failed to restore: Cache service responded with 400
build: .github#24

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-prepare: .github#9

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, wheel): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, sdist): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / prepare: .github#10

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / build-core / build-core: .github#5

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0xHkyawAAAAB1LhA16FqMQ4N5vCludTqHU1RCRURHRTAzMDcARWRnZQ==
qualify-ci / build-core / build-core: .github#7

! Failed to restore: Cache service responded with 400
qualify-ci / build-core / build-core: .github#25

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / visual-test: .github#2

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0tX8yawAAAADkHNWlo52dTaRxUnfBWopgUEhYMzFFREdFMDYxOQBFZGdl
qualify-ci / visual-test: .github#9

! Failed to restore: Cache service responded with 400
qualify-ci / visual-test: .github#49

Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0-2 Release · 52318855821
Triggered via workflow_dispatch about 59 minutes ago

JOBS
✓ identity in 1m39s (ID 161808113955)
✓ build in 42s (ID 161809190486)
X exercise-legs (macos-latest, wheel) in 15m2s (ID 161809679198)
✓ qualify-prepare in 27s (ID 161809679240)
X exercise-legs (macos-latest, sdist) in 15m2s (ID 161809679330)
✓ exercise-legs (ubuntu-latest, wheel) in 1m10s (ID 161809679493)
✓ exercise-legs (ubuntu-latest, sdist) in 53s (ID 161809679507)
- stash in 0s (ID 161809681642)
✓ qualify-ci / prepare in 24s (ID 161810032353)
- qualify-ci / release-core-floor-smoke (ID 161810035966)
- qualify-ci / docs-build (ID 161810036330)
✓ qualify-ci / build-core / build-core in 9m15s (ID 161810354150)
✓ qualify-ci / perf-floors in 11m19s (ID 161816065027)
✓ qualify-ci / lint in 7m58s (ID 161816065042)
✓ qualify-ci / ace-page-group-isolation in 1m26s (ID 161816065045)
✓ qualify-ci / visual-test in 25m14s (ID 161816065056)
✓ qualify-ci / tutorial-tests in 1m8s (ID 161816065122)
* qualify-ci / test (3.13) (ID 161816066041)
  * Run tests
* qualify-ci / test (3.12) (ID 161816066105)
  * Run tests (coverage leg)
* qualify-ci / test (3.14) (ID 161816066115)
  * Run tests
- qualify-ci / test-shard in 0s (ID 161816067693)
X exercise in 12s (ID 161818848062)
  X Merge the legs into one exercise observation

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
build: .github#4

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0THcyawAAAADUCpVJMwbaSKnc2oA7hiO+Q08xRURHRTE3MTYARWRnZQ==
build: .github#7

! Failed to restore: Cache service responded with 400
build: .github#24

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-prepare: .github#9

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, wheel): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, sdist): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / prepare: .github#10

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / build-core / build-core: .github#5

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0xHkyawAAAAB1LhA16FqMQ4N5vCludTqHU1RCRURHRTAzMDcARWRnZQ==
qualify-ci / build-core / build-core: .github#7

! Failed to restore: Cache service responded with 400
qualify-ci / build-core / build-core: .github#25

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / visual-test: .github#2

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0tX8yawAAAADkHNWlo52dTaRxUnfBWopgUEhYMzFFREdFMDYxOQBFZGdl
qualify-ci / visual-test: .github#9

! Failed to restore: Cache service responded with 400
qualify-ci / visual-test: .github#49

Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0-2 Release · 52318855821
Triggered via workflow_dispatch about 1 hour ago

JOBS
✓ identity in 1m39s (ID 161808113955)
✓ build in 42s (ID 161809190486)
X exercise-legs (macos-latest, wheel) in 15m2s (ID 161809679198)
✓ qualify-prepare in 27s (ID 161809679240)
X exercise-legs (macos-latest, sdist) in 15m2s (ID 161809679330)
✓ exercise-legs (ubuntu-latest, wheel) in 1m10s (ID 161809679493)
✓ exercise-legs (ubuntu-latest, sdist) in 53s (ID 161809679507)
- stash in 0s (ID 161809681642)
✓ qualify-ci / prepare in 24s (ID 161810032353)
- qualify-ci / release-core-floor-smoke (ID 161810035966)
- qualify-ci / docs-build (ID 161810036330)
✓ qualify-ci / build-core / build-core in 9m15s (ID 161810354150)
✓ qualify-ci / perf-floors in 11m19s (ID 161816065027)
✓ qualify-ci / lint in 7m58s (ID 161816065042)
✓ qualify-ci / ace-page-group-isolation in 1m26s (ID 161816065045)
✓ qualify-ci / visual-test in 25m14s (ID 161816065056)
✓ qualify-ci / tutorial-tests in 1m8s (ID 161816065122)
* qualify-ci / test (3.13) (ID 161816066041)
  * Run tests
* qualify-ci / test (3.12) (ID 161816066105)
  * Run tests (coverage leg)
* qualify-ci / test (3.14) (ID 161816066115)
  * Run tests
- qualify-ci / test-shard in 0s (ID 161816067693)
X exercise in 12s (ID 161818848062)
  X Merge the legs into one exercise observation

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
build: .github#4

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0THcyawAAAADUCpVJMwbaSKnc2oA7hiO+Q08xRURHRTE3MTYARWRnZQ==
build: .github#7

! Failed to restore: Cache service responded with 400
build: .github#24

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-prepare: .github#9

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, wheel): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, sdist): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / prepare: .github#10

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / build-core / build-core: .github#5

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0xHkyawAAAAB1LhA16FqMQ4N5vCludTqHU1RCRURHRTAzMDcARWRnZQ==
qualify-ci / build-core / build-core: .github#7

! Failed to restore: Cache service responded with 400
qualify-ci / build-core / build-core: .github#25

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / visual-test: .github#2

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0tX8yawAAAADkHNWlo52dTaRxUnfBWopgUEhYMzFFREdFMDYxOQBFZGdl
qualify-ci / visual-test: .github#9

! Failed to restore: Cache service responded with 400
qualify-ci / visual-test: .github#49

Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0-2 Release · 52318855821
Triggered via workflow_dispatch about 1 hour ago

JOBS
✓ identity in 1m39s (ID 161808113955)
✓ build in 42s (ID 161809190486)
X exercise-legs (macos-latest, wheel) in 15m2s (ID 161809679198)
✓ qualify-prepare in 27s (ID 161809679240)
X exercise-legs (macos-latest, sdist) in 15m2s (ID 161809679330)
✓ exercise-legs (ubuntu-latest, wheel) in 1m10s (ID 161809679493)
✓ exercise-legs (ubuntu-latest, sdist) in 53s (ID 161809679507)
- stash in 0s (ID 161809681642)
✓ qualify-ci / prepare in 24s (ID 161810032353)
- qualify-ci / release-core-floor-smoke (ID 161810035966)
- qualify-ci / docs-build (ID 161810036330)
✓ qualify-ci / build-core / build-core in 9m15s (ID 161810354150)
✓ qualify-ci / perf-floors in 11m19s (ID 161816065027)
✓ qualify-ci / lint in 7m58s (ID 161816065042)
✓ qualify-ci / ace-page-group-isolation in 1m26s (ID 161816065045)
✓ qualify-ci / visual-test in 25m14s (ID 161816065056)
✓ qualify-ci / tutorial-tests in 1m8s (ID 161816065122)
* qualify-ci / test (3.13) (ID 161816066041)
  * Run tests
* qualify-ci / test (3.12) (ID 161816066105)
  * Run tests (coverage leg)
* qualify-ci / test (3.14) (ID 161816066115)
  * Run tests
- qualify-ci / test-shard in 0s (ID 161816067693)
X exercise in 12s (ID 161818848062)
  X Merge the legs into one exercise observation

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
build: .github#4

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0THcyawAAAADUCpVJMwbaSKnc2oA7hiO+Q08xRURHRTE3MTYARWRnZQ==
build: .github#7

! Failed to restore: Cache service responded with 400
build: .github#24

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-prepare: .github#9

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, wheel): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, sdist): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / prepare: .github#10

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / build-core / build-core: .github#5

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0xHkyawAAAAB1LhA16FqMQ4N5vCludTqHU1RCRURHRTAzMDcARWRnZQ==
qualify-ci / build-core / build-core: .github#7

! Failed to restore: Cache service responded with 400
qualify-ci / build-core / build-core: .github#25

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / visual-test: .github#2

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0tX8yawAAAADkHNWlo52dTaRxUnfBWopgUEhYMzFFREdFMDYxOQBFZGdl
qualify-ci / visual-test: .github#9

! Failed to restore: Cache service responded with 400
qualify-ci / visual-test: .github#49

Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0-2 Release · 52318855821
Triggered via workflow_dispatch about 1 hour ago

JOBS
✓ identity in 1m39s (ID 161808113955)
✓ build in 42s (ID 161809190486)
X exercise-legs (macos-latest, wheel) in 15m2s (ID 161809679198)
✓ qualify-prepare in 27s (ID 161809679240)
X exercise-legs (macos-latest, sdist) in 15m2s (ID 161809679330)
✓ exercise-legs (ubuntu-latest, wheel) in 1m10s (ID 161809679493)
✓ exercise-legs (ubuntu-latest, sdist) in 53s (ID 161809679507)
- stash in 0s (ID 161809681642)
✓ qualify-ci / prepare in 24s (ID 161810032353)
- qualify-ci / release-core-floor-smoke (ID 161810035966)
- qualify-ci / docs-build (ID 161810036330)
✓ qualify-ci / build-core / build-core in 9m15s (ID 161810354150)
✓ qualify-ci / perf-floors in 11m19s (ID 161816065027)
✓ qualify-ci / lint in 7m58s (ID 161816065042)
✓ qualify-ci / ace-page-group-isolation in 1m26s (ID 161816065045)
✓ qualify-ci / visual-test in 25m14s (ID 161816065056)
✓ qualify-ci / tutorial-tests in 1m8s (ID 161816065122)
* qualify-ci / test (3.13) (ID 161816066041)
  * Run tests
* qualify-ci / test (3.12) (ID 161816066105)
  * Run tests (coverage leg)
* qualify-ci / test (3.14) (ID 161816066115)
  * Run tests
- qualify-ci / test-shard in 0s (ID 161816067693)
X exercise in 12s (ID 161818848062)
  X Merge the legs into one exercise observation

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
build: .github#4

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0THcyawAAAADUCpVJMwbaSKnc2oA7hiO+Q08xRURHRTE3MTYARWRnZQ==
build: .github#7

! Failed to restore: Cache service responded with 400
build: .github#24

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-prepare: .github#9

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, wheel): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, sdist): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / prepare: .github#10

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / build-core / build-core: .github#5

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0xHkyawAAAAB1LhA16FqMQ4N5vCludTqHU1RCRURHRTAzMDcARWRnZQ==
qualify-ci / build-core / build-core: .github#7

! Failed to restore: Cache service responded with 400
qualify-ci / build-core / build-core: .github#25

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / visual-test: .github#2

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0tX8yawAAAADkHNWlo52dTaRxUnfBWopgUEhYMzFFREdFMDYxOQBFZGdl
qualify-ci / visual-test: .github#9

! Failed to restore: Cache service responded with 400
qualify-ci / visual-test: .github#49

Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0-2 Release · 52318855821
Triggered via workflow_dispatch about 1 hour ago

JOBS
✓ identity in 1m39s (ID 161808113955)
✓ build in 42s (ID 161809190486)
X exercise-legs (macos-latest, wheel) in 15m2s (ID 161809679198)
✓ qualify-prepare in 27s (ID 161809679240)
X exercise-legs (macos-latest, sdist) in 15m2s (ID 161809679330)
✓ exercise-legs (ubuntu-latest, wheel) in 1m10s (ID 161809679493)
✓ exercise-legs (ubuntu-latest, sdist) in 53s (ID 161809679507)
- stash in 0s (ID 161809681642)
✓ qualify-ci / prepare in 24s (ID 161810032353)
- qualify-ci / release-core-floor-smoke (ID 161810035966)
- qualify-ci / docs-build (ID 161810036330)
✓ qualify-ci / build-core / build-core in 9m15s (ID 161810354150)
✓ qualify-ci / perf-floors in 11m19s (ID 161816065027)
✓ qualify-ci / lint in 7m58s (ID 161816065042)
✓ qualify-ci / ace-page-group-isolation in 1m26s (ID 161816065045)
✓ qualify-ci / visual-test in 25m14s (ID 161816065056)
✓ qualify-ci / tutorial-tests in 1m8s (ID 161816065122)
* qualify-ci / test (3.13) (ID 161816066041)
  * Run tests
* qualify-ci / test (3.12) (ID 161816066105)
  * Run tests (coverage leg)
* qualify-ci / test (3.14) (ID 161816066115)
  * Run tests
- qualify-ci / test-shard in 0s (ID 161816067693)
X exercise in 12s (ID 161818848062)
  X Merge the legs into one exercise observation

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
build: .github#4

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0THcyawAAAADUCpVJMwbaSKnc2oA7hiO+Q08xRURHRTE3MTYARWRnZQ==
build: .github#7

! Failed to restore: Cache service responded with 400
build: .github#24

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-prepare: .github#9

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, wheel): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, sdist): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / prepare: .github#10

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / build-core / build-core: .github#5

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0xHkyawAAAAB1LhA16FqMQ4N5vCludTqHU1RCRURHRTAzMDcARWRnZQ==
qualify-ci / build-core / build-core: .github#7

! Failed to restore: Cache service responded with 400
qualify-ci / build-core / build-core: .github#25

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / visual-test: .github#2

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0tX8yawAAAADkHNWlo52dTaRxUnfBWopgUEhYMzFFREdFMDYxOQBFZGdl
qualify-ci / visual-test: .github#9

! Failed to restore: Cache service responded with 400
qualify-ci / visual-test: .github#49

Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0-2 Release · 52318855821
Triggered via workflow_dispatch about 1 hour ago

JOBS
✓ identity in 1m39s (ID 161808113955)
✓ build in 42s (ID 161809190486)
X exercise-legs (macos-latest, wheel) in 15m2s (ID 161809679198)
✓ qualify-prepare in 27s (ID 161809679240)
X exercise-legs (macos-latest, sdist) in 15m2s (ID 161809679330)
✓ exercise-legs (ubuntu-latest, wheel) in 1m10s (ID 161809679493)
✓ exercise-legs (ubuntu-latest, sdist) in 53s (ID 161809679507)
- stash in 0s (ID 161809681642)
✓ qualify-ci / prepare in 24s (ID 161810032353)
- qualify-ci / release-core-floor-smoke (ID 161810035966)
- qualify-ci / docs-build (ID 161810036330)
✓ qualify-ci / build-core / build-core in 9m15s (ID 161810354150)
✓ qualify-ci / perf-floors in 11m19s (ID 161816065027)
✓ qualify-ci / lint in 7m58s (ID 161816065042)
✓ qualify-ci / ace-page-group-isolation in 1m26s (ID 161816065045)
✓ qualify-ci / visual-test in 25m14s (ID 161816065056)
✓ qualify-ci / tutorial-tests in 1m8s (ID 161816065122)
* qualify-ci / test (3.13) (ID 161816066041)
  * Run tests
* qualify-ci / test (3.12) (ID 161816066105)
  * Run tests (coverage leg)
* qualify-ci / test (3.14) (ID 161816066115)
  * Run tests
- qualify-ci / test-shard in 0s (ID 161816067693)
X exercise in 12s (ID 161818848062)
  X Merge the legs into one exercise observation

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
build: .github#4

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0THcyawAAAADUCpVJMwbaSKnc2oA7hiO+Q08xRURHRTE3MTYARWRnZQ==
build: .github#7

! Failed to restore: Cache service responded with 400
build: .github#24

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-prepare: .github#9

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, wheel): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, sdist): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / prepare: .github#10

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / build-core / build-core: .github#5

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0xHkyawAAAAB1LhA16FqMQ4N5vCludTqHU1RCRURHRTAzMDcARWRnZQ==
qualify-ci / build-core / build-core: .github#7

! Failed to restore: Cache service responded with 400
qualify-ci / build-core / build-core: .github#25

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / visual-test: .github#2

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0tX8yawAAAADkHNWlo52dTaRxUnfBWopgUEhYMzFFREdFMDYxOQBFZGdl
qualify-ci / visual-test: .github#9

! Failed to restore: Cache service responded with 400
qualify-ci / visual-test: .github#49

Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0-2 Release · 52318855821
Triggered via workflow_dispatch about 1 hour ago

JOBS
✓ identity in 1m39s (ID 161808113955)
✓ build in 42s (ID 161809190486)
X exercise-legs (macos-latest, wheel) in 15m2s (ID 161809679198)
✓ qualify-prepare in 27s (ID 161809679240)
X exercise-legs (macos-latest, sdist) in 15m2s (ID 161809679330)
✓ exercise-legs (ubuntu-latest, wheel) in 1m10s (ID 161809679493)
✓ exercise-legs (ubuntu-latest, sdist) in 53s (ID 161809679507)
- stash in 0s (ID 161809681642)
✓ qualify-ci / prepare in 24s (ID 161810032353)
- qualify-ci / release-core-floor-smoke (ID 161810035966)
- qualify-ci / docs-build (ID 161810036330)
✓ qualify-ci / build-core / build-core in 9m15s (ID 161810354150)
✓ qualify-ci / perf-floors in 11m19s (ID 161816065027)
✓ qualify-ci / lint in 7m58s (ID 161816065042)
✓ qualify-ci / ace-page-group-isolation in 1m26s (ID 161816065045)
✓ qualify-ci / visual-test in 25m14s (ID 161816065056)
✓ qualify-ci / tutorial-tests in 1m8s (ID 161816065122)
* qualify-ci / test (3.13) (ID 161816066041)
  * Run tests
* qualify-ci / test (3.12) (ID 161816066105)
  * Run tests (coverage leg)
* qualify-ci / test (3.14) (ID 161816066115)
  * Run tests
- qualify-ci / test-shard in 0s (ID 161816067693)
X exercise in 12s (ID 161818848062)
  X Merge the legs into one exercise observation

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
build: .github#4

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0THcyawAAAADUCpVJMwbaSKnc2oA7hiO+Q08xRURHRTE3MTYARWRnZQ==
build: .github#7

! Failed to restore: Cache service responded with 400
build: .github#24

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-prepare: .github#9

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, wheel): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, sdist): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / prepare: .github#10

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / build-core / build-core: .github#5

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0xHkyawAAAAB1LhA16FqMQ4N5vCludTqHU1RCRURHRTAzMDcARWRnZQ==
qualify-ci / build-core / build-core: .github#7

! Failed to restore: Cache service responded with 400
qualify-ci / build-core / build-core: .github#25

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / visual-test: .github#2

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0tX8yawAAAADkHNWlo52dTaRxUnfBWopgUEhYMzFFREdFMDYxOQBFZGdl
qualify-ci / visual-test: .github#9

! Failed to restore: Cache service responded with 400
qualify-ci / visual-test: .github#49

Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0-2 Release · 52318855821
Triggered via workflow_dispatch about 1 hour ago

JOBS
✓ identity in 1m39s (ID 161808113955)
✓ build in 42s (ID 161809190486)
X exercise-legs (macos-latest, wheel) in 15m2s (ID 161809679198)
✓ qualify-prepare in 27s (ID 161809679240)
X exercise-legs (macos-latest, sdist) in 15m2s (ID 161809679330)
✓ exercise-legs (ubuntu-latest, wheel) in 1m10s (ID 161809679493)
✓ exercise-legs (ubuntu-latest, sdist) in 53s (ID 161809679507)
- stash in 0s (ID 161809681642)
✓ qualify-ci / prepare in 24s (ID 161810032353)
- qualify-ci / release-core-floor-smoke (ID 161810035966)
- qualify-ci / docs-build (ID 161810036330)
✓ qualify-ci / build-core / build-core in 9m15s (ID 161810354150)
✓ qualify-ci / perf-floors in 11m19s (ID 161816065027)
✓ qualify-ci / lint in 7m58s (ID 161816065042)
✓ qualify-ci / ace-page-group-isolation in 1m26s (ID 161816065045)
✓ qualify-ci / visual-test in 25m14s (ID 161816065056)
✓ qualify-ci / tutorial-tests in 1m8s (ID 161816065122)
* qualify-ci / test (3.13) (ID 161816066041)
  * Run tests
* qualify-ci / test (3.12) (ID 161816066105)
  * Run tests (coverage leg)
* qualify-ci / test (3.14) (ID 161816066115)
  * Run tests
- qualify-ci / test-shard in 0s (ID 161816067693)
X exercise in 12s (ID 161818848062)
  X Merge the legs into one exercise observation

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
build: .github#4

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0THcyawAAAADUCpVJMwbaSKnc2oA7hiO+Q08xRURHRTE3MTYARWRnZQ==
build: .github#7

! Failed to restore: Cache service responded with 400
build: .github#24

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-prepare: .github#9

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, wheel): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, sdist): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / prepare: .github#10

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / build-core / build-core: .github#5

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0xHkyawAAAAB1LhA16FqMQ4N5vCludTqHU1RCRURHRTAzMDcARWRnZQ==
qualify-ci / build-core / build-core: .github#7

! Failed to restore: Cache service responded with 400
qualify-ci / build-core / build-core: .github#25

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / visual-test: .github#2

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0tX8yawAAAADkHNWlo52dTaRxUnfBWopgUEhYMzFFREdFMDYxOQBFZGdl
qualify-ci / visual-test: .github#9

! Failed to restore: Cache service responded with 400
qualify-ci / visual-test: .github#49

Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0-2 Release · 52318855821
Triggered via workflow_dispatch about 1 hour ago

JOBS
✓ identity in 1m39s (ID 161808113955)
✓ build in 42s (ID 161809190486)
X exercise-legs (macos-latest, wheel) in 15m2s (ID 161809679198)
✓ qualify-prepare in 27s (ID 161809679240)
X exercise-legs (macos-latest, sdist) in 15m2s (ID 161809679330)
✓ exercise-legs (ubuntu-latest, wheel) in 1m10s (ID 161809679493)
✓ exercise-legs (ubuntu-latest, sdist) in 53s (ID 161809679507)
- stash in 0s (ID 161809681642)
✓ qualify-ci / prepare in 24s (ID 161810032353)
- qualify-ci / release-core-floor-smoke (ID 161810035966)
- qualify-ci / docs-build (ID 161810036330)
✓ qualify-ci / build-core / build-core in 9m15s (ID 161810354150)
✓ qualify-ci / perf-floors in 11m19s (ID 161816065027)
✓ qualify-ci / lint in 7m58s (ID 161816065042)
✓ qualify-ci / ace-page-group-isolation in 1m26s (ID 161816065045)
✓ qualify-ci / visual-test in 25m14s (ID 161816065056)
✓ qualify-ci / tutorial-tests in 1m8s (ID 161816065122)
* qualify-ci / test (3.13) (ID 161816066041)
  * Run tests
* qualify-ci / test (3.12) (ID 161816066105)
  * Run tests (coverage leg)
* qualify-ci / test (3.14) (ID 161816066115)
  * Run tests
- qualify-ci / test-shard in 0s (ID 161816067693)
X exercise in 12s (ID 161818848062)
  X Merge the legs into one exercise observation

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
build: .github#4

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0THcyawAAAADUCpVJMwbaSKnc2oA7hiO+Q08xRURHRTE3MTYARWRnZQ==
build: .github#7

! Failed to restore: Cache service responded with 400
build: .github#24

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-prepare: .github#9

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, wheel): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, sdist): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / prepare: .github#10

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / build-core / build-core: .github#5

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0xHkyawAAAAB1LhA16FqMQ4N5vCludTqHU1RCRURHRTAzMDcARWRnZQ==
qualify-ci / build-core / build-core: .github#7

! Failed to restore: Cache service responded with 400
qualify-ci / build-core / build-core: .github#25

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / visual-test: .github#2

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0tX8yawAAAADkHNWlo52dTaRxUnfBWopgUEhYMzFFREdFMDYxOQBFZGdl
qualify-ci / visual-test: .github#9

! Failed to restore: Cache service responded with 400
qualify-ci / visual-test: .github#49

Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0-2 Release · 52318855821
Triggered via workflow_dispatch about 1 hour ago

JOBS
✓ identity in 1m39s (ID 161808113955)
✓ build in 42s (ID 161809190486)
X exercise-legs (macos-latest, wheel) in 15m2s (ID 161809679198)
✓ qualify-prepare in 27s (ID 161809679240)
X exercise-legs (macos-latest, sdist) in 15m2s (ID 161809679330)
✓ exercise-legs (ubuntu-latest, wheel) in 1m10s (ID 161809679493)
✓ exercise-legs (ubuntu-latest, sdist) in 53s (ID 161809679507)
- stash in 0s (ID 161809681642)
✓ qualify-ci / prepare in 24s (ID 161810032353)
- qualify-ci / release-core-floor-smoke (ID 161810035966)
- qualify-ci / docs-build (ID 161810036330)
✓ qualify-ci / build-core / build-core in 9m15s (ID 161810354150)
✓ qualify-ci / perf-floors in 11m19s (ID 161816065027)
✓ qualify-ci / lint in 7m58s (ID 161816065042)
✓ qualify-ci / ace-page-group-isolation in 1m26s (ID 161816065045)
✓ qualify-ci / visual-test in 25m14s (ID 161816065056)
✓ qualify-ci / tutorial-tests in 1m8s (ID 161816065122)
* qualify-ci / test (3.13) (ID 161816066041)
  * Run tests
* qualify-ci / test (3.12) (ID 161816066105)
  * Run tests (coverage leg)
* qualify-ci / test (3.14) (ID 161816066115)
  * Run tests
- qualify-ci / test-shard in 0s (ID 161816067693)
X exercise in 12s (ID 161818848062)
  X Merge the legs into one exercise observation

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
build: .github#4

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0THcyawAAAADUCpVJMwbaSKnc2oA7hiO+Q08xRURHRTE3MTYARWRnZQ==
build: .github#7

! Failed to restore: Cache service responded with 400
build: .github#24

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-prepare: .github#9

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, wheel): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, sdist): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / prepare: .github#10

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / build-core / build-core: .github#5

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0xHkyawAAAAB1LhA16FqMQ4N5vCludTqHU1RCRURHRTAzMDcARWRnZQ==
qualify-ci / build-core / build-core: .github#7

! Failed to restore: Cache service responded with 400
qualify-ci / build-core / build-core: .github#25

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / visual-test: .github#2

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0tX8yawAAAADkHNWlo52dTaRxUnfBWopgUEhYMzFFREdFMDYxOQBFZGdl
qualify-ci / visual-test: .github#9

! Failed to restore: Cache service responded with 400
qualify-ci / visual-test: .github#49

Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0-2 Release · 52318855821
Triggered via workflow_dispatch about 1 hour ago

JOBS
✓ identity in 1m39s (ID 161808113955)
✓ build in 42s (ID 161809190486)
X exercise-legs (macos-latest, wheel) in 15m2s (ID 161809679198)
✓ qualify-prepare in 27s (ID 161809679240)
X exercise-legs (macos-latest, sdist) in 15m2s (ID 161809679330)
✓ exercise-legs (ubuntu-latest, wheel) in 1m10s (ID 161809679493)
✓ exercise-legs (ubuntu-latest, sdist) in 53s (ID 161809679507)
- stash in 0s (ID 161809681642)
✓ qualify-ci / prepare in 24s (ID 161810032353)
- qualify-ci / release-core-floor-smoke (ID 161810035966)
- qualify-ci / docs-build (ID 161810036330)
✓ qualify-ci / build-core / build-core in 9m15s (ID 161810354150)
✓ qualify-ci / perf-floors in 11m19s (ID 161816065027)
✓ qualify-ci / lint in 7m58s (ID 161816065042)
✓ qualify-ci / ace-page-group-isolation in 1m26s (ID 161816065045)
✓ qualify-ci / visual-test in 25m14s (ID 161816065056)
✓ qualify-ci / tutorial-tests in 1m8s (ID 161816065122)
* qualify-ci / test (3.13) (ID 161816066041)
  * Run tests
* qualify-ci / test (3.12) (ID 161816066105)
  * Run tests (coverage leg)
* qualify-ci / test (3.14) (ID 161816066115)
  * Run tests
- qualify-ci / test-shard in 0s (ID 161816067693)
X exercise in 12s (ID 161818848062)
  X Merge the legs into one exercise observation

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
build: .github#4

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0THcyawAAAADUCpVJMwbaSKnc2oA7hiO+Q08xRURHRTE3MTYARWRnZQ==
build: .github#7

! Failed to restore: Cache service responded with 400
build: .github#24

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-prepare: .github#9

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, wheel): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, sdist): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / prepare: .github#10

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / build-core / build-core: .github#5

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0xHkyawAAAAB1LhA16FqMQ4N5vCludTqHU1RCRURHRTAzMDcARWRnZQ==
qualify-ci / build-core / build-core: .github#7

! Failed to restore: Cache service responded with 400
qualify-ci / build-core / build-core: .github#25

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / visual-test: .github#2

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0tX8yawAAAADkHNWlo52dTaRxUnfBWopgUEhYMzFFREdFMDYxOQBFZGdl
qualify-ci / visual-test: .github#9

! Failed to restore: Cache service responded with 400
qualify-ci / visual-test: .github#49

Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0-2 Release · 52318855821
Triggered via workflow_dispatch about 1 hour ago

JOBS
✓ identity in 1m39s (ID 161808113955)
✓ build in 42s (ID 161809190486)
X exercise-legs (macos-latest, wheel) in 15m2s (ID 161809679198)
✓ qualify-prepare in 27s (ID 161809679240)
X exercise-legs (macos-latest, sdist) in 15m2s (ID 161809679330)
✓ exercise-legs (ubuntu-latest, wheel) in 1m10s (ID 161809679493)
✓ exercise-legs (ubuntu-latest, sdist) in 53s (ID 161809679507)
- stash in 0s (ID 161809681642)
✓ qualify-ci / prepare in 24s (ID 161810032353)
- qualify-ci / release-core-floor-smoke (ID 161810035966)
- qualify-ci / docs-build (ID 161810036330)
✓ qualify-ci / build-core / build-core in 9m15s (ID 161810354150)
✓ qualify-ci / perf-floors in 11m19s (ID 161816065027)
✓ qualify-ci / lint in 7m58s (ID 161816065042)
✓ qualify-ci / ace-page-group-isolation in 1m26s (ID 161816065045)
✓ qualify-ci / visual-test in 25m14s (ID 161816065056)
✓ qualify-ci / tutorial-tests in 1m8s (ID 161816065122)
* qualify-ci / test (3.13) (ID 161816066041)
  * Run tests
* qualify-ci / test (3.12) (ID 161816066105)
  * Run tests (coverage leg)
* qualify-ci / test (3.14) (ID 161816066115)
  * Run tests
- qualify-ci / test-shard in 0s (ID 161816067693)
X exercise in 12s (ID 161818848062)
  X Merge the legs into one exercise observation

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
build: .github#4

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0THcyawAAAADUCpVJMwbaSKnc2oA7hiO+Q08xRURHRTE3MTYARWRnZQ==
build: .github#7

! Failed to restore: Cache service responded with 400
build: .github#24

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-prepare: .github#9

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, wheel): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, sdist): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / prepare: .github#10

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / build-core / build-core: .github#5

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0xHkyawAAAAB1LhA16FqMQ4N5vCludTqHU1RCRURHRTAzMDcARWRnZQ==
qualify-ci / build-core / build-core: .github#7

! Failed to restore: Cache service responded with 400
qualify-ci / build-core / build-core: .github#25

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / visual-test: .github#2

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0tX8yawAAAADkHNWlo52dTaRxUnfBWopgUEhYMzFFREdFMDYxOQBFZGdl
qualify-ci / visual-test: .github#9

! Failed to restore: Cache service responded with 400
qualify-ci / visual-test: .github#49

Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0-2 Release · 52318855821
Triggered via workflow_dispatch about 1 hour ago

JOBS
✓ identity in 1m39s (ID 161808113955)
✓ build in 42s (ID 161809190486)
X exercise-legs (macos-latest, wheel) in 15m2s (ID 161809679198)
✓ qualify-prepare in 27s (ID 161809679240)
X exercise-legs (macos-latest, sdist) in 15m2s (ID 161809679330)
✓ exercise-legs (ubuntu-latest, wheel) in 1m10s (ID 161809679493)
✓ exercise-legs (ubuntu-latest, sdist) in 53s (ID 161809679507)
- stash in 0s (ID 161809681642)
✓ qualify-ci / prepare in 24s (ID 161810032353)
- qualify-ci / release-core-floor-smoke (ID 161810035966)
- qualify-ci / docs-build (ID 161810036330)
✓ qualify-ci / build-core / build-core in 9m15s (ID 161810354150)
✓ qualify-ci / perf-floors in 11m19s (ID 161816065027)
✓ qualify-ci / lint in 7m58s (ID 161816065042)
✓ qualify-ci / ace-page-group-isolation in 1m26s (ID 161816065045)
✓ qualify-ci / visual-test in 25m14s (ID 161816065056)
✓ qualify-ci / tutorial-tests in 1m8s (ID 161816065122)
* qualify-ci / test (3.13) (ID 161816066041)
  * Run tests
* qualify-ci / test (3.12) (ID 161816066105)
  * Run tests (coverage leg)
* qualify-ci / test (3.14) (ID 161816066115)
  * Run tests
- qualify-ci / test-shard in 0s (ID 161816067693)
X exercise in 12s (ID 161818848062)
  X Merge the legs into one exercise observation

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
build: .github#4

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0THcyawAAAADUCpVJMwbaSKnc2oA7hiO+Q08xRURHRTE3MTYARWRnZQ==
build: .github#7

! Failed to restore: Cache service responded with 400
build: .github#24

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-prepare: .github#9

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, wheel): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, sdist): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / prepare: .github#10

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / build-core / build-core: .github#5

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0xHkyawAAAAB1LhA16FqMQ4N5vCludTqHU1RCRURHRTAzMDcARWRnZQ==
qualify-ci / build-core / build-core: .github#7

! Failed to restore: Cache service responded with 400
qualify-ci / build-core / build-core: .github#25

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / visual-test: .github#2

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0tX8yawAAAADkHNWlo52dTaRxUnfBWopgUEhYMzFFREdFMDYxOQBFZGdl
qualify-ci / visual-test: .github#9

! Failed to restore: Cache service responded with 400
qualify-ci / visual-test: .github#49

Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0-2 Release · 52318855821
Triggered via workflow_dispatch about 1 hour ago

JOBS
✓ identity in 1m39s (ID 161808113955)
✓ build in 42s (ID 161809190486)
X exercise-legs (macos-latest, wheel) in 15m2s (ID 161809679198)
✓ qualify-prepare in 27s (ID 161809679240)
X exercise-legs (macos-latest, sdist) in 15m2s (ID 161809679330)
✓ exercise-legs (ubuntu-latest, wheel) in 1m10s (ID 161809679493)
✓ exercise-legs (ubuntu-latest, sdist) in 53s (ID 161809679507)
- stash in 0s (ID 161809681642)
✓ qualify-ci / prepare in 24s (ID 161810032353)
- qualify-ci / release-core-floor-smoke (ID 161810035966)
- qualify-ci / docs-build (ID 161810036330)
✓ qualify-ci / build-core / build-core in 9m15s (ID 161810354150)
✓ qualify-ci / perf-floors in 11m19s (ID 161816065027)
✓ qualify-ci / lint in 7m58s (ID 161816065042)
✓ qualify-ci / ace-page-group-isolation in 1m26s (ID 161816065045)
✓ qualify-ci / visual-test in 25m14s (ID 161816065056)
✓ qualify-ci / tutorial-tests in 1m8s (ID 161816065122)
* qualify-ci / test (3.13) (ID 161816066041)
  * Run tests
* qualify-ci / test (3.12) (ID 161816066105)
  * Run tests (coverage leg)
* qualify-ci / test (3.14) (ID 161816066115)
  * Run tests
- qualify-ci / test-shard in 0s (ID 161816067693)
X exercise in 12s (ID 161818848062)
  X Merge the legs into one exercise observation

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
build: .github#4

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0THcyawAAAADUCpVJMwbaSKnc2oA7hiO+Q08xRURHRTE3MTYARWRnZQ==
build: .github#7

! Failed to restore: Cache service responded with 400
build: .github#24

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-prepare: .github#9

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, wheel): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, sdist): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / prepare: .github#10

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / build-core / build-core: .github#5

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0xHkyawAAAAB1LhA16FqMQ4N5vCludTqHU1RCRURHRTAzMDcARWRnZQ==
qualify-ci / build-core / build-core: .github#7

! Failed to restore: Cache service responded with 400
qualify-ci / build-core / build-core: .github#25

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / visual-test: .github#2

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0tX8yawAAAADkHNWlo52dTaRxUnfBWopgUEhYMzFFREdFMDYxOQBFZGdl
qualify-ci / visual-test: .github#9

! Failed to restore: Cache service responded with 400
qualify-ci / visual-test: .github#49

Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0-2 Release · 52318855821
Triggered via workflow_dispatch about 1 hour ago

JOBS
✓ identity in 1m39s (ID 161808113955)
✓ build in 42s (ID 161809190486)
X exercise-legs (macos-latest, wheel) in 15m2s (ID 161809679198)
✓ qualify-prepare in 27s (ID 161809679240)
X exercise-legs (macos-latest, sdist) in 15m2s (ID 161809679330)
✓ exercise-legs (ubuntu-latest, wheel) in 1m10s (ID 161809679493)
✓ exercise-legs (ubuntu-latest, sdist) in 53s (ID 161809679507)
- stash in 0s (ID 161809681642)
✓ qualify-ci / prepare in 24s (ID 161810032353)
- qualify-ci / release-core-floor-smoke (ID 161810035966)
- qualify-ci / docs-build (ID 161810036330)
✓ qualify-ci / build-core / build-core in 9m15s (ID 161810354150)
✓ qualify-ci / perf-floors in 11m19s (ID 161816065027)
✓ qualify-ci / lint in 7m58s (ID 161816065042)
✓ qualify-ci / ace-page-group-isolation in 1m26s (ID 161816065045)
✓ qualify-ci / visual-test in 25m14s (ID 161816065056)
✓ qualify-ci / tutorial-tests in 1m8s (ID 161816065122)
* qualify-ci / test (3.13) (ID 161816066041)
  * Run tests
* qualify-ci / test (3.12) (ID 161816066105)
  * Run tests (coverage leg)
* qualify-ci / test (3.14) (ID 161816066115)
  * Run tests
- qualify-ci / test-shard in 0s (ID 161816067693)
X exercise in 12s (ID 161818848062)
  X Merge the legs into one exercise observation

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
build: .github#4

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0THcyawAAAADUCpVJMwbaSKnc2oA7hiO+Q08xRURHRTE3MTYARWRnZQ==
build: .github#7

! Failed to restore: Cache service responded with 400
build: .github#24

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-prepare: .github#9

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, wheel): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, sdist): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / prepare: .github#10

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / build-core / build-core: .github#5

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0xHkyawAAAAB1LhA16FqMQ4N5vCludTqHU1RCRURHRTAzMDcARWRnZQ==
qualify-ci / build-core / build-core: .github#7

! Failed to restore: Cache service responded with 400
qualify-ci / build-core / build-core: .github#25

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / visual-test: .github#2

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0tX8yawAAAADkHNWlo52dTaRxUnfBWopgUEhYMzFFREdFMDYxOQBFZGdl
qualify-ci / visual-test: .github#9

! Failed to restore: Cache service responded with 400
qualify-ci / visual-test: .github#49

Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0-2 Release · 52318855821
Triggered via workflow_dispatch about 1 hour ago

JOBS
✓ identity in 1m39s (ID 161808113955)
✓ build in 42s (ID 161809190486)
X exercise-legs (macos-latest, wheel) in 15m2s (ID 161809679198)
✓ qualify-prepare in 27s (ID 161809679240)
X exercise-legs (macos-latest, sdist) in 15m2s (ID 161809679330)
✓ exercise-legs (ubuntu-latest, wheel) in 1m10s (ID 161809679493)
✓ exercise-legs (ubuntu-latest, sdist) in 53s (ID 161809679507)
- stash in 0s (ID 161809681642)
✓ qualify-ci / prepare in 24s (ID 161810032353)
- qualify-ci / release-core-floor-smoke (ID 161810035966)
- qualify-ci / docs-build (ID 161810036330)
✓ qualify-ci / build-core / build-core in 9m15s (ID 161810354150)
✓ qualify-ci / perf-floors in 11m19s (ID 161816065027)
✓ qualify-ci / lint in 7m58s (ID 161816065042)
✓ qualify-ci / ace-page-group-isolation in 1m26s (ID 161816065045)
✓ qualify-ci / visual-test in 25m14s (ID 161816065056)
✓ qualify-ci / tutorial-tests in 1m8s (ID 161816065122)
* qualify-ci / test (3.13) (ID 161816066041)
  * Run tests
* qualify-ci / test (3.12) (ID 161816066105)
  * Run tests (coverage leg)
* qualify-ci / test (3.14) (ID 161816066115)
  * Run tests
- qualify-ci / test-shard in 0s (ID 161816067693)
X exercise in 12s (ID 161818848062)
  X Merge the legs into one exercise observation

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
build: .github#4

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0THcyawAAAADUCpVJMwbaSKnc2oA7hiO+Q08xRURHRTE3MTYARWRnZQ==
build: .github#7

! Failed to restore: Cache service responded with 400
build: .github#24

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-prepare: .github#9

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, wheel): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, sdist): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / prepare: .github#10

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / build-core / build-core: .github#5

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0xHkyawAAAAB1LhA16FqMQ4N5vCludTqHU1RCRURHRTAzMDcARWRnZQ==
qualify-ci / build-core / build-core: .github#7

! Failed to restore: Cache service responded with 400
qualify-ci / build-core / build-core: .github#25

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / visual-test: .github#2

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0tX8yawAAAADkHNWlo52dTaRxUnfBWopgUEhYMzFFREdFMDYxOQBFZGdl
qualify-ci / visual-test: .github#9

! Failed to restore: Cache service responded with 400
qualify-ci / visual-test: .github#49

Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0-2 Release · 52318855821
Triggered via workflow_dispatch about 1 hour ago

JOBS
✓ identity in 1m39s (ID 161808113955)
✓ build in 42s (ID 161809190486)
X exercise-legs (macos-latest, wheel) in 15m2s (ID 161809679198)
✓ qualify-prepare in 27s (ID 161809679240)
X exercise-legs (macos-latest, sdist) in 15m2s (ID 161809679330)
✓ exercise-legs (ubuntu-latest, wheel) in 1m10s (ID 161809679493)
✓ exercise-legs (ubuntu-latest, sdist) in 53s (ID 161809679507)
- stash in 0s (ID 161809681642)
✓ qualify-ci / prepare in 24s (ID 161810032353)
- qualify-ci / release-core-floor-smoke (ID 161810035966)
- qualify-ci / docs-build (ID 161810036330)
✓ qualify-ci / build-core / build-core in 9m15s (ID 161810354150)
✓ qualify-ci / perf-floors in 11m19s (ID 161816065027)
✓ qualify-ci / lint in 7m58s (ID 161816065042)
✓ qualify-ci / ace-page-group-isolation in 1m26s (ID 161816065045)
✓ qualify-ci / visual-test in 25m14s (ID 161816065056)
✓ qualify-ci / tutorial-tests in 1m8s (ID 161816065122)
* qualify-ci / test (3.13) (ID 161816066041)
  * Run tests
* qualify-ci / test (3.12) (ID 161816066105)
  * Run tests (coverage leg)
* qualify-ci / test (3.14) (ID 161816066115)
  * Run tests
- qualify-ci / test-shard in 0s (ID 161816067693)
X exercise in 12s (ID 161818848062)
  X Merge the legs into one exercise observation

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
build: .github#4

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0THcyawAAAADUCpVJMwbaSKnc2oA7hiO+Q08xRURHRTE3MTYARWRnZQ==
build: .github#7

! Failed to restore: Cache service responded with 400
build: .github#24

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-prepare: .github#9

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, wheel): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, sdist): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / prepare: .github#10

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / build-core / build-core: .github#5

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0xHkyawAAAAB1LhA16FqMQ4N5vCludTqHU1RCRURHRTAzMDcARWRnZQ==
qualify-ci / build-core / build-core: .github#7

! Failed to restore: Cache service responded with 400
qualify-ci / build-core / build-core: .github#25

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / visual-test: .github#2

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0tX8yawAAAADkHNWlo52dTaRxUnfBWopgUEhYMzFFREdFMDYxOQBFZGdl
qualify-ci / visual-test: .github#9

! Failed to restore: Cache service responded with 400
qualify-ci / visual-test: .github#49

Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0-2 Release · 52318855821
Triggered via workflow_dispatch about 1 hour ago

JOBS
✓ identity in 1m39s (ID 161808113955)
✓ build in 42s (ID 161809190486)
X exercise-legs (macos-latest, wheel) in 15m2s (ID 161809679198)
✓ qualify-prepare in 27s (ID 161809679240)
X exercise-legs (macos-latest, sdist) in 15m2s (ID 161809679330)
✓ exercise-legs (ubuntu-latest, wheel) in 1m10s (ID 161809679493)
✓ exercise-legs (ubuntu-latest, sdist) in 53s (ID 161809679507)
- stash in 0s (ID 161809681642)
✓ qualify-ci / prepare in 24s (ID 161810032353)
- qualify-ci / release-core-floor-smoke (ID 161810035966)
- qualify-ci / docs-build (ID 161810036330)
✓ qualify-ci / build-core / build-core in 9m15s (ID 161810354150)
✓ qualify-ci / perf-floors in 11m19s (ID 161816065027)
✓ qualify-ci / lint in 7m58s (ID 161816065042)
✓ qualify-ci / ace-page-group-isolation in 1m26s (ID 161816065045)
✓ qualify-ci / visual-test in 25m14s (ID 161816065056)
✓ qualify-ci / tutorial-tests in 1m8s (ID 161816065122)
* qualify-ci / test (3.13) (ID 161816066041)
  * Run tests
* qualify-ci / test (3.12) (ID 161816066105)
  * Run tests (coverage leg)
* qualify-ci / test (3.14) (ID 161816066115)
  * Run tests
- qualify-ci / test-shard in 0s (ID 161816067693)
X exercise in 12s (ID 161818848062)
  X Merge the legs into one exercise observation

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
build: .github#4

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0THcyawAAAADUCpVJMwbaSKnc2oA7hiO+Q08xRURHRTE3MTYARWRnZQ==
build: .github#7

! Failed to restore: Cache service responded with 400
build: .github#24

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-prepare: .github#9

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, wheel): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, sdist): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / prepare: .github#10

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / build-core / build-core: .github#5

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0xHkyawAAAAB1LhA16FqMQ4N5vCludTqHU1RCRURHRTAzMDcARWRnZQ==
qualify-ci / build-core / build-core: .github#7

! Failed to restore: Cache service responded with 400
qualify-ci / build-core / build-core: .github#25

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / visual-test: .github#2

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0tX8yawAAAADkHNWlo52dTaRxUnfBWopgUEhYMzFFREdFMDYxOQBFZGdl
qualify-ci / visual-test: .github#9

! Failed to restore: Cache service responded with 400
qualify-ci / visual-test: .github#49

Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0-2 Release · 52318855821
Triggered via workflow_dispatch about 1 hour ago

JOBS
✓ identity in 1m39s (ID 161808113955)
✓ build in 42s (ID 161809190486)
X exercise-legs (macos-latest, wheel) in 15m2s (ID 161809679198)
✓ qualify-prepare in 27s (ID 161809679240)
X exercise-legs (macos-latest, sdist) in 15m2s (ID 161809679330)
✓ exercise-legs (ubuntu-latest, wheel) in 1m10s (ID 161809679493)
✓ exercise-legs (ubuntu-latest, sdist) in 53s (ID 161809679507)
- stash in 0s (ID 161809681642)
✓ qualify-ci / prepare in 24s (ID 161810032353)
- qualify-ci / release-core-floor-smoke (ID 161810035966)
- qualify-ci / docs-build (ID 161810036330)
✓ qualify-ci / build-core / build-core in 9m15s (ID 161810354150)
✓ qualify-ci / perf-floors in 11m19s (ID 161816065027)
✓ qualify-ci / lint in 7m58s (ID 161816065042)
✓ qualify-ci / ace-page-group-isolation in 1m26s (ID 161816065045)
✓ qualify-ci / visual-test in 25m14s (ID 161816065056)
✓ qualify-ci / tutorial-tests in 1m8s (ID 161816065122)
* qualify-ci / test (3.13) (ID 161816066041)
  * Run tests
* qualify-ci / test (3.12) (ID 161816066105)
  * Run tests (coverage leg)
* qualify-ci / test (3.14) (ID 161816066115)
  * Run tests
- qualify-ci / test-shard in 0s (ID 161816067693)
X exercise in 12s (ID 161818848062)
  X Merge the legs into one exercise observation

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
build: .github#4

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0THcyawAAAADUCpVJMwbaSKnc2oA7hiO+Q08xRURHRTE3MTYARWRnZQ==
build: .github#7

! Failed to restore: Cache service responded with 400
build: .github#24

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-prepare: .github#9

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, wheel): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, sdist): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / prepare: .github#10

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / build-core / build-core: .github#5

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0xHkyawAAAAB1LhA16FqMQ4N5vCludTqHU1RCRURHRTAzMDcARWRnZQ==
qualify-ci / build-core / build-core: .github#7

! Failed to restore: Cache service responded with 400
qualify-ci / build-core / build-core: .github#25

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / visual-test: .github#2

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0tX8yawAAAADkHNWlo52dTaRxUnfBWopgUEhYMzFFREdFMDYxOQBFZGdl
qualify-ci / visual-test: .github#9

! Failed to restore: Cache service responded with 400
qualify-ci / visual-test: .github#49

Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0-2 Release · 52318855821
Triggered via workflow_dispatch about 1 hour ago

JOBS
✓ identity in 1m39s (ID 161808113955)
✓ build in 42s (ID 161809190486)
X exercise-legs (macos-latest, wheel) in 15m2s (ID 161809679198)
✓ qualify-prepare in 27s (ID 161809679240)
X exercise-legs (macos-latest, sdist) in 15m2s (ID 161809679330)
✓ exercise-legs (ubuntu-latest, wheel) in 1m10s (ID 161809679493)
✓ exercise-legs (ubuntu-latest, sdist) in 53s (ID 161809679507)
- stash in 0s (ID 161809681642)
✓ qualify-ci / prepare in 24s (ID 161810032353)
- qualify-ci / release-core-floor-smoke (ID 161810035966)
- qualify-ci / docs-build (ID 161810036330)
✓ qualify-ci / build-core / build-core in 9m15s (ID 161810354150)
✓ qualify-ci / perf-floors in 11m19s (ID 161816065027)
✓ qualify-ci / lint in 7m58s (ID 161816065042)
✓ qualify-ci / ace-page-group-isolation in 1m26s (ID 161816065045)
✓ qualify-ci / visual-test in 25m14s (ID 161816065056)
✓ qualify-ci / tutorial-tests in 1m8s (ID 161816065122)
* qualify-ci / test (3.13) (ID 161816066041)
  * Run tests
* qualify-ci / test (3.12) (ID 161816066105)
  * Run tests (coverage leg)
* qualify-ci / test (3.14) (ID 161816066115)
  * Run tests
- qualify-ci / test-shard in 0s (ID 161816067693)
X exercise in 12s (ID 161818848062)
  X Merge the legs into one exercise observation

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
build: .github#4

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0THcyawAAAADUCpVJMwbaSKnc2oA7hiO+Q08xRURHRTE3MTYARWRnZQ==
build: .github#7

! Failed to restore: Cache service responded with 400
build: .github#24

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-prepare: .github#9

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, wheel): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, sdist): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / prepare: .github#10

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / build-core / build-core: .github#5

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0xHkyawAAAAB1LhA16FqMQ4N5vCludTqHU1RCRURHRTAzMDcARWRnZQ==
qualify-ci / build-core / build-core: .github#7

! Failed to restore: Cache service responded with 400
qualify-ci / build-core / build-core: .github#25

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / visual-test: .github#2

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0tX8yawAAAADkHNWlo52dTaRxUnfBWopgUEhYMzFFREdFMDYxOQBFZGdl
qualify-ci / visual-test: .github#9

! Failed to restore: Cache service responded with 400
qualify-ci / visual-test: .github#49

Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0-2 Release · 52318855821
Triggered via workflow_dispatch about 1 hour ago

JOBS
✓ identity in 1m39s (ID 161808113955)
✓ build in 42s (ID 161809190486)
X exercise-legs (macos-latest, wheel) in 15m2s (ID 161809679198)
✓ qualify-prepare in 27s (ID 161809679240)
X exercise-legs (macos-latest, sdist) in 15m2s (ID 161809679330)
✓ exercise-legs (ubuntu-latest, wheel) in 1m10s (ID 161809679493)
✓ exercise-legs (ubuntu-latest, sdist) in 53s (ID 161809679507)
- stash in 0s (ID 161809681642)
✓ qualify-ci / prepare in 24s (ID 161810032353)
- qualify-ci / release-core-floor-smoke (ID 161810035966)
- qualify-ci / docs-build (ID 161810036330)
✓ qualify-ci / build-core / build-core in 9m15s (ID 161810354150)
✓ qualify-ci / perf-floors in 11m19s (ID 161816065027)
✓ qualify-ci / lint in 7m58s (ID 161816065042)
✓ qualify-ci / ace-page-group-isolation in 1m26s (ID 161816065045)
✓ qualify-ci / visual-test in 25m14s (ID 161816065056)
✓ qualify-ci / tutorial-tests in 1m8s (ID 161816065122)
* qualify-ci / test (3.13) (ID 161816066041)
  * Run tests
* qualify-ci / test (3.12) (ID 161816066105)
  * Run tests (coverage leg)
* qualify-ci / test (3.14) (ID 161816066115)
  * Run tests
- qualify-ci / test-shard in 0s (ID 161816067693)
X exercise in 12s (ID 161818848062)
  X Merge the legs into one exercise observation

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
build: .github#4

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0THcyawAAAADUCpVJMwbaSKnc2oA7hiO+Q08xRURHRTE3MTYARWRnZQ==
build: .github#7

! Failed to restore: Cache service responded with 400
build: .github#24

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-prepare: .github#9

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, wheel): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, sdist): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / prepare: .github#10

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / build-core / build-core: .github#5

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0xHkyawAAAAB1LhA16FqMQ4N5vCludTqHU1RCRURHRTAzMDcARWRnZQ==
qualify-ci / build-core / build-core: .github#7

! Failed to restore: Cache service responded with 400
qualify-ci / build-core / build-core: .github#25

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / visual-test: .github#2

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0tX8yawAAAADkHNWlo52dTaRxUnfBWopgUEhYMzFFREdFMDYxOQBFZGdl
qualify-ci / visual-test: .github#9

! Failed to restore: Cache service responded with 400
qualify-ci / visual-test: .github#49

Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0-2 Release · 52318855821
Triggered via workflow_dispatch about 1 hour ago

JOBS
✓ identity in 1m39s (ID 161808113955)
✓ build in 42s (ID 161809190486)
X exercise-legs (macos-latest, wheel) in 15m2s (ID 161809679198)
✓ qualify-prepare in 27s (ID 161809679240)
X exercise-legs (macos-latest, sdist) in 15m2s (ID 161809679330)
✓ exercise-legs (ubuntu-latest, wheel) in 1m10s (ID 161809679493)
✓ exercise-legs (ubuntu-latest, sdist) in 53s (ID 161809679507)
- stash in 0s (ID 161809681642)
✓ qualify-ci / prepare in 24s (ID 161810032353)
- qualify-ci / release-core-floor-smoke (ID 161810035966)
- qualify-ci / docs-build (ID 161810036330)
✓ qualify-ci / build-core / build-core in 9m15s (ID 161810354150)
✓ qualify-ci / perf-floors in 11m19s (ID 161816065027)
✓ qualify-ci / lint in 7m58s (ID 161816065042)
✓ qualify-ci / ace-page-group-isolation in 1m26s (ID 161816065045)
✓ qualify-ci / visual-test in 25m14s (ID 161816065056)
✓ qualify-ci / tutorial-tests in 1m8s (ID 161816065122)
* qualify-ci / test (3.13) (ID 161816066041)
  * Run tests
* qualify-ci / test (3.12) (ID 161816066105)
  * Run tests (coverage leg)
* qualify-ci / test (3.14) (ID 161816066115)
  * Run tests
- qualify-ci / test-shard in 0s (ID 161816067693)
X exercise in 12s (ID 161818848062)
  X Merge the legs into one exercise observation

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
build: .github#4

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0THcyawAAAADUCpVJMwbaSKnc2oA7hiO+Q08xRURHRTE3MTYARWRnZQ==
build: .github#7

! Failed to restore: Cache service responded with 400
build: .github#24

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-prepare: .github#9

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, wheel): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, sdist): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / prepare: .github#10

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / build-core / build-core: .github#5

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0xHkyawAAAAB1LhA16FqMQ4N5vCludTqHU1RCRURHRTAzMDcARWRnZQ==
qualify-ci / build-core / build-core: .github#7

! Failed to restore: Cache service responded with 400
qualify-ci / build-core / build-core: .github#25

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / visual-test: .github#2

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0tX8yawAAAADkHNWlo52dTaRxUnfBWopgUEhYMzFFREdFMDYxOQBFZGdl
qualify-ci / visual-test: .github#9

! Failed to restore: Cache service responded with 400
qualify-ci / visual-test: .github#49

Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0-2 Release · 52318855821
Triggered via workflow_dispatch about 1 hour ago

JOBS
✓ identity in 1m39s (ID 161808113955)
✓ build in 42s (ID 161809190486)
X exercise-legs (macos-latest, wheel) in 15m2s (ID 161809679198)
✓ qualify-prepare in 27s (ID 161809679240)
X exercise-legs (macos-latest, sdist) in 15m2s (ID 161809679330)
✓ exercise-legs (ubuntu-latest, wheel) in 1m10s (ID 161809679493)
✓ exercise-legs (ubuntu-latest, sdist) in 53s (ID 161809679507)
- stash in 0s (ID 161809681642)
✓ qualify-ci / prepare in 24s (ID 161810032353)
- qualify-ci / release-core-floor-smoke (ID 161810035966)
- qualify-ci / docs-build (ID 161810036330)
✓ qualify-ci / build-core / build-core in 9m15s (ID 161810354150)
✓ qualify-ci / perf-floors in 11m19s (ID 161816065027)
✓ qualify-ci / lint in 7m58s (ID 161816065042)
✓ qualify-ci / ace-page-group-isolation in 1m26s (ID 161816065045)
✓ qualify-ci / visual-test in 25m14s (ID 161816065056)
✓ qualify-ci / tutorial-tests in 1m8s (ID 161816065122)
* qualify-ci / test (3.13) (ID 161816066041)
  * Run tests
* qualify-ci / test (3.12) (ID 161816066105)
  * Run tests (coverage leg)
* qualify-ci / test (3.14) (ID 161816066115)
  * Run tests
- qualify-ci / test-shard in 0s (ID 161816067693)
X exercise in 12s (ID 161818848062)
  X Merge the legs into one exercise observation

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
build: .github#4

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0THcyawAAAADUCpVJMwbaSKnc2oA7hiO+Q08xRURHRTE3MTYARWRnZQ==
build: .github#7

! Failed to restore: Cache service responded with 400
build: .github#24

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-prepare: .github#9

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, wheel): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, sdist): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / prepare: .github#10

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / build-core / build-core: .github#5

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0xHkyawAAAAB1LhA16FqMQ4N5vCludTqHU1RCRURHRTAzMDcARWRnZQ==
qualify-ci / build-core / build-core: .github#7

! Failed to restore: Cache service responded with 400
qualify-ci / build-core / build-core: .github#25

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / visual-test: .github#2

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0tX8yawAAAADkHNWlo52dTaRxUnfBWopgUEhYMzFFREdFMDYxOQBFZGdl
qualify-ci / visual-test: .github#9

! Failed to restore: Cache service responded with 400
qualify-ci / visual-test: .github#49

Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0-2 Release · 52318855821
Triggered via workflow_dispatch about 1 hour ago

JOBS
✓ identity in 1m39s (ID 161808113955)
✓ build in 42s (ID 161809190486)
X exercise-legs (macos-latest, wheel) in 15m2s (ID 161809679198)
✓ qualify-prepare in 27s (ID 161809679240)
X exercise-legs (macos-latest, sdist) in 15m2s (ID 161809679330)
✓ exercise-legs (ubuntu-latest, wheel) in 1m10s (ID 161809679493)
✓ exercise-legs (ubuntu-latest, sdist) in 53s (ID 161809679507)
- stash in 0s (ID 161809681642)
✓ qualify-ci / prepare in 24s (ID 161810032353)
- qualify-ci / release-core-floor-smoke (ID 161810035966)
- qualify-ci / docs-build (ID 161810036330)
✓ qualify-ci / build-core / build-core in 9m15s (ID 161810354150)
✓ qualify-ci / perf-floors in 11m19s (ID 161816065027)
✓ qualify-ci / lint in 7m58s (ID 161816065042)
✓ qualify-ci / ace-page-group-isolation in 1m26s (ID 161816065045)
✓ qualify-ci / visual-test in 25m14s (ID 161816065056)
✓ qualify-ci / tutorial-tests in 1m8s (ID 161816065122)
* qualify-ci / test (3.13) (ID 161816066041)
  * Run tests
* qualify-ci / test (3.12) (ID 161816066105)
  * Run tests (coverage leg)
* qualify-ci / test (3.14) (ID 161816066115)
  * Run tests
- qualify-ci / test-shard in 0s (ID 161816067693)
X exercise in 12s (ID 161818848062)
  X Merge the legs into one exercise observation

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
build: .github#4

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0THcyawAAAADUCpVJMwbaSKnc2oA7hiO+Q08xRURHRTE3MTYARWRnZQ==
build: .github#7

! Failed to restore: Cache service responded with 400
build: .github#24

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-prepare: .github#9

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, wheel): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, sdist): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / prepare: .github#10

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / build-core / build-core: .github#5

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0xHkyawAAAAB1LhA16FqMQ4N5vCludTqHU1RCRURHRTAzMDcARWRnZQ==
qualify-ci / build-core / build-core: .github#7

! Failed to restore: Cache service responded with 400
qualify-ci / build-core / build-core: .github#25

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / visual-test: .github#2

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0tX8yawAAAADkHNWlo52dTaRxUnfBWopgUEhYMzFFREdFMDYxOQBFZGdl
qualify-ci / visual-test: .github#9

! Failed to restore: Cache service responded with 400
qualify-ci / visual-test: .github#49

Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0-2 Release · 52318855821
Triggered via workflow_dispatch about 1 hour ago

JOBS
✓ identity in 1m39s (ID 161808113955)
✓ build in 42s (ID 161809190486)
X exercise-legs (macos-latest, wheel) in 15m2s (ID 161809679198)
✓ qualify-prepare in 27s (ID 161809679240)
X exercise-legs (macos-latest, sdist) in 15m2s (ID 161809679330)
✓ exercise-legs (ubuntu-latest, wheel) in 1m10s (ID 161809679493)
✓ exercise-legs (ubuntu-latest, sdist) in 53s (ID 161809679507)
- stash in 0s (ID 161809681642)
✓ qualify-ci / prepare in 24s (ID 161810032353)
- qualify-ci / release-core-floor-smoke (ID 161810035966)
- qualify-ci / docs-build (ID 161810036330)
✓ qualify-ci / build-core / build-core in 9m15s (ID 161810354150)
✓ qualify-ci / perf-floors in 11m19s (ID 161816065027)
✓ qualify-ci / lint in 7m58s (ID 161816065042)
✓ qualify-ci / ace-page-group-isolation in 1m26s (ID 161816065045)
✓ qualify-ci / visual-test in 25m14s (ID 161816065056)
✓ qualify-ci / tutorial-tests in 1m8s (ID 161816065122)
* qualify-ci / test (3.13) (ID 161816066041)
  * Run tests
* qualify-ci / test (3.12) (ID 161816066105)
  * Run tests (coverage leg)
* qualify-ci / test (3.14) (ID 161816066115)
  * Run tests
- qualify-ci / test-shard in 0s (ID 161816067693)
X exercise in 12s (ID 161818848062)
  X Merge the legs into one exercise observation

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
build: .github#4

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0THcyawAAAADUCpVJMwbaSKnc2oA7hiO+Q08xRURHRTE3MTYARWRnZQ==
build: .github#7

! Failed to restore: Cache service responded with 400
build: .github#24

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-prepare: .github#9

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, wheel): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, sdist): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / prepare: .github#10

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / build-core / build-core: .github#5

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0xHkyawAAAAB1LhA16FqMQ4N5vCludTqHU1RCRURHRTAzMDcARWRnZQ==
qualify-ci / build-core / build-core: .github#7

! Failed to restore: Cache service responded with 400
qualify-ci / build-core / build-core: .github#25

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / visual-test: .github#2

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0tX8yawAAAADkHNWlo52dTaRxUnfBWopgUEhYMzFFREdFMDYxOQBFZGdl
qualify-ci / visual-test: .github#9

! Failed to restore: Cache service responded with 400
qualify-ci / visual-test: .github#49

Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0-2 Release · 52318855821
Triggered via workflow_dispatch about 1 hour ago

JOBS
✓ identity in 1m39s (ID 161808113955)
✓ build in 42s (ID 161809190486)
X exercise-legs (macos-latest, wheel) in 15m2s (ID 161809679198)
✓ qualify-prepare in 27s (ID 161809679240)
X exercise-legs (macos-latest, sdist) in 15m2s (ID 161809679330)
✓ exercise-legs (ubuntu-latest, wheel) in 1m10s (ID 161809679493)
✓ exercise-legs (ubuntu-latest, sdist) in 53s (ID 161809679507)
- stash in 0s (ID 161809681642)
✓ qualify-ci / prepare in 24s (ID 161810032353)
- qualify-ci / release-core-floor-smoke (ID 161810035966)
- qualify-ci / docs-build (ID 161810036330)
✓ qualify-ci / build-core / build-core in 9m15s (ID 161810354150)
✓ qualify-ci / perf-floors in 11m19s (ID 161816065027)
✓ qualify-ci / lint in 7m58s (ID 161816065042)
✓ qualify-ci / ace-page-group-isolation in 1m26s (ID 161816065045)
✓ qualify-ci / visual-test in 25m14s (ID 161816065056)
✓ qualify-ci / tutorial-tests in 1m8s (ID 161816065122)
* qualify-ci / test (3.13) (ID 161816066041)
  * Run tests
* qualify-ci / test (3.12) (ID 161816066105)
  * Run tests (coverage leg)
* qualify-ci / test (3.14) (ID 161816066115)
  * Run tests
- qualify-ci / test-shard in 0s (ID 161816067693)
X exercise in 12s (ID 161818848062)
  X Merge the legs into one exercise observation

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
build: .github#4

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0THcyawAAAADUCpVJMwbaSKnc2oA7hiO+Q08xRURHRTE3MTYARWRnZQ==
build: .github#7

! Failed to restore: Cache service responded with 400
build: .github#24

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-prepare: .github#9

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, wheel): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, sdist): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / prepare: .github#10

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / build-core / build-core: .github#5

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0xHkyawAAAAB1LhA16FqMQ4N5vCludTqHU1RCRURHRTAzMDcARWRnZQ==
qualify-ci / build-core / build-core: .github#7

! Failed to restore: Cache service responded with 400
qualify-ci / build-core / build-core: .github#25

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / visual-test: .github#2

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0tX8yawAAAADkHNWlo52dTaRxUnfBWopgUEhYMzFFREdFMDYxOQBFZGdl
qualify-ci / visual-test: .github#9

! Failed to restore: Cache service responded with 400
qualify-ci / visual-test: .github#49

Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0-2 Release · 52318855821
Triggered via workflow_dispatch about 1 hour ago

JOBS
✓ identity in 1m39s (ID 161808113955)
✓ build in 42s (ID 161809190486)
X exercise-legs (macos-latest, wheel) in 15m2s (ID 161809679198)
✓ qualify-prepare in 27s (ID 161809679240)
X exercise-legs (macos-latest, sdist) in 15m2s (ID 161809679330)
✓ exercise-legs (ubuntu-latest, wheel) in 1m10s (ID 161809679493)
✓ exercise-legs (ubuntu-latest, sdist) in 53s (ID 161809679507)
- stash in 0s (ID 161809681642)
✓ qualify-ci / prepare in 24s (ID 161810032353)
- qualify-ci / release-core-floor-smoke (ID 161810035966)
- qualify-ci / docs-build (ID 161810036330)
✓ qualify-ci / build-core / build-core in 9m15s (ID 161810354150)
✓ qualify-ci / perf-floors in 11m19s (ID 161816065027)
✓ qualify-ci / lint in 7m58s (ID 161816065042)
✓ qualify-ci / ace-page-group-isolation in 1m26s (ID 161816065045)
✓ qualify-ci / visual-test in 25m14s (ID 161816065056)
✓ qualify-ci / tutorial-tests in 1m8s (ID 161816065122)
* qualify-ci / test (3.13) (ID 161816066041)
  * Run tests
* qualify-ci / test (3.12) (ID 161816066105)
  * Run tests (coverage leg)
* qualify-ci / test (3.14) (ID 161816066115)
  * Run tests
- qualify-ci / test-shard in 0s (ID 161816067693)
X exercise in 12s (ID 161818848062)
  X Merge the legs into one exercise observation

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
build: .github#4

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0THcyawAAAADUCpVJMwbaSKnc2oA7hiO+Q08xRURHRTE3MTYARWRnZQ==
build: .github#7

! Failed to restore: Cache service responded with 400
build: .github#24

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-prepare: .github#9

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, wheel): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, sdist): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / prepare: .github#10

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / build-core / build-core: .github#5

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0xHkyawAAAAB1LhA16FqMQ4N5vCludTqHU1RCRURHRTAzMDcARWRnZQ==
qualify-ci / build-core / build-core: .github#7

! Failed to restore: Cache service responded with 400
qualify-ci / build-core / build-core: .github#25

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / visual-test: .github#2

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0tX8yawAAAADkHNWlo52dTaRxUnfBWopgUEhYMzFFREdFMDYxOQBFZGdl
qualify-ci / visual-test: .github#9

! Failed to restore: Cache service responded with 400
qualify-ci / visual-test: .github#49

Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0-2 Release · 52318855821
Triggered via workflow_dispatch about 1 hour ago

JOBS
✓ identity in 1m39s (ID 161808113955)
✓ build in 42s (ID 161809190486)
X exercise-legs (macos-latest, wheel) in 15m2s (ID 161809679198)
✓ qualify-prepare in 27s (ID 161809679240)
X exercise-legs (macos-latest, sdist) in 15m2s (ID 161809679330)
✓ exercise-legs (ubuntu-latest, wheel) in 1m10s (ID 161809679493)
✓ exercise-legs (ubuntu-latest, sdist) in 53s (ID 161809679507)
- stash in 0s (ID 161809681642)
✓ qualify-ci / prepare in 24s (ID 161810032353)
- qualify-ci / release-core-floor-smoke (ID 161810035966)
- qualify-ci / docs-build (ID 161810036330)
✓ qualify-ci / build-core / build-core in 9m15s (ID 161810354150)
✓ qualify-ci / perf-floors in 11m19s (ID 161816065027)
✓ qualify-ci / lint in 7m58s (ID 161816065042)
✓ qualify-ci / ace-page-group-isolation in 1m26s (ID 161816065045)
✓ qualify-ci / visual-test in 25m14s (ID 161816065056)
✓ qualify-ci / tutorial-tests in 1m8s (ID 161816065122)
* qualify-ci / test (3.13) (ID 161816066041)
  * Run tests
* qualify-ci / test (3.12) (ID 161816066105)
  * Run tests (coverage leg)
* qualify-ci / test (3.14) (ID 161816066115)
  * Run tests
- qualify-ci / test-shard in 0s (ID 161816067693)
X exercise in 12s (ID 161818848062)
  X Merge the legs into one exercise observation

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
build: .github#4

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0THcyawAAAADUCpVJMwbaSKnc2oA7hiO+Q08xRURHRTE3MTYARWRnZQ==
build: .github#7

! Failed to restore: Cache service responded with 400
build: .github#24

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-prepare: .github#9

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, wheel): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, sdist): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / prepare: .github#10

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / build-core / build-core: .github#5

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0xHkyawAAAAB1LhA16FqMQ4N5vCludTqHU1RCRURHRTAzMDcARWRnZQ==
qualify-ci / build-core / build-core: .github#7

! Failed to restore: Cache service responded with 400
qualify-ci / build-core / build-core: .github#25

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / visual-test: .github#2

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0tX8yawAAAADkHNWlo52dTaRxUnfBWopgUEhYMzFFREdFMDYxOQBFZGdl
qualify-ci / visual-test: .github#9

! Failed to restore: Cache service responded with 400
qualify-ci / visual-test: .github#49

Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0-2 Release · 52318855821
Triggered via workflow_dispatch about 1 hour ago

JOBS
✓ identity in 1m39s (ID 161808113955)
✓ build in 42s (ID 161809190486)
X exercise-legs (macos-latest, wheel) in 15m2s (ID 161809679198)
✓ qualify-prepare in 27s (ID 161809679240)
X exercise-legs (macos-latest, sdist) in 15m2s (ID 161809679330)
✓ exercise-legs (ubuntu-latest, wheel) in 1m10s (ID 161809679493)
✓ exercise-legs (ubuntu-latest, sdist) in 53s (ID 161809679507)
- stash in 0s (ID 161809681642)
✓ qualify-ci / prepare in 24s (ID 161810032353)
- qualify-ci / release-core-floor-smoke (ID 161810035966)
- qualify-ci / docs-build (ID 161810036330)
✓ qualify-ci / build-core / build-core in 9m15s (ID 161810354150)
✓ qualify-ci / perf-floors in 11m19s (ID 161816065027)
✓ qualify-ci / lint in 7m58s (ID 161816065042)
✓ qualify-ci / ace-page-group-isolation in 1m26s (ID 161816065045)
✓ qualify-ci / visual-test in 25m14s (ID 161816065056)
✓ qualify-ci / tutorial-tests in 1m8s (ID 161816065122)
* qualify-ci / test (3.13) (ID 161816066041)
  * Run tests
* qualify-ci / test (3.12) (ID 161816066105)
  * Run tests (coverage leg)
* qualify-ci / test (3.14) (ID 161816066115)
  * Run tests
- qualify-ci / test-shard in 0s (ID 161816067693)
X exercise in 12s (ID 161818848062)
  X Merge the legs into one exercise observation

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
build: .github#4

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0THcyawAAAADUCpVJMwbaSKnc2oA7hiO+Q08xRURHRTE3MTYARWRnZQ==
build: .github#7

! Failed to restore: Cache service responded with 400
build: .github#24

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-prepare: .github#9

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, wheel): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, sdist): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / prepare: .github#10

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / build-core / build-core: .github#5

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0xHkyawAAAAB1LhA16FqMQ4N5vCludTqHU1RCRURHRTAzMDcARWRnZQ==
qualify-ci / build-core / build-core: .github#7

! Failed to restore: Cache service responded with 400
qualify-ci / build-core / build-core: .github#25

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / visual-test: .github#2

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0tX8yawAAAADkHNWlo52dTaRxUnfBWopgUEhYMzFFREdFMDYxOQBFZGdl
qualify-ci / visual-test: .github#9

! Failed to restore: Cache service responded with 400
qualify-ci / visual-test: .github#49

Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0-2 Release · 52318855821
Triggered via workflow_dispatch about 1 hour ago

JOBS
✓ identity in 1m39s (ID 161808113955)
✓ build in 42s (ID 161809190486)
X exercise-legs (macos-latest, wheel) in 15m2s (ID 161809679198)
✓ qualify-prepare in 27s (ID 161809679240)
X exercise-legs (macos-latest, sdist) in 15m2s (ID 161809679330)
✓ exercise-legs (ubuntu-latest, wheel) in 1m10s (ID 161809679493)
✓ exercise-legs (ubuntu-latest, sdist) in 53s (ID 161809679507)
- stash in 0s (ID 161809681642)
✓ qualify-ci / prepare in 24s (ID 161810032353)
- qualify-ci / release-core-floor-smoke (ID 161810035966)
- qualify-ci / docs-build (ID 161810036330)
✓ qualify-ci / build-core / build-core in 9m15s (ID 161810354150)
✓ qualify-ci / perf-floors in 11m19s (ID 161816065027)
✓ qualify-ci / lint in 7m58s (ID 161816065042)
✓ qualify-ci / ace-page-group-isolation in 1m26s (ID 161816065045)
✓ qualify-ci / visual-test in 25m14s (ID 161816065056)
✓ qualify-ci / tutorial-tests in 1m8s (ID 161816065122)
* qualify-ci / test (3.13) (ID 161816066041)
  * Run tests
* qualify-ci / test (3.12) (ID 161816066105)
  * Run tests (coverage leg)
* qualify-ci / test (3.14) (ID 161816066115)
  * Run tests
- qualify-ci / test-shard in 0s (ID 161816067693)
X exercise in 12s (ID 161818848062)
  X Merge the legs into one exercise observation

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
build: .github#4

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0THcyawAAAADUCpVJMwbaSKnc2oA7hiO+Q08xRURHRTE3MTYARWRnZQ==
build: .github#7

! Failed to restore: Cache service responded with 400
build: .github#24

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-prepare: .github#9

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, wheel): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, sdist): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / prepare: .github#10

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / build-core / build-core: .github#5

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0xHkyawAAAAB1LhA16FqMQ4N5vCludTqHU1RCRURHRTAzMDcARWRnZQ==
qualify-ci / build-core / build-core: .github#7

! Failed to restore: Cache service responded with 400
qualify-ci / build-core / build-core: .github#25

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / visual-test: .github#2

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0tX8yawAAAADkHNWlo52dTaRxUnfBWopgUEhYMzFFREdFMDYxOQBFZGdl
qualify-ci / visual-test: .github#9

! Failed to restore: Cache service responded with 400
qualify-ci / visual-test: .github#49

Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0-2 Release · 52318855821
Triggered via workflow_dispatch about 1 hour ago

JOBS
✓ identity in 1m39s (ID 161808113955)
✓ build in 42s (ID 161809190486)
X exercise-legs (macos-latest, wheel) in 15m2s (ID 161809679198)
✓ qualify-prepare in 27s (ID 161809679240)
X exercise-legs (macos-latest, sdist) in 15m2s (ID 161809679330)
✓ exercise-legs (ubuntu-latest, wheel) in 1m10s (ID 161809679493)
✓ exercise-legs (ubuntu-latest, sdist) in 53s (ID 161809679507)
- stash in 0s (ID 161809681642)
✓ qualify-ci / prepare in 24s (ID 161810032353)
- qualify-ci / release-core-floor-smoke (ID 161810035966)
- qualify-ci / docs-build (ID 161810036330)
✓ qualify-ci / build-core / build-core in 9m15s (ID 161810354150)
✓ qualify-ci / perf-floors in 11m19s (ID 161816065027)
✓ qualify-ci / lint in 7m58s (ID 161816065042)
✓ qualify-ci / ace-page-group-isolation in 1m26s (ID 161816065045)
✓ qualify-ci / visual-test in 25m14s (ID 161816065056)
✓ qualify-ci / tutorial-tests in 1m8s (ID 161816065122)
* qualify-ci / test (3.13) (ID 161816066041)
  * Run tests
* qualify-ci / test (3.12) (ID 161816066105)
  * Run tests (coverage leg)
* qualify-ci / test (3.14) (ID 161816066115)
  * Run tests
- qualify-ci / test-shard in 0s (ID 161816067693)
X exercise in 12s (ID 161818848062)
  X Merge the legs into one exercise observation

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
build: .github#4

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0THcyawAAAADUCpVJMwbaSKnc2oA7hiO+Q08xRURHRTE3MTYARWRnZQ==
build: .github#7

! Failed to restore: Cache service responded with 400
build: .github#24

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-prepare: .github#9

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, wheel): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, sdist): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / prepare: .github#10

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / build-core / build-core: .github#5

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0xHkyawAAAAB1LhA16FqMQ4N5vCludTqHU1RCRURHRTAzMDcARWRnZQ==
qualify-ci / build-core / build-core: .github#7

! Failed to restore: Cache service responded with 400
qualify-ci / build-core / build-core: .github#25

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / visual-test: .github#2

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0tX8yawAAAADkHNWlo52dTaRxUnfBWopgUEhYMzFFREdFMDYxOQBFZGdl
qualify-ci / visual-test: .github#9

! Failed to restore: Cache service responded with 400
qualify-ci / visual-test: .github#49

Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0-2 Release · 52318855821
Triggered via workflow_dispatch about 1 hour ago

JOBS
✓ identity in 1m39s (ID 161808113955)
✓ build in 42s (ID 161809190486)
X exercise-legs (macos-latest, wheel) in 15m2s (ID 161809679198)
✓ qualify-prepare in 27s (ID 161809679240)
X exercise-legs (macos-latest, sdist) in 15m2s (ID 161809679330)
✓ exercise-legs (ubuntu-latest, wheel) in 1m10s (ID 161809679493)
✓ exercise-legs (ubuntu-latest, sdist) in 53s (ID 161809679507)
- stash in 0s (ID 161809681642)
✓ qualify-ci / prepare in 24s (ID 161810032353)
- qualify-ci / release-core-floor-smoke (ID 161810035966)
- qualify-ci / docs-build (ID 161810036330)
✓ qualify-ci / build-core / build-core in 9m15s (ID 161810354150)
✓ qualify-ci / perf-floors in 11m19s (ID 161816065027)
✓ qualify-ci / lint in 7m58s (ID 161816065042)
✓ qualify-ci / ace-page-group-isolation in 1m26s (ID 161816065045)
✓ qualify-ci / visual-test in 25m14s (ID 161816065056)
✓ qualify-ci / tutorial-tests in 1m8s (ID 161816065122)
* qualify-ci / test (3.13) (ID 161816066041)
  * Run tests
* qualify-ci / test (3.12) (ID 161816066105)
  * Run tests (coverage leg)
* qualify-ci / test (3.14) (ID 161816066115)
  * Run tests
- qualify-ci / test-shard in 0s (ID 161816067693)
X exercise in 12s (ID 161818848062)
  X Merge the legs into one exercise observation

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
build: .github#4

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0THcyawAAAADUCpVJMwbaSKnc2oA7hiO+Q08xRURHRTE3MTYARWRnZQ==
build: .github#7

! Failed to restore: Cache service responded with 400
build: .github#24

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-prepare: .github#9

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, wheel): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, sdist): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / prepare: .github#10

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / build-core / build-core: .github#5

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0xHkyawAAAAB1LhA16FqMQ4N5vCludTqHU1RCRURHRTAzMDcARWRnZQ==
qualify-ci / build-core / build-core: .github#7

! Failed to restore: Cache service responded with 400
qualify-ci / build-core / build-core: .github#25

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / visual-test: .github#2

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0tX8yawAAAADkHNWlo52dTaRxUnfBWopgUEhYMzFFREdFMDYxOQBFZGdl
qualify-ci / visual-test: .github#9

! Failed to restore: Cache service responded with 400
qualify-ci / visual-test: .github#49

Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0-2 Release · 52318855821
Triggered via workflow_dispatch about 1 hour ago

JOBS
✓ identity in 1m39s (ID 161808113955)
✓ build in 42s (ID 161809190486)
X exercise-legs (macos-latest, wheel) in 15m2s (ID 161809679198)
✓ qualify-prepare in 27s (ID 161809679240)
X exercise-legs (macos-latest, sdist) in 15m2s (ID 161809679330)
✓ exercise-legs (ubuntu-latest, wheel) in 1m10s (ID 161809679493)
✓ exercise-legs (ubuntu-latest, sdist) in 53s (ID 161809679507)
- stash in 0s (ID 161809681642)
✓ qualify-ci / prepare in 24s (ID 161810032353)
- qualify-ci / release-core-floor-smoke (ID 161810035966)
- qualify-ci / docs-build (ID 161810036330)
✓ qualify-ci / build-core / build-core in 9m15s (ID 161810354150)
✓ qualify-ci / perf-floors in 11m19s (ID 161816065027)
✓ qualify-ci / lint in 7m58s (ID 161816065042)
✓ qualify-ci / ace-page-group-isolation in 1m26s (ID 161816065045)
✓ qualify-ci / visual-test in 25m14s (ID 161816065056)
✓ qualify-ci / tutorial-tests in 1m8s (ID 161816065122)
* qualify-ci / test (3.13) (ID 161816066041)
  * Run tests
* qualify-ci / test (3.12) (ID 161816066105)
  * Run tests (coverage leg)
* qualify-ci / test (3.14) (ID 161816066115)
  * Run tests
- qualify-ci / test-shard in 0s (ID 161816067693)
X exercise in 12s (ID 161818848062)
  X Merge the legs into one exercise observation

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
build: .github#4

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0THcyawAAAADUCpVJMwbaSKnc2oA7hiO+Q08xRURHRTE3MTYARWRnZQ==
build: .github#7

! Failed to restore: Cache service responded with 400
build: .github#24

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-prepare: .github#9

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, wheel): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, sdist): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / prepare: .github#10

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / build-core / build-core: .github#5

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0xHkyawAAAAB1LhA16FqMQ4N5vCludTqHU1RCRURHRTAzMDcARWRnZQ==
qualify-ci / build-core / build-core: .github#7

! Failed to restore: Cache service responded with 400
qualify-ci / build-core / build-core: .github#25

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / visual-test: .github#2

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0tX8yawAAAADkHNWlo52dTaRxUnfBWopgUEhYMzFFREdFMDYxOQBFZGdl
qualify-ci / visual-test: .github#9

! Failed to restore: Cache service responded with 400
qualify-ci / visual-test: .github#49

Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0-2 Release · 52318855821
Triggered via workflow_dispatch about 1 hour ago

JOBS
✓ identity in 1m39s (ID 161808113955)
✓ build in 42s (ID 161809190486)
X exercise-legs (macos-latest, wheel) in 15m2s (ID 161809679198)
✓ qualify-prepare in 27s (ID 161809679240)
X exercise-legs (macos-latest, sdist) in 15m2s (ID 161809679330)
✓ exercise-legs (ubuntu-latest, wheel) in 1m10s (ID 161809679493)
✓ exercise-legs (ubuntu-latest, sdist) in 53s (ID 161809679507)
- stash in 0s (ID 161809681642)
✓ qualify-ci / prepare in 24s (ID 161810032353)
- qualify-ci / release-core-floor-smoke (ID 161810035966)
- qualify-ci / docs-build (ID 161810036330)
✓ qualify-ci / build-core / build-core in 9m15s (ID 161810354150)
✓ qualify-ci / perf-floors in 11m19s (ID 161816065027)
✓ qualify-ci / lint in 7m58s (ID 161816065042)
✓ qualify-ci / ace-page-group-isolation in 1m26s (ID 161816065045)
✓ qualify-ci / visual-test in 25m14s (ID 161816065056)
✓ qualify-ci / tutorial-tests in 1m8s (ID 161816065122)
✓ qualify-ci / test (3.13) in 1h20m33s (ID 161816066041)
* qualify-ci / test (3.12) (ID 161816066105)
  * Run tests (coverage leg)
* qualify-ci / test (3.14) (ID 161816066115)
  * Run tests
- qualify-ci / test-shard in 0s (ID 161816067693)
X exercise in 12s (ID 161818848062)
  X Merge the legs into one exercise observation

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
build: .github#4

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0THcyawAAAADUCpVJMwbaSKnc2oA7hiO+Q08xRURHRTE3MTYARWRnZQ==
build: .github#7

! Failed to restore: Cache service responded with 400
build: .github#24

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-prepare: .github#9

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, wheel): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, sdist): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / prepare: .github#10

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / build-core / build-core: .github#5

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0xHkyawAAAAB1LhA16FqMQ4N5vCludTqHU1RCRURHRTAzMDcARWRnZQ==
qualify-ci / build-core / build-core: .github#7

! Failed to restore: Cache service responded with 400
qualify-ci / build-core / build-core: .github#25

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / visual-test: .github#2

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0tX8yawAAAADkHNWlo52dTaRxUnfBWopgUEhYMzFFREdFMDYxOQBFZGdl
qualify-ci / visual-test: .github#9

! Failed to restore: Cache service responded with 400
qualify-ci / visual-test: .github#49

Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0-2 Release · 52318855821
Triggered via workflow_dispatch about 1 hour ago

JOBS
✓ identity in 1m39s (ID 161808113955)
✓ build in 42s (ID 161809190486)
X exercise-legs (macos-latest, wheel) in 15m2s (ID 161809679198)
✓ qualify-prepare in 27s (ID 161809679240)
X exercise-legs (macos-latest, sdist) in 15m2s (ID 161809679330)
✓ exercise-legs (ubuntu-latest, wheel) in 1m10s (ID 161809679493)
✓ exercise-legs (ubuntu-latest, sdist) in 53s (ID 161809679507)
- stash in 0s (ID 161809681642)
✓ qualify-ci / prepare in 24s (ID 161810032353)
- qualify-ci / release-core-floor-smoke (ID 161810035966)
- qualify-ci / docs-build (ID 161810036330)
✓ qualify-ci / build-core / build-core in 9m15s (ID 161810354150)
✓ qualify-ci / perf-floors in 11m19s (ID 161816065027)
✓ qualify-ci / lint in 7m58s (ID 161816065042)
✓ qualify-ci / ace-page-group-isolation in 1m26s (ID 161816065045)
✓ qualify-ci / visual-test in 25m14s (ID 161816065056)
✓ qualify-ci / tutorial-tests in 1m8s (ID 161816065122)
✓ qualify-ci / test (3.13) in 1h20m33s (ID 161816066041)
* qualify-ci / test (3.12) (ID 161816066105)
  * Run tests (coverage leg)
* qualify-ci / test (3.14) (ID 161816066115)
  * Run tests
- qualify-ci / test-shard in 0s (ID 161816067693)
X exercise in 12s (ID 161818848062)
  X Merge the legs into one exercise observation

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
build: .github#4

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0THcyawAAAADUCpVJMwbaSKnc2oA7hiO+Q08xRURHRTE3MTYARWRnZQ==
build: .github#7

! Failed to restore: Cache service responded with 400
build: .github#24

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-prepare: .github#9

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, wheel): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, sdist): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / prepare: .github#10

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / build-core / build-core: .github#5

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0xHkyawAAAAB1LhA16FqMQ4N5vCludTqHU1RCRURHRTAzMDcARWRnZQ==
qualify-ci / build-core / build-core: .github#7

! Failed to restore: Cache service responded with 400
qualify-ci / build-core / build-core: .github#25

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / visual-test: .github#2

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0tX8yawAAAADkHNWlo52dTaRxUnfBWopgUEhYMzFFREdFMDYxOQBFZGdl
qualify-ci / visual-test: .github#9

! Failed to restore: Cache service responded with 400
qualify-ci / visual-test: .github#49

Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0-2 Release · 52318855821
Triggered via workflow_dispatch about 1 hour ago

JOBS
✓ identity in 1m39s (ID 161808113955)
✓ build in 42s (ID 161809190486)
X exercise-legs (macos-latest, wheel) in 15m2s (ID 161809679198)
✓ qualify-prepare in 27s (ID 161809679240)
X exercise-legs (macos-latest, sdist) in 15m2s (ID 161809679330)
✓ exercise-legs (ubuntu-latest, wheel) in 1m10s (ID 161809679493)
✓ exercise-legs (ubuntu-latest, sdist) in 53s (ID 161809679507)
- stash in 0s (ID 161809681642)
✓ qualify-ci / prepare in 24s (ID 161810032353)
- qualify-ci / release-core-floor-smoke (ID 161810035966)
- qualify-ci / docs-build (ID 161810036330)
✓ qualify-ci / build-core / build-core in 9m15s (ID 161810354150)
✓ qualify-ci / perf-floors in 11m19s (ID 161816065027)
✓ qualify-ci / lint in 7m58s (ID 161816065042)
✓ qualify-ci / ace-page-group-isolation in 1m26s (ID 161816065045)
✓ qualify-ci / visual-test in 25m14s (ID 161816065056)
✓ qualify-ci / tutorial-tests in 1m8s (ID 161816065122)
✓ qualify-ci / test (3.13) in 1h20m33s (ID 161816066041)
* qualify-ci / test (3.12) (ID 161816066105)
  * Run tests (coverage leg)
* qualify-ci / test (3.14) (ID 161816066115)
  * Run tests
- qualify-ci / test-shard in 0s (ID 161816067693)
X exercise in 12s (ID 161818848062)
  X Merge the legs into one exercise observation

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
build: .github#4

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0THcyawAAAADUCpVJMwbaSKnc2oA7hiO+Q08xRURHRTE3MTYARWRnZQ==
build: .github#7

! Failed to restore: Cache service responded with 400
build: .github#24

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-prepare: .github#9

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, wheel): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, sdist): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / prepare: .github#10

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / build-core / build-core: .github#5

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0xHkyawAAAAB1LhA16FqMQ4N5vCludTqHU1RCRURHRTAzMDcARWRnZQ==
qualify-ci / build-core / build-core: .github#7

! Failed to restore: Cache service responded with 400
qualify-ci / build-core / build-core: .github#25

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / visual-test: .github#2

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0tX8yawAAAADkHNWlo52dTaRxUnfBWopgUEhYMzFFREdFMDYxOQBFZGdl
qualify-ci / visual-test: .github#9

! Failed to restore: Cache service responded with 400
qualify-ci / visual-test: .github#49

Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0-2 Release · 52318855821
Triggered via workflow_dispatch about 1 hour ago

JOBS
✓ identity in 1m39s (ID 161808113955)
✓ build in 42s (ID 161809190486)
X exercise-legs (macos-latest, wheel) in 15m2s (ID 161809679198)
✓ qualify-prepare in 27s (ID 161809679240)
X exercise-legs (macos-latest, sdist) in 15m2s (ID 161809679330)
✓ exercise-legs (ubuntu-latest, wheel) in 1m10s (ID 161809679493)
✓ exercise-legs (ubuntu-latest, sdist) in 53s (ID 161809679507)
- stash in 0s (ID 161809681642)
✓ qualify-ci / prepare in 24s (ID 161810032353)
- qualify-ci / release-core-floor-smoke (ID 161810035966)
- qualify-ci / docs-build (ID 161810036330)
✓ qualify-ci / build-core / build-core in 9m15s (ID 161810354150)
✓ qualify-ci / perf-floors in 11m19s (ID 161816065027)
✓ qualify-ci / lint in 7m58s (ID 161816065042)
✓ qualify-ci / ace-page-group-isolation in 1m26s (ID 161816065045)
✓ qualify-ci / visual-test in 25m14s (ID 161816065056)
✓ qualify-ci / tutorial-tests in 1m8s (ID 161816065122)
✓ qualify-ci / test (3.13) in 1h20m33s (ID 161816066041)
* qualify-ci / test (3.12) (ID 161816066105)
  * Run tests (coverage leg)
* qualify-ci / test (3.14) (ID 161816066115)
  * Run tests
- qualify-ci / test-shard in 0s (ID 161816067693)
X exercise in 12s (ID 161818848062)
  X Merge the legs into one exercise observation

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
build: .github#4

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0THcyawAAAADUCpVJMwbaSKnc2oA7hiO+Q08xRURHRTE3MTYARWRnZQ==
build: .github#7

! Failed to restore: Cache service responded with 400
build: .github#24

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-prepare: .github#9

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, wheel): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, sdist): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / prepare: .github#10

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / build-core / build-core: .github#5

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0xHkyawAAAAB1LhA16FqMQ4N5vCludTqHU1RCRURHRTAzMDcARWRnZQ==
qualify-ci / build-core / build-core: .github#7

! Failed to restore: Cache service responded with 400
qualify-ci / build-core / build-core: .github#25

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / visual-test: .github#2

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0tX8yawAAAADkHNWlo52dTaRxUnfBWopgUEhYMzFFREdFMDYxOQBFZGdl
qualify-ci / visual-test: .github#9

! Failed to restore: Cache service responded with 400
qualify-ci / visual-test: .github#49

Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0-2 Release · 52318855821
Triggered via workflow_dispatch about 1 hour ago

JOBS
✓ identity in 1m39s (ID 161808113955)
✓ build in 42s (ID 161809190486)
X exercise-legs (macos-latest, wheel) in 15m2s (ID 161809679198)
✓ qualify-prepare in 27s (ID 161809679240)
X exercise-legs (macos-latest, sdist) in 15m2s (ID 161809679330)
✓ exercise-legs (ubuntu-latest, wheel) in 1m10s (ID 161809679493)
✓ exercise-legs (ubuntu-latest, sdist) in 53s (ID 161809679507)
- stash in 0s (ID 161809681642)
✓ qualify-ci / prepare in 24s (ID 161810032353)
- qualify-ci / release-core-floor-smoke (ID 161810035966)
- qualify-ci / docs-build (ID 161810036330)
✓ qualify-ci / build-core / build-core in 9m15s (ID 161810354150)
✓ qualify-ci / perf-floors in 11m19s (ID 161816065027)
✓ qualify-ci / lint in 7m58s (ID 161816065042)
✓ qualify-ci / ace-page-group-isolation in 1m26s (ID 161816065045)
✓ qualify-ci / visual-test in 25m14s (ID 161816065056)
✓ qualify-ci / tutorial-tests in 1m8s (ID 161816065122)
✓ qualify-ci / test (3.13) in 1h20m33s (ID 161816066041)
* qualify-ci / test (3.12) (ID 161816066105)
  * Run tests (coverage leg)
* qualify-ci / test (3.14) (ID 161816066115)
  * Run tests
- qualify-ci / test-shard in 0s (ID 161816067693)
X exercise in 12s (ID 161818848062)
  X Merge the legs into one exercise observation

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
build: .github#4

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0THcyawAAAADUCpVJMwbaSKnc2oA7hiO+Q08xRURHRTE3MTYARWRnZQ==
build: .github#7

! Failed to restore: Cache service responded with 400
build: .github#24

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-prepare: .github#9

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, wheel): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, sdist): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / prepare: .github#10

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / build-core / build-core: .github#5

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0xHkyawAAAAB1LhA16FqMQ4N5vCludTqHU1RCRURHRTAzMDcARWRnZQ==
qualify-ci / build-core / build-core: .github#7

! Failed to restore: Cache service responded with 400
qualify-ci / build-core / build-core: .github#25

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / visual-test: .github#2

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0tX8yawAAAADkHNWlo52dTaRxUnfBWopgUEhYMzFFREdFMDYxOQBFZGdl
qualify-ci / visual-test: .github#9

! Failed to restore: Cache service responded with 400
qualify-ci / visual-test: .github#49

Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0-2 Release · 52318855821
Triggered via workflow_dispatch about 1 hour ago

JOBS
✓ identity in 1m39s (ID 161808113955)
✓ build in 42s (ID 161809190486)
X exercise-legs (macos-latest, wheel) in 15m2s (ID 161809679198)
✓ qualify-prepare in 27s (ID 161809679240)
X exercise-legs (macos-latest, sdist) in 15m2s (ID 161809679330)
✓ exercise-legs (ubuntu-latest, wheel) in 1m10s (ID 161809679493)
✓ exercise-legs (ubuntu-latest, sdist) in 53s (ID 161809679507)
- stash in 0s (ID 161809681642)
✓ qualify-ci / prepare in 24s (ID 161810032353)
- qualify-ci / release-core-floor-smoke (ID 161810035966)
- qualify-ci / docs-build (ID 161810036330)
✓ qualify-ci / build-core / build-core in 9m15s (ID 161810354150)
✓ qualify-ci / perf-floors in 11m19s (ID 161816065027)
✓ qualify-ci / lint in 7m58s (ID 161816065042)
✓ qualify-ci / ace-page-group-isolation in 1m26s (ID 161816065045)
✓ qualify-ci / visual-test in 25m14s (ID 161816065056)
✓ qualify-ci / tutorial-tests in 1m8s (ID 161816065122)
✓ qualify-ci / test (3.13) in 1h20m33s (ID 161816066041)
* qualify-ci / test (3.12) (ID 161816066105)
  * Run tests (coverage leg)
* qualify-ci / test (3.14) (ID 161816066115)
  * Run tests
- qualify-ci / test-shard in 0s (ID 161816067693)
X exercise in 12s (ID 161818848062)
  X Merge the legs into one exercise observation

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
build: .github#4

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0THcyawAAAADUCpVJMwbaSKnc2oA7hiO+Q08xRURHRTE3MTYARWRnZQ==
build: .github#7

! Failed to restore: Cache service responded with 400
build: .github#24

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-prepare: .github#9

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, wheel): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, sdist): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / prepare: .github#10

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / build-core / build-core: .github#5

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0xHkyawAAAAB1LhA16FqMQ4N5vCludTqHU1RCRURHRTAzMDcARWRnZQ==
qualify-ci / build-core / build-core: .github#7

! Failed to restore: Cache service responded with 400
qualify-ci / build-core / build-core: .github#25

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / visual-test: .github#2

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0tX8yawAAAADkHNWlo52dTaRxUnfBWopgUEhYMzFFREdFMDYxOQBFZGdl
qualify-ci / visual-test: .github#9

! Failed to restore: Cache service responded with 400
qualify-ci / visual-test: .github#49

Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0-2 Release · 52318855821
Triggered via workflow_dispatch about 1 hour ago

JOBS
✓ identity in 1m39s (ID 161808113955)
✓ build in 42s (ID 161809190486)
X exercise-legs (macos-latest, wheel) in 15m2s (ID 161809679198)
✓ qualify-prepare in 27s (ID 161809679240)
X exercise-legs (macos-latest, sdist) in 15m2s (ID 161809679330)
✓ exercise-legs (ubuntu-latest, wheel) in 1m10s (ID 161809679493)
✓ exercise-legs (ubuntu-latest, sdist) in 53s (ID 161809679507)
- stash in 0s (ID 161809681642)
✓ qualify-ci / prepare in 24s (ID 161810032353)
- qualify-ci / release-core-floor-smoke (ID 161810035966)
- qualify-ci / docs-build (ID 161810036330)
✓ qualify-ci / build-core / build-core in 9m15s (ID 161810354150)
✓ qualify-ci / perf-floors in 11m19s (ID 161816065027)
✓ qualify-ci / lint in 7m58s (ID 161816065042)
✓ qualify-ci / ace-page-group-isolation in 1m26s (ID 161816065045)
✓ qualify-ci / visual-test in 25m14s (ID 161816065056)
✓ qualify-ci / tutorial-tests in 1m8s (ID 161816065122)
✓ qualify-ci / test (3.13) in 1h20m33s (ID 161816066041)
* qualify-ci / test (3.12) (ID 161816066105)
  * Run tests (coverage leg)
* qualify-ci / test (3.14) (ID 161816066115)
  * Run tests
- qualify-ci / test-shard in 0s (ID 161816067693)
X exercise in 12s (ID 161818848062)
  X Merge the legs into one exercise observation

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
build: .github#4

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0THcyawAAAADUCpVJMwbaSKnc2oA7hiO+Q08xRURHRTE3MTYARWRnZQ==
build: .github#7

! Failed to restore: Cache service responded with 400
build: .github#24

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-prepare: .github#9

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, wheel): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, sdist): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / prepare: .github#10

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / build-core / build-core: .github#5

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0xHkyawAAAAB1LhA16FqMQ4N5vCludTqHU1RCRURHRTAzMDcARWRnZQ==
qualify-ci / build-core / build-core: .github#7

! Failed to restore: Cache service responded with 400
qualify-ci / build-core / build-core: .github#25

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / visual-test: .github#2

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0tX8yawAAAADkHNWlo52dTaRxUnfBWopgUEhYMzFFREdFMDYxOQBFZGdl
qualify-ci / visual-test: .github#9

! Failed to restore: Cache service responded with 400
qualify-ci / visual-test: .github#49

Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0-2 Release · 52318855821
Triggered via workflow_dispatch about 1 hour ago

JOBS
✓ identity in 1m39s (ID 161808113955)
✓ build in 42s (ID 161809190486)
X exercise-legs (macos-latest, wheel) in 15m2s (ID 161809679198)
✓ qualify-prepare in 27s (ID 161809679240)
X exercise-legs (macos-latest, sdist) in 15m2s (ID 161809679330)
✓ exercise-legs (ubuntu-latest, wheel) in 1m10s (ID 161809679493)
✓ exercise-legs (ubuntu-latest, sdist) in 53s (ID 161809679507)
- stash in 0s (ID 161809681642)
✓ qualify-ci / prepare in 24s (ID 161810032353)
- qualify-ci / release-core-floor-smoke (ID 161810035966)
- qualify-ci / docs-build (ID 161810036330)
✓ qualify-ci / build-core / build-core in 9m15s (ID 161810354150)
✓ qualify-ci / perf-floors in 11m19s (ID 161816065027)
✓ qualify-ci / lint in 7m58s (ID 161816065042)
✓ qualify-ci / ace-page-group-isolation in 1m26s (ID 161816065045)
✓ qualify-ci / visual-test in 25m14s (ID 161816065056)
✓ qualify-ci / tutorial-tests in 1m8s (ID 161816065122)
✓ qualify-ci / test (3.13) in 1h20m33s (ID 161816066041)
* qualify-ci / test (3.12) (ID 161816066105)
  * Run tests (coverage leg)
* qualify-ci / test (3.14) (ID 161816066115)
  * Run tests
- qualify-ci / test-shard in 0s (ID 161816067693)
X exercise in 12s (ID 161818848062)
  X Merge the legs into one exercise observation

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
build: .github#4

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0THcyawAAAADUCpVJMwbaSKnc2oA7hiO+Q08xRURHRTE3MTYARWRnZQ==
build: .github#7

! Failed to restore: Cache service responded with 400
build: .github#24

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-prepare: .github#9

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, wheel): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, sdist): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / prepare: .github#10

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / build-core / build-core: .github#5

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0xHkyawAAAAB1LhA16FqMQ4N5vCludTqHU1RCRURHRTAzMDcARWRnZQ==
qualify-ci / build-core / build-core: .github#7

! Failed to restore: Cache service responded with 400
qualify-ci / build-core / build-core: .github#25

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / visual-test: .github#2

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0tX8yawAAAADkHNWlo52dTaRxUnfBWopgUEhYMzFFREdFMDYxOQBFZGdl
qualify-ci / visual-test: .github#9

! Failed to restore: Cache service responded with 400
qualify-ci / visual-test: .github#49

Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0-2 Release · 52318855821
Triggered via workflow_dispatch about 1 hour ago

JOBS
✓ identity in 1m39s (ID 161808113955)
✓ build in 42s (ID 161809190486)
X exercise-legs (macos-latest, wheel) in 15m2s (ID 161809679198)
✓ qualify-prepare in 27s (ID 161809679240)
X exercise-legs (macos-latest, sdist) in 15m2s (ID 161809679330)
✓ exercise-legs (ubuntu-latest, wheel) in 1m10s (ID 161809679493)
✓ exercise-legs (ubuntu-latest, sdist) in 53s (ID 161809679507)
- stash in 0s (ID 161809681642)
✓ qualify-ci / prepare in 24s (ID 161810032353)
- qualify-ci / release-core-floor-smoke (ID 161810035966)
- qualify-ci / docs-build (ID 161810036330)
✓ qualify-ci / build-core / build-core in 9m15s (ID 161810354150)
✓ qualify-ci / perf-floors in 11m19s (ID 161816065027)
✓ qualify-ci / lint in 7m58s (ID 161816065042)
✓ qualify-ci / ace-page-group-isolation in 1m26s (ID 161816065045)
✓ qualify-ci / visual-test in 25m14s (ID 161816065056)
✓ qualify-ci / tutorial-tests in 1m8s (ID 161816065122)
✓ qualify-ci / test (3.13) in 1h20m33s (ID 161816066041)
* qualify-ci / test (3.12) (ID 161816066105)
  * Run tests (coverage leg)
* qualify-ci / test (3.14) (ID 161816066115)
  * Run tests
- qualify-ci / test-shard in 0s (ID 161816067693)
X exercise in 12s (ID 161818848062)
  X Merge the legs into one exercise observation

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
build: .github#4

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0THcyawAAAADUCpVJMwbaSKnc2oA7hiO+Q08xRURHRTE3MTYARWRnZQ==
build: .github#7

! Failed to restore: Cache service responded with 400
build: .github#24

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-prepare: .github#9

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, wheel): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, sdist): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / prepare: .github#10

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / build-core / build-core: .github#5

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0xHkyawAAAAB1LhA16FqMQ4N5vCludTqHU1RCRURHRTAzMDcARWRnZQ==
qualify-ci / build-core / build-core: .github#7

! Failed to restore: Cache service responded with 400
qualify-ci / build-core / build-core: .github#25

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / visual-test: .github#2

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0tX8yawAAAADkHNWlo52dTaRxUnfBWopgUEhYMzFFREdFMDYxOQBFZGdl
qualify-ci / visual-test: .github#9

! Failed to restore: Cache service responded with 400
qualify-ci / visual-test: .github#49

Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0-2 Release · 52318855821
Triggered via workflow_dispatch about 1 hour ago

JOBS
✓ identity in 1m39s (ID 161808113955)
✓ build in 42s (ID 161809190486)
X exercise-legs (macos-latest, wheel) in 15m2s (ID 161809679198)
✓ qualify-prepare in 27s (ID 161809679240)
X exercise-legs (macos-latest, sdist) in 15m2s (ID 161809679330)
✓ exercise-legs (ubuntu-latest, wheel) in 1m10s (ID 161809679493)
✓ exercise-legs (ubuntu-latest, sdist) in 53s (ID 161809679507)
- stash in 0s (ID 161809681642)
✓ qualify-ci / prepare in 24s (ID 161810032353)
- qualify-ci / release-core-floor-smoke (ID 161810035966)
- qualify-ci / docs-build (ID 161810036330)
✓ qualify-ci / build-core / build-core in 9m15s (ID 161810354150)
✓ qualify-ci / perf-floors in 11m19s (ID 161816065027)
✓ qualify-ci / lint in 7m58s (ID 161816065042)
✓ qualify-ci / ace-page-group-isolation in 1m26s (ID 161816065045)
✓ qualify-ci / visual-test in 25m14s (ID 161816065056)
✓ qualify-ci / tutorial-tests in 1m8s (ID 161816065122)
✓ qualify-ci / test (3.13) in 1h20m33s (ID 161816066041)
* qualify-ci / test (3.12) (ID 161816066105)
  * Run tests (coverage leg)
* qualify-ci / test (3.14) (ID 161816066115)
  * Run tests
- qualify-ci / test-shard in 0s (ID 161816067693)
X exercise in 12s (ID 161818848062)
  X Merge the legs into one exercise observation

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
build: .github#4

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0THcyawAAAADUCpVJMwbaSKnc2oA7hiO+Q08xRURHRTE3MTYARWRnZQ==
build: .github#7

! Failed to restore: Cache service responded with 400
build: .github#24

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-prepare: .github#9

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, wheel): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, sdist): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / prepare: .github#10

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / build-core / build-core: .github#5

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0xHkyawAAAAB1LhA16FqMQ4N5vCludTqHU1RCRURHRTAzMDcARWRnZQ==
qualify-ci / build-core / build-core: .github#7

! Failed to restore: Cache service responded with 400
qualify-ci / build-core / build-core: .github#25

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / visual-test: .github#2

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0tX8yawAAAADkHNWlo52dTaRxUnfBWopgUEhYMzFFREdFMDYxOQBFZGdl
qualify-ci / visual-test: .github#9

! Failed to restore: Cache service responded with 400
qualify-ci / visual-test: .github#49

Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0-2 Release · 52318855821
Triggered via workflow_dispatch about 1 hour ago

JOBS
✓ identity in 1m39s (ID 161808113955)
✓ build in 42s (ID 161809190486)
X exercise-legs (macos-latest, wheel) in 15m2s (ID 161809679198)
✓ qualify-prepare in 27s (ID 161809679240)
X exercise-legs (macos-latest, sdist) in 15m2s (ID 161809679330)
✓ exercise-legs (ubuntu-latest, wheel) in 1m10s (ID 161809679493)
✓ exercise-legs (ubuntu-latest, sdist) in 53s (ID 161809679507)
- stash in 0s (ID 161809681642)
✓ qualify-ci / prepare in 24s (ID 161810032353)
- qualify-ci / release-core-floor-smoke (ID 161810035966)
- qualify-ci / docs-build (ID 161810036330)
✓ qualify-ci / build-core / build-core in 9m15s (ID 161810354150)
✓ qualify-ci / perf-floors in 11m19s (ID 161816065027)
✓ qualify-ci / lint in 7m58s (ID 161816065042)
✓ qualify-ci / ace-page-group-isolation in 1m26s (ID 161816065045)
✓ qualify-ci / visual-test in 25m14s (ID 161816065056)
✓ qualify-ci / tutorial-tests in 1m8s (ID 161816065122)
✓ qualify-ci / test (3.13) in 1h20m33s (ID 161816066041)
* qualify-ci / test (3.12) (ID 161816066105)
  * Run tests (coverage leg)
* qualify-ci / test (3.14) (ID 161816066115)
  * Run tests
- qualify-ci / test-shard in 0s (ID 161816067693)
X exercise in 12s (ID 161818848062)
  X Merge the legs into one exercise observation

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
build: .github#4

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0THcyawAAAADUCpVJMwbaSKnc2oA7hiO+Q08xRURHRTE3MTYARWRnZQ==
build: .github#7

! Failed to restore: Cache service responded with 400
build: .github#24

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-prepare: .github#9

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, wheel): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, sdist): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / prepare: .github#10

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / build-core / build-core: .github#5

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0xHkyawAAAAB1LhA16FqMQ4N5vCludTqHU1RCRURHRTAzMDcARWRnZQ==
qualify-ci / build-core / build-core: .github#7

! Failed to restore: Cache service responded with 400
qualify-ci / build-core / build-core: .github#25

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / visual-test: .github#2

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0tX8yawAAAADkHNWlo52dTaRxUnfBWopgUEhYMzFFREdFMDYxOQBFZGdl
qualify-ci / visual-test: .github#9

! Failed to restore: Cache service responded with 400
qualify-ci / visual-test: .github#49

Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0-2 Release · 52318855821
Triggered via workflow_dispatch about 1 hour ago

JOBS
✓ identity in 1m39s (ID 161808113955)
✓ build in 42s (ID 161809190486)
X exercise-legs (macos-latest, wheel) in 15m2s (ID 161809679198)
✓ qualify-prepare in 27s (ID 161809679240)
X exercise-legs (macos-latest, sdist) in 15m2s (ID 161809679330)
✓ exercise-legs (ubuntu-latest, wheel) in 1m10s (ID 161809679493)
✓ exercise-legs (ubuntu-latest, sdist) in 53s (ID 161809679507)
- stash in 0s (ID 161809681642)
✓ qualify-ci / prepare in 24s (ID 161810032353)
- qualify-ci / release-core-floor-smoke (ID 161810035966)
- qualify-ci / docs-build (ID 161810036330)
✓ qualify-ci / build-core / build-core in 9m15s (ID 161810354150)
✓ qualify-ci / perf-floors in 11m19s (ID 161816065027)
✓ qualify-ci / lint in 7m58s (ID 161816065042)
✓ qualify-ci / ace-page-group-isolation in 1m26s (ID 161816065045)
✓ qualify-ci / visual-test in 25m14s (ID 161816065056)
✓ qualify-ci / tutorial-tests in 1m8s (ID 161816065122)
✓ qualify-ci / test (3.13) in 1h20m33s (ID 161816066041)
* qualify-ci / test (3.12) (ID 161816066105)
  * Run tests (coverage leg)
* qualify-ci / test (3.14) (ID 161816066115)
  * Run tests
- qualify-ci / test-shard in 0s (ID 161816067693)
X exercise in 12s (ID 161818848062)
  X Merge the legs into one exercise observation

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
build: .github#4

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0THcyawAAAADUCpVJMwbaSKnc2oA7hiO+Q08xRURHRTE3MTYARWRnZQ==
build: .github#7

! Failed to restore: Cache service responded with 400
build: .github#24

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-prepare: .github#9

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, wheel): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, sdist): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / prepare: .github#10

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / build-core / build-core: .github#5

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0xHkyawAAAAB1LhA16FqMQ4N5vCludTqHU1RCRURHRTAzMDcARWRnZQ==
qualify-ci / build-core / build-core: .github#7

! Failed to restore: Cache service responded with 400
qualify-ci / build-core / build-core: .github#25

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / visual-test: .github#2

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0tX8yawAAAADkHNWlo52dTaRxUnfBWopgUEhYMzFFREdFMDYxOQBFZGdl
qualify-ci / visual-test: .github#9

! Failed to restore: Cache service responded with 400
qualify-ci / visual-test: .github#49

Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0-2 Release · 52318855821
Triggered via workflow_dispatch about 1 hour ago

JOBS
✓ identity in 1m39s (ID 161808113955)
✓ build in 42s (ID 161809190486)
X exercise-legs (macos-latest, wheel) in 15m2s (ID 161809679198)
✓ qualify-prepare in 27s (ID 161809679240)
X exercise-legs (macos-latest, sdist) in 15m2s (ID 161809679330)
✓ exercise-legs (ubuntu-latest, wheel) in 1m10s (ID 161809679493)
✓ exercise-legs (ubuntu-latest, sdist) in 53s (ID 161809679507)
- stash in 0s (ID 161809681642)
✓ qualify-ci / prepare in 24s (ID 161810032353)
- qualify-ci / release-core-floor-smoke (ID 161810035966)
- qualify-ci / docs-build (ID 161810036330)
✓ qualify-ci / build-core / build-core in 9m15s (ID 161810354150)
✓ qualify-ci / perf-floors in 11m19s (ID 161816065027)
✓ qualify-ci / lint in 7m58s (ID 161816065042)
✓ qualify-ci / ace-page-group-isolation in 1m26s (ID 161816065045)
✓ qualify-ci / visual-test in 25m14s (ID 161816065056)
✓ qualify-ci / tutorial-tests in 1m8s (ID 161816065122)
✓ qualify-ci / test (3.13) in 1h20m33s (ID 161816066041)
* qualify-ci / test (3.12) (ID 161816066105)
  * Run tests (coverage leg)
* qualify-ci / test (3.14) (ID 161816066115)
  * Run tests
- qualify-ci / test-shard in 0s (ID 161816067693)
X exercise in 12s (ID 161818848062)
  X Merge the legs into one exercise observation

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
build: .github#4

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0THcyawAAAADUCpVJMwbaSKnc2oA7hiO+Q08xRURHRTE3MTYARWRnZQ==
build: .github#7

! Failed to restore: Cache service responded with 400
build: .github#24

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-prepare: .github#9

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, wheel): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, sdist): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / prepare: .github#10

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / build-core / build-core: .github#5

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0xHkyawAAAAB1LhA16FqMQ4N5vCludTqHU1RCRURHRTAzMDcARWRnZQ==
qualify-ci / build-core / build-core: .github#7

! Failed to restore: Cache service responded with 400
qualify-ci / build-core / build-core: .github#25

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / visual-test: .github#2

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0tX8yawAAAADkHNWlo52dTaRxUnfBWopgUEhYMzFFREdFMDYxOQBFZGdl
qualify-ci / visual-test: .github#9

! Failed to restore: Cache service responded with 400
qualify-ci / visual-test: .github#49

Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0-2 Release · 52318855821
Triggered via workflow_dispatch about 1 hour ago

JOBS
✓ identity in 1m39s (ID 161808113955)
✓ build in 42s (ID 161809190486)
X exercise-legs (macos-latest, wheel) in 15m2s (ID 161809679198)
✓ qualify-prepare in 27s (ID 161809679240)
X exercise-legs (macos-latest, sdist) in 15m2s (ID 161809679330)
✓ exercise-legs (ubuntu-latest, wheel) in 1m10s (ID 161809679493)
✓ exercise-legs (ubuntu-latest, sdist) in 53s (ID 161809679507)
- stash in 0s (ID 161809681642)
✓ qualify-ci / prepare in 24s (ID 161810032353)
- qualify-ci / release-core-floor-smoke (ID 161810035966)
- qualify-ci / docs-build (ID 161810036330)
✓ qualify-ci / build-core / build-core in 9m15s (ID 161810354150)
✓ qualify-ci / perf-floors in 11m19s (ID 161816065027)
✓ qualify-ci / lint in 7m58s (ID 161816065042)
✓ qualify-ci / ace-page-group-isolation in 1m26s (ID 161816065045)
✓ qualify-ci / visual-test in 25m14s (ID 161816065056)
✓ qualify-ci / tutorial-tests in 1m8s (ID 161816065122)
✓ qualify-ci / test (3.13) in 1h20m33s (ID 161816066041)
* qualify-ci / test (3.12) (ID 161816066105)
  * Run tests (coverage leg)
✓ qualify-ci / test (3.14) in 1h33m33s (ID 161816066115)
- qualify-ci / test-shard in 0s (ID 161816067693)
X exercise in 12s (ID 161818848062)
  X Merge the legs into one exercise observation

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
build: .github#4

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0THcyawAAAADUCpVJMwbaSKnc2oA7hiO+Q08xRURHRTE3MTYARWRnZQ==
build: .github#7

! Failed to restore: Cache service responded with 400
build: .github#24

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-prepare: .github#9

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, wheel): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, sdist): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / prepare: .github#10

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / build-core / build-core: .github#5

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0xHkyawAAAAB1LhA16FqMQ4N5vCludTqHU1RCRURHRTAzMDcARWRnZQ==
qualify-ci / build-core / build-core: .github#7

! Failed to restore: Cache service responded with 400
qualify-ci / build-core / build-core: .github#25

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / visual-test: .github#2

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0tX8yawAAAADkHNWlo52dTaRxUnfBWopgUEhYMzFFREdFMDYxOQBFZGdl
qualify-ci / visual-test: .github#9

! Failed to restore: Cache service responded with 400
qualify-ci / visual-test: .github#49

Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0-2 Release · 52318855821
Triggered via workflow_dispatch about 1 hour ago

JOBS
✓ identity in 1m39s (ID 161808113955)
✓ build in 42s (ID 161809190486)
X exercise-legs (macos-latest, wheel) in 15m2s (ID 161809679198)
✓ qualify-prepare in 27s (ID 161809679240)
X exercise-legs (macos-latest, sdist) in 15m2s (ID 161809679330)
✓ exercise-legs (ubuntu-latest, wheel) in 1m10s (ID 161809679493)
✓ exercise-legs (ubuntu-latest, sdist) in 53s (ID 161809679507)
- stash in 0s (ID 161809681642)
✓ qualify-ci / prepare in 24s (ID 161810032353)
- qualify-ci / release-core-floor-smoke (ID 161810035966)
- qualify-ci / docs-build (ID 161810036330)
✓ qualify-ci / build-core / build-core in 9m15s (ID 161810354150)
✓ qualify-ci / perf-floors in 11m19s (ID 161816065027)
✓ qualify-ci / lint in 7m58s (ID 161816065042)
✓ qualify-ci / ace-page-group-isolation in 1m26s (ID 161816065045)
✓ qualify-ci / visual-test in 25m14s (ID 161816065056)
✓ qualify-ci / tutorial-tests in 1m8s (ID 161816065122)
✓ qualify-ci / test (3.13) in 1h20m33s (ID 161816066041)
* qualify-ci / test (3.12) (ID 161816066105)
  * Run tests (coverage leg)
✓ qualify-ci / test (3.14) in 1h33m33s (ID 161816066115)
- qualify-ci / test-shard in 0s (ID 161816067693)
X exercise in 12s (ID 161818848062)
  X Merge the legs into one exercise observation

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
build: .github#4

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0THcyawAAAADUCpVJMwbaSKnc2oA7hiO+Q08xRURHRTE3MTYARWRnZQ==
build: .github#7

! Failed to restore: Cache service responded with 400
build: .github#24

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-prepare: .github#9

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, wheel): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, sdist): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / prepare: .github#10

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / build-core / build-core: .github#5

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0xHkyawAAAAB1LhA16FqMQ4N5vCludTqHU1RCRURHRTAzMDcARWRnZQ==
qualify-ci / build-core / build-core: .github#7

! Failed to restore: Cache service responded with 400
qualify-ci / build-core / build-core: .github#25

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / visual-test: .github#2

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0tX8yawAAAADkHNWlo52dTaRxUnfBWopgUEhYMzFFREdFMDYxOQBFZGdl
qualify-ci / visual-test: .github#9

! Failed to restore: Cache service responded with 400
qualify-ci / visual-test: .github#49

Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0-2 Release · 52318855821
Triggered via workflow_dispatch about 1 hour ago

JOBS
✓ identity in 1m39s (ID 161808113955)
✓ build in 42s (ID 161809190486)
X exercise-legs (macos-latest, wheel) in 15m2s (ID 161809679198)
✓ qualify-prepare in 27s (ID 161809679240)
X exercise-legs (macos-latest, sdist) in 15m2s (ID 161809679330)
✓ exercise-legs (ubuntu-latest, wheel) in 1m10s (ID 161809679493)
✓ exercise-legs (ubuntu-latest, sdist) in 53s (ID 161809679507)
- stash in 0s (ID 161809681642)
✓ qualify-ci / prepare in 24s (ID 161810032353)
- qualify-ci / release-core-floor-smoke (ID 161810035966)
- qualify-ci / docs-build (ID 161810036330)
✓ qualify-ci / build-core / build-core in 9m15s (ID 161810354150)
✓ qualify-ci / perf-floors in 11m19s (ID 161816065027)
✓ qualify-ci / lint in 7m58s (ID 161816065042)
✓ qualify-ci / ace-page-group-isolation in 1m26s (ID 161816065045)
✓ qualify-ci / visual-test in 25m14s (ID 161816065056)
✓ qualify-ci / tutorial-tests in 1m8s (ID 161816065122)
✓ qualify-ci / test (3.13) in 1h20m33s (ID 161816066041)
* qualify-ci / test (3.12) (ID 161816066105)
  * Run tests (coverage leg)
✓ qualify-ci / test (3.14) in 1h33m33s (ID 161816066115)
- qualify-ci / test-shard in 0s (ID 161816067693)
X exercise in 12s (ID 161818848062)
  X Merge the legs into one exercise observation

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
build: .github#4

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0THcyawAAAADUCpVJMwbaSKnc2oA7hiO+Q08xRURHRTE3MTYARWRnZQ==
build: .github#7

! Failed to restore: Cache service responded with 400
build: .github#24

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-prepare: .github#9

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, wheel): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, sdist): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / prepare: .github#10

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / build-core / build-core: .github#5

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0xHkyawAAAAB1LhA16FqMQ4N5vCludTqHU1RCRURHRTAzMDcARWRnZQ==
qualify-ci / build-core / build-core: .github#7

! Failed to restore: Cache service responded with 400
qualify-ci / build-core / build-core: .github#25

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / visual-test: .github#2

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0tX8yawAAAADkHNWlo52dTaRxUnfBWopgUEhYMzFFREdFMDYxOQBFZGdl
qualify-ci / visual-test: .github#9

! Failed to restore: Cache service responded with 400
qualify-ci / visual-test: .github#49

Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0-2 Release · 52318855821
Triggered via workflow_dispatch about 1 hour ago

JOBS
✓ identity in 1m39s (ID 161808113955)
✓ build in 42s (ID 161809190486)
X exercise-legs (macos-latest, wheel) in 15m2s (ID 161809679198)
✓ qualify-prepare in 27s (ID 161809679240)
X exercise-legs (macos-latest, sdist) in 15m2s (ID 161809679330)
✓ exercise-legs (ubuntu-latest, wheel) in 1m10s (ID 161809679493)
✓ exercise-legs (ubuntu-latest, sdist) in 53s (ID 161809679507)
- stash in 0s (ID 161809681642)
✓ qualify-ci / prepare in 24s (ID 161810032353)
- qualify-ci / release-core-floor-smoke (ID 161810035966)
- qualify-ci / docs-build (ID 161810036330)
✓ qualify-ci / build-core / build-core in 9m15s (ID 161810354150)
✓ qualify-ci / perf-floors in 11m19s (ID 161816065027)
✓ qualify-ci / lint in 7m58s (ID 161816065042)
✓ qualify-ci / ace-page-group-isolation in 1m26s (ID 161816065045)
✓ qualify-ci / visual-test in 25m14s (ID 161816065056)
✓ qualify-ci / tutorial-tests in 1m8s (ID 161816065122)
✓ qualify-ci / test (3.13) in 1h20m33s (ID 161816066041)
* qualify-ci / test (3.12) (ID 161816066105)
  * Run tests (coverage leg)
✓ qualify-ci / test (3.14) in 1h33m33s (ID 161816066115)
- qualify-ci / test-shard in 0s (ID 161816067693)
X exercise in 12s (ID 161818848062)
  X Merge the legs into one exercise observation

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
build: .github#4

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0THcyawAAAADUCpVJMwbaSKnc2oA7hiO+Q08xRURHRTE3MTYARWRnZQ==
build: .github#7

! Failed to restore: Cache service responded with 400
build: .github#24

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-prepare: .github#9

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, wheel): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, sdist): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / prepare: .github#10

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / build-core / build-core: .github#5

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0xHkyawAAAAB1LhA16FqMQ4N5vCludTqHU1RCRURHRTAzMDcARWRnZQ==
qualify-ci / build-core / build-core: .github#7

! Failed to restore: Cache service responded with 400
qualify-ci / build-core / build-core: .github#25

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / visual-test: .github#2

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0tX8yawAAAADkHNWlo52dTaRxUnfBWopgUEhYMzFFREdFMDYxOQBFZGdl
qualify-ci / visual-test: .github#9

! Failed to restore: Cache service responded with 400
qualify-ci / visual-test: .github#49

Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0-2 Release · 52318855821
Triggered via workflow_dispatch about 1 hour ago

JOBS
✓ identity in 1m39s (ID 161808113955)
✓ build in 42s (ID 161809190486)
X exercise-legs (macos-latest, wheel) in 15m2s (ID 161809679198)
✓ qualify-prepare in 27s (ID 161809679240)
X exercise-legs (macos-latest, sdist) in 15m2s (ID 161809679330)
✓ exercise-legs (ubuntu-latest, wheel) in 1m10s (ID 161809679493)
✓ exercise-legs (ubuntu-latest, sdist) in 53s (ID 161809679507)
- stash in 0s (ID 161809681642)
✓ qualify-ci / prepare in 24s (ID 161810032353)
- qualify-ci / release-core-floor-smoke (ID 161810035966)
- qualify-ci / docs-build (ID 161810036330)
✓ qualify-ci / build-core / build-core in 9m15s (ID 161810354150)
✓ qualify-ci / perf-floors in 11m19s (ID 161816065027)
✓ qualify-ci / lint in 7m58s (ID 161816065042)
✓ qualify-ci / ace-page-group-isolation in 1m26s (ID 161816065045)
✓ qualify-ci / visual-test in 25m14s (ID 161816065056)
✓ qualify-ci / tutorial-tests in 1m8s (ID 161816065122)
✓ qualify-ci / test (3.13) in 1h20m33s (ID 161816066041)
* qualify-ci / test (3.12) (ID 161816066105)
  * Run tests (coverage leg)
✓ qualify-ci / test (3.14) in 1h33m33s (ID 161816066115)
- qualify-ci / test-shard in 0s (ID 161816067693)
X exercise in 12s (ID 161818848062)
  X Merge the legs into one exercise observation

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
build: .github#4

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0THcyawAAAADUCpVJMwbaSKnc2oA7hiO+Q08xRURHRTE3MTYARWRnZQ==
build: .github#7

! Failed to restore: Cache service responded with 400
build: .github#24

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-prepare: .github#9

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, wheel): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, sdist): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / prepare: .github#10

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / build-core / build-core: .github#5

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0xHkyawAAAAB1LhA16FqMQ4N5vCludTqHU1RCRURHRTAzMDcARWRnZQ==
qualify-ci / build-core / build-core: .github#7

! Failed to restore: Cache service responded with 400
qualify-ci / build-core / build-core: .github#25

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / visual-test: .github#2

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0tX8yawAAAADkHNWlo52dTaRxUnfBWopgUEhYMzFFREdFMDYxOQBFZGdl
qualify-ci / visual-test: .github#9

! Failed to restore: Cache service responded with 400
qualify-ci / visual-test: .github#49

Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0-2 Release · 52318855821
Triggered via workflow_dispatch about 1 hour ago

JOBS
✓ identity in 1m39s (ID 161808113955)
✓ build in 42s (ID 161809190486)
X exercise-legs (macos-latest, wheel) in 15m2s (ID 161809679198)
✓ qualify-prepare in 27s (ID 161809679240)
X exercise-legs (macos-latest, sdist) in 15m2s (ID 161809679330)
✓ exercise-legs (ubuntu-latest, wheel) in 1m10s (ID 161809679493)
✓ exercise-legs (ubuntu-latest, sdist) in 53s (ID 161809679507)
- stash in 0s (ID 161809681642)
✓ qualify-ci / prepare in 24s (ID 161810032353)
- qualify-ci / release-core-floor-smoke (ID 161810035966)
- qualify-ci / docs-build (ID 161810036330)
✓ qualify-ci / build-core / build-core in 9m15s (ID 161810354150)
✓ qualify-ci / perf-floors in 11m19s (ID 161816065027)
✓ qualify-ci / lint in 7m58s (ID 161816065042)
✓ qualify-ci / ace-page-group-isolation in 1m26s (ID 161816065045)
✓ qualify-ci / visual-test in 25m14s (ID 161816065056)
✓ qualify-ci / tutorial-tests in 1m8s (ID 161816065122)
✓ qualify-ci / test (3.13) in 1h20m33s (ID 161816066041)
* qualify-ci / test (3.12) (ID 161816066105)
  * Run tests (coverage leg)
✓ qualify-ci / test (3.14) in 1h33m33s (ID 161816066115)
- qualify-ci / test-shard in 0s (ID 161816067693)
X exercise in 12s (ID 161818848062)
  X Merge the legs into one exercise observation

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
build: .github#4

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0THcyawAAAADUCpVJMwbaSKnc2oA7hiO+Q08xRURHRTE3MTYARWRnZQ==
build: .github#7

! Failed to restore: Cache service responded with 400
build: .github#24

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-prepare: .github#9

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, wheel): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, sdist): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / prepare: .github#10

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / build-core / build-core: .github#5

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0xHkyawAAAAB1LhA16FqMQ4N5vCludTqHU1RCRURHRTAzMDcARWRnZQ==
qualify-ci / build-core / build-core: .github#7

! Failed to restore: Cache service responded with 400
qualify-ci / build-core / build-core: .github#25

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / visual-test: .github#2

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0tX8yawAAAADkHNWlo52dTaRxUnfBWopgUEhYMzFFREdFMDYxOQBFZGdl
qualify-ci / visual-test: .github#9

! Failed to restore: Cache service responded with 400
qualify-ci / visual-test: .github#49

Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0-2 Release · 52318855821
Triggered via workflow_dispatch about 1 hour ago

JOBS
✓ identity in 1m39s (ID 161808113955)
✓ build in 42s (ID 161809190486)
X exercise-legs (macos-latest, wheel) in 15m2s (ID 161809679198)
✓ qualify-prepare in 27s (ID 161809679240)
X exercise-legs (macos-latest, sdist) in 15m2s (ID 161809679330)
✓ exercise-legs (ubuntu-latest, wheel) in 1m10s (ID 161809679493)
✓ exercise-legs (ubuntu-latest, sdist) in 53s (ID 161809679507)
- stash in 0s (ID 161809681642)
✓ qualify-ci / prepare in 24s (ID 161810032353)
- qualify-ci / release-core-floor-smoke (ID 161810035966)
- qualify-ci / docs-build (ID 161810036330)
✓ qualify-ci / build-core / build-core in 9m15s (ID 161810354150)
✓ qualify-ci / perf-floors in 11m19s (ID 161816065027)
✓ qualify-ci / lint in 7m58s (ID 161816065042)
✓ qualify-ci / ace-page-group-isolation in 1m26s (ID 161816065045)
✓ qualify-ci / visual-test in 25m14s (ID 161816065056)
✓ qualify-ci / tutorial-tests in 1m8s (ID 161816065122)
✓ qualify-ci / test (3.13) in 1h20m33s (ID 161816066041)
* qualify-ci / test (3.12) (ID 161816066105)
  * Run tests (coverage leg)
✓ qualify-ci / test (3.14) in 1h33m33s (ID 161816066115)
- qualify-ci / test-shard in 0s (ID 161816067693)
X exercise in 12s (ID 161818848062)
  X Merge the legs into one exercise observation

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
build: .github#4

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0THcyawAAAADUCpVJMwbaSKnc2oA7hiO+Q08xRURHRTE3MTYARWRnZQ==
build: .github#7

! Failed to restore: Cache service responded with 400
build: .github#24

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-prepare: .github#9

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, wheel): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, sdist): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / prepare: .github#10

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / build-core / build-core: .github#5

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0xHkyawAAAAB1LhA16FqMQ4N5vCludTqHU1RCRURHRTAzMDcARWRnZQ==
qualify-ci / build-core / build-core: .github#7

! Failed to restore: Cache service responded with 400
qualify-ci / build-core / build-core: .github#25

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / visual-test: .github#2

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0tX8yawAAAADkHNWlo52dTaRxUnfBWopgUEhYMzFFREdFMDYxOQBFZGdl
qualify-ci / visual-test: .github#9

! Failed to restore: Cache service responded with 400
qualify-ci / visual-test: .github#49

Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0-2 Release · 52318855821
Triggered via workflow_dispatch about 1 hour ago

JOBS
✓ identity in 1m39s (ID 161808113955)
✓ build in 42s (ID 161809190486)
X exercise-legs (macos-latest, wheel) in 15m2s (ID 161809679198)
✓ qualify-prepare in 27s (ID 161809679240)
X exercise-legs (macos-latest, sdist) in 15m2s (ID 161809679330)
✓ exercise-legs (ubuntu-latest, wheel) in 1m10s (ID 161809679493)
✓ exercise-legs (ubuntu-latest, sdist) in 53s (ID 161809679507)
- stash in 0s (ID 161809681642)
✓ qualify-ci / prepare in 24s (ID 161810032353)
- qualify-ci / release-core-floor-smoke (ID 161810035966)
- qualify-ci / docs-build (ID 161810036330)
✓ qualify-ci / build-core / build-core in 9m15s (ID 161810354150)
✓ qualify-ci / perf-floors in 11m19s (ID 161816065027)
✓ qualify-ci / lint in 7m58s (ID 161816065042)
✓ qualify-ci / ace-page-group-isolation in 1m26s (ID 161816065045)
✓ qualify-ci / visual-test in 25m14s (ID 161816065056)
✓ qualify-ci / tutorial-tests in 1m8s (ID 161816065122)
✓ qualify-ci / test (3.13) in 1h20m33s (ID 161816066041)
* qualify-ci / test (3.12) (ID 161816066105)
  * Run tests (coverage leg)
✓ qualify-ci / test (3.14) in 1h33m33s (ID 161816066115)
- qualify-ci / test-shard in 0s (ID 161816067693)
X exercise in 12s (ID 161818848062)
  X Merge the legs into one exercise observation

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
build: .github#4

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0THcyawAAAADUCpVJMwbaSKnc2oA7hiO+Q08xRURHRTE3MTYARWRnZQ==
build: .github#7

! Failed to restore: Cache service responded with 400
build: .github#24

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-prepare: .github#9

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, wheel): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, sdist): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / prepare: .github#10

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / build-core / build-core: .github#5

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0xHkyawAAAAB1LhA16FqMQ4N5vCludTqHU1RCRURHRTAzMDcARWRnZQ==
qualify-ci / build-core / build-core: .github#7

! Failed to restore: Cache service responded with 400
qualify-ci / build-core / build-core: .github#25

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / visual-test: .github#2

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0tX8yawAAAADkHNWlo52dTaRxUnfBWopgUEhYMzFFREdFMDYxOQBFZGdl
qualify-ci / visual-test: .github#9

! Failed to restore: Cache service responded with 400
qualify-ci / visual-test: .github#49

Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0-2 Release · 52318855821
Triggered via workflow_dispatch about 1 hour ago

JOBS
✓ identity in 1m39s (ID 161808113955)
✓ build in 42s (ID 161809190486)
X exercise-legs (macos-latest, wheel) in 15m2s (ID 161809679198)
✓ qualify-prepare in 27s (ID 161809679240)
X exercise-legs (macos-latest, sdist) in 15m2s (ID 161809679330)
✓ exercise-legs (ubuntu-latest, wheel) in 1m10s (ID 161809679493)
✓ exercise-legs (ubuntu-latest, sdist) in 53s (ID 161809679507)
- stash in 0s (ID 161809681642)
✓ qualify-ci / prepare in 24s (ID 161810032353)
- qualify-ci / release-core-floor-smoke (ID 161810035966)
- qualify-ci / docs-build (ID 161810036330)
✓ qualify-ci / build-core / build-core in 9m15s (ID 161810354150)
✓ qualify-ci / perf-floors in 11m19s (ID 161816065027)
✓ qualify-ci / lint in 7m58s (ID 161816065042)
✓ qualify-ci / ace-page-group-isolation in 1m26s (ID 161816065045)
✓ qualify-ci / visual-test in 25m14s (ID 161816065056)
✓ qualify-ci / tutorial-tests in 1m8s (ID 161816065122)
✓ qualify-ci / test (3.13) in 1h20m33s (ID 161816066041)
* qualify-ci / test (3.12) (ID 161816066105)
  * Run tests (coverage leg)
✓ qualify-ci / test (3.14) in 1h33m33s (ID 161816066115)
- qualify-ci / test-shard in 0s (ID 161816067693)
X exercise in 12s (ID 161818848062)
  X Merge the legs into one exercise observation

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
build: .github#4

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0THcyawAAAADUCpVJMwbaSKnc2oA7hiO+Q08xRURHRTE3MTYARWRnZQ==
build: .github#7

! Failed to restore: Cache service responded with 400
build: .github#24

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-prepare: .github#9

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, wheel): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, sdist): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / prepare: .github#10

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / build-core / build-core: .github#5

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0xHkyawAAAAB1LhA16FqMQ4N5vCludTqHU1RCRURHRTAzMDcARWRnZQ==
qualify-ci / build-core / build-core: .github#7

! Failed to restore: Cache service responded with 400
qualify-ci / build-core / build-core: .github#25

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / visual-test: .github#2

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0tX8yawAAAADkHNWlo52dTaRxUnfBWopgUEhYMzFFREdFMDYxOQBFZGdl
qualify-ci / visual-test: .github#9

! Failed to restore: Cache service responded with 400
qualify-ci / visual-test: .github#49

Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0-2 Release · 52318855821
Triggered via workflow_dispatch about 1 hour ago

JOBS
✓ identity in 1m39s (ID 161808113955)
✓ build in 42s (ID 161809190486)
X exercise-legs (macos-latest, wheel) in 15m2s (ID 161809679198)
✓ qualify-prepare in 27s (ID 161809679240)
X exercise-legs (macos-latest, sdist) in 15m2s (ID 161809679330)
✓ exercise-legs (ubuntu-latest, wheel) in 1m10s (ID 161809679493)
✓ exercise-legs (ubuntu-latest, sdist) in 53s (ID 161809679507)
- stash in 0s (ID 161809681642)
✓ qualify-ci / prepare in 24s (ID 161810032353)
- qualify-ci / release-core-floor-smoke (ID 161810035966)
- qualify-ci / docs-build (ID 161810036330)
✓ qualify-ci / build-core / build-core in 9m15s (ID 161810354150)
✓ qualify-ci / perf-floors in 11m19s (ID 161816065027)
✓ qualify-ci / lint in 7m58s (ID 161816065042)
✓ qualify-ci / ace-page-group-isolation in 1m26s (ID 161816065045)
✓ qualify-ci / visual-test in 25m14s (ID 161816065056)
✓ qualify-ci / tutorial-tests in 1m8s (ID 161816065122)
✓ qualify-ci / test (3.13) in 1h20m33s (ID 161816066041)
* qualify-ci / test (3.12) (ID 161816066105)
  * Run tests (coverage leg)
✓ qualify-ci / test (3.14) in 1h33m33s (ID 161816066115)
- qualify-ci / test-shard in 0s (ID 161816067693)
X exercise in 12s (ID 161818848062)
  X Merge the legs into one exercise observation

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
build: .github#4

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0THcyawAAAADUCpVJMwbaSKnc2oA7hiO+Q08xRURHRTE3MTYARWRnZQ==
build: .github#7

! Failed to restore: Cache service responded with 400
build: .github#24

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-prepare: .github#9

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, wheel): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, sdist): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / prepare: .github#10

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / build-core / build-core: .github#5

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0xHkyawAAAAB1LhA16FqMQ4N5vCludTqHU1RCRURHRTAzMDcARWRnZQ==
qualify-ci / build-core / build-core: .github#7

! Failed to restore: Cache service responded with 400
qualify-ci / build-core / build-core: .github#25

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / visual-test: .github#2

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0tX8yawAAAADkHNWlo52dTaRxUnfBWopgUEhYMzFFREdFMDYxOQBFZGdl
qualify-ci / visual-test: .github#9

! Failed to restore: Cache service responded with 400
qualify-ci / visual-test: .github#49

Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0-2 Release · 52318855821
Triggered via workflow_dispatch about 1 hour ago

JOBS
✓ identity in 1m39s (ID 161808113955)
✓ build in 42s (ID 161809190486)
X exercise-legs (macos-latest, wheel) in 15m2s (ID 161809679198)
✓ qualify-prepare in 27s (ID 161809679240)
X exercise-legs (macos-latest, sdist) in 15m2s (ID 161809679330)
✓ exercise-legs (ubuntu-latest, wheel) in 1m10s (ID 161809679493)
✓ exercise-legs (ubuntu-latest, sdist) in 53s (ID 161809679507)
- stash in 0s (ID 161809681642)
✓ qualify-ci / prepare in 24s (ID 161810032353)
- qualify-ci / release-core-floor-smoke (ID 161810035966)
- qualify-ci / docs-build (ID 161810036330)
✓ qualify-ci / build-core / build-core in 9m15s (ID 161810354150)
✓ qualify-ci / perf-floors in 11m19s (ID 161816065027)
✓ qualify-ci / lint in 7m58s (ID 161816065042)
✓ qualify-ci / ace-page-group-isolation in 1m26s (ID 161816065045)
✓ qualify-ci / visual-test in 25m14s (ID 161816065056)
✓ qualify-ci / tutorial-tests in 1m8s (ID 161816065122)
✓ qualify-ci / test (3.13) in 1h20m33s (ID 161816066041)
* qualify-ci / test (3.12) (ID 161816066105)
  * Run tests (coverage leg)
✓ qualify-ci / test (3.14) in 1h33m33s (ID 161816066115)
- qualify-ci / test-shard in 0s (ID 161816067693)
X exercise in 12s (ID 161818848062)
  X Merge the legs into one exercise observation

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
build: .github#4

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0THcyawAAAADUCpVJMwbaSKnc2oA7hiO+Q08xRURHRTE3MTYARWRnZQ==
build: .github#7

! Failed to restore: Cache service responded with 400
build: .github#24

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-prepare: .github#9

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, wheel): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, sdist): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / prepare: .github#10

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / build-core / build-core: .github#5

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0xHkyawAAAAB1LhA16FqMQ4N5vCludTqHU1RCRURHRTAzMDcARWRnZQ==
qualify-ci / build-core / build-core: .github#7

! Failed to restore: Cache service responded with 400
qualify-ci / build-core / build-core: .github#25

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / visual-test: .github#2

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0tX8yawAAAADkHNWlo52dTaRxUnfBWopgUEhYMzFFREdFMDYxOQBFZGdl
qualify-ci / visual-test: .github#9

! Failed to restore: Cache service responded with 400
qualify-ci / visual-test: .github#49

Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0-2 Release · 52318855821
Triggered via workflow_dispatch about 1 hour ago

JOBS
✓ identity in 1m39s (ID 161808113955)
✓ build in 42s (ID 161809190486)
X exercise-legs (macos-latest, wheel) in 15m2s (ID 161809679198)
✓ qualify-prepare in 27s (ID 161809679240)
X exercise-legs (macos-latest, sdist) in 15m2s (ID 161809679330)
✓ exercise-legs (ubuntu-latest, wheel) in 1m10s (ID 161809679493)
✓ exercise-legs (ubuntu-latest, sdist) in 53s (ID 161809679507)
- stash in 0s (ID 161809681642)
✓ qualify-ci / prepare in 24s (ID 161810032353)
- qualify-ci / release-core-floor-smoke (ID 161810035966)
- qualify-ci / docs-build (ID 161810036330)
✓ qualify-ci / build-core / build-core in 9m15s (ID 161810354150)
✓ qualify-ci / perf-floors in 11m19s (ID 161816065027)
✓ qualify-ci / lint in 7m58s (ID 161816065042)
✓ qualify-ci / ace-page-group-isolation in 1m26s (ID 161816065045)
✓ qualify-ci / visual-test in 25m14s (ID 161816065056)
✓ qualify-ci / tutorial-tests in 1m8s (ID 161816065122)
✓ qualify-ci / test (3.13) in 1h20m33s (ID 161816066041)
* qualify-ci / test (3.12) (ID 161816066105)
  * Run tests (coverage leg)
✓ qualify-ci / test (3.14) in 1h33m33s (ID 161816066115)
- qualify-ci / test-shard in 0s (ID 161816067693)
X exercise in 12s (ID 161818848062)
  X Merge the legs into one exercise observation

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
build: .github#4

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0THcyawAAAADUCpVJMwbaSKnc2oA7hiO+Q08xRURHRTE3MTYARWRnZQ==
build: .github#7

! Failed to restore: Cache service responded with 400
build: .github#24

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-prepare: .github#9

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, wheel): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, sdist): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / prepare: .github#10

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / build-core / build-core: .github#5

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0xHkyawAAAAB1LhA16FqMQ4N5vCludTqHU1RCRURHRTAzMDcARWRnZQ==
qualify-ci / build-core / build-core: .github#7

! Failed to restore: Cache service responded with 400
qualify-ci / build-core / build-core: .github#25

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / visual-test: .github#2

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0tX8yawAAAADkHNWlo52dTaRxUnfBWopgUEhYMzFFREdFMDYxOQBFZGdl
qualify-ci / visual-test: .github#9

! Failed to restore: Cache service responded with 400
qualify-ci / visual-test: .github#49

Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0-2 Release · 52318855821
Triggered via workflow_dispatch about 1 hour ago

JOBS
✓ identity in 1m39s (ID 161808113955)
✓ build in 42s (ID 161809190486)
X exercise-legs (macos-latest, wheel) in 15m2s (ID 161809679198)
✓ qualify-prepare in 27s (ID 161809679240)
X exercise-legs (macos-latest, sdist) in 15m2s (ID 161809679330)
✓ exercise-legs (ubuntu-latest, wheel) in 1m10s (ID 161809679493)
✓ exercise-legs (ubuntu-latest, sdist) in 53s (ID 161809679507)
- stash in 0s (ID 161809681642)
✓ qualify-ci / prepare in 24s (ID 161810032353)
- qualify-ci / release-core-floor-smoke (ID 161810035966)
- qualify-ci / docs-build (ID 161810036330)
✓ qualify-ci / build-core / build-core in 9m15s (ID 161810354150)
✓ qualify-ci / perf-floors in 11m19s (ID 161816065027)
✓ qualify-ci / lint in 7m58s (ID 161816065042)
✓ qualify-ci / ace-page-group-isolation in 1m26s (ID 161816065045)
✓ qualify-ci / visual-test in 25m14s (ID 161816065056)
✓ qualify-ci / tutorial-tests in 1m8s (ID 161816065122)
✓ qualify-ci / test (3.13) in 1h20m33s (ID 161816066041)
* qualify-ci / test (3.12) (ID 161816066105)
  * Run tests (coverage leg)
✓ qualify-ci / test (3.14) in 1h33m33s (ID 161816066115)
- qualify-ci / test-shard in 0s (ID 161816067693)
X exercise in 12s (ID 161818848062)
  X Merge the legs into one exercise observation

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
build: .github#4

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0THcyawAAAADUCpVJMwbaSKnc2oA7hiO+Q08xRURHRTE3MTYARWRnZQ==
build: .github#7

! Failed to restore: Cache service responded with 400
build: .github#24

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-prepare: .github#9

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, wheel): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, sdist): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / prepare: .github#10

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / build-core / build-core: .github#5

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0xHkyawAAAAB1LhA16FqMQ4N5vCludTqHU1RCRURHRTAzMDcARWRnZQ==
qualify-ci / build-core / build-core: .github#7

! Failed to restore: Cache service responded with 400
qualify-ci / build-core / build-core: .github#25

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / visual-test: .github#2

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0tX8yawAAAADkHNWlo52dTaRxUnfBWopgUEhYMzFFREdFMDYxOQBFZGdl
qualify-ci / visual-test: .github#9

! Failed to restore: Cache service responded with 400
qualify-ci / visual-test: .github#49

Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0-2 Release · 52318855821
Triggered via workflow_dispatch about 2 hours ago

JOBS
✓ identity in 1m39s (ID 161808113955)
✓ build in 42s (ID 161809190486)
X exercise-legs (macos-latest, wheel) in 15m2s (ID 161809679198)
✓ qualify-prepare in 27s (ID 161809679240)
X exercise-legs (macos-latest, sdist) in 15m2s (ID 161809679330)
✓ exercise-legs (ubuntu-latest, wheel) in 1m10s (ID 161809679493)
✓ exercise-legs (ubuntu-latest, sdist) in 53s (ID 161809679507)
- stash in 0s (ID 161809681642)
✓ qualify-ci / prepare in 24s (ID 161810032353)
- qualify-ci / release-core-floor-smoke (ID 161810035966)
- qualify-ci / docs-build (ID 161810036330)
✓ qualify-ci / build-core / build-core in 9m15s (ID 161810354150)
✓ qualify-ci / perf-floors in 11m19s (ID 161816065027)
✓ qualify-ci / lint in 7m58s (ID 161816065042)
✓ qualify-ci / ace-page-group-isolation in 1m26s (ID 161816065045)
✓ qualify-ci / visual-test in 25m14s (ID 161816065056)
✓ qualify-ci / tutorial-tests in 1m8s (ID 161816065122)
✓ qualify-ci / test (3.13) in 1h20m33s (ID 161816066041)
* qualify-ci / test (3.12) (ID 161816066105)
  * Run tests (coverage leg)
✓ qualify-ci / test (3.14) in 1h33m33s (ID 161816066115)
- qualify-ci / test-shard in 0s (ID 161816067693)
X exercise in 12s (ID 161818848062)
  X Merge the legs into one exercise observation

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
build: .github#4

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0THcyawAAAADUCpVJMwbaSKnc2oA7hiO+Q08xRURHRTE3MTYARWRnZQ==
build: .github#7

! Failed to restore: Cache service responded with 400
build: .github#24

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-prepare: .github#9

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, wheel): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, sdist): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / prepare: .github#10

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / build-core / build-core: .github#5

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0xHkyawAAAAB1LhA16FqMQ4N5vCludTqHU1RCRURHRTAzMDcARWRnZQ==
qualify-ci / build-core / build-core: .github#7

! Failed to restore: Cache service responded with 400
qualify-ci / build-core / build-core: .github#25

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / visual-test: .github#2

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0tX8yawAAAADkHNWlo52dTaRxUnfBWopgUEhYMzFFREdFMDYxOQBFZGdl
qualify-ci / visual-test: .github#9

! Failed to restore: Cache service responded with 400
qualify-ci / visual-test: .github#49

Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0-2 Release · 52318855821
Triggered via workflow_dispatch about 2 hours ago

JOBS
✓ identity in 1m39s (ID 161808113955)
✓ build in 42s (ID 161809190486)
X exercise-legs (macos-latest, wheel) in 15m2s (ID 161809679198)
✓ qualify-prepare in 27s (ID 161809679240)
X exercise-legs (macos-latest, sdist) in 15m2s (ID 161809679330)
✓ exercise-legs (ubuntu-latest, wheel) in 1m10s (ID 161809679493)
✓ exercise-legs (ubuntu-latest, sdist) in 53s (ID 161809679507)
- stash in 0s (ID 161809681642)
✓ qualify-ci / prepare in 24s (ID 161810032353)
- qualify-ci / release-core-floor-smoke (ID 161810035966)
- qualify-ci / docs-build (ID 161810036330)
✓ qualify-ci / build-core / build-core in 9m15s (ID 161810354150)
✓ qualify-ci / perf-floors in 11m19s (ID 161816065027)
✓ qualify-ci / lint in 7m58s (ID 161816065042)
✓ qualify-ci / ace-page-group-isolation in 1m26s (ID 161816065045)
✓ qualify-ci / visual-test in 25m14s (ID 161816065056)
✓ qualify-ci / tutorial-tests in 1m8s (ID 161816065122)
✓ qualify-ci / test (3.13) in 1h20m33s (ID 161816066041)
* qualify-ci / test (3.12) (ID 161816066105)
  * Run tests (coverage leg)
✓ qualify-ci / test (3.14) in 1h33m33s (ID 161816066115)
- qualify-ci / test-shard in 0s (ID 161816067693)
X exercise in 12s (ID 161818848062)
  X Merge the legs into one exercise observation

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
build: .github#4

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0THcyawAAAADUCpVJMwbaSKnc2oA7hiO+Q08xRURHRTE3MTYARWRnZQ==
build: .github#7

! Failed to restore: Cache service responded with 400
build: .github#24

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-prepare: .github#9

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, wheel): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, sdist): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / prepare: .github#10

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / build-core / build-core: .github#5

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0xHkyawAAAAB1LhA16FqMQ4N5vCludTqHU1RCRURHRTAzMDcARWRnZQ==
qualify-ci / build-core / build-core: .github#7

! Failed to restore: Cache service responded with 400
qualify-ci / build-core / build-core: .github#25

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / visual-test: .github#2

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0tX8yawAAAADkHNWlo52dTaRxUnfBWopgUEhYMzFFREdFMDYxOQBFZGdl
qualify-ci / visual-test: .github#9

! Failed to restore: Cache service responded with 400
qualify-ci / visual-test: .github#49

Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0-2 Release · 52318855821
Triggered via workflow_dispatch about 2 hours ago

JOBS
✓ identity in 1m39s (ID 161808113955)
✓ build in 42s (ID 161809190486)
X exercise-legs (macos-latest, wheel) in 15m2s (ID 161809679198)
✓ qualify-prepare in 27s (ID 161809679240)
X exercise-legs (macos-latest, sdist) in 15m2s (ID 161809679330)
✓ exercise-legs (ubuntu-latest, wheel) in 1m10s (ID 161809679493)
✓ exercise-legs (ubuntu-latest, sdist) in 53s (ID 161809679507)
- stash in 0s (ID 161809681642)
✓ qualify-ci / prepare in 24s (ID 161810032353)
- qualify-ci / release-core-floor-smoke (ID 161810035966)
- qualify-ci / docs-build (ID 161810036330)
✓ qualify-ci / build-core / build-core in 9m15s (ID 161810354150)
✓ qualify-ci / perf-floors in 11m19s (ID 161816065027)
✓ qualify-ci / lint in 7m58s (ID 161816065042)
✓ qualify-ci / ace-page-group-isolation in 1m26s (ID 161816065045)
✓ qualify-ci / visual-test in 25m14s (ID 161816065056)
✓ qualify-ci / tutorial-tests in 1m8s (ID 161816065122)
✓ qualify-ci / test (3.13) in 1h20m33s (ID 161816066041)
* qualify-ci / test (3.12) (ID 161816066105)
  * Run tests (coverage leg)
✓ qualify-ci / test (3.14) in 1h33m33s (ID 161816066115)
- qualify-ci / test-shard in 0s (ID 161816067693)
X exercise in 12s (ID 161818848062)
  X Merge the legs into one exercise observation

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
build: .github#4

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0THcyawAAAADUCpVJMwbaSKnc2oA7hiO+Q08xRURHRTE3MTYARWRnZQ==
build: .github#7

! Failed to restore: Cache service responded with 400
build: .github#24

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-prepare: .github#9

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, wheel): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, sdist): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / prepare: .github#10

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / build-core / build-core: .github#5

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0xHkyawAAAAB1LhA16FqMQ4N5vCludTqHU1RCRURHRTAzMDcARWRnZQ==
qualify-ci / build-core / build-core: .github#7

! Failed to restore: Cache service responded with 400
qualify-ci / build-core / build-core: .github#25

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / visual-test: .github#2

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0tX8yawAAAADkHNWlo52dTaRxUnfBWopgUEhYMzFFREdFMDYxOQBFZGdl
qualify-ci / visual-test: .github#9

! Failed to restore: Cache service responded with 400
qualify-ci / visual-test: .github#49

Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0-2 Release · 52318855821
Triggered via workflow_dispatch about 2 hours ago

JOBS
✓ identity in 1m39s (ID 161808113955)
✓ build in 42s (ID 161809190486)
X exercise-legs (macos-latest, wheel) in 15m2s (ID 161809679198)
✓ qualify-prepare in 27s (ID 161809679240)
X exercise-legs (macos-latest, sdist) in 15m2s (ID 161809679330)
✓ exercise-legs (ubuntu-latest, wheel) in 1m10s (ID 161809679493)
✓ exercise-legs (ubuntu-latest, sdist) in 53s (ID 161809679507)
- stash in 0s (ID 161809681642)
✓ qualify-ci / prepare in 24s (ID 161810032353)
- qualify-ci / release-core-floor-smoke (ID 161810035966)
- qualify-ci / docs-build (ID 161810036330)
✓ qualify-ci / build-core / build-core in 9m15s (ID 161810354150)
✓ qualify-ci / perf-floors in 11m19s (ID 161816065027)
✓ qualify-ci / lint in 7m58s (ID 161816065042)
✓ qualify-ci / ace-page-group-isolation in 1m26s (ID 161816065045)
✓ qualify-ci / visual-test in 25m14s (ID 161816065056)
✓ qualify-ci / tutorial-tests in 1m8s (ID 161816065122)
✓ qualify-ci / test (3.13) in 1h20m33s (ID 161816066041)
* qualify-ci / test (3.12) (ID 161816066105)
  * Run tests (coverage leg)
✓ qualify-ci / test (3.14) in 1h33m33s (ID 161816066115)
- qualify-ci / test-shard in 0s (ID 161816067693)
X exercise in 12s (ID 161818848062)
  X Merge the legs into one exercise observation

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
build: .github#4

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0THcyawAAAADUCpVJMwbaSKnc2oA7hiO+Q08xRURHRTE3MTYARWRnZQ==
build: .github#7

! Failed to restore: Cache service responded with 400
build: .github#24

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-prepare: .github#9

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, wheel): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, sdist): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / prepare: .github#10

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / build-core / build-core: .github#5

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0xHkyawAAAAB1LhA16FqMQ4N5vCludTqHU1RCRURHRTAzMDcARWRnZQ==
qualify-ci / build-core / build-core: .github#7

! Failed to restore: Cache service responded with 400
qualify-ci / build-core / build-core: .github#25

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / visual-test: .github#2

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0tX8yawAAAADkHNWlo52dTaRxUnfBWopgUEhYMzFFREdFMDYxOQBFZGdl
qualify-ci / visual-test: .github#9

! Failed to restore: Cache service responded with 400
qualify-ci / visual-test: .github#49

Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0-2 Release · 52318855821
Triggered via workflow_dispatch about 2 hours ago

JOBS
✓ identity in 1m39s (ID 161808113955)
✓ build in 42s (ID 161809190486)
X exercise-legs (macos-latest, wheel) in 15m2s (ID 161809679198)
✓ qualify-prepare in 27s (ID 161809679240)
X exercise-legs (macos-latest, sdist) in 15m2s (ID 161809679330)
✓ exercise-legs (ubuntu-latest, wheel) in 1m10s (ID 161809679493)
✓ exercise-legs (ubuntu-latest, sdist) in 53s (ID 161809679507)
- stash in 0s (ID 161809681642)
✓ qualify-ci / prepare in 24s (ID 161810032353)
- qualify-ci / release-core-floor-smoke (ID 161810035966)
- qualify-ci / docs-build (ID 161810036330)
✓ qualify-ci / build-core / build-core in 9m15s (ID 161810354150)
✓ qualify-ci / perf-floors in 11m19s (ID 161816065027)
✓ qualify-ci / lint in 7m58s (ID 161816065042)
✓ qualify-ci / ace-page-group-isolation in 1m26s (ID 161816065045)
✓ qualify-ci / visual-test in 25m14s (ID 161816065056)
✓ qualify-ci / tutorial-tests in 1m8s (ID 161816065122)
✓ qualify-ci / test (3.13) in 1h20m33s (ID 161816066041)
* qualify-ci / test (3.12) (ID 161816066105)
  * Run tests (coverage leg)
✓ qualify-ci / test (3.14) in 1h33m33s (ID 161816066115)
- qualify-ci / test-shard in 0s (ID 161816067693)
X exercise in 12s (ID 161818848062)
  X Merge the legs into one exercise observation

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
build: .github#4

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0THcyawAAAADUCpVJMwbaSKnc2oA7hiO+Q08xRURHRTE3MTYARWRnZQ==
build: .github#7

! Failed to restore: Cache service responded with 400
build: .github#24

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-prepare: .github#9

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, wheel): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, sdist): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / prepare: .github#10

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / build-core / build-core: .github#5

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0xHkyawAAAAB1LhA16FqMQ4N5vCludTqHU1RCRURHRTAzMDcARWRnZQ==
qualify-ci / build-core / build-core: .github#7

! Failed to restore: Cache service responded with 400
qualify-ci / build-core / build-core: .github#25

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / visual-test: .github#2

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0tX8yawAAAADkHNWlo52dTaRxUnfBWopgUEhYMzFFREdFMDYxOQBFZGdl
qualify-ci / visual-test: .github#9

! Failed to restore: Cache service responded with 400
qualify-ci / visual-test: .github#49

Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0-2 Release · 52318855821
Triggered via workflow_dispatch about 2 hours ago

JOBS
✓ identity in 1m39s (ID 161808113955)
✓ build in 42s (ID 161809190486)
X exercise-legs (macos-latest, wheel) in 15m2s (ID 161809679198)
✓ qualify-prepare in 27s (ID 161809679240)
X exercise-legs (macos-latest, sdist) in 15m2s (ID 161809679330)
✓ exercise-legs (ubuntu-latest, wheel) in 1m10s (ID 161809679493)
✓ exercise-legs (ubuntu-latest, sdist) in 53s (ID 161809679507)
- stash in 0s (ID 161809681642)
✓ qualify-ci / prepare in 24s (ID 161810032353)
- qualify-ci / release-core-floor-smoke (ID 161810035966)
- qualify-ci / docs-build (ID 161810036330)
✓ qualify-ci / build-core / build-core in 9m15s (ID 161810354150)
✓ qualify-ci / perf-floors in 11m19s (ID 161816065027)
✓ qualify-ci / lint in 7m58s (ID 161816065042)
✓ qualify-ci / ace-page-group-isolation in 1m26s (ID 161816065045)
✓ qualify-ci / visual-test in 25m14s (ID 161816065056)
✓ qualify-ci / tutorial-tests in 1m8s (ID 161816065122)
✓ qualify-ci / test (3.13) in 1h20m33s (ID 161816066041)
* qualify-ci / test (3.12) (ID 161816066105)
  * Run tests (coverage leg)
✓ qualify-ci / test (3.14) in 1h33m33s (ID 161816066115)
- qualify-ci / test-shard in 0s (ID 161816067693)
X exercise in 12s (ID 161818848062)
  X Merge the legs into one exercise observation

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
build: .github#4

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0THcyawAAAADUCpVJMwbaSKnc2oA7hiO+Q08xRURHRTE3MTYARWRnZQ==
build: .github#7

! Failed to restore: Cache service responded with 400
build: .github#24

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-prepare: .github#9

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, wheel): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, sdist): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / prepare: .github#10

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / build-core / build-core: .github#5

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0xHkyawAAAAB1LhA16FqMQ4N5vCludTqHU1RCRURHRTAzMDcARWRnZQ==
qualify-ci / build-core / build-core: .github#7

! Failed to restore: Cache service responded with 400
qualify-ci / build-core / build-core: .github#25

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / visual-test: .github#2

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0tX8yawAAAADkHNWlo52dTaRxUnfBWopgUEhYMzFFREdFMDYxOQBFZGdl
qualify-ci / visual-test: .github#9

! Failed to restore: Cache service responded with 400
qualify-ci / visual-test: .github#49

Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0-2 Release · 52318855821
Triggered via workflow_dispatch about 2 hours ago

JOBS
✓ identity in 1m39s (ID 161808113955)
✓ build in 42s (ID 161809190486)
X exercise-legs (macos-latest, wheel) in 15m2s (ID 161809679198)
✓ qualify-prepare in 27s (ID 161809679240)
X exercise-legs (macos-latest, sdist) in 15m2s (ID 161809679330)
✓ exercise-legs (ubuntu-latest, wheel) in 1m10s (ID 161809679493)
✓ exercise-legs (ubuntu-latest, sdist) in 53s (ID 161809679507)
- stash in 0s (ID 161809681642)
✓ qualify-ci / prepare in 24s (ID 161810032353)
- qualify-ci / release-core-floor-smoke (ID 161810035966)
- qualify-ci / docs-build (ID 161810036330)
✓ qualify-ci / build-core / build-core in 9m15s (ID 161810354150)
✓ qualify-ci / perf-floors in 11m19s (ID 161816065027)
✓ qualify-ci / lint in 7m58s (ID 161816065042)
✓ qualify-ci / ace-page-group-isolation in 1m26s (ID 161816065045)
✓ qualify-ci / visual-test in 25m14s (ID 161816065056)
✓ qualify-ci / tutorial-tests in 1m8s (ID 161816065122)
✓ qualify-ci / test (3.13) in 1h20m33s (ID 161816066041)
* qualify-ci / test (3.12) (ID 161816066105)
  * Run tests (coverage leg)
✓ qualify-ci / test (3.14) in 1h33m33s (ID 161816066115)
- qualify-ci / test-shard in 0s (ID 161816067693)
X exercise in 12s (ID 161818848062)
  X Merge the legs into one exercise observation

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
build: .github#4

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0THcyawAAAADUCpVJMwbaSKnc2oA7hiO+Q08xRURHRTE3MTYARWRnZQ==
build: .github#7

! Failed to restore: Cache service responded with 400
build: .github#24

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-prepare: .github#9

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, wheel): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, sdist): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / prepare: .github#10

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / build-core / build-core: .github#5

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0xHkyawAAAAB1LhA16FqMQ4N5vCludTqHU1RCRURHRTAzMDcARWRnZQ==
qualify-ci / build-core / build-core: .github#7

! Failed to restore: Cache service responded with 400
qualify-ci / build-core / build-core: .github#25

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / visual-test: .github#2

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0tX8yawAAAADkHNWlo52dTaRxUnfBWopgUEhYMzFFREdFMDYxOQBFZGdl
qualify-ci / visual-test: .github#9

! Failed to restore: Cache service responded with 400
qualify-ci / visual-test: .github#49

Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0-2 Release · 52318855821
Triggered via workflow_dispatch about 2 hours ago

JOBS
✓ identity in 1m39s (ID 161808113955)
✓ build in 42s (ID 161809190486)
X exercise-legs (macos-latest, wheel) in 15m2s (ID 161809679198)
✓ qualify-prepare in 27s (ID 161809679240)
X exercise-legs (macos-latest, sdist) in 15m2s (ID 161809679330)
✓ exercise-legs (ubuntu-latest, wheel) in 1m10s (ID 161809679493)
✓ exercise-legs (ubuntu-latest, sdist) in 53s (ID 161809679507)
- stash in 0s (ID 161809681642)
✓ qualify-ci / prepare in 24s (ID 161810032353)
- qualify-ci / release-core-floor-smoke (ID 161810035966)
- qualify-ci / docs-build (ID 161810036330)
✓ qualify-ci / build-core / build-core in 9m15s (ID 161810354150)
✓ qualify-ci / perf-floors in 11m19s (ID 161816065027)
✓ qualify-ci / lint in 7m58s (ID 161816065042)
✓ qualify-ci / ace-page-group-isolation in 1m26s (ID 161816065045)
✓ qualify-ci / visual-test in 25m14s (ID 161816065056)
✓ qualify-ci / tutorial-tests in 1m8s (ID 161816065122)
✓ qualify-ci / test (3.13) in 1h20m33s (ID 161816066041)
* qualify-ci / test (3.12) (ID 161816066105)
  * Run tests (coverage leg)
✓ qualify-ci / test (3.14) in 1h33m33s (ID 161816066115)
- qualify-ci / test-shard in 0s (ID 161816067693)
X exercise in 12s (ID 161818848062)
  X Merge the legs into one exercise observation

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
build: .github#4

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0THcyawAAAADUCpVJMwbaSKnc2oA7hiO+Q08xRURHRTE3MTYARWRnZQ==
build: .github#7

! Failed to restore: Cache service responded with 400
build: .github#24

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-prepare: .github#9

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, wheel): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, sdist): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / prepare: .github#10

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / build-core / build-core: .github#5

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0xHkyawAAAAB1LhA16FqMQ4N5vCludTqHU1RCRURHRTAzMDcARWRnZQ==
qualify-ci / build-core / build-core: .github#7

! Failed to restore: Cache service responded with 400
qualify-ci / build-core / build-core: .github#25

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / visual-test: .github#2

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0tX8yawAAAADkHNWlo52dTaRxUnfBWopgUEhYMzFFREdFMDYxOQBFZGdl
qualify-ci / visual-test: .github#9

! Failed to restore: Cache service responded with 400
qualify-ci / visual-test: .github#49

Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0-2 Release · 52318855821
Triggered via workflow_dispatch about 2 hours ago

JOBS
✓ identity in 1m39s (ID 161808113955)
✓ build in 42s (ID 161809190486)
X exercise-legs (macos-latest, wheel) in 15m2s (ID 161809679198)
✓ qualify-prepare in 27s (ID 161809679240)
X exercise-legs (macos-latest, sdist) in 15m2s (ID 161809679330)
✓ exercise-legs (ubuntu-latest, wheel) in 1m10s (ID 161809679493)
✓ exercise-legs (ubuntu-latest, sdist) in 53s (ID 161809679507)
- stash in 0s (ID 161809681642)
✓ qualify-ci / prepare in 24s (ID 161810032353)
- qualify-ci / release-core-floor-smoke (ID 161810035966)
- qualify-ci / docs-build (ID 161810036330)
✓ qualify-ci / build-core / build-core in 9m15s (ID 161810354150)
✓ qualify-ci / perf-floors in 11m19s (ID 161816065027)
✓ qualify-ci / lint in 7m58s (ID 161816065042)
✓ qualify-ci / ace-page-group-isolation in 1m26s (ID 161816065045)
✓ qualify-ci / visual-test in 25m14s (ID 161816065056)
✓ qualify-ci / tutorial-tests in 1m8s (ID 161816065122)
✓ qualify-ci / test (3.13) in 1h20m33s (ID 161816066041)
* qualify-ci / test (3.12) (ID 161816066105)
  * Run tests (coverage leg)
✓ qualify-ci / test (3.14) in 1h33m33s (ID 161816066115)
- qualify-ci / test-shard in 0s (ID 161816067693)
X exercise in 12s (ID 161818848062)
  X Merge the legs into one exercise observation

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
build: .github#4

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0THcyawAAAADUCpVJMwbaSKnc2oA7hiO+Q08xRURHRTE3MTYARWRnZQ==
build: .github#7

! Failed to restore: Cache service responded with 400
build: .github#24

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-prepare: .github#9

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, wheel): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, sdist): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / prepare: .github#10

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / build-core / build-core: .github#5

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0xHkyawAAAAB1LhA16FqMQ4N5vCludTqHU1RCRURHRTAzMDcARWRnZQ==
qualify-ci / build-core / build-core: .github#7

! Failed to restore: Cache service responded with 400
qualify-ci / build-core / build-core: .github#25

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / visual-test: .github#2

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0tX8yawAAAADkHNWlo52dTaRxUnfBWopgUEhYMzFFREdFMDYxOQBFZGdl
qualify-ci / visual-test: .github#9

! Failed to restore: Cache service responded with 400
qualify-ci / visual-test: .github#49

Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0-2 Release · 52318855821
Triggered via workflow_dispatch about 2 hours ago

JOBS
✓ identity in 1m39s (ID 161808113955)
✓ build in 42s (ID 161809190486)
X exercise-legs (macos-latest, wheel) in 15m2s (ID 161809679198)
✓ qualify-prepare in 27s (ID 161809679240)
X exercise-legs (macos-latest, sdist) in 15m2s (ID 161809679330)
✓ exercise-legs (ubuntu-latest, wheel) in 1m10s (ID 161809679493)
✓ exercise-legs (ubuntu-latest, sdist) in 53s (ID 161809679507)
- stash in 0s (ID 161809681642)
✓ qualify-ci / prepare in 24s (ID 161810032353)
- qualify-ci / release-core-floor-smoke (ID 161810035966)
- qualify-ci / docs-build (ID 161810036330)
✓ qualify-ci / build-core / build-core in 9m15s (ID 161810354150)
✓ qualify-ci / perf-floors in 11m19s (ID 161816065027)
✓ qualify-ci / lint in 7m58s (ID 161816065042)
✓ qualify-ci / ace-page-group-isolation in 1m26s (ID 161816065045)
✓ qualify-ci / visual-test in 25m14s (ID 161816065056)
✓ qualify-ci / tutorial-tests in 1m8s (ID 161816065122)
✓ qualify-ci / test (3.13) in 1h20m33s (ID 161816066041)
* qualify-ci / test (3.12) (ID 161816066105)
  * Run tests (coverage leg)
✓ qualify-ci / test (3.14) in 1h33m33s (ID 161816066115)
- qualify-ci / test-shard in 0s (ID 161816067693)
X exercise in 12s (ID 161818848062)
  X Merge the legs into one exercise observation

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
build: .github#4

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0THcyawAAAADUCpVJMwbaSKnc2oA7hiO+Q08xRURHRTE3MTYARWRnZQ==
build: .github#7

! Failed to restore: Cache service responded with 400
build: .github#24

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-prepare: .github#9

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, wheel): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, sdist): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / prepare: .github#10

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / build-core / build-core: .github#5

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0xHkyawAAAAB1LhA16FqMQ4N5vCludTqHU1RCRURHRTAzMDcARWRnZQ==
qualify-ci / build-core / build-core: .github#7

! Failed to restore: Cache service responded with 400
qualify-ci / build-core / build-core: .github#25

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / visual-test: .github#2

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0tX8yawAAAADkHNWlo52dTaRxUnfBWopgUEhYMzFFREdFMDYxOQBFZGdl
qualify-ci / visual-test: .github#9

! Failed to restore: Cache service responded with 400
qualify-ci / visual-test: .github#49

Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0-2 Release · 52318855821
Triggered via workflow_dispatch about 2 hours ago

JOBS
✓ identity in 1m39s (ID 161808113955)
✓ build in 42s (ID 161809190486)
X exercise-legs (macos-latest, wheel) in 15m2s (ID 161809679198)
✓ qualify-prepare in 27s (ID 161809679240)
X exercise-legs (macos-latest, sdist) in 15m2s (ID 161809679330)
✓ exercise-legs (ubuntu-latest, wheel) in 1m10s (ID 161809679493)
✓ exercise-legs (ubuntu-latest, sdist) in 53s (ID 161809679507)
- stash in 0s (ID 161809681642)
✓ qualify-ci / prepare in 24s (ID 161810032353)
- qualify-ci / release-core-floor-smoke (ID 161810035966)
- qualify-ci / docs-build (ID 161810036330)
✓ qualify-ci / build-core / build-core in 9m15s (ID 161810354150)
✓ qualify-ci / perf-floors in 11m19s (ID 161816065027)
✓ qualify-ci / lint in 7m58s (ID 161816065042)
✓ qualify-ci / ace-page-group-isolation in 1m26s (ID 161816065045)
✓ qualify-ci / visual-test in 25m14s (ID 161816065056)
✓ qualify-ci / tutorial-tests in 1m8s (ID 161816065122)
✓ qualify-ci / test (3.13) in 1h20m33s (ID 161816066041)
* qualify-ci / test (3.12) (ID 161816066105)
  * Run tests (coverage leg)
✓ qualify-ci / test (3.14) in 1h33m33s (ID 161816066115)
- qualify-ci / test-shard in 0s (ID 161816067693)
X exercise in 12s (ID 161818848062)
  X Merge the legs into one exercise observation

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
build: .github#4

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0THcyawAAAADUCpVJMwbaSKnc2oA7hiO+Q08xRURHRTE3MTYARWRnZQ==
build: .github#7

! Failed to restore: Cache service responded with 400
build: .github#24

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-prepare: .github#9

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, wheel): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, sdist): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / prepare: .github#10

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / build-core / build-core: .github#5

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0xHkyawAAAAB1LhA16FqMQ4N5vCludTqHU1RCRURHRTAzMDcARWRnZQ==
qualify-ci / build-core / build-core: .github#7

! Failed to restore: Cache service responded with 400
qualify-ci / build-core / build-core: .github#25

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / visual-test: .github#2

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0tX8yawAAAADkHNWlo52dTaRxUnfBWopgUEhYMzFFREdFMDYxOQBFZGdl
qualify-ci / visual-test: .github#9

! Failed to restore: Cache service responded with 400
qualify-ci / visual-test: .github#49

Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0-2 Release · 52318855821
Triggered via workflow_dispatch about 2 hours ago

JOBS
✓ identity in 1m39s (ID 161808113955)
✓ build in 42s (ID 161809190486)
X exercise-legs (macos-latest, wheel) in 15m2s (ID 161809679198)
✓ qualify-prepare in 27s (ID 161809679240)
X exercise-legs (macos-latest, sdist) in 15m2s (ID 161809679330)
✓ exercise-legs (ubuntu-latest, wheel) in 1m10s (ID 161809679493)
✓ exercise-legs (ubuntu-latest, sdist) in 53s (ID 161809679507)
- stash in 0s (ID 161809681642)
✓ qualify-ci / prepare in 24s (ID 161810032353)
- qualify-ci / release-core-floor-smoke (ID 161810035966)
- qualify-ci / docs-build (ID 161810036330)
✓ qualify-ci / build-core / build-core in 9m15s (ID 161810354150)
✓ qualify-ci / perf-floors in 11m19s (ID 161816065027)
✓ qualify-ci / lint in 7m58s (ID 161816065042)
✓ qualify-ci / ace-page-group-isolation in 1m26s (ID 161816065045)
✓ qualify-ci / visual-test in 25m14s (ID 161816065056)
✓ qualify-ci / tutorial-tests in 1m8s (ID 161816065122)
✓ qualify-ci / test (3.13) in 1h20m33s (ID 161816066041)
* qualify-ci / test (3.12) (ID 161816066105)
  * Run tests (coverage leg)
✓ qualify-ci / test (3.14) in 1h33m33s (ID 161816066115)
- qualify-ci / test-shard in 0s (ID 161816067693)
X exercise in 12s (ID 161818848062)
  X Merge the legs into one exercise observation

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
build: .github#4

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0THcyawAAAADUCpVJMwbaSKnc2oA7hiO+Q08xRURHRTE3MTYARWRnZQ==
build: .github#7

! Failed to restore: Cache service responded with 400
build: .github#24

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-prepare: .github#9

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, wheel): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, sdist): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / prepare: .github#10

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / build-core / build-core: .github#5

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0xHkyawAAAAB1LhA16FqMQ4N5vCludTqHU1RCRURHRTAzMDcARWRnZQ==
qualify-ci / build-core / build-core: .github#7

! Failed to restore: Cache service responded with 400
qualify-ci / build-core / build-core: .github#25

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / visual-test: .github#2

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0tX8yawAAAADkHNWlo52dTaRxUnfBWopgUEhYMzFFREdFMDYxOQBFZGdl
qualify-ci / visual-test: .github#9

! Failed to restore: Cache service responded with 400
qualify-ci / visual-test: .github#49

Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0-2 Release · 52318855821
Triggered via workflow_dispatch about 2 hours ago

JOBS
✓ identity in 1m39s (ID 161808113955)
✓ build in 42s (ID 161809190486)
X exercise-legs (macos-latest, wheel) in 15m2s (ID 161809679198)
✓ qualify-prepare in 27s (ID 161809679240)
X exercise-legs (macos-latest, sdist) in 15m2s (ID 161809679330)
✓ exercise-legs (ubuntu-latest, wheel) in 1m10s (ID 161809679493)
✓ exercise-legs (ubuntu-latest, sdist) in 53s (ID 161809679507)
- stash in 0s (ID 161809681642)
✓ qualify-ci / prepare in 24s (ID 161810032353)
- qualify-ci / release-core-floor-smoke (ID 161810035966)
- qualify-ci / docs-build (ID 161810036330)
✓ qualify-ci / build-core / build-core in 9m15s (ID 161810354150)
✓ qualify-ci / perf-floors in 11m19s (ID 161816065027)
✓ qualify-ci / lint in 7m58s (ID 161816065042)
✓ qualify-ci / ace-page-group-isolation in 1m26s (ID 161816065045)
✓ qualify-ci / visual-test in 25m14s (ID 161816065056)
✓ qualify-ci / tutorial-tests in 1m8s (ID 161816065122)
✓ qualify-ci / test (3.13) in 1h20m33s (ID 161816066041)
X qualify-ci / test (3.12) in 1h59m35s (ID 161816066105)
  X Run tests (coverage leg)
✓ qualify-ci / test (3.14) in 1h33m33s (ID 161816066115)
- qualify-ci / test-shard in 0s (ID 161816067693)
X exercise in 12s (ID 161818848062)
  X Merge the legs into one exercise observation
* qualify (ID 161890179465)
  * Run actions/checkout@v4

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
build: .github#4

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0THcyawAAAADUCpVJMwbaSKnc2oA7hiO+Q08xRURHRTE3MTYARWRnZQ==
build: .github#7

! Failed to restore: Cache service responded with 400
build: .github#24

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-prepare: .github#9

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, wheel): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, sdist): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / prepare: .github#10

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / build-core / build-core: .github#5

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0xHkyawAAAAB1LhA16FqMQ4N5vCludTqHU1RCRURHRTAzMDcARWRnZQ==
qualify-ci / build-core / build-core: .github#7

! Failed to restore: Cache service responded with 400
qualify-ci / build-core / build-core: .github#25

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / visual-test: .github#2

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0tX8yawAAAADkHNWlo52dTaRxUnfBWopgUEhYMzFFREdFMDYxOQBFZGdl
qualify-ci / visual-test: .github#9

! Failed to restore: Cache service responded with 400
qualify-ci / visual-test: .github#49

Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0-2 Release · 52318855821
Triggered via workflow_dispatch about 2 hours ago

JOBS
✓ identity in 1m39s (ID 161808113955)
✓ build in 42s (ID 161809190486)
X exercise-legs (macos-latest, wheel) in 15m2s (ID 161809679198)
✓ qualify-prepare in 27s (ID 161809679240)
X exercise-legs (macos-latest, sdist) in 15m2s (ID 161809679330)
✓ exercise-legs (ubuntu-latest, wheel) in 1m10s (ID 161809679493)
✓ exercise-legs (ubuntu-latest, sdist) in 53s (ID 161809679507)
- stash in 0s (ID 161809681642)
✓ qualify-ci / prepare in 24s (ID 161810032353)
- qualify-ci / release-core-floor-smoke (ID 161810035966)
- qualify-ci / docs-build (ID 161810036330)
✓ qualify-ci / build-core / build-core in 9m15s (ID 161810354150)
✓ qualify-ci / perf-floors in 11m19s (ID 161816065027)
✓ qualify-ci / lint in 7m58s (ID 161816065042)
✓ qualify-ci / ace-page-group-isolation in 1m26s (ID 161816065045)
✓ qualify-ci / visual-test in 25m14s (ID 161816065056)
✓ qualify-ci / tutorial-tests in 1m8s (ID 161816065122)
✓ qualify-ci / test (3.13) in 1h20m33s (ID 161816066041)
X qualify-ci / test (3.12) in 1h59m35s (ID 161816066105)
  X Run tests (coverage leg)
✓ qualify-ci / test (3.14) in 1h33m33s (ID 161816066115)
- qualify-ci / test-shard in 0s (ID 161816067693)
X exercise in 12s (ID 161818848062)
  X Merge the legs into one exercise observation
X qualify in 36s (ID 161890179465)
  X Fail the verdict when qualification is red
* publish (ID 161890638135)
  * Run astral-sh/setup-uv@v4

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
build: .github#4

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0THcyawAAAADUCpVJMwbaSKnc2oA7hiO+Q08xRURHRTE3MTYARWRnZQ==
build: .github#7

! Failed to restore: Cache service responded with 400
build: .github#24

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-prepare: .github#9

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, wheel): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, sdist): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / prepare: .github#10

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / build-core / build-core: .github#5

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0xHkyawAAAAB1LhA16FqMQ4N5vCludTqHU1RCRURHRTAzMDcARWRnZQ==
qualify-ci / build-core / build-core: .github#7

! Failed to restore: Cache service responded with 400
qualify-ci / build-core / build-core: .github#25

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / visual-test: .github#2

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0tX8yawAAAADkHNWlo52dTaRxUnfBWopgUEhYMzFFREdFMDYxOQBFZGdl
qualify-ci / visual-test: .github#9

! Failed to restore: Cache service responded with 400
qualify-ci / visual-test: .github#49

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify: .github#12

X Process completed with exit code 1.
qualify: .github#35

X QUALIFY_RED(test (3.12):tests)
qualify: .github#34

X release/v0.20.0-2 Release · 52318855821
Triggered via workflow_dispatch about 2 hours ago

JOBS
✓ identity in 1m39s (ID 161808113955)
✓ build in 42s (ID 161809190486)
X exercise-legs (macos-latest, wheel) in 15m2s (ID 161809679198)
✓ qualify-prepare in 27s (ID 161809679240)
X exercise-legs (macos-latest, sdist) in 15m2s (ID 161809679330)
✓ exercise-legs (ubuntu-latest, wheel) in 1m10s (ID 161809679493)
✓ exercise-legs (ubuntu-latest, sdist) in 53s (ID 161809679507)
- stash in 0s (ID 161809681642)
✓ qualify-ci / prepare in 24s (ID 161810032353)
- qualify-ci / release-core-floor-smoke (ID 161810035966)
- qualify-ci / docs-build (ID 161810036330)
✓ qualify-ci / build-core / build-core in 9m15s (ID 161810354150)
✓ qualify-ci / perf-floors in 11m19s (ID 161816065027)
✓ qualify-ci / lint in 7m58s (ID 161816065042)
✓ qualify-ci / ace-page-group-isolation in 1m26s (ID 161816065045)
✓ qualify-ci / visual-test in 25m14s (ID 161816065056)
✓ qualify-ci / tutorial-tests in 1m8s (ID 161816065122)
✓ qualify-ci / test (3.13) in 1h20m33s (ID 161816066041)
X qualify-ci / test (3.12) in 1h59m35s (ID 161816066105)
  X Run tests (coverage leg)
✓ qualify-ci / test (3.14) in 1h33m33s (ID 161816066115)
- qualify-ci / test-shard in 0s (ID 161816067693)
X exercise in 12s (ID 161818848062)
  X Merge the legs into one exercise observation
X qualify in 36s (ID 161890179465)
  X Fail the verdict when qualification is red
X publish in 27s (ID 161890638135)
  X Run the promotion predicate for this candidate
- confirm-install in 0s (ID 161891009909)
- confirm in 0s (ID 161891010703)

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
build: .github#4

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0THcyawAAAADUCpVJMwbaSKnc2oA7hiO+Q08xRURHRTE3MTYARWRnZQ==
build: .github#7

! Failed to restore: Cache service responded with 400
build: .github#24

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-prepare: .github#9

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, wheel): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, sdist): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / prepare: .github#10

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / build-core / build-core: .github#5

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0xHkyawAAAAB1LhA16FqMQ4N5vCludTqHU1RCRURHRTAzMDcARWRnZQ==
qualify-ci / build-core / build-core: .github#7

! Failed to restore: Cache service responded with 400
qualify-ci / build-core / build-core: .github#25

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / visual-test: .github#2

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0tX8yawAAAADkHNWlo52dTaRxUnfBWopgUEhYMzFFREdFMDYxOQBFZGdl
qualify-ci / visual-test: .github#9

! Failed to restore: Cache service responded with 400
qualify-ci / visual-test: .github#49

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify: .github#12

X Process completed with exit code 1.
qualify: .github#35

X QUALIFY_RED(test (3.12):tests)
qualify: .github#34

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
publish: .github#3

X Process completed with exit code 1.
publish: .github#86

X qualification: QUALIFY_RED(test (3.12):tests); exercise: required evidence missing: no exercise observation
publish: .github#85

! Failed to restore: Cache service responded with 400
publish: .github#24


