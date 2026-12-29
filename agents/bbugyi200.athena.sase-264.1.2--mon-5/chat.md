# Chat History - ace-run (sase-264.1.2--mon-5)

- **TIMESTAMP:** 2026-12-28 16:29:43 EST
- **MODEL:** codex/gpt-6.3-astra
- **AGENT:** sase-264.1.2--mon-5

## Prompt

sase monitor start --command 'gh run watch 52368636033 --repo sase-org/sase --interval 60 --compact --exit-status' --reason 'Watch the gate-approved 0.20.0 rehearsal 52368636033 on release/v0.20.0-2. All four install legs and exercise passed. Qualification is pending.'

## Response

sase: running unwrapped (no profile (monitor.tool_wrap is verify))
Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0-2 Release · 52368636033
Triggered via workflow_dispatch about 11 minutes ago

JOBS
✓ identity in 1m3s (ID 161978774523)
✓ build in 47s (ID 161979467896)
✓ exercise-legs (ubuntu-latest, sdist) in 56s (ID 161979996237)
✓ qualify-prepare in 30s (ID 161979996267)
✓ exercise-legs (macos-latest, sdist) in 1m42s (ID 161979996313)
✓ exercise-legs (ubuntu-latest, wheel) in 1m2s (ID 161979996710)
✓ exercise-legs (macos-latest, wheel) in 2m7s (ID 161979996784)
- stash (ID 161979999383)
✓ qualify-ci / prepare in 22s (ID 161980368483)
- qualify-ci / docs-build (ID 161980372907)
- qualify-ci / release-core-floor-smoke (ID 161980373330)
✓ qualify-ci / build-core / build-core in 7m31s (ID 161980670625)
✓ exercise in 24s (ID 161981303712)
* qualify-ci / ace-page-group-isolation (ID 161985300212)
  * Run actions/checkout@v4
* qualify-ci / visual-test (ID 161985300242)
  * Run actions/checkout@v4
* qualify-ci / perf-floors (ID 161985300249)
  * Run actions/checkout@v4
* qualify-ci / lint (ID 161985300326)
  * Run actions/checkout@v4
* qualify-ci / tutorial-tests (ID 161985300433)
  * Run actions/checkout@v4
* qualify-ci / test (3.14) (ID 161985301325)
* qualify-ci / test (3.12) (ID 161985301402)
  * Run actions/checkout@v4
* qualify-ci / test (3.13) (ID 161985301767)
- qualify-ci / test-shard (ID 161985302964)

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
build: .github#4

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0prgyawAAAADIEJXDD3jTTLV/NHtypzd/TEFYMzExMDAwMTEyMDM1AEVkZ2U=
build: .github#7

! Failed to restore: Cache service responded with 400
build: .github#24

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, sdist): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-prepare: .github#9

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (macos-latest, sdist): .github#2

- Due to capacity constraints, jobs targeting macOS arm64 runners may experience longer queue times.
exercise-legs (macos-latest, sdist): .github#1

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, wheel): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (macos-latest, wheel): .github#2

- Due to capacity constraints, jobs targeting macOS arm64 runners may experience longer queue times.
exercise-legs (macos-latest, wheel): .github#1

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / prepare: .github#10

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / build-core / build-core: .github#5

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0uroyawAAAAAeCbgti9EiSLcPsxsHnyhXU1RCRURHRTA0MTQARWRnZQ==
qualify-ci / build-core / build-core: .github#7

! Failed to restore: Cache service responded with 400
qualify-ci / build-core / build-core: .github#25

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise: .github#4

Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0-2 Release · 52368636033
Triggered via workflow_dispatch about 12 minutes ago

JOBS
✓ identity in 1m3s (ID 161978774523)
✓ build in 47s (ID 161979467896)
✓ exercise-legs (ubuntu-latest, sdist) in 56s (ID 161979996237)
✓ qualify-prepare in 30s (ID 161979996267)
✓ exercise-legs (macos-latest, sdist) in 1m42s (ID 161979996313)
✓ exercise-legs (ubuntu-latest, wheel) in 1m2s (ID 161979996710)
✓ exercise-legs (macos-latest, wheel) in 2m7s (ID 161979996784)
- stash (ID 161979999383)
✓ qualify-ci / prepare in 22s (ID 161980368483)
- qualify-ci / docs-build (ID 161980372907)
- qualify-ci / release-core-floor-smoke (ID 161980373330)
✓ qualify-ci / build-core / build-core in 7m31s (ID 161980670625)
✓ exercise in 24s (ID 161981303712)
* qualify-ci / ace-page-group-isolation (ID 161985300212)
  * Run ACE shared-page isolation lane
* qualify-ci / visual-test (ID 161985300242)
  * Check TUI screenshots
* qualify-ci / perf-floors (ID 161985300249)
  * Run slow tests
* qualify-ci / lint (ID 161985300326)
  * Bootstrap SDD sidecars
✓ qualify-ci / tutorial-tests in 53s (ID 161985300433)
* qualify-ci / test (3.14) (ID 161985301325)
  * Run tests
* qualify-ci / test (3.12) (ID 161985301402)
  * Run tests (coverage leg)
* qualify-ci / test (3.13) (ID 161985301767)
  * Run tests
- qualify-ci / test-shard (ID 161985302964)

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
build: .github#4

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0prgyawAAAADIEJXDD3jTTLV/NHtypzd/TEFYMzExMDAwMTEyMDM1AEVkZ2U=
build: .github#7

! Failed to restore: Cache service responded with 400
build: .github#24

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, sdist): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-prepare: .github#9

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (macos-latest, sdist): .github#2

- Due to capacity constraints, jobs targeting macOS arm64 runners may experience longer queue times.
exercise-legs (macos-latest, sdist): .github#1

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, wheel): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (macos-latest, wheel): .github#2

- Due to capacity constraints, jobs targeting macOS arm64 runners may experience longer queue times.
exercise-legs (macos-latest, wheel): .github#1

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / prepare: .github#10

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / build-core / build-core: .github#5

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0uroyawAAAAAeCbgti9EiSLcPsxsHnyhXU1RCRURHRTA0MTQARWRnZQ==
qualify-ci / build-core / build-core: .github#7

! Failed to restore: Cache service responded with 400
qualify-ci / build-core / build-core: .github#25

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise: .github#4

Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0-2 Release · 52368636033
Triggered via workflow_dispatch about 13 minutes ago

JOBS
✓ identity in 1m3s (ID 161978774523)
✓ build in 47s (ID 161979467896)
✓ exercise-legs (ubuntu-latest, sdist) in 56s (ID 161979996237)
✓ qualify-prepare in 30s (ID 161979996267)
✓ exercise-legs (macos-latest, sdist) in 1m42s (ID 161979996313)
✓ exercise-legs (ubuntu-latest, wheel) in 1m2s (ID 161979996710)
✓ exercise-legs (macos-latest, wheel) in 2m7s (ID 161979996784)
- stash (ID 161979999383)
✓ qualify-ci / prepare in 22s (ID 161980368483)
- qualify-ci / docs-build (ID 161980372907)
- qualify-ci / release-core-floor-smoke (ID 161980373330)
✓ qualify-ci / build-core / build-core in 7m31s (ID 161980670625)
✓ exercise in 24s (ID 161981303712)
✓ qualify-ci / ace-page-group-isolation in 1m22s (ID 161985300212)
* qualify-ci / visual-test (ID 161985300242)
  * Check TUI screenshots
* qualify-ci / perf-floors (ID 161985300249)
  * Run slow tests
* qualify-ci / lint (ID 161985300326)
  * Lint
✓ qualify-ci / tutorial-tests in 53s (ID 161985300433)
* qualify-ci / test (3.14) (ID 161985301325)
  * Run tests
* qualify-ci / test (3.12) (ID 161985301402)
  * Run tests (coverage leg)
* qualify-ci / test (3.13) (ID 161985301767)
  * Run tests
- qualify-ci / test-shard (ID 161985302964)

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
build: .github#4

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0prgyawAAAADIEJXDD3jTTLV/NHtypzd/TEFYMzExMDAwMTEyMDM1AEVkZ2U=
build: .github#7

! Failed to restore: Cache service responded with 400
build: .github#24

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, sdist): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-prepare: .github#9

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (macos-latest, sdist): .github#2

- Due to capacity constraints, jobs targeting macOS arm64 runners may experience longer queue times.
exercise-legs (macos-latest, sdist): .github#1

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, wheel): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (macos-latest, wheel): .github#2

- Due to capacity constraints, jobs targeting macOS arm64 runners may experience longer queue times.
exercise-legs (macos-latest, wheel): .github#1

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / prepare: .github#10

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / build-core / build-core: .github#5

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0uroyawAAAAAeCbgti9EiSLcPsxsHnyhXU1RCRURHRTA0MTQARWRnZQ==
qualify-ci / build-core / build-core: .github#7

! Failed to restore: Cache service responded with 400
qualify-ci / build-core / build-core: .github#25

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise: .github#4

Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0-2 Release · 52368636033
Triggered via workflow_dispatch about 14 minutes ago

JOBS
✓ identity in 1m3s (ID 161978774523)
✓ build in 47s (ID 161979467896)
✓ exercise-legs (ubuntu-latest, sdist) in 56s (ID 161979996237)
✓ qualify-prepare in 30s (ID 161979996267)
✓ exercise-legs (macos-latest, sdist) in 1m42s (ID 161979996313)
✓ exercise-legs (ubuntu-latest, wheel) in 1m2s (ID 161979996710)
✓ exercise-legs (macos-latest, wheel) in 2m7s (ID 161979996784)
- stash (ID 161979999383)
✓ qualify-ci / prepare in 22s (ID 161980368483)
- qualify-ci / docs-build (ID 161980372907)
- qualify-ci / release-core-floor-smoke (ID 161980373330)
✓ qualify-ci / build-core / build-core in 7m31s (ID 161980670625)
✓ exercise in 24s (ID 161981303712)
✓ qualify-ci / ace-page-group-isolation in 1m22s (ID 161985300212)
* qualify-ci / visual-test (ID 161985300242)
  * Check TUI screenshots
* qualify-ci / perf-floors (ID 161985300249)
  * Run slow tests
* qualify-ci / lint (ID 161985300326)
  * Lint
✓ qualify-ci / tutorial-tests in 53s (ID 161985300433)
* qualify-ci / test (3.14) (ID 161985301325)
  * Run tests
* qualify-ci / test (3.12) (ID 161985301402)
  * Run tests (coverage leg)
* qualify-ci / test (3.13) (ID 161985301767)
  * Run tests
- qualify-ci / test-shard (ID 161985302964)

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
build: .github#4

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0prgyawAAAADIEJXDD3jTTLV/NHtypzd/TEFYMzExMDAwMTEyMDM1AEVkZ2U=
build: .github#7

! Failed to restore: Cache service responded with 400
build: .github#24

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, sdist): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-prepare: .github#9

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (macos-latest, sdist): .github#2

- Due to capacity constraints, jobs targeting macOS arm64 runners may experience longer queue times.
exercise-legs (macos-latest, sdist): .github#1

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, wheel): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (macos-latest, wheel): .github#2

- Due to capacity constraints, jobs targeting macOS arm64 runners may experience longer queue times.
exercise-legs (macos-latest, wheel): .github#1

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / prepare: .github#10

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / build-core / build-core: .github#5

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0uroyawAAAAAeCbgti9EiSLcPsxsHnyhXU1RCRURHRTA0MTQARWRnZQ==
qualify-ci / build-core / build-core: .github#7

! Failed to restore: Cache service responded with 400
qualify-ci / build-core / build-core: .github#25

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise: .github#4

Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0-2 Release · 52368636033
Triggered via workflow_dispatch about 15 minutes ago

JOBS
✓ identity in 1m3s (ID 161978774523)
✓ build in 47s (ID 161979467896)
✓ exercise-legs (ubuntu-latest, sdist) in 56s (ID 161979996237)
✓ qualify-prepare in 30s (ID 161979996267)
✓ exercise-legs (macos-latest, sdist) in 1m42s (ID 161979996313)
✓ exercise-legs (ubuntu-latest, wheel) in 1m2s (ID 161979996710)
✓ exercise-legs (macos-latest, wheel) in 2m7s (ID 161979996784)
- stash (ID 161979999383)
✓ qualify-ci / prepare in 22s (ID 161980368483)
- qualify-ci / docs-build (ID 161980372907)
- qualify-ci / release-core-floor-smoke (ID 161980373330)
✓ qualify-ci / build-core / build-core in 7m31s (ID 161980670625)
✓ exercise in 24s (ID 161981303712)
✓ qualify-ci / ace-page-group-isolation in 1m22s (ID 161985300212)
* qualify-ci / visual-test (ID 161985300242)
  * Check TUI screenshots
* qualify-ci / perf-floors (ID 161985300249)
  * Run slow tests
* qualify-ci / lint (ID 161985300326)
  * Lint
✓ qualify-ci / tutorial-tests in 53s (ID 161985300433)
* qualify-ci / test (3.14) (ID 161985301325)
  * Run tests
* qualify-ci / test (3.12) (ID 161985301402)
  * Run tests (coverage leg)
* qualify-ci / test (3.13) (ID 161985301767)
  * Run tests
- qualify-ci / test-shard (ID 161985302964)

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
build: .github#4

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0prgyawAAAADIEJXDD3jTTLV/NHtypzd/TEFYMzExMDAwMTEyMDM1AEVkZ2U=
build: .github#7

! Failed to restore: Cache service responded with 400
build: .github#24

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, sdist): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-prepare: .github#9

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (macos-latest, sdist): .github#2

- Due to capacity constraints, jobs targeting macOS arm64 runners may experience longer queue times.
exercise-legs (macos-latest, sdist): .github#1

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, wheel): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (macos-latest, wheel): .github#2

- Due to capacity constraints, jobs targeting macOS arm64 runners may experience longer queue times.
exercise-legs (macos-latest, wheel): .github#1

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / prepare: .github#10

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / build-core / build-core: .github#5

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0uroyawAAAAAeCbgti9EiSLcPsxsHnyhXU1RCRURHRTA0MTQARWRnZQ==
qualify-ci / build-core / build-core: .github#7

! Failed to restore: Cache service responded with 400
qualify-ci / build-core / build-core: .github#25

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise: .github#4

Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0-2 Release · 52368636033
Triggered via workflow_dispatch about 16 minutes ago

JOBS
✓ identity in 1m3s (ID 161978774523)
✓ build in 47s (ID 161979467896)
✓ exercise-legs (ubuntu-latest, sdist) in 56s (ID 161979996237)
✓ qualify-prepare in 30s (ID 161979996267)
✓ exercise-legs (macos-latest, sdist) in 1m42s (ID 161979996313)
✓ exercise-legs (ubuntu-latest, wheel) in 1m2s (ID 161979996710)
✓ exercise-legs (macos-latest, wheel) in 2m7s (ID 161979996784)
- stash (ID 161979999383)
✓ qualify-ci / prepare in 22s (ID 161980368483)
- qualify-ci / docs-build (ID 161980372907)
- qualify-ci / release-core-floor-smoke (ID 161980373330)
✓ qualify-ci / build-core / build-core in 7m31s (ID 161980670625)
✓ exercise in 24s (ID 161981303712)
✓ qualify-ci / ace-page-group-isolation in 1m22s (ID 161985300212)
* qualify-ci / visual-test (ID 161985300242)
  * Check TUI screenshots
* qualify-ci / perf-floors (ID 161985300249)
  * Run slow tests
* qualify-ci / lint (ID 161985300326)
  * Lint
✓ qualify-ci / tutorial-tests in 53s (ID 161985300433)
* qualify-ci / test (3.14) (ID 161985301325)
  * Run tests
* qualify-ci / test (3.12) (ID 161985301402)
  * Run tests (coverage leg)
* qualify-ci / test (3.13) (ID 161985301767)
  * Run tests
- qualify-ci / test-shard (ID 161985302964)

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
build: .github#4

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0prgyawAAAADIEJXDD3jTTLV/NHtypzd/TEFYMzExMDAwMTEyMDM1AEVkZ2U=
build: .github#7

! Failed to restore: Cache service responded with 400
build: .github#24

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, sdist): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-prepare: .github#9

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (macos-latest, sdist): .github#2

- Due to capacity constraints, jobs targeting macOS arm64 runners may experience longer queue times.
exercise-legs (macos-latest, sdist): .github#1

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, wheel): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (macos-latest, wheel): .github#2

- Due to capacity constraints, jobs targeting macOS arm64 runners may experience longer queue times.
exercise-legs (macos-latest, wheel): .github#1

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / prepare: .github#10

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / build-core / build-core: .github#5

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0uroyawAAAAAeCbgti9EiSLcPsxsHnyhXU1RCRURHRTA0MTQARWRnZQ==
qualify-ci / build-core / build-core: .github#7

! Failed to restore: Cache service responded with 400
qualify-ci / build-core / build-core: .github#25

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise: .github#4

Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0-2 Release · 52368636033
Triggered via workflow_dispatch about 17 minutes ago

JOBS
✓ identity in 1m3s (ID 161978774523)
✓ build in 47s (ID 161979467896)
✓ exercise-legs (ubuntu-latest, sdist) in 56s (ID 161979996237)
✓ qualify-prepare in 30s (ID 161979996267)
✓ exercise-legs (macos-latest, sdist) in 1m42s (ID 161979996313)
✓ exercise-legs (ubuntu-latest, wheel) in 1m2s (ID 161979996710)
✓ exercise-legs (macos-latest, wheel) in 2m7s (ID 161979996784)
- stash (ID 161979999383)
✓ qualify-ci / prepare in 22s (ID 161980368483)
- qualify-ci / docs-build (ID 161980372907)
- qualify-ci / release-core-floor-smoke (ID 161980373330)
✓ qualify-ci / build-core / build-core in 7m31s (ID 161980670625)
✓ exercise in 24s (ID 161981303712)
✓ qualify-ci / ace-page-group-isolation in 1m22s (ID 161985300212)
* qualify-ci / visual-test (ID 161985300242)
  * Check TUI screenshots
* qualify-ci / perf-floors (ID 161985300249)
  * Run slow tests
* qualify-ci / lint (ID 161985300326)
  * Validate committed plans
✓ qualify-ci / tutorial-tests in 53s (ID 161985300433)
* qualify-ci / test (3.14) (ID 161985301325)
  * Run tests
* qualify-ci / test (3.12) (ID 161985301402)
  * Run tests (coverage leg)
* qualify-ci / test (3.13) (ID 161985301767)
  * Run tests
- qualify-ci / test-shard (ID 161985302964)

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
build: .github#4

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0prgyawAAAADIEJXDD3jTTLV/NHtypzd/TEFYMzExMDAwMTEyMDM1AEVkZ2U=
build: .github#7

! Failed to restore: Cache service responded with 400
build: .github#24

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, sdist): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-prepare: .github#9

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (macos-latest, sdist): .github#2

- Due to capacity constraints, jobs targeting macOS arm64 runners may experience longer queue times.
exercise-legs (macos-latest, sdist): .github#1

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, wheel): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (macos-latest, wheel): .github#2

- Due to capacity constraints, jobs targeting macOS arm64 runners may experience longer queue times.
exercise-legs (macos-latest, wheel): .github#1

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / prepare: .github#10

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / build-core / build-core: .github#5

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0uroyawAAAAAeCbgti9EiSLcPsxsHnyhXU1RCRURHRTA0MTQARWRnZQ==
qualify-ci / build-core / build-core: .github#7

! Failed to restore: Cache service responded with 400
qualify-ci / build-core / build-core: .github#25

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise: .github#4

Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0-2 Release · 52368636033
Triggered via workflow_dispatch about 18 minutes ago

JOBS
✓ identity in 1m3s (ID 161978774523)
✓ build in 47s (ID 161979467896)
✓ exercise-legs (ubuntu-latest, sdist) in 56s (ID 161979996237)
✓ qualify-prepare in 30s (ID 161979996267)
✓ exercise-legs (macos-latest, sdist) in 1m42s (ID 161979996313)
✓ exercise-legs (ubuntu-latest, wheel) in 1m2s (ID 161979996710)
✓ exercise-legs (macos-latest, wheel) in 2m7s (ID 161979996784)
- stash (ID 161979999383)
✓ qualify-ci / prepare in 22s (ID 161980368483)
- qualify-ci / docs-build (ID 161980372907)
- qualify-ci / release-core-floor-smoke (ID 161980373330)
✓ qualify-ci / build-core / build-core in 7m31s (ID 161980670625)
✓ exercise in 24s (ID 161981303712)
✓ qualify-ci / ace-page-group-isolation in 1m22s (ID 161985300212)
* qualify-ci / visual-test (ID 161985300242)
  * Check TUI screenshots
* qualify-ci / perf-floors (ID 161985300249)
  * Run slow tests
✓ qualify-ci / lint in 6m53s (ID 161985300326)
✓ qualify-ci / tutorial-tests in 53s (ID 161985300433)
* qualify-ci / test (3.14) (ID 161985301325)
  * Run tests
* qualify-ci / test (3.12) (ID 161985301402)
  * Run tests (coverage leg)
* qualify-ci / test (3.13) (ID 161985301767)
  * Run tests
- qualify-ci / test-shard (ID 161985302964)

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
build: .github#4

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0prgyawAAAADIEJXDD3jTTLV/NHtypzd/TEFYMzExMDAwMTEyMDM1AEVkZ2U=
build: .github#7

! Failed to restore: Cache service responded with 400
build: .github#24

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, sdist): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-prepare: .github#9

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (macos-latest, sdist): .github#2

- Due to capacity constraints, jobs targeting macOS arm64 runners may experience longer queue times.
exercise-legs (macos-latest, sdist): .github#1

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, wheel): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (macos-latest, wheel): .github#2

- Due to capacity constraints, jobs targeting macOS arm64 runners may experience longer queue times.
exercise-legs (macos-latest, wheel): .github#1

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / prepare: .github#10

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / build-core / build-core: .github#5

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0uroyawAAAAAeCbgti9EiSLcPsxsHnyhXU1RCRURHRTA0MTQARWRnZQ==
qualify-ci / build-core / build-core: .github#7

! Failed to restore: Cache service responded with 400
qualify-ci / build-core / build-core: .github#25

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise: .github#4

Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0-2 Release · 52368636033
Triggered via workflow_dispatch about 19 minutes ago

JOBS
✓ identity in 1m3s (ID 161978774523)
✓ build in 47s (ID 161979467896)
✓ exercise-legs (ubuntu-latest, sdist) in 56s (ID 161979996237)
✓ qualify-prepare in 30s (ID 161979996267)
✓ exercise-legs (macos-latest, sdist) in 1m42s (ID 161979996313)
✓ exercise-legs (ubuntu-latest, wheel) in 1m2s (ID 161979996710)
✓ exercise-legs (macos-latest, wheel) in 2m7s (ID 161979996784)
- stash (ID 161979999383)
✓ qualify-ci / prepare in 22s (ID 161980368483)
- qualify-ci / docs-build (ID 161980372907)
- qualify-ci / release-core-floor-smoke (ID 161980373330)
✓ qualify-ci / build-core / build-core in 7m31s (ID 161980670625)
✓ exercise in 24s (ID 161981303712)
✓ qualify-ci / ace-page-group-isolation in 1m22s (ID 161985300212)
* qualify-ci / visual-test (ID 161985300242)
  * Check TUI screenshots
* qualify-ci / perf-floors (ID 161985300249)
  * Upload launch floor-check report
✓ qualify-ci / lint in 6m53s (ID 161985300326)
✓ qualify-ci / tutorial-tests in 53s (ID 161985300433)
* qualify-ci / test (3.14) (ID 161985301325)
  * Run tests
* qualify-ci / test (3.12) (ID 161985301402)
  * Run tests (coverage leg)
* qualify-ci / test (3.13) (ID 161985301767)
  * Run tests
- qualify-ci / test-shard (ID 161985302964)

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
build: .github#4

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0prgyawAAAADIEJXDD3jTTLV/NHtypzd/TEFYMzExMDAwMTEyMDM1AEVkZ2U=
build: .github#7

! Failed to restore: Cache service responded with 400
build: .github#24

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, sdist): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-prepare: .github#9

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (macos-latest, sdist): .github#2

- Due to capacity constraints, jobs targeting macOS arm64 runners may experience longer queue times.
exercise-legs (macos-latest, sdist): .github#1

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, wheel): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (macos-latest, wheel): .github#2

- Due to capacity constraints, jobs targeting macOS arm64 runners may experience longer queue times.
exercise-legs (macos-latest, wheel): .github#1

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / prepare: .github#10

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / build-core / build-core: .github#5

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0uroyawAAAAAeCbgti9EiSLcPsxsHnyhXU1RCRURHRTA0MTQARWRnZQ==
qualify-ci / build-core / build-core: .github#7

! Failed to restore: Cache service responded with 400
qualify-ci / build-core / build-core: .github#25

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise: .github#4

Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0-2 Release · 52368636033
Triggered via workflow_dispatch about 20 minutes ago

JOBS
✓ identity in 1m3s (ID 161978774523)
✓ build in 47s (ID 161979467896)
✓ exercise-legs (ubuntu-latest, sdist) in 56s (ID 161979996237)
✓ qualify-prepare in 30s (ID 161979996267)
✓ exercise-legs (macos-latest, sdist) in 1m42s (ID 161979996313)
✓ exercise-legs (ubuntu-latest, wheel) in 1m2s (ID 161979996710)
✓ exercise-legs (macos-latest, wheel) in 2m7s (ID 161979996784)
- stash (ID 161979999383)
✓ qualify-ci / prepare in 22s (ID 161980368483)
- qualify-ci / docs-build (ID 161980372907)
- qualify-ci / release-core-floor-smoke (ID 161980373330)
✓ qualify-ci / build-core / build-core in 7m31s (ID 161980670625)
✓ exercise in 24s (ID 161981303712)
✓ qualify-ci / ace-page-group-isolation in 1m22s (ID 161985300212)
* qualify-ci / visual-test (ID 161985300242)
  * Check TUI screenshots
* qualify-ci / perf-floors (ID 161985300249)
  * Run bead scaled-corpus benchmark (record-only 4x)
✓ qualify-ci / lint in 6m53s (ID 161985300326)
✓ qualify-ci / tutorial-tests in 53s (ID 161985300433)
* qualify-ci / test (3.14) (ID 161985301325)
  * Run tests
* qualify-ci / test (3.12) (ID 161985301402)
  * Run tests (coverage leg)
* qualify-ci / test (3.13) (ID 161985301767)
  * Run tests
- qualify-ci / test-shard (ID 161985302964)

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
build: .github#4

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0prgyawAAAADIEJXDD3jTTLV/NHtypzd/TEFYMzExMDAwMTEyMDM1AEVkZ2U=
build: .github#7

! Failed to restore: Cache service responded with 400
build: .github#24

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, sdist): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-prepare: .github#9

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (macos-latest, sdist): .github#2

- Due to capacity constraints, jobs targeting macOS arm64 runners may experience longer queue times.
exercise-legs (macos-latest, sdist): .github#1

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, wheel): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (macos-latest, wheel): .github#2

- Due to capacity constraints, jobs targeting macOS arm64 runners may experience longer queue times.
exercise-legs (macos-latest, wheel): .github#1

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / prepare: .github#10

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / build-core / build-core: .github#5

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0uroyawAAAAAeCbgti9EiSLcPsxsHnyhXU1RCRURHRTA0MTQARWRnZQ==
qualify-ci / build-core / build-core: .github#7

! Failed to restore: Cache service responded with 400
qualify-ci / build-core / build-core: .github#25

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise: .github#4

Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0-2 Release · 52368636033
Triggered via workflow_dispatch about 21 minutes ago

JOBS
✓ identity in 1m3s (ID 161978774523)
✓ build in 47s (ID 161979467896)
✓ exercise-legs (ubuntu-latest, sdist) in 56s (ID 161979996237)
✓ qualify-prepare in 30s (ID 161979996267)
✓ exercise-legs (macos-latest, sdist) in 1m42s (ID 161979996313)
✓ exercise-legs (ubuntu-latest, wheel) in 1m2s (ID 161979996710)
✓ exercise-legs (macos-latest, wheel) in 2m7s (ID 161979996784)
- stash (ID 161979999383)
✓ qualify-ci / prepare in 22s (ID 161980368483)
- qualify-ci / docs-build (ID 161980372907)
- qualify-ci / release-core-floor-smoke (ID 161980373330)
✓ qualify-ci / build-core / build-core in 7m31s (ID 161980670625)
✓ exercise in 24s (ID 161981303712)
✓ qualify-ci / ace-page-group-isolation in 1m22s (ID 161985300212)
* qualify-ci / visual-test (ID 161985300242)
  * Check TUI screenshots
✓ qualify-ci / perf-floors in 10m17s (ID 161985300249)
✓ qualify-ci / lint in 6m53s (ID 161985300326)
✓ qualify-ci / tutorial-tests in 53s (ID 161985300433)
* qualify-ci / test (3.14) (ID 161985301325)
  * Run tests
* qualify-ci / test (3.12) (ID 161985301402)
  * Run tests (coverage leg)
* qualify-ci / test (3.13) (ID 161985301767)
  * Run tests
- qualify-ci / test-shard (ID 161985302964)

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
build: .github#4

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0prgyawAAAADIEJXDD3jTTLV/NHtypzd/TEFYMzExMDAwMTEyMDM1AEVkZ2U=
build: .github#7

! Failed to restore: Cache service responded with 400
build: .github#24

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, sdist): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-prepare: .github#9

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (macos-latest, sdist): .github#2

- Due to capacity constraints, jobs targeting macOS arm64 runners may experience longer queue times.
exercise-legs (macos-latest, sdist): .github#1

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, wheel): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (macos-latest, wheel): .github#2

- Due to capacity constraints, jobs targeting macOS arm64 runners may experience longer queue times.
exercise-legs (macos-latest, wheel): .github#1

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / prepare: .github#10

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / build-core / build-core: .github#5

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0uroyawAAAAAeCbgti9EiSLcPsxsHnyhXU1RCRURHRTA0MTQARWRnZQ==
qualify-ci / build-core / build-core: .github#7

! Failed to restore: Cache service responded with 400
qualify-ci / build-core / build-core: .github#25

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise: .github#4

Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0-2 Release · 52368636033
Triggered via workflow_dispatch about 22 minutes ago

JOBS
✓ identity in 1m3s (ID 161978774523)
✓ build in 47s (ID 161979467896)
✓ exercise-legs (ubuntu-latest, sdist) in 56s (ID 161979996237)
✓ qualify-prepare in 30s (ID 161979996267)
✓ exercise-legs (macos-latest, sdist) in 1m42s (ID 161979996313)
✓ exercise-legs (ubuntu-latest, wheel) in 1m2s (ID 161979996710)
✓ exercise-legs (macos-latest, wheel) in 2m7s (ID 161979996784)
- stash (ID 161979999383)
✓ qualify-ci / prepare in 22s (ID 161980368483)
- qualify-ci / docs-build (ID 161980372907)
- qualify-ci / release-core-floor-smoke (ID 161980373330)
✓ qualify-ci / build-core / build-core in 7m31s (ID 161980670625)
✓ exercise in 24s (ID 161981303712)
✓ qualify-ci / ace-page-group-isolation in 1m22s (ID 161985300212)
* qualify-ci / visual-test (ID 161985300242)
  * Check TUI screenshots
✓ qualify-ci / perf-floors in 10m17s (ID 161985300249)
✓ qualify-ci / lint in 6m53s (ID 161985300326)
✓ qualify-ci / tutorial-tests in 53s (ID 161985300433)
* qualify-ci / test (3.14) (ID 161985301325)
  * Run tests
* qualify-ci / test (3.12) (ID 161985301402)
  * Run tests (coverage leg)
* qualify-ci / test (3.13) (ID 161985301767)
  * Run tests
- qualify-ci / test-shard (ID 161985302964)

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
build: .github#4

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0prgyawAAAADIEJXDD3jTTLV/NHtypzd/TEFYMzExMDAwMTEyMDM1AEVkZ2U=
build: .github#7

! Failed to restore: Cache service responded with 400
build: .github#24

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, sdist): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-prepare: .github#9

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (macos-latest, sdist): .github#2

- Due to capacity constraints, jobs targeting macOS arm64 runners may experience longer queue times.
exercise-legs (macos-latest, sdist): .github#1

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, wheel): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (macos-latest, wheel): .github#2

- Due to capacity constraints, jobs targeting macOS arm64 runners may experience longer queue times.
exercise-legs (macos-latest, wheel): .github#1

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / prepare: .github#10

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / build-core / build-core: .github#5

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0uroyawAAAAAeCbgti9EiSLcPsxsHnyhXU1RCRURHRTA0MTQARWRnZQ==
qualify-ci / build-core / build-core: .github#7

! Failed to restore: Cache service responded with 400
qualify-ci / build-core / build-core: .github#25

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise: .github#4

Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0-2 Release · 52368636033
Triggered via workflow_dispatch about 23 minutes ago

JOBS
✓ identity in 1m3s (ID 161978774523)
✓ build in 47s (ID 161979467896)
✓ exercise-legs (ubuntu-latest, sdist) in 56s (ID 161979996237)
✓ qualify-prepare in 30s (ID 161979996267)
✓ exercise-legs (macos-latest, sdist) in 1m42s (ID 161979996313)
✓ exercise-legs (ubuntu-latest, wheel) in 1m2s (ID 161979996710)
✓ exercise-legs (macos-latest, wheel) in 2m7s (ID 161979996784)
- stash (ID 161979999383)
✓ qualify-ci / prepare in 22s (ID 161980368483)
- qualify-ci / docs-build (ID 161980372907)
- qualify-ci / release-core-floor-smoke (ID 161980373330)
✓ qualify-ci / build-core / build-core in 7m31s (ID 161980670625)
✓ exercise in 24s (ID 161981303712)
✓ qualify-ci / ace-page-group-isolation in 1m22s (ID 161985300212)
* qualify-ci / visual-test (ID 161985300242)
  * Check TUI screenshots
✓ qualify-ci / perf-floors in 10m17s (ID 161985300249)
✓ qualify-ci / lint in 6m53s (ID 161985300326)
✓ qualify-ci / tutorial-tests in 53s (ID 161985300433)
* qualify-ci / test (3.14) (ID 161985301325)
  * Run tests
* qualify-ci / test (3.12) (ID 161985301402)
  * Run tests (coverage leg)
* qualify-ci / test (3.13) (ID 161985301767)
  * Run tests
- qualify-ci / test-shard (ID 161985302964)

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
build: .github#4

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0prgyawAAAADIEJXDD3jTTLV/NHtypzd/TEFYMzExMDAwMTEyMDM1AEVkZ2U=
build: .github#7

! Failed to restore: Cache service responded with 400
build: .github#24

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, sdist): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-prepare: .github#9

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (macos-latest, sdist): .github#2

- Due to capacity constraints, jobs targeting macOS arm64 runners may experience longer queue times.
exercise-legs (macos-latest, sdist): .github#1

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, wheel): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (macos-latest, wheel): .github#2

- Due to capacity constraints, jobs targeting macOS arm64 runners may experience longer queue times.
exercise-legs (macos-latest, wheel): .github#1

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / prepare: .github#10

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / build-core / build-core: .github#5

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0uroyawAAAAAeCbgti9EiSLcPsxsHnyhXU1RCRURHRTA0MTQARWRnZQ==
qualify-ci / build-core / build-core: .github#7

! Failed to restore: Cache service responded with 400
qualify-ci / build-core / build-core: .github#25

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise: .github#4

Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0-2 Release · 52368636033
Triggered via workflow_dispatch about 24 minutes ago

JOBS
✓ identity in 1m3s (ID 161978774523)
✓ build in 47s (ID 161979467896)
✓ exercise-legs (ubuntu-latest, sdist) in 56s (ID 161979996237)
✓ qualify-prepare in 30s (ID 161979996267)
✓ exercise-legs (macos-latest, sdist) in 1m42s (ID 161979996313)
✓ exercise-legs (ubuntu-latest, wheel) in 1m2s (ID 161979996710)
✓ exercise-legs (macos-latest, wheel) in 2m7s (ID 161979996784)
- stash (ID 161979999383)
✓ qualify-ci / prepare in 22s (ID 161980368483)
- qualify-ci / docs-build (ID 161980372907)
- qualify-ci / release-core-floor-smoke (ID 161980373330)
✓ qualify-ci / build-core / build-core in 7m31s (ID 161980670625)
✓ exercise in 24s (ID 161981303712)
✓ qualify-ci / ace-page-group-isolation in 1m22s (ID 161985300212)
* qualify-ci / visual-test (ID 161985300242)
  * Check TUI screenshots
