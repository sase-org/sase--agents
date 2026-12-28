# Chat History - ace-run (sase-264.1.2--mon)

- **TIMESTAMP:** 2026-12-28 00:33:46 EST
- **MODEL:** codex/gpt-6.3-astra
- **AGENT:** sase-264.1.2--mon

## Prompt

sase monitor start --command 'gh run watch 52215736176 --repo sase-org/sase --interval 60 --compact' --reason 'Watch GitHub Actions release.yml rehearsal 52215736176 for the approved frozen sase 0.20.0 candidate before checking the required jobs.'

## Response

sase: running unwrapped (no profile (monitor.tool_wrap is verify))
Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0 Release · 52215736176
Triggered via workflow_dispatch about 1 minute ago

JOBS
✓ identity in 1m7s (ID 161469792369)
* build (ID 161470286428)

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0 Release · 52215736176
Triggered via workflow_dispatch about 2 minutes ago

JOBS
✓ identity in 1m7s (ID 161469792369)
✓ build in 45s (ID 161470286428)
* qualify-prepare (ID 161470711415)
* exercise-legs (macos-latest, sdist) (ID 161470711463)
* exercise-legs (ubuntu-latest, wheel) (ID 161470711479)
* exercise-legs (macos-latest, wheel) (ID 161470711548)
* exercise-legs (ubuntu-latest, sdist) (ID 161470711556)
- stash in 0s (ID 161470713568)

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0 Release · 52215736176
Triggered via workflow_dispatch about 3 minutes ago

JOBS
✓ identity in 1m7s (ID 161469792369)
✓ build in 45s (ID 161470286428)
✓ qualify-prepare in 22s (ID 161470711415)
* exercise-legs (macos-latest, sdist) (ID 161470711463)
* exercise-legs (ubuntu-latest, wheel) (ID 161470711479)
  * Run the exercise leg
* exercise-legs (macos-latest, wheel) (ID 161470711548)
* exercise-legs (ubuntu-latest, sdist) (ID 161470711556)
  * Upload the leg evidence
- stash in 0s (ID 161470713568)
* qualify-ci / prepare (ID 161470901373)
  * Download the sealed candidate manifest
- qualify-ci / docs-build in 0s (ID 161470903154)
- qualify-ci / release-core-floor-smoke in 0s (ID 161470903540)

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0 Release · 52215736176
Triggered via workflow_dispatch about 4 minutes ago

JOBS
✓ identity in 1m7s (ID 161469792369)
✓ build in 45s (ID 161470286428)
✓ qualify-prepare in 22s (ID 161470711415)
* exercise-legs (macos-latest, sdist) (ID 161470711463)
✓ exercise-legs (ubuntu-latest, wheel) in 1m13s (ID 161470711479)
* exercise-legs (macos-latest, wheel) (ID 161470711548)
✓ exercise-legs (ubuntu-latest, sdist) in 53s (ID 161470711556)
- stash in 0s (ID 161470713568)
✓ qualify-ci / prepare in 17s (ID 161470901373)
- qualify-ci / docs-build in 0s (ID 161470903154)
- qualify-ci / release-core-floor-smoke in 0s (ID 161470903540)
* qualify-ci / build-core / build-core (ID 161471169102)
  * Build macro LSP

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0 Release · 52215736176
Triggered via workflow_dispatch about 5 minutes ago

JOBS
✓ identity in 1m7s (ID 161469792369)
✓ build in 45s (ID 161470286428)
✓ qualify-prepare in 22s (ID 161470711415)
* exercise-legs (macos-latest, sdist) (ID 161470711463)
✓ exercise-legs (ubuntu-latest, wheel) in 1m13s (ID 161470711479)
* exercise-legs (macos-latest, wheel) (ID 161470711548)
✓ exercise-legs (ubuntu-latest, sdist) in 53s (ID 161470711556)
- stash in 0s (ID 161470713568)
✓ qualify-ci / prepare in 17s (ID 161470901373)
- qualify-ci / docs-build in 0s (ID 161470903154)
- qualify-ci / release-core-floor-smoke in 0s (ID 161470903540)
* qualify-ci / build-core / build-core (ID 161471169102)
  * Build macro LSP

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0 Release · 52215736176
Triggered via workflow_dispatch about 6 minutes ago

JOBS
✓ identity in 1m7s (ID 161469792369)
✓ build in 45s (ID 161470286428)
✓ qualify-prepare in 22s (ID 161470711415)
* exercise-legs (macos-latest, sdist) (ID 161470711463)
✓ exercise-legs (ubuntu-latest, wheel) in 1m13s (ID 161470711479)
* exercise-legs (macos-latest, wheel) (ID 161470711548)
✓ exercise-legs (ubuntu-latest, sdist) in 53s (ID 161470711556)
- stash in 0s (ID 161470713568)
✓ qualify-ci / prepare in 17s (ID 161470901373)
- qualify-ci / docs-build in 0s (ID 161470903154)
- qualify-ci / release-core-floor-smoke in 0s (ID 161470903540)
* qualify-ci / build-core / build-core (ID 161471169102)
  * Build macro LSP

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0 Release · 52215736176
Triggered via workflow_dispatch about 7 minutes ago

JOBS
✓ identity in 1m7s (ID 161469792369)
✓ build in 45s (ID 161470286428)
✓ qualify-prepare in 22s (ID 161470711415)
* exercise-legs (macos-latest, sdist) (ID 161470711463)
✓ exercise-legs (ubuntu-latest, wheel) in 1m13s (ID 161470711479)
* exercise-legs (macos-latest, wheel) (ID 161470711548)
✓ exercise-legs (ubuntu-latest, sdist) in 53s (ID 161470711556)
- stash in 0s (ID 161470713568)
✓ qualify-ci / prepare in 17s (ID 161470901373)
- qualify-ci / docs-build in 0s (ID 161470903154)
- qualify-ci / release-core-floor-smoke in 0s (ID 161470903540)
* qualify-ci / build-core / build-core (ID 161471169102)
  * Build macro LSP

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0 Release · 52215736176
Triggered via workflow_dispatch about 8 minutes ago

JOBS
✓ identity in 1m7s (ID 161469792369)
✓ build in 45s (ID 161470286428)
✓ qualify-prepare in 22s (ID 161470711415)
* exercise-legs (macos-latest, sdist) (ID 161470711463)
✓ exercise-legs (ubuntu-latest, wheel) in 1m13s (ID 161470711479)
* exercise-legs (macos-latest, wheel) (ID 161470711548)
✓ exercise-legs (ubuntu-latest, sdist) in 53s (ID 161470711556)
- stash in 0s (ID 161470713568)
✓ qualify-ci / prepare in 17s (ID 161470901373)
- qualify-ci / docs-build in 0s (ID 161470903154)
- qualify-ci / release-core-floor-smoke in 0s (ID 161470903540)
* qualify-ci / build-core / build-core (ID 161471169102)
  * Build macro LSP

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0 Release · 52215736176
Triggered via workflow_dispatch about 9 minutes ago

JOBS
✓ identity in 1m7s (ID 161469792369)
✓ build in 45s (ID 161470286428)
✓ qualify-prepare in 22s (ID 161470711415)
* exercise-legs (macos-latest, sdist) (ID 161470711463)
✓ exercise-legs (ubuntu-latest, wheel) in 1m13s (ID 161470711479)
* exercise-legs (macos-latest, wheel) (ID 161470711548)
✓ exercise-legs (ubuntu-latest, sdist) in 53s (ID 161470711556)
- stash in 0s (ID 161470713568)
✓ qualify-ci / prepare in 17s (ID 161470901373)
- qualify-ci / docs-build in 0s (ID 161470903154)
- qualify-ci / release-core-floor-smoke in 0s (ID 161470903540)
* qualify-ci / build-core / build-core (ID 161471169102)
  * Build macro LSP

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0 Release · 52215736176
Triggered via workflow_dispatch about 10 minutes ago

JOBS
✓ identity in 1m7s (ID 161469792369)
✓ build in 45s (ID 161470286428)
✓ qualify-prepare in 22s (ID 161470711415)
* exercise-legs (macos-latest, sdist) (ID 161470711463)
✓ exercise-legs (ubuntu-latest, wheel) in 1m13s (ID 161470711479)
* exercise-legs (macos-latest, wheel) (ID 161470711548)
✓ exercise-legs (ubuntu-latest, sdist) in 53s (ID 161470711556)
- stash in 0s (ID 161470713568)
✓ qualify-ci / prepare in 17s (ID 161470901373)
- qualify-ci / docs-build in 0s (ID 161470903154)
- qualify-ci / release-core-floor-smoke in 0s (ID 161470903540)
* qualify-ci / build-core / build-core (ID 161471169102)
  * Build macro LSP

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0 Release · 52215736176
Triggered via workflow_dispatch about 11 minutes ago

JOBS
✓ identity in 1m7s (ID 161469792369)
✓ build in 45s (ID 161470286428)
✓ qualify-prepare in 22s (ID 161470711415)
* exercise-legs (macos-latest, sdist) (ID 161470711463)
✓ exercise-legs (ubuntu-latest, wheel) in 1m13s (ID 161470711479)
* exercise-legs (macos-latest, wheel) (ID 161470711548)
✓ exercise-legs (ubuntu-latest, sdist) in 53s (ID 161470711556)
- stash in 0s (ID 161470713568)
✓ qualify-ci / prepare in 17s (ID 161470901373)
- qualify-ci / docs-build in 0s (ID 161470903154)
- qualify-ci / release-core-floor-smoke in 0s (ID 161470903540)
* qualify-ci / build-core / build-core (ID 161471169102)
  * Build macro LSP

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0 Release · 52215736176
Triggered via workflow_dispatch about 12 minutes ago

JOBS
✓ identity in 1m7s (ID 161469792369)
✓ build in 45s (ID 161470286428)
✓ qualify-prepare in 22s (ID 161470711415)
* exercise-legs (macos-latest, sdist) (ID 161470711463)
✓ exercise-legs (ubuntu-latest, wheel) in 1m13s (ID 161470711479)
* exercise-legs (macos-latest, wheel) (ID 161470711548)
✓ exercise-legs (ubuntu-latest, sdist) in 53s (ID 161470711556)
- stash in 0s (ID 161470713568)
✓ qualify-ci / prepare in 17s (ID 161470901373)
- qualify-ci / docs-build in 0s (ID 161470903154)
- qualify-ci / release-core-floor-smoke in 0s (ID 161470903540)
* qualify-ci / build-core / build-core (ID 161471169102)
  * Build macro LSP

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0 Release · 52215736176
Triggered via workflow_dispatch about 13 minutes ago

JOBS
✓ identity in 1m7s (ID 161469792369)
✓ build in 45s (ID 161470286428)
✓ qualify-prepare in 22s (ID 161470711415)
* exercise-legs (macos-latest, sdist) (ID 161470711463)
✓ exercise-legs (ubuntu-latest, wheel) in 1m13s (ID 161470711479)
* exercise-legs (macos-latest, wheel) (ID 161470711548)
✓ exercise-legs (ubuntu-latest, sdist) in 53s (ID 161470711556)
- stash in 0s (ID 161470713568)
✓ qualify-ci / prepare in 17s (ID 161470901373)
- qualify-ci / docs-build in 0s (ID 161470903154)
- qualify-ci / release-core-floor-smoke in 0s (ID 161470903540)
* qualify-ci / build-core / build-core (ID 161471169102)
  * Build macro LSP

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0 Release · 52215736176
Triggered via workflow_dispatch about 14 minutes ago

JOBS
✓ identity in 1m7s (ID 161469792369)
✓ build in 45s (ID 161470286428)
✓ qualify-prepare in 22s (ID 161470711415)
* exercise-legs (macos-latest, sdist) (ID 161470711463)
✓ exercise-legs (ubuntu-latest, wheel) in 1m13s (ID 161470711479)
* exercise-legs (macos-latest, wheel) (ID 161470711548)
✓ exercise-legs (ubuntu-latest, sdist) in 53s (ID 161470711556)
- stash in 0s (ID 161470713568)
✓ qualify-ci / prepare in 17s (ID 161470901373)
- qualify-ci / docs-build in 0s (ID 161470903154)
- qualify-ci / release-core-floor-smoke in 0s (ID 161470903540)
✓ qualify-ci / build-core / build-core in 10m19s (ID 161471169102)
* qualify-ci / ace-page-group-isolation (ID 161475305110)
  * Run ACE shared-page isolation lane
* qualify-ci / lint (ID 161475305155)
  * Bootstrap SDD sidecars
* qualify-ci / visual-test (ID 161475305158)
  * Install visual dependencies
* qualify-ci / perf-floors (ID 161475305261)
  * Run slow tests
* qualify-ci / tutorial-tests (ID 161475305327)
  * Run tutorial tests
* qualify-ci / test (3.13) (ID 161475305627)
  * Run tests
* qualify-ci / test (3.14) (ID 161475305629)
  * Run tests
* qualify-ci / test (3.12) (ID 161475305644)
  * Run tests (coverage leg)
- qualify-ci / test-shard in 0s (ID 161475307138)

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / build-core / build-core: .github#5

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0BNgxawAAAABdH+t/drxCToqogai5OfGOTEFYMzExMDAwMTE1MDIxAEVkZ2U=
qualify-ci / build-core / build-core: .github#7

! Failed to restore: Cache service responded with 400
qualify-ci / build-core / build-core: .github#25

Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0 Release · 52215736176
Triggered via workflow_dispatch about 15 minutes ago

JOBS
✓ identity in 1m7s (ID 161469792369)
✓ build in 45s (ID 161470286428)
✓ qualify-prepare in 22s (ID 161470711415)
* exercise-legs (macos-latest, sdist) (ID 161470711463)
✓ exercise-legs (ubuntu-latest, wheel) in 1m13s (ID 161470711479)
* exercise-legs (macos-latest, wheel) (ID 161470711548)
✓ exercise-legs (ubuntu-latest, sdist) in 53s (ID 161470711556)
- stash in 0s (ID 161470713568)
✓ qualify-ci / prepare in 17s (ID 161470901373)
- qualify-ci / docs-build in 0s (ID 161470903154)
- qualify-ci / release-core-floor-smoke in 0s (ID 161470903540)
✓ qualify-ci / build-core / build-core in 10m19s (ID 161471169102)
* qualify-ci / ace-page-group-isolation (ID 161475305110)
  * Run ACE shared-page isolation lane
* qualify-ci / lint (ID 161475305155)
  * Lint
* qualify-ci / visual-test (ID 161475305158)
  * Check TUI screenshots
* qualify-ci / perf-floors (ID 161475305261)
  * Run slow tests
✓ qualify-ci / tutorial-tests in 50s (ID 161475305327)
* qualify-ci / test (3.13) (ID 161475305627)
  * Run tests
* qualify-ci / test (3.14) (ID 161475305629)
  * Run tests
* qualify-ci / test (3.12) (ID 161475305644)
  * Run tests (coverage leg)
- qualify-ci / test-shard in 0s (ID 161475307138)

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / build-core / build-core: .github#5

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0BNgxawAAAABdH+t/drxCToqogai5OfGOTEFYMzExMDAwMTE1MDIxAEVkZ2U=
qualify-ci / build-core / build-core: .github#7

! Failed to restore: Cache service responded with 400
qualify-ci / build-core / build-core: .github#25

Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0 Release · 52215736176
Triggered via workflow_dispatch about 16 minutes ago

JOBS
✓ identity in 1m7s (ID 161469792369)
✓ build in 45s (ID 161470286428)
✓ qualify-prepare in 22s (ID 161470711415)
* exercise-legs (macos-latest, sdist) (ID 161470711463)
✓ exercise-legs (ubuntu-latest, wheel) in 1m13s (ID 161470711479)
* exercise-legs (macos-latest, wheel) (ID 161470711548)
✓ exercise-legs (ubuntu-latest, sdist) in 53s (ID 161470711556)
- stash in 0s (ID 161470713568)
✓ qualify-ci / prepare in 17s (ID 161470901373)
- qualify-ci / docs-build in 0s (ID 161470903154)
- qualify-ci / release-core-floor-smoke in 0s (ID 161470903540)
✓ qualify-ci / build-core / build-core in 10m19s (ID 161471169102)
✓ qualify-ci / ace-page-group-isolation in 1m45s (ID 161475305110)
* qualify-ci / lint (ID 161475305155)
  * Lint
* qualify-ci / visual-test (ID 161475305158)
  * Check TUI screenshots
* qualify-ci / perf-floors (ID 161475305261)
  * Run slow tests
✓ qualify-ci / tutorial-tests in 50s (ID 161475305327)
* qualify-ci / test (3.13) (ID 161475305627)
  * Run tests
* qualify-ci / test (3.14) (ID 161475305629)
  * Run tests
* qualify-ci / test (3.12) (ID 161475305644)
  * Run tests (coverage leg)
- qualify-ci / test-shard in 0s (ID 161475307138)

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / build-core / build-core: .github#5

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0BNgxawAAAABdH+t/drxCToqogai5OfGOTEFYMzExMDAwMTE1MDIxAEVkZ2U=
qualify-ci / build-core / build-core: .github#7

! Failed to restore: Cache service responded with 400
qualify-ci / build-core / build-core: .github#25

Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0 Release · 52215736176
Triggered via workflow_dispatch about 17 minutes ago

JOBS
✓ identity in 1m7s (ID 161469792369)
✓ build in 45s (ID 161470286428)
✓ qualify-prepare in 22s (ID 161470711415)
X exercise-legs (macos-latest, sdist) in 15m2s (ID 161470711463)
✓ exercise-legs (ubuntu-latest, wheel) in 1m13s (ID 161470711479)
X exercise-legs (macos-latest, wheel) in 15m1s (ID 161470711548)
✓ exercise-legs (ubuntu-latest, sdist) in 53s (ID 161470711556)
- stash in 0s (ID 161470713568)
✓ qualify-ci / prepare in 17s (ID 161470901373)
- qualify-ci / docs-build in 0s (ID 161470903154)
- qualify-ci / release-core-floor-smoke in 0s (ID 161470903540)
✓ qualify-ci / build-core / build-core in 10m19s (ID 161471169102)
✓ qualify-ci / ace-page-group-isolation in 1m45s (ID 161475305110)
* qualify-ci / lint (ID 161475305155)
  * Lint
* qualify-ci / visual-test (ID 161475305158)
  * Check TUI screenshots
* qualify-ci / perf-floors (ID 161475305261)
  * Run slow tests
✓ qualify-ci / tutorial-tests in 50s (ID 161475305327)
* qualify-ci / test (3.13) (ID 161475305627)
  * Run tests
* qualify-ci / test (3.14) (ID 161475305629)
  * Run tests
* qualify-ci / test (3.12) (ID 161475305644)
  * Run tests (coverage leg)
- qualify-ci / test-shard in 0s (ID 161475307138)
* exercise (ID 161476662484)
  * Run actions/checkout@v4

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / build-core / build-core: .github#5

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0BNgxawAAAABdH+t/drxCToqogai5OfGOTEFYMzExMDAwMTE1MDIxAEVkZ2U=
qualify-ci / build-core / build-core: .github#7

! Failed to restore: Cache service responded with 400
qualify-ci / build-core / build-core: .github#25

Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0 Release · 52215736176
Triggered via workflow_dispatch about 18 minutes ago

JOBS
✓ identity in 1m7s (ID 161469792369)
✓ build in 45s (ID 161470286428)
✓ qualify-prepare in 22s (ID 161470711415)
X exercise-legs (macos-latest, sdist) in 15m2s (ID 161470711463)
✓ exercise-legs (ubuntu-latest, wheel) in 1m13s (ID 161470711479)
X exercise-legs (macos-latest, wheel) in 15m1s (ID 161470711548)
✓ exercise-legs (ubuntu-latest, sdist) in 53s (ID 161470711556)
- stash in 0s (ID 161470713568)
✓ qualify-ci / prepare in 17s (ID 161470901373)
- qualify-ci / docs-build in 0s (ID 161470903154)
- qualify-ci / release-core-floor-smoke in 0s (ID 161470903540)
✓ qualify-ci / build-core / build-core in 10m19s (ID 161471169102)
✓ qualify-ci / ace-page-group-isolation in 1m45s (ID 161475305110)
* qualify-ci / lint (ID 161475305155)
  * Validate committed plans
* qualify-ci / visual-test (ID 161475305158)
  * Check TUI screenshots
* qualify-ci / perf-floors (ID 161475305261)
  * Run slow tests
✓ qualify-ci / tutorial-tests in 50s (ID 161475305327)
* qualify-ci / test (3.13) (ID 161475305627)
  * Run tests
* qualify-ci / test (3.14) (ID 161475305629)
  * Run tests
* qualify-ci / test (3.12) (ID 161475305644)
  * Run tests (coverage leg)
- qualify-ci / test-shard in 0s (ID 161475307138)
X exercise in 24s (ID 161476662484)
  X Merge the legs into one exercise observation

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / build-core / build-core: .github#5

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0BNgxawAAAABdH+t/drxCToqogai5OfGOTEFYMzExMDAwMTE1MDIxAEVkZ2U=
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

* release/v0.20.0 Release · 52215736176
Triggered via workflow_dispatch about 19 minutes ago

JOBS
✓ identity in 1m7s (ID 161469792369)
✓ build in 45s (ID 161470286428)
✓ qualify-prepare in 22s (ID 161470711415)
X exercise-legs (macos-latest, sdist) in 15m2s (ID 161470711463)
✓ exercise-legs (ubuntu-latest, wheel) in 1m13s (ID 161470711479)
X exercise-legs (macos-latest, wheel) in 15m1s (ID 161470711548)
✓ exercise-legs (ubuntu-latest, sdist) in 53s (ID 161470711556)
- stash in 0s (ID 161470713568)
✓ qualify-ci / prepare in 17s (ID 161470901373)
- qualify-ci / docs-build in 0s (ID 161470903154)
- qualify-ci / release-core-floor-smoke in 0s (ID 161470903540)
✓ qualify-ci / build-core / build-core in 10m19s (ID 161471169102)
✓ qualify-ci / ace-page-group-isolation in 1m45s (ID 161475305110)
✓ qualify-ci / lint in 5m6s (ID 161475305155)
* qualify-ci / visual-test (ID 161475305158)
  * Check TUI screenshots
* qualify-ci / perf-floors (ID 161475305261)
  * Run slow tests
✓ qualify-ci / tutorial-tests in 50s (ID 161475305327)
* qualify-ci / test (3.13) (ID 161475305627)
  * Run tests
* qualify-ci / test (3.14) (ID 161475305629)
  * Run tests
* qualify-ci / test (3.12) (ID 161475305644)
  * Run tests (coverage leg)
- qualify-ci / test-shard in 0s (ID 161475307138)
X exercise in 24s (ID 161476662484)
  X Merge the legs into one exercise observation

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / build-core / build-core: .github#5

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0BNgxawAAAABdH+t/drxCToqogai5OfGOTEFYMzExMDAwMTE1MDIxAEVkZ2U=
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

* release/v0.20.0 Release · 52215736176
Triggered via workflow_dispatch about 20 minutes ago

JOBS
✓ identity in 1m7s (ID 161469792369)
✓ build in 45s (ID 161470286428)
✓ qualify-prepare in 22s (ID 161470711415)
X exercise-legs (macos-latest, sdist) in 15m2s (ID 161470711463)
✓ exercise-legs (ubuntu-latest, wheel) in 1m13s (ID 161470711479)
X exercise-legs (macos-latest, wheel) in 15m1s (ID 161470711548)
✓ exercise-legs (ubuntu-latest, sdist) in 53s (ID 161470711556)
- stash in 0s (ID 161470713568)
✓ qualify-ci / prepare in 17s (ID 161470901373)
- qualify-ci / docs-build in 0s (ID 161470903154)
- qualify-ci / release-core-floor-smoke in 0s (ID 161470903540)
✓ qualify-ci / build-core / build-core in 10m19s (ID 161471169102)
✓ qualify-ci / ace-page-group-isolation in 1m45s (ID 161475305110)
✓ qualify-ci / lint in 5m6s (ID 161475305155)
* qualify-ci / visual-test (ID 161475305158)
  * Check TUI screenshots
* qualify-ci / perf-floors (ID 161475305261)
  * Run slow tests
✓ qualify-ci / tutorial-tests in 50s (ID 161475305327)
* qualify-ci / test (3.13) (ID 161475305627)
  * Run tests
* qualify-ci / test (3.14) (ID 161475305629)
  * Run tests
* qualify-ci / test (3.12) (ID 161475305644)
  * Run tests (coverage leg)
- qualify-ci / test-shard in 0s (ID 161475307138)
X exercise in 24s (ID 161476662484)
  X Merge the legs into one exercise observation

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / build-core / build-core: .github#5

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0BNgxawAAAABdH+t/drxCToqogai5OfGOTEFYMzExMDAwMTE1MDIxAEVkZ2U=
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

* release/v0.20.0 Release · 52215736176
Triggered via workflow_dispatch about 21 minutes ago

JOBS
✓ identity in 1m7s (ID 161469792369)
✓ build in 45s (ID 161470286428)
✓ qualify-prepare in 22s (ID 161470711415)
X exercise-legs (macos-latest, sdist) in 15m2s (ID 161470711463)
✓ exercise-legs (ubuntu-latest, wheel) in 1m13s (ID 161470711479)
X exercise-legs (macos-latest, wheel) in 15m1s (ID 161470711548)
✓ exercise-legs (ubuntu-latest, sdist) in 53s (ID 161470711556)
- stash in 0s (ID 161470713568)
✓ qualify-ci / prepare in 17s (ID 161470901373)
- qualify-ci / docs-build in 0s (ID 161470903154)
- qualify-ci / release-core-floor-smoke in 0s (ID 161470903540)
✓ qualify-ci / build-core / build-core in 10m19s (ID 161471169102)
✓ qualify-ci / ace-page-group-isolation in 1m45s (ID 161475305110)
✓ qualify-ci / lint in 5m6s (ID 161475305155)
* qualify-ci / visual-test (ID 161475305158)
  * Check TUI screenshots
* qualify-ci / perf-floors (ID 161475305261)
  * Run slow tests
✓ qualify-ci / tutorial-tests in 50s (ID 161475305327)
* qualify-ci / test (3.13) (ID 161475305627)
  * Run tests
* qualify-ci / test (3.14) (ID 161475305629)
  * Run tests
* qualify-ci / test (3.12) (ID 161475305644)
  * Run tests (coverage leg)
- qualify-ci / test-shard in 0s (ID 161475307138)
X exercise in 24s (ID 161476662484)
  X Merge the legs into one exercise observation

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / build-core / build-core: .github#5

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0BNgxawAAAABdH+t/drxCToqogai5OfGOTEFYMzExMDAwMTE1MDIxAEVkZ2U=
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

* release/v0.20.0 Release · 52215736176
Triggered via workflow_dispatch about 22 minutes ago

JOBS
✓ identity in 1m7s (ID 161469792369)
✓ build in 45s (ID 161470286428)
✓ qualify-prepare in 22s (ID 161470711415)
X exercise-legs (macos-latest, sdist) in 15m2s (ID 161470711463)
✓ exercise-legs (ubuntu-latest, wheel) in 1m13s (ID 161470711479)
X exercise-legs (macos-latest, wheel) in 15m1s (ID 161470711548)
✓ exercise-legs (ubuntu-latest, sdist) in 53s (ID 161470711556)
- stash in 0s (ID 161470713568)
✓ qualify-ci / prepare in 17s (ID 161470901373)
- qualify-ci / docs-build in 0s (ID 161470903154)
- qualify-ci / release-core-floor-smoke in 0s (ID 161470903540)
✓ qualify-ci / build-core / build-core in 10m19s (ID 161471169102)
✓ qualify-ci / ace-page-group-isolation in 1m45s (ID 161475305110)
✓ qualify-ci / lint in 5m6s (ID 161475305155)
* qualify-ci / visual-test (ID 161475305158)
  * Check TUI screenshots
* qualify-ci / perf-floors (ID 161475305261)
  * Run view-hints regression floor
✓ qualify-ci / tutorial-tests in 50s (ID 161475305327)
* qualify-ci / test (3.13) (ID 161475305627)
  * Run tests
* qualify-ci / test (3.14) (ID 161475305629)
  * Run tests
* qualify-ci / test (3.12) (ID 161475305644)
  * Run tests (coverage leg)
- qualify-ci / test-shard in 0s (ID 161475307138)
X exercise in 24s (ID 161476662484)
  X Merge the legs into one exercise observation

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / build-core / build-core: .github#5

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0BNgxawAAAABdH+t/drxCToqogai5OfGOTEFYMzExMDAwMTE1MDIxAEVkZ2U=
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

* release/v0.20.0 Release · 52215736176
Triggered via workflow_dispatch about 23 minutes ago

JOBS
✓ identity in 1m7s (ID 161469792369)
✓ build in 45s (ID 161470286428)
✓ qualify-prepare in 22s (ID 161470711415)
X exercise-legs (macos-latest, sdist) in 15m2s (ID 161470711463)
✓ exercise-legs (ubuntu-latest, wheel) in 1m13s (ID 161470711479)
X exercise-legs (macos-latest, wheel) in 15m1s (ID 161470711548)
✓ exercise-legs (ubuntu-latest, sdist) in 53s (ID 161470711556)
- stash in 0s (ID 161470713568)
✓ qualify-ci / prepare in 17s (ID 161470901373)
- qualify-ci / docs-build in 0s (ID 161470903154)
- qualify-ci / release-core-floor-smoke in 0s (ID 161470903540)
✓ qualify-ci / build-core / build-core in 10m19s (ID 161471169102)
✓ qualify-ci / ace-page-group-isolation in 1m45s (ID 161475305110)
✓ qualify-ci / lint in 5m6s (ID 161475305155)
* qualify-ci / visual-test (ID 161475305158)
  * Check TUI screenshots
* qualify-ci / perf-floors (ID 161475305261)
  * Run bead history-independence gate (1x+4x)