✓ qualify-ci / perf-floors in 10m17s (ID 161985300249)
✓ qualify-ci / lint in 6m53s (ID 161985300326)
✓ qualify-ci / tutorial-tests in 53s (ID 161985300433)
* qualify-ci / test (3.14) (ID 161985301325)
  * Run tests
* qualify-ci / test (3.12) (ID 161985301402)
  * Run tests (coverage leg)
* qualify-ci / test (3.13) (ID 161985301767)
  * Run tests
- qualify-ci / test-shard (ID 161985302964)

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
build: .github#4

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0prgyawAAAADIEJXDD3jTTLV/NHtypzd/TEFYMzExMDAwMTEyMDM1AEVkZ2U=
build: .github#7

! Failed to restore: Cache service responded with 400
build: .github#24

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, sdist): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-prepare: .github#9

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (macos-latest, sdist): .github#2

- Due to capacity constraints, jobs targeting macOS arm64 runners may experience longer queue times.
exercise-legs (macos-latest, sdist): .github#1

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, wheel): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (macos-latest, wheel): .github#2

- Due to capacity constraints, jobs targeting macOS arm64 runners may experience longer queue times.
exercise-legs (macos-latest, wheel): .github#1

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / prepare: .github#10

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / build-core / build-core: .github#5

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0uroyawAAAAAeCbgti9EiSLcPsxsHnyhXU1RCRURHRTA0MTQARWRnZQ==
qualify-ci / build-core / build-core: .github#7

! Failed to restore: Cache service responded with 400
qualify-ci / build-core / build-core: .github#25

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise: .github#4

Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0-2 Release · 52368636033
Triggered via workflow_dispatch about 25 minutes ago

JOBS
✓ identity in 1m3s (ID 161978774523)
✓ build in 47s (ID 161979467896)
✓ exercise-legs (ubuntu-latest, sdist) in 56s (ID 161979996237)
✓ qualify-prepare in 30s (ID 161979996267)
✓ exercise-legs (macos-latest, sdist) in 1m42s (ID 161979996313)
✓ exercise-legs (ubuntu-latest, wheel) in 1m2s (ID 161979996710)
✓ exercise-legs (macos-latest, wheel) in 2m7s (ID 161979996784)
- stash (ID 161979999383)
✓ qualify-ci / prepare in 22s (ID 161980368483)
- qualify-ci / docs-build (ID 161980372907)
- qualify-ci / release-core-floor-smoke (ID 161980373330)
✓ qualify-ci / build-core / build-core in 7m31s (ID 161980670625)
✓ exercise in 24s (ID 161981303712)
✓ qualify-ci / ace-page-group-isolation in 1m22s (ID 161985300212)
* qualify-ci / visual-test (ID 161985300242)
  * Check TUI screenshots
✓ qualify-ci / perf-floors in 10m17s (ID 161985300249)
✓ qualify-ci / lint in 6m53s (ID 161985300326)
✓ qualify-ci / tutorial-tests in 53s (ID 161985300433)
* qualify-ci / test (3.14) (ID 161985301325)
  * Run tests
* qualify-ci / test (3.12) (ID 161985301402)
  * Run tests (coverage leg)
* qualify-ci / test (3.13) (ID 161985301767)
  * Run tests
- qualify-ci / test-shard (ID 161985302964)

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
build: .github#4

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0prgyawAAAADIEJXDD3jTTLV/NHtypzd/TEFYMzExMDAwMTEyMDM1AEVkZ2U=
build: .github#7

! Failed to restore: Cache service responded with 400
build: .github#24

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, sdist): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-prepare: .github#9

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (macos-latest, sdist): .github#2

- Due to capacity constraints, jobs targeting macOS arm64 runners may experience longer queue times.
exercise-legs (macos-latest, sdist): .github#1

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, wheel): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (macos-latest, wheel): .github#2

- Due to capacity constraints, jobs targeting macOS arm64 runners may experience longer queue times.
exercise-legs (macos-latest, wheel): .github#1

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / prepare: .github#10

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / build-core / build-core: .github#5

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0uroyawAAAAAeCbgti9EiSLcPsxsHnyhXU1RCRURHRTA0MTQARWRnZQ==
qualify-ci / build-core / build-core: .github#7

! Failed to restore: Cache service responded with 400
qualify-ci / build-core / build-core: .github#25

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise: .github#4

Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0-2 Release · 52368636033
Triggered via workflow_dispatch about 26 minutes ago

JOBS
✓ identity in 1m3s (ID 161978774523)
✓ build in 47s (ID 161979467896)
✓ exercise-legs (ubuntu-latest, sdist) in 56s (ID 161979996237)
✓ qualify-prepare in 30s (ID 161979996267)
✓ exercise-legs (macos-latest, sdist) in 1m42s (ID 161979996313)
✓ exercise-legs (ubuntu-latest, wheel) in 1m2s (ID 161979996710)
✓ exercise-legs (macos-latest, wheel) in 2m7s (ID 161979996784)
- stash (ID 161979999383)
✓ qualify-ci / prepare in 22s (ID 161980368483)
- qualify-ci / docs-build (ID 161980372907)
- qualify-ci / release-core-floor-smoke (ID 161980373330)
✓ qualify-ci / build-core / build-core in 7m31s (ID 161980670625)
✓ exercise in 24s (ID 161981303712)
✓ qualify-ci / ace-page-group-isolation in 1m22s (ID 161985300212)
* qualify-ci / visual-test (ID 161985300242)
  * Check TUI screenshots
✓ qualify-ci / perf-floors in 10m17s (ID 161985300249)
✓ qualify-ci / lint in 6m53s (ID 161985300326)
✓ qualify-ci / tutorial-tests in 53s (ID 161985300433)
* qualify-ci / test (3.14) (ID 161985301325)
  * Run tests
* qualify-ci / test (3.12) (ID 161985301402)
  * Run tests (coverage leg)
* qualify-ci / test (3.13) (ID 161985301767)
  * Run tests
- qualify-ci / test-shard (ID 161985302964)

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
build: .github#4

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0prgyawAAAADIEJXDD3jTTLV/NHtypzd/TEFYMzExMDAwMTEyMDM1AEVkZ2U=
build: .github#7

! Failed to restore: Cache service responded with 400
build: .github#24

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, sdist): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-prepare: .github#9

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (macos-latest, sdist): .github#2

- Due to capacity constraints, jobs targeting macOS arm64 runners may experience longer queue times.
exercise-legs (macos-latest, sdist): .github#1

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, wheel): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (macos-latest, wheel): .github#2

- Due to capacity constraints, jobs targeting macOS arm64 runners may experience longer queue times.
exercise-legs (macos-latest, wheel): .github#1

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / prepare: .github#10

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / build-core / build-core: .github#5

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0uroyawAAAAAeCbgti9EiSLcPsxsHnyhXU1RCRURHRTA0MTQARWRnZQ==
qualify-ci / build-core / build-core: .github#7

! Failed to restore: Cache service responded with 400
qualify-ci / build-core / build-core: .github#25

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise: .github#4

Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0-2 Release · 52368636033
Triggered via workflow_dispatch about 27 minutes ago

JOBS
✓ identity in 1m3s (ID 161978774523)
✓ build in 47s (ID 161979467896)
✓ exercise-legs (ubuntu-latest, sdist) in 56s (ID 161979996237)
✓ qualify-prepare in 30s (ID 161979996267)
✓ exercise-legs (macos-latest, sdist) in 1m42s (ID 161979996313)
✓ exercise-legs (ubuntu-latest, wheel) in 1m2s (ID 161979996710)
✓ exercise-legs (macos-latest, wheel) in 2m7s (ID 161979996784)
- stash (ID 161979999383)
✓ qualify-ci / prepare in 22s (ID 161980368483)
- qualify-ci / docs-build (ID 161980372907)
- qualify-ci / release-core-floor-smoke (ID 161980373330)
✓ qualify-ci / build-core / build-core in 7m31s (ID 161980670625)
✓ exercise in 24s (ID 161981303712)
✓ qualify-ci / ace-page-group-isolation in 1m22s (ID 161985300212)
* qualify-ci / visual-test (ID 161985300242)
  * Check TUI screenshots
✓ qualify-ci / perf-floors in 10m17s (ID 161985300249)
✓ qualify-ci / lint in 6m53s (ID 161985300326)
✓ qualify-ci / tutorial-tests in 53s (ID 161985300433)
* qualify-ci / test (3.14) (ID 161985301325)
  * Run tests
* qualify-ci / test (3.12) (ID 161985301402)
  * Run tests (coverage leg)
* qualify-ci / test (3.13) (ID 161985301767)
  * Run tests
- qualify-ci / test-shard (ID 161985302964)

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
build: .github#4

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0prgyawAAAADIEJXDD3jTTLV/NHtypzd/TEFYMzExMDAwMTEyMDM1AEVkZ2U=
build: .github#7

! Failed to restore: Cache service responded with 400
build: .github#24

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, sdist): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-prepare: .github#9

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (macos-latest, sdist): .github#2

- Due to capacity constraints, jobs targeting macOS arm64 runners may experience longer queue times.
exercise-legs (macos-latest, sdist): .github#1

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, wheel): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (macos-latest, wheel): .github#2

- Due to capacity constraints, jobs targeting macOS arm64 runners may experience longer queue times.
exercise-legs (macos-latest, wheel): .github#1

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / prepare: .github#10

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / build-core / build-core: .github#5

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0uroyawAAAAAeCbgti9EiSLcPsxsHnyhXU1RCRURHRTA0MTQARWRnZQ==
qualify-ci / build-core / build-core: .github#7

! Failed to restore: Cache service responded with 400
qualify-ci / build-core / build-core: .github#25

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise: .github#4

Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0-2 Release · 52368636033
Triggered via workflow_dispatch about 28 minutes ago

JOBS
✓ identity in 1m3s (ID 161978774523)
✓ build in 47s (ID 161979467896)
✓ exercise-legs (ubuntu-latest, sdist) in 56s (ID 161979996237)
✓ qualify-prepare in 30s (ID 161979996267)
✓ exercise-legs (macos-latest, sdist) in 1m42s (ID 161979996313)
✓ exercise-legs (ubuntu-latest, wheel) in 1m2s (ID 161979996710)
✓ exercise-legs (macos-latest, wheel) in 2m7s (ID 161979996784)
- stash (ID 161979999383)
✓ qualify-ci / prepare in 22s (ID 161980368483)
- qualify-ci / docs-build (ID 161980372907)
- qualify-ci / release-core-floor-smoke (ID 161980373330)
✓ qualify-ci / build-core / build-core in 7m31s (ID 161980670625)
✓ exercise in 24s (ID 161981303712)
✓ qualify-ci / ace-page-group-isolation in 1m22s (ID 161985300212)
* qualify-ci / visual-test (ID 161985300242)
  * Check TUI screenshots
✓ qualify-ci / perf-floors in 10m17s (ID 161985300249)
✓ qualify-ci / lint in 6m53s (ID 161985300326)
✓ qualify-ci / tutorial-tests in 53s (ID 161985300433)
* qualify-ci / test (3.14) (ID 161985301325)
  * Run tests
* qualify-ci / test (3.12) (ID 161985301402)
  * Run tests (coverage leg)
* qualify-ci / test (3.13) (ID 161985301767)
  * Run tests
- qualify-ci / test-shard (ID 161985302964)

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
build: .github#4

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0prgyawAAAADIEJXDD3jTTLV/NHtypzd/TEFYMzExMDAwMTEyMDM1AEVkZ2U=
build: .github#7

! Failed to restore: Cache service responded with 400
build: .github#24

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, sdist): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-prepare: .github#9

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (macos-latest, sdist): .github#2

- Due to capacity constraints, jobs targeting macOS arm64 runners may experience longer queue times.
exercise-legs (macos-latest, sdist): .github#1

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, wheel): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (macos-latest, wheel): .github#2

- Due to capacity constraints, jobs targeting macOS arm64 runners may experience longer queue times.
exercise-legs (macos-latest, wheel): .github#1

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / prepare: .github#10

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / build-core / build-core: .github#5

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0uroyawAAAAAeCbgti9EiSLcPsxsHnyhXU1RCRURHRTA0MTQARWRnZQ==
qualify-ci / build-core / build-core: .github#7

! Failed to restore: Cache service responded with 400
qualify-ci / build-core / build-core: .github#25

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise: .github#4

Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0-2 Release · 52368636033
Triggered via workflow_dispatch about 29 minutes ago

JOBS
✓ identity in 1m3s (ID 161978774523)
✓ build in 47s (ID 161979467896)
✓ exercise-legs (ubuntu-latest, sdist) in 56s (ID 161979996237)
✓ qualify-prepare in 30s (ID 161979996267)
✓ exercise-legs (macos-latest, sdist) in 1m42s (ID 161979996313)
✓ exercise-legs (ubuntu-latest, wheel) in 1m2s (ID 161979996710)
✓ exercise-legs (macos-latest, wheel) in 2m7s (ID 161979996784)
- stash (ID 161979999383)
✓ qualify-ci / prepare in 22s (ID 161980368483)
- qualify-ci / docs-build (ID 161980372907)
- qualify-ci / release-core-floor-smoke (ID 161980373330)
✓ qualify-ci / build-core / build-core in 7m31s (ID 161980670625)
✓ exercise in 24s (ID 161981303712)
✓ qualify-ci / ace-page-group-isolation in 1m22s (ID 161985300212)
* qualify-ci / visual-test (ID 161985300242)
  * Check TUI screenshots
✓ qualify-ci / perf-floors in 10m17s (ID 161985300249)
✓ qualify-ci / lint in 6m53s (ID 161985300326)
✓ qualify-ci / tutorial-tests in 53s (ID 161985300433)
* qualify-ci / test (3.14) (ID 161985301325)
  * Run tests
* qualify-ci / test (3.12) (ID 161985301402)
  * Run tests (coverage leg)
* qualify-ci / test (3.13) (ID 161985301767)
  * Run tests
- qualify-ci / test-shard (ID 161985302964)

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
build: .github#4

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0prgyawAAAADIEJXDD3jTTLV/NHtypzd/TEFYMzExMDAwMTEyMDM1AEVkZ2U=
build: .github#7

! Failed to restore: Cache service responded with 400
build: .github#24

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, sdist): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-prepare: .github#9

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (macos-latest, sdist): .github#2

- Due to capacity constraints, jobs targeting macOS arm64 runners may experience longer queue times.
exercise-legs (macos-latest, sdist): .github#1

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, wheel): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (macos-latest, wheel): .github#2

- Due to capacity constraints, jobs targeting macOS arm64 runners may experience longer queue times.
exercise-legs (macos-latest, wheel): .github#1

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / prepare: .github#10

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / build-core / build-core: .github#5

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0uroyawAAAAAeCbgti9EiSLcPsxsHnyhXU1RCRURHRTA0MTQARWRnZQ==
qualify-ci / build-core / build-core: .github#7

! Failed to restore: Cache service responded with 400
qualify-ci / build-core / build-core: .github#25

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise: .github#4

Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0-2 Release · 52368636033
Triggered via workflow_dispatch about 30 minutes ago

JOBS
✓ identity in 1m3s (ID 161978774523)
✓ build in 47s (ID 161979467896)
✓ exercise-legs (ubuntu-latest, sdist) in 56s (ID 161979996237)
✓ qualify-prepare in 30s (ID 161979996267)
✓ exercise-legs (macos-latest, sdist) in 1m42s (ID 161979996313)
✓ exercise-legs (ubuntu-latest, wheel) in 1m2s (ID 161979996710)
✓ exercise-legs (macos-latest, wheel) in 2m7s (ID 161979996784)
- stash (ID 161979999383)
✓ qualify-ci / prepare in 22s (ID 161980368483)
- qualify-ci / docs-build (ID 161980372907)
- qualify-ci / release-core-floor-smoke (ID 161980373330)
✓ qualify-ci / build-core / build-core in 7m31s (ID 161980670625)
✓ exercise in 24s (ID 161981303712)
✓ qualify-ci / ace-page-group-isolation in 1m22s (ID 161985300212)
* qualify-ci / visual-test (ID 161985300242)
  * Check TUI screenshots
✓ qualify-ci / perf-floors in 10m17s (ID 161985300249)
✓ qualify-ci / lint in 6m53s (ID 161985300326)
✓ qualify-ci / tutorial-tests in 53s (ID 161985300433)
* qualify-ci / test (3.14) (ID 161985301325)
  * Run tests
* qualify-ci / test (3.12) (ID 161985301402)
  * Run tests (coverage leg)
* qualify-ci / test (3.13) (ID 161985301767)
  * Run tests
- qualify-ci / test-shard (ID 161985302964)

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
build: .github#4

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0prgyawAAAADIEJXDD3jTTLV/NHtypzd/TEFYMzExMDAwMTEyMDM1AEVkZ2U=
build: .github#7

! Failed to restore: Cache service responded with 400
build: .github#24

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, sdist): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-prepare: .github#9

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (macos-latest, sdist): .github#2

- Due to capacity constraints, jobs targeting macOS arm64 runners may experience longer queue times.
exercise-legs (macos-latest, sdist): .github#1

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, wheel): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (macos-latest, wheel): .github#2

- Due to capacity constraints, jobs targeting macOS arm64 runners may experience longer queue times.
exercise-legs (macos-latest, wheel): .github#1

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / prepare: .github#10

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / build-core / build-core: .github#5

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0uroyawAAAAAeCbgti9EiSLcPsxsHnyhXU1RCRURHRTA0MTQARWRnZQ==
qualify-ci / build-core / build-core: .github#7

! Failed to restore: Cache service responded with 400
qualify-ci / build-core / build-core: .github#25

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise: .github#4

Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0-2 Release · 52368636033
Triggered via workflow_dispatch about 31 minutes ago

JOBS
✓ identity in 1m3s (ID 161978774523)
✓ build in 47s (ID 161979467896)
✓ exercise-legs (ubuntu-latest, sdist) in 56s (ID 161979996237)
✓ qualify-prepare in 30s (ID 161979996267)
✓ exercise-legs (macos-latest, sdist) in 1m42s (ID 161979996313)
✓ exercise-legs (ubuntu-latest, wheel) in 1m2s (ID 161979996710)
✓ exercise-legs (macos-latest, wheel) in 2m7s (ID 161979996784)
- stash (ID 161979999383)
✓ qualify-ci / prepare in 22s (ID 161980368483)
- qualify-ci / docs-build (ID 161980372907)
- qualify-ci / release-core-floor-smoke (ID 161980373330)
✓ qualify-ci / build-core / build-core in 7m31s (ID 161980670625)
✓ exercise in 24s (ID 161981303712)
✓ qualify-ci / ace-page-group-isolation in 1m22s (ID 161985300212)
* qualify-ci / visual-test (ID 161985300242)
  * Check TUI screenshots
✓ qualify-ci / perf-floors in 10m17s (ID 161985300249)
✓ qualify-ci / lint in 6m53s (ID 161985300326)
✓ qualify-ci / tutorial-tests in 53s (ID 161985300433)
* qualify-ci / test (3.14) (ID 161985301325)
  * Run tests
* qualify-ci / test (3.12) (ID 161985301402)
  * Run tests (coverage leg)
* qualify-ci / test (3.13) (ID 161985301767)
  * Run tests
- qualify-ci / test-shard (ID 161985302964)

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
build: .github#4

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0prgyawAAAADIEJXDD3jTTLV/NHtypzd/TEFYMzExMDAwMTEyMDM1AEVkZ2U=
build: .github#7

! Failed to restore: Cache service responded with 400
build: .github#24

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, sdist): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-prepare: .github#9

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (macos-latest, sdist): .github#2

- Due to capacity constraints, jobs targeting macOS arm64 runners may experience longer queue times.
exercise-legs (macos-latest, sdist): .github#1

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, wheel): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (macos-latest, wheel): .github#2

- Due to capacity constraints, jobs targeting macOS arm64 runners may experience longer queue times.
exercise-legs (macos-latest, wheel): .github#1

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / prepare: .github#10

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / build-core / build-core: .github#5

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0uroyawAAAAAeCbgti9EiSLcPsxsHnyhXU1RCRURHRTA0MTQARWRnZQ==
qualify-ci / build-core / build-core: .github#7

! Failed to restore: Cache service responded with 400
qualify-ci / build-core / build-core: .github#25

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise: .github#4

Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0-2 Release · 52368636033
Triggered via workflow_dispatch about 32 minutes ago

JOBS
✓ identity in 1m3s (ID 161978774523)
✓ build in 47s (ID 161979467896)
✓ exercise-legs (ubuntu-latest, sdist) in 56s (ID 161979996237)
✓ qualify-prepare in 30s (ID 161979996267)
✓ exercise-legs (macos-latest, sdist) in 1m42s (ID 161979996313)
✓ exercise-legs (ubuntu-latest, wheel) in 1m2s (ID 161979996710)
✓ exercise-legs (macos-latest, wheel) in 2m7s (ID 161979996784)
- stash (ID 161979999383)
✓ qualify-ci / prepare in 22s (ID 161980368483)
- qualify-ci / docs-build (ID 161980372907)
- qualify-ci / release-core-floor-smoke (ID 161980373330)
✓ qualify-ci / build-core / build-core in 7m31s (ID 161980670625)
✓ exercise in 24s (ID 161981303712)
✓ qualify-ci / ace-page-group-isolation in 1m22s (ID 161985300212)
* qualify-ci / visual-test (ID 161985300242)
  * Check TUI screenshots
✓ qualify-ci / perf-floors in 10m17s (ID 161985300249)
✓ qualify-ci / lint in 6m53s (ID 161985300326)
✓ qualify-ci / tutorial-tests in 53s (ID 161985300433)
* qualify-ci / test (3.14) (ID 161985301325)
  * Run tests
* qualify-ci / test (3.12) (ID 161985301402)
  * Run tests (coverage leg)
* qualify-ci / test (3.13) (ID 161985301767)
  * Run tests
- qualify-ci / test-shard (ID 161985302964)

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
build: .github#4

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0prgyawAAAADIEJXDD3jTTLV/NHtypzd/TEFYMzExMDAwMTEyMDM1AEVkZ2U=
build: .github#7

! Failed to restore: Cache service responded with 400
build: .github#24

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, sdist): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-prepare: .github#9

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (macos-latest, sdist): .github#2

- Due to capacity constraints, jobs targeting macOS arm64 runners may experience longer queue times.
exercise-legs (macos-latest, sdist): .github#1

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, wheel): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (macos-latest, wheel): .github#2

- Due to capacity constraints, jobs targeting macOS arm64 runners may experience longer queue times.
exercise-legs (macos-latest, wheel): .github#1

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / prepare: .github#10

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / build-core / build-core: .github#5

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0uroyawAAAAAeCbgti9EiSLcPsxsHnyhXU1RCRURHRTA0MTQARWRnZQ==
qualify-ci / build-core / build-core: .github#7

! Failed to restore: Cache service responded with 400
qualify-ci / build-core / build-core: .github#25

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise: .github#4

Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0-2 Release · 52368636033
Triggered via workflow_dispatch about 33 minutes ago

JOBS
✓ identity in 1m3s (ID 161978774523)
✓ build in 47s (ID 161979467896)
✓ exercise-legs (ubuntu-latest, sdist) in 56s (ID 161979996237)
✓ qualify-prepare in 30s (ID 161979996267)
✓ exercise-legs (macos-latest, sdist) in 1m42s (ID 161979996313)
✓ exercise-legs (ubuntu-latest, wheel) in 1m2s (ID 161979996710)
✓ exercise-legs (macos-latest, wheel) in 2m7s (ID 161979996784)
- stash (ID 161979999383)
✓ qualify-ci / prepare in 22s (ID 161980368483)
- qualify-ci / docs-build (ID 161980372907)
- qualify-ci / release-core-floor-smoke (ID 161980373330)
✓ qualify-ci / build-core / build-core in 7m31s (ID 161980670625)
✓ exercise in 24s (ID 161981303712)
✓ qualify-ci / ace-page-group-isolation in 1m22s (ID 161985300212)
* qualify-ci / visual-test (ID 161985300242)
  * Check TUI screenshots
✓ qualify-ci / perf-floors in 10m17s (ID 161985300249)
✓ qualify-ci / lint in 6m53s (ID 161985300326)
✓ qualify-ci / tutorial-tests in 53s (ID 161985300433)
* qualify-ci / test (3.14) (ID 161985301325)
  * Run tests
* qualify-ci / test (3.12) (ID 161985301402)
  * Run tests (coverage leg)
* qualify-ci / test (3.13) (ID 161985301767)
  * Run tests
- qualify-ci / test-shard (ID 161985302964)

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
build: .github#4

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0prgyawAAAADIEJXDD3jTTLV/NHtypzd/TEFYMzExMDAwMTEyMDM1AEVkZ2U=
build: .github#7

! Failed to restore: Cache service responded with 400
build: .github#24

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, sdist): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-prepare: .github#9

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (macos-latest, sdist): .github#2

- Due to capacity constraints, jobs targeting macOS arm64 runners may experience longer queue times.
exercise-legs (macos-latest, sdist): .github#1

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, wheel): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (macos-latest, wheel): .github#2

- Due to capacity constraints, jobs targeting macOS arm64 runners may experience longer queue times.
exercise-legs (macos-latest, wheel): .github#1

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / prepare: .github#10

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / build-core / build-core: .github#5

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0uroyawAAAAAeCbgti9EiSLcPsxsHnyhXU1RCRURHRTA0MTQARWRnZQ==
qualify-ci / build-core / build-core: .github#7

! Failed to restore: Cache service responded with 400
qualify-ci / build-core / build-core: .github#25

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise: .github#4

Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0-2 Release · 52368636033
Triggered via workflow_dispatch about 34 minutes ago

JOBS
✓ identity in 1m3s (ID 161978774523)
✓ build in 47s (ID 161979467896)
✓ exercise-legs (ubuntu-latest, sdist) in 56s (ID 161979996237)
✓ qualify-prepare in 30s (ID 161979996267)
✓ exercise-legs (macos-latest, sdist) in 1m42s (ID 161979996313)
✓ exercise-legs (ubuntu-latest, wheel) in 1m2s (ID 161979996710)
✓ exercise-legs (macos-latest, wheel) in 2m7s (ID 161979996784)
- stash (ID 161979999383)
✓ qualify-ci / prepare in 22s (ID 161980368483)
- qualify-ci / docs-build (ID 161980372907)
- qualify-ci / release-core-floor-smoke (ID 161980373330)
✓ qualify-ci / build-core / build-core in 7m31s (ID 161980670625)
✓ exercise in 24s (ID 161981303712)
✓ qualify-ci / ace-page-group-isolation in 1m22s (ID 161985300212)
* qualify-ci / visual-test (ID 161985300242)
  * Check TUI screenshots
✓ qualify-ci / perf-floors in 10m17s (ID 161985300249)
✓ qualify-ci / lint in 6m53s (ID 161985300326)
✓ qualify-ci / tutorial-tests in 53s (ID 161985300433)
* qualify-ci / test (3.14) (ID 161985301325)
  * Run tests
* qualify-ci / test (3.12) (ID 161985301402)
  * Run tests (coverage leg)
* qualify-ci / test (3.13) (ID 161985301767)
  * Run tests
- qualify-ci / test-shard (ID 161985302964)

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
build: .github#4

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0prgyawAAAADIEJXDD3jTTLV/NHtypzd/TEFYMzExMDAwMTEyMDM1AEVkZ2U=
build: .github#7

! Failed to restore: Cache service responded with 400
build: .github#24

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, sdist): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-prepare: .github#9

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (macos-latest, sdist): .github#2

- Due to capacity constraints, jobs targeting macOS arm64 runners may experience longer queue times.
exercise-legs (macos-latest, sdist): .github#1

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, wheel): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (macos-latest, wheel): .github#2

- Due to capacity constraints, jobs targeting macOS arm64 runners may experience longer queue times.
exercise-legs (macos-latest, wheel): .github#1

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / prepare: .github#10

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / build-core / build-core: .github#5

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0uroyawAAAAAeCbgti9EiSLcPsxsHnyhXU1RCRURHRTA0MTQARWRnZQ==
qualify-ci / build-core / build-core: .github#7

! Failed to restore: Cache service responded with 400
qualify-ci / build-core / build-core: .github#25

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise: .github#4

Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0-2 Release · 52368636033
Triggered via workflow_dispatch about 36 minutes ago

JOBS
✓ identity in 1m3s (ID 161978774523)
✓ build in 47s (ID 161979467896)
✓ exercise-legs (ubuntu-latest, sdist) in 56s (ID 161979996237)
✓ qualify-prepare in 30s (ID 161979996267)
✓ exercise-legs (macos-latest, sdist) in 1m42s (ID 161979996313)
✓ exercise-legs (ubuntu-latest, wheel) in 1m2s (ID 161979996710)
✓ exercise-legs (macos-latest, wheel) in 2m7s (ID 161979996784)
- stash (ID 161979999383)
✓ qualify-ci / prepare in 22s (ID 161980368483)
- qualify-ci / docs-build (ID 161980372907)
- qualify-ci / release-core-floor-smoke (ID 161980373330)
✓ qualify-ci / build-core / build-core in 7m31s (ID 161980670625)
✓ exercise in 24s (ID 161981303712)
✓ qualify-ci / ace-page-group-isolation in 1m22s (ID 161985300212)
* qualify-ci / visual-test (ID 161985300242)
  * Check TUI screenshots
✓ qualify-ci / perf-floors in 10m17s (ID 161985300249)
✓ qualify-ci / lint in 6m53s (ID 161985300326)
✓ qualify-ci / tutorial-tests in 53s (ID 161985300433)
* qualify-ci / test (3.14) (ID 161985301325)
  * Run tests
* qualify-ci / test (3.12) (ID 161985301402)
  * Run tests (coverage leg)
* qualify-ci / test (3.13) (ID 161985301767)
  * Run tests
- qualify-ci / test-shard (ID 161985302964)

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
build: .github#4

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0prgyawAAAADIEJXDD3jTTLV/NHtypzd/TEFYMzExMDAwMTEyMDM1AEVkZ2U=
build: .github#7

! Failed to restore: Cache service responded with 400
build: .github#24

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, sdist): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-prepare: .github#9

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (macos-latest, sdist): .github#2

- Due to capacity constraints, jobs targeting macOS arm64 runners may experience longer queue times.
exercise-legs (macos-latest, sdist): .github#1

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, wheel): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (macos-latest, wheel): .github#2

- Due to capacity constraints, jobs targeting macOS arm64 runners may experience longer queue times.
exercise-legs (macos-latest, wheel): .github#1

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / prepare: .github#10

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / build-core / build-core: .github#5

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0uroyawAAAAAeCbgti9EiSLcPsxsHnyhXU1RCRURHRTA0MTQARWRnZQ==
qualify-ci / build-core / build-core: .github#7

! Failed to restore: Cache service responded with 400
qualify-ci / build-core / build-core: .github#25

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise: .github#4

Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0-2 Release · 52368636033
Triggered via workflow_dispatch about 37 minutes ago

JOBS
✓ identity in 1m3s (ID 161978774523)
✓ build in 47s (ID 161979467896)
✓ exercise-legs (ubuntu-latest, sdist) in 56s (ID 161979996237)
✓ qualify-prepare in 30s (ID 161979996267)
✓ exercise-legs (macos-latest, sdist) in 1m42s (ID 161979996313)
✓ exercise-legs (ubuntu-latest, wheel) in 1m2s (ID 161979996710)
✓ exercise-legs (macos-latest, wheel) in 2m7s (ID 161979996784)
- stash (ID 161979999383)
✓ qualify-ci / prepare in 22s (ID 161980368483)
- qualify-ci / docs-build (ID 161980372907)
- qualify-ci / release-core-floor-smoke (ID 161980373330)
✓ qualify-ci / build-core / build-core in 7m31s (ID 161980670625)
✓ exercise in 24s (ID 161981303712)
✓ qualify-ci / ace-page-group-isolation in 1m22s (ID 161985300212)
* qualify-ci / visual-test (ID 161985300242)
  * Check TUI screenshots
✓ qualify-ci / perf-floors in 10m17s (ID 161985300249)
✓ qualify-ci / lint in 6m53s (ID 161985300326)
✓ qualify-ci / tutorial-tests in 53s (ID 161985300433)
* qualify-ci / test (3.14) (ID 161985301325)
  * Run tests
* qualify-ci / test (3.12) (ID 161985301402)
  * Run tests (coverage leg)
* qualify-ci / test (3.13) (ID 161985301767)
  * Run tests
- qualify-ci / test-shard (ID 161985302964)

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
build: .github#4

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0prgyawAAAADIEJXDD3jTTLV/NHtypzd/TEFYMzExMDAwMTEyMDM1AEVkZ2U=
build: .github#7

! Failed to restore: Cache service responded with 400
build: .github#24

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, sdist): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-prepare: .github#9

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (macos-latest, sdist): .github#2

- Due to capacity constraints, jobs targeting macOS arm64 runners may experience longer queue times.
exercise-legs (macos-latest, sdist): .github#1

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, wheel): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (macos-latest, wheel): .github#2

- Due to capacity constraints, jobs targeting macOS arm64 runners may experience longer queue times.
exercise-legs (macos-latest, wheel): .github#1

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / prepare: .github#10

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / build-core / build-core: .github#5

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0uroyawAAAAAeCbgti9EiSLcPsxsHnyhXU1RCRURHRTA0MTQARWRnZQ==
qualify-ci / build-core / build-core: .github#7

! Failed to restore: Cache service responded with 400
qualify-ci / build-core / build-core: .github#25

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise: .github#4

Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0-2 Release · 52368636033
Triggered via workflow_dispatch about 38 minutes ago

JOBS
✓ identity in 1m3s (ID 161978774523)
✓ build in 47s (ID 161979467896)
✓ exercise-legs (ubuntu-latest, sdist) in 56s (ID 161979996237)
✓ qualify-prepare in 30s (ID 161979996267)
✓ exercise-legs (macos-latest, sdist) in 1m42s (ID 161979996313)
✓ exercise-legs (ubuntu-latest, wheel) in 1m2s (ID 161979996710)
✓ exercise-legs (macos-latest, wheel) in 2m7s (ID 161979996784)
- stash (ID 161979999383)
✓ qualify-ci / prepare in 22s (ID 161980368483)
- qualify-ci / docs-build (ID 161980372907)
- qualify-ci / release-core-floor-smoke (ID 161980373330)
✓ qualify-ci / build-core / build-core in 7m31s (ID 161980670625)
✓ exercise in 24s (ID 161981303712)
✓ qualify-ci / ace-page-group-isolation in 1m22s (ID 161985300212)
* qualify-ci / visual-test (ID 161985300242)
  * Check TUI screenshots
✓ qualify-ci / perf-floors in 10m17s (ID 161985300249)
✓ qualify-ci / lint in 6m53s (ID 161985300326)
✓ qualify-ci / tutorial-tests in 53s (ID 161985300433)
* qualify-ci / test (3.14) (ID 161985301325)
  * Run tests
* qualify-ci / test (3.12) (ID 161985301402)
  * Run tests (coverage leg)
* qualify-ci / test (3.13) (ID 161985301767)
  * Run tests
- qualify-ci / test-shard (ID 161985302964)

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
build: .github#4

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0prgyawAAAADIEJXDD3jTTLV/NHtypzd/TEFYMzExMDAwMTEyMDM1AEVkZ2U=
build: .github#7

! Failed to restore: Cache service responded with 400
build: .github#24

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, sdist): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-prepare: .github#9

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (macos-latest, sdist): .github#2

- Due to capacity constraints, jobs targeting macOS arm64 runners may experience longer queue times.
exercise-legs (macos-latest, sdist): .github#1

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, wheel): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (macos-latest, wheel): .github#2

- Due to capacity constraints, jobs targeting macOS arm64 runners may experience longer queue times.
exercise-legs (macos-latest, wheel): .github#1

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / prepare: .github#10

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / build-core / build-core: .github#5

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0uroyawAAAAAeCbgti9EiSLcPsxsHnyhXU1RCRURHRTA0MTQARWRnZQ==
qualify-ci / build-core / build-core: .github#7

! Failed to restore: Cache service responded with 400
qualify-ci / build-core / build-core: .github#25

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise: .github#4

Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0-2 Release · 52368636033
Triggered via workflow_dispatch about 39 minutes ago

JOBS
✓ identity in 1m3s (ID 161978774523)
✓ build in 47s (ID 161979467896)
✓ exercise-legs (ubuntu-latest, sdist) in 56s (ID 161979996237)
✓ qualify-prepare in 30s (ID 161979996267)
✓ exercise-legs (macos-latest, sdist) in 1m42s (ID 161979996313)
✓ exercise-legs (ubuntu-latest, wheel) in 1m2s (ID 161979996710)
✓ exercise-legs (macos-latest, wheel) in 2m7s (ID 161979996784)
- stash (ID 161979999383)
✓ qualify-ci / prepare in 22s (ID 161980368483)
- qualify-ci / docs-build (ID 161980372907)
- qualify-ci / release-core-floor-smoke (ID 161980373330)
✓ qualify-ci / build-core / build-core in 7m31s (ID 161980670625)
✓ exercise in 24s (ID 161981303712)
✓ qualify-ci / ace-page-group-isolation in 1m22s (ID 161985300212)
* qualify-ci / visual-test (ID 161985300242)
  * Check TUI screenshots
✓ qualify-ci / perf-floors in 10m17s (ID 161985300249)
✓ qualify-ci / lint in 6m53s (ID 161985300326)
✓ qualify-ci / tutorial-tests in 53s (ID 161985300433)
* qualify-ci / test (3.14) (ID 161985301325)
  * Run tests
* qualify-ci / test (3.12) (ID 161985301402)
  * Run tests (coverage leg)
* qualify-ci / test (3.13) (ID 161985301767)
  * Run tests
- qualify-ci / test-shard (ID 161985302964)

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
build: .github#4

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0prgyawAAAADIEJXDD3jTTLV/NHtypzd/TEFYMzExMDAwMTEyMDM1AEVkZ2U=
build: .github#7

! Failed to restore: Cache service responded with 400
build: .github#24

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, sdist): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-prepare: .github#9

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (macos-latest, sdist): .github#2

- Due to capacity constraints, jobs targeting macOS arm64 runners may experience longer queue times.
exercise-legs (macos-latest, sdist): .github#1

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, wheel): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (macos-latest, wheel): .github#2

- Due to capacity constraints, jobs targeting macOS arm64 runners may experience longer queue times.
exercise-legs (macos-latest, wheel): .github#1

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / prepare: .github#10

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / build-core / build-core: .github#5

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0uroyawAAAAAeCbgti9EiSLcPsxsHnyhXU1RCRURHRTA0MTQARWRnZQ==
qualify-ci / build-core / build-core: .github#7

! Failed to restore: Cache service responded with 400
qualify-ci / build-core / build-core: .github#25

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise: .github#4

Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0-2 Release · 52368636033
Triggered via workflow_dispatch about 40 minutes ago

JOBS
✓ identity in 1m3s (ID 161978774523)
✓ build in 47s (ID 161979467896)
✓ exercise-legs (ubuntu-latest, sdist) in 56s (ID 161979996237)
✓ qualify-prepare in 30s (ID 161979996267)
✓ exercise-legs (macos-latest, sdist) in 1m42s (ID 161979996313)
✓ exercise-legs (ubuntu-latest, wheel) in 1m2s (ID 161979996710)
✓ exercise-legs (macos-latest, wheel) in 2m7s (ID 161979996784)
- stash (ID 161979999383)
✓ qualify-ci / prepare in 22s (ID 161980368483)
- qualify-ci / docs-build (ID 161980372907)
- qualify-ci / release-core-floor-smoke (ID 161980373330)
✓ qualify-ci / build-core / build-core in 7m31s (ID 161980670625)
✓ exercise in 24s (ID 161981303712)
✓ qualify-ci / ace-page-group-isolation in 1m22s (ID 161985300212)
* qualify-ci / visual-test (ID 161985300242)
  * Check TUI screenshots
✓ qualify-ci / perf-floors in 10m17s (ID 161985300249)
✓ qualify-ci / lint in 6m53s (ID 161985300326)
✓ qualify-ci / tutorial-tests in 53s (ID 161985300433)
* qualify-ci / test (3.14) (ID 161985301325)
  * Run tests
* qualify-ci / test (3.12) (ID 161985301402)
  * Run tests (coverage leg)
* qualify-ci / test (3.13) (ID 161985301767)
  * Run tests
- qualify-ci / test-shard (ID 161985302964)

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
build: .github#4

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0prgyawAAAADIEJXDD3jTTLV/NHtypzd/TEFYMzExMDAwMTEyMDM1AEVkZ2U=
build: .github#7

! Failed to restore: Cache service responded with 400
build: .github#24

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, sdist): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-prepare: .github#9

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (macos-latest, sdist): .github#2

- Due to capacity constraints, jobs targeting macOS arm64 runners may experience longer queue times.
exercise-legs (macos-latest, sdist): .github#1

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, wheel): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (macos-latest, wheel): .github#2

- Due to capacity constraints, jobs targeting macOS arm64 runners may experience longer queue times.
exercise-legs (macos-latest, wheel): .github#1

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / prepare: .github#10

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / build-core / build-core: .github#5

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0uroyawAAAAAeCbgti9EiSLcPsxsHnyhXU1RCRURHRTA0MTQARWRnZQ==
qualify-ci / build-core / build-core: .github#7

! Failed to restore: Cache service responded with 400
qualify-ci / build-core / build-core: .github#25

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise: .github#4

Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0-2 Release · 52368636033
Triggered via workflow_dispatch about 41 minutes ago

JOBS
✓ identity in 1m3s (ID 161978774523)
✓ build in 47s (ID 161979467896)
✓ exercise-legs (ubuntu-latest, sdist) in 56s (ID 161979996237)
✓ qualify-prepare in 30s (ID 161979996267)
✓ exercise-legs (macos-latest, sdist) in 1m42s (ID 161979996313)
✓ exercise-legs (ubuntu-latest, wheel) in 1m2s (ID 161979996710)
✓ exercise-legs (macos-latest, wheel) in 2m7s (ID 161979996784)
- stash (ID 161979999383)
✓ qualify-ci / prepare in 22s (ID 161980368483)
- qualify-ci / docs-build (ID 161980372907)
- qualify-ci / release-core-floor-smoke (ID 161980373330)
✓ qualify-ci / build-core / build-core in 7m31s (ID 161980670625)
✓ exercise in 24s (ID 161981303712)
✓ qualify-ci / ace-page-group-isolation in 1m22s (ID 161985300212)
* qualify-ci / visual-test (ID 161985300242)
  * Check TUI screenshots
✓ qualify-ci / perf-floors in 10m17s (ID 161985300249)
✓ qualify-ci / lint in 6m53s (ID 161985300326)
✓ qualify-ci / tutorial-tests in 53s (ID 161985300433)
* qualify-ci / test (3.14) (ID 161985301325)
  * Run tests
* qualify-ci / test (3.12) (ID 161985301402)
  * Run tests (coverage leg)
* qualify-ci / test (3.13) (ID 161985301767)
  * Run tests
- qualify-ci / test-shard (ID 161985302964)

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
build: .github#4

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0prgyawAAAADIEJXDD3jTTLV/NHtypzd/TEFYMzExMDAwMTEyMDM1AEVkZ2U=
build: .github#7

! Failed to restore: Cache service responded with 400
build: .github#24

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, sdist): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-prepare: .github#9

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (macos-latest, sdist): .github#2

- Due to capacity constraints, jobs targeting macOS arm64 runners may experience longer queue times.
exercise-legs (macos-latest, sdist): .github#1

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, wheel): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (macos-latest, wheel): .github#2

- Due to capacity constraints, jobs targeting macOS arm64 runners may experience longer queue times.
exercise-legs (macos-latest, wheel): .github#1

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / prepare: .github#10

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / build-core / build-core: .github#5

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0uroyawAAAAAeCbgti9EiSLcPsxsHnyhXU1RCRURHRTA0MTQARWRnZQ==
qualify-ci / build-core / build-core: .github#7

! Failed to restore: Cache service responded with 400
qualify-ci / build-core / build-core: .github#25

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise: .github#4

Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0-2 Release · 52368636033
Triggered via workflow_dispatch about 42 minutes ago

JOBS
✓ identity in 1m3s (ID 161978774523)
✓ build in 47s (ID 161979467896)
✓ exercise-legs (ubuntu-latest, sdist) in 56s (ID 161979996237)
✓ qualify-prepare in 30s (ID 161979996267)
✓ exercise-legs (macos-latest, sdist) in 1m42s (ID 161979996313)
✓ exercise-legs (ubuntu-latest, wheel) in 1m2s (ID 161979996710)
✓ exercise-legs (macos-latest, wheel) in 2m7s (ID 161979996784)
- stash (ID 161979999383)
✓ qualify-ci / prepare in 22s (ID 161980368483)
- qualify-ci / docs-build (ID 161980372907)
- qualify-ci / release-core-floor-smoke (ID 161980373330)
✓ qualify-ci / build-core / build-core in 7m31s (ID 161980670625)
✓ exercise in 24s (ID 161981303712)
✓ qualify-ci / ace-page-group-isolation in 1m22s (ID 161985300212)
* qualify-ci / visual-test (ID 161985300242)
  * Check TUI screenshots
✓ qualify-ci / perf-floors in 10m17s (ID 161985300249)
✓ qualify-ci / lint in 6m53s (ID 161985300326)
✓ qualify-ci / tutorial-tests in 53s (ID 161985300433)
* qualify-ci / test (3.14) (ID 161985301325)
  * Run tests
* qualify-ci / test (3.12) (ID 161985301402)
  * Run tests (coverage leg)
* qualify-ci / test (3.13) (ID 161985301767)
  * Run tests
- qualify-ci / test-shard (ID 161985302964)

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
build: .github#4

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0prgyawAAAADIEJXDD3jTTLV/NHtypzd/TEFYMzExMDAwMTEyMDM1AEVkZ2U=
build: .github#7

! Failed to restore: Cache service responded with 400
build: .github#24

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, sdist): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-prepare: .github#9

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (macos-latest, sdist): .github#2

- Due to capacity constraints, jobs targeting macOS arm64 runners may experience longer queue times.
exercise-legs (macos-latest, sdist): .github#1

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, wheel): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (macos-latest, wheel): .github#2

- Due to capacity constraints, jobs targeting macOS arm64 runners may experience longer queue times.
exercise-legs (macos-latest, wheel): .github#1

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / prepare: .github#10

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / build-core / build-core: .github#5

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0uroyawAAAAAeCbgti9EiSLcPsxsHnyhXU1RCRURHRTA0MTQARWRnZQ==
qualify-ci / build-core / build-core: .github#7

! Failed to restore: Cache service responded with 400
qualify-ci / build-core / build-core: .github#25

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise: .github#4

Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0-2 Release · 52368636033
Triggered via workflow_dispatch about 43 minutes ago

JOBS
✓ identity in 1m3s (ID 161978774523)
✓ build in 47s (ID 161979467896)
✓ exercise-legs (ubuntu-latest, sdist) in 56s (ID 161979996237)
✓ qualify-prepare in 30s (ID 161979996267)
✓ exercise-legs (macos-latest, sdist) in 1m42s (ID 161979996313)
✓ exercise-legs (ubuntu-latest, wheel) in 1m2s (ID 161979996710)
✓ exercise-legs (macos-latest, wheel) in 2m7s (ID 161979996784)
- stash (ID 161979999383)
✓ qualify-ci / prepare in 22s (ID 161980368483)
- qualify-ci / docs-build (ID 161980372907)
- qualify-ci / release-core-floor-smoke (ID 161980373330)
✓ qualify-ci / build-core / build-core in 7m31s (ID 161980670625)
✓ exercise in 24s (ID 161981303712)
✓ qualify-ci / ace-page-group-isolation in 1m22s (ID 161985300212)
* qualify-ci / visual-test (ID 161985300242)
  * Check TUI screenshots
✓ qualify-ci / perf-floors in 10m17s (ID 161985300249)
✓ qualify-ci / lint in 6m53s (ID 161985300326)
✓ qualify-ci / tutorial-tests in 53s (ID 161985300433)
* qualify-ci / test (3.14) (ID 161985301325)
  * Run tests
* qualify-ci / test (3.12) (ID 161985301402)
  * Run tests (coverage leg)
* qualify-ci / test (3.13) (ID 161985301767)
  * Run tests
- qualify-ci / test-shard (ID 161985302964)

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
build: .github#4

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0prgyawAAAADIEJXDD3jTTLV/NHtypzd/TEFYMzExMDAwMTEyMDM1AEVkZ2U=
build: .github#7

! Failed to restore: Cache service responded with 400
build: .github#24

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, sdist): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-prepare: .github#9

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (macos-latest, sdist): .github#2

- Due to capacity constraints, jobs targeting macOS arm64 runners may experience longer queue times.
exercise-legs (macos-latest, sdist): .github#1

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, wheel): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (macos-latest, wheel): .github#2

- Due to capacity constraints, jobs targeting macOS arm64 runners may experience longer queue times.
exercise-legs (macos-latest, wheel): .github#1

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / prepare: .github#10

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / build-core / build-core: .github#5

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0uroyawAAAAAeCbgti9EiSLcPsxsHnyhXU1RCRURHRTA0MTQARWRnZQ==
qualify-ci / build-core / build-core: .github#7

! Failed to restore: Cache service responded with 400
qualify-ci / build-core / build-core: .github#25

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise: .github#4

Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0-2 Release · 52368636033
Triggered via workflow_dispatch about 44 minutes ago

JOBS
✓ identity in 1m3s (ID 161978774523)
✓ build in 47s (ID 161979467896)
✓ exercise-legs (ubuntu-latest, sdist) in 56s (ID 161979996237)
✓ qualify-prepare in 30s (ID 161979996267)
✓ exercise-legs (macos-latest, sdist) in 1m42s (ID 161979996313)
✓ exercise-legs (ubuntu-latest, wheel) in 1m2s (ID 161979996710)
✓ exercise-legs (macos-latest, wheel) in 2m7s (ID 161979996784)
- stash (ID 161979999383)
✓ qualify-ci / prepare in 22s (ID 161980368483)
- qualify-ci / docs-build (ID 161980372907)
- qualify-ci / release-core-floor-smoke (ID 161980373330)
✓ qualify-ci / build-core / build-core in 7m31s (ID 161980670625)
✓ exercise in 24s (ID 161981303712)
✓ qualify-ci / ace-page-group-isolation in 1m22s (ID 161985300212)
* qualify-ci / visual-test (ID 161985300242)
  * Check TUI screenshots
✓ qualify-ci / perf-floors in 10m17s (ID 161985300249)
✓ qualify-ci / lint in 6m53s (ID 161985300326)
✓ qualify-ci / tutorial-tests in 53s (ID 161985300433)
* qualify-ci / test (3.14) (ID 161985301325)
  * Run tests
* qualify-ci / test (3.12) (ID 161985301402)
  * Run tests (coverage leg)
* qualify-ci / test (3.13) (ID 161985301767)
  * Run tests
- qualify-ci / test-shard (ID 161985302964)

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
build: .github#4

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0prgyawAAAADIEJXDD3jTTLV/NHtypzd/TEFYMzExMDAwMTEyMDM1AEVkZ2U=
build: .github#7

! Failed to restore: Cache service responded with 400
build: .github#24

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, sdist): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-prepare: .github#9

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (macos-latest, sdist): .github#2

- Due to capacity constraints, jobs targeting macOS arm64 runners may experience longer queue times.
exercise-legs (macos-latest, sdist): .github#1

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, wheel): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (macos-latest, wheel): .github#2

- Due to capacity constraints, jobs targeting macOS arm64 runners may experience longer queue times.
exercise-legs (macos-latest, wheel): .github#1

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / prepare: .github#10

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / build-core / build-core: .github#5

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0uroyawAAAAAeCbgti9EiSLcPsxsHnyhXU1RCRURHRTA0MTQARWRnZQ==
qualify-ci / build-core / build-core: .github#7

! Failed to restore: Cache service responded with 400
qualify-ci / build-core / build-core: .github#25

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise: .github#4

Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0-2 Release · 52368636033
Triggered via workflow_dispatch about 45 minutes ago

JOBS
✓ identity in 1m3s (ID 161978774523)
✓ build in 47s (ID 161979467896)
✓ exercise-legs (ubuntu-latest, sdist) in 56s (ID 161979996237)
✓ qualify-prepare in 30s (ID 161979996267)
✓ exercise-legs (macos-latest, sdist) in 1m42s (ID 161979996313)
✓ exercise-legs (ubuntu-latest, wheel) in 1m2s (ID 161979996710)
✓ exercise-legs (macos-latest, wheel) in 2m7s (ID 161979996784)
- stash (ID 161979999383)
✓ qualify-ci / prepare in 22s (ID 161980368483)
- qualify-ci / docs-build (ID 161980372907)
- qualify-ci / release-core-floor-smoke (ID 161980373330)
✓ qualify-ci / build-core / build-core in 7m31s (ID 161980670625)
✓ exercise in 24s (ID 161981303712)
✓ qualify-ci / ace-page-group-isolation in 1m22s (ID 161985300212)
* qualify-ci / visual-test (ID 161985300242)
  * Check TUI screenshots
✓ qualify-ci / perf-floors in 10m17s (ID 161985300249)
✓ qualify-ci / lint in 6m53s (ID 161985300326)
✓ qualify-ci / tutorial-tests in 53s (ID 161985300433)
* qualify-ci / test (3.14) (ID 161985301325)
  * Run tests
* qualify-ci / test (3.12) (ID 161985301402)
  * Run tests (coverage leg)
* qualify-ci / test (3.13) (ID 161985301767)
  * Run tests
- qualify-ci / test-shard (ID 161985302964)

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
build: .github#4

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0prgyawAAAADIEJXDD3jTTLV/NHtypzd/TEFYMzExMDAwMTEyMDM1AEVkZ2U=
build: .github#7

! Failed to restore: Cache service responded with 400
build: .github#24

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, sdist): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-prepare: .github#9

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (macos-latest, sdist): .github#2

- Due to capacity constraints, jobs targeting macOS arm64 runners may experience longer queue times.
exercise-legs (macos-latest, sdist): .github#1

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, wheel): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (macos-latest, wheel): .github#2

- Due to capacity constraints, jobs targeting macOS arm64 runners may experience longer queue times.
exercise-legs (macos-latest, wheel): .github#1

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / prepare: .github#10

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / build-core / build-core: .github#5

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0uroyawAAAAAeCbgti9EiSLcPsxsHnyhXU1RCRURHRTA0MTQARWRnZQ==
qualify-ci / build-core / build-core: .github#7

! Failed to restore: Cache service responded with 400
qualify-ci / build-core / build-core: .github#25

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise: .github#4

Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0-2 Release · 52368636033
Triggered via workflow_dispatch about 46 minutes ago

JOBS
✓ identity in 1m3s (ID 161978774523)
✓ build in 47s (ID 161979467896)
✓ exercise-legs (ubuntu-latest, sdist) in 56s (ID 161979996237)
✓ qualify-prepare in 30s (ID 161979996267)
✓ exercise-legs (macos-latest, sdist) in 1m42s (ID 161979996313)
✓ exercise-legs (ubuntu-latest, wheel) in 1m2s (ID 161979996710)
✓ exercise-legs (macos-latest, wheel) in 2m7s (ID 161979996784)
- stash (ID 161979999383)
✓ qualify-ci / prepare in 22s (ID 161980368483)
- qualify-ci / docs-build (ID 161980372907)
- qualify-ci / release-core-floor-smoke (ID 161980373330)
✓ qualify-ci / build-core / build-core in 7m31s (ID 161980670625)
✓ exercise in 24s (ID 161981303712)
✓ qualify-ci / ace-page-group-isolation in 1m22s (ID 161985300212)
* qualify-ci / visual-test (ID 161985300242)
  * Upload first-attempt diffs
✓ qualify-ci / perf-floors in 10m17s (ID 161985300249)
✓ qualify-ci / lint in 6m53s (ID 161985300326)
✓ qualify-ci / tutorial-tests in 53s (ID 161985300433)
* qualify-ci / test (3.14) (ID 161985301325)
  * Run tests
* qualify-ci / test (3.12) (ID 161985301402)
  * Run tests (coverage leg)
* qualify-ci / test (3.13) (ID 161985301767)
  * Run tests
- qualify-ci / test-shard (ID 161985302964)

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
build: .github#4

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0prgyawAAAADIEJXDD3jTTLV/NHtypzd/TEFYMzExMDAwMTEyMDM1AEVkZ2U=
build: .github#7

! Failed to restore: Cache service responded with 400
build: .github#24

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, sdist): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-prepare: .github#9

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (macos-latest, sdist): .github#2

- Due to capacity constraints, jobs targeting macOS arm64 runners may experience longer queue times.
exercise-legs (macos-latest, sdist): .github#1

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, wheel): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (macos-latest, wheel): .github#2

- Due to capacity constraints, jobs targeting macOS arm64 runners may experience longer queue times.
exercise-legs (macos-latest, wheel): .github#1

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / prepare: .github#10

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / build-core / build-core: .github#5

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0uroyawAAAAAeCbgti9EiSLcPsxsHnyhXU1RCRURHRTA0MTQARWRnZQ==
qualify-ci / build-core / build-core: .github#7

! Failed to restore: Cache service responded with 400
qualify-ci / build-core / build-core: .github#25

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise: .github#4

Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0-2 Release · 52368636033
Triggered via workflow_dispatch about 47 minutes ago

JOBS
✓ identity in 1m3s (ID 161978774523)
✓ build in 47s (ID 161979467896)
✓ exercise-legs (ubuntu-latest, sdist) in 56s (ID 161979996237)
✓ qualify-prepare in 30s (ID 161979996267)
✓ exercise-legs (macos-latest, sdist) in 1m42s (ID 161979996313)
✓ exercise-legs (ubuntu-latest, wheel) in 1m2s (ID 161979996710)
✓ exercise-legs (macos-latest, wheel) in 2m7s (ID 161979996784)
- stash (ID 161979999383)
✓ qualify-ci / prepare in 22s (ID 161980368483)
- qualify-ci / docs-build (ID 161980372907)
- qualify-ci / release-core-floor-smoke (ID 161980373330)
✓ qualify-ci / build-core / build-core in 7m31s (ID 161980670625)
✓ exercise in 24s (ID 161981303712)
✓ qualify-ci / ace-page-group-isolation in 1m22s (ID 161985300212)
✓ qualify-ci / visual-test in 35m6s (ID 161985300242)
✓ qualify-ci / perf-floors in 10m17s (ID 161985300249)
✓ qualify-ci / lint in 6m53s (ID 161985300326)
✓ qualify-ci / tutorial-tests in 53s (ID 161985300433)
* qualify-ci / test (3.14) (ID 161985301325)
  * Run tests
* qualify-ci / test (3.12) (ID 161985301402)
  * Run tests (coverage leg)
* qualify-ci / test (3.13) (ID 161985301767)
  * Run tests
- qualify-ci / test-shard (ID 161985302964)

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
build: .github#4

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0prgyawAAAADIEJXDD3jTTLV/NHtypzd/TEFYMzExMDAwMTEyMDM1AEVkZ2U=
build: .github#7

! Failed to restore: Cache service responded with 400
build: .github#24

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, sdist): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-prepare: .github#9

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (macos-latest, sdist): .github#2

- Due to capacity constraints, jobs targeting macOS arm64 runners may experience longer queue times.
exercise-legs (macos-latest, sdist): .github#1

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, wheel): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (macos-latest, wheel): .github#2

- Due to capacity constraints, jobs targeting macOS arm64 runners may experience longer queue times.
exercise-legs (macos-latest, wheel): .github#1

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / prepare: .github#10

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / build-core / build-core: .github#5

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0uroyawAAAAAeCbgti9EiSLcPsxsHnyhXU1RCRURHRTA0MTQARWRnZQ==
qualify-ci / build-core / build-core: .github#7

! Failed to restore: Cache service responded with 400
qualify-ci / build-core / build-core: .github#25

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise: .github#4

Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0-2 Release · 52368636033
Triggered via workflow_dispatch about 48 minutes ago

JOBS
✓ identity in 1m3s (ID 161978774523)
✓ build in 47s (ID 161979467896)
✓ exercise-legs (ubuntu-latest, sdist) in 56s (ID 161979996237)
✓ qualify-prepare in 30s (ID 161979996267)
✓ exercise-legs (macos-latest, sdist) in 1m42s (ID 161979996313)
✓ exercise-legs (ubuntu-latest, wheel) in 1m2s (ID 161979996710)
✓ exercise-legs (macos-latest, wheel) in 2m7s (ID 161979996784)
- stash (ID 161979999383)
✓ qualify-ci / prepare in 22s (ID 161980368483)
- qualify-ci / docs-build (ID 161980372907)
- qualify-ci / release-core-floor-smoke (ID 161980373330)
✓ qualify-ci / build-core / build-core in 7m31s (ID 161980670625)
✓ exercise in 24s (ID 161981303712)
✓ qualify-ci / ace-page-group-isolation in 1m22s (ID 161985300212)
✓ qualify-ci / visual-test in 35m6s (ID 161985300242)
✓ qualify-ci / perf-floors in 10m17s (ID 161985300249)
✓ qualify-ci / lint in 6m53s (ID 161985300326)
✓ qualify-ci / tutorial-tests in 53s (ID 161985300433)
* qualify-ci / test (3.14) (ID 161985301325)
  * Run tests
* qualify-ci / test (3.12) (ID 161985301402)
  * Run tests (coverage leg)
* qualify-ci / test (3.13) (ID 161985301767)
  * Run tests
- qualify-ci / test-shard (ID 161985302964)

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
build: .github#4

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0prgyawAAAADIEJXDD3jTTLV/NHtypzd/TEFYMzExMDAwMTEyMDM1AEVkZ2U=
build: .github#7

! Failed to restore: Cache service responded with 400
build: .github#24

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, sdist): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-prepare: .github#9

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (macos-latest, sdist): .github#2

- Due to capacity constraints, jobs targeting macOS arm64 runners may experience longer queue times.
exercise-legs (macos-latest, sdist): .github#1

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, wheel): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (macos-latest, wheel): .github#2

- Due to capacity constraints, jobs targeting macOS arm64 runners may experience longer queue times.
exercise-legs (macos-latest, wheel): .github#1

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / prepare: .github#10

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / build-core / build-core: .github#5

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0uroyawAAAAAeCbgti9EiSLcPsxsHnyhXU1RCRURHRTA0MTQARWRnZQ==
qualify-ci / build-core / build-core: .github#7

! Failed to restore: Cache service responded with 400
qualify-ci / build-core / build-core: .github#25

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise: .github#4

Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0-2 Release · 52368636033
Triggered via workflow_dispatch about 49 minutes ago

JOBS
✓ identity in 1m3s (ID 161978774523)
✓ build in 47s (ID 161979467896)
✓ exercise-legs (ubuntu-latest, sdist) in 56s (ID 161979996237)
✓ qualify-prepare in 30s (ID 161979996267)
✓ exercise-legs (macos-latest, sdist) in 1m42s (ID 161979996313)
✓ exercise-legs (ubuntu-latest, wheel) in 1m2s (ID 161979996710)
✓ exercise-legs (macos-latest, wheel) in 2m7s (ID 161979996784)
- stash (ID 161979999383)
✓ qualify-ci / prepare in 22s (ID 161980368483)
- qualify-ci / docs-build (ID 161980372907)
- qualify-ci / release-core-floor-smoke (ID 161980373330)
✓ qualify-ci / build-core / build-core in 7m31s (ID 161980670625)
✓ exercise in 24s (ID 161981303712)
✓ qualify-ci / ace-page-group-isolation in 1m22s (ID 161985300212)
✓ qualify-ci / visual-test in 35m6s (ID 161985300242)
✓ qualify-ci / perf-floors in 10m17s (ID 161985300249)
✓ qualify-ci / lint in 6m53s (ID 161985300326)
✓ qualify-ci / tutorial-tests in 53s (ID 161985300433)
* qualify-ci / test (3.14) (ID 161985301325)
  * Run tests
* qualify-ci / test (3.12) (ID 161985301402)
  * Run tests (coverage leg)
* qualify-ci / test (3.13) (ID 161985301767)
  * Run tests
- qualify-ci / test-shard (ID 161985302964)

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
build: .github#4

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0prgyawAAAADIEJXDD3jTTLV/NHtypzd/TEFYMzExMDAwMTEyMDM1AEVkZ2U=
build: .github#7

! Failed to restore: Cache service responded with 400
build: .github#24

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, sdist): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-prepare: .github#9

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (macos-latest, sdist): .github#2

- Due to capacity constraints, jobs targeting macOS arm64 runners may experience longer queue times.
exercise-legs (macos-latest, sdist): .github#1

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, wheel): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (macos-latest, wheel): .github#2

- Due to capacity constraints, jobs targeting macOS arm64 runners may experience longer queue times.
exercise-legs (macos-latest, wheel): .github#1

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / prepare: .github#10

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / build-core / build-core: .github#5

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0uroyawAAAAAeCbgti9EiSLcPsxsHnyhXU1RCRURHRTA0MTQARWRnZQ==
qualify-ci / build-core / build-core: .github#7

! Failed to restore: Cache service responded with 400
qualify-ci / build-core / build-core: .github#25

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise: .github#4

Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0-2 Release · 52368636033
Triggered via workflow_dispatch about 50 minutes ago

JOBS
✓ identity in 1m3s (ID 161978774523)
✓ build in 47s (ID 161979467896)
✓ exercise-legs (ubuntu-latest, sdist) in 56s (ID 161979996237)
✓ qualify-prepare in 30s (ID 161979996267)
✓ exercise-legs (macos-latest, sdist) in 1m42s (ID 161979996313)
✓ exercise-legs (ubuntu-latest, wheel) in 1m2s (ID 161979996710)
✓ exercise-legs (macos-latest, wheel) in 2m7s (ID 161979996784)
- stash (ID 161979999383)
✓ qualify-ci / prepare in 22s (ID 161980368483)
- qualify-ci / docs-build (ID 161980372907)
- qualify-ci / release-core-floor-smoke (ID 161980373330)
✓ qualify-ci / build-core / build-core in 7m31s (ID 161980670625)
✓ exercise in 24s (ID 161981303712)
✓ qualify-ci / ace-page-group-isolation in 1m22s (ID 161985300212)
✓ qualify-ci / visual-test in 35m6s (ID 161985300242)
✓ qualify-ci / perf-floors in 10m17s (ID 161985300249)
✓ qualify-ci / lint in 6m53s (ID 161985300326)
✓ qualify-ci / tutorial-tests in 53s (ID 161985300433)
* qualify-ci / test (3.14) (ID 161985301325)
  * Run tests
* qualify-ci / test (3.12) (ID 161985301402)
  * Run tests (coverage leg)
* qualify-ci / test (3.13) (ID 161985301767)
  * Run tests
- qualify-ci / test-shard (ID 161985302964)

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
build: .github#4

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0prgyawAAAADIEJXDD3jTTLV/NHtypzd/TEFYMzExMDAwMTEyMDM1AEVkZ2U=
build: .github#7

! Failed to restore: Cache service responded with 400
build: .github#24

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, sdist): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-prepare: .github#9

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (macos-latest, sdist): .github#2

- Due to capacity constraints, jobs targeting macOS arm64 runners may experience longer queue times.
exercise-legs (macos-latest, sdist): .github#1

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, wheel): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (macos-latest, wheel): .github#2

- Due to capacity constraints, jobs targeting macOS arm64 runners may experience longer queue times.
exercise-legs (macos-latest, wheel): .github#1

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / prepare: .github#10

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / build-core / build-core: .github#5

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0uroyawAAAAAeCbgti9EiSLcPsxsHnyhXU1RCRURHRTA0MTQARWRnZQ==
qualify-ci / build-core / build-core: .github#7

! Failed to restore: Cache service responded with 400
qualify-ci / build-core / build-core: .github#25

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise: .github#4

Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0-2 Release · 52368636033
Triggered via workflow_dispatch about 51 minutes ago

JOBS
✓ identity in 1m3s (ID 161978774523)
✓ build in 47s (ID 161979467896)
✓ exercise-legs (ubuntu-latest, sdist) in 56s (ID 161979996237)
✓ qualify-prepare in 30s (ID 161979996267)
✓ exercise-legs (macos-latest, sdist) in 1m42s (ID 161979996313)
✓ exercise-legs (ubuntu-latest, wheel) in 1m2s (ID 161979996710)
✓ exercise-legs (macos-latest, wheel) in 2m7s (ID 161979996784)
- stash (ID 161979999383)
✓ qualify-ci / prepare in 22s (ID 161980368483)
- qualify-ci / docs-build (ID 161980372907)
- qualify-ci / release-core-floor-smoke (ID 161980373330)
✓ qualify-ci / build-core / build-core in 7m31s (ID 161980670625)
✓ exercise in 24s (ID 161981303712)
✓ qualify-ci / ace-page-group-isolation in 1m22s (ID 161985300212)
✓ qualify-ci / visual-test in 35m6s (ID 161985300242)
✓ qualify-ci / perf-floors in 10m17s (ID 161985300249)
✓ qualify-ci / lint in 6m53s (ID 161985300326)
✓ qualify-ci / tutorial-tests in 53s (ID 161985300433)
* qualify-ci / test (3.14) (ID 161985301325)
  * Run tests
* qualify-ci / test (3.12) (ID 161985301402)
  * Run tests (coverage leg)
* qualify-ci / test (3.13) (ID 161985301767)
  * Run tests
- qualify-ci / test-shard (ID 161985302964)

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
build: .github#4

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0prgyawAAAADIEJXDD3jTTLV/NHtypzd/TEFYMzExMDAwMTEyMDM1AEVkZ2U=
build: .github#7

! Failed to restore: Cache service responded with 400
build: .github#24

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, sdist): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-prepare: .github#9

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (macos-latest, sdist): .github#2

- Due to capacity constraints, jobs targeting macOS arm64 runners may experience longer queue times.
exercise-legs (macos-latest, sdist): .github#1

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, wheel): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (macos-latest, wheel): .github#2

- Due to capacity constraints, jobs targeting macOS arm64 runners may experience longer queue times.
exercise-legs (macos-latest, wheel): .github#1

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / prepare: .github#10

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / build-core / build-core: .github#5

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0uroyawAAAAAeCbgti9EiSLcPsxsHnyhXU1RCRURHRTA0MTQARWRnZQ==
qualify-ci / build-core / build-core: .github#7

! Failed to restore: Cache service responded with 400
qualify-ci / build-core / build-core: .github#25

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise: .github#4

Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0-2 Release · 52368636033
Triggered via workflow_dispatch about 52 minutes ago

JOBS
✓ identity in 1m3s (ID 161978774523)
✓ build in 47s (ID 161979467896)
✓ exercise-legs (ubuntu-latest, sdist) in 56s (ID 161979996237)
✓ qualify-prepare in 30s (ID 161979996267)
✓ exercise-legs (macos-latest, sdist) in 1m42s (ID 161979996313)
✓ exercise-legs (ubuntu-latest, wheel) in 1m2s (ID 161979996710)
✓ exercise-legs (macos-latest, wheel) in 2m7s (ID 161979996784)
- stash (ID 161979999383)
✓ qualify-ci / prepare in 22s (ID 161980368483)
- qualify-ci / docs-build (ID 161980372907)
- qualify-ci / release-core-floor-smoke (ID 161980373330)
✓ qualify-ci / build-core / build-core in 7m31s (ID 161980670625)
✓ exercise in 24s (ID 161981303712)
✓ qualify-ci / ace-page-group-isolation in 1m22s (ID 161985300212)
✓ qualify-ci / visual-test in 35m6s (ID 161985300242)
✓ qualify-ci / perf-floors in 10m17s (ID 161985300249)
✓ qualify-ci / lint in 6m53s (ID 161985300326)
✓ qualify-ci / tutorial-tests in 53s (ID 161985300433)
* qualify-ci / test (3.14) (ID 161985301325)
  * Run tests
* qualify-ci / test (3.12) (ID 161985301402)
  * Run tests (coverage leg)
* qualify-ci / test (3.13) (ID 161985301767)
  * Run tests
- qualify-ci / test-shard (ID 161985302964)

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
build: .github#4

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0prgyawAAAADIEJXDD3jTTLV/NHtypzd/TEFYMzExMDAwMTEyMDM1AEVkZ2U=
build: .github#7