✓ qualify-ci / tutorial-tests in 50s (ID 161475305327)
* qualify-ci / test (3.13) (ID 161475305627)
  * Run tests
* qualify-ci / test (3.14) (ID 161475305629)
  * Run tests
* qualify-ci / test (3.12) (ID 161475305644)
  * Run tests (coverage leg)
- qualify-ci / test-shard in 0s (ID 161475307138)
X exercise in 24s (ID 161476662484)
  X Merge the legs into one exercise observation

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / build-core / build-core: .github#5

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0BNgxawAAAABdH+t/drxCToqogai5OfGOTEFYMzExMDAwMTE1MDIxAEVkZ2U=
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

* release/v0.20.0 Release · 52215736176
Triggered via workflow_dispatch about 25 minutes ago

JOBS
✓ identity in 1m7s (ID 161469792369)
✓ build in 45s (ID 161470286428)
✓ qualify-prepare in 22s (ID 161470711415)
X exercise-legs (macos-latest, sdist) in 15m2s (ID 161470711463)
✓ exercise-legs (ubuntu-latest, wheel) in 1m13s (ID 161470711479)
X exercise-legs (macos-latest, wheel) in 15m1s (ID 161470711548)
✓ exercise-legs (ubuntu-latest, sdist) in 53s (ID 161470711556)
- stash in 0s (ID 161470713568)
✓ qualify-ci / prepare in 17s (ID 161470901373)
- qualify-ci / docs-build in 0s (ID 161470903154)
- qualify-ci / release-core-floor-smoke in 0s (ID 161470903540)
✓ qualify-ci / build-core / build-core in 10m19s (ID 161471169102)
✓ qualify-ci / ace-page-group-isolation in 1m45s (ID 161475305110)
✓ qualify-ci / lint in 5m6s (ID 161475305155)
* qualify-ci / visual-test (ID 161475305158)
  * Check TUI screenshots
✓ qualify-ci / perf-floors in 10m29s (ID 161475305261)
✓ qualify-ci / tutorial-tests in 50s (ID 161475305327)
* qualify-ci / test (3.13) (ID 161475305627)
  * Run tests
* qualify-ci / test (3.14) (ID 161475305629)
  * Run tests
* qualify-ci / test (3.12) (ID 161475305644)
  * Run tests (coverage leg)
- qualify-ci / test-shard in 0s (ID 161475307138)
X exercise in 24s (ID 161476662484)
  X Merge the legs into one exercise observation

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / build-core / build-core: .github#5

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0BNgxawAAAABdH+t/drxCToqogai5OfGOTEFYMzExMDAwMTE1MDIxAEVkZ2U=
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

* release/v0.20.0 Release · 52215736176
Triggered via workflow_dispatch about 26 minutes ago

JOBS
✓ identity in 1m7s (ID 161469792369)
✓ build in 45s (ID 161470286428)
✓ qualify-prepare in 22s (ID 161470711415)
X exercise-legs (macos-latest, sdist) in 15m2s (ID 161470711463)
✓ exercise-legs (ubuntu-latest, wheel) in 1m13s (ID 161470711479)
X exercise-legs (macos-latest, wheel) in 15m1s (ID 161470711548)
✓ exercise-legs (ubuntu-latest, sdist) in 53s (ID 161470711556)
- stash in 0s (ID 161470713568)
✓ qualify-ci / prepare in 17s (ID 161470901373)
- qualify-ci / docs-build in 0s (ID 161470903154)
- qualify-ci / release-core-floor-smoke in 0s (ID 161470903540)
✓ qualify-ci / build-core / build-core in 10m19s (ID 161471169102)
✓ qualify-ci / ace-page-group-isolation in 1m45s (ID 161475305110)
✓ qualify-ci / lint in 5m6s (ID 161475305155)
* qualify-ci / visual-test (ID 161475305158)
  * Check TUI screenshots
✓ qualify-ci / perf-floors in 10m29s (ID 161475305261)
✓ qualify-ci / tutorial-tests in 50s (ID 161475305327)
* qualify-ci / test (3.13) (ID 161475305627)
  * Run tests
* qualify-ci / test (3.14) (ID 161475305629)
  * Run tests
* qualify-ci / test (3.12) (ID 161475305644)
  * Run tests (coverage leg)
- qualify-ci / test-shard in 0s (ID 161475307138)
X exercise in 24s (ID 161476662484)
  X Merge the legs into one exercise observation

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / build-core / build-core: .github#5

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0BNgxawAAAABdH+t/drxCToqogai5OfGOTEFYMzExMDAwMTE1MDIxAEVkZ2U=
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

* release/v0.20.0 Release · 52215736176
Triggered via workflow_dispatch about 27 minutes ago

JOBS
✓ identity in 1m7s (ID 161469792369)
✓ build in 45s (ID 161470286428)
✓ qualify-prepare in 22s (ID 161470711415)
X exercise-legs (macos-latest, sdist) in 15m2s (ID 161470711463)
✓ exercise-legs (ubuntu-latest, wheel) in 1m13s (ID 161470711479)
X exercise-legs (macos-latest, wheel) in 15m1s (ID 161470711548)
✓ exercise-legs (ubuntu-latest, sdist) in 53s (ID 161470711556)
- stash in 0s (ID 161470713568)
✓ qualify-ci / prepare in 17s (ID 161470901373)
- qualify-ci / docs-build in 0s (ID 161470903154)
- qualify-ci / release-core-floor-smoke in 0s (ID 161470903540)
✓ qualify-ci / build-core / build-core in 10m19s (ID 161471169102)
✓ qualify-ci / ace-page-group-isolation in 1m45s (ID 161475305110)
✓ qualify-ci / lint in 5m6s (ID 161475305155)
* qualify-ci / visual-test (ID 161475305158)
  * Check TUI screenshots
✓ qualify-ci / perf-floors in 10m29s (ID 161475305261)
✓ qualify-ci / tutorial-tests in 50s (ID 161475305327)
* qualify-ci / test (3.13) (ID 161475305627)
  * Run tests
* qualify-ci / test (3.14) (ID 161475305629)
  * Run tests
* qualify-ci / test (3.12) (ID 161475305644)
  * Run tests (coverage leg)
- qualify-ci / test-shard in 0s (ID 161475307138)
X exercise in 24s (ID 161476662484)
  X Merge the legs into one exercise observation

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / build-core / build-core: .github#5

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0BNgxawAAAABdH+t/drxCToqogai5OfGOTEFYMzExMDAwMTE1MDIxAEVkZ2U=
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

* release/v0.20.0 Release · 52215736176
Triggered via workflow_dispatch about 28 minutes ago

JOBS
✓ identity in 1m7s (ID 161469792369)
✓ build in 45s (ID 161470286428)
✓ qualify-prepare in 22s (ID 161470711415)
X exercise-legs (macos-latest, sdist) in 15m2s (ID 161470711463)
✓ exercise-legs (ubuntu-latest, wheel) in 1m13s (ID 161470711479)
X exercise-legs (macos-latest, wheel) in 15m1s (ID 161470711548)
✓ exercise-legs (ubuntu-latest, sdist) in 53s (ID 161470711556)
- stash in 0s (ID 161470713568)
✓ qualify-ci / prepare in 17s (ID 161470901373)
- qualify-ci / docs-build in 0s (ID 161470903154)
- qualify-ci / release-core-floor-smoke in 0s (ID 161470903540)
✓ qualify-ci / build-core / build-core in 10m19s (ID 161471169102)
✓ qualify-ci / ace-page-group-isolation in 1m45s (ID 161475305110)
✓ qualify-ci / lint in 5m6s (ID 161475305155)
* qualify-ci / visual-test (ID 161475305158)
  * Check TUI screenshots
✓ qualify-ci / perf-floors in 10m29s (ID 161475305261)
✓ qualify-ci / tutorial-tests in 50s (ID 161475305327)
* qualify-ci / test (3.13) (ID 161475305627)
  * Run tests
* qualify-ci / test (3.14) (ID 161475305629)
  * Run tests
* qualify-ci / test (3.12) (ID 161475305644)
  * Run tests (coverage leg)
- qualify-ci / test-shard in 0s (ID 161475307138)
X exercise in 24s (ID 161476662484)
  X Merge the legs into one exercise observation

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / build-core / build-core: .github#5

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0BNgxawAAAABdH+t/drxCToqogai5OfGOTEFYMzExMDAwMTE1MDIxAEVkZ2U=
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

* release/v0.20.0 Release · 52215736176
Triggered via workflow_dispatch about 29 minutes ago

JOBS
✓ identity in 1m7s (ID 161469792369)
✓ build in 45s (ID 161470286428)
✓ qualify-prepare in 22s (ID 161470711415)
X exercise-legs (macos-latest, sdist) in 15m2s (ID 161470711463)
✓ exercise-legs (ubuntu-latest, wheel) in 1m13s (ID 161470711479)
X exercise-legs (macos-latest, wheel) in 15m1s (ID 161470711548)
✓ exercise-legs (ubuntu-latest, sdist) in 53s (ID 161470711556)
- stash in 0s (ID 161470713568)
✓ qualify-ci / prepare in 17s (ID 161470901373)
- qualify-ci / docs-build in 0s (ID 161470903154)
- qualify-ci / release-core-floor-smoke in 0s (ID 161470903540)
✓ qualify-ci / build-core / build-core in 10m19s (ID 161471169102)
✓ qualify-ci / ace-page-group-isolation in 1m45s (ID 161475305110)
✓ qualify-ci / lint in 5m6s (ID 161475305155)
* qualify-ci / visual-test (ID 161475305158)
  * Check TUI screenshots
✓ qualify-ci / perf-floors in 10m29s (ID 161475305261)
✓ qualify-ci / tutorial-tests in 50s (ID 161475305327)
* qualify-ci / test (3.13) (ID 161475305627)
  * Run tests
* qualify-ci / test (3.14) (ID 161475305629)
  * Run tests
* qualify-ci / test (3.12) (ID 161475305644)
  * Run tests (coverage leg)
- qualify-ci / test-shard in 0s (ID 161475307138)
X exercise in 24s (ID 161476662484)
  X Merge the legs into one exercise observation

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / build-core / build-core: .github#5

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0BNgxawAAAABdH+t/drxCToqogai5OfGOTEFYMzExMDAwMTE1MDIxAEVkZ2U=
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

* release/v0.20.0 Release · 52215736176
Triggered via workflow_dispatch about 30 minutes ago

JOBS
✓ identity in 1m7s (ID 161469792369)
✓ build in 45s (ID 161470286428)
✓ qualify-prepare in 22s (ID 161470711415)
X exercise-legs (macos-latest, sdist) in 15m2s (ID 161470711463)
✓ exercise-legs (ubuntu-latest, wheel) in 1m13s (ID 161470711479)
X exercise-legs (macos-latest, wheel) in 15m1s (ID 161470711548)
✓ exercise-legs (ubuntu-latest, sdist) in 53s (ID 161470711556)
- stash in 0s (ID 161470713568)
✓ qualify-ci / prepare in 17s (ID 161470901373)
- qualify-ci / docs-build in 0s (ID 161470903154)
- qualify-ci / release-core-floor-smoke in 0s (ID 161470903540)
✓ qualify-ci / build-core / build-core in 10m19s (ID 161471169102)
✓ qualify-ci / ace-page-group-isolation in 1m45s (ID 161475305110)
✓ qualify-ci / lint in 5m6s (ID 161475305155)
* qualify-ci / visual-test (ID 161475305158)
  * Check TUI screenshots
✓ qualify-ci / perf-floors in 10m29s (ID 161475305261)
✓ qualify-ci / tutorial-tests in 50s (ID 161475305327)
* qualify-ci / test (3.13) (ID 161475305627)
  * Run tests
* qualify-ci / test (3.14) (ID 161475305629)
  * Run tests
* qualify-ci / test (3.12) (ID 161475305644)
  * Run tests (coverage leg)
- qualify-ci / test-shard in 0s (ID 161475307138)
X exercise in 24s (ID 161476662484)
  X Merge the legs into one exercise observation

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / build-core / build-core: .github#5

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0BNgxawAAAABdH+t/drxCToqogai5OfGOTEFYMzExMDAwMTE1MDIxAEVkZ2U=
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

* release/v0.20.0 Release · 52215736176
Triggered via workflow_dispatch about 31 minutes ago

JOBS
✓ identity in 1m7s (ID 161469792369)
✓ build in 45s (ID 161470286428)
✓ qualify-prepare in 22s (ID 161470711415)
X exercise-legs (macos-latest, sdist) in 15m2s (ID 161470711463)
✓ exercise-legs (ubuntu-latest, wheel) in 1m13s (ID 161470711479)
X exercise-legs (macos-latest, wheel) in 15m1s (ID 161470711548)
✓ exercise-legs (ubuntu-latest, sdist) in 53s (ID 161470711556)
- stash in 0s (ID 161470713568)
✓ qualify-ci / prepare in 17s (ID 161470901373)
- qualify-ci / docs-build in 0s (ID 161470903154)
- qualify-ci / release-core-floor-smoke in 0s (ID 161470903540)
✓ qualify-ci / build-core / build-core in 10m19s (ID 161471169102)
✓ qualify-ci / ace-page-group-isolation in 1m45s (ID 161475305110)
✓ qualify-ci / lint in 5m6s (ID 161475305155)
* qualify-ci / visual-test (ID 161475305158)
  * Check TUI screenshots
✓ qualify-ci / perf-floors in 10m29s (ID 161475305261)
✓ qualify-ci / tutorial-tests in 50s (ID 161475305327)
* qualify-ci / test (3.13) (ID 161475305627)
  * Run tests
* qualify-ci / test (3.14) (ID 161475305629)
  * Run tests
* qualify-ci / test (3.12) (ID 161475305644)
  * Run tests (coverage leg)
- qualify-ci / test-shard in 0s (ID 161475307138)
X exercise in 24s (ID 161476662484)
  X Merge the legs into one exercise observation

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / build-core / build-core: .github#5

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0BNgxawAAAABdH+t/drxCToqogai5OfGOTEFYMzExMDAwMTE1MDIxAEVkZ2U=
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

* release/v0.20.0 Release · 52215736176
Triggered via workflow_dispatch about 32 minutes ago

JOBS
✓ identity in 1m7s (ID 161469792369)
✓ build in 45s (ID 161470286428)
✓ qualify-prepare in 22s (ID 161470711415)
X exercise-legs (macos-latest, sdist) in 15m2s (ID 161470711463)
✓ exercise-legs (ubuntu-latest, wheel) in 1m13s (ID 161470711479)
X exercise-legs (macos-latest, wheel) in 15m1s (ID 161470711548)
✓ exercise-legs (ubuntu-latest, sdist) in 53s (ID 161470711556)
- stash in 0s (ID 161470713568)
✓ qualify-ci / prepare in 17s (ID 161470901373)
- qualify-ci / docs-build in 0s (ID 161470903154)
- qualify-ci / release-core-floor-smoke in 0s (ID 161470903540)
✓ qualify-ci / build-core / build-core in 10m19s (ID 161471169102)
✓ qualify-ci / ace-page-group-isolation in 1m45s (ID 161475305110)
✓ qualify-ci / lint in 5m6s (ID 161475305155)
* qualify-ci / visual-test (ID 161475305158)
  * Check TUI screenshots
✓ qualify-ci / perf-floors in 10m29s (ID 161475305261)
✓ qualify-ci / tutorial-tests in 50s (ID 161475305327)
* qualify-ci / test (3.13) (ID 161475305627)
  * Run tests
* qualify-ci / test (3.14) (ID 161475305629)
  * Run tests
* qualify-ci / test (3.12) (ID 161475305644)
  * Run tests (coverage leg)
- qualify-ci / test-shard in 0s (ID 161475307138)
X exercise in 24s (ID 161476662484)
  X Merge the legs into one exercise observation

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / build-core / build-core: .github#5

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0BNgxawAAAABdH+t/drxCToqogai5OfGOTEFYMzExMDAwMTE1MDIxAEVkZ2U=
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

* release/v0.20.0 Release · 52215736176
Triggered via workflow_dispatch about 33 minutes ago

JOBS
✓ identity in 1m7s (ID 161469792369)
✓ build in 45s (ID 161470286428)
✓ qualify-prepare in 22s (ID 161470711415)
X exercise-legs (macos-latest, sdist) in 15m2s (ID 161470711463)
✓ exercise-legs (ubuntu-latest, wheel) in 1m13s (ID 161470711479)
X exercise-legs (macos-latest, wheel) in 15m1s (ID 161470711548)
✓ exercise-legs (ubuntu-latest, sdist) in 53s (ID 161470711556)
- stash in 0s (ID 161470713568)
✓ qualify-ci / prepare in 17s (ID 161470901373)
- qualify-ci / docs-build in 0s (ID 161470903154)
- qualify-ci / release-core-floor-smoke in 0s (ID 161470903540)
✓ qualify-ci / build-core / build-core in 10m19s (ID 161471169102)
✓ qualify-ci / ace-page-group-isolation in 1m45s (ID 161475305110)
✓ qualify-ci / lint in 5m6s (ID 161475305155)
* qualify-ci / visual-test (ID 161475305158)
  * Check TUI screenshots
✓ qualify-ci / perf-floors in 10m29s (ID 161475305261)
✓ qualify-ci / tutorial-tests in 50s (ID 161475305327)
* qualify-ci / test (3.13) (ID 161475305627)
  * Run tests
* qualify-ci / test (3.14) (ID 161475305629)
  * Run tests
* qualify-ci / test (3.12) (ID 161475305644)
  * Run tests (coverage leg)
- qualify-ci / test-shard in 0s (ID 161475307138)
X exercise in 24s (ID 161476662484)
  X Merge the legs into one exercise observation

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / build-core / build-core: .github#5

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0BNgxawAAAABdH+t/drxCToqogai5OfGOTEFYMzExMDAwMTE1MDIxAEVkZ2U=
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

* release/v0.20.0 Release · 52215736176
Triggered via workflow_dispatch about 34 minutes ago

JOBS
✓ identity in 1m7s (ID 161469792369)
✓ build in 45s (ID 161470286428)
✓ qualify-prepare in 22s (ID 161470711415)
X exercise-legs (macos-latest, sdist) in 15m2s (ID 161470711463)
✓ exercise-legs (ubuntu-latest, wheel) in 1m13s (ID 161470711479)
X exercise-legs (macos-latest, wheel) in 15m1s (ID 161470711548)
✓ exercise-legs (ubuntu-latest, sdist) in 53s (ID 161470711556)
- stash in 0s (ID 161470713568)
✓ qualify-ci / prepare in 17s (ID 161470901373)
- qualify-ci / docs-build in 0s (ID 161470903154)
- qualify-ci / release-core-floor-smoke in 0s (ID 161470903540)
✓ qualify-ci / build-core / build-core in 10m19s (ID 161471169102)
✓ qualify-ci / ace-page-group-isolation in 1m45s (ID 161475305110)
✓ qualify-ci / lint in 5m6s (ID 161475305155)
* qualify-ci / visual-test (ID 161475305158)
  * Check TUI screenshots
✓ qualify-ci / perf-floors in 10m29s (ID 161475305261)
✓ qualify-ci / tutorial-tests in 50s (ID 161475305327)
* qualify-ci / test (3.13) (ID 161475305627)
  * Run tests
* qualify-ci / test (3.14) (ID 161475305629)
  * Run tests
* qualify-ci / test (3.12) (ID 161475305644)
  * Run tests (coverage leg)
- qualify-ci / test-shard in 0s (ID 161475307138)
X exercise in 24s (ID 161476662484)
  X Merge the legs into one exercise observation

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / build-core / build-core: .github#5

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0BNgxawAAAABdH+t/drxCToqogai5OfGOTEFYMzExMDAwMTE1MDIxAEVkZ2U=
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

* release/v0.20.0 Release · 52215736176
Triggered via workflow_dispatch about 35 minutes ago

JOBS
✓ identity in 1m7s (ID 161469792369)
✓ build in 45s (ID 161470286428)
✓ qualify-prepare in 22s (ID 161470711415)
X exercise-legs (macos-latest, sdist) in 15m2s (ID 161470711463)
✓ exercise-legs (ubuntu-latest, wheel) in 1m13s (ID 161470711479)
X exercise-legs (macos-latest, wheel) in 15m1s (ID 161470711548)
✓ exercise-legs (ubuntu-latest, sdist) in 53s (ID 161470711556)
- stash in 0s (ID 161470713568)
✓ qualify-ci / prepare in 17s (ID 161470901373)
- qualify-ci / docs-build in 0s (ID 161470903154)
- qualify-ci / release-core-floor-smoke in 0s (ID 161470903540)
✓ qualify-ci / build-core / build-core in 10m19s (ID 161471169102)
✓ qualify-ci / ace-page-group-isolation in 1m45s (ID 161475305110)
✓ qualify-ci / lint in 5m6s (ID 161475305155)
* qualify-ci / visual-test (ID 161475305158)
  * Check TUI screenshots
✓ qualify-ci / perf-floors in 10m29s (ID 161475305261)
✓ qualify-ci / tutorial-tests in 50s (ID 161475305327)
* qualify-ci / test (3.13) (ID 161475305627)
  * Run tests
* qualify-ci / test (3.14) (ID 161475305629)
  * Run tests
* qualify-ci / test (3.12) (ID 161475305644)
  * Run tests (coverage leg)
- qualify-ci / test-shard in 0s (ID 161475307138)
X exercise in 24s (ID 161476662484)
  X Merge the legs into one exercise observation

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / build-core / build-core: .github#5

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0BNgxawAAAABdH+t/drxCToqogai5OfGOTEFYMzExMDAwMTE1MDIxAEVkZ2U=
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

* release/v0.20.0 Release · 52215736176
Triggered via workflow_dispatch about 36 minutes ago

JOBS
✓ identity in 1m7s (ID 161469792369)
✓ build in 45s (ID 161470286428)
✓ qualify-prepare in 22s (ID 161470711415)
X exercise-legs (macos-latest, sdist) in 15m2s (ID 161470711463)
✓ exercise-legs (ubuntu-latest, wheel) in 1m13s (ID 161470711479)
X exercise-legs (macos-latest, wheel) in 15m1s (ID 161470711548)
✓ exercise-legs (ubuntu-latest, sdist) in 53s (ID 161470711556)
- stash in 0s (ID 161470713568)
✓ qualify-ci / prepare in 17s (ID 161470901373)
- qualify-ci / docs-build in 0s (ID 161470903154)
- qualify-ci / release-core-floor-smoke in 0s (ID 161470903540)
✓ qualify-ci / build-core / build-core in 10m19s (ID 161471169102)
✓ qualify-ci / ace-page-group-isolation in 1m45s (ID 161475305110)
✓ qualify-ci / lint in 5m6s (ID 161475305155)
* qualify-ci / visual-test (ID 161475305158)
  * Check TUI screenshots
✓ qualify-ci / perf-floors in 10m29s (ID 161475305261)
✓ qualify-ci / tutorial-tests in 50s (ID 161475305327)
* qualify-ci / test (3.13) (ID 161475305627)
  * Run tests
* qualify-ci / test (3.14) (ID 161475305629)
  * Run tests
* qualify-ci / test (3.12) (ID 161475305644)
  * Run tests (coverage leg)
- qualify-ci / test-shard in 0s (ID 161475307138)
X exercise in 24s (ID 161476662484)
  X Merge the legs into one exercise observation

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / build-core / build-core: .github#5

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0BNgxawAAAABdH+t/drxCToqogai5OfGOTEFYMzExMDAwMTE1MDIxAEVkZ2U=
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

* release/v0.20.0 Release · 52215736176
Triggered via workflow_dispatch about 37 minutes ago

JOBS
✓ identity in 1m7s (ID 161469792369)
✓ build in 45s (ID 161470286428)
✓ qualify-prepare in 22s (ID 161470711415)
X exercise-legs (macos-latest, sdist) in 15m2s (ID 161470711463)
✓ exercise-legs (ubuntu-latest, wheel) in 1m13s (ID 161470711479)
X exercise-legs (macos-latest, wheel) in 15m1s (ID 161470711548)
✓ exercise-legs (ubuntu-latest, sdist) in 53s (ID 161470711556)
- stash in 0s (ID 161470713568)
✓ qualify-ci / prepare in 17s (ID 161470901373)
- qualify-ci / docs-build in 0s (ID 161470903154)
- qualify-ci / release-core-floor-smoke in 0s (ID 161470903540)
✓ qualify-ci / build-core / build-core in 10m19s (ID 161471169102)
✓ qualify-ci / ace-page-group-isolation in 1m45s (ID 161475305110)
✓ qualify-ci / lint in 5m6s (ID 161475305155)
* qualify-ci / visual-test (ID 161475305158)
  * Check TUI screenshots
✓ qualify-ci / perf-floors in 10m29s (ID 161475305261)
✓ qualify-ci / tutorial-tests in 50s (ID 161475305327)
* qualify-ci / test (3.13) (ID 161475305627)
  * Run tests
* qualify-ci / test (3.14) (ID 161475305629)
  * Run tests
* qualify-ci / test (3.12) (ID 161475305644)
  * Run tests (coverage leg)
- qualify-ci / test-shard in 0s (ID 161475307138)
X exercise in 24s (ID 161476662484)
  X Merge the legs into one exercise observation

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / build-core / build-core: .github#5

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0BNgxawAAAABdH+t/drxCToqogai5OfGOTEFYMzExMDAwMTE1MDIxAEVkZ2U=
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

* release/v0.20.0 Release · 52215736176
Triggered via workflow_dispatch about 38 minutes ago

JOBS
✓ identity in 1m7s (ID 161469792369)
✓ build in 45s (ID 161470286428)
✓ qualify-prepare in 22s (ID 161470711415)
X exercise-legs (macos-latest, sdist) in 15m2s (ID 161470711463)
✓ exercise-legs (ubuntu-latest, wheel) in 1m13s (ID 161470711479)
X exercise-legs (macos-latest, wheel) in 15m1s (ID 161470711548)
✓ exercise-legs (ubuntu-latest, sdist) in 53s (ID 161470711556)
- stash in 0s (ID 161470713568)
✓ qualify-ci / prepare in 17s (ID 161470901373)
- qualify-ci / docs-build in 0s (ID 161470903154)
- qualify-ci / release-core-floor-smoke in 0s (ID 161470903540)
✓ qualify-ci / build-core / build-core in 10m19s (ID 161471169102)
✓ qualify-ci / ace-page-group-isolation in 1m45s (ID 161475305110)
✓ qualify-ci / lint in 5m6s (ID 161475305155)
* qualify-ci / visual-test (ID 161475305158)
  * Check TUI screenshots
✓ qualify-ci / perf-floors in 10m29s (ID 161475305261)
✓ qualify-ci / tutorial-tests in 50s (ID 161475305327)
* qualify-ci / test (3.13) (ID 161475305627)
  * Run tests
* qualify-ci / test (3.14) (ID 161475305629)
  * Run tests
* qualify-ci / test (3.12) (ID 161475305644)
  * Run tests (coverage leg)
- qualify-ci / test-shard in 0s (ID 161475307138)
X exercise in 24s (ID 161476662484)
  X Merge the legs into one exercise observation

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / build-core / build-core: .github#5

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0BNgxawAAAABdH+t/drxCToqogai5OfGOTEFYMzExMDAwMTE1MDIxAEVkZ2U=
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

* release/v0.20.0 Release · 52215736176
Triggered via workflow_dispatch about 39 minutes ago

JOBS
✓ identity in 1m7s (ID 161469792369)
✓ build in 45s (ID 161470286428)
✓ qualify-prepare in 22s (ID 161470711415)
X exercise-legs (macos-latest, sdist) in 15m2s (ID 161470711463)
✓ exercise-legs (ubuntu-latest, wheel) in 1m13s (ID 161470711479)
X exercise-legs (macos-latest, wheel) in 15m1s (ID 161470711548)
✓ exercise-legs (ubuntu-latest, sdist) in 53s (ID 161470711556)
- stash in 0s (ID 161470713568)
✓ qualify-ci / prepare in 17s (ID 161470901373)
- qualify-ci / docs-build in 0s (ID 161470903154)
- qualify-ci / release-core-floor-smoke in 0s (ID 161470903540)
✓ qualify-ci / build-core / build-core in 10m19s (ID 161471169102)
✓ qualify-ci / ace-page-group-isolation in 1m45s (ID 161475305110)
✓ qualify-ci / lint in 5m6s (ID 161475305155)
* qualify-ci / visual-test (ID 161475305158)
  * Check TUI screenshots
✓ qualify-ci / perf-floors in 10m29s (ID 161475305261)
✓ qualify-ci / tutorial-tests in 50s (ID 161475305327)
* qualify-ci / test (3.13) (ID 161475305627)
  * Run tests
* qualify-ci / test (3.14) (ID 161475305629)
  * Run tests
* qualify-ci / test (3.12) (ID 161475305644)
  * Run tests (coverage leg)
- qualify-ci / test-shard in 0s (ID 161475307138)
X exercise in 24s (ID 161476662484)
  X Merge the legs into one exercise observation

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / build-core / build-core: .github#5

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0BNgxawAAAABdH+t/drxCToqogai5OfGOTEFYMzExMDAwMTE1MDIxAEVkZ2U=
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

* release/v0.20.0 Release · 52215736176
Triggered via workflow_dispatch about 40 minutes ago

JOBS
✓ identity in 1m7s (ID 161469792369)
✓ build in 45s (ID 161470286428)
✓ qualify-prepare in 22s (ID 161470711415)
X exercise-legs (macos-latest, sdist) in 15m2s (ID 161470711463)
✓ exercise-legs (ubuntu-latest, wheel) in 1m13s (ID 161470711479)
X exercise-legs (macos-latest, wheel) in 15m1s (ID 161470711548)
✓ exercise-legs (ubuntu-latest, sdist) in 53s (ID 161470711556)
- stash in 0s (ID 161470713568)
✓ qualify-ci / prepare in 17s (ID 161470901373)
- qualify-ci / docs-build in 0s (ID 161470903154)
- qualify-ci / release-core-floor-smoke in 0s (ID 161470903540)
✓ qualify-ci / build-core / build-core in 10m19s (ID 161471169102)
✓ qualify-ci / ace-page-group-isolation in 1m45s (ID 161475305110)
✓ qualify-ci / lint in 5m6s (ID 161475305155)
* qualify-ci / visual-test (ID 161475305158)
  * Check TUI screenshots
✓ qualify-ci / perf-floors in 10m29s (ID 161475305261)
✓ qualify-ci / tutorial-tests in 50s (ID 161475305327)
* qualify-ci / test (3.13) (ID 161475305627)
  * Run tests
* qualify-ci / test (3.14) (ID 161475305629)
  * Run tests
* qualify-ci / test (3.12) (ID 161475305644)
  * Run tests (coverage leg)
- qualify-ci / test-shard in 0s (ID 161475307138)
X exercise in 24s (ID 161476662484)
  X Merge the legs into one exercise observation

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / build-core / build-core: .github#5

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0BNgxawAAAABdH+t/drxCToqogai5OfGOTEFYMzExMDAwMTE1MDIxAEVkZ2U=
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

* release/v0.20.0 Release · 52215736176
Triggered via workflow_dispatch about 41 minutes ago

JOBS
✓ identity in 1m7s (ID 161469792369)
✓ build in 45s (ID 161470286428)
✓ qualify-prepare in 22s (ID 161470711415)
X exercise-legs (macos-latest, sdist) in 15m2s (ID 161470711463)
✓ exercise-legs (ubuntu-latest, wheel) in 1m13s (ID 161470711479)
X exercise-legs (macos-latest, wheel) in 15m1s (ID 161470711548)
✓ exercise-legs (ubuntu-latest, sdist) in 53s (ID 161470711556)
- stash in 0s (ID 161470713568)
✓ qualify-ci / prepare in 17s (ID 161470901373)
- qualify-ci / docs-build in 0s (ID 161470903154)
- qualify-ci / release-core-floor-smoke in 0s (ID 161470903540)
✓ qualify-ci / build-core / build-core in 10m19s (ID 161471169102)
✓ qualify-ci / ace-page-group-isolation in 1m45s (ID 161475305110)
✓ qualify-ci / lint in 5m6s (ID 161475305155)
* qualify-ci / visual-test (ID 161475305158)
  * Check TUI screenshots
✓ qualify-ci / perf-floors in 10m29s (ID 161475305261)
✓ qualify-ci / tutorial-tests in 50s (ID 161475305327)
* qualify-ci / test (3.13) (ID 161475305627)
  * Run tests
* qualify-ci / test (3.14) (ID 161475305629)
  * Run tests
* qualify-ci / test (3.12) (ID 161475305644)
  * Run tests (coverage leg)
- qualify-ci / test-shard in 0s (ID 161475307138)
X exercise in 24s (ID 161476662484)
  X Merge the legs into one exercise observation

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / build-core / build-core: .github#5

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0BNgxawAAAABdH+t/drxCToqogai5OfGOTEFYMzExMDAwMTE1MDIxAEVkZ2U=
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

* release/v0.20.0 Release · 52215736176
Triggered via workflow_dispatch about 42 minutes ago

JOBS
✓ identity in 1m7s (ID 161469792369)
✓ build in 45s (ID 161470286428)
✓ qualify-prepare in 22s (ID 161470711415)
X exercise-legs (macos-latest, sdist) in 15m2s (ID 161470711463)
✓ exercise-legs (ubuntu-latest, wheel) in 1m13s (ID 161470711479)
X exercise-legs (macos-latest, wheel) in 15m1s (ID 161470711548)
✓ exercise-legs (ubuntu-latest, sdist) in 53s (ID 161470711556)
- stash in 0s (ID 161470713568)
✓ qualify-ci / prepare in 17s (ID 161470901373)
- qualify-ci / docs-build in 0s (ID 161470903154)
- qualify-ci / release-core-floor-smoke in 0s (ID 161470903540)
✓ qualify-ci / build-core / build-core in 10m19s (ID 161471169102)
✓ qualify-ci / ace-page-group-isolation in 1m45s (ID 161475305110)
✓ qualify-ci / lint in 5m6s (ID 161475305155)
* qualify-ci / visual-test (ID 161475305158)
  * Check TUI screenshots
✓ qualify-ci / perf-floors in 10m29s (ID 161475305261)
✓ qualify-ci / tutorial-tests in 50s (ID 161475305327)
* qualify-ci / test (3.13) (ID 161475305627)
  * Run tests
* qualify-ci / test (3.14) (ID 161475305629)
  * Run tests
* qualify-ci / test (3.12) (ID 161475305644)
  * Run tests (coverage leg)
- qualify-ci / test-shard in 0s (ID 161475307138)
X exercise in 24s (ID 161476662484)
  X Merge the legs into one exercise observation

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / build-core / build-core: .github#5

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0BNgxawAAAABdH+t/drxCToqogai5OfGOTEFYMzExMDAwMTE1MDIxAEVkZ2U=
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

* release/v0.20.0 Release · 52215736176
Triggered via workflow_dispatch about 43 minutes ago

JOBS
✓ identity in 1m7s (ID 161469792369)
✓ build in 45s (ID 161470286428)
✓ qualify-prepare in 22s (ID 161470711415)
X exercise-legs (macos-latest, sdist) in 15m2s (ID 161470711463)
✓ exercise-legs (ubuntu-latest, wheel) in 1m13s (ID 161470711479)
X exercise-legs (macos-latest, wheel) in 15m1s (ID 161470711548)
✓ exercise-legs (ubuntu-latest, sdist) in 53s (ID 161470711556)
- stash in 0s (ID 161470713568)
✓ qualify-ci / prepare in 17s (ID 161470901373)
- qualify-ci / docs-build in 0s (ID 161470903154)
- qualify-ci / release-core-floor-smoke in 0s (ID 161470903540)
✓ qualify-ci / build-core / build-core in 10m19s (ID 161471169102)
✓ qualify-ci / ace-page-group-isolation in 1m45s (ID 161475305110)
✓ qualify-ci / lint in 5m6s (ID 161475305155)
* qualify-ci / visual-test (ID 161475305158)
  * Check TUI screenshots
✓ qualify-ci / perf-floors in 10m29s (ID 161475305261)
✓ qualify-ci / tutorial-tests in 50s (ID 161475305327)
* qualify-ci / test (3.13) (ID 161475305627)
  * Run tests
* qualify-ci / test (3.14) (ID 161475305629)
  * Run tests
* qualify-ci / test (3.12) (ID 161475305644)
  * Run tests (coverage leg)
- qualify-ci / test-shard in 0s (ID 161475307138)
X exercise in 24s (ID 161476662484)
  X Merge the legs into one exercise observation

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / build-core / build-core: .github#5

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0BNgxawAAAABdH+t/drxCToqogai5OfGOTEFYMzExMDAwMTE1MDIxAEVkZ2U=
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

* release/v0.20.0 Release · 52215736176
Triggered via workflow_dispatch about 44 minutes ago

JOBS
✓ identity in 1m7s (ID 161469792369)
✓ build in 45s (ID 161470286428)
✓ qualify-prepare in 22s (ID 161470711415)
X exercise-legs (macos-latest, sdist) in 15m2s (ID 161470711463)
✓ exercise-legs (ubuntu-latest, wheel) in 1m13s (ID 161470711479)
X exercise-legs (macos-latest, wheel) in 15m1s (ID 161470711548)
✓ exercise-legs (ubuntu-latest, sdist) in 53s (ID 161470711556)
- stash in 0s (ID 161470713568)
✓ qualify-ci / prepare in 17s (ID 161470901373)
- qualify-ci / docs-build in 0s (ID 161470903154)
- qualify-ci / release-core-floor-smoke in 0s (ID 161470903540)
✓ qualify-ci / build-core / build-core in 10m19s (ID 161471169102)
✓ qualify-ci / ace-page-group-isolation in 1m45s (ID 161475305110)
✓ qualify-ci / lint in 5m6s (ID 161475305155)
* qualify-ci / visual-test (ID 161475305158)
  * Check TUI screenshots
✓ qualify-ci / perf-floors in 10m29s (ID 161475305261)
✓ qualify-ci / tutorial-tests in 50s (ID 161475305327)
* qualify-ci / test (3.13) (ID 161475305627)
  * Run tests
* qualify-ci / test (3.14) (ID 161475305629)
  * Run tests
* qualify-ci / test (3.12) (ID 161475305644)
  * Run tests (coverage leg)
- qualify-ci / test-shard in 0s (ID 161475307138)
X exercise in 24s (ID 161476662484)
  X Merge the legs into one exercise observation

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / build-core / build-core: .github#5

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0BNgxawAAAABdH+t/drxCToqogai5OfGOTEFYMzExMDAwMTE1MDIxAEVkZ2U=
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

* release/v0.20.0 Release · 52215736176
Triggered via workflow_dispatch about 45 minutes ago

JOBS
✓ identity in 1m7s (ID 161469792369)
✓ build in 45s (ID 161470286428)
✓ qualify-prepare in 22s (ID 161470711415)
X exercise-legs (macos-latest, sdist) in 15m2s (ID 161470711463)
✓ exercise-legs (ubuntu-latest, wheel) in 1m13s (ID 161470711479)
X exercise-legs (macos-latest, wheel) in 15m1s (ID 161470711548)
✓ exercise-legs (ubuntu-latest, sdist) in 53s (ID 161470711556)
- stash in 0s (ID 161470713568)
✓ qualify-ci / prepare in 17s (ID 161470901373)
- qualify-ci / docs-build in 0s (ID 161470903154)
- qualify-ci / release-core-floor-smoke in 0s (ID 161470903540)
✓ qualify-ci / build-core / build-core in 10m19s (ID 161471169102)
✓ qualify-ci / ace-page-group-isolation in 1m45s (ID 161475305110)
✓ qualify-ci / lint in 5m6s (ID 161475305155)
* qualify-ci / visual-test (ID 161475305158)
  * Check TUI screenshots
✓ qualify-ci / perf-floors in 10m29s (ID 161475305261)
✓ qualify-ci / tutorial-tests in 50s (ID 161475305327)
* qualify-ci / test (3.13) (ID 161475305627)
  * Run tests
* qualify-ci / test (3.14) (ID 161475305629)
  * Run tests
* qualify-ci / test (3.12) (ID 161475305644)
  * Run tests (coverage leg)
- qualify-ci / test-shard in 0s (ID 161475307138)
X exercise in 24s (ID 161476662484)
  X Merge the legs into one exercise observation

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / build-core / build-core: .github#5

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0BNgxawAAAABdH+t/drxCToqogai5OfGOTEFYMzExMDAwMTE1MDIxAEVkZ2U=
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

* release/v0.20.0 Release · 52215736176
Triggered via workflow_dispatch about 46 minutes ago

JOBS
✓ identity in 1m7s (ID 161469792369)
✓ build in 45s (ID 161470286428)
✓ qualify-prepare in 22s (ID 161470711415)
X exercise-legs (macos-latest, sdist) in 15m2s (ID 161470711463)
✓ exercise-legs (ubuntu-latest, wheel) in 1m13s (ID 161470711479)
X exercise-legs (macos-latest, wheel) in 15m1s (ID 161470711548)
✓ exercise-legs (ubuntu-latest, sdist) in 53s (ID 161470711556)
- stash in 0s (ID 161470713568)
✓ qualify-ci / prepare in 17s (ID 161470901373)
- qualify-ci / docs-build in 0s (ID 161470903154)
- qualify-ci / release-core-floor-smoke in 0s (ID 161470903540)
✓ qualify-ci / build-core / build-core in 10m19s (ID 161471169102)
✓ qualify-ci / ace-page-group-isolation in 1m45s (ID 161475305110)
✓ qualify-ci / lint in 5m6s (ID 161475305155)
* qualify-ci / visual-test (ID 161475305158)
  * Check TUI screenshots
✓ qualify-ci / perf-floors in 10m29s (ID 161475305261)
✓ qualify-ci / tutorial-tests in 50s (ID 161475305327)
* qualify-ci / test (3.13) (ID 161475305627)
  * Run tests
* qualify-ci / test (3.14) (ID 161475305629)
  * Run tests
* qualify-ci / test (3.12) (ID 161475305644)
  * Run tests (coverage leg)
- qualify-ci / test-shard in 0s (ID 161475307138)
X exercise in 24s (ID 161476662484)
  X Merge the legs into one exercise observation

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / build-core / build-core: .github#5

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0BNgxawAAAABdH+t/drxCToqogai5OfGOTEFYMzExMDAwMTE1MDIxAEVkZ2U=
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

* release/v0.20.0 Release · 52215736176
Triggered via workflow_dispatch about 47 minutes ago

JOBS
✓ identity in 1m7s (ID 161469792369)
✓ build in 45s (ID 161470286428)
✓ qualify-prepare in 22s (ID 161470711415)
X exercise-legs (macos-latest, sdist) in 15m2s (ID 161470711463)
✓ exercise-legs (ubuntu-latest, wheel) in 1m13s (ID 161470711479)
X exercise-legs (macos-latest, wheel) in 15m1s (ID 161470711548)
✓ exercise-legs (ubuntu-latest, sdist) in 53s (ID 161470711556)
- stash in 0s (ID 161470713568)
✓ qualify-ci / prepare in 17s (ID 161470901373)
- qualify-ci / docs-build in 0s (ID 161470903154)
- qualify-ci / release-core-floor-smoke in 0s (ID 161470903540)
✓ qualify-ci / build-core / build-core in 10m19s (ID 161471169102)
✓ qualify-ci / ace-page-group-isolation in 1m45s (ID 161475305110)
✓ qualify-ci / lint in 5m6s (ID 161475305155)
* qualify-ci / visual-test (ID 161475305158)
  * Check TUI screenshots
✓ qualify-ci / perf-floors in 10m29s (ID 161475305261)
✓ qualify-ci / tutorial-tests in 50s (ID 161475305327)
* qualify-ci / test (3.13) (ID 161475305627)
  * Run tests
* qualify-ci / test (3.14) (ID 161475305629)
  * Run tests
* qualify-ci / test (3.12) (ID 161475305644)
  * Run tests (coverage leg)
- qualify-ci / test-shard in 0s (ID 161475307138)
X exercise in 24s (ID 161476662484)
  X Merge the legs into one exercise observation

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / build-core / build-core: .github#5

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0BNgxawAAAABdH+t/drxCToqogai5OfGOTEFYMzExMDAwMTE1MDIxAEVkZ2U=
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

* release/v0.20.0 Release · 52215736176
Triggered via workflow_dispatch about 48 minutes ago

JOBS
✓ identity in 1m7s (ID 161469792369)
✓ build in 45s (ID 161470286428)
✓ qualify-prepare in 22s (ID 161470711415)
X exercise-legs (macos-latest, sdist) in 15m2s (ID 161470711463)
✓ exercise-legs (ubuntu-latest, wheel) in 1m13s (ID 161470711479)
X exercise-legs (macos-latest, wheel) in 15m1s (ID 161470711548)
✓ exercise-legs (ubuntu-latest, sdist) in 53s (ID 161470711556)
- stash in 0s (ID 161470713568)
✓ qualify-ci / prepare in 17s (ID 161470901373)
- qualify-ci / docs-build in 0s (ID 161470903154)
- qualify-ci / release-core-floor-smoke in 0s (ID 161470903540)
✓ qualify-ci / build-core / build-core in 10m19s (ID 161471169102)
✓ qualify-ci / ace-page-group-isolation in 1m45s (ID 161475305110)
✓ qualify-ci / lint in 5m6s (ID 161475305155)
✓ qualify-ci / visual-test in 33m45s (ID 161475305158)
✓ qualify-ci / perf-floors in 10m29s (ID 161475305261)
✓ qualify-ci / tutorial-tests in 50s (ID 161475305327)
* qualify-ci / test (3.13) (ID 161475305627)
  * Run tests
* qualify-ci / test (3.14) (ID 161475305629)
  * Run tests
* qualify-ci / test (3.12) (ID 161475305644)
  * Run tests (coverage leg)
- qualify-ci / test-shard in 0s (ID 161475307138)
X exercise in 24s (ID 161476662484)
  X Merge the legs into one exercise observation

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / build-core / build-core: .github#5

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0BNgxawAAAABdH+t/drxCToqogai5OfGOTEFYMzExMDAwMTE1MDIxAEVkZ2U=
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

* release/v0.20.0 Release · 52215736176
Triggered via workflow_dispatch about 49 minutes ago

JOBS
✓ identity in 1m7s (ID 161469792369)
✓ build in 45s (ID 161470286428)
✓ qualify-prepare in 22s (ID 161470711415)
X exercise-legs (macos-latest, sdist) in 15m2s (ID 161470711463)
✓ exercise-legs (ubuntu-latest, wheel) in 1m13s (ID 161470711479)
X exercise-legs (macos-latest, wheel) in 15m1s (ID 161470711548)
✓ exercise-legs (ubuntu-latest, sdist) in 53s (ID 161470711556)
- stash in 0s (ID 161470713568)
✓ qualify-ci / prepare in 17s (ID 161470901373)
- qualify-ci / docs-build in 0s (ID 161470903154)
- qualify-ci / release-core-floor-smoke in 0s (ID 161470903540)
✓ qualify-ci / build-core / build-core in 10m19s (ID 161471169102)
✓ qualify-ci / ace-page-group-isolation in 1m45s (ID 161475305110)
✓ qualify-ci / lint in 5m6s (ID 161475305155)
✓ qualify-ci / visual-test in 33m45s (ID 161475305158)
✓ qualify-ci / perf-floors in 10m29s (ID 161475305261)
✓ qualify-ci / tutorial-tests in 50s (ID 161475305327)
* qualify-ci / test (3.13) (ID 161475305627)
  * Run tests
* qualify-ci / test (3.14) (ID 161475305629)
  * Run tests
* qualify-ci / test (3.12) (ID 161475305644)
  * Run tests (coverage leg)
- qualify-ci / test-shard in 0s (ID 161475307138)
X exercise in 24s (ID 161476662484)
  X Merge the legs into one exercise observation

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / build-core / build-core: .github#5

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0BNgxawAAAABdH+t/drxCToqogai5OfGOTEFYMzExMDAwMTE1MDIxAEVkZ2U=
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

* release/v0.20.0 Release · 52215736176
Triggered via workflow_dispatch about 50 minutes ago

JOBS
✓ identity in 1m7s (ID 161469792369)
✓ build in 45s (ID 161470286428)
✓ qualify-prepare in 22s (ID 161470711415)
X exercise-legs (macos-latest, sdist) in 15m2s (ID 161470711463)
✓ exercise-legs (ubuntu-latest, wheel) in 1m13s (ID 161470711479)
X exercise-legs (macos-latest, wheel) in 15m1s (ID 161470711548)
✓ exercise-legs (ubuntu-latest, sdist) in 53s (ID 161470711556)
- stash in 0s (ID 161470713568)
✓ qualify-ci / prepare in 17s (ID 161470901373)
- qualify-ci / docs-build in 0s (ID 161470903154)
- qualify-ci / release-core-floor-smoke in 0s (ID 161470903540)
✓ qualify-ci / build-core / build-core in 10m19s (ID 161471169102)
✓ qualify-ci / ace-page-group-isolation in 1m45s (ID 161475305110)
✓ qualify-ci / lint in 5m6s (ID 161475305155)
✓ qualify-ci / visual-test in 33m45s (ID 161475305158)
✓ qualify-ci / perf-floors in 10m29s (ID 161475305261)
✓ qualify-ci / tutorial-tests in 50s (ID 161475305327)
* qualify-ci / test (3.13) (ID 161475305627)
  * Run tests
* qualify-ci / test (3.14) (ID 161475305629)
  * Run tests
* qualify-ci / test (3.12) (ID 161475305644)
  * Run tests (coverage leg)
- qualify-ci / test-shard in 0s (ID 161475307138)
X exercise in 24s (ID 161476662484)
  X Merge the legs into one exercise observation

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / build-core / build-core: .github#5

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0BNgxawAAAABdH+t/drxCToqogai5OfGOTEFYMzExMDAwMTE1MDIxAEVkZ2U=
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

* release/v0.20.0 Release · 52215736176
Triggered via workflow_dispatch about 51 minutes ago

JOBS
✓ identity in 1m7s (ID 161469792369)
✓ build in 45s (ID 161470286428)
✓ qualify-prepare in 22s (ID 161470711415)
X exercise-legs (macos-latest, sdist) in 15m2s (ID 161470711463)
✓ exercise-legs (ubuntu-latest, wheel) in 1m13s (ID 161470711479)
X exercise-legs (macos-latest, wheel) in 15m1s (ID 161470711548)
✓ exercise-legs (ubuntu-latest, sdist) in 53s (ID 161470711556)
- stash in 0s (ID 161470713568)
✓ qualify-ci / prepare in 17s (ID 161470901373)
- qualify-ci / docs-build in 0s (ID 161470903154)
- qualify-ci / release-core-floor-smoke in 0s (ID 161470903540)
✓ qualify-ci / build-core / build-core in 10m19s (ID 161471169102)
✓ qualify-ci / ace-page-group-isolation in 1m45s (ID 161475305110)
✓ qualify-ci / lint in 5m6s (ID 161475305155)
✓ qualify-ci / visual-test in 33m45s (ID 161475305158)
✓ qualify-ci / perf-floors in 10m29s (ID 161475305261)
✓ qualify-ci / tutorial-tests in 50s (ID 161475305327)
* qualify-ci / test (3.13) (ID 161475305627)
  * Run tests
* qualify-ci / test (3.14) (ID 161475305629)
  * Run tests
* qualify-ci / test (3.12) (ID 161475305644)
  * Run tests (coverage leg)
- qualify-ci / test-shard in 0s (ID 161475307138)
X exercise in 24s (ID 161476662484)
  X Merge the legs into one exercise observation

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / build-core / build-core: .github#5

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0BNgxawAAAABdH+t/drxCToqogai5OfGOTEFYMzExMDAwMTE1MDIxAEVkZ2U=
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

* release/v0.20.0 Release · 52215736176
Triggered via workflow_dispatch about 52 minutes ago

JOBS
✓ identity in 1m7s (ID 161469792369)
✓ build in 45s (ID 161470286428)
✓ qualify-prepare in 22s (ID 161470711415)
X exercise-legs (macos-latest, sdist) in 15m2s (ID 161470711463)
✓ exercise-legs (ubuntu-latest, wheel) in 1m13s (ID 161470711479)
X exercise-legs (macos-latest, wheel) in 15m1s (ID 161470711548)
✓ exercise-legs (ubuntu-latest, sdist) in 53s (ID 161470711556)
- stash in 0s (ID 161470713568)
✓ qualify-ci / prepare in 17s (ID 161470901373)
- qualify-ci / docs-build in 0s (ID 161470903154)
- qualify-ci / release-core-floor-smoke in 0s (ID 161470903540)
✓ qualify-ci / build-core / build-core in 10m19s (ID 161471169102)
✓ qualify-ci / ace-page-group-isolation in 1m45s (ID 161475305110)
✓ qualify-ci / lint in 5m6s (ID 161475305155)
✓ qualify-ci / visual-test in 33m45s (ID 161475305158)
✓ qualify-ci / perf-floors in 10m29s (ID 161475305261)
✓ qualify-ci / tutorial-tests in 50s (ID 161475305327)
* qualify-ci / test (3.13) (ID 161475305627)
  * Run tests
* qualify-ci / test (3.14) (ID 161475305629)
  * Run tests
* qualify-ci / test (3.12) (ID 161475305644)
  * Run tests (coverage leg)
- qualify-ci / test-shard in 0s (ID 161475307138)
X exercise in 24s (ID 161476662484)
  X Merge the legs into one exercise observation

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / build-core / build-core: .github#5

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0BNgxawAAAABdH+t/drxCToqogai5OfGOTEFYMzExMDAwMTE1MDIxAEVkZ2U=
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

* release/v0.20.0 Release · 52215736176
Triggered via workflow_dispatch about 53 minutes ago

JOBS
✓ identity in 1m7s (ID 161469792369)
✓ build in 45s (ID 161470286428)
✓ qualify-prepare in 22s (ID 161470711415)
X exercise-legs (macos-latest, sdist) in 15m2s (ID 161470711463)
✓ exercise-legs (ubuntu-latest, wheel) in 1m13s (ID 161470711479)
X exercise-legs (macos-latest, wheel) in 15m1s (ID 161470711548)
✓ exercise-legs (ubuntu-latest, sdist) in 53s (ID 161470711556)
- stash in 0s (ID 161470713568)
✓ qualify-ci / prepare in 17s (ID 161470901373)
- qualify-ci / docs-build in 0s (ID 161470903154)
- qualify-ci / release-core-floor-smoke in 0s (ID 161470903540)
✓ qualify-ci / build-core / build-core in 10m19s (ID 161471169102)
✓ qualify-ci / ace-page-group-isolation in 1m45s (ID 161475305110)
✓ qualify-ci / lint in 5m6s (ID 161475305155)
✓ qualify-ci / visual-test in 33m45s (ID 161475305158)
✓ qualify-ci / perf-floors in 10m29s (ID 161475305261)
✓ qualify-ci / tutorial-tests in 50s (ID 161475305327)
* qualify-ci / test (3.13) (ID 161475305627)
  * Run tests
* qualify-ci / test (3.14) (ID 161475305629)
  * Run tests
* qualify-ci / test (3.12) (ID 161475305644)
  * Run tests (coverage leg)
- qualify-ci / test-shard in 0s (ID 161475307138)
X exercise in 24s (ID 161476662484)
  X Merge the legs into one exercise observation

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / build-core / build-core: .github#5

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0BNgxawAAAABdH+t/drxCToqogai5OfGOTEFYMzExMDAwMTE1MDIxAEVkZ2U=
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

* release/v0.20.0 Release · 52215736176
Triggered via workflow_dispatch about 54 minutes ago

JOBS
✓ identity in 1m7s (ID 161469792369)
✓ build in 45s (ID 161470286428)
✓ qualify-prepare in 22s (ID 161470711415)
X exercise-legs (macos-latest, sdist) in 15m2s (ID 161470711463)
✓ exercise-legs (ubuntu-latest, wheel) in 1m13s (ID 161470711479)
X exercise-legs (macos-latest, wheel) in 15m1s (ID 161470711548)
✓ exercise-legs (ubuntu-latest, sdist) in 53s (ID 161470711556)
- stash in 0s (ID 161470713568)
✓ qualify-ci / prepare in 17s (ID 161470901373)
- qualify-ci / docs-build in 0s (ID 161470903154)
- qualify-ci / release-core-floor-smoke in 0s (ID 161470903540)
✓ qualify-ci / build-core / build-core in 10m19s (ID 161471169102)
✓ qualify-ci / ace-page-group-isolation in 1m45s (ID 161475305110)
✓ qualify-ci / lint in 5m6s (ID 161475305155)
✓ qualify-ci / visual-test in 33m45s (ID 161475305158)
✓ qualify-ci / perf-floors in 10m29s (ID 161475305261)
✓ qualify-ci / tutorial-tests in 50s (ID 161475305327)
* qualify-ci / test (3.13) (ID 161475305627)
  * Run tests
* qualify-ci / test (3.14) (ID 161475305629)
  * Run tests
* qualify-ci / test (3.12) (ID 161475305644)
  * Run tests (coverage leg)
- qualify-ci / test-shard in 0s (ID 161475307138)
X exercise in 24s (ID 161476662484)
  X Merge the legs into one exercise observation

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / build-core / build-core: .github#5

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0BNgxawAAAABdH+t/drxCToqogai5OfGOTEFYMzExMDAwMTE1MDIxAEVkZ2U=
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

* release/v0.20.0 Release · 52215736176
Triggered via workflow_dispatch about 55 minutes ago

JOBS
✓ identity in 1m7s (ID 161469792369)
✓ build in 45s (ID 161470286428)
✓ qualify-prepare in 22s (ID 161470711415)
X exercise-legs (macos-latest, sdist) in 15m2s (ID 161470711463)
✓ exercise-legs (ubuntu-latest, wheel) in 1m13s (ID 161470711479)
X exercise-legs (macos-latest, wheel) in 15m1s (ID 161470711548)
✓ exercise-legs (ubuntu-latest, sdist) in 53s (ID 161470711556)
- stash in 0s (ID 161470713568)
✓ qualify-ci / prepare in 17s (ID 161470901373)
- qualify-ci / docs-build in 0s (ID 161470903154)
- qualify-ci / release-core-floor-smoke in 0s (ID 161470903540)
✓ qualify-ci / build-core / build-core in 10m19s (ID 161471169102)
✓ qualify-ci / ace-page-group-isolation in 1m45s (ID 161475305110)
✓ qualify-ci / lint in 5m6s (ID 161475305155)
✓ qualify-ci / visual-test in 33m45s (ID 161475305158)
✓ qualify-ci / perf-floors in 10m29s (ID 161475305261)
✓ qualify-ci / tutorial-tests in 50s (ID 161475305327)
* qualify-ci / test (3.13) (ID 161475305627)
  * Run tests
* qualify-ci / test (3.14) (ID 161475305629)
  * Run tests
* qualify-ci / test (3.12) (ID 161475305644)
  * Run tests (coverage leg)
- qualify-ci / test-shard in 0s (ID 161475307138)
X exercise in 24s (ID 161476662484)
  X Merge the legs into one exercise observation

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / build-core / build-core: .github#5

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0BNgxawAAAABdH+t/drxCToqogai5OfGOTEFYMzExMDAwMTE1MDIxAEVkZ2U=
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

* release/v0.20.0 Release · 52215736176
Triggered via workflow_dispatch about 56 minutes ago