! Failed to restore: Cache service responded with 400
build: .github#24

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, sdist): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-prepare: .github#9

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (macos-latest, sdist): .github#2

- Due to capacity constraints, jobs targeting macOS arm64 runners may experience longer queue times.
exercise-legs (macos-latest, sdist): .github#1

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, wheel): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (macos-latest, wheel): .github#2

- Due to capacity constraints, jobs targeting macOS arm64 runners may experience longer queue times.
exercise-legs (macos-latest, wheel): .github#1

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / prepare: .github#10

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / build-core / build-core: .github#5

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0uroyawAAAAAeCbgti9EiSLcPsxsHnyhXU1RCRURHRTA0MTQARWRnZQ==
qualify-ci / build-core / build-core: .github#7

! Failed to restore: Cache service responded with 400
qualify-ci / build-core / build-core: .github#25

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise: .github#4

Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0-2 Release · 52368636033
Triggered via workflow_dispatch about 53 minutes ago

JOBS
✓ identity in 1m3s (ID 161978774523)
✓ build in 47s (ID 161979467896)
✓ exercise-legs (ubuntu-latest, sdist) in 56s (ID 161979996237)
✓ qualify-prepare in 30s (ID 161979996267)
✓ exercise-legs (macos-latest, sdist) in 1m42s (ID 161979996313)
✓ exercise-legs (ubuntu-latest, wheel) in 1m2s (ID 161979996710)
✓ exercise-legs (macos-latest, wheel) in 2m7s (ID 161979996784)
- stash (ID 161979999383)
✓ qualify-ci / prepare in 22s (ID 161980368483)
- qualify-ci / docs-build (ID 161980372907)
- qualify-ci / release-core-floor-smoke (ID 161980373330)
✓ qualify-ci / build-core / build-core in 7m31s (ID 161980670625)
✓ exercise in 24s (ID 161981303712)
✓ qualify-ci / ace-page-group-isolation in 1m22s (ID 161985300212)
✓ qualify-ci / visual-test in 35m6s (ID 161985300242)
✓ qualify-ci / perf-floors in 10m17s (ID 161985300249)
✓ qualify-ci / lint in 6m53s (ID 161985300326)
✓ qualify-ci / tutorial-tests in 53s (ID 161985300433)
* qualify-ci / test (3.14) (ID 161985301325)
  * Run tests
* qualify-ci / test (3.12) (ID 161985301402)
  * Run tests (coverage leg)
* qualify-ci / test (3.13) (ID 161985301767)
  * Run tests
- qualify-ci / test-shard (ID 161985302964)

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
build: .github#4

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0prgyawAAAADIEJXDD3jTTLV/NHtypzd/TEFYMzExMDAwMTEyMDM1AEVkZ2U=
build: .github#7

! Failed to restore: Cache service responded with 400
build: .github#24

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, sdist): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-prepare: .github#9

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (macos-latest, sdist): .github#2

- Due to capacity constraints, jobs targeting macOS arm64 runners may experience longer queue times.
exercise-legs (macos-latest, sdist): .github#1

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, wheel): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (macos-latest, wheel): .github#2

- Due to capacity constraints, jobs targeting macOS arm64 runners may experience longer queue times.
exercise-legs (macos-latest, wheel): .github#1

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / prepare: .github#10

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / build-core / build-core: .github#5

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0uroyawAAAAAeCbgti9EiSLcPsxsHnyhXU1RCRURHRTA0MTQARWRnZQ==
qualify-ci / build-core / build-core: .github#7

! Failed to restore: Cache service responded with 400
qualify-ci / build-core / build-core: .github#25

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise: .github#4

Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0-2 Release · 52368636033
Triggered via workflow_dispatch about 54 minutes ago

JOBS
✓ identity in 1m3s (ID 161978774523)
✓ build in 47s (ID 161979467896)
✓ exercise-legs (ubuntu-latest, sdist) in 56s (ID 161979996237)
✓ qualify-prepare in 30s (ID 161979996267)
✓ exercise-legs (macos-latest, sdist) in 1m42s (ID 161979996313)
✓ exercise-legs (ubuntu-latest, wheel) in 1m2s (ID 161979996710)
✓ exercise-legs (macos-latest, wheel) in 2m7s (ID 161979996784)
- stash (ID 161979999383)
✓ qualify-ci / prepare in 22s (ID 161980368483)
- qualify-ci / docs-build (ID 161980372907)
- qualify-ci / release-core-floor-smoke (ID 161980373330)
✓ qualify-ci / build-core / build-core in 7m31s (ID 161980670625)
✓ exercise in 24s (ID 161981303712)
✓ qualify-ci / ace-page-group-isolation in 1m22s (ID 161985300212)
✓ qualify-ci / visual-test in 35m6s (ID 161985300242)
✓ qualify-ci / perf-floors in 10m17s (ID 161985300249)
✓ qualify-ci / lint in 6m53s (ID 161985300326)
✓ qualify-ci / tutorial-tests in 53s (ID 161985300433)
* qualify-ci / test (3.14) (ID 161985301325)
  * Run tests
* qualify-ci / test (3.12) (ID 161985301402)
  * Run tests (coverage leg)
* qualify-ci / test (3.13) (ID 161985301767)
  * Run tests
- qualify-ci / test-shard (ID 161985302964)

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
build: .github#4

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0prgyawAAAADIEJXDD3jTTLV/NHtypzd/TEFYMzExMDAwMTEyMDM1AEVkZ2U=
build: .github#7

! Failed to restore: Cache service responded with 400
build: .github#24

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, sdist): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-prepare: .github#9

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (macos-latest, sdist): .github#2

- Due to capacity constraints, jobs targeting macOS arm64 runners may experience longer queue times.
exercise-legs (macos-latest, sdist): .github#1

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, wheel): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (macos-latest, wheel): .github#2

- Due to capacity constraints, jobs targeting macOS arm64 runners may experience longer queue times.
exercise-legs (macos-latest, wheel): .github#1

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / prepare: .github#10

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / build-core / build-core: .github#5

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0uroyawAAAAAeCbgti9EiSLcPsxsHnyhXU1RCRURHRTA0MTQARWRnZQ==
qualify-ci / build-core / build-core: .github#7

! Failed to restore: Cache service responded with 400
qualify-ci / build-core / build-core: .github#25

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise: .github#4

Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0-2 Release · 52368636033
Triggered via workflow_dispatch about 55 minutes ago

JOBS
✓ identity in 1m3s (ID 161978774523)
✓ build in 47s (ID 161979467896)
✓ exercise-legs (ubuntu-latest, sdist) in 56s (ID 161979996237)
✓ qualify-prepare in 30s (ID 161979996267)
✓ exercise-legs (macos-latest, sdist) in 1m42s (ID 161979996313)
✓ exercise-legs (ubuntu-latest, wheel) in 1m2s (ID 161979996710)
✓ exercise-legs (macos-latest, wheel) in 2m7s (ID 161979996784)
- stash (ID 161979999383)
✓ qualify-ci / prepare in 22s (ID 161980368483)
- qualify-ci / docs-build (ID 161980372907)
- qualify-ci / release-core-floor-smoke (ID 161980373330)
✓ qualify-ci / build-core / build-core in 7m31s (ID 161980670625)
✓ exercise in 24s (ID 161981303712)
✓ qualify-ci / ace-page-group-isolation in 1m22s (ID 161985300212)
✓ qualify-ci / visual-test in 35m6s (ID 161985300242)
✓ qualify-ci / perf-floors in 10m17s (ID 161985300249)
✓ qualify-ci / lint in 6m53s (ID 161985300326)
✓ qualify-ci / tutorial-tests in 53s (ID 161985300433)
* qualify-ci / test (3.14) (ID 161985301325)
  * Run tests
* qualify-ci / test (3.12) (ID 161985301402)
  * Run tests (coverage leg)
* qualify-ci / test (3.13) (ID 161985301767)
  * Run tests
- qualify-ci / test-shard (ID 161985302964)

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
build: .github#4

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0prgyawAAAADIEJXDD3jTTLV/NHtypzd/TEFYMzExMDAwMTEyMDM1AEVkZ2U=
build: .github#7

! Failed to restore: Cache service responded with 400
build: .github#24

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, sdist): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-prepare: .github#9

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (macos-latest, sdist): .github#2

- Due to capacity constraints, jobs targeting macOS arm64 runners may experience longer queue times.
exercise-legs (macos-latest, sdist): .github#1

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, wheel): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (macos-latest, wheel): .github#2

- Due to capacity constraints, jobs targeting macOS arm64 runners may experience longer queue times.
exercise-legs (macos-latest, wheel): .github#1

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / prepare: .github#10

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / build-core / build-core: .github#5

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0uroyawAAAAAeCbgti9EiSLcPsxsHnyhXU1RCRURHRTA0MTQARWRnZQ==
qualify-ci / build-core / build-core: .github#7

! Failed to restore: Cache service responded with 400
qualify-ci / build-core / build-core: .github#25

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise: .github#4

Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0-2 Release · 52368636033
Triggered via workflow_dispatch about 56 minutes ago

JOBS
✓ identity in 1m3s (ID 161978774523)
✓ build in 47s (ID 161979467896)
✓ exercise-legs (ubuntu-latest, sdist) in 56s (ID 161979996237)
✓ qualify-prepare in 30s (ID 161979996267)
✓ exercise-legs (macos-latest, sdist) in 1m42s (ID 161979996313)
✓ exercise-legs (ubuntu-latest, wheel) in 1m2s (ID 161979996710)
✓ exercise-legs (macos-latest, wheel) in 2m7s (ID 161979996784)
- stash (ID 161979999383)
✓ qualify-ci / prepare in 22s (ID 161980368483)
- qualify-ci / docs-build (ID 161980372907)
- qualify-ci / release-core-floor-smoke (ID 161980373330)
✓ qualify-ci / build-core / build-core in 7m31s (ID 161980670625)
✓ exercise in 24s (ID 161981303712)
✓ qualify-ci / ace-page-group-isolation in 1m22s (ID 161985300212)
✓ qualify-ci / visual-test in 35m6s (ID 161985300242)
✓ qualify-ci / perf-floors in 10m17s (ID 161985300249)
✓ qualify-ci / lint in 6m53s (ID 161985300326)
✓ qualify-ci / tutorial-tests in 53s (ID 161985300433)
* qualify-ci / test (3.14) (ID 161985301325)
  * Run tests
* qualify-ci / test (3.12) (ID 161985301402)
  * Run tests (coverage leg)
* qualify-ci / test (3.13) (ID 161985301767)
  * Run tests
- qualify-ci / test-shard (ID 161985302964)

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
build: .github#4

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0prgyawAAAADIEJXDD3jTTLV/NHtypzd/TEFYMzExMDAwMTEyMDM1AEVkZ2U=
build: .github#7

! Failed to restore: Cache service responded with 400
build: .github#24

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, sdist): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-prepare: .github#9

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (macos-latest, sdist): .github#2

- Due to capacity constraints, jobs targeting macOS arm64 runners may experience longer queue times.
exercise-legs (macos-latest, sdist): .github#1

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, wheel): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (macos-latest, wheel): .github#2

- Due to capacity constraints, jobs targeting macOS arm64 runners may experience longer queue times.
exercise-legs (macos-latest, wheel): .github#1

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / prepare: .github#10

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / build-core / build-core: .github#5

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0uroyawAAAAAeCbgti9EiSLcPsxsHnyhXU1RCRURHRTA0MTQARWRnZQ==
qualify-ci / build-core / build-core: .github#7

! Failed to restore: Cache service responded with 400
qualify-ci / build-core / build-core: .github#25

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise: .github#4

Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0-2 Release · 52368636033
Triggered via workflow_dispatch about 57 minutes ago

JOBS
✓ identity in 1m3s (ID 161978774523)
✓ build in 47s (ID 161979467896)
✓ exercise-legs (ubuntu-latest, sdist) in 56s (ID 161979996237)
✓ qualify-prepare in 30s (ID 161979996267)
✓ exercise-legs (macos-latest, sdist) in 1m42s (ID 161979996313)
✓ exercise-legs (ubuntu-latest, wheel) in 1m2s (ID 161979996710)
✓ exercise-legs (macos-latest, wheel) in 2m7s (ID 161979996784)
- stash (ID 161979999383)
✓ qualify-ci / prepare in 22s (ID 161980368483)
- qualify-ci / docs-build (ID 161980372907)
- qualify-ci / release-core-floor-smoke (ID 161980373330)
✓ qualify-ci / build-core / build-core in 7m31s (ID 161980670625)
✓ exercise in 24s (ID 161981303712)
✓ qualify-ci / ace-page-group-isolation in 1m22s (ID 161985300212)
✓ qualify-ci / visual-test in 35m6s (ID 161985300242)
✓ qualify-ci / perf-floors in 10m17s (ID 161985300249)
✓ qualify-ci / lint in 6m53s (ID 161985300326)
✓ qualify-ci / tutorial-tests in 53s (ID 161985300433)
* qualify-ci / test (3.14) (ID 161985301325)
  * Run tests
* qualify-ci / test (3.12) (ID 161985301402)
  * Run tests (coverage leg)
* qualify-ci / test (3.13) (ID 161985301767)
  * Run tests
- qualify-ci / test-shard (ID 161985302964)

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
build: .github#4

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0prgyawAAAADIEJXDD3jTTLV/NHtypzd/TEFYMzExMDAwMTEyMDM1AEVkZ2U=
build: .github#7

! Failed to restore: Cache service responded with 400
build: .github#24

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, sdist): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-prepare: .github#9

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (macos-latest, sdist): .github#2

- Due to capacity constraints, jobs targeting macOS arm64 runners may experience longer queue times.
exercise-legs (macos-latest, sdist): .github#1

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, wheel): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (macos-latest, wheel): .github#2

- Due to capacity constraints, jobs targeting macOS arm64 runners may experience longer queue times.
exercise-legs (macos-latest, wheel): .github#1

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / prepare: .github#10

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / build-core / build-core: .github#5

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0uroyawAAAAAeCbgti9EiSLcPsxsHnyhXU1RCRURHRTA0MTQARWRnZQ==
qualify-ci / build-core / build-core: .github#7

! Failed to restore: Cache service responded with 400
qualify-ci / build-core / build-core: .github#25

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise: .github#4

Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0-2 Release · 52368636033
Triggered via workflow_dispatch about 58 minutes ago

JOBS
✓ identity in 1m3s (ID 161978774523)
✓ build in 47s (ID 161979467896)
✓ exercise-legs (ubuntu-latest, sdist) in 56s (ID 161979996237)
✓ qualify-prepare in 30s (ID 161979996267)
✓ exercise-legs (macos-latest, sdist) in 1m42s (ID 161979996313)
✓ exercise-legs (ubuntu-latest, wheel) in 1m2s (ID 161979996710)
✓ exercise-legs (macos-latest, wheel) in 2m7s (ID 161979996784)
- stash (ID 161979999383)
✓ qualify-ci / prepare in 22s (ID 161980368483)
- qualify-ci / docs-build (ID 161980372907)
- qualify-ci / release-core-floor-smoke (ID 161980373330)
✓ qualify-ci / build-core / build-core in 7m31s (ID 161980670625)
✓ exercise in 24s (ID 161981303712)
✓ qualify-ci / ace-page-group-isolation in 1m22s (ID 161985300212)
✓ qualify-ci / visual-test in 35m6s (ID 161985300242)
✓ qualify-ci / perf-floors in 10m17s (ID 161985300249)
✓ qualify-ci / lint in 6m53s (ID 161985300326)
✓ qualify-ci / tutorial-tests in 53s (ID 161985300433)
* qualify-ci / test (3.14) (ID 161985301325)
  * Run tests
* qualify-ci / test (3.12) (ID 161985301402)
  * Run tests (coverage leg)
* qualify-ci / test (3.13) (ID 161985301767)
  * Run tests
- qualify-ci / test-shard (ID 161985302964)

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
build: .github#4

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0prgyawAAAADIEJXDD3jTTLV/NHtypzd/TEFYMzExMDAwMTEyMDM1AEVkZ2U=
build: .github#7

! Failed to restore: Cache service responded with 400
build: .github#24

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, sdist): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-prepare: .github#9

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (macos-latest, sdist): .github#2

- Due to capacity constraints, jobs targeting macOS arm64 runners may experience longer queue times.
exercise-legs (macos-latest, sdist): .github#1

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, wheel): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (macos-latest, wheel): .github#2

- Due to capacity constraints, jobs targeting macOS arm64 runners may experience longer queue times.
exercise-legs (macos-latest, wheel): .github#1

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / prepare: .github#10

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / build-core / build-core: .github#5

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0uroyawAAAAAeCbgti9EiSLcPsxsHnyhXU1RCRURHRTA0MTQARWRnZQ==
qualify-ci / build-core / build-core: .github#7

! Failed to restore: Cache service responded with 400
qualify-ci / build-core / build-core: .github#25

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise: .github#4

Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0-2 Release · 52368636033
Triggered via workflow_dispatch about 59 minutes ago

JOBS
✓ identity in 1m3s (ID 161978774523)
✓ build in 47s (ID 161979467896)
✓ exercise-legs (ubuntu-latest, sdist) in 56s (ID 161979996237)
✓ qualify-prepare in 30s (ID 161979996267)
✓ exercise-legs (macos-latest, sdist) in 1m42s (ID 161979996313)
✓ exercise-legs (ubuntu-latest, wheel) in 1m2s (ID 161979996710)
✓ exercise-legs (macos-latest, wheel) in 2m7s (ID 161979996784)
- stash (ID 161979999383)
✓ qualify-ci / prepare in 22s (ID 161980368483)
- qualify-ci / docs-build (ID 161980372907)
- qualify-ci / release-core-floor-smoke (ID 161980373330)
✓ qualify-ci / build-core / build-core in 7m31s (ID 161980670625)
✓ exercise in 24s (ID 161981303712)
✓ qualify-ci / ace-page-group-isolation in 1m22s (ID 161985300212)
✓ qualify-ci / visual-test in 35m6s (ID 161985300242)
✓ qualify-ci / perf-floors in 10m17s (ID 161985300249)
✓ qualify-ci / lint in 6m53s (ID 161985300326)
✓ qualify-ci / tutorial-tests in 53s (ID 161985300433)
* qualify-ci / test (3.14) (ID 161985301325)
  * Run tests
* qualify-ci / test (3.12) (ID 161985301402)
  * Run tests (coverage leg)
* qualify-ci / test (3.13) (ID 161985301767)
  * Run tests
- qualify-ci / test-shard (ID 161985302964)

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
build: .github#4

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0prgyawAAAADIEJXDD3jTTLV/NHtypzd/TEFYMzExMDAwMTEyMDM1AEVkZ2U=
build: .github#7

! Failed to restore: Cache service responded with 400
build: .github#24

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, sdist): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-prepare: .github#9

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (macos-latest, sdist): .github#2

- Due to capacity constraints, jobs targeting macOS arm64 runners may experience longer queue times.
exercise-legs (macos-latest, sdist): .github#1

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, wheel): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (macos-latest, wheel): .github#2

- Due to capacity constraints, jobs targeting macOS arm64 runners may experience longer queue times.
exercise-legs (macos-latest, wheel): .github#1

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / prepare: .github#10

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / build-core / build-core: .github#5

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0uroyawAAAAAeCbgti9EiSLcPsxsHnyhXU1RCRURHRTA0MTQARWRnZQ==
qualify-ci / build-core / build-core: .github#7

! Failed to restore: Cache service responded with 400
qualify-ci / build-core / build-core: .github#25

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise: .github#4

Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0-2 Release · 52368636033
Triggered via workflow_dispatch about 1 hour ago

JOBS
✓ identity in 1m3s (ID 161978774523)
✓ build in 47s (ID 161979467896)
✓ exercise-legs (ubuntu-latest, sdist) in 56s (ID 161979996237)
✓ qualify-prepare in 30s (ID 161979996267)
✓ exercise-legs (macos-latest, sdist) in 1m42s (ID 161979996313)
✓ exercise-legs (ubuntu-latest, wheel) in 1m2s (ID 161979996710)
✓ exercise-legs (macos-latest, wheel) in 2m7s (ID 161979996784)
- stash (ID 161979999383)
✓ qualify-ci / prepare in 22s (ID 161980368483)
- qualify-ci / docs-build (ID 161980372907)
- qualify-ci / release-core-floor-smoke (ID 161980373330)
✓ qualify-ci / build-core / build-core in 7m31s (ID 161980670625)
✓ exercise in 24s (ID 161981303712)
✓ qualify-ci / ace-page-group-isolation in 1m22s (ID 161985300212)
✓ qualify-ci / visual-test in 35m6s (ID 161985300242)
✓ qualify-ci / perf-floors in 10m17s (ID 161985300249)
✓ qualify-ci / lint in 6m53s (ID 161985300326)
✓ qualify-ci / tutorial-tests in 53s (ID 161985300433)
* qualify-ci / test (3.14) (ID 161985301325)
  * Run tests
* qualify-ci / test (3.12) (ID 161985301402)
  * Run tests (coverage leg)
* qualify-ci / test (3.13) (ID 161985301767)
  * Run tests
- qualify-ci / test-shard (ID 161985302964)

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
build: .github#4

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0prgyawAAAADIEJXDD3jTTLV/NHtypzd/TEFYMzExMDAwMTEyMDM1AEVkZ2U=
build: .github#7

! Failed to restore: Cache service responded with 400
build: .github#24

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, sdist): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-prepare: .github#9

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (macos-latest, sdist): .github#2

- Due to capacity constraints, jobs targeting macOS arm64 runners may experience longer queue times.
exercise-legs (macos-latest, sdist): .github#1

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, wheel): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (macos-latest, wheel): .github#2

- Due to capacity constraints, jobs targeting macOS arm64 runners may experience longer queue times.
exercise-legs (macos-latest, wheel): .github#1

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / prepare: .github#10

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / build-core / build-core: .github#5

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0uroyawAAAAAeCbgti9EiSLcPsxsHnyhXU1RCRURHRTA0MTQARWRnZQ==
qualify-ci / build-core / build-core: .github#7

! Failed to restore: Cache service responded with 400
qualify-ci / build-core / build-core: .github#25

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise: .github#4

Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0-2 Release · 52368636033
Triggered via workflow_dispatch about 1 hour ago

JOBS
✓ identity in 1m3s (ID 161978774523)
✓ build in 47s (ID 161979467896)
✓ exercise-legs (ubuntu-latest, sdist) in 56s (ID 161979996237)
✓ qualify-prepare in 30s (ID 161979996267)
✓ exercise-legs (macos-latest, sdist) in 1m42s (ID 161979996313)
✓ exercise-legs (ubuntu-latest, wheel) in 1m2s (ID 161979996710)
✓ exercise-legs (macos-latest, wheel) in 2m7s (ID 161979996784)
- stash (ID 161979999383)
✓ qualify-ci / prepare in 22s (ID 161980368483)
- qualify-ci / docs-build (ID 161980372907)
- qualify-ci / release-core-floor-smoke (ID 161980373330)
✓ qualify-ci / build-core / build-core in 7m31s (ID 161980670625)
✓ exercise in 24s (ID 161981303712)
✓ qualify-ci / ace-page-group-isolation in 1m22s (ID 161985300212)
✓ qualify-ci / visual-test in 35m6s (ID 161985300242)
✓ qualify-ci / perf-floors in 10m17s (ID 161985300249)
✓ qualify-ci / lint in 6m53s (ID 161985300326)
✓ qualify-ci / tutorial-tests in 53s (ID 161985300433)
* qualify-ci / test (3.14) (ID 161985301325)
  * Run tests
* qualify-ci / test (3.12) (ID 161985301402)
  * Run tests (coverage leg)
* qualify-ci / test (3.13) (ID 161985301767)
  * Run tests
- qualify-ci / test-shard (ID 161985302964)

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
build: .github#4

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0prgyawAAAADIEJXDD3jTTLV/NHtypzd/TEFYMzExMDAwMTEyMDM1AEVkZ2U=
build: .github#7

! Failed to restore: Cache service responded with 400
build: .github#24

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, sdist): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-prepare: .github#9

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (macos-latest, sdist): .github#2

- Due to capacity constraints, jobs targeting macOS arm64 runners may experience longer queue times.
exercise-legs (macos-latest, sdist): .github#1

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, wheel): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (macos-latest, wheel): .github#2

- Due to capacity constraints, jobs targeting macOS arm64 runners may experience longer queue times.
exercise-legs (macos-latest, wheel): .github#1

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / prepare: .github#10

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / build-core / build-core: .github#5

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0uroyawAAAAAeCbgti9EiSLcPsxsHnyhXU1RCRURHRTA0MTQARWRnZQ==
qualify-ci / build-core / build-core: .github#7

! Failed to restore: Cache service responded with 400
qualify-ci / build-core / build-core: .github#25

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise: .github#4

Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0-2 Release · 52368636033
Triggered via workflow_dispatch about 1 hour ago

JOBS
✓ identity in 1m3s (ID 161978774523)
✓ build in 47s (ID 161979467896)
✓ exercise-legs (ubuntu-latest, sdist) in 56s (ID 161979996237)
✓ qualify-prepare in 30s (ID 161979996267)
✓ exercise-legs (macos-latest, sdist) in 1m42s (ID 161979996313)
✓ exercise-legs (ubuntu-latest, wheel) in 1m2s (ID 161979996710)
✓ exercise-legs (macos-latest, wheel) in 2m7s (ID 161979996784)
- stash (ID 161979999383)
✓ qualify-ci / prepare in 22s (ID 161980368483)
- qualify-ci / docs-build (ID 161980372907)
- qualify-ci / release-core-floor-smoke (ID 161980373330)
✓ qualify-ci / build-core / build-core in 7m31s (ID 161980670625)
✓ exercise in 24s (ID 161981303712)
✓ qualify-ci / ace-page-group-isolation in 1m22s (ID 161985300212)
✓ qualify-ci / visual-test in 35m6s (ID 161985300242)
✓ qualify-ci / perf-floors in 10m17s (ID 161985300249)
✓ qualify-ci / lint in 6m53s (ID 161985300326)
✓ qualify-ci / tutorial-tests in 53s (ID 161985300433)
* qualify-ci / test (3.14) (ID 161985301325)
  * Run tests
* qualify-ci / test (3.12) (ID 161985301402)
  * Run tests (coverage leg)
* qualify-ci / test (3.13) (ID 161985301767)
  * Run tests
- qualify-ci / test-shard (ID 161985302964)

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
build: .github#4

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0prgyawAAAADIEJXDD3jTTLV/NHtypzd/TEFYMzExMDAwMTEyMDM1AEVkZ2U=
build: .github#7

! Failed to restore: Cache service responded with 400
build: .github#24

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, sdist): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-prepare: .github#9

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (macos-latest, sdist): .github#2

- Due to capacity constraints, jobs targeting macOS arm64 runners may experience longer queue times.
exercise-legs (macos-latest, sdist): .github#1

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, wheel): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (macos-latest, wheel): .github#2

- Due to capacity constraints, jobs targeting macOS arm64 runners may experience longer queue times.
exercise-legs (macos-latest, wheel): .github#1

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / prepare: .github#10

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / build-core / build-core: .github#5

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0uroyawAAAAAeCbgti9EiSLcPsxsHnyhXU1RCRURHRTA0MTQARWRnZQ==
qualify-ci / build-core / build-core: .github#7

! Failed to restore: Cache service responded with 400
qualify-ci / build-core / build-core: .github#25

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise: .github#4

Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0-2 Release · 52368636033
Triggered via workflow_dispatch about 1 hour ago

JOBS
✓ identity in 1m3s (ID 161978774523)
✓ build in 47s (ID 161979467896)
✓ exercise-legs (ubuntu-latest, sdist) in 56s (ID 161979996237)
✓ qualify-prepare in 30s (ID 161979996267)
✓ exercise-legs (macos-latest, sdist) in 1m42s (ID 161979996313)
✓ exercise-legs (ubuntu-latest, wheel) in 1m2s (ID 161979996710)
✓ exercise-legs (macos-latest, wheel) in 2m7s (ID 161979996784)
- stash (ID 161979999383)
✓ qualify-ci / prepare in 22s (ID 161980368483)
- qualify-ci / docs-build (ID 161980372907)
- qualify-ci / release-core-floor-smoke (ID 161980373330)
✓ qualify-ci / build-core / build-core in 7m31s (ID 161980670625)
✓ exercise in 24s (ID 161981303712)
✓ qualify-ci / ace-page-group-isolation in 1m22s (ID 161985300212)
✓ qualify-ci / visual-test in 35m6s (ID 161985300242)
✓ qualify-ci / perf-floors in 10m17s (ID 161985300249)
✓ qualify-ci / lint in 6m53s (ID 161985300326)
✓ qualify-ci / tutorial-tests in 53s (ID 161985300433)
* qualify-ci / test (3.14) (ID 161985301325)
  * Run tests
* qualify-ci / test (3.12) (ID 161985301402)
  * Run tests (coverage leg)
* qualify-ci / test (3.13) (ID 161985301767)
  * Run tests
- qualify-ci / test-shard (ID 161985302964)

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
build: .github#4

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0prgyawAAAADIEJXDD3jTTLV/NHtypzd/TEFYMzExMDAwMTEyMDM1AEVkZ2U=
build: .github#7

! Failed to restore: Cache service responded with 400
build: .github#24

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, sdist): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-prepare: .github#9

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (macos-latest, sdist): .github#2

- Due to capacity constraints, jobs targeting macOS arm64 runners may experience longer queue times.
exercise-legs (macos-latest, sdist): .github#1

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, wheel): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (macos-latest, wheel): .github#2

- Due to capacity constraints, jobs targeting macOS arm64 runners may experience longer queue times.
exercise-legs (macos-latest, wheel): .github#1

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / prepare: .github#10

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / build-core / build-core: .github#5

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0uroyawAAAAAeCbgti9EiSLcPsxsHnyhXU1RCRURHRTA0MTQARWRnZQ==
qualify-ci / build-core / build-core: .github#7

! Failed to restore: Cache service responded with 400
qualify-ci / build-core / build-core: .github#25

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise: .github#4

Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0-2 Release · 52368636033
Triggered via workflow_dispatch about 1 hour ago

JOBS
✓ identity in 1m3s (ID 161978774523)
✓ build in 47s (ID 161979467896)
✓ exercise-legs (ubuntu-latest, sdist) in 56s (ID 161979996237)
✓ qualify-prepare in 30s (ID 161979996267)
✓ exercise-legs (macos-latest, sdist) in 1m42s (ID 161979996313)
✓ exercise-legs (ubuntu-latest, wheel) in 1m2s (ID 161979996710)
✓ exercise-legs (macos-latest, wheel) in 2m7s (ID 161979996784)
- stash (ID 161979999383)
✓ qualify-ci / prepare in 22s (ID 161980368483)
- qualify-ci / docs-build (ID 161980372907)
- qualify-ci / release-core-floor-smoke (ID 161980373330)
✓ qualify-ci / build-core / build-core in 7m31s (ID 161980670625)
✓ exercise in 24s (ID 161981303712)
✓ qualify-ci / ace-page-group-isolation in 1m22s (ID 161985300212)
✓ qualify-ci / visual-test in 35m6s (ID 161985300242)
✓ qualify-ci / perf-floors in 10m17s (ID 161985300249)
✓ qualify-ci / lint in 6m53s (ID 161985300326)
✓ qualify-ci / tutorial-tests in 53s (ID 161985300433)
* qualify-ci / test (3.14) (ID 161985301325)
  * Run tests
* qualify-ci / test (3.12) (ID 161985301402)
  * Run tests (coverage leg)
* qualify-ci / test (3.13) (ID 161985301767)
  * Run tests
- qualify-ci / test-shard (ID 161985302964)

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
build: .github#4

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0prgyawAAAADIEJXDD3jTTLV/NHtypzd/TEFYMzExMDAwMTEyMDM1AEVkZ2U=
build: .github#7

! Failed to restore: Cache service responded with 400
build: .github#24

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, sdist): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-prepare: .github#9

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (macos-latest, sdist): .github#2

- Due to capacity constraints, jobs targeting macOS arm64 runners may experience longer queue times.
exercise-legs (macos-latest, sdist): .github#1

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, wheel): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (macos-latest, wheel): .github#2

- Due to capacity constraints, jobs targeting macOS arm64 runners may experience longer queue times.
exercise-legs (macos-latest, wheel): .github#1

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / prepare: .github#10

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / build-core / build-core: .github#5

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0uroyawAAAAAeCbgti9EiSLcPsxsHnyhXU1RCRURHRTA0MTQARWRnZQ==
qualify-ci / build-core / build-core: .github#7

! Failed to restore: Cache service responded with 400
qualify-ci / build-core / build-core: .github#25

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise: .github#4

Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0-2 Release · 52368636033
Triggered via workflow_dispatch about 1 hour ago

JOBS
✓ identity in 1m3s (ID 161978774523)
✓ build in 47s (ID 161979467896)
✓ exercise-legs (ubuntu-latest, sdist) in 56s (ID 161979996237)
✓ qualify-prepare in 30s (ID 161979996267)
✓ exercise-legs (macos-latest, sdist) in 1m42s (ID 161979996313)
✓ exercise-legs (ubuntu-latest, wheel) in 1m2s (ID 161979996710)
✓ exercise-legs (macos-latest, wheel) in 2m7s (ID 161979996784)
- stash (ID 161979999383)
✓ qualify-ci / prepare in 22s (ID 161980368483)
- qualify-ci / docs-build (ID 161980372907)
- qualify-ci / release-core-floor-smoke (ID 161980373330)
✓ qualify-ci / build-core / build-core in 7m31s (ID 161980670625)
✓ exercise in 24s (ID 161981303712)
✓ qualify-ci / ace-page-group-isolation in 1m22s (ID 161985300212)
✓ qualify-ci / visual-test in 35m6s (ID 161985300242)
✓ qualify-ci / perf-floors in 10m17s (ID 161985300249)
✓ qualify-ci / lint in 6m53s (ID 161985300326)
✓ qualify-ci / tutorial-tests in 53s (ID 161985300433)
* qualify-ci / test (3.14) (ID 161985301325)
  * Run tests
* qualify-ci / test (3.12) (ID 161985301402)
  * Run tests (coverage leg)
* qualify-ci / test (3.13) (ID 161985301767)
  * Run tests
- qualify-ci / test-shard (ID 161985302964)

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
build: .github#4

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0prgyawAAAADIEJXDD3jTTLV/NHtypzd/TEFYMzExMDAwMTEyMDM1AEVkZ2U=
build: .github#7

! Failed to restore: Cache service responded with 400
build: .github#24

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, sdist): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-prepare: .github#9

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (macos-latest, sdist): .github#2

- Due to capacity constraints, jobs targeting macOS arm64 runners may experience longer queue times.
exercise-legs (macos-latest, sdist): .github#1

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, wheel): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (macos-latest, wheel): .github#2

- Due to capacity constraints, jobs targeting macOS arm64 runners may experience longer queue times.
exercise-legs (macos-latest, wheel): .github#1

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / prepare: .github#10

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / build-core / build-core: .github#5

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0uroyawAAAAAeCbgti9EiSLcPsxsHnyhXU1RCRURHRTA0MTQARWRnZQ==
qualify-ci / build-core / build-core: .github#7

! Failed to restore: Cache service responded with 400
qualify-ci / build-core / build-core: .github#25

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise: .github#4

Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0-2 Release · 52368636033
Triggered via workflow_dispatch about 1 hour ago

JOBS
✓ identity in 1m3s (ID 161978774523)
✓ build in 47s (ID 161979467896)
✓ exercise-legs (ubuntu-latest, sdist) in 56s (ID 161979996237)
✓ qualify-prepare in 30s (ID 161979996267)
✓ exercise-legs (macos-latest, sdist) in 1m42s (ID 161979996313)
✓ exercise-legs (ubuntu-latest, wheel) in 1m2s (ID 161979996710)
✓ exercise-legs (macos-latest, wheel) in 2m7s (ID 161979996784)
- stash (ID 161979999383)
✓ qualify-ci / prepare in 22s (ID 161980368483)
- qualify-ci / docs-build (ID 161980372907)
- qualify-ci / release-core-floor-smoke (ID 161980373330)
✓ qualify-ci / build-core / build-core in 7m31s (ID 161980670625)
✓ exercise in 24s (ID 161981303712)
✓ qualify-ci / ace-page-group-isolation in 1m22s (ID 161985300212)
✓ qualify-ci / visual-test in 35m6s (ID 161985300242)
✓ qualify-ci / perf-floors in 10m17s (ID 161985300249)
✓ qualify-ci / lint in 6m53s (ID 161985300326)
✓ qualify-ci / tutorial-tests in 53s (ID 161985300433)
* qualify-ci / test (3.14) (ID 161985301325)
  * Run tests
* qualify-ci / test (3.12) (ID 161985301402)
  * Run tests (coverage leg)
* qualify-ci / test (3.13) (ID 161985301767)
  * Run tests
- qualify-ci / test-shard (ID 161985302964)

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
build: .github#4

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0prgyawAAAADIEJXDD3jTTLV/NHtypzd/TEFYMzExMDAwMTEyMDM1AEVkZ2U=
build: .github#7

! Failed to restore: Cache service responded with 400
build: .github#24

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, sdist): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-prepare: .github#9

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (macos-latest, sdist): .github#2

- Due to capacity constraints, jobs targeting macOS arm64 runners may experience longer queue times.
exercise-legs (macos-latest, sdist): .github#1

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, wheel): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (macos-latest, wheel): .github#2

- Due to capacity constraints, jobs targeting macOS arm64 runners may experience longer queue times.
exercise-legs (macos-latest, wheel): .github#1

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / prepare: .github#10

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / build-core / build-core: .github#5

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0uroyawAAAAAeCbgti9EiSLcPsxsHnyhXU1RCRURHRTA0MTQARWRnZQ==
qualify-ci / build-core / build-core: .github#7

! Failed to restore: Cache service responded with 400
qualify-ci / build-core / build-core: .github#25

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise: .github#4

Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0-2 Release · 52368636033
Triggered via workflow_dispatch about 1 hour ago

JOBS
✓ identity in 1m3s (ID 161978774523)
✓ build in 47s (ID 161979467896)
✓ exercise-legs (ubuntu-latest, sdist) in 56s (ID 161979996237)
✓ qualify-prepare in 30s (ID 161979996267)
✓ exercise-legs (macos-latest, sdist) in 1m42s (ID 161979996313)
✓ exercise-legs (ubuntu-latest, wheel) in 1m2s (ID 161979996710)
✓ exercise-legs (macos-latest, wheel) in 2m7s (ID 161979996784)
- stash (ID 161979999383)
✓ qualify-ci / prepare in 22s (ID 161980368483)
- qualify-ci / docs-build (ID 161980372907)
- qualify-ci / release-core-floor-smoke (ID 161980373330)
✓ qualify-ci / build-core / build-core in 7m31s (ID 161980670625)
✓ exercise in 24s (ID 161981303712)
✓ qualify-ci / ace-page-group-isolation in 1m22s (ID 161985300212)
✓ qualify-ci / visual-test in 35m6s (ID 161985300242)
✓ qualify-ci / perf-floors in 10m17s (ID 161985300249)
✓ qualify-ci / lint in 6m53s (ID 161985300326)
✓ qualify-ci / tutorial-tests in 53s (ID 161985300433)
* qualify-ci / test (3.14) (ID 161985301325)
  * Run tests
* qualify-ci / test (3.12) (ID 161985301402)
  * Run tests (coverage leg)
* qualify-ci / test (3.13) (ID 161985301767)
  * Run tests
- qualify-ci / test-shard (ID 161985302964)

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
build: .github#4

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0prgyawAAAADIEJXDD3jTTLV/NHtypzd/TEFYMzExMDAwMTEyMDM1AEVkZ2U=
build: .github#7

! Failed to restore: Cache service responded with 400
build: .github#24

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, sdist): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-prepare: .github#9

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (macos-latest, sdist): .github#2

- Due to capacity constraints, jobs targeting macOS arm64 runners may experience longer queue times.
exercise-legs (macos-latest, sdist): .github#1

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, wheel): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (macos-latest, wheel): .github#2

- Due to capacity constraints, jobs targeting macOS arm64 runners may experience longer queue times.
exercise-legs (macos-latest, wheel): .github#1

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / prepare: .github#10

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / build-core / build-core: .github#5

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0uroyawAAAAAeCbgti9EiSLcPsxsHnyhXU1RCRURHRTA0MTQARWRnZQ==
qualify-ci / build-core / build-core: .github#7

! Failed to restore: Cache service responded with 400
qualify-ci / build-core / build-core: .github#25

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise: .github#4

Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0-2 Release · 52368636033
Triggered via workflow_dispatch about 1 hour ago

JOBS
✓ identity in 1m3s (ID 161978774523)
✓ build in 47s (ID 161979467896)
✓ exercise-legs (ubuntu-latest, sdist) in 56s (ID 161979996237)
✓ qualify-prepare in 30s (ID 161979996267)
✓ exercise-legs (macos-latest, sdist) in 1m42s (ID 161979996313)
✓ exercise-legs (ubuntu-latest, wheel) in 1m2s (ID 161979996710)
✓ exercise-legs (macos-latest, wheel) in 2m7s (ID 161979996784)
- stash (ID 161979999383)
✓ qualify-ci / prepare in 22s (ID 161980368483)
- qualify-ci / docs-build (ID 161980372907)
- qualify-ci / release-core-floor-smoke (ID 161980373330)
✓ qualify-ci / build-core / build-core in 7m31s (ID 161980670625)
✓ exercise in 24s (ID 161981303712)
✓ qualify-ci / ace-page-group-isolation in 1m22s (ID 161985300212)
✓ qualify-ci / visual-test in 35m6s (ID 161985300242)
✓ qualify-ci / perf-floors in 10m17s (ID 161985300249)
✓ qualify-ci / lint in 6m53s (ID 161985300326)
✓ qualify-ci / tutorial-tests in 53s (ID 161985300433)
* qualify-ci / test (3.14) (ID 161985301325)
  * Run tests
* qualify-ci / test (3.12) (ID 161985301402)
  * Run tests (coverage leg)
* qualify-ci / test (3.13) (ID 161985301767)
  * Run tests
- qualify-ci / test-shard (ID 161985302964)

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
build: .github#4

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0prgyawAAAADIEJXDD3jTTLV/NHtypzd/TEFYMzExMDAwMTEyMDM1AEVkZ2U=
build: .github#7

! Failed to restore: Cache service responded with 400
build: .github#24

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, sdist): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-prepare: .github#9

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (macos-latest, sdist): .github#2

- Due to capacity constraints, jobs targeting macOS arm64 runners may experience longer queue times.
exercise-legs (macos-latest, sdist): .github#1

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, wheel): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (macos-latest, wheel): .github#2

- Due to capacity constraints, jobs targeting macOS arm64 runners may experience longer queue times.
exercise-legs (macos-latest, wheel): .github#1

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / prepare: .github#10

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / build-core / build-core: .github#5

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0uroyawAAAAAeCbgti9EiSLcPsxsHnyhXU1RCRURHRTA0MTQARWRnZQ==
qualify-ci / build-core / build-core: .github#7

! Failed to restore: Cache service responded with 400
qualify-ci / build-core / build-core: .github#25

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise: .github#4

Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0-2 Release · 52368636033
Triggered via workflow_dispatch about 1 hour ago

JOBS
✓ identity in 1m3s (ID 161978774523)
✓ build in 47s (ID 161979467896)
✓ exercise-legs (ubuntu-latest, sdist) in 56s (ID 161979996237)
✓ qualify-prepare in 30s (ID 161979996267)
✓ exercise-legs (macos-latest, sdist) in 1m42s (ID 161979996313)
✓ exercise-legs (ubuntu-latest, wheel) in 1m2s (ID 161979996710)
✓ exercise-legs (macos-latest, wheel) in 2m7s (ID 161979996784)
- stash (ID 161979999383)
✓ qualify-ci / prepare in 22s (ID 161980368483)
- qualify-ci / docs-build (ID 161980372907)
- qualify-ci / release-core-floor-smoke (ID 161980373330)
✓ qualify-ci / build-core / build-core in 7m31s (ID 161980670625)
✓ exercise in 24s (ID 161981303712)
✓ qualify-ci / ace-page-group-isolation in 1m22s (ID 161985300212)
✓ qualify-ci / visual-test in 35m6s (ID 161985300242)
✓ qualify-ci / perf-floors in 10m17s (ID 161985300249)
✓ qualify-ci / lint in 6m53s (ID 161985300326)
✓ qualify-ci / tutorial-tests in 53s (ID 161985300433)
* qualify-ci / test (3.14) (ID 161985301325)
  * Run tests
* qualify-ci / test (3.12) (ID 161985301402)
  * Run tests (coverage leg)
* qualify-ci / test (3.13) (ID 161985301767)
  * Run tests
- qualify-ci / test-shard (ID 161985302964)

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
build: .github#4

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0prgyawAAAADIEJXDD3jTTLV/NHtypzd/TEFYMzExMDAwMTEyMDM1AEVkZ2U=
build: .github#7

! Failed to restore: Cache service responded with 400
build: .github#24

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, sdist): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-prepare: .github#9

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (macos-latest, sdist): .github#2

- Due to capacity constraints, jobs targeting macOS arm64 runners may experience longer queue times.
exercise-legs (macos-latest, sdist): .github#1

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, wheel): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (macos-latest, wheel): .github#2

- Due to capacity constraints, jobs targeting macOS arm64 runners may experience longer queue times.
exercise-legs (macos-latest, wheel): .github#1

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / prepare: .github#10

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / build-core / build-core: .github#5

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0uroyawAAAAAeCbgti9EiSLcPsxsHnyhXU1RCRURHRTA0MTQARWRnZQ==
qualify-ci / build-core / build-core: .github#7

! Failed to restore: Cache service responded with 400
qualify-ci / build-core / build-core: .github#25

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise: .github#4

Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0-2 Release · 52368636033
Triggered via workflow_dispatch about 1 hour ago

JOBS
✓ identity in 1m3s (ID 161978774523)
✓ build in 47s (ID 161979467896)
✓ exercise-legs (ubuntu-latest, sdist) in 56s (ID 161979996237)
✓ qualify-prepare in 30s (ID 161979996267)
✓ exercise-legs (macos-latest, sdist) in 1m42s (ID 161979996313)
✓ exercise-legs (ubuntu-latest, wheel) in 1m2s (ID 161979996710)
✓ exercise-legs (macos-latest, wheel) in 2m7s (ID 161979996784)
- stash (ID 161979999383)
✓ qualify-ci / prepare in 22s (ID 161980368483)
- qualify-ci / docs-build (ID 161980372907)
- qualify-ci / release-core-floor-smoke (ID 161980373330)
✓ qualify-ci / build-core / build-core in 7m31s (ID 161980670625)
✓ exercise in 24s (ID 161981303712)
✓ qualify-ci / ace-page-group-isolation in 1m22s (ID 161985300212)
✓ qualify-ci / visual-test in 35m6s (ID 161985300242)
✓ qualify-ci / perf-floors in 10m17s (ID 161985300249)
✓ qualify-ci / lint in 6m53s (ID 161985300326)
✓ qualify-ci / tutorial-tests in 53s (ID 161985300433)
* qualify-ci / test (3.14) (ID 161985301325)
  * Run tests
* qualify-ci / test (3.12) (ID 161985301402)
  * Run tests (coverage leg)
* qualify-ci / test (3.13) (ID 161985301767)
  * Run tests
- qualify-ci / test-shard (ID 161985302964)

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
build: .github#4

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0prgyawAAAADIEJXDD3jTTLV/NHtypzd/TEFYMzExMDAwMTEyMDM1AEVkZ2U=
build: .github#7

! Failed to restore: Cache service responded with 400
build: .github#24

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, sdist): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-prepare: .github#9

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (macos-latest, sdist): .github#2

- Due to capacity constraints, jobs targeting macOS arm64 runners may experience longer queue times.
exercise-legs (macos-latest, sdist): .github#1

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, wheel): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (macos-latest, wheel): .github#2

- Due to capacity constraints, jobs targeting macOS arm64 runners may experience longer queue times.
exercise-legs (macos-latest, wheel): .github#1

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / prepare: .github#10

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / build-core / build-core: .github#5

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0uroyawAAAAAeCbgti9EiSLcPsxsHnyhXU1RCRURHRTA0MTQARWRnZQ==
qualify-ci / build-core / build-core: .github#7

! Failed to restore: Cache service responded with 400
qualify-ci / build-core / build-core: .github#25

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise: .github#4

Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0-2 Release · 52368636033
Triggered via workflow_dispatch about 1 hour ago

JOBS
✓ identity in 1m3s (ID 161978774523)
✓ build in 47s (ID 161979467896)
✓ exercise-legs (ubuntu-latest, sdist) in 56s (ID 161979996237)
✓ qualify-prepare in 30s (ID 161979996267)
✓ exercise-legs (macos-latest, sdist) in 1m42s (ID 161979996313)
✓ exercise-legs (ubuntu-latest, wheel) in 1m2s (ID 161979996710)
✓ exercise-legs (macos-latest, wheel) in 2m7s (ID 161979996784)
- stash (ID 161979999383)
✓ qualify-ci / prepare in 22s (ID 161980368483)
- qualify-ci / docs-build (ID 161980372907)
- qualify-ci / release-core-floor-smoke (ID 161980373330)
✓ qualify-ci / build-core / build-core in 7m31s (ID 161980670625)
✓ exercise in 24s (ID 161981303712)
✓ qualify-ci / ace-page-group-isolation in 1m22s (ID 161985300212)
✓ qualify-ci / visual-test in 35m6s (ID 161985300242)
✓ qualify-ci / perf-floors in 10m17s (ID 161985300249)
✓ qualify-ci / lint in 6m53s (ID 161985300326)
✓ qualify-ci / tutorial-tests in 53s (ID 161985300433)
* qualify-ci / test (3.14) (ID 161985301325)
  * Run tests
* qualify-ci / test (3.12) (ID 161985301402)
  * Run tests (coverage leg)
* qualify-ci / test (3.13) (ID 161985301767)
  * Run tests
- qualify-ci / test-shard (ID 161985302964)

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
build: .github#4

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0prgyawAAAADIEJXDD3jTTLV/NHtypzd/TEFYMzExMDAwMTEyMDM1AEVkZ2U=
build: .github#7

! Failed to restore: Cache service responded with 400
build: .github#24

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, sdist): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-prepare: .github#9

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (macos-latest, sdist): .github#2

- Due to capacity constraints, jobs targeting macOS arm64 runners may experience longer queue times.
exercise-legs (macos-latest, sdist): .github#1

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, wheel): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (macos-latest, wheel): .github#2

- Due to capacity constraints, jobs targeting macOS arm64 runners may experience longer queue times.
exercise-legs (macos-latest, wheel): .github#1

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / prepare: .github#10

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / build-core / build-core: .github#5

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0uroyawAAAAAeCbgti9EiSLcPsxsHnyhXU1RCRURHRTA0MTQARWRnZQ==
qualify-ci / build-core / build-core: .github#7

! Failed to restore: Cache service responded with 400
qualify-ci / build-core / build-core: .github#25

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise: .github#4

Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0-2 Release · 52368636033
Triggered via workflow_dispatch about 1 hour ago

JOBS
✓ identity in 1m3s (ID 161978774523)
✓ build in 47s (ID 161979467896)
✓ exercise-legs (ubuntu-latest, sdist) in 56s (ID 161979996237)
✓ qualify-prepare in 30s (ID 161979996267)
✓ exercise-legs (macos-latest, sdist) in 1m42s (ID 161979996313)
✓ exercise-legs (ubuntu-latest, wheel) in 1m2s (ID 161979996710)
✓ exercise-legs (macos-latest, wheel) in 2m7s (ID 161979996784)
- stash (ID 161979999383)
✓ qualify-ci / prepare in 22s (ID 161980368483)
- qualify-ci / docs-build (ID 161980372907)
- qualify-ci / release-core-floor-smoke (ID 161980373330)
✓ qualify-ci / build-core / build-core in 7m31s (ID 161980670625)
✓ exercise in 24s (ID 161981303712)
✓ qualify-ci / ace-page-group-isolation in 1m22s (ID 161985300212)
✓ qualify-ci / visual-test in 35m6s (ID 161985300242)
✓ qualify-ci / perf-floors in 10m17s (ID 161985300249)
✓ qualify-ci / lint in 6m53s (ID 161985300326)
✓ qualify-ci / tutorial-tests in 53s (ID 161985300433)
* qualify-ci / test (3.14) (ID 161985301325)
  * Run tests
* qualify-ci / test (3.12) (ID 161985301402)
  * Run tests (coverage leg)
* qualify-ci / test (3.13) (ID 161985301767)
  * Run tests
- qualify-ci / test-shard (ID 161985302964)

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
build: .github#4

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0prgyawAAAADIEJXDD3jTTLV/NHtypzd/TEFYMzExMDAwMTEyMDM1AEVkZ2U=
build: .github#7

! Failed to restore: Cache service responded with 400
build: .github#24

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, sdist): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-prepare: .github#9

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (macos-latest, sdist): .github#2

- Due to capacity constraints, jobs targeting macOS arm64 runners may experience longer queue times.
exercise-legs (macos-latest, sdist): .github#1

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, wheel): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (macos-latest, wheel): .github#2

- Due to capacity constraints, jobs targeting macOS arm64 runners may experience longer queue times.
exercise-legs (macos-latest, wheel): .github#1

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / prepare: .github#10

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / build-core / build-core: .github#5

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0uroyawAAAAAeCbgti9EiSLcPsxsHnyhXU1RCRURHRTA0MTQARWRnZQ==
qualify-ci / build-core / build-core: .github#7

! Failed to restore: Cache service responded with 400
qualify-ci / build-core / build-core: .github#25

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise: .github#4

Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0-2 Release · 52368636033
Triggered via workflow_dispatch about 1 hour ago

JOBS
✓ identity in 1m3s (ID 161978774523)
✓ build in 47s (ID 161979467896)
✓ exercise-legs (ubuntu-latest, sdist) in 56s (ID 161979996237)
✓ qualify-prepare in 30s (ID 161979996267)
✓ exercise-legs (macos-latest, sdist) in 1m42s (ID 161979996313)
✓ exercise-legs (ubuntu-latest, wheel) in 1m2s (ID 161979996710)
✓ exercise-legs (macos-latest, wheel) in 2m7s (ID 161979996784)
- stash (ID 161979999383)
✓ qualify-ci / prepare in 22s (ID 161980368483)
- qualify-ci / docs-build (ID 161980372907)
- qualify-ci / release-core-floor-smoke (ID 161980373330)
✓ qualify-ci / build-core / build-core in 7m31s (ID 161980670625)
✓ exercise in 24s (ID 161981303712)
✓ qualify-ci / ace-page-group-isolation in 1m22s (ID 161985300212)
✓ qualify-ci / visual-test in 35m6s (ID 161985300242)
✓ qualify-ci / perf-floors in 10m17s (ID 161985300249)
✓ qualify-ci / lint in 6m53s (ID 161985300326)
✓ qualify-ci / tutorial-tests in 53s (ID 161985300433)
* qualify-ci / test (3.14) (ID 161985301325)
  * Run tests
* qualify-ci / test (3.12) (ID 161985301402)
  * Run tests (coverage leg)
* qualify-ci / test (3.13) (ID 161985301767)
  * Run tests
- qualify-ci / test-shard (ID 161985302964)

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
build: .github#4

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0prgyawAAAADIEJXDD3jTTLV/NHtypzd/TEFYMzExMDAwMTEyMDM1AEVkZ2U=
build: .github#7

! Failed to restore: Cache service responded with 400
build: .github#24

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, sdist): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-prepare: .github#9

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (macos-latest, sdist): .github#2

- Due to capacity constraints, jobs targeting macOS arm64 runners may experience longer queue times.
exercise-legs (macos-latest, sdist): .github#1

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, wheel): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (macos-latest, wheel): .github#2

- Due to capacity constraints, jobs targeting macOS arm64 runners may experience longer queue times.
exercise-legs (macos-latest, wheel): .github#1

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / prepare: .github#10

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / build-core / build-core: .github#5

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0uroyawAAAAAeCbgti9EiSLcPsxsHnyhXU1RCRURHRTA0MTQARWRnZQ==
qualify-ci / build-core / build-core: .github#7

! Failed to restore: Cache service responded with 400
qualify-ci / build-core / build-core: .github#25

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise: .github#4

Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0-2 Release · 52368636033
Triggered via workflow_dispatch about 1 hour ago

JOBS
✓ identity in 1m3s (ID 161978774523)
✓ build in 47s (ID 161979467896)
✓ exercise-legs (ubuntu-latest, sdist) in 56s (ID 161979996237)
✓ qualify-prepare in 30s (ID 161979996267)
✓ exercise-legs (macos-latest, sdist) in 1m42s (ID 161979996313)
✓ exercise-legs (ubuntu-latest, wheel) in 1m2s (ID 161979996710)
✓ exercise-legs (macos-latest, wheel) in 2m7s (ID 161979996784)
- stash (ID 161979999383)
✓ qualify-ci / prepare in 22s (ID 161980368483)
- qualify-ci / docs-build (ID 161980372907)
- qualify-ci / release-core-floor-smoke (ID 161980373330)
✓ qualify-ci / build-core / build-core in 7m31s (ID 161980670625)
✓ exercise in 24s (ID 161981303712)
✓ qualify-ci / ace-page-group-isolation in 1m22s (ID 161985300212)
✓ qualify-ci / visual-test in 35m6s (ID 161985300242)
✓ qualify-ci / perf-floors in 10m17s (ID 161985300249)
✓ qualify-ci / lint in 6m53s (ID 161985300326)
✓ qualify-ci / tutorial-tests in 53s (ID 161985300433)
* qualify-ci / test (3.14) (ID 161985301325)
  * Run tests
* qualify-ci / test (3.12) (ID 161985301402)
  * Run tests (coverage leg)
* qualify-ci / test (3.13) (ID 161985301767)
  * Run tests
- qualify-ci / test-shard (ID 161985302964)

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
build: .github#4

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0prgyawAAAADIEJXDD3jTTLV/NHtypzd/TEFYMzExMDAwMTEyMDM1AEVkZ2U=
build: .github#7

! Failed to restore: Cache service responded with 400
build: .github#24

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, sdist): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-prepare: .github#9

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (macos-latest, sdist): .github#2

- Due to capacity constraints, jobs targeting macOS arm64 runners may experience longer queue times.
exercise-legs (macos-latest, sdist): .github#1

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, wheel): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (macos-latest, wheel): .github#2

- Due to capacity constraints, jobs targeting macOS arm64 runners may experience longer queue times.
exercise-legs (macos-latest, wheel): .github#1

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / prepare: .github#10

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / build-core / build-core: .github#5

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0uroyawAAAAAeCbgti9EiSLcPsxsHnyhXU1RCRURHRTA0MTQARWRnZQ==
qualify-ci / build-core / build-core: .github#7

! Failed to restore: Cache service responded with 400
qualify-ci / build-core / build-core: .github#25

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise: .github#4

Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0-2 Release · 52368636033
Triggered via workflow_dispatch about 1 hour ago

JOBS
✓ identity in 1m3s (ID 161978774523)
✓ build in 47s (ID 161979467896)
✓ exercise-legs (ubuntu-latest, sdist) in 56s (ID 161979996237)
✓ qualify-prepare in 30s (ID 161979996267)
✓ exercise-legs (macos-latest, sdist) in 1m42s (ID 161979996313)
✓ exercise-legs (ubuntu-latest, wheel) in 1m2s (ID 161979996710)
✓ exercise-legs (macos-latest, wheel) in 2m7s (ID 161979996784)
- stash (ID 161979999383)
✓ qualify-ci / prepare in 22s (ID 161980368483)
- qualify-ci / docs-build (ID 161980372907)
- qualify-ci / release-core-floor-smoke (ID 161980373330)
✓ qualify-ci / build-core / build-core in 7m31s (ID 161980670625)
✓ exercise in 24s (ID 161981303712)
✓ qualify-ci / ace-page-group-isolation in 1m22s (ID 161985300212)
✓ qualify-ci / visual-test in 35m6s (ID 161985300242)
✓ qualify-ci / perf-floors in 10m17s (ID 161985300249)
✓ qualify-ci / lint in 6m53s (ID 161985300326)
✓ qualify-ci / tutorial-tests in 53s (ID 161985300433)
* qualify-ci / test (3.14) (ID 161985301325)
  * Run tests
* qualify-ci / test (3.12) (ID 161985301402)
  * Run tests (coverage leg)
* qualify-ci / test (3.13) (ID 161985301767)
  * Run tests
- qualify-ci / test-shard (ID 161985302964)

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
build: .github#4

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0prgyawAAAADIEJXDD3jTTLV/NHtypzd/TEFYMzExMDAwMTEyMDM1AEVkZ2U=
build: .github#7

! Failed to restore: Cache service responded with 400
build: .github#24

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, sdist): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-prepare: .github#9

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (macos-latest, sdist): .github#2

- Due to capacity constraints, jobs targeting macOS arm64 runners may experience longer queue times.
exercise-legs (macos-latest, sdist): .github#1

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, wheel): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (macos-latest, wheel): .github#2

- Due to capacity constraints, jobs targeting macOS arm64 runners may experience longer queue times.
exercise-legs (macos-latest, wheel): .github#1

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / prepare: .github#10

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / build-core / build-core: .github#5

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0uroyawAAAAAeCbgti9EiSLcPsxsHnyhXU1RCRURHRTA0MTQARWRnZQ==
qualify-ci / build-core / build-core: .github#7

! Failed to restore: Cache service responded with 400
qualify-ci / build-core / build-core: .github#25

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise: .github#4

Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0-2 Release · 52368636033
Triggered via workflow_dispatch about 1 hour ago

JOBS
✓ identity in 1m3s (ID 161978774523)
✓ build in 47s (ID 161979467896)
✓ exercise-legs (ubuntu-latest, sdist) in 56s (ID 161979996237)
✓ qualify-prepare in 30s (ID 161979996267)
✓ exercise-legs (macos-latest, sdist) in 1m42s (ID 161979996313)
✓ exercise-legs (ubuntu-latest, wheel) in 1m2s (ID 161979996710)
✓ exercise-legs (macos-latest, wheel) in 2m7s (ID 161979996784)
- stash (ID 161979999383)
✓ qualify-ci / prepare in 22s (ID 161980368483)
- qualify-ci / docs-build (ID 161980372907)
- qualify-ci / release-core-floor-smoke (ID 161980373330)
✓ qualify-ci / build-core / build-core in 7m31s (ID 161980670625)
✓ exercise in 24s (ID 161981303712)
✓ qualify-ci / ace-page-group-isolation in 1m22s (ID 161985300212)
✓ qualify-ci / visual-test in 35m6s (ID 161985300242)
✓ qualify-ci / perf-floors in 10m17s (ID 161985300249)
✓ qualify-ci / lint in 6m53s (ID 161985300326)
✓ qualify-ci / tutorial-tests in 53s (ID 161985300433)
✓ qualify-ci / test (3.14) in 1h5m15s (ID 161985301325)
* qualify-ci / test (3.12) (ID 161985301402)
  * Run tests (coverage leg)
* qualify-ci / test (3.13) (ID 161985301767)
  * Run tests
- qualify-ci / test-shard (ID 161985302964)

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
build: .github#4

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0prgyawAAAADIEJXDD3jTTLV/NHtypzd/TEFYMzExMDAwMTEyMDM1AEVkZ2U=
build: .github#7

! Failed to restore: Cache service responded with 400
build: .github#24

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, sdist): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-prepare: .github#9

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (macos-latest, sdist): .github#2

- Due to capacity constraints, jobs targeting macOS arm64 runners may experience longer queue times.
exercise-legs (macos-latest, sdist): .github#1

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, wheel): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (macos-latest, wheel): .github#2

- Due to capacity constraints, jobs targeting macOS arm64 runners may experience longer queue times.
exercise-legs (macos-latest, wheel): .github#1

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / prepare: .github#10

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / build-core / build-core: .github#5

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0uroyawAAAAAeCbgti9EiSLcPsxsHnyhXU1RCRURHRTA0MTQARWRnZQ==
qualify-ci / build-core / build-core: .github#7

! Failed to restore: Cache service responded with 400
qualify-ci / build-core / build-core: .github#25

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise: .github#4

Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0-2 Release · 52368636033
Triggered via workflow_dispatch about 1 hour ago

JOBS
✓ identity in 1m3s (ID 161978774523)
✓ build in 47s (ID 161979467896)
✓ exercise-legs (ubuntu-latest, sdist) in 56s (ID 161979996237)
✓ qualify-prepare in 30s (ID 161979996267)
✓ exercise-legs (macos-latest, sdist) in 1m42s (ID 161979996313)
✓ exercise-legs (ubuntu-latest, wheel) in 1m2s (ID 161979996710)
✓ exercise-legs (macos-latest, wheel) in 2m7s (ID 161979996784)
- stash (ID 161979999383)
✓ qualify-ci / prepare in 22s (ID 161980368483)
- qualify-ci / docs-build (ID 161980372907)
- qualify-ci / release-core-floor-smoke (ID 161980373330)
✓ qualify-ci / build-core / build-core in 7m31s (ID 161980670625)
✓ exercise in 24s (ID 161981303712)
✓ qualify-ci / ace-page-group-isolation in 1m22s (ID 161985300212)
✓ qualify-ci / visual-test in 35m6s (ID 161985300242)
✓ qualify-ci / perf-floors in 10m17s (ID 161985300249)
✓ qualify-ci / lint in 6m53s (ID 161985300326)
✓ qualify-ci / tutorial-tests in 53s (ID 161985300433)
✓ qualify-ci / test (3.14) in 1h5m15s (ID 161985301325)
* qualify-ci / test (3.12) (ID 161985301402)
  * Run tests (coverage leg)
* qualify-ci / test (3.13) (ID 161985301767)
  * Run tests
- qualify-ci / test-shard (ID 161985302964)

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
build: .github#4

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0prgyawAAAADIEJXDD3jTTLV/NHtypzd/TEFYMzExMDAwMTEyMDM1AEVkZ2U=
build: .github#7

! Failed to restore: Cache service responded with 400
build: .github#24

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, sdist): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-prepare: .github#9

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (macos-latest, sdist): .github#2

- Due to capacity constraints, jobs targeting macOS arm64 runners may experience longer queue times.
exercise-legs (macos-latest, sdist): .github#1

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, wheel): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (macos-latest, wheel): .github#2

- Due to capacity constraints, jobs targeting macOS arm64 runners may experience longer queue times.
exercise-legs (macos-latest, wheel): .github#1

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / prepare: .github#10

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / build-core / build-core: .github#5

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0uroyawAAAAAeCbgti9EiSLcPsxsHnyhXU1RCRURHRTA0MTQARWRnZQ==
qualify-ci / build-core / build-core: .github#7

! Failed to restore: Cache service responded with 400
qualify-ci / build-core / build-core: .github#25

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise: .github#4

Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0-2 Release · 52368636033
Triggered via workflow_dispatch about 1 hour ago

JOBS
✓ identity in 1m3s (ID 161978774523)
✓ build in 47s (ID 161979467896)
✓ exercise-legs (ubuntu-latest, sdist) in 56s (ID 161979996237)
✓ qualify-prepare in 30s (ID 161979996267)
✓ exercise-legs (macos-latest, sdist) in 1m42s (ID 161979996313)
✓ exercise-legs (ubuntu-latest, wheel) in 1m2s (ID 161979996710)
✓ exercise-legs (macos-latest, wheel) in 2m7s (ID 161979996784)
- stash (ID 161979999383)
✓ qualify-ci / prepare in 22s (ID 161980368483)
- qualify-ci / docs-build (ID 161980372907)
- qualify-ci / release-core-floor-smoke (ID 161980373330)
✓ qualify-ci / build-core / build-core in 7m31s (ID 161980670625)
✓ exercise in 24s (ID 161981303712)
✓ qualify-ci / ace-page-group-isolation in 1m22s (ID 161985300212)
✓ qualify-ci / visual-test in 35m6s (ID 161985300242)
✓ qualify-ci / perf-floors in 10m17s (ID 161985300249)
✓ qualify-ci / lint in 6m53s (ID 161985300326)
✓ qualify-ci / tutorial-tests in 53s (ID 161985300433)
✓ qualify-ci / test (3.14) in 1h5m15s (ID 161985301325)
* qualify-ci / test (3.12) (ID 161985301402)
  * Run tests (coverage leg)
* qualify-ci / test (3.13) (ID 161985301767)
  * Run tests
- qualify-ci / test-shard (ID 161985302964)

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
build: .github#4

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0prgyawAAAADIEJXDD3jTTLV/NHtypzd/TEFYMzExMDAwMTEyMDM1AEVkZ2U=
build: .github#7

! Failed to restore: Cache service responded with 400
build: .github#24

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, sdist): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-prepare: .github#9

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (macos-latest, sdist): .github#2

- Due to capacity constraints, jobs targeting macOS arm64 runners may experience longer queue times.
exercise-legs (macos-latest, sdist): .github#1

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, wheel): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (macos-latest, wheel): .github#2

- Due to capacity constraints, jobs targeting macOS arm64 runners may experience longer queue times.
exercise-legs (macos-latest, wheel): .github#1

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / prepare: .github#10

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / build-core / build-core: .github#5

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0uroyawAAAAAeCbgti9EiSLcPsxsHnyhXU1RCRURHRTA0MTQARWRnZQ==
qualify-ci / build-core / build-core: .github#7

! Failed to restore: Cache service responded with 400
qualify-ci / build-core / build-core: .github#25

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise: .github#4

Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0-2 Release · 52368636033
Triggered via workflow_dispatch about 1 hour ago

JOBS
✓ identity in 1m3s (ID 161978774523)
✓ build in 47s (ID 161979467896)
✓ exercise-legs (ubuntu-latest, sdist) in 56s (ID 161979996237)
✓ qualify-prepare in 30s (ID 161979996267)
✓ exercise-legs (macos-latest, sdist) in 1m42s (ID 161979996313)
✓ exercise-legs (ubuntu-latest, wheel) in 1m2s (ID 161979996710)
✓ exercise-legs (macos-latest, wheel) in 2m7s (ID 161979996784)
- stash (ID 161979999383)
✓ qualify-ci / prepare in 22s (ID 161980368483)
- qualify-ci / docs-build (ID 161980372907)
- qualify-ci / release-core-floor-smoke (ID 161980373330)
✓ qualify-ci / build-core / build-core in 7m31s (ID 161980670625)
✓ exercise in 24s (ID 161981303712)
✓ qualify-ci / ace-page-group-isolation in 1m22s (ID 161985300212)
✓ qualify-ci / visual-test in 35m6s (ID 161985300242)
✓ qualify-ci / perf-floors in 10m17s (ID 161985300249)
✓ qualify-ci / lint in 6m53s (ID 161985300326)
✓ qualify-ci / tutorial-tests in 53s (ID 161985300433)
✓ qualify-ci / test (3.14) in 1h5m15s (ID 161985301325)
* qualify-ci / test (3.12) (ID 161985301402)
  * Run tests (coverage leg)
* qualify-ci / test (3.13) (ID 161985301767)
  * Run tests
- qualify-ci / test-shard (ID 161985302964)

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
build: .github#4

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0prgyawAAAADIEJXDD3jTTLV/NHtypzd/TEFYMzExMDAwMTEyMDM1AEVkZ2U=
build: .github#7

! Failed to restore: Cache service responded with 400
build: .github#24

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, sdist): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-prepare: .github#9

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (macos-latest, sdist): .github#2

- Due to capacity constraints, jobs targeting macOS arm64 runners may experience longer queue times.
exercise-legs (macos-latest, sdist): .github#1

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, wheel): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (macos-latest, wheel): .github#2

- Due to capacity constraints, jobs targeting macOS arm64 runners may experience longer queue times.
exercise-legs (macos-latest, wheel): .github#1

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / prepare: .github#10

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / build-core / build-core: .github#5

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0uroyawAAAAAeCbgti9EiSLcPsxsHnyhXU1RCRURHRTA0MTQARWRnZQ==
qualify-ci / build-core / build-core: .github#7

! Failed to restore: Cache service responded with 400
qualify-ci / build-core / build-core: .github#25

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise: .github#4

Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0-2 Release · 52368636033
Triggered via workflow_dispatch about 1 hour ago