JOBS
✓ identity in 1m7s (ID 161469792369)
✓ build in 45s (ID 161470286428)
✓ qualify-prepare in 22s (ID 161470711415)
X exercise-legs (macos-latest, sdist) in 15m2s (ID 161470711463)
✓ exercise-legs (ubuntu-latest, wheel) in 1m13s (ID 161470711479)
X exercise-legs (macos-latest, wheel) in 15m1s (ID 161470711548)
✓ exercise-legs (ubuntu-latest, sdist) in 53s (ID 161470711556)
- stash in 0s (ID 161470713568)
✓ qualify-ci / prepare in 17s (ID 161470901373)
- qualify-ci / docs-build in 0s (ID 161470903154)
- qualify-ci / release-core-floor-smoke in 0s (ID 161470903540)
✓ qualify-ci / build-core / build-core in 10m19s (ID 161471169102)
✓ qualify-ci / ace-page-group-isolation in 1m45s (ID 161475305110)
✓ qualify-ci / lint in 5m6s (ID 161475305155)
✓ qualify-ci / visual-test in 33m45s (ID 161475305158)
✓ qualify-ci / perf-floors in 10m29s (ID 161475305261)
✓ qualify-ci / tutorial-tests in 50s (ID 161475305327)
* qualify-ci / test (3.13) (ID 161475305627)
  * Run tests
* qualify-ci / test (3.14) (ID 161475305629)
  * Run tests
* qualify-ci / test (3.12) (ID 161475305644)
  * Run tests (coverage leg)
- qualify-ci / test-shard in 0s (ID 161475307138)
X exercise in 24s (ID 161476662484)
  X Merge the legs into one exercise observation

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / build-core / build-core: .github#5

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0BNgxawAAAABdH+t/drxCToqogai5OfGOTEFYMzExMDAwMTE1MDIxAEVkZ2U=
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

* release/v0.20.0 Release · 52215736176
Triggered via workflow_dispatch about 57 minutes ago

JOBS
✓ identity in 1m7s (ID 161469792369)
✓ build in 45s (ID 161470286428)
✓ qualify-prepare in 22s (ID 161470711415)
X exercise-legs (macos-latest, sdist) in 15m2s (ID 161470711463)
✓ exercise-legs (ubuntu-latest, wheel) in 1m13s (ID 161470711479)
X exercise-legs (macos-latest, wheel) in 15m1s (ID 161470711548)
✓ exercise-legs (ubuntu-latest, sdist) in 53s (ID 161470711556)
- stash in 0s (ID 161470713568)
✓ qualify-ci / prepare in 17s (ID 161470901373)
- qualify-ci / docs-build in 0s (ID 161470903154)
- qualify-ci / release-core-floor-smoke in 0s (ID 161470903540)
✓ qualify-ci / build-core / build-core in 10m19s (ID 161471169102)
✓ qualify-ci / ace-page-group-isolation in 1m45s (ID 161475305110)
✓ qualify-ci / lint in 5m6s (ID 161475305155)
✓ qualify-ci / visual-test in 33m45s (ID 161475305158)
✓ qualify-ci / perf-floors in 10m29s (ID 161475305261)
✓ qualify-ci / tutorial-tests in 50s (ID 161475305327)
* qualify-ci / test (3.13) (ID 161475305627)
  * Run tests
* qualify-ci / test (3.14) (ID 161475305629)
  * Run tests
* qualify-ci / test (3.12) (ID 161475305644)
  * Run tests (coverage leg)
- qualify-ci / test-shard in 0s (ID 161475307138)
X exercise in 24s (ID 161476662484)
  X Merge the legs into one exercise observation

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / build-core / build-core: .github#5

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0BNgxawAAAABdH+t/drxCToqogai5OfGOTEFYMzExMDAwMTE1MDIxAEVkZ2U=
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

* release/v0.20.0 Release · 52215736176
Triggered via workflow_dispatch about 59 minutes ago

JOBS
✓ identity in 1m7s (ID 161469792369)
✓ build in 45s (ID 161470286428)
✓ qualify-prepare in 22s (ID 161470711415)
X exercise-legs (macos-latest, sdist) in 15m2s (ID 161470711463)
✓ exercise-legs (ubuntu-latest, wheel) in 1m13s (ID 161470711479)
X exercise-legs (macos-latest, wheel) in 15m1s (ID 161470711548)
✓ exercise-legs (ubuntu-latest, sdist) in 53s (ID 161470711556)
- stash in 0s (ID 161470713568)
✓ qualify-ci / prepare in 17s (ID 161470901373)
- qualify-ci / docs-build in 0s (ID 161470903154)
- qualify-ci / release-core-floor-smoke in 0s (ID 161470903540)
✓ qualify-ci / build-core / build-core in 10m19s (ID 161471169102)
✓ qualify-ci / ace-page-group-isolation in 1m45s (ID 161475305110)
✓ qualify-ci / lint in 5m6s (ID 161475305155)
✓ qualify-ci / visual-test in 33m45s (ID 161475305158)
✓ qualify-ci / perf-floors in 10m29s (ID 161475305261)
✓ qualify-ci / tutorial-tests in 50s (ID 161475305327)
* qualify-ci / test (3.13) (ID 161475305627)
  * Run tests
* qualify-ci / test (3.14) (ID 161475305629)
  * Run tests
* qualify-ci / test (3.12) (ID 161475305644)
  * Run tests (coverage leg)
- qualify-ci / test-shard in 0s (ID 161475307138)
X exercise in 24s (ID 161476662484)
  X Merge the legs into one exercise observation

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / build-core / build-core: .github#5

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0BNgxawAAAABdH+t/drxCToqogai5OfGOTEFYMzExMDAwMTE1MDIxAEVkZ2U=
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

* release/v0.20.0 Release · 52215736176
Triggered via workflow_dispatch about 1 hour ago

JOBS
✓ identity in 1m7s (ID 161469792369)
✓ build in 45s (ID 161470286428)
✓ qualify-prepare in 22s (ID 161470711415)
X exercise-legs (macos-latest, sdist) in 15m2s (ID 161470711463)
✓ exercise-legs (ubuntu-latest, wheel) in 1m13s (ID 161470711479)
X exercise-legs (macos-latest, wheel) in 15m1s (ID 161470711548)
✓ exercise-legs (ubuntu-latest, sdist) in 53s (ID 161470711556)
- stash in 0s (ID 161470713568)
✓ qualify-ci / prepare in 17s (ID 161470901373)
- qualify-ci / docs-build in 0s (ID 161470903154)
- qualify-ci / release-core-floor-smoke in 0s (ID 161470903540)
✓ qualify-ci / build-core / build-core in 10m19s (ID 161471169102)
✓ qualify-ci / ace-page-group-isolation in 1m45s (ID 161475305110)
✓ qualify-ci / lint in 5m6s (ID 161475305155)
✓ qualify-ci / visual-test in 33m45s (ID 161475305158)
✓ qualify-ci / perf-floors in 10m29s (ID 161475305261)
✓ qualify-ci / tutorial-tests in 50s (ID 161475305327)
* qualify-ci / test (3.13) (ID 161475305627)
  * Run tests
* qualify-ci / test (3.14) (ID 161475305629)
  * Run tests
* qualify-ci / test (3.12) (ID 161475305644)
  * Run tests (coverage leg)
- qualify-ci / test-shard in 0s (ID 161475307138)
X exercise in 24s (ID 161476662484)
  X Merge the legs into one exercise observation

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / build-core / build-core: .github#5

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0BNgxawAAAABdH+t/drxCToqogai5OfGOTEFYMzExMDAwMTE1MDIxAEVkZ2U=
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

* release/v0.20.0 Release · 52215736176
Triggered via workflow_dispatch about 1 hour ago

JOBS
✓ identity in 1m7s (ID 161469792369)
✓ build in 45s (ID 161470286428)
✓ qualify-prepare in 22s (ID 161470711415)
X exercise-legs (macos-latest, sdist) in 15m2s (ID 161470711463)
✓ exercise-legs (ubuntu-latest, wheel) in 1m13s (ID 161470711479)
X exercise-legs (macos-latest, wheel) in 15m1s (ID 161470711548)
✓ exercise-legs (ubuntu-latest, sdist) in 53s (ID 161470711556)
- stash in 0s (ID 161470713568)
✓ qualify-ci / prepare in 17s (ID 161470901373)
- qualify-ci / docs-build in 0s (ID 161470903154)
- qualify-ci / release-core-floor-smoke in 0s (ID 161470903540)
✓ qualify-ci / build-core / build-core in 10m19s (ID 161471169102)
✓ qualify-ci / ace-page-group-isolation in 1m45s (ID 161475305110)
✓ qualify-ci / lint in 5m6s (ID 161475305155)
✓ qualify-ci / visual-test in 33m45s (ID 161475305158)
✓ qualify-ci / perf-floors in 10m29s (ID 161475305261)
✓ qualify-ci / tutorial-tests in 50s (ID 161475305327)
* qualify-ci / test (3.13) (ID 161475305627)
  * Run tests
* qualify-ci / test (3.14) (ID 161475305629)
  * Run tests
* qualify-ci / test (3.12) (ID 161475305644)
  * Run tests (coverage leg)
- qualify-ci / test-shard in 0s (ID 161475307138)
X exercise in 24s (ID 161476662484)
  X Merge the legs into one exercise observation

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / build-core / build-core: .github#5

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0BNgxawAAAABdH+t/drxCToqogai5OfGOTEFYMzExMDAwMTE1MDIxAEVkZ2U=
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

* release/v0.20.0 Release · 52215736176
Triggered via workflow_dispatch about 1 hour ago

JOBS
✓ identity in 1m7s (ID 161469792369)
✓ build in 45s (ID 161470286428)
✓ qualify-prepare in 22s (ID 161470711415)
X exercise-legs (macos-latest, sdist) in 15m2s (ID 161470711463)
✓ exercise-legs (ubuntu-latest, wheel) in 1m13s (ID 161470711479)
X exercise-legs (macos-latest, wheel) in 15m1s (ID 161470711548)
✓ exercise-legs (ubuntu-latest, sdist) in 53s (ID 161470711556)
- stash in 0s (ID 161470713568)
✓ qualify-ci / prepare in 17s (ID 161470901373)
- qualify-ci / docs-build in 0s (ID 161470903154)
- qualify-ci / release-core-floor-smoke in 0s (ID 161470903540)
✓ qualify-ci / build-core / build-core in 10m19s (ID 161471169102)
✓ qualify-ci / ace-page-group-isolation in 1m45s (ID 161475305110)
✓ qualify-ci / lint in 5m6s (ID 161475305155)
✓ qualify-ci / visual-test in 33m45s (ID 161475305158)
✓ qualify-ci / perf-floors in 10m29s (ID 161475305261)
✓ qualify-ci / tutorial-tests in 50s (ID 161475305327)
* qualify-ci / test (3.13) (ID 161475305627)
  * Run tests
* qualify-ci / test (3.14) (ID 161475305629)
  * Run tests
* qualify-ci / test (3.12) (ID 161475305644)
  * Run tests (coverage leg)
- qualify-ci / test-shard in 0s (ID 161475307138)
X exercise in 24s (ID 161476662484)
  X Merge the legs into one exercise observation

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / build-core / build-core: .github#5

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0BNgxawAAAABdH+t/drxCToqogai5OfGOTEFYMzExMDAwMTE1MDIxAEVkZ2U=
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

* release/v0.20.0 Release · 52215736176
Triggered via workflow_dispatch about 1 hour ago

JOBS
✓ identity in 1m7s (ID 161469792369)
✓ build in 45s (ID 161470286428)
✓ qualify-prepare in 22s (ID 161470711415)
X exercise-legs (macos-latest, sdist) in 15m2s (ID 161470711463)
✓ exercise-legs (ubuntu-latest, wheel) in 1m13s (ID 161470711479)
X exercise-legs (macos-latest, wheel) in 15m1s (ID 161470711548)
✓ exercise-legs (ubuntu-latest, sdist) in 53s (ID 161470711556)
- stash in 0s (ID 161470713568)
✓ qualify-ci / prepare in 17s (ID 161470901373)
- qualify-ci / docs-build in 0s (ID 161470903154)
- qualify-ci / release-core-floor-smoke in 0s (ID 161470903540)
✓ qualify-ci / build-core / build-core in 10m19s (ID 161471169102)
✓ qualify-ci / ace-page-group-isolation in 1m45s (ID 161475305110)
✓ qualify-ci / lint in 5m6s (ID 161475305155)
✓ qualify-ci / visual-test in 33m45s (ID 161475305158)
✓ qualify-ci / perf-floors in 10m29s (ID 161475305261)
✓ qualify-ci / tutorial-tests in 50s (ID 161475305327)
* qualify-ci / test (3.13) (ID 161475305627)
  * Run tests
* qualify-ci / test (3.14) (ID 161475305629)
  * Run tests
* qualify-ci / test (3.12) (ID 161475305644)
  * Run tests (coverage leg)
- qualify-ci / test-shard in 0s (ID 161475307138)
X exercise in 24s (ID 161476662484)
  X Merge the legs into one exercise observation

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / build-core / build-core: .github#5

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0BNgxawAAAABdH+t/drxCToqogai5OfGOTEFYMzExMDAwMTE1MDIxAEVkZ2U=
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

* release/v0.20.0 Release · 52215736176
Triggered via workflow_dispatch about 1 hour ago

JOBS
✓ identity in 1m7s (ID 161469792369)
✓ build in 45s (ID 161470286428)
✓ qualify-prepare in 22s (ID 161470711415)
X exercise-legs (macos-latest, sdist) in 15m2s (ID 161470711463)
✓ exercise-legs (ubuntu-latest, wheel) in 1m13s (ID 161470711479)
X exercise-legs (macos-latest, wheel) in 15m1s (ID 161470711548)
✓ exercise-legs (ubuntu-latest, sdist) in 53s (ID 161470711556)
- stash in 0s (ID 161470713568)
✓ qualify-ci / prepare in 17s (ID 161470901373)
- qualify-ci / docs-build in 0s (ID 161470903154)
- qualify-ci / release-core-floor-smoke in 0s (ID 161470903540)
✓ qualify-ci / build-core / build-core in 10m19s (ID 161471169102)
✓ qualify-ci / ace-page-group-isolation in 1m45s (ID 161475305110)
✓ qualify-ci / lint in 5m6s (ID 161475305155)
✓ qualify-ci / visual-test in 33m45s (ID 161475305158)
✓ qualify-ci / perf-floors in 10m29s (ID 161475305261)
✓ qualify-ci / tutorial-tests in 50s (ID 161475305327)
* qualify-ci / test (3.13) (ID 161475305627)
  * Run tests
* qualify-ci / test (3.14) (ID 161475305629)
  * Run tests
* qualify-ci / test (3.12) (ID 161475305644)
  * Run tests (coverage leg)
- qualify-ci / test-shard in 0s (ID 161475307138)
X exercise in 24s (ID 161476662484)
  X Merge the legs into one exercise observation

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / build-core / build-core: .github#5

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0BNgxawAAAABdH+t/drxCToqogai5OfGOTEFYMzExMDAwMTE1MDIxAEVkZ2U=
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

* release/v0.20.0 Release · 52215736176
Triggered via workflow_dispatch about 1 hour ago

JOBS
✓ identity in 1m7s (ID 161469792369)
✓ build in 45s (ID 161470286428)
✓ qualify-prepare in 22s (ID 161470711415)
X exercise-legs (macos-latest, sdist) in 15m2s (ID 161470711463)
✓ exercise-legs (ubuntu-latest, wheel) in 1m13s (ID 161470711479)
X exercise-legs (macos-latest, wheel) in 15m1s (ID 161470711548)
✓ exercise-legs (ubuntu-latest, sdist) in 53s (ID 161470711556)
- stash in 0s (ID 161470713568)
✓ qualify-ci / prepare in 17s (ID 161470901373)
- qualify-ci / docs-build in 0s (ID 161470903154)
- qualify-ci / release-core-floor-smoke in 0s (ID 161470903540)
✓ qualify-ci / build-core / build-core in 10m19s (ID 161471169102)
✓ qualify-ci / ace-page-group-isolation in 1m45s (ID 161475305110)
✓ qualify-ci / lint in 5m6s (ID 161475305155)
✓ qualify-ci / visual-test in 33m45s (ID 161475305158)
✓ qualify-ci / perf-floors in 10m29s (ID 161475305261)
✓ qualify-ci / tutorial-tests in 50s (ID 161475305327)
* qualify-ci / test (3.13) (ID 161475305627)
  * Run tests
* qualify-ci / test (3.14) (ID 161475305629)
  * Run tests
* qualify-ci / test (3.12) (ID 161475305644)
  * Run tests (coverage leg)
- qualify-ci / test-shard in 0s (ID 161475307138)
X exercise in 24s (ID 161476662484)
  X Merge the legs into one exercise observation

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / build-core / build-core: .github#5

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0BNgxawAAAABdH+t/drxCToqogai5OfGOTEFYMzExMDAwMTE1MDIxAEVkZ2U=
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

* release/v0.20.0 Release · 52215736176
Triggered via workflow_dispatch about 1 hour ago

JOBS
✓ identity in 1m7s (ID 161469792369)
✓ build in 45s (ID 161470286428)
✓ qualify-prepare in 22s (ID 161470711415)
X exercise-legs (macos-latest, sdist) in 15m2s (ID 161470711463)
✓ exercise-legs (ubuntu-latest, wheel) in 1m13s (ID 161470711479)
X exercise-legs (macos-latest, wheel) in 15m1s (ID 161470711548)
✓ exercise-legs (ubuntu-latest, sdist) in 53s (ID 161470711556)
- stash in 0s (ID 161470713568)
✓ qualify-ci / prepare in 17s (ID 161470901373)
- qualify-ci / docs-build in 0s (ID 161470903154)
- qualify-ci / release-core-floor-smoke in 0s (ID 161470903540)
✓ qualify-ci / build-core / build-core in 10m19s (ID 161471169102)
✓ qualify-ci / ace-page-group-isolation in 1m45s (ID 161475305110)
✓ qualify-ci / lint in 5m6s (ID 161475305155)
✓ qualify-ci / visual-test in 33m45s (ID 161475305158)
✓ qualify-ci / perf-floors in 10m29s (ID 161475305261)
✓ qualify-ci / tutorial-tests in 50s (ID 161475305327)
* qualify-ci / test (3.13) (ID 161475305627)
  * Run tests
* qualify-ci / test (3.14) (ID 161475305629)
  * Run tests
* qualify-ci / test (3.12) (ID 161475305644)
  * Run tests (coverage leg)
- qualify-ci / test-shard in 0s (ID 161475307138)
X exercise in 24s (ID 161476662484)
  X Merge the legs into one exercise observation

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / build-core / build-core: .github#5

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0BNgxawAAAABdH+t/drxCToqogai5OfGOTEFYMzExMDAwMTE1MDIxAEVkZ2U=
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

* release/v0.20.0 Release · 52215736176
Triggered via workflow_dispatch about 1 hour ago

JOBS
✓ identity in 1m7s (ID 161469792369)
✓ build in 45s (ID 161470286428)
✓ qualify-prepare in 22s (ID 161470711415)
X exercise-legs (macos-latest, sdist) in 15m2s (ID 161470711463)
✓ exercise-legs (ubuntu-latest, wheel) in 1m13s (ID 161470711479)
X exercise-legs (macos-latest, wheel) in 15m1s (ID 161470711548)
✓ exercise-legs (ubuntu-latest, sdist) in 53s (ID 161470711556)
- stash in 0s (ID 161470713568)
✓ qualify-ci / prepare in 17s (ID 161470901373)
- qualify-ci / docs-build in 0s (ID 161470903154)
- qualify-ci / release-core-floor-smoke in 0s (ID 161470903540)
✓ qualify-ci / build-core / build-core in 10m19s (ID 161471169102)
✓ qualify-ci / ace-page-group-isolation in 1m45s (ID 161475305110)
✓ qualify-ci / lint in 5m6s (ID 161475305155)
✓ qualify-ci / visual-test in 33m45s (ID 161475305158)
✓ qualify-ci / perf-floors in 10m29s (ID 161475305261)
✓ qualify-ci / tutorial-tests in 50s (ID 161475305327)
* qualify-ci / test (3.13) (ID 161475305627)
  * Run tests
* qualify-ci / test (3.14) (ID 161475305629)
  * Run tests
* qualify-ci / test (3.12) (ID 161475305644)
  * Run tests (coverage leg)
- qualify-ci / test-shard in 0s (ID 161475307138)
X exercise in 24s (ID 161476662484)
  X Merge the legs into one exercise observation

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / build-core / build-core: .github#5

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0BNgxawAAAABdH+t/drxCToqogai5OfGOTEFYMzExMDAwMTE1MDIxAEVkZ2U=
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

* release/v0.20.0 Release · 52215736176
Triggered via workflow_dispatch about 1 hour ago

JOBS
✓ identity in 1m7s (ID 161469792369)
✓ build in 45s (ID 161470286428)
✓ qualify-prepare in 22s (ID 161470711415)
X exercise-legs (macos-latest, sdist) in 15m2s (ID 161470711463)
✓ exercise-legs (ubuntu-latest, wheel) in 1m13s (ID 161470711479)
X exercise-legs (macos-latest, wheel) in 15m1s (ID 161470711548)
✓ exercise-legs (ubuntu-latest, sdist) in 53s (ID 161470711556)
- stash in 0s (ID 161470713568)
✓ qualify-ci / prepare in 17s (ID 161470901373)
- qualify-ci / docs-build in 0s (ID 161470903154)
- qualify-ci / release-core-floor-smoke in 0s (ID 161470903540)
✓ qualify-ci / build-core / build-core in 10m19s (ID 161471169102)
✓ qualify-ci / ace-page-group-isolation in 1m45s (ID 161475305110)
✓ qualify-ci / lint in 5m6s (ID 161475305155)
✓ qualify-ci / visual-test in 33m45s (ID 161475305158)
✓ qualify-ci / perf-floors in 10m29s (ID 161475305261)
✓ qualify-ci / tutorial-tests in 50s (ID 161475305327)
* qualify-ci / test (3.13) (ID 161475305627)
  * Run tests
* qualify-ci / test (3.14) (ID 161475305629)
  * Run tests
* qualify-ci / test (3.12) (ID 161475305644)
  * Run tests (coverage leg)
- qualify-ci / test-shard in 0s (ID 161475307138)
X exercise in 24s (ID 161476662484)
  X Merge the legs into one exercise observation

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / build-core / build-core: .github#5

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0BNgxawAAAABdH+t/drxCToqogai5OfGOTEFYMzExMDAwMTE1MDIxAEVkZ2U=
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

* release/v0.20.0 Release · 52215736176
Triggered via workflow_dispatch about 1 hour ago

JOBS
✓ identity in 1m7s (ID 161469792369)
✓ build in 45s (ID 161470286428)
✓ qualify-prepare in 22s (ID 161470711415)
X exercise-legs (macos-latest, sdist) in 15m2s (ID 161470711463)
✓ exercise-legs (ubuntu-latest, wheel) in 1m13s (ID 161470711479)
X exercise-legs (macos-latest, wheel) in 15m1s (ID 161470711548)
✓ exercise-legs (ubuntu-latest, sdist) in 53s (ID 161470711556)
- stash in 0s (ID 161470713568)
✓ qualify-ci / prepare in 17s (ID 161470901373)
- qualify-ci / docs-build in 0s (ID 161470903154)
- qualify-ci / release-core-floor-smoke in 0s (ID 161470903540)
✓ qualify-ci / build-core / build-core in 10m19s (ID 161471169102)
✓ qualify-ci / ace-page-group-isolation in 1m45s (ID 161475305110)
✓ qualify-ci / lint in 5m6s (ID 161475305155)
✓ qualify-ci / visual-test in 33m45s (ID 161475305158)
✓ qualify-ci / perf-floors in 10m29s (ID 161475305261)
✓ qualify-ci / tutorial-tests in 50s (ID 161475305327)
* qualify-ci / test (3.13) (ID 161475305627)
  * Run tests
* qualify-ci / test (3.14) (ID 161475305629)
  * Run tests
* qualify-ci / test (3.12) (ID 161475305644)
  * Run tests (coverage leg)
- qualify-ci / test-shard in 0s (ID 161475307138)
X exercise in 24s (ID 161476662484)
  X Merge the legs into one exercise observation

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / build-core / build-core: .github#5

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0BNgxawAAAABdH+t/drxCToqogai5OfGOTEFYMzExMDAwMTE1MDIxAEVkZ2U=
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

* release/v0.20.0 Release · 52215736176
Triggered via workflow_dispatch about 1 hour ago

JOBS
✓ identity in 1m7s (ID 161469792369)
✓ build in 45s (ID 161470286428)
✓ qualify-prepare in 22s (ID 161470711415)
X exercise-legs (macos-latest, sdist) in 15m2s (ID 161470711463)
✓ exercise-legs (ubuntu-latest, wheel) in 1m13s (ID 161470711479)
X exercise-legs (macos-latest, wheel) in 15m1s (ID 161470711548)
✓ exercise-legs (ubuntu-latest, sdist) in 53s (ID 161470711556)
- stash in 0s (ID 161470713568)
✓ qualify-ci / prepare in 17s (ID 161470901373)
- qualify-ci / docs-build in 0s (ID 161470903154)
- qualify-ci / release-core-floor-smoke in 0s (ID 161470903540)
✓ qualify-ci / build-core / build-core in 10m19s (ID 161471169102)
✓ qualify-ci / ace-page-group-isolation in 1m45s (ID 161475305110)
✓ qualify-ci / lint in 5m6s (ID 161475305155)
✓ qualify-ci / visual-test in 33m45s (ID 161475305158)
✓ qualify-ci / perf-floors in 10m29s (ID 161475305261)
✓ qualify-ci / tutorial-tests in 50s (ID 161475305327)
* qualify-ci / test (3.13) (ID 161475305627)
  * Run tests
* qualify-ci / test (3.14) (ID 161475305629)
  * Run tests
* qualify-ci / test (3.12) (ID 161475305644)
  * Run tests (coverage leg)
- qualify-ci / test-shard in 0s (ID 161475307138)
X exercise in 24s (ID 161476662484)
  X Merge the legs into one exercise observation

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / build-core / build-core: .github#5

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0BNgxawAAAABdH+t/drxCToqogai5OfGOTEFYMzExMDAwMTE1MDIxAEVkZ2U=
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

* release/v0.20.0 Release · 52215736176
Triggered via workflow_dispatch about 1 hour ago

JOBS
✓ identity in 1m7s (ID 161469792369)
✓ build in 45s (ID 161470286428)
✓ qualify-prepare in 22s (ID 161470711415)
X exercise-legs (macos-latest, sdist) in 15m2s (ID 161470711463)
✓ exercise-legs (ubuntu-latest, wheel) in 1m13s (ID 161470711479)
X exercise-legs (macos-latest, wheel) in 15m1s (ID 161470711548)
✓ exercise-legs (ubuntu-latest, sdist) in 53s (ID 161470711556)
- stash in 0s (ID 161470713568)
✓ qualify-ci / prepare in 17s (ID 161470901373)
- qualify-ci / docs-build in 0s (ID 161470903154)
- qualify-ci / release-core-floor-smoke in 0s (ID 161470903540)
✓ qualify-ci / build-core / build-core in 10m19s (ID 161471169102)
✓ qualify-ci / ace-page-group-isolation in 1m45s (ID 161475305110)
✓ qualify-ci / lint in 5m6s (ID 161475305155)
✓ qualify-ci / visual-test in 33m45s (ID 161475305158)
✓ qualify-ci / perf-floors in 10m29s (ID 161475305261)
✓ qualify-ci / tutorial-tests in 50s (ID 161475305327)
* qualify-ci / test (3.13) (ID 161475305627)
  * Run tests
* qualify-ci / test (3.14) (ID 161475305629)
  * Run tests
* qualify-ci / test (3.12) (ID 161475305644)
  * Run tests (coverage leg)
- qualify-ci / test-shard in 0s (ID 161475307138)
X exercise in 24s (ID 161476662484)
  X Merge the legs into one exercise observation

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / build-core / build-core: .github#5

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0BNgxawAAAABdH+t/drxCToqogai5OfGOTEFYMzExMDAwMTE1MDIxAEVkZ2U=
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

* release/v0.20.0 Release · 52215736176
Triggered via workflow_dispatch about 1 hour ago

JOBS
✓ identity in 1m7s (ID 161469792369)
✓ build in 45s (ID 161470286428)
✓ qualify-prepare in 22s (ID 161470711415)
X exercise-legs (macos-latest, sdist) in 15m2s (ID 161470711463)
✓ exercise-legs (ubuntu-latest, wheel) in 1m13s (ID 161470711479)
X exercise-legs (macos-latest, wheel) in 15m1s (ID 161470711548)
✓ exercise-legs (ubuntu-latest, sdist) in 53s (ID 161470711556)
- stash in 0s (ID 161470713568)
✓ qualify-ci / prepare in 17s (ID 161470901373)
- qualify-ci / docs-build in 0s (ID 161470903154)
- qualify-ci / release-core-floor-smoke in 0s (ID 161470903540)
✓ qualify-ci / build-core / build-core in 10m19s (ID 161471169102)
✓ qualify-ci / ace-page-group-isolation in 1m45s (ID 161475305110)
✓ qualify-ci / lint in 5m6s (ID 161475305155)
✓ qualify-ci / visual-test in 33m45s (ID 161475305158)
✓ qualify-ci / perf-floors in 10m29s (ID 161475305261)
✓ qualify-ci / tutorial-tests in 50s (ID 161475305327)
* qualify-ci / test (3.13) (ID 161475305627)
  * Run tests
* qualify-ci / test (3.14) (ID 161475305629)
  * Run tests
* qualify-ci / test (3.12) (ID 161475305644)
  * Run tests (coverage leg)
- qualify-ci / test-shard in 0s (ID 161475307138)
X exercise in 24s (ID 161476662484)
  X Merge the legs into one exercise observation

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / build-core / build-core: .github#5

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0BNgxawAAAABdH+t/drxCToqogai5OfGOTEFYMzExMDAwMTE1MDIxAEVkZ2U=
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

* release/v0.20.0 Release · 52215736176
Triggered via workflow_dispatch about 1 hour ago

JOBS
✓ identity in 1m7s (ID 161469792369)
✓ build in 45s (ID 161470286428)
✓ qualify-prepare in 22s (ID 161470711415)
X exercise-legs (macos-latest, sdist) in 15m2s (ID 161470711463)
✓ exercise-legs (ubuntu-latest, wheel) in 1m13s (ID 161470711479)
X exercise-legs (macos-latest, wheel) in 15m1s (ID 161470711548)
✓ exercise-legs (ubuntu-latest, sdist) in 53s (ID 161470711556)
- stash in 0s (ID 161470713568)
✓ qualify-ci / prepare in 17s (ID 161470901373)
- qualify-ci / docs-build in 0s (ID 161470903154)
- qualify-ci / release-core-floor-smoke in 0s (ID 161470903540)
✓ qualify-ci / build-core / build-core in 10m19s (ID 161471169102)
✓ qualify-ci / ace-page-group-isolation in 1m45s (ID 161475305110)
✓ qualify-ci / lint in 5m6s (ID 161475305155)
✓ qualify-ci / visual-test in 33m45s (ID 161475305158)
✓ qualify-ci / perf-floors in 10m29s (ID 161475305261)
✓ qualify-ci / tutorial-tests in 50s (ID 161475305327)
* qualify-ci / test (3.13) (ID 161475305627)
  * Run tests
* qualify-ci / test (3.14) (ID 161475305629)
  * Run tests
* qualify-ci / test (3.12) (ID 161475305644)
  * Run tests (coverage leg)
- qualify-ci / test-shard in 0s (ID 161475307138)
X exercise in 24s (ID 161476662484)
  X Merge the legs into one exercise observation

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / build-core / build-core: .github#5

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0BNgxawAAAABdH+t/drxCToqogai5OfGOTEFYMzExMDAwMTE1MDIxAEVkZ2U=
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

* release/v0.20.0 Release · 52215736176
Triggered via workflow_dispatch about 1 hour ago

JOBS
✓ identity in 1m7s (ID 161469792369)
✓ build in 45s (ID 161470286428)
✓ qualify-prepare in 22s (ID 161470711415)
X exercise-legs (macos-latest, sdist) in 15m2s (ID 161470711463)
✓ exercise-legs (ubuntu-latest, wheel) in 1m13s (ID 161470711479)
X exercise-legs (macos-latest, wheel) in 15m1s (ID 161470711548)
✓ exercise-legs (ubuntu-latest, sdist) in 53s (ID 161470711556)
- stash in 0s (ID 161470713568)
✓ qualify-ci / prepare in 17s (ID 161470901373)
- qualify-ci / docs-build in 0s (ID 161470903154)
- qualify-ci / release-core-floor-smoke in 0s (ID 161470903540)
✓ qualify-ci / build-core / build-core in 10m19s (ID 161471169102)
✓ qualify-ci / ace-page-group-isolation in 1m45s (ID 161475305110)
✓ qualify-ci / lint in 5m6s (ID 161475305155)
✓ qualify-ci / visual-test in 33m45s (ID 161475305158)
✓ qualify-ci / perf-floors in 10m29s (ID 161475305261)
✓ qualify-ci / tutorial-tests in 50s (ID 161475305327)
* qualify-ci / test (3.13) (ID 161475305627)
  * Run tests
* qualify-ci / test (3.14) (ID 161475305629)
  * Run tests
* qualify-ci / test (3.12) (ID 161475305644)
  * Run tests (coverage leg)
- qualify-ci / test-shard in 0s (ID 161475307138)
X exercise in 24s (ID 161476662484)
  X Merge the legs into one exercise observation

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / build-core / build-core: .github#5

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0BNgxawAAAABdH+t/drxCToqogai5OfGOTEFYMzExMDAwMTE1MDIxAEVkZ2U=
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

* release/v0.20.0 Release · 52215736176
Triggered via workflow_dispatch about 1 hour ago

JOBS
✓ identity in 1m7s (ID 161469792369)
✓ build in 45s (ID 161470286428)
✓ qualify-prepare in 22s (ID 161470711415)
X exercise-legs (macos-latest, sdist) in 15m2s (ID 161470711463)
✓ exercise-legs (ubuntu-latest, wheel) in 1m13s (ID 161470711479)
X exercise-legs (macos-latest, wheel) in 15m1s (ID 161470711548)
✓ exercise-legs (ubuntu-latest, sdist) in 53s (ID 161470711556)
- stash in 0s (ID 161470713568)
✓ qualify-ci / prepare in 17s (ID 161470901373)
- qualify-ci / docs-build in 0s (ID 161470903154)
- qualify-ci / release-core-floor-smoke in 0s (ID 161470903540)
✓ qualify-ci / build-core / build-core in 10m19s (ID 161471169102)
✓ qualify-ci / ace-page-group-isolation in 1m45s (ID 161475305110)
✓ qualify-ci / lint in 5m6s (ID 161475305155)
✓ qualify-ci / visual-test in 33m45s (ID 161475305158)
✓ qualify-ci / perf-floors in 10m29s (ID 161475305261)
✓ qualify-ci / tutorial-tests in 50s (ID 161475305327)
* qualify-ci / test (3.13) (ID 161475305627)
  * Run tests
* qualify-ci / test (3.14) (ID 161475305629)
  * Run tests
* qualify-ci / test (3.12) (ID 161475305644)
  * Run tests (coverage leg)
- qualify-ci / test-shard in 0s (ID 161475307138)
X exercise in 24s (ID 161476662484)
  X Merge the legs into one exercise observation

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / build-core / build-core: .github#5

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0BNgxawAAAABdH+t/drxCToqogai5OfGOTEFYMzExMDAwMTE1MDIxAEVkZ2U=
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

* release/v0.20.0 Release · 52215736176
Triggered via workflow_dispatch about 1 hour ago

JOBS
✓ identity in 1m7s (ID 161469792369)
✓ build in 45s (ID 161470286428)
✓ qualify-prepare in 22s (ID 161470711415)
X exercise-legs (macos-latest, sdist) in 15m2s (ID 161470711463)
✓ exercise-legs (ubuntu-latest, wheel) in 1m13s (ID 161470711479)
X exercise-legs (macos-latest, wheel) in 15m1s (ID 161470711548)
✓ exercise-legs (ubuntu-latest, sdist) in 53s (ID 161470711556)
- stash in 0s (ID 161470713568)
✓ qualify-ci / prepare in 17s (ID 161470901373)
- qualify-ci / docs-build in 0s (ID 161470903154)
- qualify-ci / release-core-floor-smoke in 0s (ID 161470903540)
✓ qualify-ci / build-core / build-core in 10m19s (ID 161471169102)
✓ qualify-ci / ace-page-group-isolation in 1m45s (ID 161475305110)
✓ qualify-ci / lint in 5m6s (ID 161475305155)
✓ qualify-ci / visual-test in 33m45s (ID 161475305158)
✓ qualify-ci / perf-floors in 10m29s (ID 161475305261)
✓ qualify-ci / tutorial-tests in 50s (ID 161475305327)
* qualify-ci / test (3.13) (ID 161475305627)
  * Run tests
* qualify-ci / test (3.14) (ID 161475305629)
  * Run tests
* qualify-ci / test (3.12) (ID 161475305644)
  * Run tests (coverage leg)
- qualify-ci / test-shard in 0s (ID 161475307138)
X exercise in 24s (ID 161476662484)
  X Merge the legs into one exercise observation

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / build-core / build-core: .github#5

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0BNgxawAAAABdH+t/drxCToqogai5OfGOTEFYMzExMDAwMTE1MDIxAEVkZ2U=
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

* release/v0.20.0 Release · 52215736176
Triggered via workflow_dispatch about 1 hour ago

JOBS
✓ identity in 1m7s (ID 161469792369)
✓ build in 45s (ID 161470286428)
✓ qualify-prepare in 22s (ID 161470711415)
X exercise-legs (macos-latest, sdist) in 15m2s (ID 161470711463)
✓ exercise-legs (ubuntu-latest, wheel) in 1m13s (ID 161470711479)
X exercise-legs (macos-latest, wheel) in 15m1s (ID 161470711548)
✓ exercise-legs (ubuntu-latest, sdist) in 53s (ID 161470711556)
- stash in 0s (ID 161470713568)
✓ qualify-ci / prepare in 17s (ID 161470901373)
- qualify-ci / docs-build in 0s (ID 161470903154)
- qualify-ci / release-core-floor-smoke in 0s (ID 161470903540)
✓ qualify-ci / build-core / build-core in 10m19s (ID 161471169102)
✓ qualify-ci / ace-page-group-isolation in 1m45s (ID 161475305110)
✓ qualify-ci / lint in 5m6s (ID 161475305155)
✓ qualify-ci / visual-test in 33m45s (ID 161475305158)
✓ qualify-ci / perf-floors in 10m29s (ID 161475305261)
✓ qualify-ci / tutorial-tests in 50s (ID 161475305327)
* qualify-ci / test (3.13) (ID 161475305627)
  * Run tests
* qualify-ci / test (3.14) (ID 161475305629)
  * Run tests
* qualify-ci / test (3.12) (ID 161475305644)
  * Run tests (coverage leg)
- qualify-ci / test-shard in 0s (ID 161475307138)
X exercise in 24s (ID 161476662484)
  X Merge the legs into one exercise observation

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / build-core / build-core: .github#5

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0BNgxawAAAABdH+t/drxCToqogai5OfGOTEFYMzExMDAwMTE1MDIxAEVkZ2U=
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

* release/v0.20.0 Release · 52215736176
Triggered via workflow_dispatch about 1 hour ago

JOBS
✓ identity in 1m7s (ID 161469792369)
✓ build in 45s (ID 161470286428)
✓ qualify-prepare in 22s (ID 161470711415)
X exercise-legs (macos-latest, sdist) in 15m2s (ID 161470711463)
✓ exercise-legs (ubuntu-latest, wheel) in 1m13s (ID 161470711479)
X exercise-legs (macos-latest, wheel) in 15m1s (ID 161470711548)
✓ exercise-legs (ubuntu-latest, sdist) in 53s (ID 161470711556)
- stash in 0s (ID 161470713568)
✓ qualify-ci / prepare in 17s (ID 161470901373)
- qualify-ci / docs-build in 0s (ID 161470903154)
- qualify-ci / release-core-floor-smoke in 0s (ID 161470903540)
✓ qualify-ci / build-core / build-core in 10m19s (ID 161471169102)
✓ qualify-ci / ace-page-group-isolation in 1m45s (ID 161475305110)
✓ qualify-ci / lint in 5m6s (ID 161475305155)
✓ qualify-ci / visual-test in 33m45s (ID 161475305158)
✓ qualify-ci / perf-floors in 10m29s (ID 161475305261)
✓ qualify-ci / tutorial-tests in 50s (ID 161475305327)
* qualify-ci / test (3.13) (ID 161475305627)
  * Run tests
* qualify-ci / test (3.14) (ID 161475305629)
  * Run tests
* qualify-ci / test (3.12) (ID 161475305644)
  * Run tests (coverage leg)
- qualify-ci / test-shard in 0s (ID 161475307138)
X exercise in 24s (ID 161476662484)
  X Merge the legs into one exercise observation

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / build-core / build-core: .github#5

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0BNgxawAAAABdH+t/drxCToqogai5OfGOTEFYMzExMDAwMTE1MDIxAEVkZ2U=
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

* release/v0.20.0 Release · 52215736176
Triggered via workflow_dispatch about 1 hour ago

JOBS
✓ identity in 1m7s (ID 161469792369)
✓ build in 45s (ID 161470286428)
✓ qualify-prepare in 22s (ID 161470711415)
X exercise-legs (macos-latest, sdist) in 15m2s (ID 161470711463)
✓ exercise-legs (ubuntu-latest, wheel) in 1m13s (ID 161470711479)
X exercise-legs (macos-latest, wheel) in 15m1s (ID 161470711548)
✓ exercise-legs (ubuntu-latest, sdist) in 53s (ID 161470711556)
- stash in 0s (ID 161470713568)
✓ qualify-ci / prepare in 17s (ID 161470901373)
- qualify-ci / docs-build in 0s (ID 161470903154)
- qualify-ci / release-core-floor-smoke in 0s (ID 161470903540)
✓ qualify-ci / build-core / build-core in 10m19s (ID 161471169102)
✓ qualify-ci / ace-page-group-isolation in 1m45s (ID 161475305110)
✓ qualify-ci / lint in 5m6s (ID 161475305155)
✓ qualify-ci / visual-test in 33m45s (ID 161475305158)
✓ qualify-ci / perf-floors in 10m29s (ID 161475305261)
✓ qualify-ci / tutorial-tests in 50s (ID 161475305327)
* qualify-ci / test (3.13) (ID 161475305627)
  * Run tests
* qualify-ci / test (3.14) (ID 161475305629)
  * Run tests
* qualify-ci / test (3.12) (ID 161475305644)
  * Run tests (coverage leg)
- qualify-ci / test-shard in 0s (ID 161475307138)
X exercise in 24s (ID 161476662484)
  X Merge the legs into one exercise observation

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / build-core / build-core: .github#5

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0BNgxawAAAABdH+t/drxCToqogai5OfGOTEFYMzExMDAwMTE1MDIxAEVkZ2U=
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

* release/v0.20.0 Release · 52215736176
Triggered via workflow_dispatch about 1 hour ago

JOBS
✓ identity in 1m7s (ID 161469792369)
✓ build in 45s (ID 161470286428)
✓ qualify-prepare in 22s (ID 161470711415)
X exercise-legs (macos-latest, sdist) in 15m2s (ID 161470711463)
✓ exercise-legs (ubuntu-latest, wheel) in 1m13s (ID 161470711479)
X exercise-legs (macos-latest, wheel) in 15m1s (ID 161470711548)
✓ exercise-legs (ubuntu-latest, sdist) in 53s (ID 161470711556)
- stash in 0s (ID 161470713568)
✓ qualify-ci / prepare in 17s (ID 161470901373)
- qualify-ci / docs-build in 0s (ID 161470903154)
- qualify-ci / release-core-floor-smoke in 0s (ID 161470903540)
✓ qualify-ci / build-core / build-core in 10m19s (ID 161471169102)
✓ qualify-ci / ace-page-group-isolation in 1m45s (ID 161475305110)
✓ qualify-ci / lint in 5m6s (ID 161475305155)
✓ qualify-ci / visual-test in 33m45s (ID 161475305158)
✓ qualify-ci / perf-floors in 10m29s (ID 161475305261)
✓ qualify-ci / tutorial-tests in 50s (ID 161475305327)
* qualify-ci / test (3.13) (ID 161475305627)
  * Run tests
* qualify-ci / test (3.14) (ID 161475305629)
  * Run tests
* qualify-ci / test (3.12) (ID 161475305644)
  * Run tests (coverage leg)
- qualify-ci / test-shard in 0s (ID 161475307138)
X exercise in 24s (ID 161476662484)
  X Merge the legs into one exercise observation

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / build-core / build-core: .github#5

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0BNgxawAAAABdH+t/drxCToqogai5OfGOTEFYMzExMDAwMTE1MDIxAEVkZ2U=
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

* release/v0.20.0 Release · 52215736176
Triggered via workflow_dispatch about 1 hour ago

JOBS
✓ identity in 1m7s (ID 161469792369)
✓ build in 45s (ID 161470286428)
✓ qualify-prepare in 22s (ID 161470711415)
X exercise-legs (macos-latest, sdist) in 15m2s (ID 161470711463)
✓ exercise-legs (ubuntu-latest, wheel) in 1m13s (ID 161470711479)
X exercise-legs (macos-latest, wheel) in 15m1s (ID 161470711548)
✓ exercise-legs (ubuntu-latest, sdist) in 53s (ID 161470711556)
- stash in 0s (ID 161470713568)
✓ qualify-ci / prepare in 17s (ID 161470901373)
- qualify-ci / docs-build in 0s (ID 161470903154)
- qualify-ci / release-core-floor-smoke in 0s (ID 161470903540)
✓ qualify-ci / build-core / build-core in 10m19s (ID 161471169102)
✓ qualify-ci / ace-page-group-isolation in 1m45s (ID 161475305110)
✓ qualify-ci / lint in 5m6s (ID 161475305155)
✓ qualify-ci / visual-test in 33m45s (ID 161475305158)
✓ qualify-ci / perf-floors in 10m29s (ID 161475305261)
✓ qualify-ci / tutorial-tests in 50s (ID 161475305327)
* qualify-ci / test (3.13) (ID 161475305627)
  * Run tests
✓ qualify-ci / test (3.14) in 1h7m13s (ID 161475305629)
* qualify-ci / test (3.12) (ID 161475305644)
  * Run tests (coverage leg)
- qualify-ci / test-shard in 0s (ID 161475307138)
X exercise in 24s (ID 161476662484)
  X Merge the legs into one exercise observation

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / build-core / build-core: .github#5

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0BNgxawAAAABdH+t/drxCToqogai5OfGOTEFYMzExMDAwMTE1MDIxAEVkZ2U=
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

* release/v0.20.0 Release · 52215736176
Triggered via workflow_dispatch about 1 hour ago

JOBS
✓ identity in 1m7s (ID 161469792369)
✓ build in 45s (ID 161470286428)
✓ qualify-prepare in 22s (ID 161470711415)
X exercise-legs (macos-latest, sdist) in 15m2s (ID 161470711463)
✓ exercise-legs (ubuntu-latest, wheel) in 1m13s (ID 161470711479)
X exercise-legs (macos-latest, wheel) in 15m1s (ID 161470711548)
✓ exercise-legs (ubuntu-latest, sdist) in 53s (ID 161470711556)
- stash in 0s (ID 161470713568)
✓ qualify-ci / prepare in 17s (ID 161470901373)
- qualify-ci / docs-build in 0s (ID 161470903154)
- qualify-ci / release-core-floor-smoke in 0s (ID 161470903540)
✓ qualify-ci / build-core / build-core in 10m19s (ID 161471169102)
✓ qualify-ci / ace-page-group-isolation in 1m45s (ID 161475305110)
✓ qualify-ci / lint in 5m6s (ID 161475305155)
✓ qualify-ci / visual-test in 33m45s (ID 161475305158)
✓ qualify-ci / perf-floors in 10m29s (ID 161475305261)
✓ qualify-ci / tutorial-tests in 50s (ID 161475305327)
* qualify-ci / test (3.13) (ID 161475305627)
  * Run tests
✓ qualify-ci / test (3.14) in 1h7m13s (ID 161475305629)
* qualify-ci / test (3.12) (ID 161475305644)
  * Run tests (coverage leg)
- qualify-ci / test-shard in 0s (ID 161475307138)
X exercise in 24s (ID 161476662484)
  X Merge the legs into one exercise observation

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / build-core / build-core: .github#5

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0BNgxawAAAABdH+t/drxCToqogai5OfGOTEFYMzExMDAwMTE1MDIxAEVkZ2U=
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

* release/v0.20.0 Release · 52215736176
Triggered via workflow_dispatch about 1 hour ago

JOBS
✓ identity in 1m7s (ID 161469792369)
✓ build in 45s (ID 161470286428)
✓ qualify-prepare in 22s (ID 161470711415)
X exercise-legs (macos-latest, sdist) in 15m2s (ID 161470711463)
✓ exercise-legs (ubuntu-latest, wheel) in 1m13s (ID 161470711479)
X exercise-legs (macos-latest, wheel) in 15m1s (ID 161470711548)
✓ exercise-legs (ubuntu-latest, sdist) in 53s (ID 161470711556)
- stash in 0s (ID 161470713568)
✓ qualify-ci / prepare in 17s (ID 161470901373)
- qualify-ci / docs-build in 0s (ID 161470903154)
- qualify-ci / release-core-floor-smoke in 0s (ID 161470903540)
✓ qualify-ci / build-core / build-core in 10m19s (ID 161471169102)
✓ qualify-ci / ace-page-group-isolation in 1m45s (ID 161475305110)
✓ qualify-ci / lint in 5m6s (ID 161475305155)
✓ qualify-ci / visual-test in 33m45s (ID 161475305158)
✓ qualify-ci / perf-floors in 10m29s (ID 161475305261)
✓ qualify-ci / tutorial-tests in 50s (ID 161475305327)
* qualify-ci / test (3.13) (ID 161475305627)
  * Run tests
✓ qualify-ci / test (3.14) in 1h7m13s (ID 161475305629)
* qualify-ci / test (3.12) (ID 161475305644)
  * Run tests (coverage leg)
- qualify-ci / test-shard in 0s (ID 161475307138)
X exercise in 24s (ID 161476662484)
  X Merge the legs into one exercise observation

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / build-core / build-core: .github#5

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0BNgxawAAAABdH+t/drxCToqogai5OfGOTEFYMzExMDAwMTE1MDIxAEVkZ2U=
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

* release/v0.20.0 Release · 52215736176
Triggered via workflow_dispatch about 1 hour ago

JOBS
✓ identity in 1m7s (ID 161469792369)
✓ build in 45s (ID 161470286428)
✓ qualify-prepare in 22s (ID 161470711415)
X exercise-legs (macos-latest, sdist) in 15m2s (ID 161470711463)
✓ exercise-legs (ubuntu-latest, wheel) in 1m13s (ID 161470711479)
X exercise-legs (macos-latest, wheel) in 15m1s (ID 161470711548)
✓ exercise-legs (ubuntu-latest, sdist) in 53s (ID 161470711556)
- stash in 0s (ID 161470713568)
✓ qualify-ci / prepare in 17s (ID 161470901373)
- qualify-ci / docs-build in 0s (ID 161470903154)
- qualify-ci / release-core-floor-smoke in 0s (ID 161470903540)
✓ qualify-ci / build-core / build-core in 10m19s (ID 161471169102)
✓ qualify-ci / ace-page-group-isolation in 1m45s (ID 161475305110)
✓ qualify-ci / lint in 5m6s (ID 161475305155)
✓ qualify-ci / visual-test in 33m45s (ID 161475305158)
✓ qualify-ci / perf-floors in 10m29s (ID 161475305261)
✓ qualify-ci / tutorial-tests in 50s (ID 161475305327)
* qualify-ci / test (3.13) (ID 161475305627)
  * Run tests
✓ qualify-ci / test (3.14) in 1h7m13s (ID 161475305629)
* qualify-ci / test (3.12) (ID 161475305644)
  * Run tests (coverage leg)
- qualify-ci / test-shard in 0s (ID 161475307138)
X exercise in 24s (ID 161476662484)
  X Merge the legs into one exercise observation

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / build-core / build-core: .github#5

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0BNgxawAAAABdH+t/drxCToqogai5OfGOTEFYMzExMDAwMTE1MDIxAEVkZ2U=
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

* release/v0.20.0 Release · 52215736176
Triggered via workflow_dispatch about 1 hour ago

JOBS
✓ identity in 1m7s (ID 161469792369)
✓ build in 45s (ID 161470286428)
✓ qualify-prepare in 22s (ID 161470711415)
X exercise-legs (macos-latest, sdist) in 15m2s (ID 161470711463)
✓ exercise-legs (ubuntu-latest, wheel) in 1m13s (ID 161470711479)
X exercise-legs (macos-latest, wheel) in 15m1s (ID 161470711548)
✓ exercise-legs (ubuntu-latest, sdist) in 53s (ID 161470711556)
- stash in 0s (ID 161470713568)
✓ qualify-ci / prepare in 17s (ID 161470901373)
- qualify-ci / docs-build in 0s (ID 161470903154)
- qualify-ci / release-core-floor-smoke in 0s (ID 161470903540)
✓ qualify-ci / build-core / build-core in 10m19s (ID 161471169102)
✓ qualify-ci / ace-page-group-isolation in 1m45s (ID 161475305110)
✓ qualify-ci / lint in 5m6s (ID 161475305155)
✓ qualify-ci / visual-test in 33m45s (ID 161475305158)
✓ qualify-ci / perf-floors in 10m29s (ID 161475305261)
✓ qualify-ci / tutorial-tests in 50s (ID 161475305327)
* qualify-ci / test (3.13) (ID 161475305627)
  * Run tests
✓ qualify-ci / test (3.14) in 1h7m13s (ID 161475305629)
* qualify-ci / test (3.12) (ID 161475305644)
  * Run tests (coverage leg)
- qualify-ci / test-shard in 0s (ID 161475307138)
X exercise in 24s (ID 161476662484)
  X Merge the legs into one exercise observation

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / build-core / build-core: .github#5

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0BNgxawAAAABdH+t/drxCToqogai5OfGOTEFYMzExMDAwMTE1MDIxAEVkZ2U=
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

* release/v0.20.0 Release · 52215736176
Triggered via workflow_dispatch about 1 hour ago

JOBS
✓ identity in 1m7s (ID 161469792369)
✓ build in 45s (ID 161470286428)
✓ qualify-prepare in 22s (ID 161470711415)
X exercise-legs (macos-latest, sdist) in 15m2s (ID 161470711463)
✓ exercise-legs (ubuntu-latest, wheel) in 1m13s (ID 161470711479)
X exercise-legs (macos-latest, wheel) in 15m1s (ID 161470711548)
✓ exercise-legs (ubuntu-latest, sdist) in 53s (ID 161470711556)
- stash in 0s (ID 161470713568)
✓ qualify-ci / prepare in 17s (ID 161470901373)
- qualify-ci / docs-build in 0s (ID 161470903154)
- qualify-ci / release-core-floor-smoke in 0s (ID 161470903540)
✓ qualify-ci / build-core / build-core in 10m19s (ID 161471169102)
✓ qualify-ci / ace-page-group-isolation in 1m45s (ID 161475305110)
✓ qualify-ci / lint in 5m6s (ID 161475305155)
✓ qualify-ci / visual-test in 33m45s (ID 161475305158)
✓ qualify-ci / perf-floors in 10m29s (ID 161475305261)
✓ qualify-ci / tutorial-tests in 50s (ID 161475305327)
* qualify-ci / test (3.13) (ID 161475305627)
  * Run tests
✓ qualify-ci / test (3.14) in 1h7m13s (ID 161475305629)
* qualify-ci / test (3.12) (ID 161475305644)
  * Run tests (coverage leg)
- qualify-ci / test-shard in 0s (ID 161475307138)
X exercise in 24s (ID 161476662484)
  X Merge the legs into one exercise observation

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / build-core / build-core: .github#5

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0BNgxawAAAABdH+t/drxCToqogai5OfGOTEFYMzExMDAwMTE1MDIxAEVkZ2U=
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

* release/v0.20.0 Release · 52215736176
Triggered via workflow_dispatch about 1 hour ago

JOBS
✓ identity in 1m7s (ID 161469792369)
✓ build in 45s (ID 161470286428)
✓ qualify-prepare in 22s (ID 161470711415)
X exercise-legs (macos-latest, sdist) in 15m2s (ID 161470711463)
✓ exercise-legs (ubuntu-latest, wheel) in 1m13s (ID 161470711479)
X exercise-legs (macos-latest, wheel) in 15m1s (ID 161470711548)
✓ exercise-legs (ubuntu-latest, sdist) in 53s (ID 161470711556)
- stash in 0s (ID 161470713568)
✓ qualify-ci / prepare in 17s (ID 161470901373)
- qualify-ci / docs-build in 0s (ID 161470903154)
- qualify-ci / release-core-floor-smoke in 0s (ID 161470903540)
✓ qualify-ci / build-core / build-core in 10m19s (ID 161471169102)
✓ qualify-ci / ace-page-group-isolation in 1m45s (ID 161475305110)
✓ qualify-ci / lint in 5m6s (ID 161475305155)
✓ qualify-ci / visual-test in 33m45s (ID 161475305158)
✓ qualify-ci / perf-floors in 10m29s (ID 161475305261)
✓ qualify-ci / tutorial-tests in 50s (ID 161475305327)
* qualify-ci / test (3.13) (ID 161475305627)
  * Run tests
✓ qualify-ci / test (3.14) in 1h7m13s (ID 161475305629)
* qualify-ci / test (3.12) (ID 161475305644)
  * Run tests (coverage leg)
- qualify-ci / test-shard in 0s (ID 161475307138)
X exercise in 24s (ID 161476662484)
  X Merge the legs into one exercise observation

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / build-core / build-core: .github#5

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0BNgxawAAAABdH+t/drxCToqogai5OfGOTEFYMzExMDAwMTE1MDIxAEVkZ2U=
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

* release/v0.20.0 Release · 52215736176
Triggered via workflow_dispatch about 1 hour ago

JOBS
✓ identity in 1m7s (ID 161469792369)
✓ build in 45s (ID 161470286428)
✓ qualify-prepare in 22s (ID 161470711415)
X exercise-legs (macos-latest, sdist) in 15m2s (ID 161470711463)
✓ exercise-legs (ubuntu-latest, wheel) in 1m13s (ID 161470711479)
X exercise-legs (macos-latest, wheel) in 15m1s (ID 161470711548)
✓ exercise-legs (ubuntu-latest, sdist) in 53s (ID 161470711556)
- stash in 0s (ID 161470713568)
✓ qualify-ci / prepare in 17s (ID 161470901373)
- qualify-ci / docs-build in 0s (ID 161470903154)
- qualify-ci / release-core-floor-smoke in 0s (ID 161470903540)
✓ qualify-ci / build-core / build-core in 10m19s (ID 161471169102)
✓ qualify-ci / ace-page-group-isolation in 1m45s (ID 161475305110)
✓ qualify-ci / lint in 5m6s (ID 161475305155)
✓ qualify-ci / visual-test in 33m45s (ID 161475305158)
✓ qualify-ci / perf-floors in 10m29s (ID 161475305261)
✓ qualify-ci / tutorial-tests in 50s (ID 161475305327)
* qualify-ci / test (3.13) (ID 161475305627)
  * Run tests