JOBS
✓ identity in 1m3s (ID 161978774523)
✓ build in 47s (ID 161979467896)
✓ exercise-legs (ubuntu-latest, sdist) in 56s (ID 161979996237)
✓ qualify-prepare in 30s (ID 161979996267)
✓ exercise-legs (macos-latest, sdist) in 1m42s (ID 161979996313)
✓ exercise-legs (ubuntu-latest, wheel) in 1m2s (ID 161979996710)
✓ exercise-legs (macos-latest, wheel) in 2m7s (ID 161979996784)
- stash (ID 161979999383)
✓ qualify-ci / prepare in 22s (ID 161980368483)
- qualify-ci / docs-build (ID 161980372907)
- qualify-ci / release-core-floor-smoke (ID 161980373330)
✓ qualify-ci / build-core / build-core in 7m31s (ID 161980670625)
✓ exercise in 24s (ID 161981303712)
✓ qualify-ci / ace-page-group-isolation in 1m22s (ID 161985300212)
✓ qualify-ci / visual-test in 35m6s (ID 161985300242)
✓ qualify-ci / perf-floors in 10m17s (ID 161985300249)
✓ qualify-ci / lint in 6m53s (ID 161985300326)
✓ qualify-ci / tutorial-tests in 53s (ID 161985300433)
✓ qualify-ci / test (3.14) in 1h5m15s (ID 161985301325)
* qualify-ci / test (3.12) (ID 161985301402)
  * Run tests (coverage leg)
* qualify-ci / test (3.13) (ID 161985301767)
  * Run tests
- qualify-ci / test-shard (ID 161985302964)

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
build: .github#4

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0prgyawAAAADIEJXDD3jTTLV/NHtypzd/TEFYMzExMDAwMTEyMDM1AEVkZ2U=
build: .github#7

! Failed to restore: Cache service responded with 400
build: .github#24

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, sdist): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-prepare: .github#9

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (macos-latest, sdist): .github#2

- Due to capacity constraints, jobs targeting macOS arm64 runners may experience longer queue times.
exercise-legs (macos-latest, sdist): .github#1

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, wheel): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (macos-latest, wheel): .github#2

- Due to capacity constraints, jobs targeting macOS arm64 runners may experience longer queue times.
exercise-legs (macos-latest, wheel): .github#1

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / prepare: .github#10

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / build-core / build-core: .github#5

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0uroyawAAAAAeCbgti9EiSLcPsxsHnyhXU1RCRURHRTA0MTQARWRnZQ==
qualify-ci / build-core / build-core: .github#7

! Failed to restore: Cache service responded with 400
qualify-ci / build-core / build-core: .github#25

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise: .github#4

Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0-2 Release · 52368636033
Triggered via workflow_dispatch about 1 hour ago

JOBS
✓ identity in 1m3s (ID 161978774523)
✓ build in 47s (ID 161979467896)
✓ exercise-legs (ubuntu-latest, sdist) in 56s (ID 161979996237)
✓ qualify-prepare in 30s (ID 161979996267)
✓ exercise-legs (macos-latest, sdist) in 1m42s (ID 161979996313)
✓ exercise-legs (ubuntu-latest, wheel) in 1m2s (ID 161979996710)
✓ exercise-legs (macos-latest, wheel) in 2m7s (ID 161979996784)
- stash (ID 161979999383)
✓ qualify-ci / prepare in 22s (ID 161980368483)
- qualify-ci / docs-build (ID 161980372907)
- qualify-ci / release-core-floor-smoke (ID 161980373330)
✓ qualify-ci / build-core / build-core in 7m31s (ID 161980670625)
✓ exercise in 24s (ID 161981303712)
✓ qualify-ci / ace-page-group-isolation in 1m22s (ID 161985300212)
✓ qualify-ci / visual-test in 35m6s (ID 161985300242)
✓ qualify-ci / perf-floors in 10m17s (ID 161985300249)
✓ qualify-ci / lint in 6m53s (ID 161985300326)
✓ qualify-ci / tutorial-tests in 53s (ID 161985300433)
✓ qualify-ci / test (3.14) in 1h5m15s (ID 161985301325)
* qualify-ci / test (3.12) (ID 161985301402)
  * Run tests (coverage leg)
* qualify-ci / test (3.13) (ID 161985301767)
  * Run tests
- qualify-ci / test-shard (ID 161985302964)

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
build: .github#4

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0prgyawAAAADIEJXDD3jTTLV/NHtypzd/TEFYMzExMDAwMTEyMDM1AEVkZ2U=
build: .github#7

! Failed to restore: Cache service responded with 400
build: .github#24

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, sdist): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-prepare: .github#9

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (macos-latest, sdist): .github#2

- Due to capacity constraints, jobs targeting macOS arm64 runners may experience longer queue times.
exercise-legs (macos-latest, sdist): .github#1

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, wheel): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (macos-latest, wheel): .github#2

- Due to capacity constraints, jobs targeting macOS arm64 runners may experience longer queue times.
exercise-legs (macos-latest, wheel): .github#1

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / prepare: .github#10

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / build-core / build-core: .github#5

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0uroyawAAAAAeCbgti9EiSLcPsxsHnyhXU1RCRURHRTA0MTQARWRnZQ==
qualify-ci / build-core / build-core: .github#7

! Failed to restore: Cache service responded with 400
qualify-ci / build-core / build-core: .github#25

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise: .github#4

Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0-2 Release · 52368636033
Triggered via workflow_dispatch about 1 hour ago

JOBS
✓ identity in 1m3s (ID 161978774523)
✓ build in 47s (ID 161979467896)
✓ exercise-legs (ubuntu-latest, sdist) in 56s (ID 161979996237)
✓ qualify-prepare in 30s (ID 161979996267)
✓ exercise-legs (macos-latest, sdist) in 1m42s (ID 161979996313)
✓ exercise-legs (ubuntu-latest, wheel) in 1m2s (ID 161979996710)
✓ exercise-legs (macos-latest, wheel) in 2m7s (ID 161979996784)
- stash (ID 161979999383)
✓ qualify-ci / prepare in 22s (ID 161980368483)
- qualify-ci / docs-build (ID 161980372907)
- qualify-ci / release-core-floor-smoke (ID 161980373330)
✓ qualify-ci / build-core / build-core in 7m31s (ID 161980670625)
✓ exercise in 24s (ID 161981303712)
✓ qualify-ci / ace-page-group-isolation in 1m22s (ID 161985300212)
✓ qualify-ci / visual-test in 35m6s (ID 161985300242)
✓ qualify-ci / perf-floors in 10m17s (ID 161985300249)
✓ qualify-ci / lint in 6m53s (ID 161985300326)
✓ qualify-ci / tutorial-tests in 53s (ID 161985300433)
✓ qualify-ci / test (3.14) in 1h5m15s (ID 161985301325)
* qualify-ci / test (3.12) (ID 161985301402)
  * Run tests (coverage leg)
* qualify-ci / test (3.13) (ID 161985301767)
  * Run tests
- qualify-ci / test-shard (ID 161985302964)

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
build: .github#4

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0prgyawAAAADIEJXDD3jTTLV/NHtypzd/TEFYMzExMDAwMTEyMDM1AEVkZ2U=
build: .github#7

! Failed to restore: Cache service responded with 400
build: .github#24

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, sdist): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-prepare: .github#9

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (macos-latest, sdist): .github#2

- Due to capacity constraints, jobs targeting macOS arm64 runners may experience longer queue times.
exercise-legs (macos-latest, sdist): .github#1

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, wheel): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (macos-latest, wheel): .github#2

- Due to capacity constraints, jobs targeting macOS arm64 runners may experience longer queue times.
exercise-legs (macos-latest, wheel): .github#1

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / prepare: .github#10

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / build-core / build-core: .github#5

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0uroyawAAAAAeCbgti9EiSLcPsxsHnyhXU1RCRURHRTA0MTQARWRnZQ==
qualify-ci / build-core / build-core: .github#7

! Failed to restore: Cache service responded with 400
qualify-ci / build-core / build-core: .github#25

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise: .github#4

Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0-2 Release · 52368636033
Triggered via workflow_dispatch about 1 hour ago

JOBS
✓ identity in 1m3s (ID 161978774523)
✓ build in 47s (ID 161979467896)
✓ exercise-legs (ubuntu-latest, sdist) in 56s (ID 161979996237)
✓ qualify-prepare in 30s (ID 161979996267)
✓ exercise-legs (macos-latest, sdist) in 1m42s (ID 161979996313)
✓ exercise-legs (ubuntu-latest, wheel) in 1m2s (ID 161979996710)
✓ exercise-legs (macos-latest, wheel) in 2m7s (ID 161979996784)
- stash (ID 161979999383)
✓ qualify-ci / prepare in 22s (ID 161980368483)
- qualify-ci / docs-build (ID 161980372907)
- qualify-ci / release-core-floor-smoke (ID 161980373330)
✓ qualify-ci / build-core / build-core in 7m31s (ID 161980670625)
✓ exercise in 24s (ID 161981303712)
✓ qualify-ci / ace-page-group-isolation in 1m22s (ID 161985300212)
✓ qualify-ci / visual-test in 35m6s (ID 161985300242)
✓ qualify-ci / perf-floors in 10m17s (ID 161985300249)
✓ qualify-ci / lint in 6m53s (ID 161985300326)
✓ qualify-ci / tutorial-tests in 53s (ID 161985300433)
✓ qualify-ci / test (3.14) in 1h5m15s (ID 161985301325)
* qualify-ci / test (3.12) (ID 161985301402)
  * Run tests (coverage leg)
* qualify-ci / test (3.13) (ID 161985301767)
  * Run tests
- qualify-ci / test-shard (ID 161985302964)

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
build: .github#4

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0prgyawAAAADIEJXDD3jTTLV/NHtypzd/TEFYMzExMDAwMTEyMDM1AEVkZ2U=
build: .github#7

! Failed to restore: Cache service responded with 400
build: .github#24

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, sdist): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-prepare: .github#9

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (macos-latest, sdist): .github#2

- Due to capacity constraints, jobs targeting macOS arm64 runners may experience longer queue times.
exercise-legs (macos-latest, sdist): .github#1

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, wheel): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (macos-latest, wheel): .github#2

- Due to capacity constraints, jobs targeting macOS arm64 runners may experience longer queue times.
exercise-legs (macos-latest, wheel): .github#1

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / prepare: .github#10

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / build-core / build-core: .github#5

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0uroyawAAAAAeCbgti9EiSLcPsxsHnyhXU1RCRURHRTA0MTQARWRnZQ==
qualify-ci / build-core / build-core: .github#7

! Failed to restore: Cache service responded with 400
qualify-ci / build-core / build-core: .github#25

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise: .github#4

Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0-2 Release · 52368636033
Triggered via workflow_dispatch about 1 hour ago

JOBS
✓ identity in 1m3s (ID 161978774523)
✓ build in 47s (ID 161979467896)
✓ exercise-legs (ubuntu-latest, sdist) in 56s (ID 161979996237)
✓ qualify-prepare in 30s (ID 161979996267)
✓ exercise-legs (macos-latest, sdist) in 1m42s (ID 161979996313)
✓ exercise-legs (ubuntu-latest, wheel) in 1m2s (ID 161979996710)
✓ exercise-legs (macos-latest, wheel) in 2m7s (ID 161979996784)
- stash (ID 161979999383)
✓ qualify-ci / prepare in 22s (ID 161980368483)
- qualify-ci / docs-build (ID 161980372907)
- qualify-ci / release-core-floor-smoke (ID 161980373330)
✓ qualify-ci / build-core / build-core in 7m31s (ID 161980670625)
✓ exercise in 24s (ID 161981303712)
✓ qualify-ci / ace-page-group-isolation in 1m22s (ID 161985300212)
✓ qualify-ci / visual-test in 35m6s (ID 161985300242)
✓ qualify-ci / perf-floors in 10m17s (ID 161985300249)
✓ qualify-ci / lint in 6m53s (ID 161985300326)
✓ qualify-ci / tutorial-tests in 53s (ID 161985300433)
✓ qualify-ci / test (3.14) in 1h5m15s (ID 161985301325)
* qualify-ci / test (3.12) (ID 161985301402)
  * Run tests (coverage leg)
* qualify-ci / test (3.13) (ID 161985301767)
  * Run tests
- qualify-ci / test-shard (ID 161985302964)

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
build: .github#4

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0prgyawAAAADIEJXDD3jTTLV/NHtypzd/TEFYMzExMDAwMTEyMDM1AEVkZ2U=
build: .github#7

! Failed to restore: Cache service responded with 400
build: .github#24

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, sdist): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-prepare: .github#9

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (macos-latest, sdist): .github#2

- Due to capacity constraints, jobs targeting macOS arm64 runners may experience longer queue times.
exercise-legs (macos-latest, sdist): .github#1

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, wheel): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (macos-latest, wheel): .github#2

- Due to capacity constraints, jobs targeting macOS arm64 runners may experience longer queue times.
exercise-legs (macos-latest, wheel): .github#1

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / prepare: .github#10

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / build-core / build-core: .github#5

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0uroyawAAAAAeCbgti9EiSLcPsxsHnyhXU1RCRURHRTA0MTQARWRnZQ==
qualify-ci / build-core / build-core: .github#7

! Failed to restore: Cache service responded with 400
qualify-ci / build-core / build-core: .github#25

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise: .github#4

Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0-2 Release · 52368636033
Triggered via workflow_dispatch about 1 hour ago

JOBS
✓ identity in 1m3s (ID 161978774523)
✓ build in 47s (ID 161979467896)
✓ exercise-legs (ubuntu-latest, sdist) in 56s (ID 161979996237)
✓ qualify-prepare in 30s (ID 161979996267)
✓ exercise-legs (macos-latest, sdist) in 1m42s (ID 161979996313)
✓ exercise-legs (ubuntu-latest, wheel) in 1m2s (ID 161979996710)
✓ exercise-legs (macos-latest, wheel) in 2m7s (ID 161979996784)
- stash (ID 161979999383)
✓ qualify-ci / prepare in 22s (ID 161980368483)
- qualify-ci / docs-build (ID 161980372907)
- qualify-ci / release-core-floor-smoke (ID 161980373330)
✓ qualify-ci / build-core / build-core in 7m31s (ID 161980670625)
✓ exercise in 24s (ID 161981303712)
✓ qualify-ci / ace-page-group-isolation in 1m22s (ID 161985300212)
✓ qualify-ci / visual-test in 35m6s (ID 161985300242)
✓ qualify-ci / perf-floors in 10m17s (ID 161985300249)
✓ qualify-ci / lint in 6m53s (ID 161985300326)
✓ qualify-ci / tutorial-tests in 53s (ID 161985300433)
✓ qualify-ci / test (3.14) in 1h5m15s (ID 161985301325)
* qualify-ci / test (3.12) (ID 161985301402)
  * Run tests (coverage leg)
* qualify-ci / test (3.13) (ID 161985301767)
  * Run tests
- qualify-ci / test-shard (ID 161985302964)

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
build: .github#4

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0prgyawAAAADIEJXDD3jTTLV/NHtypzd/TEFYMzExMDAwMTEyMDM1AEVkZ2U=
build: .github#7

! Failed to restore: Cache service responded with 400
build: .github#24

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, sdist): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-prepare: .github#9

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (macos-latest, sdist): .github#2

- Due to capacity constraints, jobs targeting macOS arm64 runners may experience longer queue times.
exercise-legs (macos-latest, sdist): .github#1

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, wheel): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (macos-latest, wheel): .github#2

- Due to capacity constraints, jobs targeting macOS arm64 runners may experience longer queue times.
exercise-legs (macos-latest, wheel): .github#1

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / prepare: .github#10

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / build-core / build-core: .github#5

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0uroyawAAAAAeCbgti9EiSLcPsxsHnyhXU1RCRURHRTA0MTQARWRnZQ==
qualify-ci / build-core / build-core: .github#7

! Failed to restore: Cache service responded with 400
qualify-ci / build-core / build-core: .github#25

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise: .github#4

Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0-2 Release · 52368636033
Triggered via workflow_dispatch about 1 hour ago

JOBS
✓ identity in 1m3s (ID 161978774523)
✓ build in 47s (ID 161979467896)
✓ exercise-legs (ubuntu-latest, sdist) in 56s (ID 161979996237)
✓ qualify-prepare in 30s (ID 161979996267)
✓ exercise-legs (macos-latest, sdist) in 1m42s (ID 161979996313)
✓ exercise-legs (ubuntu-latest, wheel) in 1m2s (ID 161979996710)
✓ exercise-legs (macos-latest, wheel) in 2m7s (ID 161979996784)
- stash (ID 161979999383)
✓ qualify-ci / prepare in 22s (ID 161980368483)
- qualify-ci / docs-build (ID 161980372907)
- qualify-ci / release-core-floor-smoke (ID 161980373330)
✓ qualify-ci / build-core / build-core in 7m31s (ID 161980670625)
✓ exercise in 24s (ID 161981303712)
✓ qualify-ci / ace-page-group-isolation in 1m22s (ID 161985300212)
✓ qualify-ci / visual-test in 35m6s (ID 161985300242)
✓ qualify-ci / perf-floors in 10m17s (ID 161985300249)
✓ qualify-ci / lint in 6m53s (ID 161985300326)
✓ qualify-ci / tutorial-tests in 53s (ID 161985300433)
✓ qualify-ci / test (3.14) in 1h5m15s (ID 161985301325)
* qualify-ci / test (3.12) (ID 161985301402)
  * Run tests (coverage leg)
* qualify-ci / test (3.13) (ID 161985301767)
  * Run tests
- qualify-ci / test-shard (ID 161985302964)

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
build: .github#4

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0prgyawAAAADIEJXDD3jTTLV/NHtypzd/TEFYMzExMDAwMTEyMDM1AEVkZ2U=
build: .github#7

! Failed to restore: Cache service responded with 400
build: .github#24

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, sdist): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-prepare: .github#9

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (macos-latest, sdist): .github#2

- Due to capacity constraints, jobs targeting macOS arm64 runners may experience longer queue times.
exercise-legs (macos-latest, sdist): .github#1

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, wheel): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (macos-latest, wheel): .github#2

- Due to capacity constraints, jobs targeting macOS arm64 runners may experience longer queue times.
exercise-legs (macos-latest, wheel): .github#1

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / prepare: .github#10

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / build-core / build-core: .github#5

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0uroyawAAAAAeCbgti9EiSLcPsxsHnyhXU1RCRURHRTA0MTQARWRnZQ==
qualify-ci / build-core / build-core: .github#7

! Failed to restore: Cache service responded with 400
qualify-ci / build-core / build-core: .github#25

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise: .github#4

Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0-2 Release · 52368636033
Triggered via workflow_dispatch about 1 hour ago

JOBS
✓ identity in 1m3s (ID 161978774523)
✓ build in 47s (ID 161979467896)
✓ exercise-legs (ubuntu-latest, sdist) in 56s (ID 161979996237)
✓ qualify-prepare in 30s (ID 161979996267)
✓ exercise-legs (macos-latest, sdist) in 1m42s (ID 161979996313)
✓ exercise-legs (ubuntu-latest, wheel) in 1m2s (ID 161979996710)
✓ exercise-legs (macos-latest, wheel) in 2m7s (ID 161979996784)
- stash (ID 161979999383)
✓ qualify-ci / prepare in 22s (ID 161980368483)
- qualify-ci / docs-build (ID 161980372907)
- qualify-ci / release-core-floor-smoke (ID 161980373330)
✓ qualify-ci / build-core / build-core in 7m31s (ID 161980670625)
✓ exercise in 24s (ID 161981303712)
✓ qualify-ci / ace-page-group-isolation in 1m22s (ID 161985300212)
✓ qualify-ci / visual-test in 35m6s (ID 161985300242)
✓ qualify-ci / perf-floors in 10m17s (ID 161985300249)
✓ qualify-ci / lint in 6m53s (ID 161985300326)
✓ qualify-ci / tutorial-tests in 53s (ID 161985300433)
✓ qualify-ci / test (3.14) in 1h5m15s (ID 161985301325)
* qualify-ci / test (3.12) (ID 161985301402)
  * Run tests (coverage leg)
* qualify-ci / test (3.13) (ID 161985301767)
  * Run tests
- qualify-ci / test-shard (ID 161985302964)

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
build: .github#4

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0prgyawAAAADIEJXDD3jTTLV/NHtypzd/TEFYMzExMDAwMTEyMDM1AEVkZ2U=
build: .github#7

! Failed to restore: Cache service responded with 400
build: .github#24

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, sdist): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-prepare: .github#9

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (macos-latest, sdist): .github#2

- Due to capacity constraints, jobs targeting macOS arm64 runners may experience longer queue times.
exercise-legs (macos-latest, sdist): .github#1

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, wheel): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (macos-latest, wheel): .github#2

- Due to capacity constraints, jobs targeting macOS arm64 runners may experience longer queue times.
exercise-legs (macos-latest, wheel): .github#1

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / prepare: .github#10

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / build-core / build-core: .github#5

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0uroyawAAAAAeCbgti9EiSLcPsxsHnyhXU1RCRURHRTA0MTQARWRnZQ==
qualify-ci / build-core / build-core: .github#7

! Failed to restore: Cache service responded with 400
qualify-ci / build-core / build-core: .github#25

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise: .github#4

Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0-2 Release · 52368636033
Triggered via workflow_dispatch about 1 hour ago

JOBS
✓ identity in 1m3s (ID 161978774523)
✓ build in 47s (ID 161979467896)
✓ exercise-legs (ubuntu-latest, sdist) in 56s (ID 161979996237)
✓ qualify-prepare in 30s (ID 161979996267)
✓ exercise-legs (macos-latest, sdist) in 1m42s (ID 161979996313)
✓ exercise-legs (ubuntu-latest, wheel) in 1m2s (ID 161979996710)
✓ exercise-legs (macos-latest, wheel) in 2m7s (ID 161979996784)
- stash (ID 161979999383)
✓ qualify-ci / prepare in 22s (ID 161980368483)
- qualify-ci / docs-build (ID 161980372907)
- qualify-ci / release-core-floor-smoke (ID 161980373330)
✓ qualify-ci / build-core / build-core in 7m31s (ID 161980670625)
✓ exercise in 24s (ID 161981303712)
✓ qualify-ci / ace-page-group-isolation in 1m22s (ID 161985300212)
✓ qualify-ci / visual-test in 35m6s (ID 161985300242)
✓ qualify-ci / perf-floors in 10m17s (ID 161985300249)
✓ qualify-ci / lint in 6m53s (ID 161985300326)
✓ qualify-ci / tutorial-tests in 53s (ID 161985300433)
✓ qualify-ci / test (3.14) in 1h5m15s (ID 161985301325)
* qualify-ci / test (3.12) (ID 161985301402)
  * Run tests (coverage leg)
* qualify-ci / test (3.13) (ID 161985301767)
  * Run tests
- qualify-ci / test-shard (ID 161985302964)

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
build: .github#4

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0prgyawAAAADIEJXDD3jTTLV/NHtypzd/TEFYMzExMDAwMTEyMDM1AEVkZ2U=
build: .github#7

! Failed to restore: Cache service responded with 400
build: .github#24

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, sdist): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-prepare: .github#9

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (macos-latest, sdist): .github#2

- Due to capacity constraints, jobs targeting macOS arm64 runners may experience longer queue times.
exercise-legs (macos-latest, sdist): .github#1

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, wheel): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (macos-latest, wheel): .github#2

- Due to capacity constraints, jobs targeting macOS arm64 runners may experience longer queue times.
exercise-legs (macos-latest, wheel): .github#1

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / prepare: .github#10

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / build-core / build-core: .github#5

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0uroyawAAAAAeCbgti9EiSLcPsxsHnyhXU1RCRURHRTA0MTQARWRnZQ==
qualify-ci / build-core / build-core: .github#7

! Failed to restore: Cache service responded with 400
qualify-ci / build-core / build-core: .github#25

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise: .github#4

Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0-2 Release · 52368636033
Triggered via workflow_dispatch about 1 hour ago

JOBS
✓ identity in 1m3s (ID 161978774523)
✓ build in 47s (ID 161979467896)
✓ exercise-legs (ubuntu-latest, sdist) in 56s (ID 161979996237)
✓ qualify-prepare in 30s (ID 161979996267)
✓ exercise-legs (macos-latest, sdist) in 1m42s (ID 161979996313)
✓ exercise-legs (ubuntu-latest, wheel) in 1m2s (ID 161979996710)
✓ exercise-legs (macos-latest, wheel) in 2m7s (ID 161979996784)
- stash (ID 161979999383)
✓ qualify-ci / prepare in 22s (ID 161980368483)
- qualify-ci / docs-build (ID 161980372907)
- qualify-ci / release-core-floor-smoke (ID 161980373330)
✓ qualify-ci / build-core / build-core in 7m31s (ID 161980670625)
✓ exercise in 24s (ID 161981303712)
✓ qualify-ci / ace-page-group-isolation in 1m22s (ID 161985300212)
✓ qualify-ci / visual-test in 35m6s (ID 161985300242)
✓ qualify-ci / perf-floors in 10m17s (ID 161985300249)
✓ qualify-ci / lint in 6m53s (ID 161985300326)
✓ qualify-ci / tutorial-tests in 53s (ID 161985300433)
✓ qualify-ci / test (3.14) in 1h5m15s (ID 161985301325)
* qualify-ci / test (3.12) (ID 161985301402)
  * Run tests (coverage leg)
* qualify-ci / test (3.13) (ID 161985301767)
  * Run tests
- qualify-ci / test-shard (ID 161985302964)

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
build: .github#4

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0prgyawAAAADIEJXDD3jTTLV/NHtypzd/TEFYMzExMDAwMTEyMDM1AEVkZ2U=
build: .github#7

! Failed to restore: Cache service responded with 400
build: .github#24

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, sdist): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-prepare: .github#9

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (macos-latest, sdist): .github#2

- Due to capacity constraints, jobs targeting macOS arm64 runners may experience longer queue times.
exercise-legs (macos-latest, sdist): .github#1

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, wheel): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (macos-latest, wheel): .github#2

- Due to capacity constraints, jobs targeting macOS arm64 runners may experience longer queue times.
exercise-legs (macos-latest, wheel): .github#1

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / prepare: .github#10

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / build-core / build-core: .github#5

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0uroyawAAAAAeCbgti9EiSLcPsxsHnyhXU1RCRURHRTA0MTQARWRnZQ==
qualify-ci / build-core / build-core: .github#7

! Failed to restore: Cache service responded with 400
qualify-ci / build-core / build-core: .github#25

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise: .github#4

Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0-2 Release · 52368636033
Triggered via workflow_dispatch about 1 hour ago

JOBS
✓ identity in 1m3s (ID 161978774523)
✓ build in 47s (ID 161979467896)
✓ exercise-legs (ubuntu-latest, sdist) in 56s (ID 161979996237)
✓ qualify-prepare in 30s (ID 161979996267)
✓ exercise-legs (macos-latest, sdist) in 1m42s (ID 161979996313)
✓ exercise-legs (ubuntu-latest, wheel) in 1m2s (ID 161979996710)
✓ exercise-legs (macos-latest, wheel) in 2m7s (ID 161979996784)
- stash (ID 161979999383)
✓ qualify-ci / prepare in 22s (ID 161980368483)
- qualify-ci / docs-build (ID 161980372907)
- qualify-ci / release-core-floor-smoke (ID 161980373330)
✓ qualify-ci / build-core / build-core in 7m31s (ID 161980670625)
✓ exercise in 24s (ID 161981303712)
✓ qualify-ci / ace-page-group-isolation in 1m22s (ID 161985300212)
✓ qualify-ci / visual-test in 35m6s (ID 161985300242)
✓ qualify-ci / perf-floors in 10m17s (ID 161985300249)
✓ qualify-ci / lint in 6m53s (ID 161985300326)
✓ qualify-ci / tutorial-tests in 53s (ID 161985300433)
✓ qualify-ci / test (3.14) in 1h5m15s (ID 161985301325)
* qualify-ci / test (3.12) (ID 161985301402)
  * Run tests (coverage leg)
* qualify-ci / test (3.13) (ID 161985301767)
  * Run tests
- qualify-ci / test-shard (ID 161985302964)

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
build: .github#4

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0prgyawAAAADIEJXDD3jTTLV/NHtypzd/TEFYMzExMDAwMTEyMDM1AEVkZ2U=
build: .github#7

! Failed to restore: Cache service responded with 400
build: .github#24

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, sdist): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-prepare: .github#9

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (macos-latest, sdist): .github#2

- Due to capacity constraints, jobs targeting macOS arm64 runners may experience longer queue times.
exercise-legs (macos-latest, sdist): .github#1

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, wheel): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (macos-latest, wheel): .github#2

- Due to capacity constraints, jobs targeting macOS arm64 runners may experience longer queue times.
exercise-legs (macos-latest, wheel): .github#1

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / prepare: .github#10

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / build-core / build-core: .github#5

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0uroyawAAAAAeCbgti9EiSLcPsxsHnyhXU1RCRURHRTA0MTQARWRnZQ==
qualify-ci / build-core / build-core: .github#7

! Failed to restore: Cache service responded with 400
qualify-ci / build-core / build-core: .github#25

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise: .github#4

Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0-2 Release · 52368636033
Triggered via workflow_dispatch about 1 hour ago

JOBS
✓ identity in 1m3s (ID 161978774523)
✓ build in 47s (ID 161979467896)
✓ exercise-legs (ubuntu-latest, sdist) in 56s (ID 161979996237)
✓ qualify-prepare in 30s (ID 161979996267)
✓ exercise-legs (macos-latest, sdist) in 1m42s (ID 161979996313)
✓ exercise-legs (ubuntu-latest, wheel) in 1m2s (ID 161979996710)
✓ exercise-legs (macos-latest, wheel) in 2m7s (ID 161979996784)
- stash (ID 161979999383)
✓ qualify-ci / prepare in 22s (ID 161980368483)
- qualify-ci / docs-build (ID 161980372907)
- qualify-ci / release-core-floor-smoke (ID 161980373330)
✓ qualify-ci / build-core / build-core in 7m31s (ID 161980670625)
✓ exercise in 24s (ID 161981303712)
✓ qualify-ci / ace-page-group-isolation in 1m22s (ID 161985300212)
✓ qualify-ci / visual-test in 35m6s (ID 161985300242)
✓ qualify-ci / perf-floors in 10m17s (ID 161985300249)
✓ qualify-ci / lint in 6m53s (ID 161985300326)
✓ qualify-ci / tutorial-tests in 53s (ID 161985300433)
✓ qualify-ci / test (3.14) in 1h5m15s (ID 161985301325)
* qualify-ci / test (3.12) (ID 161985301402)
  * Run tests (coverage leg)
* qualify-ci / test (3.13) (ID 161985301767)
  * Run tests
- qualify-ci / test-shard (ID 161985302964)

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
build: .github#4

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0prgyawAAAADIEJXDD3jTTLV/NHtypzd/TEFYMzExMDAwMTEyMDM1AEVkZ2U=
build: .github#7

! Failed to restore: Cache service responded with 400
build: .github#24

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, sdist): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-prepare: .github#9

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (macos-latest, sdist): .github#2

- Due to capacity constraints, jobs targeting macOS arm64 runners may experience longer queue times.
exercise-legs (macos-latest, sdist): .github#1

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, wheel): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (macos-latest, wheel): .github#2

- Due to capacity constraints, jobs targeting macOS arm64 runners may experience longer queue times.
exercise-legs (macos-latest, wheel): .github#1

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / prepare: .github#10

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / build-core / build-core: .github#5

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0uroyawAAAAAeCbgti9EiSLcPsxsHnyhXU1RCRURHRTA0MTQARWRnZQ==
qualify-ci / build-core / build-core: .github#7

! Failed to restore: Cache service responded with 400
qualify-ci / build-core / build-core: .github#25

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise: .github#4

Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0-2 Release · 52368636033
Triggered via workflow_dispatch about 1 hour ago

JOBS
✓ identity in 1m3s (ID 161978774523)
✓ build in 47s (ID 161979467896)
✓ exercise-legs (ubuntu-latest, sdist) in 56s (ID 161979996237)
✓ qualify-prepare in 30s (ID 161979996267)
✓ exercise-legs (macos-latest, sdist) in 1m42s (ID 161979996313)
✓ exercise-legs (ubuntu-latest, wheel) in 1m2s (ID 161979996710)
✓ exercise-legs (macos-latest, wheel) in 2m7s (ID 161979996784)
- stash (ID 161979999383)
✓ qualify-ci / prepare in 22s (ID 161980368483)
- qualify-ci / docs-build (ID 161980372907)
- qualify-ci / release-core-floor-smoke (ID 161980373330)
✓ qualify-ci / build-core / build-core in 7m31s (ID 161980670625)
✓ exercise in 24s (ID 161981303712)
✓ qualify-ci / ace-page-group-isolation in 1m22s (ID 161985300212)
✓ qualify-ci / visual-test in 35m6s (ID 161985300242)
✓ qualify-ci / perf-floors in 10m17s (ID 161985300249)
✓ qualify-ci / lint in 6m53s (ID 161985300326)
✓ qualify-ci / tutorial-tests in 53s (ID 161985300433)
✓ qualify-ci / test (3.14) in 1h5m15s (ID 161985301325)
* qualify-ci / test (3.12) (ID 161985301402)
  * Run tests (coverage leg)
* qualify-ci / test (3.13) (ID 161985301767)
  * Run tests
- qualify-ci / test-shard (ID 161985302964)

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
build: .github#4

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0prgyawAAAADIEJXDD3jTTLV/NHtypzd/TEFYMzExMDAwMTEyMDM1AEVkZ2U=
build: .github#7

! Failed to restore: Cache service responded with 400
build: .github#24

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, sdist): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-prepare: .github#9

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (macos-latest, sdist): .github#2

- Due to capacity constraints, jobs targeting macOS arm64 runners may experience longer queue times.
exercise-legs (macos-latest, sdist): .github#1

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, wheel): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (macos-latest, wheel): .github#2

- Due to capacity constraints, jobs targeting macOS arm64 runners may experience longer queue times.
exercise-legs (macos-latest, wheel): .github#1

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / prepare: .github#10

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / build-core / build-core: .github#5

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0uroyawAAAAAeCbgti9EiSLcPsxsHnyhXU1RCRURHRTA0MTQARWRnZQ==
qualify-ci / build-core / build-core: .github#7

! Failed to restore: Cache service responded with 400
qualify-ci / build-core / build-core: .github#25

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise: .github#4

Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0-2 Release · 52368636033
Triggered via workflow_dispatch about 1 hour ago

JOBS
✓ identity in 1m3s (ID 161978774523)
✓ build in 47s (ID 161979467896)
✓ exercise-legs (ubuntu-latest, sdist) in 56s (ID 161979996237)
✓ qualify-prepare in 30s (ID 161979996267)
✓ exercise-legs (macos-latest, sdist) in 1m42s (ID 161979996313)
✓ exercise-legs (ubuntu-latest, wheel) in 1m2s (ID 161979996710)
✓ exercise-legs (macos-latest, wheel) in 2m7s (ID 161979996784)
- stash (ID 161979999383)
✓ qualify-ci / prepare in 22s (ID 161980368483)
- qualify-ci / docs-build (ID 161980372907)
- qualify-ci / release-core-floor-smoke (ID 161980373330)
✓ qualify-ci / build-core / build-core in 7m31s (ID 161980670625)
✓ exercise in 24s (ID 161981303712)
✓ qualify-ci / ace-page-group-isolation in 1m22s (ID 161985300212)
✓ qualify-ci / visual-test in 35m6s (ID 161985300242)
✓ qualify-ci / perf-floors in 10m17s (ID 161985300249)
✓ qualify-ci / lint in 6m53s (ID 161985300326)
✓ qualify-ci / tutorial-tests in 53s (ID 161985300433)
✓ qualify-ci / test (3.14) in 1h5m15s (ID 161985301325)
* qualify-ci / test (3.12) (ID 161985301402)
  * Run tests (coverage leg)
* qualify-ci / test (3.13) (ID 161985301767)
  * Run tests
- qualify-ci / test-shard (ID 161985302964)

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
build: .github#4

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0prgyawAAAADIEJXDD3jTTLV/NHtypzd/TEFYMzExMDAwMTEyMDM1AEVkZ2U=
build: .github#7

! Failed to restore: Cache service responded with 400
build: .github#24

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, sdist): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-prepare: .github#9

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (macos-latest, sdist): .github#2

- Due to capacity constraints, jobs targeting macOS arm64 runners may experience longer queue times.
exercise-legs (macos-latest, sdist): .github#1

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, wheel): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (macos-latest, wheel): .github#2

- Due to capacity constraints, jobs targeting macOS arm64 runners may experience longer queue times.
exercise-legs (macos-latest, wheel): .github#1

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / prepare: .github#10

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / build-core / build-core: .github#5

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0uroyawAAAAAeCbgti9EiSLcPsxsHnyhXU1RCRURHRTA0MTQARWRnZQ==
qualify-ci / build-core / build-core: .github#7

! Failed to restore: Cache service responded with 400
qualify-ci / build-core / build-core: .github#25

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise: .github#4

Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0-2 Release · 52368636033
Triggered via workflow_dispatch about 1 hour ago

JOBS
✓ identity in 1m3s (ID 161978774523)
✓ build in 47s (ID 161979467896)
✓ exercise-legs (ubuntu-latest, sdist) in 56s (ID 161979996237)
✓ qualify-prepare in 30s (ID 161979996267)
✓ exercise-legs (macos-latest, sdist) in 1m42s (ID 161979996313)
✓ exercise-legs (ubuntu-latest, wheel) in 1m2s (ID 161979996710)
✓ exercise-legs (macos-latest, wheel) in 2m7s (ID 161979996784)
- stash (ID 161979999383)
✓ qualify-ci / prepare in 22s (ID 161980368483)
- qualify-ci / docs-build (ID 161980372907)
- qualify-ci / release-core-floor-smoke (ID 161980373330)
✓ qualify-ci / build-core / build-core in 7m31s (ID 161980670625)
✓ exercise in 24s (ID 161981303712)
✓ qualify-ci / ace-page-group-isolation in 1m22s (ID 161985300212)
✓ qualify-ci / visual-test in 35m6s (ID 161985300242)
✓ qualify-ci / perf-floors in 10m17s (ID 161985300249)
✓ qualify-ci / lint in 6m53s (ID 161985300326)
✓ qualify-ci / tutorial-tests in 53s (ID 161985300433)
✓ qualify-ci / test (3.14) in 1h5m15s (ID 161985301325)
* qualify-ci / test (3.12) (ID 161985301402)
  * Run tests (coverage leg)
* qualify-ci / test (3.13) (ID 161985301767)
  * Run tests
- qualify-ci / test-shard (ID 161985302964)

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
build: .github#4

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0prgyawAAAADIEJXDD3jTTLV/NHtypzd/TEFYMzExMDAwMTEyMDM1AEVkZ2U=
build: .github#7

! Failed to restore: Cache service responded with 400
build: .github#24

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, sdist): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-prepare: .github#9

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (macos-latest, sdist): .github#2

- Due to capacity constraints, jobs targeting macOS arm64 runners may experience longer queue times.
exercise-legs (macos-latest, sdist): .github#1

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, wheel): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (macos-latest, wheel): .github#2

- Due to capacity constraints, jobs targeting macOS arm64 runners may experience longer queue times.
exercise-legs (macos-latest, wheel): .github#1

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / prepare: .github#10

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / build-core / build-core: .github#5

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0uroyawAAAAAeCbgti9EiSLcPsxsHnyhXU1RCRURHRTA0MTQARWRnZQ==
qualify-ci / build-core / build-core: .github#7

! Failed to restore: Cache service responded with 400
qualify-ci / build-core / build-core: .github#25

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise: .github#4

Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0-2 Release · 52368636033
Triggered via workflow_dispatch about 1 hour ago

JOBS
✓ identity in 1m3s (ID 161978774523)
✓ build in 47s (ID 161979467896)
✓ exercise-legs (ubuntu-latest, sdist) in 56s (ID 161979996237)
✓ qualify-prepare in 30s (ID 161979996267)
✓ exercise-legs (macos-latest, sdist) in 1m42s (ID 161979996313)
✓ exercise-legs (ubuntu-latest, wheel) in 1m2s (ID 161979996710)
✓ exercise-legs (macos-latest, wheel) in 2m7s (ID 161979996784)
- stash (ID 161979999383)
✓ qualify-ci / prepare in 22s (ID 161980368483)
- qualify-ci / docs-build (ID 161980372907)
- qualify-ci / release-core-floor-smoke (ID 161980373330)
✓ qualify-ci / build-core / build-core in 7m31s (ID 161980670625)
✓ exercise in 24s (ID 161981303712)
✓ qualify-ci / ace-page-group-isolation in 1m22s (ID 161985300212)
✓ qualify-ci / visual-test in 35m6s (ID 161985300242)
✓ qualify-ci / perf-floors in 10m17s (ID 161985300249)
✓ qualify-ci / lint in 6m53s (ID 161985300326)
✓ qualify-ci / tutorial-tests in 53s (ID 161985300433)
✓ qualify-ci / test (3.14) in 1h5m15s (ID 161985301325)
* qualify-ci / test (3.12) (ID 161985301402)
  * Run tests (coverage leg)
* qualify-ci / test (3.13) (ID 161985301767)
  * Run tests
- qualify-ci / test-shard (ID 161985302964)

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
build: .github#4

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0prgyawAAAADIEJXDD3jTTLV/NHtypzd/TEFYMzExMDAwMTEyMDM1AEVkZ2U=
build: .github#7

! Failed to restore: Cache service responded with 400
build: .github#24

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, sdist): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-prepare: .github#9

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (macos-latest, sdist): .github#2

- Due to capacity constraints, jobs targeting macOS arm64 runners may experience longer queue times.
exercise-legs (macos-latest, sdist): .github#1

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, wheel): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (macos-latest, wheel): .github#2

- Due to capacity constraints, jobs targeting macOS arm64 runners may experience longer queue times.
exercise-legs (macos-latest, wheel): .github#1

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / prepare: .github#10

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / build-core / build-core: .github#5

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0uroyawAAAAAeCbgti9EiSLcPsxsHnyhXU1RCRURHRTA0MTQARWRnZQ==
qualify-ci / build-core / build-core: .github#7

! Failed to restore: Cache service responded with 400
qualify-ci / build-core / build-core: .github#25

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise: .github#4

Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0-2 Release · 52368636033
Triggered via workflow_dispatch about 1 hour ago

JOBS
✓ identity in 1m3s (ID 161978774523)
✓ build in 47s (ID 161979467896)
✓ exercise-legs (ubuntu-latest, sdist) in 56s (ID 161979996237)
✓ qualify-prepare in 30s (ID 161979996267)
✓ exercise-legs (macos-latest, sdist) in 1m42s (ID 161979996313)
✓ exercise-legs (ubuntu-latest, wheel) in 1m2s (ID 161979996710)
✓ exercise-legs (macos-latest, wheel) in 2m7s (ID 161979996784)
- stash (ID 161979999383)
✓ qualify-ci / prepare in 22s (ID 161980368483)
- qualify-ci / docs-build (ID 161980372907)
- qualify-ci / release-core-floor-smoke (ID 161980373330)
✓ qualify-ci / build-core / build-core in 7m31s (ID 161980670625)
✓ exercise in 24s (ID 161981303712)
✓ qualify-ci / ace-page-group-isolation in 1m22s (ID 161985300212)
✓ qualify-ci / visual-test in 35m6s (ID 161985300242)
✓ qualify-ci / perf-floors in 10m17s (ID 161985300249)
✓ qualify-ci / lint in 6m53s (ID 161985300326)
✓ qualify-ci / tutorial-tests in 53s (ID 161985300433)
✓ qualify-ci / test (3.14) in 1h5m15s (ID 161985301325)
* qualify-ci / test (3.12) (ID 161985301402)
  * Run tests (coverage leg)
* qualify-ci / test (3.13) (ID 161985301767)
  * Run tests
- qualify-ci / test-shard (ID 161985302964)

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
build: .github#4

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0prgyawAAAADIEJXDD3jTTLV/NHtypzd/TEFYMzExMDAwMTEyMDM1AEVkZ2U=
build: .github#7

! Failed to restore: Cache service responded with 400
build: .github#24

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, sdist): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-prepare: .github#9

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (macos-latest, sdist): .github#2

- Due to capacity constraints, jobs targeting macOS arm64 runners may experience longer queue times.
exercise-legs (macos-latest, sdist): .github#1

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, wheel): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (macos-latest, wheel): .github#2

- Due to capacity constraints, jobs targeting macOS arm64 runners may experience longer queue times.
exercise-legs (macos-latest, wheel): .github#1

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / prepare: .github#10

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / build-core / build-core: .github#5

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0uroyawAAAAAeCbgti9EiSLcPsxsHnyhXU1RCRURHRTA0MTQARWRnZQ==
qualify-ci / build-core / build-core: .github#7

! Failed to restore: Cache service responded with 400
qualify-ci / build-core / build-core: .github#25

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise: .github#4

Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0-2 Release · 52368636033
Triggered via workflow_dispatch about 1 hour ago

JOBS
✓ identity in 1m3s (ID 161978774523)
✓ build in 47s (ID 161979467896)
✓ exercise-legs (ubuntu-latest, sdist) in 56s (ID 161979996237)
✓ qualify-prepare in 30s (ID 161979996267)
✓ exercise-legs (macos-latest, sdist) in 1m42s (ID 161979996313)
✓ exercise-legs (ubuntu-latest, wheel) in 1m2s (ID 161979996710)
✓ exercise-legs (macos-latest, wheel) in 2m7s (ID 161979996784)
- stash (ID 161979999383)
✓ qualify-ci / prepare in 22s (ID 161980368483)
- qualify-ci / docs-build (ID 161980372907)
- qualify-ci / release-core-floor-smoke (ID 161980373330)
✓ qualify-ci / build-core / build-core in 7m31s (ID 161980670625)
✓ exercise in 24s (ID 161981303712)
✓ qualify-ci / ace-page-group-isolation in 1m22s (ID 161985300212)
✓ qualify-ci / visual-test in 35m6s (ID 161985300242)
✓ qualify-ci / perf-floors in 10m17s (ID 161985300249)
✓ qualify-ci / lint in 6m53s (ID 161985300326)
✓ qualify-ci / tutorial-tests in 53s (ID 161985300433)
✓ qualify-ci / test (3.14) in 1h5m15s (ID 161985301325)
* qualify-ci / test (3.12) (ID 161985301402)
  * Run tests (coverage leg)
* qualify-ci / test (3.13) (ID 161985301767)
  * Run tests
- qualify-ci / test-shard (ID 161985302964)

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
build: .github#4

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0prgyawAAAADIEJXDD3jTTLV/NHtypzd/TEFYMzExMDAwMTEyMDM1AEVkZ2U=
build: .github#7

! Failed to restore: Cache service responded with 400
build: .github#24

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, sdist): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-prepare: .github#9

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (macos-latest, sdist): .github#2

- Due to capacity constraints, jobs targeting macOS arm64 runners may experience longer queue times.
exercise-legs (macos-latest, sdist): .github#1

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, wheel): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (macos-latest, wheel): .github#2

- Due to capacity constraints, jobs targeting macOS arm64 runners may experience longer queue times.
exercise-legs (macos-latest, wheel): .github#1

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / prepare: .github#10

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / build-core / build-core: .github#5

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0uroyawAAAAAeCbgti9EiSLcPsxsHnyhXU1RCRURHRTA0MTQARWRnZQ==
qualify-ci / build-core / build-core: .github#7

! Failed to restore: Cache service responded with 400
qualify-ci / build-core / build-core: .github#25

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise: .github#4

Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0-2 Release · 52368636033
Triggered via workflow_dispatch about 1 hour ago

JOBS
✓ identity in 1m3s (ID 161978774523)
✓ build in 47s (ID 161979467896)
✓ exercise-legs (ubuntu-latest, sdist) in 56s (ID 161979996237)
✓ qualify-prepare in 30s (ID 161979996267)
✓ exercise-legs (macos-latest, sdist) in 1m42s (ID 161979996313)
✓ exercise-legs (ubuntu-latest, wheel) in 1m2s (ID 161979996710)
✓ exercise-legs (macos-latest, wheel) in 2m7s (ID 161979996784)
- stash (ID 161979999383)
✓ qualify-ci / prepare in 22s (ID 161980368483)
- qualify-ci / docs-build (ID 161980372907)
- qualify-ci / release-core-floor-smoke (ID 161980373330)
✓ qualify-ci / build-core / build-core in 7m31s (ID 161980670625)
✓ exercise in 24s (ID 161981303712)
✓ qualify-ci / ace-page-group-isolation in 1m22s (ID 161985300212)
✓ qualify-ci / visual-test in 35m6s (ID 161985300242)
✓ qualify-ci / perf-floors in 10m17s (ID 161985300249)
✓ qualify-ci / lint in 6m53s (ID 161985300326)
✓ qualify-ci / tutorial-tests in 53s (ID 161985300433)
✓ qualify-ci / test (3.14) in 1h5m15s (ID 161985301325)
* qualify-ci / test (3.12) (ID 161985301402)
  * Run tests (coverage leg)
* qualify-ci / test (3.13) (ID 161985301767)
  * Run tests
- qualify-ci / test-shard (ID 161985302964)

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
build: .github#4

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0prgyawAAAADIEJXDD3jTTLV/NHtypzd/TEFYMzExMDAwMTEyMDM1AEVkZ2U=
build: .github#7

! Failed to restore: Cache service responded with 400
build: .github#24

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, sdist): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-prepare: .github#9

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (macos-latest, sdist): .github#2

- Due to capacity constraints, jobs targeting macOS arm64 runners may experience longer queue times.
exercise-legs (macos-latest, sdist): .github#1

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, wheel): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (macos-latest, wheel): .github#2

- Due to capacity constraints, jobs targeting macOS arm64 runners may experience longer queue times.
exercise-legs (macos-latest, wheel): .github#1

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / prepare: .github#10

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / build-core / build-core: .github#5

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0uroyawAAAAAeCbgti9EiSLcPsxsHnyhXU1RCRURHRTA0MTQARWRnZQ==
qualify-ci / build-core / build-core: .github#7

! Failed to restore: Cache service responded with 400
qualify-ci / build-core / build-core: .github#25

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise: .github#4

Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0-2 Release · 52368636033
Triggered via workflow_dispatch about 1 hour ago

JOBS
✓ identity in 1m3s (ID 161978774523)
✓ build in 47s (ID 161979467896)
✓ exercise-legs (ubuntu-latest, sdist) in 56s (ID 161979996237)
✓ qualify-prepare in 30s (ID 161979996267)
✓ exercise-legs (macos-latest, sdist) in 1m42s (ID 161979996313)
✓ exercise-legs (ubuntu-latest, wheel) in 1m2s (ID 161979996710)
✓ exercise-legs (macos-latest, wheel) in 2m7s (ID 161979996784)
- stash (ID 161979999383)
✓ qualify-ci / prepare in 22s (ID 161980368483)
- qualify-ci / docs-build (ID 161980372907)
- qualify-ci / release-core-floor-smoke (ID 161980373330)
✓ qualify-ci / build-core / build-core in 7m31s (ID 161980670625)
✓ exercise in 24s (ID 161981303712)
✓ qualify-ci / ace-page-group-isolation in 1m22s (ID 161985300212)
✓ qualify-ci / visual-test in 35m6s (ID 161985300242)
✓ qualify-ci / perf-floors in 10m17s (ID 161985300249)
✓ qualify-ci / lint in 6m53s (ID 161985300326)
✓ qualify-ci / tutorial-tests in 53s (ID 161985300433)
✓ qualify-ci / test (3.14) in 1h5m15s (ID 161985301325)
* qualify-ci / test (3.12) (ID 161985301402)
  * Run tests (coverage leg)
* qualify-ci / test (3.13) (ID 161985301767)
  * Run tests
- qualify-ci / test-shard (ID 161985302964)

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
build: .github#4

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0prgyawAAAADIEJXDD3jTTLV/NHtypzd/TEFYMzExMDAwMTEyMDM1AEVkZ2U=
build: .github#7

! Failed to restore: Cache service responded with 400
build: .github#24

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, sdist): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-prepare: .github#9

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (macos-latest, sdist): .github#2

- Due to capacity constraints, jobs targeting macOS arm64 runners may experience longer queue times.
exercise-legs (macos-latest, sdist): .github#1

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, wheel): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (macos-latest, wheel): .github#2

- Due to capacity constraints, jobs targeting macOS arm64 runners may experience longer queue times.
exercise-legs (macos-latest, wheel): .github#1

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / prepare: .github#10

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / build-core / build-core: .github#5

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0uroyawAAAAAeCbgti9EiSLcPsxsHnyhXU1RCRURHRTA0MTQARWRnZQ==
qualify-ci / build-core / build-core: .github#7

! Failed to restore: Cache service responded with 400
qualify-ci / build-core / build-core: .github#25

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise: .github#4

Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0-2 Release · 52368636033
Triggered via workflow_dispatch about 1 hour ago

JOBS
✓ identity in 1m3s (ID 161978774523)
✓ build in 47s (ID 161979467896)
✓ exercise-legs (ubuntu-latest, sdist) in 56s (ID 161979996237)
✓ qualify-prepare in 30s (ID 161979996267)
✓ exercise-legs (macos-latest, sdist) in 1m42s (ID 161979996313)
✓ exercise-legs (ubuntu-latest, wheel) in 1m2s (ID 161979996710)
✓ exercise-legs (macos-latest, wheel) in 2m7s (ID 161979996784)
- stash (ID 161979999383)
✓ qualify-ci / prepare in 22s (ID 161980368483)
- qualify-ci / docs-build (ID 161980372907)
- qualify-ci / release-core-floor-smoke (ID 161980373330)
✓ qualify-ci / build-core / build-core in 7m31s (ID 161980670625)
✓ exercise in 24s (ID 161981303712)
✓ qualify-ci / ace-page-group-isolation in 1m22s (ID 161985300212)
✓ qualify-ci / visual-test in 35m6s (ID 161985300242)
✓ qualify-ci / perf-floors in 10m17s (ID 161985300249)
✓ qualify-ci / lint in 6m53s (ID 161985300326)
✓ qualify-ci / tutorial-tests in 53s (ID 161985300433)
✓ qualify-ci / test (3.14) in 1h5m15s (ID 161985301325)
* qualify-ci / test (3.12) (ID 161985301402)
  * Run tests (coverage leg)
* qualify-ci / test (3.13) (ID 161985301767)
  * Run tests
- qualify-ci / test-shard (ID 161985302964)

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
build: .github#4

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0prgyawAAAADIEJXDD3jTTLV/NHtypzd/TEFYMzExMDAwMTEyMDM1AEVkZ2U=
build: .github#7

! Failed to restore: Cache service responded with 400
build: .github#24

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, sdist): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-prepare: .github#9

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (macos-latest, sdist): .github#2

- Due to capacity constraints, jobs targeting macOS arm64 runners may experience longer queue times.
exercise-legs (macos-latest, sdist): .github#1

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, wheel): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (macos-latest, wheel): .github#2

- Due to capacity constraints, jobs targeting macOS arm64 runners may experience longer queue times.
exercise-legs (macos-latest, wheel): .github#1

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / prepare: .github#10

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / build-core / build-core: .github#5

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0uroyawAAAAAeCbgti9EiSLcPsxsHnyhXU1RCRURHRTA0MTQARWRnZQ==
qualify-ci / build-core / build-core: .github#7

! Failed to restore: Cache service responded with 400
qualify-ci / build-core / build-core: .github#25

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise: .github#4

Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0-2 Release · 52368636033
Triggered via workflow_dispatch about 1 hour ago

JOBS
✓ identity in 1m3s (ID 161978774523)
✓ build in 47s (ID 161979467896)
✓ exercise-legs (ubuntu-latest, sdist) in 56s (ID 161979996237)
✓ qualify-prepare in 30s (ID 161979996267)
✓ exercise-legs (macos-latest, sdist) in 1m42s (ID 161979996313)
✓ exercise-legs (ubuntu-latest, wheel) in 1m2s (ID 161979996710)
✓ exercise-legs (macos-latest, wheel) in 2m7s (ID 161979996784)
- stash (ID 161979999383)
✓ qualify-ci / prepare in 22s (ID 161980368483)
- qualify-ci / docs-build (ID 161980372907)
- qualify-ci / release-core-floor-smoke (ID 161980373330)
✓ qualify-ci / build-core / build-core in 7m31s (ID 161980670625)
✓ exercise in 24s (ID 161981303712)
✓ qualify-ci / ace-page-group-isolation in 1m22s (ID 161985300212)
✓ qualify-ci / visual-test in 35m6s (ID 161985300242)
✓ qualify-ci / perf-floors in 10m17s (ID 161985300249)
✓ qualify-ci / lint in 6m53s (ID 161985300326)
✓ qualify-ci / tutorial-tests in 53s (ID 161985300433)
✓ qualify-ci / test (3.14) in 1h5m15s (ID 161985301325)
* qualify-ci / test (3.12) (ID 161985301402)
  * Run tests (coverage leg)
* qualify-ci / test (3.13) (ID 161985301767)
  * Run tests
- qualify-ci / test-shard (ID 161985302964)

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
build: .github#4

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0prgyawAAAADIEJXDD3jTTLV/NHtypzd/TEFYMzExMDAwMTEyMDM1AEVkZ2U=
build: .github#7

! Failed to restore: Cache service responded with 400
build: .github#24

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, sdist): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-prepare: .github#9

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (macos-latest, sdist): .github#2

- Due to capacity constraints, jobs targeting macOS arm64 runners may experience longer queue times.
exercise-legs (macos-latest, sdist): .github#1

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, wheel): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (macos-latest, wheel): .github#2

- Due to capacity constraints, jobs targeting macOS arm64 runners may experience longer queue times.
exercise-legs (macos-latest, wheel): .github#1

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / prepare: .github#10

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / build-core / build-core: .github#5

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0uroyawAAAAAeCbgti9EiSLcPsxsHnyhXU1RCRURHRTA0MTQARWRnZQ==
qualify-ci / build-core / build-core: .github#7

! Failed to restore: Cache service responded with 400
qualify-ci / build-core / build-core: .github#25

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise: .github#4

Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0-2 Release · 52368636033
Triggered via workflow_dispatch about 1 hour ago

JOBS
✓ identity in 1m3s (ID 161978774523)
✓ build in 47s (ID 161979467896)
✓ exercise-legs (ubuntu-latest, sdist) in 56s (ID 161979996237)
✓ qualify-prepare in 30s (ID 161979996267)
✓ exercise-legs (macos-latest, sdist) in 1m42s (ID 161979996313)
✓ exercise-legs (ubuntu-latest, wheel) in 1m2s (ID 161979996710)
✓ exercise-legs (macos-latest, wheel) in 2m7s (ID 161979996784)
- stash (ID 161979999383)
✓ qualify-ci / prepare in 22s (ID 161980368483)
- qualify-ci / docs-build (ID 161980372907)
- qualify-ci / release-core-floor-smoke (ID 161980373330)
✓ qualify-ci / build-core / build-core in 7m31s (ID 161980670625)
✓ exercise in 24s (ID 161981303712)
✓ qualify-ci / ace-page-group-isolation in 1m22s (ID 161985300212)
✓ qualify-ci / visual-test in 35m6s (ID 161985300242)
✓ qualify-ci / perf-floors in 10m17s (ID 161985300249)
✓ qualify-ci / lint in 6m53s (ID 161985300326)
✓ qualify-ci / tutorial-tests in 53s (ID 161985300433)
✓ qualify-ci / test (3.14) in 1h5m15s (ID 161985301325)
* qualify-ci / test (3.12) (ID 161985301402)
  * Run tests (coverage leg)
✓ qualify-ci / test (3.13) in 1h31m51s (ID 161985301767)
- qualify-ci / test-shard (ID 161985302964)

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
build: .github#4

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0prgyawAAAADIEJXDD3jTTLV/NHtypzd/TEFYMzExMDAwMTEyMDM1AEVkZ2U=
build: .github#7

! Failed to restore: Cache service responded with 400
build: .github#24

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, sdist): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-prepare: .github#9

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (macos-latest, sdist): .github#2

- Due to capacity constraints, jobs targeting macOS arm64 runners may experience longer queue times.
exercise-legs (macos-latest, sdist): .github#1

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, wheel): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (macos-latest, wheel): .github#2

- Due to capacity constraints, jobs targeting macOS arm64 runners may experience longer queue times.
exercise-legs (macos-latest, wheel): .github#1

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / prepare: .github#10

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / build-core / build-core: .github#5

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0uroyawAAAAAeCbgti9EiSLcPsxsHnyhXU1RCRURHRTA0MTQARWRnZQ==
qualify-ci / build-core / build-core: .github#7

! Failed to restore: Cache service responded with 400
qualify-ci / build-core / build-core: .github#25

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise: .github#4

Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0-2 Release · 52368636033
Triggered via workflow_dispatch about 1 hour ago

JOBS
✓ identity in 1m3s (ID 161978774523)
✓ build in 47s (ID 161979467896)
✓ exercise-legs (ubuntu-latest, sdist) in 56s (ID 161979996237)
✓ qualify-prepare in 30s (ID 161979996267)
✓ exercise-legs (macos-latest, sdist) in 1m42s (ID 161979996313)
✓ exercise-legs (ubuntu-latest, wheel) in 1m2s (ID 161979996710)
✓ exercise-legs (macos-latest, wheel) in 2m7s (ID 161979996784)
- stash (ID 161979999383)
✓ qualify-ci / prepare in 22s (ID 161980368483)
- qualify-ci / docs-build (ID 161980372907)
- qualify-ci / release-core-floor-smoke (ID 161980373330)
✓ qualify-ci / build-core / build-core in 7m31s (ID 161980670625)
✓ exercise in 24s (ID 161981303712)
✓ qualify-ci / ace-page-group-isolation in 1m22s (ID 161985300212)
✓ qualify-ci / visual-test in 35m6s (ID 161985300242)
✓ qualify-ci / perf-floors in 10m17s (ID 161985300249)
✓ qualify-ci / lint in 6m53s (ID 161985300326)
✓ qualify-ci / tutorial-tests in 53s (ID 161985300433)
✓ qualify-ci / test (3.14) in 1h5m15s (ID 161985301325)
* qualify-ci / test (3.12) (ID 161985301402)
  * Run tests (coverage leg)
✓ qualify-ci / test (3.13) in 1h31m51s (ID 161985301767)
- qualify-ci / test-shard (ID 161985302964)

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
build: .github#4

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0prgyawAAAADIEJXDD3jTTLV/NHtypzd/TEFYMzExMDAwMTEyMDM1AEVkZ2U=
build: .github#7

! Failed to restore: Cache service responded with 400
build: .github#24

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, sdist): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-prepare: .github#9

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (macos-latest, sdist): .github#2

- Due to capacity constraints, jobs targeting macOS arm64 runners may experience longer queue times.
exercise-legs (macos-latest, sdist): .github#1

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, wheel): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (macos-latest, wheel): .github#2

- Due to capacity constraints, jobs targeting macOS arm64 runners may experience longer queue times.
exercise-legs (macos-latest, wheel): .github#1

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / prepare: .github#10

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / build-core / build-core: .github#5

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0uroyawAAAAAeCbgti9EiSLcPsxsHnyhXU1RCRURHRTA0MTQARWRnZQ==
qualify-ci / build-core / build-core: .github#7

! Failed to restore: Cache service responded with 400
qualify-ci / build-core / build-core: .github#25

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise: .github#4

Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0-2 Release · 52368636033
Triggered via workflow_dispatch about 1 hour ago

JOBS
✓ identity in 1m3s (ID 161978774523)
✓ build in 47s (ID 161979467896)
✓ exercise-legs (ubuntu-latest, sdist) in 56s (ID 161979996237)
✓ qualify-prepare in 30s (ID 161979996267)
✓ exercise-legs (macos-latest, sdist) in 1m42s (ID 161979996313)
✓ exercise-legs (ubuntu-latest, wheel) in 1m2s (ID 161979996710)
✓ exercise-legs (macos-latest, wheel) in 2m7s (ID 161979996784)
- stash (ID 161979999383)
✓ qualify-ci / prepare in 22s (ID 161980368483)
- qualify-ci / docs-build (ID 161980372907)
- qualify-ci / release-core-floor-smoke (ID 161980373330)
✓ qualify-ci / build-core / build-core in 7m31s (ID 161980670625)
✓ exercise in 24s (ID 161981303712)
✓ qualify-ci / ace-page-group-isolation in 1m22s (ID 161985300212)
✓ qualify-ci / visual-test in 35m6s (ID 161985300242)
✓ qualify-ci / perf-floors in 10m17s (ID 161985300249)
✓ qualify-ci / lint in 6m53s (ID 161985300326)
✓ qualify-ci / tutorial-tests in 53s (ID 161985300433)
✓ qualify-ci / test (3.14) in 1h5m15s (ID 161985301325)
* qualify-ci / test (3.12) (ID 161985301402)
  * Run tests (coverage leg)
✓ qualify-ci / test (3.13) in 1h31m51s (ID 161985301767)
- qualify-ci / test-shard (ID 161985302964)

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
build: .github#4

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0prgyawAAAADIEJXDD3jTTLV/NHtypzd/TEFYMzExMDAwMTEyMDM1AEVkZ2U=
build: .github#7

! Failed to restore: Cache service responded with 400
build: .github#24

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, sdist): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-prepare: .github#9

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (macos-latest, sdist): .github#2

- Due to capacity constraints, jobs targeting macOS arm64 runners may experience longer queue times.
exercise-legs (macos-latest, sdist): .github#1

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, wheel): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (macos-latest, wheel): .github#2

- Due to capacity constraints, jobs targeting macOS arm64 runners may experience longer queue times.
exercise-legs (macos-latest, wheel): .github#1

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / prepare: .github#10

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / build-core / build-core: .github#5

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0uroyawAAAAAeCbgti9EiSLcPsxsHnyhXU1RCRURHRTA0MTQARWRnZQ==
qualify-ci / build-core / build-core: .github#7

! Failed to restore: Cache service responded with 400
qualify-ci / build-core / build-core: .github#25

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise: .github#4

Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0-2 Release · 52368636033
Triggered via workflow_dispatch about 1 hour ago

JOBS
✓ identity in 1m3s (ID 161978774523)
✓ build in 47s (ID 161979467896)
✓ exercise-legs (ubuntu-latest, sdist) in 56s (ID 161979996237)
✓ qualify-prepare in 30s (ID 161979996267)
✓ exercise-legs (macos-latest, sdist) in 1m42s (ID 161979996313)
✓ exercise-legs (ubuntu-latest, wheel) in 1m2s (ID 161979996710)
✓ exercise-legs (macos-latest, wheel) in 2m7s (ID 161979996784)
- stash (ID 161979999383)
✓ qualify-ci / prepare in 22s (ID 161980368483)
- qualify-ci / docs-build (ID 161980372907)
- qualify-ci / release-core-floor-smoke (ID 161980373330)
✓ qualify-ci / build-core / build-core in 7m31s (ID 161980670625)
✓ exercise in 24s (ID 161981303712)
✓ qualify-ci / ace-page-group-isolation in 1m22s (ID 161985300212)
✓ qualify-ci / visual-test in 35m6s (ID 161985300242)
✓ qualify-ci / perf-floors in 10m17s (ID 161985300249)
✓ qualify-ci / lint in 6m53s (ID 161985300326)
✓ qualify-ci / tutorial-tests in 53s (ID 161985300433)
✓ qualify-ci / test (3.14) in 1h5m15s (ID 161985301325)
* qualify-ci / test (3.12) (ID 161985301402)
  * Run tests (coverage leg)
✓ qualify-ci / test (3.13) in 1h31m51s (ID 161985301767)
- qualify-ci / test-shard (ID 161985302964)

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
build: .github#4

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0prgyawAAAADIEJXDD3jTTLV/NHtypzd/TEFYMzExMDAwMTEyMDM1AEVkZ2U=
build: .github#7

! Failed to restore: Cache service responded with 400
build: .github#24

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, sdist): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-prepare: .github#9

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (macos-latest, sdist): .github#2

- Due to capacity constraints, jobs targeting macOS arm64 runners may experience longer queue times.
exercise-legs (macos-latest, sdist): .github#1

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, wheel): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (macos-latest, wheel): .github#2

- Due to capacity constraints, jobs targeting macOS arm64 runners may experience longer queue times.
exercise-legs (macos-latest, wheel): .github#1

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / prepare: .github#10

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / build-core / build-core: .github#5

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0uroyawAAAAAeCbgti9EiSLcPsxsHnyhXU1RCRURHRTA0MTQARWRnZQ==
qualify-ci / build-core / build-core: .github#7

! Failed to restore: Cache service responded with 400
qualify-ci / build-core / build-core: .github#25

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise: .github#4

Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0-2 Release · 52368636033
Triggered via workflow_dispatch about 1 hour ago

JOBS
✓ identity in 1m3s (ID 161978774523)
✓ build in 47s (ID 161979467896)
✓ exercise-legs (ubuntu-latest, sdist) in 56s (ID 161979996237)
✓ qualify-prepare in 30s (ID 161979996267)
✓ exercise-legs (macos-latest, sdist) in 1m42s (ID 161979996313)
✓ exercise-legs (ubuntu-latest, wheel) in 1m2s (ID 161979996710)
✓ exercise-legs (macos-latest, wheel) in 2m7s (ID 161979996784)
- stash (ID 161979999383)
✓ qualify-ci / prepare in 22s (ID 161980368483)
- qualify-ci / docs-build (ID 161980372907)
- qualify-ci / release-core-floor-smoke (ID 161980373330)
✓ qualify-ci / build-core / build-core in 7m31s (ID 161980670625)
✓ exercise in 24s (ID 161981303712)
✓ qualify-ci / ace-page-group-isolation in 1m22s (ID 161985300212)
✓ qualify-ci / visual-test in 35m6s (ID 161985300242)
✓ qualify-ci / perf-floors in 10m17s (ID 161985300249)
✓ qualify-ci / lint in 6m53s (ID 161985300326)
✓ qualify-ci / tutorial-tests in 53s (ID 161985300433)
✓ qualify-ci / test (3.14) in 1h5m15s (ID 161985301325)
* qualify-ci / test (3.12) (ID 161985301402)
  * Run tests (coverage leg)
✓ qualify-ci / test (3.13) in 1h31m51s (ID 161985301767)
- qualify-ci / test-shard (ID 161985302964)

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
build: .github#4

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0prgyawAAAADIEJXDD3jTTLV/NHtypzd/TEFYMzExMDAwMTEyMDM1AEVkZ2U=
build: .github#7

! Failed to restore: Cache service responded with 400
build: .github#24

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, sdist): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-prepare: .github#9

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (macos-latest, sdist): .github#2

- Due to capacity constraints, jobs targeting macOS arm64 runners may experience longer queue times.
exercise-legs (macos-latest, sdist): .github#1

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, wheel): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (macos-latest, wheel): .github#2

- Due to capacity constraints, jobs targeting macOS arm64 runners may experience longer queue times.
exercise-legs (macos-latest, wheel): .github#1

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / prepare: .github#10

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / build-core / build-core: .github#5

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0uroyawAAAAAeCbgti9EiSLcPsxsHnyhXU1RCRURHRTA0MTQARWRnZQ==
qualify-ci / build-core / build-core: .github#7

! Failed to restore: Cache service responded with 400
qualify-ci / build-core / build-core: .github#25

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise: .github#4

Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0-2 Release · 52368636033
Triggered via workflow_dispatch about 1 hour ago

JOBS
✓ identity in 1m3s (ID 161978774523)
✓ build in 47s (ID 161979467896)
✓ exercise-legs (ubuntu-latest, sdist) in 56s (ID 161979996237)
✓ qualify-prepare in 30s (ID 161979996267)
✓ exercise-legs (macos-latest, sdist) in 1m42s (ID 161979996313)
✓ exercise-legs (ubuntu-latest, wheel) in 1m2s (ID 161979996710)
✓ exercise-legs (macos-latest, wheel) in 2m7s (ID 161979996784)
- stash (ID 161979999383)
✓ qualify-ci / prepare in 22s (ID 161980368483)
- qualify-ci / docs-build (ID 161980372907)
- qualify-ci / release-core-floor-smoke (ID 161980373330)
✓ qualify-ci / build-core / build-core in 7m31s (ID 161980670625)
✓ exercise in 24s (ID 161981303712)
✓ qualify-ci / ace-page-group-isolation in 1m22s (ID 161985300212)
✓ qualify-ci / visual-test in 35m6s (ID 161985300242)
✓ qualify-ci / perf-floors in 10m17s (ID 161985300249)
✓ qualify-ci / lint in 6m53s (ID 161985300326)
✓ qualify-ci / tutorial-tests in 53s (ID 161985300433)
✓ qualify-ci / test (3.14) in 1h5m15s (ID 161985301325)
* qualify-ci / test (3.12) (ID 161985301402)
  * Run tests (coverage leg)