✓ qualify-ci / test (3.14) in 1h7m13s (ID 161475305629)
* qualify-ci / test (3.12) (ID 161475305644)
  * Run tests (coverage leg)
- qualify-ci / test-shard in 0s (ID 161475307138)
X exercise in 24s (ID 161476662484)
  X Merge the legs into one exercise observation

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / build-core / build-core: .github#5

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0BNgxawAAAABdH+t/drxCToqogai5OfGOTEFYMzExMDAwMTE1MDIxAEVkZ2U=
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

* release/v0.20.0 Release · 52215736176
Triggered via workflow_dispatch about 1 hour ago

JOBS
✓ identity in 1m7s (ID 161469792369)
✓ build in 45s (ID 161470286428)
✓ qualify-prepare in 22s (ID 161470711415)
X exercise-legs (macos-latest, sdist) in 15m2s (ID 161470711463)
✓ exercise-legs (ubuntu-latest, wheel) in 1m13s (ID 161470711479)
X exercise-legs (macos-latest, wheel) in 15m1s (ID 161470711548)
✓ exercise-legs (ubuntu-latest, sdist) in 53s (ID 161470711556)
- stash in 0s (ID 161470713568)
✓ qualify-ci / prepare in 17s (ID 161470901373)
- qualify-ci / docs-build in 0s (ID 161470903154)
- qualify-ci / release-core-floor-smoke in 0s (ID 161470903540)
✓ qualify-ci / build-core / build-core in 10m19s (ID 161471169102)
✓ qualify-ci / ace-page-group-isolation in 1m45s (ID 161475305110)
✓ qualify-ci / lint in 5m6s (ID 161475305155)
✓ qualify-ci / visual-test in 33m45s (ID 161475305158)
✓ qualify-ci / perf-floors in 10m29s (ID 161475305261)
✓ qualify-ci / tutorial-tests in 50s (ID 161475305327)
* qualify-ci / test (3.13) (ID 161475305627)
  * Run tests
✓ qualify-ci / test (3.14) in 1h7m13s (ID 161475305629)
* qualify-ci / test (3.12) (ID 161475305644)
  * Run tests (coverage leg)
- qualify-ci / test-shard in 0s (ID 161475307138)
X exercise in 24s (ID 161476662484)
  X Merge the legs into one exercise observation

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / build-core / build-core: .github#5

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0BNgxawAAAABdH+t/drxCToqogai5OfGOTEFYMzExMDAwMTE1MDIxAEVkZ2U=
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

* release/v0.20.0 Release · 52215736176
Triggered via workflow_dispatch about 1 hour ago

JOBS
✓ identity in 1m7s (ID 161469792369)
✓ build in 45s (ID 161470286428)
✓ qualify-prepare in 22s (ID 161470711415)
X exercise-legs (macos-latest, sdist) in 15m2s (ID 161470711463)
✓ exercise-legs (ubuntu-latest, wheel) in 1m13s (ID 161470711479)
X exercise-legs (macos-latest, wheel) in 15m1s (ID 161470711548)
✓ exercise-legs (ubuntu-latest, sdist) in 53s (ID 161470711556)
- stash in 0s (ID 161470713568)
✓ qualify-ci / prepare in 17s (ID 161470901373)
- qualify-ci / docs-build in 0s (ID 161470903154)
- qualify-ci / release-core-floor-smoke in 0s (ID 161470903540)
✓ qualify-ci / build-core / build-core in 10m19s (ID 161471169102)
✓ qualify-ci / ace-page-group-isolation in 1m45s (ID 161475305110)
✓ qualify-ci / lint in 5m6s (ID 161475305155)
✓ qualify-ci / visual-test in 33m45s (ID 161475305158)
✓ qualify-ci / perf-floors in 10m29s (ID 161475305261)
✓ qualify-ci / tutorial-tests in 50s (ID 161475305327)
* qualify-ci / test (3.13) (ID 161475305627)
  * Run tests
✓ qualify-ci / test (3.14) in 1h7m13s (ID 161475305629)
* qualify-ci / test (3.12) (ID 161475305644)
  * Run tests (coverage leg)
- qualify-ci / test-shard in 0s (ID 161475307138)
X exercise in 24s (ID 161476662484)
  X Merge the legs into one exercise observation

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / build-core / build-core: .github#5

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0BNgxawAAAABdH+t/drxCToqogai5OfGOTEFYMzExMDAwMTE1MDIxAEVkZ2U=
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

* release/v0.20.0 Release · 52215736176
Triggered via workflow_dispatch about 1 hour ago

JOBS
✓ identity in 1m7s (ID 161469792369)
✓ build in 45s (ID 161470286428)
✓ qualify-prepare in 22s (ID 161470711415)
X exercise-legs (macos-latest, sdist) in 15m2s (ID 161470711463)
✓ exercise-legs (ubuntu-latest, wheel) in 1m13s (ID 161470711479)
X exercise-legs (macos-latest, wheel) in 15m1s (ID 161470711548)
✓ exercise-legs (ubuntu-latest, sdist) in 53s (ID 161470711556)
- stash in 0s (ID 161470713568)
✓ qualify-ci / prepare in 17s (ID 161470901373)
- qualify-ci / docs-build in 0s (ID 161470903154)
- qualify-ci / release-core-floor-smoke in 0s (ID 161470903540)
✓ qualify-ci / build-core / build-core in 10m19s (ID 161471169102)
✓ qualify-ci / ace-page-group-isolation in 1m45s (ID 161475305110)
✓ qualify-ci / lint in 5m6s (ID 161475305155)
✓ qualify-ci / visual-test in 33m45s (ID 161475305158)
✓ qualify-ci / perf-floors in 10m29s (ID 161475305261)
✓ qualify-ci / tutorial-tests in 50s (ID 161475305327)
* qualify-ci / test (3.13) (ID 161475305627)
  * Run tests
✓ qualify-ci / test (3.14) in 1h7m13s (ID 161475305629)
* qualify-ci / test (3.12) (ID 161475305644)
  * Run tests (coverage leg)
- qualify-ci / test-shard in 0s (ID 161475307138)
X exercise in 24s (ID 161476662484)
  X Merge the legs into one exercise observation

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / build-core / build-core: .github#5

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0BNgxawAAAABdH+t/drxCToqogai5OfGOTEFYMzExMDAwMTE1MDIxAEVkZ2U=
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

* release/v0.20.0 Release · 52215736176
Triggered via workflow_dispatch about 1 hour ago

JOBS
✓ identity in 1m7s (ID 161469792369)
✓ build in 45s (ID 161470286428)
✓ qualify-prepare in 22s (ID 161470711415)
X exercise-legs (macos-latest, sdist) in 15m2s (ID 161470711463)
✓ exercise-legs (ubuntu-latest, wheel) in 1m13s (ID 161470711479)
X exercise-legs (macos-latest, wheel) in 15m1s (ID 161470711548)
✓ exercise-legs (ubuntu-latest, sdist) in 53s (ID 161470711556)
- stash in 0s (ID 161470713568)
✓ qualify-ci / prepare in 17s (ID 161470901373)
- qualify-ci / docs-build in 0s (ID 161470903154)
- qualify-ci / release-core-floor-smoke in 0s (ID 161470903540)
✓ qualify-ci / build-core / build-core in 10m19s (ID 161471169102)
✓ qualify-ci / ace-page-group-isolation in 1m45s (ID 161475305110)
✓ qualify-ci / lint in 5m6s (ID 161475305155)
✓ qualify-ci / visual-test in 33m45s (ID 161475305158)
✓ qualify-ci / perf-floors in 10m29s (ID 161475305261)
✓ qualify-ci / tutorial-tests in 50s (ID 161475305327)
* qualify-ci / test (3.13) (ID 161475305627)
  * Run tests
✓ qualify-ci / test (3.14) in 1h7m13s (ID 161475305629)
* qualify-ci / test (3.12) (ID 161475305644)
  * Run tests (coverage leg)
- qualify-ci / test-shard in 0s (ID 161475307138)
X exercise in 24s (ID 161476662484)
  X Merge the legs into one exercise observation

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / build-core / build-core: .github#5

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0BNgxawAAAABdH+t/drxCToqogai5OfGOTEFYMzExMDAwMTE1MDIxAEVkZ2U=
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

* release/v0.20.0 Release · 52215736176
Triggered via workflow_dispatch about 1 hour ago

JOBS
✓ identity in 1m7s (ID 161469792369)
✓ build in 45s (ID 161470286428)
✓ qualify-prepare in 22s (ID 161470711415)
X exercise-legs (macos-latest, sdist) in 15m2s (ID 161470711463)
✓ exercise-legs (ubuntu-latest, wheel) in 1m13s (ID 161470711479)
X exercise-legs (macos-latest, wheel) in 15m1s (ID 161470711548)
✓ exercise-legs (ubuntu-latest, sdist) in 53s (ID 161470711556)
- stash in 0s (ID 161470713568)
✓ qualify-ci / prepare in 17s (ID 161470901373)
- qualify-ci / docs-build in 0s (ID 161470903154)
- qualify-ci / release-core-floor-smoke in 0s (ID 161470903540)
✓ qualify-ci / build-core / build-core in 10m19s (ID 161471169102)
✓ qualify-ci / ace-page-group-isolation in 1m45s (ID 161475305110)
✓ qualify-ci / lint in 5m6s (ID 161475305155)
✓ qualify-ci / visual-test in 33m45s (ID 161475305158)
✓ qualify-ci / perf-floors in 10m29s (ID 161475305261)
✓ qualify-ci / tutorial-tests in 50s (ID 161475305327)
* qualify-ci / test (3.13) (ID 161475305627)
  * Run tests
✓ qualify-ci / test (3.14) in 1h7m13s (ID 161475305629)
* qualify-ci / test (3.12) (ID 161475305644)
  * Run tests (coverage leg)
- qualify-ci / test-shard in 0s (ID 161475307138)
X exercise in 24s (ID 161476662484)
  X Merge the legs into one exercise observation

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / build-core / build-core: .github#5

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0BNgxawAAAABdH+t/drxCToqogai5OfGOTEFYMzExMDAwMTE1MDIxAEVkZ2U=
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

* release/v0.20.0 Release · 52215736176
Triggered via workflow_dispatch about 1 hour ago

JOBS
✓ identity in 1m7s (ID 161469792369)
✓ build in 45s (ID 161470286428)
✓ qualify-prepare in 22s (ID 161470711415)
X exercise-legs (macos-latest, sdist) in 15m2s (ID 161470711463)
✓ exercise-legs (ubuntu-latest, wheel) in 1m13s (ID 161470711479)
X exercise-legs (macos-latest, wheel) in 15m1s (ID 161470711548)
✓ exercise-legs (ubuntu-latest, sdist) in 53s (ID 161470711556)
- stash in 0s (ID 161470713568)
✓ qualify-ci / prepare in 17s (ID 161470901373)
- qualify-ci / docs-build in 0s (ID 161470903154)
- qualify-ci / release-core-floor-smoke in 0s (ID 161470903540)
✓ qualify-ci / build-core / build-core in 10m19s (ID 161471169102)
✓ qualify-ci / ace-page-group-isolation in 1m45s (ID 161475305110)
✓ qualify-ci / lint in 5m6s (ID 161475305155)
✓ qualify-ci / visual-test in 33m45s (ID 161475305158)
✓ qualify-ci / perf-floors in 10m29s (ID 161475305261)
✓ qualify-ci / tutorial-tests in 50s (ID 161475305327)
* qualify-ci / test (3.13) (ID 161475305627)
  * Run tests
✓ qualify-ci / test (3.14) in 1h7m13s (ID 161475305629)
* qualify-ci / test (3.12) (ID 161475305644)
  * Run tests (coverage leg)
- qualify-ci / test-shard in 0s (ID 161475307138)
X exercise in 24s (ID 161476662484)
  X Merge the legs into one exercise observation

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / build-core / build-core: .github#5

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0BNgxawAAAABdH+t/drxCToqogai5OfGOTEFYMzExMDAwMTE1MDIxAEVkZ2U=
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

* release/v0.20.0 Release · 52215736176
Triggered via workflow_dispatch about 1 hour ago

JOBS
✓ identity in 1m7s (ID 161469792369)
✓ build in 45s (ID 161470286428)
✓ qualify-prepare in 22s (ID 161470711415)
X exercise-legs (macos-latest, sdist) in 15m2s (ID 161470711463)
✓ exercise-legs (ubuntu-latest, wheel) in 1m13s (ID 161470711479)
X exercise-legs (macos-latest, wheel) in 15m1s (ID 161470711548)
✓ exercise-legs (ubuntu-latest, sdist) in 53s (ID 161470711556)
- stash in 0s (ID 161470713568)
✓ qualify-ci / prepare in 17s (ID 161470901373)
- qualify-ci / docs-build in 0s (ID 161470903154)
- qualify-ci / release-core-floor-smoke in 0s (ID 161470903540)
✓ qualify-ci / build-core / build-core in 10m19s (ID 161471169102)
✓ qualify-ci / ace-page-group-isolation in 1m45s (ID 161475305110)
✓ qualify-ci / lint in 5m6s (ID 161475305155)
✓ qualify-ci / visual-test in 33m45s (ID 161475305158)
✓ qualify-ci / perf-floors in 10m29s (ID 161475305261)
✓ qualify-ci / tutorial-tests in 50s (ID 161475305327)
* qualify-ci / test (3.13) (ID 161475305627)
  * Run tests
✓ qualify-ci / test (3.14) in 1h7m13s (ID 161475305629)
* qualify-ci / test (3.12) (ID 161475305644)
  * Run tests (coverage leg)
- qualify-ci / test-shard in 0s (ID 161475307138)
X exercise in 24s (ID 161476662484)
  X Merge the legs into one exercise observation

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / build-core / build-core: .github#5

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0BNgxawAAAABdH+t/drxCToqogai5OfGOTEFYMzExMDAwMTE1MDIxAEVkZ2U=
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

* release/v0.20.0 Release · 52215736176
Triggered via workflow_dispatch about 1 hour ago

JOBS
✓ identity in 1m7s (ID 161469792369)
✓ build in 45s (ID 161470286428)
✓ qualify-prepare in 22s (ID 161470711415)
X exercise-legs (macos-latest, sdist) in 15m2s (ID 161470711463)
✓ exercise-legs (ubuntu-latest, wheel) in 1m13s (ID 161470711479)
X exercise-legs (macos-latest, wheel) in 15m1s (ID 161470711548)
✓ exercise-legs (ubuntu-latest, sdist) in 53s (ID 161470711556)
- stash in 0s (ID 161470713568)
✓ qualify-ci / prepare in 17s (ID 161470901373)
- qualify-ci / docs-build in 0s (ID 161470903154)
- qualify-ci / release-core-floor-smoke in 0s (ID 161470903540)
✓ qualify-ci / build-core / build-core in 10m19s (ID 161471169102)
✓ qualify-ci / ace-page-group-isolation in 1m45s (ID 161475305110)
✓ qualify-ci / lint in 5m6s (ID 161475305155)
✓ qualify-ci / visual-test in 33m45s (ID 161475305158)
✓ qualify-ci / perf-floors in 10m29s (ID 161475305261)
✓ qualify-ci / tutorial-tests in 50s (ID 161475305327)
* qualify-ci / test (3.13) (ID 161475305627)
  * Run tests
✓ qualify-ci / test (3.14) in 1h7m13s (ID 161475305629)
* qualify-ci / test (3.12) (ID 161475305644)
  * Run tests (coverage leg)
- qualify-ci / test-shard in 0s (ID 161475307138)
X exercise in 24s (ID 161476662484)
  X Merge the legs into one exercise observation

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / build-core / build-core: .github#5

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0BNgxawAAAABdH+t/drxCToqogai5OfGOTEFYMzExMDAwMTE1MDIxAEVkZ2U=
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

* release/v0.20.0 Release · 52215736176
Triggered via workflow_dispatch about 1 hour ago

JOBS
✓ identity in 1m7s (ID 161469792369)
✓ build in 45s (ID 161470286428)
✓ qualify-prepare in 22s (ID 161470711415)
X exercise-legs (macos-latest, sdist) in 15m2s (ID 161470711463)
✓ exercise-legs (ubuntu-latest, wheel) in 1m13s (ID 161470711479)
X exercise-legs (macos-latest, wheel) in 15m1s (ID 161470711548)
✓ exercise-legs (ubuntu-latest, sdist) in 53s (ID 161470711556)
- stash in 0s (ID 161470713568)
✓ qualify-ci / prepare in 17s (ID 161470901373)
- qualify-ci / docs-build in 0s (ID 161470903154)
- qualify-ci / release-core-floor-smoke in 0s (ID 161470903540)
✓ qualify-ci / build-core / build-core in 10m19s (ID 161471169102)
✓ qualify-ci / ace-page-group-isolation in 1m45s (ID 161475305110)
✓ qualify-ci / lint in 5m6s (ID 161475305155)
✓ qualify-ci / visual-test in 33m45s (ID 161475305158)
✓ qualify-ci / perf-floors in 10m29s (ID 161475305261)
✓ qualify-ci / tutorial-tests in 50s (ID 161475305327)
✓ qualify-ci / test (3.13) in 1h23m40s (ID 161475305627)
✓ qualify-ci / test (3.14) in 1h7m13s (ID 161475305629)
* qualify-ci / test (3.12) (ID 161475305644)
  * Run tests (coverage leg)
- qualify-ci / test-shard in 0s (ID 161475307138)
X exercise in 24s (ID 161476662484)
  X Merge the legs into one exercise observation

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / build-core / build-core: .github#5

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0BNgxawAAAABdH+t/drxCToqogai5OfGOTEFYMzExMDAwMTE1MDIxAEVkZ2U=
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

* release/v0.20.0 Release · 52215736176
Triggered via workflow_dispatch about 1 hour ago

JOBS
✓ identity in 1m7s (ID 161469792369)
✓ build in 45s (ID 161470286428)
✓ qualify-prepare in 22s (ID 161470711415)
X exercise-legs (macos-latest, sdist) in 15m2s (ID 161470711463)
✓ exercise-legs (ubuntu-latest, wheel) in 1m13s (ID 161470711479)
X exercise-legs (macos-latest, wheel) in 15m1s (ID 161470711548)
✓ exercise-legs (ubuntu-latest, sdist) in 53s (ID 161470711556)
- stash in 0s (ID 161470713568)
✓ qualify-ci / prepare in 17s (ID 161470901373)
- qualify-ci / docs-build in 0s (ID 161470903154)
- qualify-ci / release-core-floor-smoke in 0s (ID 161470903540)
✓ qualify-ci / build-core / build-core in 10m19s (ID 161471169102)
✓ qualify-ci / ace-page-group-isolation in 1m45s (ID 161475305110)
✓ qualify-ci / lint in 5m6s (ID 161475305155)
✓ qualify-ci / visual-test in 33m45s (ID 161475305158)
✓ qualify-ci / perf-floors in 10m29s (ID 161475305261)
✓ qualify-ci / tutorial-tests in 50s (ID 161475305327)
✓ qualify-ci / test (3.13) in 1h23m40s (ID 161475305627)
✓ qualify-ci / test (3.14) in 1h7m13s (ID 161475305629)
* qualify-ci / test (3.12) (ID 161475305644)
  * Run tests (coverage leg)
- qualify-ci / test-shard in 0s (ID 161475307138)
X exercise in 24s (ID 161476662484)
  X Merge the legs into one exercise observation

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / build-core / build-core: .github#5

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0BNgxawAAAABdH+t/drxCToqogai5OfGOTEFYMzExMDAwMTE1MDIxAEVkZ2U=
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

* release/v0.20.0 Release · 52215736176
Triggered via workflow_dispatch about 1 hour ago

JOBS
✓ identity in 1m7s (ID 161469792369)
✓ build in 45s (ID 161470286428)
✓ qualify-prepare in 22s (ID 161470711415)
X exercise-legs (macos-latest, sdist) in 15m2s (ID 161470711463)
✓ exercise-legs (ubuntu-latest, wheel) in 1m13s (ID 161470711479)
X exercise-legs (macos-latest, wheel) in 15m1s (ID 161470711548)
✓ exercise-legs (ubuntu-latest, sdist) in 53s (ID 161470711556)
- stash in 0s (ID 161470713568)
✓ qualify-ci / prepare in 17s (ID 161470901373)
- qualify-ci / docs-build in 0s (ID 161470903154)
- qualify-ci / release-core-floor-smoke in 0s (ID 161470903540)
✓ qualify-ci / build-core / build-core in 10m19s (ID 161471169102)
✓ qualify-ci / ace-page-group-isolation in 1m45s (ID 161475305110)
✓ qualify-ci / lint in 5m6s (ID 161475305155)
✓ qualify-ci / visual-test in 33m45s (ID 161475305158)
✓ qualify-ci / perf-floors in 10m29s (ID 161475305261)
✓ qualify-ci / tutorial-tests in 50s (ID 161475305327)
✓ qualify-ci / test (3.13) in 1h23m40s (ID 161475305627)
✓ qualify-ci / test (3.14) in 1h7m13s (ID 161475305629)
* qualify-ci / test (3.12) (ID 161475305644)
  * Run tests (coverage leg)
- qualify-ci / test-shard in 0s (ID 161475307138)
X exercise in 24s (ID 161476662484)
  X Merge the legs into one exercise observation

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / build-core / build-core: .github#5

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0BNgxawAAAABdH+t/drxCToqogai5OfGOTEFYMzExMDAwMTE1MDIxAEVkZ2U=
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

* release/v0.20.0 Release · 52215736176
Triggered via workflow_dispatch about 1 hour ago

JOBS
✓ identity in 1m7s (ID 161469792369)
✓ build in 45s (ID 161470286428)
✓ qualify-prepare in 22s (ID 161470711415)
X exercise-legs (macos-latest, sdist) in 15m2s (ID 161470711463)
✓ exercise-legs (ubuntu-latest, wheel) in 1m13s (ID 161470711479)
X exercise-legs (macos-latest, wheel) in 15m1s (ID 161470711548)
✓ exercise-legs (ubuntu-latest, sdist) in 53s (ID 161470711556)
- stash in 0s (ID 161470713568)
✓ qualify-ci / prepare in 17s (ID 161470901373)
- qualify-ci / docs-build in 0s (ID 161470903154)
- qualify-ci / release-core-floor-smoke in 0s (ID 161470903540)
✓ qualify-ci / build-core / build-core in 10m19s (ID 161471169102)
✓ qualify-ci / ace-page-group-isolation in 1m45s (ID 161475305110)
✓ qualify-ci / lint in 5m6s (ID 161475305155)
✓ qualify-ci / visual-test in 33m45s (ID 161475305158)
✓ qualify-ci / perf-floors in 10m29s (ID 161475305261)
✓ qualify-ci / tutorial-tests in 50s (ID 161475305327)
✓ qualify-ci / test (3.13) in 1h23m40s (ID 161475305627)
✓ qualify-ci / test (3.14) in 1h7m13s (ID 161475305629)
* qualify-ci / test (3.12) (ID 161475305644)
  * Run tests (coverage leg)
- qualify-ci / test-shard in 0s (ID 161475307138)
X exercise in 24s (ID 161476662484)
  X Merge the legs into one exercise observation

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / build-core / build-core: .github#5

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0BNgxawAAAABdH+t/drxCToqogai5OfGOTEFYMzExMDAwMTE1MDIxAEVkZ2U=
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

* release/v0.20.0 Release · 52215736176
Triggered via workflow_dispatch about 1 hour ago

JOBS
✓ identity in 1m7s (ID 161469792369)
✓ build in 45s (ID 161470286428)
✓ qualify-prepare in 22s (ID 161470711415)
X exercise-legs (macos-latest, sdist) in 15m2s (ID 161470711463)
✓ exercise-legs (ubuntu-latest, wheel) in 1m13s (ID 161470711479)
X exercise-legs (macos-latest, wheel) in 15m1s (ID 161470711548)
✓ exercise-legs (ubuntu-latest, sdist) in 53s (ID 161470711556)
- stash in 0s (ID 161470713568)
✓ qualify-ci / prepare in 17s (ID 161470901373)
- qualify-ci / docs-build in 0s (ID 161470903154)
- qualify-ci / release-core-floor-smoke in 0s (ID 161470903540)
✓ qualify-ci / build-core / build-core in 10m19s (ID 161471169102)
✓ qualify-ci / ace-page-group-isolation in 1m45s (ID 161475305110)
✓ qualify-ci / lint in 5m6s (ID 161475305155)
✓ qualify-ci / visual-test in 33m45s (ID 161475305158)
✓ qualify-ci / perf-floors in 10m29s (ID 161475305261)
✓ qualify-ci / tutorial-tests in 50s (ID 161475305327)
✓ qualify-ci / test (3.13) in 1h23m40s (ID 161475305627)
✓ qualify-ci / test (3.14) in 1h7m13s (ID 161475305629)
* qualify-ci / test (3.12) (ID 161475305644)
  * Run tests (coverage leg)
- qualify-ci / test-shard in 0s (ID 161475307138)
X exercise in 24s (ID 161476662484)
  X Merge the legs into one exercise observation

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / build-core / build-core: .github#5

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0BNgxawAAAABdH+t/drxCToqogai5OfGOTEFYMzExMDAwMTE1MDIxAEVkZ2U=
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

* release/v0.20.0 Release · 52215736176
Triggered via workflow_dispatch about 1 hour ago

JOBS
✓ identity in 1m7s (ID 161469792369)
✓ build in 45s (ID 161470286428)
✓ qualify-prepare in 22s (ID 161470711415)
X exercise-legs (macos-latest, sdist) in 15m2s (ID 161470711463)
✓ exercise-legs (ubuntu-latest, wheel) in 1m13s (ID 161470711479)
X exercise-legs (macos-latest, wheel) in 15m1s (ID 161470711548)
✓ exercise-legs (ubuntu-latest, sdist) in 53s (ID 161470711556)
- stash in 0s (ID 161470713568)
✓ qualify-ci / prepare in 17s (ID 161470901373)
- qualify-ci / docs-build in 0s (ID 161470903154)
- qualify-ci / release-core-floor-smoke in 0s (ID 161470903540)
✓ qualify-ci / build-core / build-core in 10m19s (ID 161471169102)
✓ qualify-ci / ace-page-group-isolation in 1m45s (ID 161475305110)
✓ qualify-ci / lint in 5m6s (ID 161475305155)
✓ qualify-ci / visual-test in 33m45s (ID 161475305158)
✓ qualify-ci / perf-floors in 10m29s (ID 161475305261)
✓ qualify-ci / tutorial-tests in 50s (ID 161475305327)
✓ qualify-ci / test (3.13) in 1h23m40s (ID 161475305627)
✓ qualify-ci / test (3.14) in 1h7m13s (ID 161475305629)
* qualify-ci / test (3.12) (ID 161475305644)
  * Run tests (coverage leg)
- qualify-ci / test-shard in 0s (ID 161475307138)
X exercise in 24s (ID 161476662484)
  X Merge the legs into one exercise observation

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / build-core / build-core: .github#5

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0BNgxawAAAABdH+t/drxCToqogai5OfGOTEFYMzExMDAwMTE1MDIxAEVkZ2U=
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

* release/v0.20.0 Release · 52215736176
Triggered via workflow_dispatch about 1 hour ago

JOBS
✓ identity in 1m7s (ID 161469792369)
✓ build in 45s (ID 161470286428)
✓ qualify-prepare in 22s (ID 161470711415)
X exercise-legs (macos-latest, sdist) in 15m2s (ID 161470711463)
✓ exercise-legs (ubuntu-latest, wheel) in 1m13s (ID 161470711479)
X exercise-legs (macos-latest, wheel) in 15m1s (ID 161470711548)
✓ exercise-legs (ubuntu-latest, sdist) in 53s (ID 161470711556)
- stash in 0s (ID 161470713568)
✓ qualify-ci / prepare in 17s (ID 161470901373)
- qualify-ci / docs-build in 0s (ID 161470903154)
- qualify-ci / release-core-floor-smoke in 0s (ID 161470903540)
✓ qualify-ci / build-core / build-core in 10m19s (ID 161471169102)
✓ qualify-ci / ace-page-group-isolation in 1m45s (ID 161475305110)
✓ qualify-ci / lint in 5m6s (ID 161475305155)
✓ qualify-ci / visual-test in 33m45s (ID 161475305158)
✓ qualify-ci / perf-floors in 10m29s (ID 161475305261)
✓ qualify-ci / tutorial-tests in 50s (ID 161475305327)
✓ qualify-ci / test (3.13) in 1h23m40s (ID 161475305627)
✓ qualify-ci / test (3.14) in 1h7m13s (ID 161475305629)
* qualify-ci / test (3.12) (ID 161475305644)
  * Run tests (coverage leg)
- qualify-ci / test-shard in 0s (ID 161475307138)
X exercise in 24s (ID 161476662484)
  X Merge the legs into one exercise observation

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / build-core / build-core: .github#5

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0BNgxawAAAABdH+t/drxCToqogai5OfGOTEFYMzExMDAwMTE1MDIxAEVkZ2U=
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

* release/v0.20.0 Release · 52215736176
Triggered via workflow_dispatch about 1 hour ago

JOBS
✓ identity in 1m7s (ID 161469792369)
✓ build in 45s (ID 161470286428)
✓ qualify-prepare in 22s (ID 161470711415)
X exercise-legs (macos-latest, sdist) in 15m2s (ID 161470711463)
✓ exercise-legs (ubuntu-latest, wheel) in 1m13s (ID 161470711479)
X exercise-legs (macos-latest, wheel) in 15m1s (ID 161470711548)
✓ exercise-legs (ubuntu-latest, sdist) in 53s (ID 161470711556)
- stash in 0s (ID 161470713568)
✓ qualify-ci / prepare in 17s (ID 161470901373)
- qualify-ci / docs-build in 0s (ID 161470903154)
- qualify-ci / release-core-floor-smoke in 0s (ID 161470903540)
✓ qualify-ci / build-core / build-core in 10m19s (ID 161471169102)
✓ qualify-ci / ace-page-group-isolation in 1m45s (ID 161475305110)
✓ qualify-ci / lint in 5m6s (ID 161475305155)
✓ qualify-ci / visual-test in 33m45s (ID 161475305158)
✓ qualify-ci / perf-floors in 10m29s (ID 161475305261)
✓ qualify-ci / tutorial-tests in 50s (ID 161475305327)
✓ qualify-ci / test (3.13) in 1h23m40s (ID 161475305627)
✓ qualify-ci / test (3.14) in 1h7m13s (ID 161475305629)
* qualify-ci / test (3.12) (ID 161475305644)
  * Run tests (coverage leg)
- qualify-ci / test-shard in 0s (ID 161475307138)
X exercise in 24s (ID 161476662484)
  X Merge the legs into one exercise observation

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / build-core / build-core: .github#5

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0BNgxawAAAABdH+t/drxCToqogai5OfGOTEFYMzExMDAwMTE1MDIxAEVkZ2U=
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

* release/v0.20.0 Release · 52215736176
Triggered via workflow_dispatch about 1 hour ago

JOBS
✓ identity in 1m7s (ID 161469792369)
✓ build in 45s (ID 161470286428)
✓ qualify-prepare in 22s (ID 161470711415)
X exercise-legs (macos-latest, sdist) in 15m2s (ID 161470711463)
✓ exercise-legs (ubuntu-latest, wheel) in 1m13s (ID 161470711479)
X exercise-legs (macos-latest, wheel) in 15m1s (ID 161470711548)
✓ exercise-legs (ubuntu-latest, sdist) in 53s (ID 161470711556)
- stash in 0s (ID 161470713568)
✓ qualify-ci / prepare in 17s (ID 161470901373)
- qualify-ci / docs-build in 0s (ID 161470903154)
- qualify-ci / release-core-floor-smoke in 0s (ID 161470903540)
✓ qualify-ci / build-core / build-core in 10m19s (ID 161471169102)
✓ qualify-ci / ace-page-group-isolation in 1m45s (ID 161475305110)
✓ qualify-ci / lint in 5m6s (ID 161475305155)
✓ qualify-ci / visual-test in 33m45s (ID 161475305158)
✓ qualify-ci / perf-floors in 10m29s (ID 161475305261)
✓ qualify-ci / tutorial-tests in 50s (ID 161475305327)
✓ qualify-ci / test (3.13) in 1h23m40s (ID 161475305627)
✓ qualify-ci / test (3.14) in 1h7m13s (ID 161475305629)
* qualify-ci / test (3.12) (ID 161475305644)
  * Run tests (coverage leg)
- qualify-ci / test-shard in 0s (ID 161475307138)
X exercise in 24s (ID 161476662484)
  X Merge the legs into one exercise observation

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / build-core / build-core: .github#5

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0BNgxawAAAABdH+t/drxCToqogai5OfGOTEFYMzExMDAwMTE1MDIxAEVkZ2U=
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

* release/v0.20.0 Release · 52215736176
Triggered via workflow_dispatch about 1 hour ago

JOBS
✓ identity in 1m7s (ID 161469792369)
✓ build in 45s (ID 161470286428)
✓ qualify-prepare in 22s (ID 161470711415)
X exercise-legs (macos-latest, sdist) in 15m2s (ID 161470711463)
✓ exercise-legs (ubuntu-latest, wheel) in 1m13s (ID 161470711479)
X exercise-legs (macos-latest, wheel) in 15m1s (ID 161470711548)
✓ exercise-legs (ubuntu-latest, sdist) in 53s (ID 161470711556)
- stash in 0s (ID 161470713568)
✓ qualify-ci / prepare in 17s (ID 161470901373)
- qualify-ci / docs-build in 0s (ID 161470903154)
- qualify-ci / release-core-floor-smoke in 0s (ID 161470903540)
✓ qualify-ci / build-core / build-core in 10m19s (ID 161471169102)
✓ qualify-ci / ace-page-group-isolation in 1m45s (ID 161475305110)
✓ qualify-ci / lint in 5m6s (ID 161475305155)
✓ qualify-ci / visual-test in 33m45s (ID 161475305158)
✓ qualify-ci / perf-floors in 10m29s (ID 161475305261)
✓ qualify-ci / tutorial-tests in 50s (ID 161475305327)
✓ qualify-ci / test (3.13) in 1h23m40s (ID 161475305627)
✓ qualify-ci / test (3.14) in 1h7m13s (ID 161475305629)
* qualify-ci / test (3.12) (ID 161475305644)
  * Run tests (coverage leg)
- qualify-ci / test-shard in 0s (ID 161475307138)
X exercise in 24s (ID 161476662484)
  X Merge the legs into one exercise observation

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / build-core / build-core: .github#5

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0BNgxawAAAABdH+t/drxCToqogai5OfGOTEFYMzExMDAwMTE1MDIxAEVkZ2U=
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

* release/v0.20.0 Release · 52215736176
Triggered via workflow_dispatch about 1 hour ago

JOBS
✓ identity in 1m7s (ID 161469792369)
✓ build in 45s (ID 161470286428)
✓ qualify-prepare in 22s (ID 161470711415)
X exercise-legs (macos-latest, sdist) in 15m2s (ID 161470711463)
✓ exercise-legs (ubuntu-latest, wheel) in 1m13s (ID 161470711479)
X exercise-legs (macos-latest, wheel) in 15m1s (ID 161470711548)
✓ exercise-legs (ubuntu-latest, sdist) in 53s (ID 161470711556)
- stash in 0s (ID 161470713568)
✓ qualify-ci / prepare in 17s (ID 161470901373)
- qualify-ci / docs-build in 0s (ID 161470903154)
- qualify-ci / release-core-floor-smoke in 0s (ID 161470903540)
✓ qualify-ci / build-core / build-core in 10m19s (ID 161471169102)
✓ qualify-ci / ace-page-group-isolation in 1m45s (ID 161475305110)
✓ qualify-ci / lint in 5m6s (ID 161475305155)
✓ qualify-ci / visual-test in 33m45s (ID 161475305158)
✓ qualify-ci / perf-floors in 10m29s (ID 161475305261)
✓ qualify-ci / tutorial-tests in 50s (ID 161475305327)
✓ qualify-ci / test (3.13) in 1h23m40s (ID 161475305627)
✓ qualify-ci / test (3.14) in 1h7m13s (ID 161475305629)
* qualify-ci / test (3.12) (ID 161475305644)
  * Run tests (coverage leg)
- qualify-ci / test-shard in 0s (ID 161475307138)
X exercise in 24s (ID 161476662484)
  X Merge the legs into one exercise observation

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / build-core / build-core: .github#5

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0BNgxawAAAABdH+t/drxCToqogai5OfGOTEFYMzExMDAwMTE1MDIxAEVkZ2U=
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

* release/v0.20.0 Release · 52215736176
Triggered via workflow_dispatch about 1 hour ago

JOBS
✓ identity in 1m7s (ID 161469792369)
✓ build in 45s (ID 161470286428)
✓ qualify-prepare in 22s (ID 161470711415)
X exercise-legs (macos-latest, sdist) in 15m2s (ID 161470711463)
✓ exercise-legs (ubuntu-latest, wheel) in 1m13s (ID 161470711479)
X exercise-legs (macos-latest, wheel) in 15m1s (ID 161470711548)
✓ exercise-legs (ubuntu-latest, sdist) in 53s (ID 161470711556)
- stash in 0s (ID 161470713568)
✓ qualify-ci / prepare in 17s (ID 161470901373)
- qualify-ci / docs-build in 0s (ID 161470903154)
- qualify-ci / release-core-floor-smoke in 0s (ID 161470903540)
✓ qualify-ci / build-core / build-core in 10m19s (ID 161471169102)
✓ qualify-ci / ace-page-group-isolation in 1m45s (ID 161475305110)
✓ qualify-ci / lint in 5m6s (ID 161475305155)
✓ qualify-ci / visual-test in 33m45s (ID 161475305158)
✓ qualify-ci / perf-floors in 10m29s (ID 161475305261)
✓ qualify-ci / tutorial-tests in 50s (ID 161475305327)
✓ qualify-ci / test (3.13) in 1h23m40s (ID 161475305627)
✓ qualify-ci / test (3.14) in 1h7m13s (ID 161475305629)
* qualify-ci / test (3.12) (ID 161475305644)
  * Run tests (coverage leg)
- qualify-ci / test-shard in 0s (ID 161475307138)
X exercise in 24s (ID 161476662484)
  X Merge the legs into one exercise observation

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / build-core / build-core: .github#5

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0BNgxawAAAABdH+t/drxCToqogai5OfGOTEFYMzExMDAwMTE1MDIxAEVkZ2U=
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

* release/v0.20.0 Release · 52215736176
Triggered via workflow_dispatch about 1 hour ago

JOBS
✓ identity in 1m7s (ID 161469792369)
✓ build in 45s (ID 161470286428)
✓ qualify-prepare in 22s (ID 161470711415)
X exercise-legs (macos-latest, sdist) in 15m2s (ID 161470711463)
✓ exercise-legs (ubuntu-latest, wheel) in 1m13s (ID 161470711479)
X exercise-legs (macos-latest, wheel) in 15m1s (ID 161470711548)
✓ exercise-legs (ubuntu-latest, sdist) in 53s (ID 161470711556)
- stash in 0s (ID 161470713568)
✓ qualify-ci / prepare in 17s (ID 161470901373)
- qualify-ci / docs-build in 0s (ID 161470903154)
- qualify-ci / release-core-floor-smoke in 0s (ID 161470903540)
✓ qualify-ci / build-core / build-core in 10m19s (ID 161471169102)
✓ qualify-ci / ace-page-group-isolation in 1m45s (ID 161475305110)
✓ qualify-ci / lint in 5m6s (ID 161475305155)
✓ qualify-ci / visual-test in 33m45s (ID 161475305158)
✓ qualify-ci / perf-floors in 10m29s (ID 161475305261)
✓ qualify-ci / tutorial-tests in 50s (ID 161475305327)
✓ qualify-ci / test (3.13) in 1h23m40s (ID 161475305627)
✓ qualify-ci / test (3.14) in 1h7m13s (ID 161475305629)
* qualify-ci / test (3.12) (ID 161475305644)
  * Run tests (coverage leg)
- qualify-ci / test-shard in 0s (ID 161475307138)
X exercise in 24s (ID 161476662484)
  X Merge the legs into one exercise observation

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / build-core / build-core: .github#5

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0BNgxawAAAABdH+t/drxCToqogai5OfGOTEFYMzExMDAwMTE1MDIxAEVkZ2U=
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

* release/v0.20.0 Release · 52215736176
Triggered via workflow_dispatch about 1 hour ago

JOBS
✓ identity in 1m7s (ID 161469792369)
✓ build in 45s (ID 161470286428)
✓ qualify-prepare in 22s (ID 161470711415)
X exercise-legs (macos-latest, sdist) in 15m2s (ID 161470711463)
✓ exercise-legs (ubuntu-latest, wheel) in 1m13s (ID 161470711479)
X exercise-legs (macos-latest, wheel) in 15m1s (ID 161470711548)
✓ exercise-legs (ubuntu-latest, sdist) in 53s (ID 161470711556)
- stash in 0s (ID 161470713568)
✓ qualify-ci / prepare in 17s (ID 161470901373)
- qualify-ci / docs-build in 0s (ID 161470903154)
- qualify-ci / release-core-floor-smoke in 0s (ID 161470903540)
✓ qualify-ci / build-core / build-core in 10m19s (ID 161471169102)
✓ qualify-ci / ace-page-group-isolation in 1m45s (ID 161475305110)
✓ qualify-ci / lint in 5m6s (ID 161475305155)
✓ qualify-ci / visual-test in 33m45s (ID 161475305158)
✓ qualify-ci / perf-floors in 10m29s (ID 161475305261)
✓ qualify-ci / tutorial-tests in 50s (ID 161475305327)
✓ qualify-ci / test (3.13) in 1h23m40s (ID 161475305627)
✓ qualify-ci / test (3.14) in 1h7m13s (ID 161475305629)
* qualify-ci / test (3.12) (ID 161475305644)
  * Run tests (coverage leg)
- qualify-ci / test-shard in 0s (ID 161475307138)
X exercise in 24s (ID 161476662484)
  X Merge the legs into one exercise observation

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / build-core / build-core: .github#5

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0BNgxawAAAABdH+t/drxCToqogai5OfGOTEFYMzExMDAwMTE1MDIxAEVkZ2U=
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

* release/v0.20.0 Release · 52215736176
Triggered via workflow_dispatch about 1 hour ago

JOBS
✓ identity in 1m7s (ID 161469792369)
✓ build in 45s (ID 161470286428)
✓ qualify-prepare in 22s (ID 161470711415)
X exercise-legs (macos-latest, sdist) in 15m2s (ID 161470711463)
✓ exercise-legs (ubuntu-latest, wheel) in 1m13s (ID 161470711479)
X exercise-legs (macos-latest, wheel) in 15m1s (ID 161470711548)
✓ exercise-legs (ubuntu-latest, sdist) in 53s (ID 161470711556)
- stash in 0s (ID 161470713568)
✓ qualify-ci / prepare in 17s (ID 161470901373)
- qualify-ci / docs-build in 0s (ID 161470903154)
- qualify-ci / release-core-floor-smoke in 0s (ID 161470903540)
✓ qualify-ci / build-core / build-core in 10m19s (ID 161471169102)
✓ qualify-ci / ace-page-group-isolation in 1m45s (ID 161475305110)
✓ qualify-ci / lint in 5m6s (ID 161475305155)
✓ qualify-ci / visual-test in 33m45s (ID 161475305158)
✓ qualify-ci / perf-floors in 10m29s (ID 161475305261)
✓ qualify-ci / tutorial-tests in 50s (ID 161475305327)
✓ qualify-ci / test (3.13) in 1h23m40s (ID 161475305627)
✓ qualify-ci / test (3.14) in 1h7m13s (ID 161475305629)
* qualify-ci / test (3.12) (ID 161475305644)
  * Run tests (coverage leg)
- qualify-ci / test-shard in 0s (ID 161475307138)
X exercise in 24s (ID 161476662484)
  X Merge the legs into one exercise observation

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / build-core / build-core: .github#5

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0BNgxawAAAABdH+t/drxCToqogai5OfGOTEFYMzExMDAwMTE1MDIxAEVkZ2U=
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

* release/v0.20.0 Release · 52215736176
Triggered via workflow_dispatch about 1 hour ago

JOBS
✓ identity in 1m7s (ID 161469792369)
✓ build in 45s (ID 161470286428)
✓ qualify-prepare in 22s (ID 161470711415)
X exercise-legs (macos-latest, sdist) in 15m2s (ID 161470711463)
✓ exercise-legs (ubuntu-latest, wheel) in 1m13s (ID 161470711479)
X exercise-legs (macos-latest, wheel) in 15m1s (ID 161470711548)
✓ exercise-legs (ubuntu-latest, sdist) in 53s (ID 161470711556)
- stash in 0s (ID 161470713568)
✓ qualify-ci / prepare in 17s (ID 161470901373)
- qualify-ci / docs-build in 0s (ID 161470903154)
- qualify-ci / release-core-floor-smoke in 0s (ID 161470903540)
✓ qualify-ci / build-core / build-core in 10m19s (ID 161471169102)
✓ qualify-ci / ace-page-group-isolation in 1m45s (ID 161475305110)
✓ qualify-ci / lint in 5m6s (ID 161475305155)
✓ qualify-ci / visual-test in 33m45s (ID 161475305158)
✓ qualify-ci / perf-floors in 10m29s (ID 161475305261)
✓ qualify-ci / tutorial-tests in 50s (ID 161475305327)
✓ qualify-ci / test (3.13) in 1h23m40s (ID 161475305627)
✓ qualify-ci / test (3.14) in 1h7m13s (ID 161475305629)
* qualify-ci / test (3.12) (ID 161475305644)
  * Run tests (coverage leg)
- qualify-ci / test-shard in 0s (ID 161475307138)
X exercise in 24s (ID 161476662484)
  X Merge the legs into one exercise observation

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / build-core / build-core: .github#5

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0BNgxawAAAABdH+t/drxCToqogai5OfGOTEFYMzExMDAwMTE1MDIxAEVkZ2U=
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

* release/v0.20.0 Release · 52215736176
Triggered via workflow_dispatch about 1 hour ago

JOBS
✓ identity in 1m7s (ID 161469792369)
✓ build in 45s (ID 161470286428)
✓ qualify-prepare in 22s (ID 161470711415)
X exercise-legs (macos-latest, sdist) in 15m2s (ID 161470711463)
✓ exercise-legs (ubuntu-latest, wheel) in 1m13s (ID 161470711479)
X exercise-legs (macos-latest, wheel) in 15m1s (ID 161470711548)
✓ exercise-legs (ubuntu-latest, sdist) in 53s (ID 161470711556)
- stash in 0s (ID 161470713568)
✓ qualify-ci / prepare in 17s (ID 161470901373)
- qualify-ci / docs-build in 0s (ID 161470903154)
- qualify-ci / release-core-floor-smoke in 0s (ID 161470903540)
✓ qualify-ci / build-core / build-core in 10m19s (ID 161471169102)
✓ qualify-ci / ace-page-group-isolation in 1m45s (ID 161475305110)
✓ qualify-ci / lint in 5m6s (ID 161475305155)
✓ qualify-ci / visual-test in 33m45s (ID 161475305158)
✓ qualify-ci / perf-floors in 10m29s (ID 161475305261)
✓ qualify-ci / tutorial-tests in 50s (ID 161475305327)
✓ qualify-ci / test (3.13) in 1h23m40s (ID 161475305627)
✓ qualify-ci / test (3.14) in 1h7m13s (ID 161475305629)
* qualify-ci / test (3.12) (ID 161475305644)
  * Run tests (coverage leg)
- qualify-ci / test-shard in 0s (ID 161475307138)
X exercise in 24s (ID 161476662484)
  X Merge the legs into one exercise observation

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / build-core / build-core: .github#5

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0BNgxawAAAABdH+t/drxCToqogai5OfGOTEFYMzExMDAwMTE1MDIxAEVkZ2U=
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

* release/v0.20.0 Release · 52215736176
Triggered via workflow_dispatch about 1 hour ago

JOBS
✓ identity in 1m7s (ID 161469792369)
✓ build in 45s (ID 161470286428)
✓ qualify-prepare in 22s (ID 161470711415)
X exercise-legs (macos-latest, sdist) in 15m2s (ID 161470711463)
✓ exercise-legs (ubuntu-latest, wheel) in 1m13s (ID 161470711479)
X exercise-legs (macos-latest, wheel) in 15m1s (ID 161470711548)
✓ exercise-legs (ubuntu-latest, sdist) in 53s (ID 161470711556)
- stash in 0s (ID 161470713568)
✓ qualify-ci / prepare in 17s (ID 161470901373)
- qualify-ci / docs-build in 0s (ID 161470903154)
- qualify-ci / release-core-floor-smoke in 0s (ID 161470903540)
✓ qualify-ci / build-core / build-core in 10m19s (ID 161471169102)
✓ qualify-ci / ace-page-group-isolation in 1m45s (ID 161475305110)
✓ qualify-ci / lint in 5m6s (ID 161475305155)
✓ qualify-ci / visual-test in 33m45s (ID 161475305158)
✓ qualify-ci / perf-floors in 10m29s (ID 161475305261)
✓ qualify-ci / tutorial-tests in 50s (ID 161475305327)
✓ qualify-ci / test (3.13) in 1h23m40s (ID 161475305627)
✓ qualify-ci / test (3.14) in 1h7m13s (ID 161475305629)
* qualify-ci / test (3.12) (ID 161475305644)
  * Run tests (coverage leg)
- qualify-ci / test-shard in 0s (ID 161475307138)
X exercise in 24s (ID 161476662484)
  X Merge the legs into one exercise observation

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / build-core / build-core: .github#5

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0BNgxawAAAABdH+t/drxCToqogai5OfGOTEFYMzExMDAwMTE1MDIxAEVkZ2U=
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

* release/v0.20.0 Release · 52215736176
Triggered via workflow_dispatch about 1 hour ago

JOBS
✓ identity in 1m7s (ID 161469792369)
✓ build in 45s (ID 161470286428)
✓ qualify-prepare in 22s (ID 161470711415)
X exercise-legs (macos-latest, sdist) in 15m2s (ID 161470711463)
✓ exercise-legs (ubuntu-latest, wheel) in 1m13s (ID 161470711479)
X exercise-legs (macos-latest, wheel) in 15m1s (ID 161470711548)
✓ exercise-legs (ubuntu-latest, sdist) in 53s (ID 161470711556)
- stash in 0s (ID 161470713568)
✓ qualify-ci / prepare in 17s (ID 161470901373)
- qualify-ci / docs-build in 0s (ID 161470903154)
- qualify-ci / release-core-floor-smoke in 0s (ID 161470903540)
✓ qualify-ci / build-core / build-core in 10m19s (ID 161471169102)
✓ qualify-ci / ace-page-group-isolation in 1m45s (ID 161475305110)
✓ qualify-ci / lint in 5m6s (ID 161475305155)
✓ qualify-ci / visual-test in 33m45s (ID 161475305158)
✓ qualify-ci / perf-floors in 10m29s (ID 161475305261)
✓ qualify-ci / tutorial-tests in 50s (ID 161475305327)
✓ qualify-ci / test (3.13) in 1h23m40s (ID 161475305627)
✓ qualify-ci / test (3.14) in 1h7m13s (ID 161475305629)
* qualify-ci / test (3.12) (ID 161475305644)
  * Run tests (coverage leg)
- qualify-ci / test-shard in 0s (ID 161475307138)
X exercise in 24s (ID 161476662484)
  X Merge the legs into one exercise observation

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / build-core / build-core: .github#5

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0BNgxawAAAABdH+t/drxCToqogai5OfGOTEFYMzExMDAwMTE1MDIxAEVkZ2U=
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

* release/v0.20.0 Release · 52215736176
Triggered via workflow_dispatch about 1 hour ago

JOBS
✓ identity in 1m7s (ID 161469792369)
✓ build in 45s (ID 161470286428)
✓ qualify-prepare in 22s (ID 161470711415)
X exercise-legs (macos-latest, sdist) in 15m2s (ID 161470711463)
✓ exercise-legs (ubuntu-latest, wheel) in 1m13s (ID 161470711479)
X exercise-legs (macos-latest, wheel) in 15m1s (ID 161470711548)
✓ exercise-legs (ubuntu-latest, sdist) in 53s (ID 161470711556)
- stash in 0s (ID 161470713568)
✓ qualify-ci / prepare in 17s (ID 161470901373)
- qualify-ci / docs-build in 0s (ID 161470903154)
- qualify-ci / release-core-floor-smoke in 0s (ID 161470903540)
✓ qualify-ci / build-core / build-core in 10m19s (ID 161471169102)
✓ qualify-ci / ace-page-group-isolation in 1m45s (ID 161475305110)
✓ qualify-ci / lint in 5m6s (ID 161475305155)
✓ qualify-ci / visual-test in 33m45s (ID 161475305158)
✓ qualify-ci / perf-floors in 10m29s (ID 161475305261)
✓ qualify-ci / tutorial-tests in 50s (ID 161475305327)
✓ qualify-ci / test (3.13) in 1h23m40s (ID 161475305627)
✓ qualify-ci / test (3.14) in 1h7m13s (ID 161475305629)
* qualify-ci / test (3.12) (ID 161475305644)
  * Run tests (coverage leg)
- qualify-ci / test-shard in 0s (ID 161475307138)
X exercise in 24s (ID 161476662484)
  X Merge the legs into one exercise observation

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / build-core / build-core: .github#5

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0BNgxawAAAABdH+t/drxCToqogai5OfGOTEFYMzExMDAwMTE1MDIxAEVkZ2U=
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

* release/v0.20.0 Release · 52215736176
Triggered via workflow_dispatch about 1 hour ago

JOBS
✓ identity in 1m7s (ID 161469792369)
✓ build in 45s (ID 161470286428)
✓ qualify-prepare in 22s (ID 161470711415)
X exercise-legs (macos-latest, sdist) in 15m2s (ID 161470711463)
✓ exercise-legs (ubuntu-latest, wheel) in 1m13s (ID 161470711479)
X exercise-legs (macos-latest, wheel) in 15m1s (ID 161470711548)
✓ exercise-legs (ubuntu-latest, sdist) in 53s (ID 161470711556)
- stash in 0s (ID 161470713568)
✓ qualify-ci / prepare in 17s (ID 161470901373)
- qualify-ci / docs-build in 0s (ID 161470903154)
- qualify-ci / release-core-floor-smoke in 0s (ID 161470903540)
✓ qualify-ci / build-core / build-core in 10m19s (ID 161471169102)
✓ qualify-ci / ace-page-group-isolation in 1m45s (ID 161475305110)
✓ qualify-ci / lint in 5m6s (ID 161475305155)
✓ qualify-ci / visual-test in 33m45s (ID 161475305158)
✓ qualify-ci / perf-floors in 10m29s (ID 161475305261)
✓ qualify-ci / tutorial-tests in 50s (ID 161475305327)
✓ qualify-ci / test (3.13) in 1h23m40s (ID 161475305627)
✓ qualify-ci / test (3.14) in 1h7m13s (ID 161475305629)
* qualify-ci / test (3.12) (ID 161475305644)
  * Run tests (coverage leg)
- qualify-ci / test-shard in 0s (ID 161475307138)
X exercise in 24s (ID 161476662484)
  X Merge the legs into one exercise observation

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / build-core / build-core: .github#5

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0BNgxawAAAABdH+t/drxCToqogai5OfGOTEFYMzExMDAwMTE1MDIxAEVkZ2U=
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

* release/v0.20.0 Release · 52215736176
Triggered via workflow_dispatch about 1 hour ago

JOBS
✓ identity in 1m7s (ID 161469792369)
✓ build in 45s (ID 161470286428)
✓ qualify-prepare in 22s (ID 161470711415)
X exercise-legs (macos-latest, sdist) in 15m2s (ID 161470711463)
✓ exercise-legs (ubuntu-latest, wheel) in 1m13s (ID 161470711479)
X exercise-legs (macos-latest, wheel) in 15m1s (ID 161470711548)
✓ exercise-legs (ubuntu-latest, sdist) in 53s (ID 161470711556)
- stash in 0s (ID 161470713568)
✓ qualify-ci / prepare in 17s (ID 161470901373)
- qualify-ci / docs-build in 0s (ID 161470903154)
- qualify-ci / release-core-floor-smoke in 0s (ID 161470903540)
✓ qualify-ci / build-core / build-core in 10m19s (ID 161471169102)
✓ qualify-ci / ace-page-group-isolation in 1m45s (ID 161475305110)
✓ qualify-ci / lint in 5m6s (ID 161475305155)
✓ qualify-ci / visual-test in 33m45s (ID 161475305158)
✓ qualify-ci / perf-floors in 10m29s (ID 161475305261)
✓ qualify-ci / tutorial-tests in 50s (ID 161475305327)
✓ qualify-ci / test (3.13) in 1h23m40s (ID 161475305627)
✓ qualify-ci / test (3.14) in 1h7m13s (ID 161475305629)
* qualify-ci / test (3.12) (ID 161475305644)
  * Run tests (coverage leg)
- qualify-ci / test-shard in 0s (ID 161475307138)
X exercise in 24s (ID 161476662484)
  X Merge the legs into one exercise observation

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / build-core / build-core: .github#5

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0BNgxawAAAABdH+t/drxCToqogai5OfGOTEFYMzExMDAwMTE1MDIxAEVkZ2U=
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

* release/v0.20.0 Release · 52215736176
Triggered via workflow_dispatch about 2 hours ago

JOBS
✓ identity in 1m7s (ID 161469792369)
✓ build in 45s (ID 161470286428)
✓ qualify-prepare in 22s (ID 161470711415)
X exercise-legs (macos-latest, sdist) in 15m2s (ID 161470711463)
✓ exercise-legs (ubuntu-latest, wheel) in 1m13s (ID 161470711479)
X exercise-legs (macos-latest, wheel) in 15m1s (ID 161470711548)
✓ exercise-legs (ubuntu-latest, sdist) in 53s (ID 161470711556)
- stash in 0s (ID 161470713568)
✓ qualify-ci / prepare in 17s (ID 161470901373)
- qualify-ci / docs-build in 0s (ID 161470903154)
- qualify-ci / release-core-floor-smoke in 0s (ID 161470903540)
✓ qualify-ci / build-core / build-core in 10m19s (ID 161471169102)
✓ qualify-ci / ace-page-group-isolation in 1m45s (ID 161475305110)
✓ qualify-ci / lint in 5m6s (ID 161475305155)
✓ qualify-ci / visual-test in 33m45s (ID 161475305158)
✓ qualify-ci / perf-floors in 10m29s (ID 161475305261)
✓ qualify-ci / tutorial-tests in 50s (ID 161475305327)
✓ qualify-ci / test (3.13) in 1h23m40s (ID 161475305627)
✓ qualify-ci / test (3.14) in 1h7m13s (ID 161475305629)
* qualify-ci / test (3.12) (ID 161475305644)
  * Run tests (coverage leg)
- qualify-ci / test-shard in 0s (ID 161475307138)
X exercise in 24s (ID 161476662484)
  X Merge the legs into one exercise observation

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / build-core / build-core: .github#5

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0BNgxawAAAABdH+t/drxCToqogai5OfGOTEFYMzExMDAwMTE1MDIxAEVkZ2U=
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