✓ qualify-ci / test (3.13) in 1h31m51s (ID 161985301767)
- qualify-ci / test-shard (ID 161985302964)

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
build: .github#4

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0prgyawAAAADIEJXDD3jTTLV/NHtypzd/TEFYMzExMDAwMTEyMDM1AEVkZ2U=
build: .github#7

! Failed to restore: Cache service responded with 400
build: .github#24

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, sdist): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-prepare: .github#9

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (macos-latest, sdist): .github#2

- Due to capacity constraints, jobs targeting macOS arm64 runners may experience longer queue times.
exercise-legs (macos-latest, sdist): .github#1

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, wheel): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (macos-latest, wheel): .github#2

- Due to capacity constraints, jobs targeting macOS arm64 runners may experience longer queue times.
exercise-legs (macos-latest, wheel): .github#1

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / prepare: .github#10

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / build-core / build-core: .github#5

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0uroyawAAAAAeCbgti9EiSLcPsxsHnyhXU1RCRURHRTA0MTQARWRnZQ==
qualify-ci / build-core / build-core: .github#7

! Failed to restore: Cache service responded with 400
qualify-ci / build-core / build-core: .github#25

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise: .github#4

Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0-2 Release · 52368636033
Triggered via workflow_dispatch about 1 hour ago

JOBS
✓ identity in 1m3s (ID 161978774523)
✓ build in 47s (ID 161979467896)
✓ exercise-legs (ubuntu-latest, sdist) in 56s (ID 161979996237)
✓ qualify-prepare in 30s (ID 161979996267)
✓ exercise-legs (macos-latest, sdist) in 1m42s (ID 161979996313)
✓ exercise-legs (ubuntu-latest, wheel) in 1m2s (ID 161979996710)
✓ exercise-legs (macos-latest, wheel) in 2m7s (ID 161979996784)
- stash (ID 161979999383)
✓ qualify-ci / prepare in 22s (ID 161980368483)
- qualify-ci / docs-build (ID 161980372907)
- qualify-ci / release-core-floor-smoke (ID 161980373330)
✓ qualify-ci / build-core / build-core in 7m31s (ID 161980670625)
✓ exercise in 24s (ID 161981303712)
✓ qualify-ci / ace-page-group-isolation in 1m22s (ID 161985300212)
✓ qualify-ci / visual-test in 35m6s (ID 161985300242)
✓ qualify-ci / perf-floors in 10m17s (ID 161985300249)
✓ qualify-ci / lint in 6m53s (ID 161985300326)
✓ qualify-ci / tutorial-tests in 53s (ID 161985300433)
✓ qualify-ci / test (3.14) in 1h5m15s (ID 161985301325)
* qualify-ci / test (3.12) (ID 161985301402)
  * Run tests (coverage leg)
✓ qualify-ci / test (3.13) in 1h31m51s (ID 161985301767)
- qualify-ci / test-shard (ID 161985302964)

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
build: .github#4

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0prgyawAAAADIEJXDD3jTTLV/NHtypzd/TEFYMzExMDAwMTEyMDM1AEVkZ2U=
build: .github#7

! Failed to restore: Cache service responded with 400
build: .github#24

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, sdist): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-prepare: .github#9

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (macos-latest, sdist): .github#2

- Due to capacity constraints, jobs targeting macOS arm64 runners may experience longer queue times.
exercise-legs (macos-latest, sdist): .github#1

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, wheel): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (macos-latest, wheel): .github#2

- Due to capacity constraints, jobs targeting macOS arm64 runners may experience longer queue times.
exercise-legs (macos-latest, wheel): .github#1

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / prepare: .github#10

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / build-core / build-core: .github#5

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0uroyawAAAAAeCbgti9EiSLcPsxsHnyhXU1RCRURHRTA0MTQARWRnZQ==
qualify-ci / build-core / build-core: .github#7

! Failed to restore: Cache service responded with 400
qualify-ci / build-core / build-core: .github#25

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise: .github#4

Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0-2 Release · 52368636033
Triggered via workflow_dispatch about 1 hour ago

JOBS
✓ identity in 1m3s (ID 161978774523)
✓ build in 47s (ID 161979467896)
✓ exercise-legs (ubuntu-latest, sdist) in 56s (ID 161979996237)
✓ qualify-prepare in 30s (ID 161979996267)
✓ exercise-legs (macos-latest, sdist) in 1m42s (ID 161979996313)
✓ exercise-legs (ubuntu-latest, wheel) in 1m2s (ID 161979996710)
✓ exercise-legs (macos-latest, wheel) in 2m7s (ID 161979996784)
- stash (ID 161979999383)
✓ qualify-ci / prepare in 22s (ID 161980368483)
- qualify-ci / docs-build (ID 161980372907)
- qualify-ci / release-core-floor-smoke (ID 161980373330)
✓ qualify-ci / build-core / build-core in 7m31s (ID 161980670625)
✓ exercise in 24s (ID 161981303712)
✓ qualify-ci / ace-page-group-isolation in 1m22s (ID 161985300212)
✓ qualify-ci / visual-test in 35m6s (ID 161985300242)
✓ qualify-ci / perf-floors in 10m17s (ID 161985300249)
✓ qualify-ci / lint in 6m53s (ID 161985300326)
✓ qualify-ci / tutorial-tests in 53s (ID 161985300433)
✓ qualify-ci / test (3.14) in 1h5m15s (ID 161985301325)
* qualify-ci / test (3.12) (ID 161985301402)
  * Run tests (coverage leg)
✓ qualify-ci / test (3.13) in 1h31m51s (ID 161985301767)
- qualify-ci / test-shard (ID 161985302964)

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
build: .github#4

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0prgyawAAAADIEJXDD3jTTLV/NHtypzd/TEFYMzExMDAwMTEyMDM1AEVkZ2U=
build: .github#7

! Failed to restore: Cache service responded with 400
build: .github#24

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, sdist): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-prepare: .github#9

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (macos-latest, sdist): .github#2

- Due to capacity constraints, jobs targeting macOS arm64 runners may experience longer queue times.
exercise-legs (macos-latest, sdist): .github#1

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, wheel): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (macos-latest, wheel): .github#2

- Due to capacity constraints, jobs targeting macOS arm64 runners may experience longer queue times.
exercise-legs (macos-latest, wheel): .github#1

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / prepare: .github#10

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / build-core / build-core: .github#5

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0uroyawAAAAAeCbgti9EiSLcPsxsHnyhXU1RCRURHRTA0MTQARWRnZQ==
qualify-ci / build-core / build-core: .github#7

! Failed to restore: Cache service responded with 400
qualify-ci / build-core / build-core: .github#25

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise: .github#4

Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0-2 Release · 52368636033
Triggered via workflow_dispatch about 1 hour ago

JOBS
✓ identity in 1m3s (ID 161978774523)
✓ build in 47s (ID 161979467896)
✓ exercise-legs (ubuntu-latest, sdist) in 56s (ID 161979996237)
✓ qualify-prepare in 30s (ID 161979996267)
✓ exercise-legs (macos-latest, sdist) in 1m42s (ID 161979996313)
✓ exercise-legs (ubuntu-latest, wheel) in 1m2s (ID 161979996710)
✓ exercise-legs (macos-latest, wheel) in 2m7s (ID 161979996784)
- stash (ID 161979999383)
✓ qualify-ci / prepare in 22s (ID 161980368483)
- qualify-ci / docs-build (ID 161980372907)
- qualify-ci / release-core-floor-smoke (ID 161980373330)
✓ qualify-ci / build-core / build-core in 7m31s (ID 161980670625)
✓ exercise in 24s (ID 161981303712)
✓ qualify-ci / ace-page-group-isolation in 1m22s (ID 161985300212)
✓ qualify-ci / visual-test in 35m6s (ID 161985300242)
✓ qualify-ci / perf-floors in 10m17s (ID 161985300249)
✓ qualify-ci / lint in 6m53s (ID 161985300326)
✓ qualify-ci / tutorial-tests in 53s (ID 161985300433)
✓ qualify-ci / test (3.14) in 1h5m15s (ID 161985301325)
* qualify-ci / test (3.12) (ID 161985301402)
  * Run tests (coverage leg)
✓ qualify-ci / test (3.13) in 1h31m51s (ID 161985301767)
- qualify-ci / test-shard (ID 161985302964)

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
build: .github#4

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0prgyawAAAADIEJXDD3jTTLV/NHtypzd/TEFYMzExMDAwMTEyMDM1AEVkZ2U=
build: .github#7

! Failed to restore: Cache service responded with 400
build: .github#24

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, sdist): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-prepare: .github#9

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (macos-latest, sdist): .github#2

- Due to capacity constraints, jobs targeting macOS arm64 runners may experience longer queue times.
exercise-legs (macos-latest, sdist): .github#1

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, wheel): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (macos-latest, wheel): .github#2

- Due to capacity constraints, jobs targeting macOS arm64 runners may experience longer queue times.
exercise-legs (macos-latest, wheel): .github#1

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / prepare: .github#10

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / build-core / build-core: .github#5

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0uroyawAAAAAeCbgti9EiSLcPsxsHnyhXU1RCRURHRTA0MTQARWRnZQ==
qualify-ci / build-core / build-core: .github#7

! Failed to restore: Cache service responded with 400
qualify-ci / build-core / build-core: .github#25

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise: .github#4

Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0-2 Release · 52368636033
Triggered via workflow_dispatch about 1 hour ago

JOBS
✓ identity in 1m3s (ID 161978774523)
✓ build in 47s (ID 161979467896)
✓ exercise-legs (ubuntu-latest, sdist) in 56s (ID 161979996237)
✓ qualify-prepare in 30s (ID 161979996267)
✓ exercise-legs (macos-latest, sdist) in 1m42s (ID 161979996313)
✓ exercise-legs (ubuntu-latest, wheel) in 1m2s (ID 161979996710)
✓ exercise-legs (macos-latest, wheel) in 2m7s (ID 161979996784)
- stash (ID 161979999383)
✓ qualify-ci / prepare in 22s (ID 161980368483)
- qualify-ci / docs-build (ID 161980372907)
- qualify-ci / release-core-floor-smoke (ID 161980373330)
✓ qualify-ci / build-core / build-core in 7m31s (ID 161980670625)
✓ exercise in 24s (ID 161981303712)
✓ qualify-ci / ace-page-group-isolation in 1m22s (ID 161985300212)
✓ qualify-ci / visual-test in 35m6s (ID 161985300242)
✓ qualify-ci / perf-floors in 10m17s (ID 161985300249)
✓ qualify-ci / lint in 6m53s (ID 161985300326)
✓ qualify-ci / tutorial-tests in 53s (ID 161985300433)
✓ qualify-ci / test (3.14) in 1h5m15s (ID 161985301325)
* qualify-ci / test (3.12) (ID 161985301402)
  * Run tests (coverage leg)
✓ qualify-ci / test (3.13) in 1h31m51s (ID 161985301767)
- qualify-ci / test-shard (ID 161985302964)

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
build: .github#4

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0prgyawAAAADIEJXDD3jTTLV/NHtypzd/TEFYMzExMDAwMTEyMDM1AEVkZ2U=
build: .github#7

! Failed to restore: Cache service responded with 400
build: .github#24

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, sdist): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-prepare: .github#9

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (macos-latest, sdist): .github#2

- Due to capacity constraints, jobs targeting macOS arm64 runners may experience longer queue times.
exercise-legs (macos-latest, sdist): .github#1

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, wheel): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (macos-latest, wheel): .github#2

- Due to capacity constraints, jobs targeting macOS arm64 runners may experience longer queue times.
exercise-legs (macos-latest, wheel): .github#1

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / prepare: .github#10

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / build-core / build-core: .github#5

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0uroyawAAAAAeCbgti9EiSLcPsxsHnyhXU1RCRURHRTA0MTQARWRnZQ==
qualify-ci / build-core / build-core: .github#7

! Failed to restore: Cache service responded with 400
qualify-ci / build-core / build-core: .github#25

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise: .github#4

Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0-2 Release · 52368636033
Triggered via workflow_dispatch about 1 hour ago

JOBS
✓ identity in 1m3s (ID 161978774523)
✓ build in 47s (ID 161979467896)
✓ exercise-legs (ubuntu-latest, sdist) in 56s (ID 161979996237)
✓ qualify-prepare in 30s (ID 161979996267)
✓ exercise-legs (macos-latest, sdist) in 1m42s (ID 161979996313)
✓ exercise-legs (ubuntu-latest, wheel) in 1m2s (ID 161979996710)
✓ exercise-legs (macos-latest, wheel) in 2m7s (ID 161979996784)
- stash (ID 161979999383)
✓ qualify-ci / prepare in 22s (ID 161980368483)
- qualify-ci / docs-build (ID 161980372907)
- qualify-ci / release-core-floor-smoke (ID 161980373330)
✓ qualify-ci / build-core / build-core in 7m31s (ID 161980670625)
✓ exercise in 24s (ID 161981303712)
✓ qualify-ci / ace-page-group-isolation in 1m22s (ID 161985300212)
✓ qualify-ci / visual-test in 35m6s (ID 161985300242)
✓ qualify-ci / perf-floors in 10m17s (ID 161985300249)
✓ qualify-ci / lint in 6m53s (ID 161985300326)
✓ qualify-ci / tutorial-tests in 53s (ID 161985300433)
✓ qualify-ci / test (3.14) in 1h5m15s (ID 161985301325)
* qualify-ci / test (3.12) (ID 161985301402)
  * Run tests (coverage leg)
✓ qualify-ci / test (3.13) in 1h31m51s (ID 161985301767)
- qualify-ci / test-shard (ID 161985302964)

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
build: .github#4

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0prgyawAAAADIEJXDD3jTTLV/NHtypzd/TEFYMzExMDAwMTEyMDM1AEVkZ2U=
build: .github#7

! Failed to restore: Cache service responded with 400
build: .github#24

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, sdist): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-prepare: .github#9

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (macos-latest, sdist): .github#2

- Due to capacity constraints, jobs targeting macOS arm64 runners may experience longer queue times.
exercise-legs (macos-latest, sdist): .github#1

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, wheel): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (macos-latest, wheel): .github#2

- Due to capacity constraints, jobs targeting macOS arm64 runners may experience longer queue times.
exercise-legs (macos-latest, wheel): .github#1

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / prepare: .github#10

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / build-core / build-core: .github#5

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0uroyawAAAAAeCbgti9EiSLcPsxsHnyhXU1RCRURHRTA0MTQARWRnZQ==
qualify-ci / build-core / build-core: .github#7

! Failed to restore: Cache service responded with 400
qualify-ci / build-core / build-core: .github#25

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise: .github#4

Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0-2 Release · 52368636033
Triggered via workflow_dispatch about 1 hour ago

JOBS
✓ identity in 1m3s (ID 161978774523)
✓ build in 47s (ID 161979467896)
✓ exercise-legs (ubuntu-latest, sdist) in 56s (ID 161979996237)
✓ qualify-prepare in 30s (ID 161979996267)
✓ exercise-legs (macos-latest, sdist) in 1m42s (ID 161979996313)
✓ exercise-legs (ubuntu-latest, wheel) in 1m2s (ID 161979996710)
✓ exercise-legs (macos-latest, wheel) in 2m7s (ID 161979996784)
- stash (ID 161979999383)
✓ qualify-ci / prepare in 22s (ID 161980368483)
- qualify-ci / docs-build (ID 161980372907)
- qualify-ci / release-core-floor-smoke (ID 161980373330)
✓ qualify-ci / build-core / build-core in 7m31s (ID 161980670625)
✓ exercise in 24s (ID 161981303712)
✓ qualify-ci / ace-page-group-isolation in 1m22s (ID 161985300212)
✓ qualify-ci / visual-test in 35m6s (ID 161985300242)
✓ qualify-ci / perf-floors in 10m17s (ID 161985300249)
✓ qualify-ci / lint in 6m53s (ID 161985300326)
✓ qualify-ci / tutorial-tests in 53s (ID 161985300433)
✓ qualify-ci / test (3.14) in 1h5m15s (ID 161985301325)
* qualify-ci / test (3.12) (ID 161985301402)
  * Run tests (coverage leg)
✓ qualify-ci / test (3.13) in 1h31m51s (ID 161985301767)
- qualify-ci / test-shard (ID 161985302964)

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
build: .github#4

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0prgyawAAAADIEJXDD3jTTLV/NHtypzd/TEFYMzExMDAwMTEyMDM1AEVkZ2U=
build: .github#7

! Failed to restore: Cache service responded with 400
build: .github#24

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, sdist): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-prepare: .github#9

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (macos-latest, sdist): .github#2

- Due to capacity constraints, jobs targeting macOS arm64 runners may experience longer queue times.
exercise-legs (macos-latest, sdist): .github#1

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, wheel): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (macos-latest, wheel): .github#2

- Due to capacity constraints, jobs targeting macOS arm64 runners may experience longer queue times.
exercise-legs (macos-latest, wheel): .github#1

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / prepare: .github#10

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / build-core / build-core: .github#5

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0uroyawAAAAAeCbgti9EiSLcPsxsHnyhXU1RCRURHRTA0MTQARWRnZQ==
qualify-ci / build-core / build-core: .github#7

! Failed to restore: Cache service responded with 400
qualify-ci / build-core / build-core: .github#25

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise: .github#4

Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0-2 Release · 52368636033
Triggered via workflow_dispatch about 1 hour ago

JOBS
✓ identity in 1m3s (ID 161978774523)
✓ build in 47s (ID 161979467896)
✓ exercise-legs (ubuntu-latest, sdist) in 56s (ID 161979996237)
✓ qualify-prepare in 30s (ID 161979996267)
✓ exercise-legs (macos-latest, sdist) in 1m42s (ID 161979996313)
✓ exercise-legs (ubuntu-latest, wheel) in 1m2s (ID 161979996710)
✓ exercise-legs (macos-latest, wheel) in 2m7s (ID 161979996784)
- stash (ID 161979999383)
✓ qualify-ci / prepare in 22s (ID 161980368483)
- qualify-ci / docs-build (ID 161980372907)
- qualify-ci / release-core-floor-smoke (ID 161980373330)
✓ qualify-ci / build-core / build-core in 7m31s (ID 161980670625)
✓ exercise in 24s (ID 161981303712)
✓ qualify-ci / ace-page-group-isolation in 1m22s (ID 161985300212)
✓ qualify-ci / visual-test in 35m6s (ID 161985300242)
✓ qualify-ci / perf-floors in 10m17s (ID 161985300249)
✓ qualify-ci / lint in 6m53s (ID 161985300326)
✓ qualify-ci / tutorial-tests in 53s (ID 161985300433)
✓ qualify-ci / test (3.14) in 1h5m15s (ID 161985301325)
* qualify-ci / test (3.12) (ID 161985301402)
  * Run tests (coverage leg)
✓ qualify-ci / test (3.13) in 1h31m51s (ID 161985301767)
- qualify-ci / test-shard (ID 161985302964)

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
build: .github#4

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0prgyawAAAADIEJXDD3jTTLV/NHtypzd/TEFYMzExMDAwMTEyMDM1AEVkZ2U=
build: .github#7

! Failed to restore: Cache service responded with 400
build: .github#24

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, sdist): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-prepare: .github#9

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (macos-latest, sdist): .github#2

- Due to capacity constraints, jobs targeting macOS arm64 runners may experience longer queue times.
exercise-legs (macos-latest, sdist): .github#1

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, wheel): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (macos-latest, wheel): .github#2

- Due to capacity constraints, jobs targeting macOS arm64 runners may experience longer queue times.
exercise-legs (macos-latest, wheel): .github#1

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / prepare: .github#10

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / build-core / build-core: .github#5

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0uroyawAAAAAeCbgti9EiSLcPsxsHnyhXU1RCRURHRTA0MTQARWRnZQ==
qualify-ci / build-core / build-core: .github#7

! Failed to restore: Cache service responded with 400
qualify-ci / build-core / build-core: .github#25

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise: .github#4

Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0-2 Release · 52368636033
Triggered via workflow_dispatch about 1 hour ago

JOBS
✓ identity in 1m3s (ID 161978774523)
✓ build in 47s (ID 161979467896)
✓ exercise-legs (ubuntu-latest, sdist) in 56s (ID 161979996237)
✓ qualify-prepare in 30s (ID 161979996267)
✓ exercise-legs (macos-latest, sdist) in 1m42s (ID 161979996313)
✓ exercise-legs (ubuntu-latest, wheel) in 1m2s (ID 161979996710)
✓ exercise-legs (macos-latest, wheel) in 2m7s (ID 161979996784)
- stash (ID 161979999383)
✓ qualify-ci / prepare in 22s (ID 161980368483)
- qualify-ci / docs-build (ID 161980372907)
- qualify-ci / release-core-floor-smoke (ID 161980373330)
✓ qualify-ci / build-core / build-core in 7m31s (ID 161980670625)
✓ exercise in 24s (ID 161981303712)
✓ qualify-ci / ace-page-group-isolation in 1m22s (ID 161985300212)
✓ qualify-ci / visual-test in 35m6s (ID 161985300242)
✓ qualify-ci / perf-floors in 10m17s (ID 161985300249)
✓ qualify-ci / lint in 6m53s (ID 161985300326)
✓ qualify-ci / tutorial-tests in 53s (ID 161985300433)
✓ qualify-ci / test (3.14) in 1h5m15s (ID 161985301325)
* qualify-ci / test (3.12) (ID 161985301402)
  * Run tests (coverage leg)
✓ qualify-ci / test (3.13) in 1h31m51s (ID 161985301767)
- qualify-ci / test-shard (ID 161985302964)

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
build: .github#4

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0prgyawAAAADIEJXDD3jTTLV/NHtypzd/TEFYMzExMDAwMTEyMDM1AEVkZ2U=
build: .github#7

! Failed to restore: Cache service responded with 400
build: .github#24

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, sdist): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-prepare: .github#9

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (macos-latest, sdist): .github#2

- Due to capacity constraints, jobs targeting macOS arm64 runners may experience longer queue times.
exercise-legs (macos-latest, sdist): .github#1

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, wheel): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (macos-latest, wheel): .github#2

- Due to capacity constraints, jobs targeting macOS arm64 runners may experience longer queue times.
exercise-legs (macos-latest, wheel): .github#1

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / prepare: .github#10

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / build-core / build-core: .github#5

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0uroyawAAAAAeCbgti9EiSLcPsxsHnyhXU1RCRURHRTA0MTQARWRnZQ==
qualify-ci / build-core / build-core: .github#7

! Failed to restore: Cache service responded with 400
qualify-ci / build-core / build-core: .github#25

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise: .github#4

Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0-2 Release · 52368636033
Triggered via workflow_dispatch about 1 hour ago

JOBS
✓ identity in 1m3s (ID 161978774523)
✓ build in 47s (ID 161979467896)
✓ exercise-legs (ubuntu-latest, sdist) in 56s (ID 161979996237)
✓ qualify-prepare in 30s (ID 161979996267)
✓ exercise-legs (macos-latest, sdist) in 1m42s (ID 161979996313)
✓ exercise-legs (ubuntu-latest, wheel) in 1m2s (ID 161979996710)
✓ exercise-legs (macos-latest, wheel) in 2m7s (ID 161979996784)
- stash (ID 161979999383)
✓ qualify-ci / prepare in 22s (ID 161980368483)
- qualify-ci / docs-build (ID 161980372907)
- qualify-ci / release-core-floor-smoke (ID 161980373330)
✓ qualify-ci / build-core / build-core in 7m31s (ID 161980670625)
✓ exercise in 24s (ID 161981303712)
✓ qualify-ci / ace-page-group-isolation in 1m22s (ID 161985300212)
✓ qualify-ci / visual-test in 35m6s (ID 161985300242)
✓ qualify-ci / perf-floors in 10m17s (ID 161985300249)
✓ qualify-ci / lint in 6m53s (ID 161985300326)
✓ qualify-ci / tutorial-tests in 53s (ID 161985300433)
✓ qualify-ci / test (3.14) in 1h5m15s (ID 161985301325)
* qualify-ci / test (3.12) (ID 161985301402)
  * Run tests (coverage leg)
✓ qualify-ci / test (3.13) in 1h31m51s (ID 161985301767)
- qualify-ci / test-shard (ID 161985302964)

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
build: .github#4

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0prgyawAAAADIEJXDD3jTTLV/NHtypzd/TEFYMzExMDAwMTEyMDM1AEVkZ2U=
build: .github#7

! Failed to restore: Cache service responded with 400
build: .github#24

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, sdist): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-prepare: .github#9

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (macos-latest, sdist): .github#2

- Due to capacity constraints, jobs targeting macOS arm64 runners may experience longer queue times.
exercise-legs (macos-latest, sdist): .github#1

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, wheel): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (macos-latest, wheel): .github#2

- Due to capacity constraints, jobs targeting macOS arm64 runners may experience longer queue times.
exercise-legs (macos-latest, wheel): .github#1

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / prepare: .github#10

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / build-core / build-core: .github#5

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0uroyawAAAAAeCbgti9EiSLcPsxsHnyhXU1RCRURHRTA0MTQARWRnZQ==
qualify-ci / build-core / build-core: .github#7

! Failed to restore: Cache service responded with 400
qualify-ci / build-core / build-core: .github#25

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise: .github#4

Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0-2 Release · 52368636033
Triggered via workflow_dispatch about 1 hour ago

JOBS
✓ identity in 1m3s (ID 161978774523)
✓ build in 47s (ID 161979467896)
✓ exercise-legs (ubuntu-latest, sdist) in 56s (ID 161979996237)
✓ qualify-prepare in 30s (ID 161979996267)
✓ exercise-legs (macos-latest, sdist) in 1m42s (ID 161979996313)
✓ exercise-legs (ubuntu-latest, wheel) in 1m2s (ID 161979996710)
✓ exercise-legs (macos-latest, wheel) in 2m7s (ID 161979996784)
- stash (ID 161979999383)
✓ qualify-ci / prepare in 22s (ID 161980368483)
- qualify-ci / docs-build (ID 161980372907)
- qualify-ci / release-core-floor-smoke (ID 161980373330)
✓ qualify-ci / build-core / build-core in 7m31s (ID 161980670625)
✓ exercise in 24s (ID 161981303712)
✓ qualify-ci / ace-page-group-isolation in 1m22s (ID 161985300212)
✓ qualify-ci / visual-test in 35m6s (ID 161985300242)
✓ qualify-ci / perf-floors in 10m17s (ID 161985300249)
✓ qualify-ci / lint in 6m53s (ID 161985300326)
✓ qualify-ci / tutorial-tests in 53s (ID 161985300433)
✓ qualify-ci / test (3.14) in 1h5m15s (ID 161985301325)
* qualify-ci / test (3.12) (ID 161985301402)
  * Run tests (coverage leg)
✓ qualify-ci / test (3.13) in 1h31m51s (ID 161985301767)
- qualify-ci / test-shard (ID 161985302964)

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
build: .github#4

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0prgyawAAAADIEJXDD3jTTLV/NHtypzd/TEFYMzExMDAwMTEyMDM1AEVkZ2U=
build: .github#7

! Failed to restore: Cache service responded with 400
build: .github#24

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, sdist): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-prepare: .github#9

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (macos-latest, sdist): .github#2

- Due to capacity constraints, jobs targeting macOS arm64 runners may experience longer queue times.
exercise-legs (macos-latest, sdist): .github#1

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, wheel): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (macos-latest, wheel): .github#2

- Due to capacity constraints, jobs targeting macOS arm64 runners may experience longer queue times.
exercise-legs (macos-latest, wheel): .github#1

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / prepare: .github#10

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / build-core / build-core: .github#5

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0uroyawAAAAAeCbgti9EiSLcPsxsHnyhXU1RCRURHRTA0MTQARWRnZQ==
qualify-ci / build-core / build-core: .github#7

! Failed to restore: Cache service responded with 400
qualify-ci / build-core / build-core: .github#25

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise: .github#4

Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0-2 Release · 52368636033
Triggered via workflow_dispatch about 1 hour ago

JOBS
✓ identity in 1m3s (ID 161978774523)
✓ build in 47s (ID 161979467896)
✓ exercise-legs (ubuntu-latest, sdist) in 56s (ID 161979996237)
✓ qualify-prepare in 30s (ID 161979996267)
✓ exercise-legs (macos-latest, sdist) in 1m42s (ID 161979996313)
✓ exercise-legs (ubuntu-latest, wheel) in 1m2s (ID 161979996710)
✓ exercise-legs (macos-latest, wheel) in 2m7s (ID 161979996784)
- stash (ID 161979999383)
✓ qualify-ci / prepare in 22s (ID 161980368483)
- qualify-ci / docs-build (ID 161980372907)
- qualify-ci / release-core-floor-smoke (ID 161980373330)
✓ qualify-ci / build-core / build-core in 7m31s (ID 161980670625)
✓ exercise in 24s (ID 161981303712)
✓ qualify-ci / ace-page-group-isolation in 1m22s (ID 161985300212)
✓ qualify-ci / visual-test in 35m6s (ID 161985300242)
✓ qualify-ci / perf-floors in 10m17s (ID 161985300249)
✓ qualify-ci / lint in 6m53s (ID 161985300326)
✓ qualify-ci / tutorial-tests in 53s (ID 161985300433)
✓ qualify-ci / test (3.14) in 1h5m15s (ID 161985301325)
* qualify-ci / test (3.12) (ID 161985301402)
  * Run tests (coverage leg)
✓ qualify-ci / test (3.13) in 1h31m51s (ID 161985301767)
- qualify-ci / test-shard (ID 161985302964)

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
build: .github#4

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0prgyawAAAADIEJXDD3jTTLV/NHtypzd/TEFYMzExMDAwMTEyMDM1AEVkZ2U=
build: .github#7

! Failed to restore: Cache service responded with 400
build: .github#24

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, sdist): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-prepare: .github#9

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (macos-latest, sdist): .github#2

- Due to capacity constraints, jobs targeting macOS arm64 runners may experience longer queue times.
exercise-legs (macos-latest, sdist): .github#1

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, wheel): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (macos-latest, wheel): .github#2

- Due to capacity constraints, jobs targeting macOS arm64 runners may experience longer queue times.
exercise-legs (macos-latest, wheel): .github#1

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / prepare: .github#10

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / build-core / build-core: .github#5

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0uroyawAAAAAeCbgti9EiSLcPsxsHnyhXU1RCRURHRTA0MTQARWRnZQ==
qualify-ci / build-core / build-core: .github#7

! Failed to restore: Cache service responded with 400
qualify-ci / build-core / build-core: .github#25

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise: .github#4

Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0-2 Release · 52368636033
Triggered via workflow_dispatch about 2 hours ago

JOBS
✓ identity in 1m3s (ID 161978774523)
✓ build in 47s (ID 161979467896)
✓ exercise-legs (ubuntu-latest, sdist) in 56s (ID 161979996237)
✓ qualify-prepare in 30s (ID 161979996267)
✓ exercise-legs (macos-latest, sdist) in 1m42s (ID 161979996313)
✓ exercise-legs (ubuntu-latest, wheel) in 1m2s (ID 161979996710)
✓ exercise-legs (macos-latest, wheel) in 2m7s (ID 161979996784)
- stash (ID 161979999383)
✓ qualify-ci / prepare in 22s (ID 161980368483)
- qualify-ci / docs-build (ID 161980372907)
- qualify-ci / release-core-floor-smoke (ID 161980373330)
✓ qualify-ci / build-core / build-core in 7m31s (ID 161980670625)
✓ exercise in 24s (ID 161981303712)
✓ qualify-ci / ace-page-group-isolation in 1m22s (ID 161985300212)
✓ qualify-ci / visual-test in 35m6s (ID 161985300242)
✓ qualify-ci / perf-floors in 10m17s (ID 161985300249)
✓ qualify-ci / lint in 6m53s (ID 161985300326)
✓ qualify-ci / tutorial-tests in 53s (ID 161985300433)
✓ qualify-ci / test (3.14) in 1h5m15s (ID 161985301325)
✓ qualify-ci / test (3.12) in 1h49m9s (ID 161985301402)
✓ qualify-ci / test (3.13) in 1h31m51s (ID 161985301767)
- qualify-ci / test-shard (ID 161985302964)
* qualify (ID 162049393781)
  * Evaluate the qualification evidence

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
build: .github#4

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0prgyawAAAADIEJXDD3jTTLV/NHtypzd/TEFYMzExMDAwMTEyMDM1AEVkZ2U=
build: .github#7

! Failed to restore: Cache service responded with 400
build: .github#24

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, sdist): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-prepare: .github#9

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (macos-latest, sdist): .github#2

- Due to capacity constraints, jobs targeting macOS arm64 runners may experience longer queue times.
exercise-legs (macos-latest, sdist): .github#1

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, wheel): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (macos-latest, wheel): .github#2

- Due to capacity constraints, jobs targeting macOS arm64 runners may experience longer queue times.
exercise-legs (macos-latest, wheel): .github#1

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / prepare: .github#10

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / build-core / build-core: .github#5

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0uroyawAAAAAeCbgti9EiSLcPsxsHnyhXU1RCRURHRTA0MTQARWRnZQ==
qualify-ci / build-core / build-core: .github#7

! Failed to restore: Cache service responded with 400
qualify-ci / build-core / build-core: .github#25

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise: .github#4

✓ release/v0.20.0-2 Release · 52368636033
Triggered via workflow_dispatch about 2 hours ago

JOBS
✓ identity in 1m3s (ID 161978774523)
✓ build in 47s (ID 161979467896)
✓ exercise-legs (ubuntu-latest, sdist) in 56s (ID 161979996237)
✓ qualify-prepare in 30s (ID 161979996267)
✓ exercise-legs (macos-latest, sdist) in 1m42s (ID 161979996313)
✓ exercise-legs (ubuntu-latest, wheel) in 1m2s (ID 161979996710)
✓ exercise-legs (macos-latest, wheel) in 2m7s (ID 161979996784)
- stash (ID 161979999383)
✓ qualify-ci / prepare in 22s (ID 161980368483)
- qualify-ci / docs-build (ID 161980372907)
- qualify-ci / release-core-floor-smoke (ID 161980373330)
✓ qualify-ci / build-core / build-core in 7m31s (ID 161980670625)
✓ exercise in 24s (ID 161981303712)
✓ qualify-ci / ace-page-group-isolation in 1m22s (ID 161985300212)
✓ qualify-ci / visual-test in 35m6s (ID 161985300242)
✓ qualify-ci / perf-floors in 10m17s (ID 161985300249)
✓ qualify-ci / lint in 6m53s (ID 161985300326)
✓ qualify-ci / tutorial-tests in 53s (ID 161985300433)
✓ qualify-ci / test (3.14) in 1h5m15s (ID 161985301325)
✓ qualify-ci / test (3.12) in 1h49m9s (ID 161985301402)
✓ qualify-ci / test (3.13) in 1h31m51s (ID 161985301767)
- qualify-ci / test-shard (ID 161985302964)
✓ qualify in 27s (ID 162049393781)
✓ publish in 37s (ID 162049696540)
- confirm-install (ID 162050112274)
- confirm (ID 162050114374)

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
build: .github#4

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0prgyawAAAADIEJXDD3jTTLV/NHtypzd/TEFYMzExMDAwMTEyMDM1AEVkZ2U=
build: .github#7

! Failed to restore: Cache service responded with 400
build: .github#24

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, sdist): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-prepare: .github#9

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (macos-latest, sdist): .github#2

- Due to capacity constraints, jobs targeting macOS arm64 runners may experience longer queue times.
exercise-legs (macos-latest, sdist): .github#1

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, wheel): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (macos-latest, wheel): .github#2

- Due to capacity constraints, jobs targeting macOS arm64 runners may experience longer queue times.
exercise-legs (macos-latest, wheel): .github#1

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / prepare: .github#10

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / build-core / build-core: .github#5

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0uroyawAAAAAeCbgti9EiSLcPsxsHnyhXU1RCRURHRTA0MTQARWRnZQ==
qualify-ci / build-core / build-core: .github#7

! Failed to restore: Cache service responded with 400
qualify-ci / build-core / build-core: .github#25

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise: .github#4

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify: .github#11

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
publish: .github#5

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0q9QyawAAAADNHVapFT4mS5QmDdvXpcDZQ08xRURHRTI1MTgARWRnZQ==
publish: .github#7

! Failed to restore: Cache service responded with 400
publish: .github#24