* release/v0.20.0 Release · 52215736176
Triggered via workflow_dispatch about 2 hours ago

JOBS
✓ identity in 1m7s (ID 161469792369)
✓ build in 45s (ID 161470286428)
✓ qualify-prepare in 22s (ID 161470711415)
X exercise-legs (macos-latest, sdist) in 15m2s (ID 161470711463)
✓ exercise-legs (ubuntu-latest, wheel) in 1m13s (ID 161470711479)
X exercise-legs (macos-latest, wheel) in 15m1s (ID 161470711548)
✓ exercise-legs (ubuntu-latest, sdist) in 53s (ID 161470711556)
- stash in 0s (ID 161470713568)
✓ qualify-ci / prepare in 17s (ID 161470901373)
- qualify-ci / docs-build in 0s (ID 161470903154)
- qualify-ci / release-core-floor-smoke in 0s (ID 161470903540)
✓ qualify-ci / build-core / build-core in 10m19s (ID 161471169102)
✓ qualify-ci / ace-page-group-isolation in 1m45s (ID 161475305110)
✓ qualify-ci / lint in 5m6s (ID 161475305155)
✓ qualify-ci / visual-test in 33m45s (ID 161475305158)
✓ qualify-ci / perf-floors in 10m29s (ID 161475305261)
✓ qualify-ci / tutorial-tests in 50s (ID 161475305327)
✓ qualify-ci / test (3.13) in 1h23m40s (ID 161475305627)
✓ qualify-ci / test (3.14) in 1h7m13s (ID 161475305629)
* qualify-ci / test (3.12) (ID 161475305644)
  * Run tests (coverage leg)
- qualify-ci / test-shard in 0s (ID 161475307138)
X exercise in 24s (ID 161476662484)
  X Merge the legs into one exercise observation

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / build-core / build-core: .github#5

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0BNgxawAAAABdH+t/drxCToqogai5OfGOTEFYMzExMDAwMTE1MDIxAEVkZ2U=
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

* release/v0.20.0 Release · 52215736176
Triggered via workflow_dispatch about 2 hours ago

JOBS
✓ identity in 1m7s (ID 161469792369)
✓ build in 45s (ID 161470286428)
✓ qualify-prepare in 22s (ID 161470711415)
X exercise-legs (macos-latest, sdist) in 15m2s (ID 161470711463)
✓ exercise-legs (ubuntu-latest, wheel) in 1m13s (ID 161470711479)
X exercise-legs (macos-latest, wheel) in 15m1s (ID 161470711548)
✓ exercise-legs (ubuntu-latest, sdist) in 53s (ID 161470711556)
- stash in 0s (ID 161470713568)
✓ qualify-ci / prepare in 17s (ID 161470901373)
- qualify-ci / docs-build in 0s (ID 161470903154)
- qualify-ci / release-core-floor-smoke in 0s (ID 161470903540)
✓ qualify-ci / build-core / build-core in 10m19s (ID 161471169102)
✓ qualify-ci / ace-page-group-isolation in 1m45s (ID 161475305110)
✓ qualify-ci / lint in 5m6s (ID 161475305155)
✓ qualify-ci / visual-test in 33m45s (ID 161475305158)
✓ qualify-ci / perf-floors in 10m29s (ID 161475305261)
✓ qualify-ci / tutorial-tests in 50s (ID 161475305327)
✓ qualify-ci / test (3.13) in 1h23m40s (ID 161475305627)
✓ qualify-ci / test (3.14) in 1h7m13s (ID 161475305629)
* qualify-ci / test (3.12) (ID 161475305644)
  * Run tests (coverage leg)
- qualify-ci / test-shard in 0s (ID 161475307138)
X exercise in 24s (ID 161476662484)
  X Merge the legs into one exercise observation

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / build-core / build-core: .github#5

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0BNgxawAAAABdH+t/drxCToqogai5OfGOTEFYMzExMDAwMTE1MDIxAEVkZ2U=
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

* release/v0.20.0 Release · 52215736176
Triggered via workflow_dispatch about 2 hours ago

JOBS
✓ identity in 1m7s (ID 161469792369)
✓ build in 45s (ID 161470286428)
✓ qualify-prepare in 22s (ID 161470711415)
X exercise-legs (macos-latest, sdist) in 15m2s (ID 161470711463)
✓ exercise-legs (ubuntu-latest, wheel) in 1m13s (ID 161470711479)
X exercise-legs (macos-latest, wheel) in 15m1s (ID 161470711548)
✓ exercise-legs (ubuntu-latest, sdist) in 53s (ID 161470711556)
- stash in 0s (ID 161470713568)
✓ qualify-ci / prepare in 17s (ID 161470901373)
- qualify-ci / docs-build in 0s (ID 161470903154)
- qualify-ci / release-core-floor-smoke in 0s (ID 161470903540)
✓ qualify-ci / build-core / build-core in 10m19s (ID 161471169102)
✓ qualify-ci / ace-page-group-isolation in 1m45s (ID 161475305110)
✓ qualify-ci / lint in 5m6s (ID 161475305155)
✓ qualify-ci / visual-test in 33m45s (ID 161475305158)
✓ qualify-ci / perf-floors in 10m29s (ID 161475305261)
✓ qualify-ci / tutorial-tests in 50s (ID 161475305327)
✓ qualify-ci / test (3.13) in 1h23m40s (ID 161475305627)
✓ qualify-ci / test (3.14) in 1h7m13s (ID 161475305629)
* qualify-ci / test (3.12) (ID 161475305644)
  * Run tests (coverage leg)
- qualify-ci / test-shard in 0s (ID 161475307138)
X exercise in 24s (ID 161476662484)
  X Merge the legs into one exercise observation

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / build-core / build-core: .github#5

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0BNgxawAAAABdH+t/drxCToqogai5OfGOTEFYMzExMDAwMTE1MDIxAEVkZ2U=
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

* release/v0.20.0 Release · 52215736176
Triggered via workflow_dispatch about 2 hours ago

JOBS
✓ identity in 1m7s (ID 161469792369)
✓ build in 45s (ID 161470286428)
✓ qualify-prepare in 22s (ID 161470711415)
X exercise-legs (macos-latest, sdist) in 15m2s (ID 161470711463)
✓ exercise-legs (ubuntu-latest, wheel) in 1m13s (ID 161470711479)
X exercise-legs (macos-latest, wheel) in 15m1s (ID 161470711548)
✓ exercise-legs (ubuntu-latest, sdist) in 53s (ID 161470711556)
- stash in 0s (ID 161470713568)
✓ qualify-ci / prepare in 17s (ID 161470901373)
- qualify-ci / docs-build in 0s (ID 161470903154)
- qualify-ci / release-core-floor-smoke in 0s (ID 161470903540)
✓ qualify-ci / build-core / build-core in 10m19s (ID 161471169102)
✓ qualify-ci / ace-page-group-isolation in 1m45s (ID 161475305110)
✓ qualify-ci / lint in 5m6s (ID 161475305155)
✓ qualify-ci / visual-test in 33m45s (ID 161475305158)
✓ qualify-ci / perf-floors in 10m29s (ID 161475305261)
✓ qualify-ci / tutorial-tests in 50s (ID 161475305327)
✓ qualify-ci / test (3.13) in 1h23m40s (ID 161475305627)
✓ qualify-ci / test (3.14) in 1h7m13s (ID 161475305629)
* qualify-ci / test (3.12) (ID 161475305644)
  * Run tests (coverage leg)
- qualify-ci / test-shard in 0s (ID 161475307138)
X exercise in 24s (ID 161476662484)
  X Merge the legs into one exercise observation

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / build-core / build-core: .github#5

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0BNgxawAAAABdH+t/drxCToqogai5OfGOTEFYMzExMDAwMTE1MDIxAEVkZ2U=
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

* release/v0.20.0 Release · 52215736176
Triggered via workflow_dispatch about 2 hours ago

JOBS
✓ identity in 1m7s (ID 161469792369)
✓ build in 45s (ID 161470286428)
✓ qualify-prepare in 22s (ID 161470711415)
X exercise-legs (macos-latest, sdist) in 15m2s (ID 161470711463)
✓ exercise-legs (ubuntu-latest, wheel) in 1m13s (ID 161470711479)
X exercise-legs (macos-latest, wheel) in 15m1s (ID 161470711548)
✓ exercise-legs (ubuntu-latest, sdist) in 53s (ID 161470711556)
- stash in 0s (ID 161470713568)
✓ qualify-ci / prepare in 17s (ID 161470901373)
- qualify-ci / docs-build in 0s (ID 161470903154)
- qualify-ci / release-core-floor-smoke in 0s (ID 161470903540)
✓ qualify-ci / build-core / build-core in 10m19s (ID 161471169102)
✓ qualify-ci / ace-page-group-isolation in 1m45s (ID 161475305110)
✓ qualify-ci / lint in 5m6s (ID 161475305155)
✓ qualify-ci / visual-test in 33m45s (ID 161475305158)
✓ qualify-ci / perf-floors in 10m29s (ID 161475305261)
✓ qualify-ci / tutorial-tests in 50s (ID 161475305327)
✓ qualify-ci / test (3.13) in 1h23m40s (ID 161475305627)
✓ qualify-ci / test (3.14) in 1h7m13s (ID 161475305629)
* qualify-ci / test (3.12) (ID 161475305644)
  * Run tests (coverage leg)
- qualify-ci / test-shard in 0s (ID 161475307138)
X exercise in 24s (ID 161476662484)
  X Merge the legs into one exercise observation

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / build-core / build-core: .github#5

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0BNgxawAAAABdH+t/drxCToqogai5OfGOTEFYMzExMDAwMTE1MDIxAEVkZ2U=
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

* release/v0.20.0 Release · 52215736176
Triggered via workflow_dispatch about 2 hours ago

JOBS
✓ identity in 1m7s (ID 161469792369)
✓ build in 45s (ID 161470286428)
✓ qualify-prepare in 22s (ID 161470711415)
X exercise-legs (macos-latest, sdist) in 15m2s (ID 161470711463)
✓ exercise-legs (ubuntu-latest, wheel) in 1m13s (ID 161470711479)
X exercise-legs (macos-latest, wheel) in 15m1s (ID 161470711548)
✓ exercise-legs (ubuntu-latest, sdist) in 53s (ID 161470711556)
- stash in 0s (ID 161470713568)
✓ qualify-ci / prepare in 17s (ID 161470901373)
- qualify-ci / docs-build in 0s (ID 161470903154)
- qualify-ci / release-core-floor-smoke in 0s (ID 161470903540)
✓ qualify-ci / build-core / build-core in 10m19s (ID 161471169102)
✓ qualify-ci / ace-page-group-isolation in 1m45s (ID 161475305110)
✓ qualify-ci / lint in 5m6s (ID 161475305155)
✓ qualify-ci / visual-test in 33m45s (ID 161475305158)
✓ qualify-ci / perf-floors in 10m29s (ID 161475305261)
✓ qualify-ci / tutorial-tests in 50s (ID 161475305327)
✓ qualify-ci / test (3.13) in 1h23m40s (ID 161475305627)
✓ qualify-ci / test (3.14) in 1h7m13s (ID 161475305629)
* qualify-ci / test (3.12) (ID 161475305644)
  * Run tests (coverage leg)
- qualify-ci / test-shard in 0s (ID 161475307138)
X exercise in 24s (ID 161476662484)
  X Merge the legs into one exercise observation

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / build-core / build-core: .github#5

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0BNgxawAAAABdH+t/drxCToqogai5OfGOTEFYMzExMDAwMTE1MDIxAEVkZ2U=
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

* release/v0.20.0 Release · 52215736176
Triggered via workflow_dispatch about 2 hours ago

JOBS
✓ identity in 1m7s (ID 161469792369)
✓ build in 45s (ID 161470286428)
✓ qualify-prepare in 22s (ID 161470711415)
X exercise-legs (macos-latest, sdist) in 15m2s (ID 161470711463)
✓ exercise-legs (ubuntu-latest, wheel) in 1m13s (ID 161470711479)
X exercise-legs (macos-latest, wheel) in 15m1s (ID 161470711548)
✓ exercise-legs (ubuntu-latest, sdist) in 53s (ID 161470711556)
- stash in 0s (ID 161470713568)
✓ qualify-ci / prepare in 17s (ID 161470901373)
- qualify-ci / docs-build in 0s (ID 161470903154)
- qualify-ci / release-core-floor-smoke in 0s (ID 161470903540)
✓ qualify-ci / build-core / build-core in 10m19s (ID 161471169102)
✓ qualify-ci / ace-page-group-isolation in 1m45s (ID 161475305110)
✓ qualify-ci / lint in 5m6s (ID 161475305155)
✓ qualify-ci / visual-test in 33m45s (ID 161475305158)
✓ qualify-ci / perf-floors in 10m29s (ID 161475305261)
✓ qualify-ci / tutorial-tests in 50s (ID 161475305327)
✓ qualify-ci / test (3.13) in 1h23m40s (ID 161475305627)
✓ qualify-ci / test (3.14) in 1h7m13s (ID 161475305629)
* qualify-ci / test (3.12) (ID 161475305644)
  * Run tests (coverage leg)
- qualify-ci / test-shard in 0s (ID 161475307138)
X exercise in 24s (ID 161476662484)
  X Merge the legs into one exercise observation

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / build-core / build-core: .github#5

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0BNgxawAAAABdH+t/drxCToqogai5OfGOTEFYMzExMDAwMTE1MDIxAEVkZ2U=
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

* release/v0.20.0 Release · 52215736176
Triggered via workflow_dispatch about 2 hours ago

JOBS
✓ identity in 1m7s (ID 161469792369)
✓ build in 45s (ID 161470286428)
✓ qualify-prepare in 22s (ID 161470711415)
X exercise-legs (macos-latest, sdist) in 15m2s (ID 161470711463)
✓ exercise-legs (ubuntu-latest, wheel) in 1m13s (ID 161470711479)
X exercise-legs (macos-latest, wheel) in 15m1s (ID 161470711548)
✓ exercise-legs (ubuntu-latest, sdist) in 53s (ID 161470711556)
- stash in 0s (ID 161470713568)
✓ qualify-ci / prepare in 17s (ID 161470901373)
- qualify-ci / docs-build in 0s (ID 161470903154)
- qualify-ci / release-core-floor-smoke in 0s (ID 161470903540)
✓ qualify-ci / build-core / build-core in 10m19s (ID 161471169102)
✓ qualify-ci / ace-page-group-isolation in 1m45s (ID 161475305110)
✓ qualify-ci / lint in 5m6s (ID 161475305155)
✓ qualify-ci / visual-test in 33m45s (ID 161475305158)
✓ qualify-ci / perf-floors in 10m29s (ID 161475305261)
✓ qualify-ci / tutorial-tests in 50s (ID 161475305327)
✓ qualify-ci / test (3.13) in 1h23m40s (ID 161475305627)
✓ qualify-ci / test (3.14) in 1h7m13s (ID 161475305629)
* qualify-ci / test (3.12) (ID 161475305644)
  * Run tests (coverage leg)
- qualify-ci / test-shard in 0s (ID 161475307138)
X exercise in 24s (ID 161476662484)
  X Merge the legs into one exercise observation

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / build-core / build-core: .github#5

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0BNgxawAAAABdH+t/drxCToqogai5OfGOTEFYMzExMDAwMTE1MDIxAEVkZ2U=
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

* release/v0.20.0 Release · 52215736176
Triggered via workflow_dispatch about 2 hours ago

JOBS
✓ identity in 1m7s (ID 161469792369)
✓ build in 45s (ID 161470286428)
✓ qualify-prepare in 22s (ID 161470711415)
X exercise-legs (macos-latest, sdist) in 15m2s (ID 161470711463)
✓ exercise-legs (ubuntu-latest, wheel) in 1m13s (ID 161470711479)
X exercise-legs (macos-latest, wheel) in 15m1s (ID 161470711548)
✓ exercise-legs (ubuntu-latest, sdist) in 53s (ID 161470711556)
- stash in 0s (ID 161470713568)
✓ qualify-ci / prepare in 17s (ID 161470901373)
- qualify-ci / docs-build in 0s (ID 161470903154)
- qualify-ci / release-core-floor-smoke in 0s (ID 161470903540)
✓ qualify-ci / build-core / build-core in 10m19s (ID 161471169102)
✓ qualify-ci / ace-page-group-isolation in 1m45s (ID 161475305110)
✓ qualify-ci / lint in 5m6s (ID 161475305155)
✓ qualify-ci / visual-test in 33m45s (ID 161475305158)
✓ qualify-ci / perf-floors in 10m29s (ID 161475305261)
✓ qualify-ci / tutorial-tests in 50s (ID 161475305327)
✓ qualify-ci / test (3.13) in 1h23m40s (ID 161475305627)
✓ qualify-ci / test (3.14) in 1h7m13s (ID 161475305629)
* qualify-ci / test (3.12) (ID 161475305644)
  * Run tests (coverage leg)
- qualify-ci / test-shard in 0s (ID 161475307138)
X exercise in 24s (ID 161476662484)
  X Merge the legs into one exercise observation

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / build-core / build-core: .github#5

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0BNgxawAAAABdH+t/drxCToqogai5OfGOTEFYMzExMDAwMTE1MDIxAEVkZ2U=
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

* release/v0.20.0 Release · 52215736176
Triggered via workflow_dispatch about 2 hours ago

JOBS
✓ identity in 1m7s (ID 161469792369)
✓ build in 45s (ID 161470286428)
✓ qualify-prepare in 22s (ID 161470711415)
X exercise-legs (macos-latest, sdist) in 15m2s (ID 161470711463)
✓ exercise-legs (ubuntu-latest, wheel) in 1m13s (ID 161470711479)
X exercise-legs (macos-latest, wheel) in 15m1s (ID 161470711548)
✓ exercise-legs (ubuntu-latest, sdist) in 53s (ID 161470711556)
- stash in 0s (ID 161470713568)
✓ qualify-ci / prepare in 17s (ID 161470901373)
- qualify-ci / docs-build in 0s (ID 161470903154)
- qualify-ci / release-core-floor-smoke in 0s (ID 161470903540)
✓ qualify-ci / build-core / build-core in 10m19s (ID 161471169102)
✓ qualify-ci / ace-page-group-isolation in 1m45s (ID 161475305110)
✓ qualify-ci / lint in 5m6s (ID 161475305155)
✓ qualify-ci / visual-test in 33m45s (ID 161475305158)
✓ qualify-ci / perf-floors in 10m29s (ID 161475305261)
✓ qualify-ci / tutorial-tests in 50s (ID 161475305327)
✓ qualify-ci / test (3.13) in 1h23m40s (ID 161475305627)
✓ qualify-ci / test (3.14) in 1h7m13s (ID 161475305629)
* qualify-ci / test (3.12) (ID 161475305644)
  * Run tests (coverage leg)
- qualify-ci / test-shard in 0s (ID 161475307138)
X exercise in 24s (ID 161476662484)
  X Merge the legs into one exercise observation

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / build-core / build-core: .github#5

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0BNgxawAAAABdH+t/drxCToqogai5OfGOTEFYMzExMDAwMTE1MDIxAEVkZ2U=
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

* release/v0.20.0 Release · 52215736176
Triggered via workflow_dispatch about 2 hours ago

JOBS
✓ identity in 1m7s (ID 161469792369)
✓ build in 45s (ID 161470286428)
✓ qualify-prepare in 22s (ID 161470711415)
X exercise-legs (macos-latest, sdist) in 15m2s (ID 161470711463)
✓ exercise-legs (ubuntu-latest, wheel) in 1m13s (ID 161470711479)
X exercise-legs (macos-latest, wheel) in 15m1s (ID 161470711548)
✓ exercise-legs (ubuntu-latest, sdist) in 53s (ID 161470711556)
- stash in 0s (ID 161470713568)
✓ qualify-ci / prepare in 17s (ID 161470901373)
- qualify-ci / docs-build in 0s (ID 161470903154)
- qualify-ci / release-core-floor-smoke in 0s (ID 161470903540)
✓ qualify-ci / build-core / build-core in 10m19s (ID 161471169102)
✓ qualify-ci / ace-page-group-isolation in 1m45s (ID 161475305110)
✓ qualify-ci / lint in 5m6s (ID 161475305155)
✓ qualify-ci / visual-test in 33m45s (ID 161475305158)
✓ qualify-ci / perf-floors in 10m29s (ID 161475305261)
✓ qualify-ci / tutorial-tests in 50s (ID 161475305327)
✓ qualify-ci / test (3.13) in 1h23m40s (ID 161475305627)
✓ qualify-ci / test (3.14) in 1h7m13s (ID 161475305629)
* qualify-ci / test (3.12) (ID 161475305644)
  * Run tests (coverage leg)
- qualify-ci / test-shard in 0s (ID 161475307138)
X exercise in 24s (ID 161476662484)
  X Merge the legs into one exercise observation

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / build-core / build-core: .github#5

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0BNgxawAAAABdH+t/drxCToqogai5OfGOTEFYMzExMDAwMTE1MDIxAEVkZ2U=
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

* release/v0.20.0 Release · 52215736176
Triggered via workflow_dispatch about 2 hours ago

JOBS
✓ identity in 1m7s (ID 161469792369)
✓ build in 45s (ID 161470286428)
✓ qualify-prepare in 22s (ID 161470711415)
X exercise-legs (macos-latest, sdist) in 15m2s (ID 161470711463)
✓ exercise-legs (ubuntu-latest, wheel) in 1m13s (ID 161470711479)
X exercise-legs (macos-latest, wheel) in 15m1s (ID 161470711548)
✓ exercise-legs (ubuntu-latest, sdist) in 53s (ID 161470711556)
- stash in 0s (ID 161470713568)
✓ qualify-ci / prepare in 17s (ID 161470901373)
- qualify-ci / docs-build in 0s (ID 161470903154)
- qualify-ci / release-core-floor-smoke in 0s (ID 161470903540)
✓ qualify-ci / build-core / build-core in 10m19s (ID 161471169102)
✓ qualify-ci / ace-page-group-isolation in 1m45s (ID 161475305110)
✓ qualify-ci / lint in 5m6s (ID 161475305155)
✓ qualify-ci / visual-test in 33m45s (ID 161475305158)
✓ qualify-ci / perf-floors in 10m29s (ID 161475305261)
✓ qualify-ci / tutorial-tests in 50s (ID 161475305327)
✓ qualify-ci / test (3.13) in 1h23m40s (ID 161475305627)
✓ qualify-ci / test (3.14) in 1h7m13s (ID 161475305629)
* qualify-ci / test (3.12) (ID 161475305644)
  * Run tests (coverage leg)
- qualify-ci / test-shard in 0s (ID 161475307138)
X exercise in 24s (ID 161476662484)
  X Merge the legs into one exercise observation

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / build-core / build-core: .github#5

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0BNgxawAAAABdH+t/drxCToqogai5OfGOTEFYMzExMDAwMTE1MDIxAEVkZ2U=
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

* release/v0.20.0 Release · 52215736176
Triggered via workflow_dispatch about 2 hours ago

JOBS
✓ identity in 1m7s (ID 161469792369)
✓ build in 45s (ID 161470286428)
✓ qualify-prepare in 22s (ID 161470711415)
X exercise-legs (macos-latest, sdist) in 15m2s (ID 161470711463)
✓ exercise-legs (ubuntu-latest, wheel) in 1m13s (ID 161470711479)
X exercise-legs (macos-latest, wheel) in 15m1s (ID 161470711548)
✓ exercise-legs (ubuntu-latest, sdist) in 53s (ID 161470711556)
- stash in 0s (ID 161470713568)
✓ qualify-ci / prepare in 17s (ID 161470901373)
- qualify-ci / docs-build in 0s (ID 161470903154)
- qualify-ci / release-core-floor-smoke in 0s (ID 161470903540)
✓ qualify-ci / build-core / build-core in 10m19s (ID 161471169102)
✓ qualify-ci / ace-page-group-isolation in 1m45s (ID 161475305110)
✓ qualify-ci / lint in 5m6s (ID 161475305155)
✓ qualify-ci / visual-test in 33m45s (ID 161475305158)
✓ qualify-ci / perf-floors in 10m29s (ID 161475305261)
✓ qualify-ci / tutorial-tests in 50s (ID 161475305327)
✓ qualify-ci / test (3.13) in 1h23m40s (ID 161475305627)
✓ qualify-ci / test (3.14) in 1h7m13s (ID 161475305629)
* qualify-ci / test (3.12) (ID 161475305644)
  * Run tests (coverage leg)
- qualify-ci / test-shard in 0s (ID 161475307138)
X exercise in 24s (ID 161476662484)
  X Merge the legs into one exercise observation

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / build-core / build-core: .github#5

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0BNgxawAAAABdH+t/drxCToqogai5OfGOTEFYMzExMDAwMTE1MDIxAEVkZ2U=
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

* release/v0.20.0 Release · 52215736176
Triggered via workflow_dispatch about 2 hours ago

JOBS
✓ identity in 1m7s (ID 161469792369)
✓ build in 45s (ID 161470286428)
✓ qualify-prepare in 22s (ID 161470711415)
X exercise-legs (macos-latest, sdist) in 15m2s (ID 161470711463)
✓ exercise-legs (ubuntu-latest, wheel) in 1m13s (ID 161470711479)
X exercise-legs (macos-latest, wheel) in 15m1s (ID 161470711548)
✓ exercise-legs (ubuntu-latest, sdist) in 53s (ID 161470711556)
- stash in 0s (ID 161470713568)
✓ qualify-ci / prepare in 17s (ID 161470901373)
- qualify-ci / docs-build in 0s (ID 161470903154)
- qualify-ci / release-core-floor-smoke in 0s (ID 161470903540)
✓ qualify-ci / build-core / build-core in 10m19s (ID 161471169102)
✓ qualify-ci / ace-page-group-isolation in 1m45s (ID 161475305110)
✓ qualify-ci / lint in 5m6s (ID 161475305155)
✓ qualify-ci / visual-test in 33m45s (ID 161475305158)
✓ qualify-ci / perf-floors in 10m29s (ID 161475305261)
✓ qualify-ci / tutorial-tests in 50s (ID 161475305327)
✓ qualify-ci / test (3.13) in 1h23m40s (ID 161475305627)
✓ qualify-ci / test (3.14) in 1h7m13s (ID 161475305629)
X qualify-ci / test (3.12) in 2h0m19s (ID 161475305644)
- qualify-ci / test-shard in 0s (ID 161475307138)
X exercise in 24s (ID 161476662484)
  X Merge the legs into one exercise observation
X qualify in 30s (ID 161522531976)
  X Fail the verdict when qualification is red
* publish (ID 161522785434)

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / build-core / build-core: .github#5

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0BNgxawAAAABdH+t/drxCToqogai5OfGOTEFYMzExMDAwMTE1MDIxAEVkZ2U=
qualify-ci / build-core / build-core: .github#7

! Failed to restore: Cache service responded with 400
qualify-ci / build-core / build-core: .github#25

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise: .github#4

X Process completed with exit code 1.
exercise: .github#46

X exercise red: EXERCISE_RED(macos): macos-wheel evidence missing; macos-sdist evidence missing
exercise: .github#45

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify: .github#12

X Process completed with exit code 1.
qualify: .github#35

X QUALIFY_RED(test (3.12):harness)
qualify: .github#34

X release/v0.20.0 Release · 52215736176
Triggered via workflow_dispatch about 2 hours ago

JOBS
✓ identity in 1m7s (ID 161469792369)
✓ build in 45s (ID 161470286428)
✓ qualify-prepare in 22s (ID 161470711415)
X exercise-legs (macos-latest, sdist) in 15m2s (ID 161470711463)
✓ exercise-legs (ubuntu-latest, wheel) in 1m13s (ID 161470711479)
X exercise-legs (macos-latest, wheel) in 15m1s (ID 161470711548)
✓ exercise-legs (ubuntu-latest, sdist) in 53s (ID 161470711556)
- stash in 0s (ID 161470713568)
✓ qualify-ci / prepare in 17s (ID 161470901373)
- qualify-ci / docs-build in 0s (ID 161470903154)
- qualify-ci / release-core-floor-smoke in 0s (ID 161470903540)
✓ qualify-ci / build-core / build-core in 10m19s (ID 161471169102)
✓ qualify-ci / ace-page-group-isolation in 1m45s (ID 161475305110)
✓ qualify-ci / lint in 5m6s (ID 161475305155)
✓ qualify-ci / visual-test in 33m45s (ID 161475305158)
✓ qualify-ci / perf-floors in 10m29s (ID 161475305261)
✓ qualify-ci / tutorial-tests in 50s (ID 161475305327)
✓ qualify-ci / test (3.13) in 1h23m40s (ID 161475305627)
✓ qualify-ci / test (3.14) in 1h7m13s (ID 161475305629)
X qualify-ci / test (3.12) in 2h0m19s (ID 161475305644)
- qualify-ci / test-shard in 0s (ID 161475307138)
X exercise in 24s (ID 161476662484)
  X Merge the legs into one exercise observation
X qualify in 30s (ID 161522531976)
  X Fail the verdict when qualification is red
X publish in 27s (ID 161522785434)
  X Run the promotion predicate for this candidate
- confirm-install in 0s (ID 161523030266)
- confirm in 0s (ID 161523030835)

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / build-core / build-core: .github#5

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0BNgxawAAAABdH+t/drxCToqogai5OfGOTEFYMzExMDAwMTE1MDIxAEVkZ2U=
qualify-ci / build-core / build-core: .github#7

! Failed to restore: Cache service responded with 400
qualify-ci / build-core / build-core: .github#25

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise: .github#4

X Process completed with exit code 1.
exercise: .github#46

X exercise red: EXERCISE_RED(macos): macos-wheel evidence missing; macos-sdist evidence missing
exercise: .github#45

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify: .github#12

X Process completed with exit code 1.
qualify: .github#35

X QUALIFY_RED(test (3.12):harness)
qualify: .github#34


