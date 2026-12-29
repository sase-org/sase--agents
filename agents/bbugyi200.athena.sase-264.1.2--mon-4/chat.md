# Chat History - ace-run (sase-264.1.2--mon-4)

- **TIMESTAMP:** 2026-12-28 14:15:03 EST
- **MODEL:** codex/gpt-6.3-astra
- **AGENT:** sase-264.1.2--mon-4

## Prompt

sase monitor start --command 'gh run watch 52347693849 --repo sase-org/sase --interval 60 --compact --exit-status' --reason 'Watch the fresh gate-approved sase 0.20.0 rehearsal 52347693849 on release/v0.20.0-2 after confirming the identity log and frozen SHA.'

## Response

sase: running unwrapped (no profile (monitor.tool_wrap is verify))
Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0-2 Release · 52347693849
Triggered via workflow_dispatch about 6 minutes ago

JOBS
✓ identity in 45s (ID 161906985086)
✓ build in 45s (ID 161907501111)
✓ exercise-legs (ubuntu-latest, wheel) in 1m1s (ID 161908030480)
* exercise-legs (macos-latest, wheel) (ID 161908030518)
✓ qualify-prepare in 32s (ID 161908030536)
✓ exercise-legs (ubuntu-latest, sdist) in 58s (ID 161908030537)
* exercise-legs (macos-latest, sdist) (ID 161908030548)
- stash in 0s (ID 161908033166)
✓ qualify-ci / prepare in 18s (ID 161908558720)
- qualify-ci / docs-build in 0s (ID 161908561111)
- qualify-ci / release-core-floor-smoke in 0s (ID 161908562743)
* qualify-ci / build-core / build-core (ID 161908971846)
  * Build macro LSP

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
build: .github#4

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0n5wyawAAAAD3c2K8bXTwS5B6oA8cvUmQUEhYMzFFREdFMDIyMABFZGdl
build: .github#7

! Failed to restore: Cache service responded with 400
build: .github#24

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, wheel): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-prepare: .github#9

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, sdist): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / prepare: .github#10

Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0-2 Release · 52347693849
Triggered via workflow_dispatch about 7 minutes ago

JOBS
✓ identity in 45s (ID 161906985086)
✓ build in 45s (ID 161907501111)
✓ exercise-legs (ubuntu-latest, wheel) in 1m1s (ID 161908030480)
* exercise-legs (macos-latest, wheel) (ID 161908030518)
✓ qualify-prepare in 32s (ID 161908030536)
✓ exercise-legs (ubuntu-latest, sdist) in 58s (ID 161908030537)
* exercise-legs (macos-latest, sdist) (ID 161908030548)
- stash in 0s (ID 161908033166)
✓ qualify-ci / prepare in 18s (ID 161908558720)
- qualify-ci / docs-build in 0s (ID 161908561111)
- qualify-ci / release-core-floor-smoke in 0s (ID 161908562743)
* qualify-ci / build-core / build-core (ID 161908971846)
  * Build macro LSP

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
build: .github#4

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0n5wyawAAAAD3c2K8bXTwS5B6oA8cvUmQUEhYMzFFREdFMDIyMABFZGdl
build: .github#7

! Failed to restore: Cache service responded with 400
build: .github#24

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, wheel): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-prepare: .github#9

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, sdist): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / prepare: .github#10

Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0-2 Release · 52347693849
Triggered via workflow_dispatch about 8 minutes ago

JOBS
✓ identity in 45s (ID 161906985086)
✓ build in 45s (ID 161907501111)
✓ exercise-legs (ubuntu-latest, wheel) in 1m1s (ID 161908030480)
* exercise-legs (macos-latest, wheel) (ID 161908030518)
✓ qualify-prepare in 32s (ID 161908030536)
✓ exercise-legs (ubuntu-latest, sdist) in 58s (ID 161908030537)
* exercise-legs (macos-latest, sdist) (ID 161908030548)
- stash in 0s (ID 161908033166)
✓ qualify-ci / prepare in 18s (ID 161908558720)
- qualify-ci / docs-build in 0s (ID 161908561111)
- qualify-ci / release-core-floor-smoke in 0s (ID 161908562743)
* qualify-ci / build-core / build-core (ID 161908971846)
  * Build macro LSP

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
build: .github#4

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0n5wyawAAAAD3c2K8bXTwS5B6oA8cvUmQUEhYMzFFREdFMDIyMABFZGdl
build: .github#7

! Failed to restore: Cache service responded with 400
build: .github#24

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, wheel): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-prepare: .github#9

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, sdist): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / prepare: .github#10

Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0-2 Release · 52347693849
Triggered via workflow_dispatch about 9 minutes ago

JOBS
✓ identity in 45s (ID 161906985086)
✓ build in 45s (ID 161907501111)
✓ exercise-legs (ubuntu-latest, wheel) in 1m1s (ID 161908030480)
* exercise-legs (macos-latest, wheel) (ID 161908030518)
✓ qualify-prepare in 32s (ID 161908030536)
✓ exercise-legs (ubuntu-latest, sdist) in 58s (ID 161908030537)
* exercise-legs (macos-latest, sdist) (ID 161908030548)
- stash in 0s (ID 161908033166)
✓ qualify-ci / prepare in 18s (ID 161908558720)
- qualify-ci / docs-build in 0s (ID 161908561111)
- qualify-ci / release-core-floor-smoke in 0s (ID 161908562743)
* qualify-ci / build-core / build-core (ID 161908971846)
  * Build macro LSP

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
build: .github#4

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0n5wyawAAAAD3c2K8bXTwS5B6oA8cvUmQUEhYMzFFREdFMDIyMABFZGdl
build: .github#7

! Failed to restore: Cache service responded with 400
build: .github#24

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, wheel): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-prepare: .github#9

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, sdist): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / prepare: .github#10

Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0-2 Release · 52347693849
Triggered via workflow_dispatch about 10 minutes ago

JOBS
✓ identity in 45s (ID 161906985086)
✓ build in 45s (ID 161907501111)
✓ exercise-legs (ubuntu-latest, wheel) in 1m1s (ID 161908030480)
* exercise-legs (macos-latest, wheel) (ID 161908030518)
✓ qualify-prepare in 32s (ID 161908030536)
✓ exercise-legs (ubuntu-latest, sdist) in 58s (ID 161908030537)
* exercise-legs (macos-latest, sdist) (ID 161908030548)
- stash in 0s (ID 161908033166)
✓ qualify-ci / prepare in 18s (ID 161908558720)
- qualify-ci / docs-build in 0s (ID 161908561111)
- qualify-ci / release-core-floor-smoke in 0s (ID 161908562743)
* qualify-ci / build-core / build-core (ID 161908971846)
  * Build macro LSP

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
build: .github#4

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0n5wyawAAAAD3c2K8bXTwS5B6oA8cvUmQUEhYMzFFREdFMDIyMABFZGdl
build: .github#7

! Failed to restore: Cache service responded with 400
build: .github#24

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, wheel): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-prepare: .github#9

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, sdist): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / prepare: .github#10

Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0-2 Release · 52347693849
Triggered via workflow_dispatch about 11 minutes ago

JOBS
✓ identity in 45s (ID 161906985086)
✓ build in 45s (ID 161907501111)
✓ exercise-legs (ubuntu-latest, wheel) in 1m1s (ID 161908030480)
* exercise-legs (macos-latest, wheel) (ID 161908030518)
✓ qualify-prepare in 32s (ID 161908030536)
✓ exercise-legs (ubuntu-latest, sdist) in 58s (ID 161908030537)
* exercise-legs (macos-latest, sdist) (ID 161908030548)
- stash in 0s (ID 161908033166)
✓ qualify-ci / prepare in 18s (ID 161908558720)
- qualify-ci / docs-build in 0s (ID 161908561111)
- qualify-ci / release-core-floor-smoke in 0s (ID 161908562743)
* qualify-ci / build-core / build-core (ID 161908971846)
  * Build macro LSP

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
build: .github#4

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0n5wyawAAAAD3c2K8bXTwS5B6oA8cvUmQUEhYMzFFREdFMDIyMABFZGdl
build: .github#7

! Failed to restore: Cache service responded with 400
build: .github#24

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, wheel): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-prepare: .github#9

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, sdist): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / prepare: .github#10

Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0-2 Release · 52347693849
Triggered via workflow_dispatch about 12 minutes ago

JOBS
✓ identity in 45s (ID 161906985086)
✓ build in 45s (ID 161907501111)
✓ exercise-legs (ubuntu-latest, wheel) in 1m1s (ID 161908030480)
* exercise-legs (macos-latest, wheel) (ID 161908030518)
✓ qualify-prepare in 32s (ID 161908030536)
✓ exercise-legs (ubuntu-latest, sdist) in 58s (ID 161908030537)
* exercise-legs (macos-latest, sdist) (ID 161908030548)
  * Prepare the isolated leg environment
- stash in 0s (ID 161908033166)
✓ qualify-ci / prepare in 18s (ID 161908558720)
- qualify-ci / docs-build in 0s (ID 161908561111)
- qualify-ci / release-core-floor-smoke in 0s (ID 161908562743)
✓ qualify-ci / build-core / build-core in 8m49s (ID 161908971846)
* qualify-ci / ace-page-group-isolation (ID 161914367407)
  * Install visual dependencies
* qualify-ci / tutorial-tests (ID 161914367513)
  * Install dependencies
* qualify-ci / lint (ID 161914367524)
  * Preflight core bindings
* qualify-ci / perf-floors (ID 161914367556)
  * Install dependencies
* qualify-ci / visual-test (ID 161914367642)
  * Install visual dependencies
* qualify-ci / test (3.12) (ID 161914368638)
  * Install dependencies
* qualify-ci / test (3.13) (ID 161914368736)
  * Install dependencies
* qualify-ci / test (3.14) (ID 161914368959)
  * Install dependencies
- qualify-ci / test-shard in 0s (ID 161914370553)

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
build: .github#4

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0n5wyawAAAAD3c2K8bXTwS5B6oA8cvUmQUEhYMzFFREdFMDIyMABFZGdl
build: .github#7

! Failed to restore: Cache service responded with 400
build: .github#24

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, wheel): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-prepare: .github#9

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, sdist): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / prepare: .github#10

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / build-core / build-core: .github#5

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0Ep8yawAAAABbcoamcbkNQLtN+Xeq9mNEQ0gxQUEyMDMwODEzMDUyAEVkZ2U=
qualify-ci / build-core / build-core: .github#7

! Failed to restore: Cache service responded with 400
qualify-ci / build-core / build-core: .github#25

Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0-2 Release · 52347693849
Triggered via workflow_dispatch about 13 minutes ago

JOBS
✓ identity in 45s (ID 161906985086)
✓ build in 45s (ID 161907501111)
✓ exercise-legs (ubuntu-latest, wheel) in 1m1s (ID 161908030480)
* exercise-legs (macos-latest, wheel) (ID 161908030518)
✓ qualify-prepare in 32s (ID 161908030536)
✓ exercise-legs (ubuntu-latest, sdist) in 58s (ID 161908030537)
✓ exercise-legs (macos-latest, sdist) in 1m45s (ID 161908030548)
- stash in 0s (ID 161908033166)
✓ qualify-ci / prepare in 18s (ID 161908558720)
- qualify-ci / docs-build in 0s (ID 161908561111)
- qualify-ci / release-core-floor-smoke in 0s (ID 161908562743)
✓ qualify-ci / build-core / build-core in 8m49s (ID 161908971846)
✓ qualify-ci / ace-page-group-isolation in 1m15s (ID 161914367407)
✓ qualify-ci / tutorial-tests in 1m8s (ID 161914367513)
* qualify-ci / lint (ID 161914367524)
  * Run actions/setup-go@v5
* qualify-ci / perf-floors (ID 161914367556)
  * Run slow tests
* qualify-ci / visual-test (ID 161914367642)
  * Check TUI screenshots
* qualify-ci / test (3.12) (ID 161914368638)
  * Run tests (coverage leg)
* qualify-ci / test (3.13) (ID 161914368736)
  * Run tests
* qualify-ci / test (3.14) (ID 161914368959)
  * Run tests
- qualify-ci / test-shard in 0s (ID 161914370553)

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
build: .github#4

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0n5wyawAAAAD3c2K8bXTwS5B6oA8cvUmQUEhYMzFFREdFMDIyMABFZGdl
build: .github#7

! Failed to restore: Cache service responded with 400
build: .github#24

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, wheel): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-prepare: .github#9

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, sdist): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / prepare: .github#10

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / build-core / build-core: .github#5

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0Ep8yawAAAABbcoamcbkNQLtN+Xeq9mNEQ0gxQUEyMDMwODEzMDUyAEVkZ2U=
qualify-ci / build-core / build-core: .github#7

! Failed to restore: Cache service responded with 400
qualify-ci / build-core / build-core: .github#25

Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0-2 Release · 52347693849
Triggered via workflow_dispatch about 14 minutes ago

JOBS
✓ identity in 45s (ID 161906985086)
✓ build in 45s (ID 161907501111)
✓ exercise-legs (ubuntu-latest, wheel) in 1m1s (ID 161908030480)
* exercise-legs (macos-latest, wheel) (ID 161908030518)
✓ qualify-prepare in 32s (ID 161908030536)
✓ exercise-legs (ubuntu-latest, sdist) in 58s (ID 161908030537)
✓ exercise-legs (macos-latest, sdist) in 1m45s (ID 161908030548)
- stash in 0s (ID 161908033166)
✓ qualify-ci / prepare in 18s (ID 161908558720)
- qualify-ci / docs-build in 0s (ID 161908561111)
- qualify-ci / release-core-floor-smoke in 0s (ID 161908562743)
✓ qualify-ci / build-core / build-core in 8m49s (ID 161908971846)
✓ qualify-ci / ace-page-group-isolation in 1m15s (ID 161914367407)
✓ qualify-ci / tutorial-tests in 1m8s (ID 161914367513)
* qualify-ci / lint (ID 161914367524)
  * Lint
* qualify-ci / perf-floors (ID 161914367556)
  * Run slow tests
* qualify-ci / visual-test (ID 161914367642)
  * Check TUI screenshots
* qualify-ci / test (3.12) (ID 161914368638)
  * Run tests (coverage leg)
* qualify-ci / test (3.13) (ID 161914368736)
  * Run tests
* qualify-ci / test (3.14) (ID 161914368959)
  * Run tests
- qualify-ci / test-shard in 0s (ID 161914370553)

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
build: .github#4

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0n5wyawAAAAD3c2K8bXTwS5B6oA8cvUmQUEhYMzFFREdFMDIyMABFZGdl
build: .github#7

! Failed to restore: Cache service responded with 400
build: .github#24

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, wheel): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-prepare: .github#9

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, sdist): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / prepare: .github#10

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / build-core / build-core: .github#5

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0Ep8yawAAAABbcoamcbkNQLtN+Xeq9mNEQ0gxQUEyMDMwODEzMDUyAEVkZ2U=
qualify-ci / build-core / build-core: .github#7

! Failed to restore: Cache service responded with 400
qualify-ci / build-core / build-core: .github#25

Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0-2 Release · 52347693849
Triggered via workflow_dispatch about 15 minutes ago

JOBS
✓ identity in 45s (ID 161906985086)
✓ build in 45s (ID 161907501111)
✓ exercise-legs (ubuntu-latest, wheel) in 1m1s (ID 161908030480)
* exercise-legs (macos-latest, wheel) (ID 161908030518)
✓ qualify-prepare in 32s (ID 161908030536)
✓ exercise-legs (ubuntu-latest, sdist) in 58s (ID 161908030537)
✓ exercise-legs (macos-latest, sdist) in 1m45s (ID 161908030548)
- stash in 0s (ID 161908033166)
✓ qualify-ci / prepare in 18s (ID 161908558720)
- qualify-ci / docs-build in 0s (ID 161908561111)
- qualify-ci / release-core-floor-smoke in 0s (ID 161908562743)
✓ qualify-ci / build-core / build-core in 8m49s (ID 161908971846)
✓ qualify-ci / ace-page-group-isolation in 1m15s (ID 161914367407)
✓ qualify-ci / tutorial-tests in 1m8s (ID 161914367513)
* qualify-ci / lint (ID 161914367524)
  * Lint
* qualify-ci / perf-floors (ID 161914367556)
  * Run slow tests
* qualify-ci / visual-test (ID 161914367642)
  * Check TUI screenshots
* qualify-ci / test (3.12) (ID 161914368638)
  * Run tests (coverage leg)
* qualify-ci / test (3.13) (ID 161914368736)
  * Run tests
* qualify-ci / test (3.14) (ID 161914368959)
  * Run tests
- qualify-ci / test-shard in 0s (ID 161914370553)

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
build: .github#4

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0n5wyawAAAAD3c2K8bXTwS5B6oA8cvUmQUEhYMzFFREdFMDIyMABFZGdl
build: .github#7

! Failed to restore: Cache service responded with 400
build: .github#24

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, wheel): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-prepare: .github#9

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, sdist): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / prepare: .github#10

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / build-core / build-core: .github#5

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0Ep8yawAAAABbcoamcbkNQLtN+Xeq9mNEQ0gxQUEyMDMwODEzMDUyAEVkZ2U=
qualify-ci / build-core / build-core: .github#7

! Failed to restore: Cache service responded with 400
qualify-ci / build-core / build-core: .github#25

Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0-2 Release · 52347693849
Triggered via workflow_dispatch about 16 minutes ago

JOBS
✓ identity in 45s (ID 161906985086)
✓ build in 45s (ID 161907501111)
✓ exercise-legs (ubuntu-latest, wheel) in 1m1s (ID 161908030480)
X exercise-legs (macos-latest, wheel) in 15m1s (ID 161908030518)
✓ qualify-prepare in 32s (ID 161908030536)
✓ exercise-legs (ubuntu-latest, sdist) in 58s (ID 161908030537)
✓ exercise-legs (macos-latest, sdist) in 1m45s (ID 161908030548)
- stash in 0s (ID 161908033166)
✓ qualify-ci / prepare in 18s (ID 161908558720)
- qualify-ci / docs-build in 0s (ID 161908561111)
- qualify-ci / release-core-floor-smoke in 0s (ID 161908562743)
✓ qualify-ci / build-core / build-core in 8m49s (ID 161908971846)
✓ qualify-ci / ace-page-group-isolation in 1m15s (ID 161914367407)
✓ qualify-ci / tutorial-tests in 1m8s (ID 161914367513)
* qualify-ci / lint (ID 161914367524)
  * Lint
* qualify-ci / perf-floors (ID 161914367556)
  * Run slow tests
* qualify-ci / visual-test (ID 161914367642)
  * Check TUI screenshots
* qualify-ci / test (3.12) (ID 161914368638)
  * Run tests (coverage leg)
* qualify-ci / test (3.13) (ID 161914368736)
  * Run tests
* qualify-ci / test (3.14) (ID 161914368959)
  * Run tests
- qualify-ci / test-shard in 0s (ID 161914370553)
* exercise (ID 161917097783)

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
build: .github#4

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0n5wyawAAAAD3c2K8bXTwS5B6oA8cvUmQUEhYMzFFREdFMDIyMABFZGdl
build: .github#7

! Failed to restore: Cache service responded with 400
build: .github#24

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, wheel): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-prepare: .github#9

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, sdist): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / prepare: .github#10

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / build-core / build-core: .github#5

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0Ep8yawAAAABbcoamcbkNQLtN+Xeq9mNEQ0gxQUEyMDMwODEzMDUyAEVkZ2U=
qualify-ci / build-core / build-core: .github#7

! Failed to restore: Cache service responded with 400
qualify-ci / build-core / build-core: .github#25

Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0-2 Release · 52347693849
Triggered via workflow_dispatch about 18 minutes ago

JOBS
✓ identity in 45s (ID 161906985086)
✓ build in 45s (ID 161907501111)
✓ exercise-legs (ubuntu-latest, wheel) in 1m1s (ID 161908030480)
X exercise-legs (macos-latest, wheel) in 15m1s (ID 161908030518)
✓ qualify-prepare in 32s (ID 161908030536)
✓ exercise-legs (ubuntu-latest, sdist) in 58s (ID 161908030537)
✓ exercise-legs (macos-latest, sdist) in 1m45s (ID 161908030548)
- stash in 0s (ID 161908033166)
✓ qualify-ci / prepare in 18s (ID 161908558720)
- qualify-ci / docs-build in 0s (ID 161908561111)
- qualify-ci / release-core-floor-smoke in 0s (ID 161908562743)
✓ qualify-ci / build-core / build-core in 8m49s (ID 161908971846)
✓ qualify-ci / ace-page-group-isolation in 1m15s (ID 161914367407)
✓ qualify-ci / tutorial-tests in 1m8s (ID 161914367513)
* qualify-ci / lint (ID 161914367524)
  * Lint
* qualify-ci / perf-floors (ID 161914367556)
  * Run slow tests
* qualify-ci / visual-test (ID 161914367642)
  * Check TUI screenshots
* qualify-ci / test (3.12) (ID 161914368638)
  * Run tests (coverage leg)
* qualify-ci / test (3.13) (ID 161914368736)
  * Run tests
* qualify-ci / test (3.14) (ID 161914368959)
  * Run tests
- qualify-ci / test-shard in 0s (ID 161914370553)
X exercise in 32s (ID 161917097783)
  X Merge the legs into one exercise observation

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
build: .github#4

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0n5wyawAAAAD3c2K8bXTwS5B6oA8cvUmQUEhYMzFFREdFMDIyMABFZGdl
build: .github#7

! Failed to restore: Cache service responded with 400
build: .github#24

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, wheel): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-prepare: .github#9

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, sdist): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / prepare: .github#10

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / build-core / build-core: .github#5

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0Ep8yawAAAABbcoamcbkNQLtN+Xeq9mNEQ0gxQUEyMDMwODEzMDUyAEVkZ2U=
qualify-ci / build-core / build-core: .github#7

! Failed to restore: Cache service responded with 400
qualify-ci / build-core / build-core: .github#25

Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0-2 Release · 52347693849
Triggered via workflow_dispatch about 19 minutes ago

JOBS
✓ identity in 45s (ID 161906985086)
✓ build in 45s (ID 161907501111)
✓ exercise-legs (ubuntu-latest, wheel) in 1m1s (ID 161908030480)
X exercise-legs (macos-latest, wheel) in 15m1s (ID 161908030518)
✓ qualify-prepare in 32s (ID 161908030536)
✓ exercise-legs (ubuntu-latest, sdist) in 58s (ID 161908030537)
✓ exercise-legs (macos-latest, sdist) in 1m45s (ID 161908030548)
- stash in 0s (ID 161908033166)
✓ qualify-ci / prepare in 18s (ID 161908558720)
- qualify-ci / docs-build in 0s (ID 161908561111)
- qualify-ci / release-core-floor-smoke in 0s (ID 161908562743)
✓ qualify-ci / build-core / build-core in 8m49s (ID 161908971846)
✓ qualify-ci / ace-page-group-isolation in 1m15s (ID 161914367407)
✓ qualify-ci / tutorial-tests in 1m8s (ID 161914367513)
* qualify-ci / lint (ID 161914367524)
  * Build and verify package
* qualify-ci / perf-floors (ID 161914367556)
  * Run slow tests
* qualify-ci / visual-test (ID 161914367642)
  * Check TUI screenshots
* qualify-ci / test (3.12) (ID 161914368638)
  * Run tests (coverage leg)
* qualify-ci / test (3.13) (ID 161914368736)
  * Run tests
* qualify-ci / test (3.14) (ID 161914368959)
  * Run tests
- qualify-ci / test-shard in 0s (ID 161914370553)
X exercise in 32s (ID 161917097783)
  X Merge the legs into one exercise observation

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
build: .github#4

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0n5wyawAAAAD3c2K8bXTwS5B6oA8cvUmQUEhYMzFFREdFMDIyMABFZGdl
build: .github#7

! Failed to restore: Cache service responded with 400
build: .github#24

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, wheel): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-prepare: .github#9

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, sdist): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / prepare: .github#10

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / build-core / build-core: .github#5

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0Ep8yawAAAABbcoamcbkNQLtN+Xeq9mNEQ0gxQUEyMDMwODEzMDUyAEVkZ2U=
qualify-ci / build-core / build-core: .github#7

! Failed to restore: Cache service responded with 400
qualify-ci / build-core / build-core: .github#25

Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0-2 Release · 52347693849
Triggered via workflow_dispatch about 20 minutes ago

JOBS
✓ identity in 45s (ID 161906985086)
✓ build in 45s (ID 161907501111)
✓ exercise-legs (ubuntu-latest, wheel) in 1m1s (ID 161908030480)
X exercise-legs (macos-latest, wheel) in 15m1s (ID 161908030518)
✓ qualify-prepare in 32s (ID 161908030536)
✓ exercise-legs (ubuntu-latest, sdist) in 58s (ID 161908030537)
✓ exercise-legs (macos-latest, sdist) in 1m45s (ID 161908030548)
- stash in 0s (ID 161908033166)
✓ qualify-ci / prepare in 18s (ID 161908558720)
- qualify-ci / docs-build in 0s (ID 161908561111)
- qualify-ci / release-core-floor-smoke in 0s (ID 161908562743)
✓ qualify-ci / build-core / build-core in 8m49s (ID 161908971846)
✓ qualify-ci / ace-page-group-isolation in 1m15s (ID 161914367407)
✓ qualify-ci / tutorial-tests in 1m8s (ID 161914367513)
✓ qualify-ci / lint in 6m49s (ID 161914367524)
* qualify-ci / perf-floors (ID 161914367556)
  * Run slow tests
* qualify-ci / visual-test (ID 161914367642)
  * Check TUI screenshots
* qualify-ci / test (3.12) (ID 161914368638)
  * Run tests (coverage leg)
* qualify-ci / test (3.13) (ID 161914368736)
  * Run tests
* qualify-ci / test (3.14) (ID 161914368959)
  * Run tests
- qualify-ci / test-shard in 0s (ID 161914370553)
X exercise in 32s (ID 161917097783)
  X Merge the legs into one exercise observation

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
build: .github#4

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0n5wyawAAAAD3c2K8bXTwS5B6oA8cvUmQUEhYMzFFREdFMDIyMABFZGdl
build: .github#7

! Failed to restore: Cache service responded with 400
build: .github#24

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, wheel): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-prepare: .github#9

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, sdist): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / prepare: .github#10

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / build-core / build-core: .github#5

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0Ep8yawAAAABbcoamcbkNQLtN+Xeq9mNEQ0gxQUEyMDMwODEzMDUyAEVkZ2U=
qualify-ci / build-core / build-core: .github#7

! Failed to restore: Cache service responded with 400
qualify-ci / build-core / build-core: .github#25

Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0-2 Release · 52347693849
Triggered via workflow_dispatch about 21 minutes ago

JOBS
✓ identity in 45s (ID 161906985086)
✓ build in 45s (ID 161907501111)
✓ exercise-legs (ubuntu-latest, wheel) in 1m1s (ID 161908030480)
X exercise-legs (macos-latest, wheel) in 15m1s (ID 161908030518)
✓ qualify-prepare in 32s (ID 161908030536)
✓ exercise-legs (ubuntu-latest, sdist) in 58s (ID 161908030537)
✓ exercise-legs (macos-latest, sdist) in 1m45s (ID 161908030548)
- stash in 0s (ID 161908033166)
✓ qualify-ci / prepare in 18s (ID 161908558720)
- qualify-ci / docs-build in 0s (ID 161908561111)
- qualify-ci / release-core-floor-smoke in 0s (ID 161908562743)
✓ qualify-ci / build-core / build-core in 8m49s (ID 161908971846)
✓ qualify-ci / ace-page-group-isolation in 1m15s (ID 161914367407)
✓ qualify-ci / tutorial-tests in 1m8s (ID 161914367513)
✓ qualify-ci / lint in 6m49s (ID 161914367524)
* qualify-ci / perf-floors (ID 161914367556)
  * Run Phase 7E regression floor
* qualify-ci / visual-test (ID 161914367642)
  * Check TUI screenshots
* qualify-ci / test (3.12) (ID 161914368638)
  * Run tests (coverage leg)
* qualify-ci / test (3.13) (ID 161914368736)
  * Run tests
* qualify-ci / test (3.14) (ID 161914368959)
  * Run tests
- qualify-ci / test-shard in 0s (ID 161914370553)
X exercise in 32s (ID 161917097783)
  X Merge the legs into one exercise observation

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
build: .github#4

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0n5wyawAAAAD3c2K8bXTwS5B6oA8cvUmQUEhYMzFFREdFMDIyMABFZGdl
build: .github#7

! Failed to restore: Cache service responded with 400
build: .github#24

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, wheel): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-prepare: .github#9

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, sdist): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / prepare: .github#10

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / build-core / build-core: .github#5

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0Ep8yawAAAABbcoamcbkNQLtN+Xeq9mNEQ0gxQUEyMDMwODEzMDUyAEVkZ2U=
qualify-ci / build-core / build-core: .github#7

! Failed to restore: Cache service responded with 400
qualify-ci / build-core / build-core: .github#25

Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0-2 Release · 52347693849
Triggered via workflow_dispatch about 22 minutes ago

JOBS
✓ identity in 45s (ID 161906985086)
✓ build in 45s (ID 161907501111)
✓ exercise-legs (ubuntu-latest, wheel) in 1m1s (ID 161908030480)
X exercise-legs (macos-latest, wheel) in 15m1s (ID 161908030518)
✓ qualify-prepare in 32s (ID 161908030536)
✓ exercise-legs (ubuntu-latest, sdist) in 58s (ID 161908030537)
✓ exercise-legs (macos-latest, sdist) in 1m45s (ID 161908030548)
- stash in 0s (ID 161908033166)
✓ qualify-ci / prepare in 18s (ID 161908558720)
- qualify-ci / docs-build in 0s (ID 161908561111)
- qualify-ci / release-core-floor-smoke in 0s (ID 161908562743)
✓ qualify-ci / build-core / build-core in 8m49s (ID 161908971846)
✓ qualify-ci / ace-page-group-isolation in 1m15s (ID 161914367407)
✓ qualify-ci / tutorial-tests in 1m8s (ID 161914367513)
✓ qualify-ci / lint in 6m49s (ID 161914367524)
* qualify-ci / perf-floors (ID 161914367556)
  * Upload plugins catalog-scale floor-check report
* qualify-ci / visual-test (ID 161914367642)
  * Check TUI screenshots
* qualify-ci / test (3.12) (ID 161914368638)
  * Run tests (coverage leg)
* qualify-ci / test (3.13) (ID 161914368736)
  * Run tests
* qualify-ci / test (3.14) (ID 161914368959)
  * Run tests
- qualify-ci / test-shard in 0s (ID 161914370553)
X exercise in 32s (ID 161917097783)
  X Merge the legs into one exercise observation

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
build: .github#4

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0n5wyawAAAAD3c2K8bXTwS5B6oA8cvUmQUEhYMzFFREdFMDIyMABFZGdl
build: .github#7

! Failed to restore: Cache service responded with 400
build: .github#24

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, wheel): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-prepare: .github#9

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, sdist): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / prepare: .github#10

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / build-core / build-core: .github#5

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0Ep8yawAAAABbcoamcbkNQLtN+Xeq9mNEQ0gxQUEyMDMwODEzMDUyAEVkZ2U=
qualify-ci / build-core / build-core: .github#7

! Failed to restore: Cache service responded with 400
qualify-ci / build-core / build-core: .github#25

Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0-2 Release · 52347693849
Triggered via workflow_dispatch about 23 minutes ago

JOBS
✓ identity in 45s (ID 161906985086)
✓ build in 45s (ID 161907501111)
✓ exercise-legs (ubuntu-latest, wheel) in 1m1s (ID 161908030480)
X exercise-legs (macos-latest, wheel) in 15m1s (ID 161908030518)
✓ qualify-prepare in 32s (ID 161908030536)
✓ exercise-legs (ubuntu-latest, sdist) in 58s (ID 161908030537)
✓ exercise-legs (macos-latest, sdist) in 1m45s (ID 161908030548)
- stash in 0s (ID 161908033166)
✓ qualify-ci / prepare in 18s (ID 161908558720)
- qualify-ci / docs-build in 0s (ID 161908561111)
- qualify-ci / release-core-floor-smoke in 0s (ID 161908562743)
✓ qualify-ci / build-core / build-core in 8m49s (ID 161908971846)
✓ qualify-ci / ace-page-group-isolation in 1m15s (ID 161914367407)
✓ qualify-ci / tutorial-tests in 1m8s (ID 161914367513)
✓ qualify-ci / lint in 6m49s (ID 161914367524)
* qualify-ci / perf-floors (ID 161914367556)
  * Run bead history-independence gate (1x+4x)
* qualify-ci / visual-test (ID 161914367642)
  * Check TUI screenshots
* qualify-ci / test (3.12) (ID 161914368638)
  * Run tests (coverage leg)
* qualify-ci / test (3.13) (ID 161914368736)
  * Run tests
* qualify-ci / test (3.14) (ID 161914368959)
  * Run tests
- qualify-ci / test-shard in 0s (ID 161914370553)
X exercise in 32s (ID 161917097783)
  X Merge the legs into one exercise observation

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
build: .github#4

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0n5wyawAAAAD3c2K8bXTwS5B6oA8cvUmQUEhYMzFFREdFMDIyMABFZGdl
build: .github#7

! Failed to restore: Cache service responded with 400
build: .github#24

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, wheel): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-prepare: .github#9

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, sdist): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / prepare: .github#10

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / build-core / build-core: .github#5

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0Ep8yawAAAABbcoamcbkNQLtN+Xeq9mNEQ0gxQUEyMDMwODEzMDUyAEVkZ2U=
qualify-ci / build-core / build-core: .github#7

! Failed to restore: Cache service responded with 400
qualify-ci / build-core / build-core: .github#25

Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0-2 Release · 52347693849
Triggered via workflow_dispatch about 24 minutes ago

JOBS
✓ identity in 45s (ID 161906985086)
✓ build in 45s (ID 161907501111)
✓ exercise-legs (ubuntu-latest, wheel) in 1m1s (ID 161908030480)
X exercise-legs (macos-latest, wheel) in 15m1s (ID 161908030518)
✓ qualify-prepare in 32s (ID 161908030536)
✓ exercise-legs (ubuntu-latest, sdist) in 58s (ID 161908030537)
✓ exercise-legs (macos-latest, sdist) in 1m45s (ID 161908030548)
- stash in 0s (ID 161908033166)
✓ qualify-ci / prepare in 18s (ID 161908558720)
- qualify-ci / docs-build in 0s (ID 161908561111)
- qualify-ci / release-core-floor-smoke in 0s (ID 161908562743)
✓ qualify-ci / build-core / build-core in 8m49s (ID 161908971846)
✓ qualify-ci / ace-page-group-isolation in 1m15s (ID 161914367407)
✓ qualify-ci / tutorial-tests in 1m8s (ID 161914367513)
✓ qualify-ci / lint in 6m49s (ID 161914367524)
✓ qualify-ci / perf-floors in 11m16s (ID 161914367556)
* qualify-ci / visual-test (ID 161914367642)
  * Check TUI screenshots
* qualify-ci / test (3.12) (ID 161914368638)
  * Run tests (coverage leg)
* qualify-ci / test (3.13) (ID 161914368736)
  * Run tests
* qualify-ci / test (3.14) (ID 161914368959)
  * Run tests
- qualify-ci / test-shard in 0s (ID 161914370553)
X exercise in 32s (ID 161917097783)
  X Merge the legs into one exercise observation

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
build: .github#4

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0n5wyawAAAAD3c2K8bXTwS5B6oA8cvUmQUEhYMzFFREdFMDIyMABFZGdl
build: .github#7

! Failed to restore: Cache service responded with 400
build: .github#24

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, wheel): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-prepare: .github#9

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, sdist): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / prepare: .github#10

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / build-core / build-core: .github#5

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0Ep8yawAAAABbcoamcbkNQLtN+Xeq9mNEQ0gxQUEyMDMwODEzMDUyAEVkZ2U=
qualify-ci / build-core / build-core: .github#7

! Failed to restore: Cache service responded with 400
qualify-ci / build-core / build-core: .github#25

Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0-2 Release · 52347693849
Triggered via workflow_dispatch about 25 minutes ago

JOBS
✓ identity in 45s (ID 161906985086)
✓ build in 45s (ID 161907501111)
✓ exercise-legs (ubuntu-latest, wheel) in 1m1s (ID 161908030480)
X exercise-legs (macos-latest, wheel) in 15m1s (ID 161908030518)
✓ qualify-prepare in 32s (ID 161908030536)
✓ exercise-legs (ubuntu-latest, sdist) in 58s (ID 161908030537)
✓ exercise-legs (macos-latest, sdist) in 1m45s (ID 161908030548)
- stash in 0s (ID 161908033166)
✓ qualify-ci / prepare in 18s (ID 161908558720)
- qualify-ci / docs-build in 0s (ID 161908561111)
- qualify-ci / release-core-floor-smoke in 0s (ID 161908562743)
✓ qualify-ci / build-core / build-core in 8m49s (ID 161908971846)
✓ qualify-ci / ace-page-group-isolation in 1m15s (ID 161914367407)
✓ qualify-ci / tutorial-tests in 1m8s (ID 161914367513)
✓ qualify-ci / lint in 6m49s (ID 161914367524)
✓ qualify-ci / perf-floors in 11m16s (ID 161914367556)
* qualify-ci / visual-test (ID 161914367642)
  * Check TUI screenshots
* qualify-ci / test (3.12) (ID 161914368638)
  * Run tests (coverage leg)
* qualify-ci / test (3.13) (ID 161914368736)
  * Run tests
* qualify-ci / test (3.14) (ID 161914368959)
  * Run tests
- qualify-ci / test-shard in 0s (ID 161914370553)
X exercise in 32s (ID 161917097783)
  X Merge the legs into one exercise observation

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
build: .github#4

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0n5wyawAAAAD3c2K8bXTwS5B6oA8cvUmQUEhYMzFFREdFMDIyMABFZGdl
build: .github#7

! Failed to restore: Cache service responded with 400
build: .github#24

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, wheel): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-prepare: .github#9

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, sdist): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / prepare: .github#10

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / build-core / build-core: .github#5

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0Ep8yawAAAABbcoamcbkNQLtN+Xeq9mNEQ0gxQUEyMDMwODEzMDUyAEVkZ2U=
qualify-ci / build-core / build-core: .github#7

! Failed to restore: Cache service responded with 400
qualify-ci / build-core / build-core: .github#25

Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0-2 Release · 52347693849
Triggered via workflow_dispatch about 26 minutes ago

JOBS
✓ identity in 45s (ID 161906985086)
✓ build in 45s (ID 161907501111)
✓ exercise-legs (ubuntu-latest, wheel) in 1m1s (ID 161908030480)
X exercise-legs (macos-latest, wheel) in 15m1s (ID 161908030518)
✓ qualify-prepare in 32s (ID 161908030536)
✓ exercise-legs (ubuntu-latest, sdist) in 58s (ID 161908030537)
✓ exercise-legs (macos-latest, sdist) in 1m45s (ID 161908030548)
- stash in 0s (ID 161908033166)
✓ qualify-ci / prepare in 18s (ID 161908558720)
- qualify-ci / docs-build in 0s (ID 161908561111)
- qualify-ci / release-core-floor-smoke in 0s (ID 161908562743)
✓ qualify-ci / build-core / build-core in 8m49s (ID 161908971846)
✓ qualify-ci / ace-page-group-isolation in 1m15s (ID 161914367407)
✓ qualify-ci / tutorial-tests in 1m8s (ID 161914367513)
✓ qualify-ci / lint in 6m49s (ID 161914367524)
✓ qualify-ci / perf-floors in 11m16s (ID 161914367556)
* qualify-ci / visual-test (ID 161914367642)
  * Check TUI screenshots
* qualify-ci / test (3.12) (ID 161914368638)
  * Run tests (coverage leg)
* qualify-ci / test (3.13) (ID 161914368736)
  * Run tests
* qualify-ci / test (3.14) (ID 161914368959)
  * Run tests
- qualify-ci / test-shard in 0s (ID 161914370553)
X exercise in 32s (ID 161917097783)
  X Merge the legs into one exercise observation

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
build: .github#4

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0n5wyawAAAAD3c2K8bXTwS5B6oA8cvUmQUEhYMzFFREdFMDIyMABFZGdl
build: .github#7

! Failed to restore: Cache service responded with 400
build: .github#24

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, wheel): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-prepare: .github#9

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, sdist): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / prepare: .github#10

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / build-core / build-core: .github#5

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0Ep8yawAAAABbcoamcbkNQLtN+Xeq9mNEQ0gxQUEyMDMwODEzMDUyAEVkZ2U=
qualify-ci / build-core / build-core: .github#7

! Failed to restore: Cache service responded with 400
qualify-ci / build-core / build-core: .github#25

Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0-2 Release · 52347693849
Triggered via workflow_dispatch about 27 minutes ago

JOBS
✓ identity in 45s (ID 161906985086)
✓ build in 45s (ID 161907501111)
✓ exercise-legs (ubuntu-latest, wheel) in 1m1s (ID 161908030480)
X exercise-legs (macos-latest, wheel) in 15m1s (ID 161908030518)
✓ qualify-prepare in 32s (ID 161908030536)
✓ exercise-legs (ubuntu-latest, sdist) in 58s (ID 161908030537)
✓ exercise-legs (macos-latest, sdist) in 1m45s (ID 161908030548)
- stash in 0s (ID 161908033166)
✓ qualify-ci / prepare in 18s (ID 161908558720)
- qualify-ci / docs-build in 0s (ID 161908561111)
- qualify-ci / release-core-floor-smoke in 0s (ID 161908562743)
✓ qualify-ci / build-core / build-core in 8m49s (ID 161908971846)
✓ qualify-ci / ace-page-group-isolation in 1m15s (ID 161914367407)
✓ qualify-ci / tutorial-tests in 1m8s (ID 161914367513)
✓ qualify-ci / lint in 6m49s (ID 161914367524)
✓ qualify-ci / perf-floors in 11m16s (ID 161914367556)
* qualify-ci / visual-test (ID 161914367642)
  * Check TUI screenshots
* qualify-ci / test (3.12) (ID 161914368638)
  * Run tests (coverage leg)
* qualify-ci / test (3.13) (ID 161914368736)
  * Run tests
* qualify-ci / test (3.14) (ID 161914368959)
  * Run tests
- qualify-ci / test-shard in 0s (ID 161914370553)
X exercise in 32s (ID 161917097783)
  X Merge the legs into one exercise observation

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
build: .github#4

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0n5wyawAAAAD3c2K8bXTwS5B6oA8cvUmQUEhYMzFFREdFMDIyMABFZGdl
build: .github#7

! Failed to restore: Cache service responded with 400
build: .github#24

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, wheel): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-prepare: .github#9

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, sdist): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / prepare: .github#10

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / build-core / build-core: .github#5

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0Ep8yawAAAABbcoamcbkNQLtN+Xeq9mNEQ0gxQUEyMDMwODEzMDUyAEVkZ2U=
qualify-ci / build-core / build-core: .github#7

! Failed to restore: Cache service responded with 400
qualify-ci / build-core / build-core: .github#25

Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0-2 Release · 52347693849
Triggered via workflow_dispatch about 28 minutes ago

JOBS
✓ identity in 45s (ID 161906985086)
✓ build in 45s (ID 161907501111)
✓ exercise-legs (ubuntu-latest, wheel) in 1m1s (ID 161908030480)
X exercise-legs (macos-latest, wheel) in 15m1s (ID 161908030518)
✓ qualify-prepare in 32s (ID 161908030536)
✓ exercise-legs (ubuntu-latest, sdist) in 58s (ID 161908030537)
✓ exercise-legs (macos-latest, sdist) in 1m45s (ID 161908030548)
- stash in 0s (ID 161908033166)
✓ qualify-ci / prepare in 18s (ID 161908558720)
- qualify-ci / docs-build in 0s (ID 161908561111)
- qualify-ci / release-core-floor-smoke in 0s (ID 161908562743)
✓ qualify-ci / build-core / build-core in 8m49s (ID 161908971846)
✓ qualify-ci / ace-page-group-isolation in 1m15s (ID 161914367407)
✓ qualify-ci / tutorial-tests in 1m8s (ID 161914367513)
✓ qualify-ci / lint in 6m49s (ID 161914367524)
✓ qualify-ci / perf-floors in 11m16s (ID 161914367556)
* qualify-ci / visual-test (ID 161914367642)
  * Check TUI screenshots
* qualify-ci / test (3.12) (ID 161914368638)
  * Run tests (coverage leg)
* qualify-ci / test (3.13) (ID 161914368736)
  * Run tests
* qualify-ci / test (3.14) (ID 161914368959)
  * Run tests
- qualify-ci / test-shard in 0s (ID 161914370553)
X exercise in 32s (ID 161917097783)
  X Merge the legs into one exercise observation

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
build: .github#4

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0n5wyawAAAAD3c2K8bXTwS5B6oA8cvUmQUEhYMzFFREdFMDIyMABFZGdl
build: .github#7

! Failed to restore: Cache service responded with 400
build: .github#24

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, wheel): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-prepare: .github#9

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, sdist): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / prepare: .github#10

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / build-core / build-core: .github#5

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0Ep8yawAAAABbcoamcbkNQLtN+Xeq9mNEQ0gxQUEyMDMwODEzMDUyAEVkZ2U=
qualify-ci / build-core / build-core: .github#7

! Failed to restore: Cache service responded with 400
qualify-ci / build-core / build-core: .github#25

Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0-2 Release · 52347693849
Triggered via workflow_dispatch about 29 minutes ago

JOBS
✓ identity in 45s (ID 161906985086)
✓ build in 45s (ID 161907501111)
✓ exercise-legs (ubuntu-latest, wheel) in 1m1s (ID 161908030480)
X exercise-legs (macos-latest, wheel) in 15m1s (ID 161908030518)
✓ qualify-prepare in 32s (ID 161908030536)
✓ exercise-legs (ubuntu-latest, sdist) in 58s (ID 161908030537)
✓ exercise-legs (macos-latest, sdist) in 1m45s (ID 161908030548)
- stash in 0s (ID 161908033166)
✓ qualify-ci / prepare in 18s (ID 161908558720)
- qualify-ci / docs-build in 0s (ID 161908561111)
- qualify-ci / release-core-floor-smoke in 0s (ID 161908562743)
✓ qualify-ci / build-core / build-core in 8m49s (ID 161908971846)
✓ qualify-ci / ace-page-group-isolation in 1m15s (ID 161914367407)
✓ qualify-ci / tutorial-tests in 1m8s (ID 161914367513)
✓ qualify-ci / lint in 6m49s (ID 161914367524)
✓ qualify-ci / perf-floors in 11m16s (ID 161914367556)
* qualify-ci / visual-test (ID 161914367642)
  * Check TUI screenshots
* qualify-ci / test (3.12) (ID 161914368638)
  * Run tests (coverage leg)
* qualify-ci / test (3.13) (ID 161914368736)
  * Run tests
* qualify-ci / test (3.14) (ID 161914368959)
  * Run tests
- qualify-ci / test-shard in 0s (ID 161914370553)
X exercise in 32s (ID 161917097783)
  X Merge the legs into one exercise observation

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
build: .github#4

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0n5wyawAAAAD3c2K8bXTwS5B6oA8cvUmQUEhYMzFFREdFMDIyMABFZGdl
build: .github#7

! Failed to restore: Cache service responded with 400
build: .github#24

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, wheel): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-prepare: .github#9

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, sdist): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / prepare: .github#10

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / build-core / build-core: .github#5

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0Ep8yawAAAABbcoamcbkNQLtN+Xeq9mNEQ0gxQUEyMDMwODEzMDUyAEVkZ2U=
qualify-ci / build-core / build-core: .github#7

! Failed to restore: Cache service responded with 400
qualify-ci / build-core / build-core: .github#25

Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0-2 Release · 52347693849
Triggered via workflow_dispatch about 30 minutes ago

JOBS
✓ identity in 45s (ID 161906985086)
✓ build in 45s (ID 161907501111)
✓ exercise-legs (ubuntu-latest, wheel) in 1m1s (ID 161908030480)
X exercise-legs (macos-latest, wheel) in 15m1s (ID 161908030518)
✓ qualify-prepare in 32s (ID 161908030536)
✓ exercise-legs (ubuntu-latest, sdist) in 58s (ID 161908030537)
✓ exercise-legs (macos-latest, sdist) in 1m45s (ID 161908030548)
- stash in 0s (ID 161908033166)
✓ qualify-ci / prepare in 18s (ID 161908558720)
- qualify-ci / docs-build in 0s (ID 161908561111)
- qualify-ci / release-core-floor-smoke in 0s (ID 161908562743)
✓ qualify-ci / build-core / build-core in 8m49s (ID 161908971846)
✓ qualify-ci / ace-page-group-isolation in 1m15s (ID 161914367407)
✓ qualify-ci / tutorial-tests in 1m8s (ID 161914367513)
✓ qualify-ci / lint in 6m49s (ID 161914367524)
✓ qualify-ci / perf-floors in 11m16s (ID 161914367556)
* qualify-ci / visual-test (ID 161914367642)
  * Check TUI screenshots
* qualify-ci / test (3.12) (ID 161914368638)
  * Run tests (coverage leg)
* qualify-ci / test (3.13) (ID 161914368736)
  * Run tests
* qualify-ci / test (3.14) (ID 161914368959)
  * Run tests
- qualify-ci / test-shard in 0s (ID 161914370553)
X exercise in 32s (ID 161917097783)
  X Merge the legs into one exercise observation

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
build: .github#4

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0n5wyawAAAAD3c2K8bXTwS5B6oA8cvUmQUEhYMzFFREdFMDIyMABFZGdl
build: .github#7

! Failed to restore: Cache service responded with 400
build: .github#24

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, wheel): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-prepare: .github#9

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, sdist): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / prepare: .github#10

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / build-core / build-core: .github#5

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0Ep8yawAAAABbcoamcbkNQLtN+Xeq9mNEQ0gxQUEyMDMwODEzMDUyAEVkZ2U=
qualify-ci / build-core / build-core: .github#7

! Failed to restore: Cache service responded with 400
qualify-ci / build-core / build-core: .github#25

Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0-2 Release · 52347693849
Triggered via workflow_dispatch about 31 minutes ago

JOBS
✓ identity in 45s (ID 161906985086)
✓ build in 45s (ID 161907501111)
✓ exercise-legs (ubuntu-latest, wheel) in 1m1s (ID 161908030480)
X exercise-legs (macos-latest, wheel) in 15m1s (ID 161908030518)
✓ qualify-prepare in 32s (ID 161908030536)
✓ exercise-legs (ubuntu-latest, sdist) in 58s (ID 161908030537)
✓ exercise-legs (macos-latest, sdist) in 1m45s (ID 161908030548)
- stash in 0s (ID 161908033166)
✓ qualify-ci / prepare in 18s (ID 161908558720)
- qualify-ci / docs-build in 0s (ID 161908561111)
- qualify-ci / release-core-floor-smoke in 0s (ID 161908562743)
✓ qualify-ci / build-core / build-core in 8m49s (ID 161908971846)
✓ qualify-ci / ace-page-group-isolation in 1m15s (ID 161914367407)
✓ qualify-ci / tutorial-tests in 1m8s (ID 161914367513)
✓ qualify-ci / lint in 6m49s (ID 161914367524)
✓ qualify-ci / perf-floors in 11m16s (ID 161914367556)
* qualify-ci / visual-test (ID 161914367642)
  * Check TUI screenshots
* qualify-ci / test (3.12) (ID 161914368638)
  * Run tests (coverage leg)
* qualify-ci / test (3.13) (ID 161914368736)
  * Run tests
* qualify-ci / test (3.14) (ID 161914368959)
  * Run tests
- qualify-ci / test-shard in 0s (ID 161914370553)
X exercise in 32s (ID 161917097783)
  X Merge the legs into one exercise observation

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
build: .github#4

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0n5wyawAAAAD3c2K8bXTwS5B6oA8cvUmQUEhYMzFFREdFMDIyMABFZGdl
build: .github#7

! Failed to restore: Cache service responded with 400
build: .github#24

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, wheel): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-prepare: .github#9

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, sdist): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / prepare: .github#10

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / build-core / build-core: .github#5

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0Ep8yawAAAABbcoamcbkNQLtN+Xeq9mNEQ0gxQUEyMDMwODEzMDUyAEVkZ2U=
qualify-ci / build-core / build-core: .github#7

! Failed to restore: Cache service responded with 400
qualify-ci / build-core / build-core: .github#25

Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0-2 Release · 52347693849
Triggered via workflow_dispatch about 32 minutes ago

JOBS
✓ identity in 45s (ID 161906985086)
✓ build in 45s (ID 161907501111)
✓ exercise-legs (ubuntu-latest, wheel) in 1m1s (ID 161908030480)
X exercise-legs (macos-latest, wheel) in 15m1s (ID 161908030518)
✓ qualify-prepare in 32s (ID 161908030536)
✓ exercise-legs (ubuntu-latest, sdist) in 58s (ID 161908030537)
✓ exercise-legs (macos-latest, sdist) in 1m45s (ID 161908030548)
- stash in 0s (ID 161908033166)
✓ qualify-ci / prepare in 18s (ID 161908558720)
- qualify-ci / docs-build in 0s (ID 161908561111)
- qualify-ci / release-core-floor-smoke in 0s (ID 161908562743)
✓ qualify-ci / build-core / build-core in 8m49s (ID 161908971846)
✓ qualify-ci / ace-page-group-isolation in 1m15s (ID 161914367407)
✓ qualify-ci / tutorial-tests in 1m8s (ID 161914367513)
✓ qualify-ci / lint in 6m49s (ID 161914367524)
✓ qualify-ci / perf-floors in 11m16s (ID 161914367556)
* qualify-ci / visual-test (ID 161914367642)
  * Check TUI screenshots
* qualify-ci / test (3.12) (ID 161914368638)
  * Run tests (coverage leg)
* qualify-ci / test (3.13) (ID 161914368736)
  * Run tests
* qualify-ci / test (3.14) (ID 161914368959)
  * Run tests
- qualify-ci / test-shard in 0s (ID 161914370553)
X exercise in 32s (ID 161917097783)
  X Merge the legs into one exercise observation

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
build: .github#4

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0n5wyawAAAAD3c2K8bXTwS5B6oA8cvUmQUEhYMzFFREdFMDIyMABFZGdl
build: .github#7

! Failed to restore: Cache service responded with 400
build: .github#24

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, wheel): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-prepare: .github#9

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, sdist): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / prepare: .github#10

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / build-core / build-core: .github#5

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0Ep8yawAAAABbcoamcbkNQLtN+Xeq9mNEQ0gxQUEyMDMwODEzMDUyAEVkZ2U=
qualify-ci / build-core / build-core: .github#7

! Failed to restore: Cache service responded with 400
qualify-ci / build-core / build-core: .github#25

Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0-2 Release · 52347693849
Triggered via workflow_dispatch about 33 minutes ago

JOBS
✓ identity in 45s (ID 161906985086)
✓ build in 45s (ID 161907501111)
✓ exercise-legs (ubuntu-latest, wheel) in 1m1s (ID 161908030480)
X exercise-legs (macos-latest, wheel) in 15m1s (ID 161908030518)
✓ qualify-prepare in 32s (ID 161908030536)
✓ exercise-legs (ubuntu-latest, sdist) in 58s (ID 161908030537)
✓ exercise-legs (macos-latest, sdist) in 1m45s (ID 161908030548)
- stash in 0s (ID 161908033166)
✓ qualify-ci / prepare in 18s (ID 161908558720)
- qualify-ci / docs-build in 0s (ID 161908561111)
- qualify-ci / release-core-floor-smoke in 0s (ID 161908562743)
✓ qualify-ci / build-core / build-core in 8m49s (ID 161908971846)
✓ qualify-ci / ace-page-group-isolation in 1m15s (ID 161914367407)
✓ qualify-ci / tutorial-tests in 1m8s (ID 161914367513)
✓ qualify-ci / lint in 6m49s (ID 161914367524)
✓ qualify-ci / perf-floors in 11m16s (ID 161914367556)
* qualify-ci / visual-test (ID 161914367642)
  * Check TUI screenshots
* qualify-ci / test (3.12) (ID 161914368638)
  * Run tests (coverage leg)
* qualify-ci / test (3.13) (ID 161914368736)
  * Run tests
* qualify-ci / test (3.14) (ID 161914368959)
  * Run tests
- qualify-ci / test-shard in 0s (ID 161914370553)
X exercise in 32s (ID 161917097783)
  X Merge the legs into one exercise observation

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
build: .github#4

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0n5wyawAAAAD3c2K8bXTwS5B6oA8cvUmQUEhYMzFFREdFMDIyMABFZGdl
build: .github#7

! Failed to restore: Cache service responded with 400
build: .github#24

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, wheel): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-prepare: .github#9

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, sdist): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / prepare: .github#10

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / build-core / build-core: .github#5

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0Ep8yawAAAABbcoamcbkNQLtN+Xeq9mNEQ0gxQUEyMDMwODEzMDUyAEVkZ2U=
qualify-ci / build-core / build-core: .github#7

! Failed to restore: Cache service responded with 400
qualify-ci / build-core / build-core: .github#25

Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0-2 Release · 52347693849
Triggered via workflow_dispatch about 34 minutes ago

JOBS
✓ identity in 45s (ID 161906985086)
✓ build in 45s (ID 161907501111)
✓ exercise-legs (ubuntu-latest, wheel) in 1m1s (ID 161908030480)
X exercise-legs (macos-latest, wheel) in 15m1s (ID 161908030518)
✓ qualify-prepare in 32s (ID 161908030536)
✓ exercise-legs (ubuntu-latest, sdist) in 58s (ID 161908030537)
✓ exercise-legs (macos-latest, sdist) in 1m45s (ID 161908030548)
- stash in 0s (ID 161908033166)
✓ qualify-ci / prepare in 18s (ID 161908558720)
- qualify-ci / docs-build in 0s (ID 161908561111)
- qualify-ci / release-core-floor-smoke in 0s (ID 161908562743)
✓ qualify-ci / build-core / build-core in 8m49s (ID 161908971846)
✓ qualify-ci / ace-page-group-isolation in 1m15s (ID 161914367407)
✓ qualify-ci / tutorial-tests in 1m8s (ID 161914367513)
✓ qualify-ci / lint in 6m49s (ID 161914367524)
✓ qualify-ci / perf-floors in 11m16s (ID 161914367556)
* qualify-ci / visual-test (ID 161914367642)
  * Check TUI screenshots
* qualify-ci / test (3.12) (ID 161914368638)
  * Run tests (coverage leg)
* qualify-ci / test (3.13) (ID 161914368736)
  * Run tests
* qualify-ci / test (3.14) (ID 161914368959)
  * Run tests
- qualify-ci / test-shard in 0s (ID 161914370553)
X exercise in 32s (ID 161917097783)
  X Merge the legs into one exercise observation

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
build: .github#4

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0n5wyawAAAAD3c2K8bXTwS5B6oA8cvUmQUEhYMzFFREdFMDIyMABFZGdl
build: .github#7

! Failed to restore: Cache service responded with 400
build: .github#24

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, wheel): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-prepare: .github#9

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, sdist): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / prepare: .github#10

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / build-core / build-core: .github#5

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0Ep8yawAAAABbcoamcbkNQLtN+Xeq9mNEQ0gxQUEyMDMwODEzMDUyAEVkZ2U=
qualify-ci / build-core / build-core: .github#7

! Failed to restore: Cache service responded with 400
qualify-ci / build-core / build-core: .github#25

Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0-2 Release · 52347693849
Triggered via workflow_dispatch about 35 minutes ago

JOBS
✓ identity in 45s (ID 161906985086)
✓ build in 45s (ID 161907501111)
✓ exercise-legs (ubuntu-latest, wheel) in 1m1s (ID 161908030480)
X exercise-legs (macos-latest, wheel) in 15m1s (ID 161908030518)
✓ qualify-prepare in 32s (ID 161908030536)
✓ exercise-legs (ubuntu-latest, sdist) in 58s (ID 161908030537)
✓ exercise-legs (macos-latest, sdist) in 1m45s (ID 161908030548)
- stash in 0s (ID 161908033166)
✓ qualify-ci / prepare in 18s (ID 161908558720)
- qualify-ci / docs-build in 0s (ID 161908561111)
- qualify-ci / release-core-floor-smoke in 0s (ID 161908562743)
✓ qualify-ci / build-core / build-core in 8m49s (ID 161908971846)
✓ qualify-ci / ace-page-group-isolation in 1m15s (ID 161914367407)
✓ qualify-ci / tutorial-tests in 1m8s (ID 161914367513)
✓ qualify-ci / lint in 6m49s (ID 161914367524)
✓ qualify-ci / perf-floors in 11m16s (ID 161914367556)
* qualify-ci / visual-test (ID 161914367642)
  * Check TUI screenshots
* qualify-ci / test (3.12) (ID 161914368638)
  * Run tests (coverage leg)
* qualify-ci / test (3.13) (ID 161914368736)
  * Run tests
* qualify-ci / test (3.14) (ID 161914368959)
  * Run tests
- qualify-ci / test-shard in 0s (ID 161914370553)
X exercise in 32s (ID 161917097783)
  X Merge the legs into one exercise observation

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
build: .github#4

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0n5wyawAAAAD3c2K8bXTwS5B6oA8cvUmQUEhYMzFFREdFMDIyMABFZGdl
build: .github#7

! Failed to restore: Cache service responded with 400
build: .github#24

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, wheel): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-prepare: .github#9

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, sdist): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / prepare: .github#10

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / build-core / build-core: .github#5

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0Ep8yawAAAABbcoamcbkNQLtN+Xeq9mNEQ0gxQUEyMDMwODEzMDUyAEVkZ2U=
qualify-ci / build-core / build-core: .github#7

! Failed to restore: Cache service responded with 400
qualify-ci / build-core / build-core: .github#25

Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0-2 Release · 52347693849
Triggered via workflow_dispatch about 36 minutes ago

JOBS
✓ identity in 45s (ID 161906985086)
✓ build in 45s (ID 161907501111)
✓ exercise-legs (ubuntu-latest, wheel) in 1m1s (ID 161908030480)
X exercise-legs (macos-latest, wheel) in 15m1s (ID 161908030518)
✓ qualify-prepare in 32s (ID 161908030536)
✓ exercise-legs (ubuntu-latest, sdist) in 58s (ID 161908030537)
✓ exercise-legs (macos-latest, sdist) in 1m45s (ID 161908030548)
- stash in 0s (ID 161908033166)
✓ qualify-ci / prepare in 18s (ID 161908558720)
- qualify-ci / docs-build in 0s (ID 161908561111)
- qualify-ci / release-core-floor-smoke in 0s (ID 161908562743)
✓ qualify-ci / build-core / build-core in 8m49s (ID 161908971846)
✓ qualify-ci / ace-page-group-isolation in 1m15s (ID 161914367407)
✓ qualify-ci / tutorial-tests in 1m8s (ID 161914367513)
✓ qualify-ci / lint in 6m49s (ID 161914367524)
✓ qualify-ci / perf-floors in 11m16s (ID 161914367556)
* qualify-ci / visual-test (ID 161914367642)
  * Check TUI screenshots
* qualify-ci / test (3.12) (ID 161914368638)
  * Run tests (coverage leg)
* qualify-ci / test (3.13) (ID 161914368736)
  * Run tests
* qualify-ci / test (3.14) (ID 161914368959)
  * Run tests
- qualify-ci / test-shard in 0s (ID 161914370553)
X exercise in 32s (ID 161917097783)
  X Merge the legs into one exercise observation

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
build: .github#4

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0n5wyawAAAAD3c2K8bXTwS5B6oA8cvUmQUEhYMzFFREdFMDIyMABFZGdl
build: .github#7

! Failed to restore: Cache service responded with 400
build: .github#24

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, wheel): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-prepare: .github#9

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, sdist): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / prepare: .github#10

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / build-core / build-core: .github#5

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0Ep8yawAAAABbcoamcbkNQLtN+Xeq9mNEQ0gxQUEyMDMwODEzMDUyAEVkZ2U=
qualify-ci / build-core / build-core: .github#7

! Failed to restore: Cache service responded with 400
qualify-ci / build-core / build-core: .github#25

Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0-2 Release · 52347693849
Triggered via workflow_dispatch about 37 minutes ago

JOBS
✓ identity in 45s (ID 161906985086)
✓ build in 45s (ID 161907501111)
✓ exercise-legs (ubuntu-latest, wheel) in 1m1s (ID 161908030480)
X exercise-legs (macos-latest, wheel) in 15m1s (ID 161908030518)
✓ qualify-prepare in 32s (ID 161908030536)
✓ exercise-legs (ubuntu-latest, sdist) in 58s (ID 161908030537)
✓ exercise-legs (macos-latest, sdist) in 1m45s (ID 161908030548)
- stash in 0s (ID 161908033166)
✓ qualify-ci / prepare in 18s (ID 161908558720)
- qualify-ci / docs-build in 0s (ID 161908561111)
- qualify-ci / release-core-floor-smoke in 0s (ID 161908562743)
✓ qualify-ci / build-core / build-core in 8m49s (ID 161908971846)
✓ qualify-ci / ace-page-group-isolation in 1m15s (ID 161914367407)
✓ qualify-ci / tutorial-tests in 1m8s (ID 161914367513)
✓ qualify-ci / lint in 6m49s (ID 161914367524)
✓ qualify-ci / perf-floors in 11m16s (ID 161914367556)
* qualify-ci / visual-test (ID 161914367642)
  * Check TUI screenshots
* qualify-ci / test (3.12) (ID 161914368638)
  * Run tests (coverage leg)
* qualify-ci / test (3.13) (ID 161914368736)
  * Run tests
* qualify-ci / test (3.14) (ID 161914368959)
  * Run tests
- qualify-ci / test-shard in 0s (ID 161914370553)
X exercise in 32s (ID 161917097783)
  X Merge the legs into one exercise observation

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
build: .github#4

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0n5wyawAAAAD3c2K8bXTwS5B6oA8cvUmQUEhYMzFFREdFMDIyMABFZGdl
build: .github#7

! Failed to restore: Cache service responded with 400
build: .github#24

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, wheel): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-prepare: .github#9

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, sdist): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / prepare: .github#10

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / build-core / build-core: .github#5

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0Ep8yawAAAABbcoamcbkNQLtN+Xeq9mNEQ0gxQUEyMDMwODEzMDUyAEVkZ2U=
qualify-ci / build-core / build-core: .github#7

! Failed to restore: Cache service responded with 400
qualify-ci / build-core / build-core: .github#25

Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0-2 Release · 52347693849
Triggered via workflow_dispatch about 38 minutes ago

JOBS
✓ identity in 45s (ID 161906985086)
✓ build in 45s (ID 161907501111)
✓ exercise-legs (ubuntu-latest, wheel) in 1m1s (ID 161908030480)
X exercise-legs (macos-latest, wheel) in 15m1s (ID 161908030518)
✓ qualify-prepare in 32s (ID 161908030536)
✓ exercise-legs (ubuntu-latest, sdist) in 58s (ID 161908030537)
✓ exercise-legs (macos-latest, sdist) in 1m45s (ID 161908030548)
- stash in 0s (ID 161908033166)
✓ qualify-ci / prepare in 18s (ID 161908558720)
- qualify-ci / docs-build in 0s (ID 161908561111)
- qualify-ci / release-core-floor-smoke in 0s (ID 161908562743)
✓ qualify-ci / build-core / build-core in 8m49s (ID 161908971846)
✓ qualify-ci / ace-page-group-isolation in 1m15s (ID 161914367407)
✓ qualify-ci / tutorial-tests in 1m8s (ID 161914367513)
✓ qualify-ci / lint in 6m49s (ID 161914367524)
✓ qualify-ci / perf-floors in 11m16s (ID 161914367556)
* qualify-ci / visual-test (ID 161914367642)
  * Check TUI screenshots
* qualify-ci / test (3.12) (ID 161914368638)
  * Run tests (coverage leg)
* qualify-ci / test (3.13) (ID 161914368736)
  * Run tests
* qualify-ci / test (3.14) (ID 161914368959)
  * Run tests
- qualify-ci / test-shard in 0s (ID 161914370553)
X exercise in 32s (ID 161917097783)
  X Merge the legs into one exercise observation

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
build: .github#4

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0n5wyawAAAAD3c2K8bXTwS5B6oA8cvUmQUEhYMzFFREdFMDIyMABFZGdl
build: .github#7

! Failed to restore: Cache service responded with 400
build: .github#24

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, wheel): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-prepare: .github#9

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, sdist): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / prepare: .github#10

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / build-core / build-core: .github#5

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0Ep8yawAAAABbcoamcbkNQLtN+Xeq9mNEQ0gxQUEyMDMwODEzMDUyAEVkZ2U=
qualify-ci / build-core / build-core: .github#7

! Failed to restore: Cache service responded with 400
qualify-ci / build-core / build-core: .github#25

Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0-2 Release · 52347693849
Triggered via workflow_dispatch about 39 minutes ago

JOBS
✓ identity in 45s (ID 161906985086)
✓ build in 45s (ID 161907501111)
✓ exercise-legs (ubuntu-latest, wheel) in 1m1s (ID 161908030480)
X exercise-legs (macos-latest, wheel) in 15m1s (ID 161908030518)
✓ qualify-prepare in 32s (ID 161908030536)
✓ exercise-legs (ubuntu-latest, sdist) in 58s (ID 161908030537)
✓ exercise-legs (macos-latest, sdist) in 1m45s (ID 161908030548)
- stash in 0s (ID 161908033166)
✓ qualify-ci / prepare in 18s (ID 161908558720)
- qualify-ci / docs-build in 0s (ID 161908561111)
- qualify-ci / release-core-floor-smoke in 0s (ID 161908562743)
✓ qualify-ci / build-core / build-core in 8m49s (ID 161908971846)
✓ qualify-ci / ace-page-group-isolation in 1m15s (ID 161914367407)
✓ qualify-ci / tutorial-tests in 1m8s (ID 161914367513)
✓ qualify-ci / lint in 6m49s (ID 161914367524)
✓ qualify-ci / perf-floors in 11m16s (ID 161914367556)
* qualify-ci / visual-test (ID 161914367642)
  * Check TUI screenshots
* qualify-ci / test (3.12) (ID 161914368638)
  * Run tests (coverage leg)
* qualify-ci / test (3.13) (ID 161914368736)
  * Run tests
* qualify-ci / test (3.14) (ID 161914368959)
  * Run tests
- qualify-ci / test-shard in 0s (ID 161914370553)
X exercise in 32s (ID 161917097783)
  X Merge the legs into one exercise observation

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
build: .github#4

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0n5wyawAAAAD3c2K8bXTwS5B6oA8cvUmQUEhYMzFFREdFMDIyMABFZGdl
build: .github#7

! Failed to restore: Cache service responded with 400
build: .github#24

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, wheel): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-prepare: .github#9

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, sdist): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / prepare: .github#10

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / build-core / build-core: .github#5

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0Ep8yawAAAABbcoamcbkNQLtN+Xeq9mNEQ0gxQUEyMDMwODEzMDUyAEVkZ2U=
qualify-ci / build-core / build-core: .github#7

! Failed to restore: Cache service responded with 400
qualify-ci / build-core / build-core: .github#25

Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0-2 Release · 52347693849
Triggered via workflow_dispatch about 40 minutes ago

JOBS
✓ identity in 45s (ID 161906985086)
✓ build in 45s (ID 161907501111)
✓ exercise-legs (ubuntu-latest, wheel) in 1m1s (ID 161908030480)
X exercise-legs (macos-latest, wheel) in 15m1s (ID 161908030518)
✓ qualify-prepare in 32s (ID 161908030536)
✓ exercise-legs (ubuntu-latest, sdist) in 58s (ID 161908030537)
✓ exercise-legs (macos-latest, sdist) in 1m45s (ID 161908030548)
- stash in 0s (ID 161908033166)
✓ qualify-ci / prepare in 18s (ID 161908558720)
- qualify-ci / docs-build in 0s (ID 161908561111)
- qualify-ci / release-core-floor-smoke in 0s (ID 161908562743)
✓ qualify-ci / build-core / build-core in 8m49s (ID 161908971846)
✓ qualify-ci / ace-page-group-isolation in 1m15s (ID 161914367407)
✓ qualify-ci / tutorial-tests in 1m8s (ID 161914367513)
✓ qualify-ci / lint in 6m49s (ID 161914367524)
✓ qualify-ci / perf-floors in 11m16s (ID 161914367556)
* qualify-ci / visual-test (ID 161914367642)
  * Check TUI screenshots
* qualify-ci / test (3.12) (ID 161914368638)
  * Run tests (coverage leg)
* qualify-ci / test (3.13) (ID 161914368736)
  * Run tests
* qualify-ci / test (3.14) (ID 161914368959)
  * Run tests
- qualify-ci / test-shard in 0s (ID 161914370553)
X exercise in 32s (ID 161917097783)
  X Merge the legs into one exercise observation

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
build: .github#4

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0n5wyawAAAAD3c2K8bXTwS5B6oA8cvUmQUEhYMzFFREdFMDIyMABFZGdl
build: .github#7

! Failed to restore: Cache service responded with 400
build: .github#24

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, wheel): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-prepare: .github#9

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, sdist): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / prepare: .github#10

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / build-core / build-core: .github#5

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0Ep8yawAAAABbcoamcbkNQLtN+Xeq9mNEQ0gxQUEyMDMwODEzMDUyAEVkZ2U=
qualify-ci / build-core / build-core: .github#7

! Failed to restore: Cache service responded with 400
qualify-ci / build-core / build-core: .github#25

Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0-2 Release · 52347693849
Triggered via workflow_dispatch about 41 minutes ago

JOBS
✓ identity in 45s (ID 161906985086)
✓ build in 45s (ID 161907501111)
✓ exercise-legs (ubuntu-latest, wheel) in 1m1s (ID 161908030480)
X exercise-legs (macos-latest, wheel) in 15m1s (ID 161908030518)
✓ qualify-prepare in 32s (ID 161908030536)
✓ exercise-legs (ubuntu-latest, sdist) in 58s (ID 161908030537)
✓ exercise-legs (macos-latest, sdist) in 1m45s (ID 161908030548)
- stash in 0s (ID 161908033166)
✓ qualify-ci / prepare in 18s (ID 161908558720)
- qualify-ci / docs-build in 0s (ID 161908561111)
- qualify-ci / release-core-floor-smoke in 0s (ID 161908562743)
✓ qualify-ci / build-core / build-core in 8m49s (ID 161908971846)
✓ qualify-ci / ace-page-group-isolation in 1m15s (ID 161914367407)
✓ qualify-ci / tutorial-tests in 1m8s (ID 161914367513)
✓ qualify-ci / lint in 6m49s (ID 161914367524)
✓ qualify-ci / perf-floors in 11m16s (ID 161914367556)
* qualify-ci / visual-test (ID 161914367642)
  * Check TUI screenshots
* qualify-ci / test (3.12) (ID 161914368638)
  * Run tests (coverage leg)
* qualify-ci / test (3.13) (ID 161914368736)
  * Run tests
* qualify-ci / test (3.14) (ID 161914368959)
  * Run tests
- qualify-ci / test-shard in 0s (ID 161914370553)
X exercise in 32s (ID 161917097783)
  X Merge the legs into one exercise observation

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
build: .github#4

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0n5wyawAAAAD3c2K8bXTwS5B6oA8cvUmQUEhYMzFFREdFMDIyMABFZGdl
build: .github#7

! Failed to restore: Cache service responded with 400
build: .github#24

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, wheel): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-prepare: .github#9

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, sdist): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / prepare: .github#10

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / build-core / build-core: .github#5

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0Ep8yawAAAABbcoamcbkNQLtN+Xeq9mNEQ0gxQUEyMDMwODEzMDUyAEVkZ2U=
qualify-ci / build-core / build-core: .github#7

! Failed to restore: Cache service responded with 400
qualify-ci / build-core / build-core: .github#25

Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0-2 Release · 52347693849
Triggered via workflow_dispatch about 42 minutes ago

JOBS
✓ identity in 45s (ID 161906985086)
✓ build in 45s (ID 161907501111)
✓ exercise-legs (ubuntu-latest, wheel) in 1m1s (ID 161908030480)
X exercise-legs (macos-latest, wheel) in 15m1s (ID 161908030518)
✓ qualify-prepare in 32s (ID 161908030536)
✓ exercise-legs (ubuntu-latest, sdist) in 58s (ID 161908030537)
✓ exercise-legs (macos-latest, sdist) in 1m45s (ID 161908030548)
- stash in 0s (ID 161908033166)
✓ qualify-ci / prepare in 18s (ID 161908558720)
- qualify-ci / docs-build in 0s (ID 161908561111)
- qualify-ci / release-core-floor-smoke in 0s (ID 161908562743)
✓ qualify-ci / build-core / build-core in 8m49s (ID 161908971846)
✓ qualify-ci / ace-page-group-isolation in 1m15s (ID 161914367407)
✓ qualify-ci / tutorial-tests in 1m8s (ID 161914367513)
✓ qualify-ci / lint in 6m49s (ID 161914367524)
✓ qualify-ci / perf-floors in 11m16s (ID 161914367556)
✓ qualify-ci / visual-test in 29m27s (ID 161914367642)
* qualify-ci / test (3.12) (ID 161914368638)
  * Run tests (coverage leg)
* qualify-ci / test (3.13) (ID 161914368736)
  * Run tests
* qualify-ci / test (3.14) (ID 161914368959)
  * Run tests
- qualify-ci / test-shard in 0s (ID 161914370553)
X exercise in 32s (ID 161917097783)
  X Merge the legs into one exercise observation

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
build: .github#4

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0n5wyawAAAAD3c2K8bXTwS5B6oA8cvUmQUEhYMzFFREdFMDIyMABFZGdl
build: .github#7

! Failed to restore: Cache service responded with 400
build: .github#24

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, wheel): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-prepare: .github#9

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, sdist): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / prepare: .github#10

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / build-core / build-core: .github#5

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0Ep8yawAAAABbcoamcbkNQLtN+Xeq9mNEQ0gxQUEyMDMwODEzMDUyAEVkZ2U=
qualify-ci / build-core / build-core: .github#7

! Failed to restore: Cache service responded with 400
qualify-ci / build-core / build-core: .github#25

Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0-2 Release · 52347693849
Triggered via workflow_dispatch about 43 minutes ago

JOBS
✓ identity in 45s (ID 161906985086)
✓ build in 45s (ID 161907501111)
✓ exercise-legs (ubuntu-latest, wheel) in 1m1s (ID 161908030480)
X exercise-legs (macos-latest, wheel) in 15m1s (ID 161908030518)
✓ qualify-prepare in 32s (ID 161908030536)
✓ exercise-legs (ubuntu-latest, sdist) in 58s (ID 161908030537)
✓ exercise-legs (macos-latest, sdist) in 1m45s (ID 161908030548)
- stash in 0s (ID 161908033166)
✓ qualify-ci / prepare in 18s (ID 161908558720)
- qualify-ci / docs-build in 0s (ID 161908561111)
- qualify-ci / release-core-floor-smoke in 0s (ID 161908562743)
✓ qualify-ci / build-core / build-core in 8m49s (ID 161908971846)
✓ qualify-ci / ace-page-group-isolation in 1m15s (ID 161914367407)
✓ qualify-ci / tutorial-tests in 1m8s (ID 161914367513)
✓ qualify-ci / lint in 6m49s (ID 161914367524)
✓ qualify-ci / perf-floors in 11m16s (ID 161914367556)
✓ qualify-ci / visual-test in 29m27s (ID 161914367642)
* qualify-ci / test (3.12) (ID 161914368638)
  * Run tests (coverage leg)
* qualify-ci / test (3.13) (ID 161914368736)
  * Run tests
* qualify-ci / test (3.14) (ID 161914368959)
  * Run tests
- qualify-ci / test-shard in 0s (ID 161914370553)
X exercise in 32s (ID 161917097783)
  X Merge the legs into one exercise observation

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
build: .github#4

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0n5wyawAAAAD3c2K8bXTwS5B6oA8cvUmQUEhYMzFFREdFMDIyMABFZGdl
build: .github#7

! Failed to restore: Cache service responded with 400
build: .github#24

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, wheel): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-prepare: .github#9

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, sdist): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / prepare: .github#10

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / build-core / build-core: .github#5

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0Ep8yawAAAABbcoamcbkNQLtN+Xeq9mNEQ0gxQUEyMDMwODEzMDUyAEVkZ2U=
qualify-ci / build-core / build-core: .github#7

! Failed to restore: Cache service responded with 400
qualify-ci / build-core / build-core: .github#25

Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0-2 Release · 52347693849
Triggered via workflow_dispatch about 44 minutes ago

JOBS
✓ identity in 45s (ID 161906985086)
✓ build in 45s (ID 161907501111)
✓ exercise-legs (ubuntu-latest, wheel) in 1m1s (ID 161908030480)
X exercise-legs (macos-latest, wheel) in 15m1s (ID 161908030518)
✓ qualify-prepare in 32s (ID 161908030536)
✓ exercise-legs (ubuntu-latest, sdist) in 58s (ID 161908030537)
✓ exercise-legs (macos-latest, sdist) in 1m45s (ID 161908030548)
- stash in 0s (ID 161908033166)
✓ qualify-ci / prepare in 18s (ID 161908558720)
- qualify-ci / docs-build in 0s (ID 161908561111)
- qualify-ci / release-core-floor-smoke in 0s (ID 161908562743)
✓ qualify-ci / build-core / build-core in 8m49s (ID 161908971846)
✓ qualify-ci / ace-page-group-isolation in 1m15s (ID 161914367407)
✓ qualify-ci / tutorial-tests in 1m8s (ID 161914367513)
✓ qualify-ci / lint in 6m49s (ID 161914367524)
✓ qualify-ci / perf-floors in 11m16s (ID 161914367556)
✓ qualify-ci / visual-test in 29m27s (ID 161914367642)
* qualify-ci / test (3.12) (ID 161914368638)
  * Run tests (coverage leg)
* qualify-ci / test (3.13) (ID 161914368736)
  * Run tests
* qualify-ci / test (3.14) (ID 161914368959)
  * Run tests
- qualify-ci / test-shard in 0s (ID 161914370553)
X exercise in 32s (ID 161917097783)
  X Merge the legs into one exercise observation

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
build: .github#4

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0n5wyawAAAAD3c2K8bXTwS5B6oA8cvUmQUEhYMzFFREdFMDIyMABFZGdl
build: .github#7

! Failed to restore: Cache service responded with 400
build: .github#24

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, wheel): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-prepare: .github#9

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, sdist): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / prepare: .github#10

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / build-core / build-core: .github#5

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0Ep8yawAAAABbcoamcbkNQLtN+Xeq9mNEQ0gxQUEyMDMwODEzMDUyAEVkZ2U=
qualify-ci / build-core / build-core: .github#7

! Failed to restore: Cache service responded with 400
qualify-ci / build-core / build-core: .github#25

Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0-2 Release · 52347693849
Triggered via workflow_dispatch about 45 minutes ago

JOBS
✓ identity in 45s (ID 161906985086)
✓ build in 45s (ID 161907501111)
✓ exercise-legs (ubuntu-latest, wheel) in 1m1s (ID 161908030480)
X exercise-legs (macos-latest, wheel) in 15m1s (ID 161908030518)
✓ qualify-prepare in 32s (ID 161908030536)
✓ exercise-legs (ubuntu-latest, sdist) in 58s (ID 161908030537)
✓ exercise-legs (macos-latest, sdist) in 1m45s (ID 161908030548)
- stash in 0s (ID 161908033166)
✓ qualify-ci / prepare in 18s (ID 161908558720)
- qualify-ci / docs-build in 0s (ID 161908561111)
- qualify-ci / release-core-floor-smoke in 0s (ID 161908562743)
✓ qualify-ci / build-core / build-core in 8m49s (ID 161908971846)
✓ qualify-ci / ace-page-group-isolation in 1m15s (ID 161914367407)
✓ qualify-ci / tutorial-tests in 1m8s (ID 161914367513)
✓ qualify-ci / lint in 6m49s (ID 161914367524)
✓ qualify-ci / perf-floors in 11m16s (ID 161914367556)
✓ qualify-ci / visual-test in 29m27s (ID 161914367642)
* qualify-ci / test (3.12) (ID 161914368638)
  * Run tests (coverage leg)
* qualify-ci / test (3.13) (ID 161914368736)
  * Run tests
* qualify-ci / test (3.14) (ID 161914368959)
  * Run tests
- qualify-ci / test-shard in 0s (ID 161914370553)
X exercise in 32s (ID 161917097783)
  X Merge the legs into one exercise observation

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
build: .github#4

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0n5wyawAAAAD3c2K8bXTwS5B6oA8cvUmQUEhYMzFFREdFMDIyMABFZGdl
build: .github#7

! Failed to restore: Cache service responded with 400
build: .github#24

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, wheel): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-prepare: .github#9

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, sdist): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / prepare: .github#10

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / build-core / build-core: .github#5

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0Ep8yawAAAABbcoamcbkNQLtN+Xeq9mNEQ0gxQUEyMDMwODEzMDUyAEVkZ2U=
qualify-ci / build-core / build-core: .github#7

! Failed to restore: Cache service responded with 400
qualify-ci / build-core / build-core: .github#25

Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0-2 Release · 52347693849
Triggered via workflow_dispatch about 46 minutes ago

JOBS
✓ identity in 45s (ID 161906985086)
✓ build in 45s (ID 161907501111)
✓ exercise-legs (ubuntu-latest, wheel) in 1m1s (ID 161908030480)
X exercise-legs (macos-latest, wheel) in 15m1s (ID 161908030518)
✓ qualify-prepare in 32s (ID 161908030536)
✓ exercise-legs (ubuntu-latest, sdist) in 58s (ID 161908030537)
✓ exercise-legs (macos-latest, sdist) in 1m45s (ID 161908030548)
- stash in 0s (ID 161908033166)
✓ qualify-ci / prepare in 18s (ID 161908558720)
- qualify-ci / docs-build in 0s (ID 161908561111)
- qualify-ci / release-core-floor-smoke in 0s (ID 161908562743)
✓ qualify-ci / build-core / build-core in 8m49s (ID 161908971846)
✓ qualify-ci / ace-page-group-isolation in 1m15s (ID 161914367407)
✓ qualify-ci / tutorial-tests in 1m8s (ID 161914367513)
✓ qualify-ci / lint in 6m49s (ID 161914367524)
✓ qualify-ci / perf-floors in 11m16s (ID 161914367556)
✓ qualify-ci / visual-test in 29m27s (ID 161914367642)
* qualify-ci / test (3.12) (ID 161914368638)
  * Run tests (coverage leg)
* qualify-ci / test (3.13) (ID 161914368736)
  * Run tests
* qualify-ci / test (3.14) (ID 161914368959)
  * Run tests
- qualify-ci / test-shard in 0s (ID 161914370553)
X exercise in 32s (ID 161917097783)
  X Merge the legs into one exercise observation

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
build: .github#4

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0n5wyawAAAAD3c2K8bXTwS5B6oA8cvUmQUEhYMzFFREdFMDIyMABFZGdl
build: .github#7

! Failed to restore: Cache service responded with 400
build: .github#24

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, wheel): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-prepare: .github#9

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, sdist): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / prepare: .github#10

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / build-core / build-core: .github#5

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0Ep8yawAAAABbcoamcbkNQLtN+Xeq9mNEQ0gxQUEyMDMwODEzMDUyAEVkZ2U=
qualify-ci / build-core / build-core: .github#7

! Failed to restore: Cache service responded with 400
qualify-ci / build-core / build-core: .github#25

Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0-2 Release · 52347693849
Triggered via workflow_dispatch about 47 minutes ago

JOBS
✓ identity in 45s (ID 161906985086)
✓ build in 45s (ID 161907501111)
✓ exercise-legs (ubuntu-latest, wheel) in 1m1s (ID 161908030480)
X exercise-legs (macos-latest, wheel) in 15m1s (ID 161908030518)
✓ qualify-prepare in 32s (ID 161908030536)
✓ exercise-legs (ubuntu-latest, sdist) in 58s (ID 161908030537)
✓ exercise-legs (macos-latest, sdist) in 1m45s (ID 161908030548)
- stash in 0s (ID 161908033166)
✓ qualify-ci / prepare in 18s (ID 161908558720)
- qualify-ci / docs-build in 0s (ID 161908561111)
- qualify-ci / release-core-floor-smoke in 0s (ID 161908562743)
✓ qualify-ci / build-core / build-core in 8m49s (ID 161908971846)
✓ qualify-ci / ace-page-group-isolation in 1m15s (ID 161914367407)
✓ qualify-ci / tutorial-tests in 1m8s (ID 161914367513)
✓ qualify-ci / lint in 6m49s (ID 161914367524)
✓ qualify-ci / perf-floors in 11m16s (ID 161914367556)
✓ qualify-ci / visual-test in 29m27s (ID 161914367642)
* qualify-ci / test (3.12) (ID 161914368638)
  * Run tests (coverage leg)
* qualify-ci / test (3.13) (ID 161914368736)
  * Run tests
* qualify-ci / test (3.14) (ID 161914368959)
  * Run tests
- qualify-ci / test-shard in 0s (ID 161914370553)
X exercise in 32s (ID 161917097783)
  X Merge the legs into one exercise observation

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
build: .github#4

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0n5wyawAAAAD3c2K8bXTwS5B6oA8cvUmQUEhYMzFFREdFMDIyMABFZGdl
build: .github#7

! Failed to restore: Cache service responded with 400
build: .github#24

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, wheel): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-prepare: .github#9

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, sdist): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / prepare: .github#10

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / build-core / build-core: .github#5

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0Ep8yawAAAABbcoamcbkNQLtN+Xeq9mNEQ0gxQUEyMDMwODEzMDUyAEVkZ2U=
qualify-ci / build-core / build-core: .github#7

! Failed to restore: Cache service responded with 400
qualify-ci / build-core / build-core: .github#25

Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0-2 Release · 52347693849
Triggered via workflow_dispatch about 48 minutes ago

JOBS
✓ identity in 45s (ID 161906985086)
✓ build in 45s (ID 161907501111)
✓ exercise-legs (ubuntu-latest, wheel) in 1m1s (ID 161908030480)
X exercise-legs (macos-latest, wheel) in 15m1s (ID 161908030518)
✓ qualify-prepare in 32s (ID 161908030536)
✓ exercise-legs (ubuntu-latest, sdist) in 58s (ID 161908030537)
✓ exercise-legs (macos-latest, sdist) in 1m45s (ID 161908030548)
- stash in 0s (ID 161908033166)
✓ qualify-ci / prepare in 18s (ID 161908558720)
- qualify-ci / docs-build in 0s (ID 161908561111)
- qualify-ci / release-core-floor-smoke in 0s (ID 161908562743)
✓ qualify-ci / build-core / build-core in 8m49s (ID 161908971846)
✓ qualify-ci / ace-page-group-isolation in 1m15s (ID 161914367407)
✓ qualify-ci / tutorial-tests in 1m8s (ID 161914367513)
✓ qualify-ci / lint in 6m49s (ID 161914367524)
✓ qualify-ci / perf-floors in 11m16s (ID 161914367556)
✓ qualify-ci / visual-test in 29m27s (ID 161914367642)
* qualify-ci / test (3.12) (ID 161914368638)
  * Run tests (coverage leg)
* qualify-ci / test (3.13) (ID 161914368736)
  * Run tests
* qualify-ci / test (3.14) (ID 161914368959)
  * Run tests
- qualify-ci / test-shard in 0s (ID 161914370553)
X exercise in 32s (ID 161917097783)
  X Merge the legs into one exercise observation

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
build: .github#4

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0n5wyawAAAAD3c2K8bXTwS5B6oA8cvUmQUEhYMzFFREdFMDIyMABFZGdl
build: .github#7

! Failed to restore: Cache service responded with 400
build: .github#24

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, wheel): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-prepare: .github#9

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, sdist): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / prepare: .github#10

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / build-core / build-core: .github#5

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0Ep8yawAAAABbcoamcbkNQLtN+Xeq9mNEQ0gxQUEyMDMwODEzMDUyAEVkZ2U=
qualify-ci / build-core / build-core: .github#7

! Failed to restore: Cache service responded with 400
qualify-ci / build-core / build-core: .github#25

Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0-2 Release · 52347693849
Triggered via workflow_dispatch about 49 minutes ago

JOBS
✓ identity in 45s (ID 161906985086)
✓ build in 45s (ID 161907501111)
✓ exercise-legs (ubuntu-latest, wheel) in 1m1s (ID 161908030480)
X exercise-legs (macos-latest, wheel) in 15m1s (ID 161908030518)
✓ qualify-prepare in 32s (ID 161908030536)
✓ exercise-legs (ubuntu-latest, sdist) in 58s (ID 161908030537)
✓ exercise-legs (macos-latest, sdist) in 1m45s (ID 161908030548)
- stash in 0s (ID 161908033166)
✓ qualify-ci / prepare in 18s (ID 161908558720)
- qualify-ci / docs-build in 0s (ID 161908561111)
- qualify-ci / release-core-floor-smoke in 0s (ID 161908562743)
✓ qualify-ci / build-core / build-core in 8m49s (ID 161908971846)
✓ qualify-ci / ace-page-group-isolation in 1m15s (ID 161914367407)
✓ qualify-ci / tutorial-tests in 1m8s (ID 161914367513)
✓ qualify-ci / lint in 6m49s (ID 161914367524)
✓ qualify-ci / perf-floors in 11m16s (ID 161914367556)
✓ qualify-ci / visual-test in 29m27s (ID 161914367642)
* qualify-ci / test (3.12) (ID 161914368638)
  * Run tests (coverage leg)
* qualify-ci / test (3.13) (ID 161914368736)
  * Run tests
* qualify-ci / test (3.14) (ID 161914368959)
  * Run tests
- qualify-ci / test-shard in 0s (ID 161914370553)
X exercise in 32s (ID 161917097783)
  X Merge the legs into one exercise observation

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
build: .github#4

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0n5wyawAAAAD3c2K8bXTwS5B6oA8cvUmQUEhYMzFFREdFMDIyMABFZGdl
build: .github#7

! Failed to restore: Cache service responded with 400
build: .github#24

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, wheel): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-prepare: .github#9

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, sdist): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / prepare: .github#10

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / build-core / build-core: .github#5

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0Ep8yawAAAABbcoamcbkNQLtN+Xeq9mNEQ0gxQUEyMDMwODEzMDUyAEVkZ2U=
qualify-ci / build-core / build-core: .github#7

! Failed to restore: Cache service responded with 400
qualify-ci / build-core / build-core: .github#25

Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0-2 Release · 52347693849
Triggered via workflow_dispatch about 50 minutes ago

JOBS
✓ identity in 45s (ID 161906985086)
✓ build in 45s (ID 161907501111)
✓ exercise-legs (ubuntu-latest, wheel) in 1m1s (ID 161908030480)
X exercise-legs (macos-latest, wheel) in 15m1s (ID 161908030518)
✓ qualify-prepare in 32s (ID 161908030536)
✓ exercise-legs (ubuntu-latest, sdist) in 58s (ID 161908030537)
✓ exercise-legs (macos-latest, sdist) in 1m45s (ID 161908030548)
- stash in 0s (ID 161908033166)
✓ qualify-ci / prepare in 18s (ID 161908558720)
- qualify-ci / docs-build in 0s (ID 161908561111)
- qualify-ci / release-core-floor-smoke in 0s (ID 161908562743)
✓ qualify-ci / build-core / build-core in 8m49s (ID 161908971846)
✓ qualify-ci / ace-page-group-isolation in 1m15s (ID 161914367407)
✓ qualify-ci / tutorial-tests in 1m8s (ID 161914367513)
✓ qualify-ci / lint in 6m49s (ID 161914367524)
✓ qualify-ci / perf-floors in 11m16s (ID 161914367556)
✓ qualify-ci / visual-test in 29m27s (ID 161914367642)
* qualify-ci / test (3.12) (ID 161914368638)
  * Run tests (coverage leg)
* qualify-ci / test (3.13) (ID 161914368736)
  * Run tests
* qualify-ci / test (3.14) (ID 161914368959)
  * Run tests
- qualify-ci / test-shard in 0s (ID 161914370553)
X exercise in 32s (ID 161917097783)
  X Merge the legs into one exercise observation

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
build: .github#4

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0n5wyawAAAAD3c2K8bXTwS5B6oA8cvUmQUEhYMzFFREdFMDIyMABFZGdl
build: .github#7

! Failed to restore: Cache service responded with 400
build: .github#24

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, wheel): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-prepare: .github#9

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, sdist): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / prepare: .github#10

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / build-core / build-core: .github#5

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0Ep8yawAAAABbcoamcbkNQLtN+Xeq9mNEQ0gxQUEyMDMwODEzMDUyAEVkZ2U=
qualify-ci / build-core / build-core: .github#7

! Failed to restore: Cache service responded with 400
qualify-ci / build-core / build-core: .github#25

Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0-2 Release · 52347693849
Triggered via workflow_dispatch about 52 minutes ago

JOBS
✓ identity in 45s (ID 161906985086)
✓ build in 45s (ID 161907501111)
✓ exercise-legs (ubuntu-latest, wheel) in 1m1s (ID 161908030480)
X exercise-legs (macos-latest, wheel) in 15m1s (ID 161908030518)
✓ qualify-prepare in 32s (ID 161908030536)
✓ exercise-legs (ubuntu-latest, sdist) in 58s (ID 161908030537)
✓ exercise-legs (macos-latest, sdist) in 1m45s (ID 161908030548)
- stash in 0s (ID 161908033166)
✓ qualify-ci / prepare in 18s (ID 161908558720)
- qualify-ci / docs-build in 0s (ID 161908561111)
- qualify-ci / release-core-floor-smoke in 0s (ID 161908562743)
✓ qualify-ci / build-core / build-core in 8m49s (ID 161908971846)
✓ qualify-ci / ace-page-group-isolation in 1m15s (ID 161914367407)
✓ qualify-ci / tutorial-tests in 1m8s (ID 161914367513)
✓ qualify-ci / lint in 6m49s (ID 161914367524)
✓ qualify-ci / perf-floors in 11m16s (ID 161914367556)
✓ qualify-ci / visual-test in 29m27s (ID 161914367642)
* qualify-ci / test (3.12) (ID 161914368638)
  * Run tests (coverage leg)
* qualify-ci / test (3.13) (ID 161914368736)
  * Run tests
* qualify-ci / test (3.14) (ID 161914368959)
  * Run tests
- qualify-ci / test-shard in 0s (ID 161914370553)
X exercise in 32s (ID 161917097783)
  X Merge the legs into one exercise observation

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
build: .github#4

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0n5wyawAAAAD3c2K8bXTwS5B6oA8cvUmQUEhYMzFFREdFMDIyMABFZGdl
build: .github#7

! Failed to restore: Cache service responded with 400
build: .github#24

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, wheel): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-prepare: .github#9

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, sdist): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / prepare: .github#10

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / build-core / build-core: .github#5

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0Ep8yawAAAABbcoamcbkNQLtN+Xeq9mNEQ0gxQUEyMDMwODEzMDUyAEVkZ2U=
qualify-ci / build-core / build-core: .github#7

! Failed to restore: Cache service responded with 400
qualify-ci / build-core / build-core: .github#25

Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0-2 Release · 52347693849
Triggered via workflow_dispatch about 53 minutes ago

JOBS
✓ identity in 45s (ID 161906985086)
✓ build in 45s (ID 161907501111)
✓ exercise-legs (ubuntu-latest, wheel) in 1m1s (ID 161908030480)
X exercise-legs (macos-latest, wheel) in 15m1s (ID 161908030518)
✓ qualify-prepare in 32s (ID 161908030536)
✓ exercise-legs (ubuntu-latest, sdist) in 58s (ID 161908030537)
✓ exercise-legs (macos-latest, sdist) in 1m45s (ID 161908030548)
- stash in 0s (ID 161908033166)
✓ qualify-ci / prepare in 18s (ID 161908558720)
- qualify-ci / docs-build in 0s (ID 161908561111)
- qualify-ci / release-core-floor-smoke in 0s (ID 161908562743)
✓ qualify-ci / build-core / build-core in 8m49s (ID 161908971846)
✓ qualify-ci / ace-page-group-isolation in 1m15s (ID 161914367407)
✓ qualify-ci / tutorial-tests in 1m8s (ID 161914367513)
✓ qualify-ci / lint in 6m49s (ID 161914367524)
✓ qualify-ci / perf-floors in 11m16s (ID 161914367556)
✓ qualify-ci / visual-test in 29m27s (ID 161914367642)
* qualify-ci / test (3.12) (ID 161914368638)
  * Run tests (coverage leg)
* qualify-ci / test (3.13) (ID 161914368736)
  * Run tests
* qualify-ci / test (3.14) (ID 161914368959)
  * Run tests
- qualify-ci / test-shard in 0s (ID 161914370553)
X exercise in 32s (ID 161917097783)
  X Merge the legs into one exercise observation

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
build: .github#4

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0n5wyawAAAAD3c2K8bXTwS5B6oA8cvUmQUEhYMzFFREdFMDIyMABFZGdl
build: .github#7

! Failed to restore: Cache service responded with 400
build: .github#24

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, wheel): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-prepare: .github#9

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, sdist): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / prepare: .github#10

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / build-core / build-core: .github#5

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0Ep8yawAAAABbcoamcbkNQLtN+Xeq9mNEQ0gxQUEyMDMwODEzMDUyAEVkZ2U=
qualify-ci / build-core / build-core: .github#7

! Failed to restore: Cache service responded with 400
qualify-ci / build-core / build-core: .github#25

Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0-2 Release · 52347693849
Triggered via workflow_dispatch about 54 minutes ago

JOBS
✓ identity in 45s (ID 161906985086)
✓ build in 45s (ID 161907501111)
✓ exercise-legs (ubuntu-latest, wheel) in 1m1s (ID 161908030480)
X exercise-legs (macos-latest, wheel) in 15m1s (ID 161908030518)
✓ qualify-prepare in 32s (ID 161908030536)
✓ exercise-legs (ubuntu-latest, sdist) in 58s (ID 161908030537)
✓ exercise-legs (macos-latest, sdist) in 1m45s (ID 161908030548)
- stash in 0s (ID 161908033166)
✓ qualify-ci / prepare in 18s (ID 161908558720)
- qualify-ci / docs-build in 0s (ID 161908561111)
- qualify-ci / release-core-floor-smoke in 0s (ID 161908562743)
✓ qualify-ci / build-core / build-core in 8m49s (ID 161908971846)
✓ qualify-ci / ace-page-group-isolation in 1m15s (ID 161914367407)
✓ qualify-ci / tutorial-tests in 1m8s (ID 161914367513)
✓ qualify-ci / lint in 6m49s (ID 161914367524)
✓ qualify-ci / perf-floors in 11m16s (ID 161914367556)
✓ qualify-ci / visual-test in 29m27s (ID 161914367642)
* qualify-ci / test (3.12) (ID 161914368638)
  * Run tests (coverage leg)
* qualify-ci / test (3.13) (ID 161914368736)
  * Run tests
* qualify-ci / test (3.14) (ID 161914368959)
  * Run tests
- qualify-ci / test-shard in 0s (ID 161914370553)
X exercise in 32s (ID 161917097783)
  X Merge the legs into one exercise observation

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
build: .github#4

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0n5wyawAAAAD3c2K8bXTwS5B6oA8cvUmQUEhYMzFFREdFMDIyMABFZGdl
build: .github#7

! Failed to restore: Cache service responded with 400
build: .github#24

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, wheel): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-prepare: .github#9

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, sdist): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / prepare: .github#10

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / build-core / build-core: .github#5

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0Ep8yawAAAABbcoamcbkNQLtN+Xeq9mNEQ0gxQUEyMDMwODEzMDUyAEVkZ2U=
qualify-ci / build-core / build-core: .github#7

! Failed to restore: Cache service responded with 400
qualify-ci / build-core / build-core: .github#25

Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0-2 Release · 52347693849
Triggered via workflow_dispatch about 55 minutes ago

JOBS
✓ identity in 45s (ID 161906985086)
✓ build in 45s (ID 161907501111)
✓ exercise-legs (ubuntu-latest, wheel) in 1m1s (ID 161908030480)
X exercise-legs (macos-latest, wheel) in 15m1s (ID 161908030518)
✓ qualify-prepare in 32s (ID 161908030536)
✓ exercise-legs (ubuntu-latest, sdist) in 58s (ID 161908030537)
✓ exercise-legs (macos-latest, sdist) in 1m45s (ID 161908030548)
- stash in 0s (ID 161908033166)
✓ qualify-ci / prepare in 18s (ID 161908558720)
- qualify-ci / docs-build in 0s (ID 161908561111)
- qualify-ci / release-core-floor-smoke in 0s (ID 161908562743)
✓ qualify-ci / build-core / build-core in 8m49s (ID 161908971846)
✓ qualify-ci / ace-page-group-isolation in 1m15s (ID 161914367407)
✓ qualify-ci / tutorial-tests in 1m8s (ID 161914367513)
✓ qualify-ci / lint in 6m49s (ID 161914367524)
✓ qualify-ci / perf-floors in 11m16s (ID 161914367556)
✓ qualify-ci / visual-test in 29m27s (ID 161914367642)
* qualify-ci / test (3.12) (ID 161914368638)
  * Run tests (coverage leg)
* qualify-ci / test (3.13) (ID 161914368736)
  * Run tests
* qualify-ci / test (3.14) (ID 161914368959)
  * Run tests
- qualify-ci / test-shard in 0s (ID 161914370553)
X exercise in 32s (ID 161917097783)
  X Merge the legs into one exercise observation

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
build: .github#4

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0n5wyawAAAAD3c2K8bXTwS5B6oA8cvUmQUEhYMzFFREdFMDIyMABFZGdl
build: .github#7

! Failed to restore: Cache service responded with 400
build: .github#24

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, wheel): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-prepare: .github#9

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, sdist): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / prepare: .github#10

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / build-core / build-core: .github#5

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0Ep8yawAAAABbcoamcbkNQLtN+Xeq9mNEQ0gxQUEyMDMwODEzMDUyAEVkZ2U=
qualify-ci / build-core / build-core: .github#7

! Failed to restore: Cache service responded with 400
qualify-ci / build-core / build-core: .github#25

Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0-2 Release · 52347693849
Triggered via workflow_dispatch about 56 minutes ago

JOBS
✓ identity in 45s (ID 161906985086)
✓ build in 45s (ID 161907501111)
✓ exercise-legs (ubuntu-latest, wheel) in 1m1s (ID 161908030480)
X exercise-legs (macos-latest, wheel) in 15m1s (ID 161908030518)
✓ qualify-prepare in 32s (ID 161908030536)
✓ exercise-legs (ubuntu-latest, sdist) in 58s (ID 161908030537)
✓ exercise-legs (macos-latest, sdist) in 1m45s (ID 161908030548)
- stash in 0s (ID 161908033166)
✓ qualify-ci / prepare in 18s (ID 161908558720)
- qualify-ci / docs-build in 0s (ID 161908561111)
- qualify-ci / release-core-floor-smoke in 0s (ID 161908562743)
✓ qualify-ci / build-core / build-core in 8m49s (ID 161908971846)
✓ qualify-ci / ace-page-group-isolation in 1m15s (ID 161914367407)
✓ qualify-ci / tutorial-tests in 1m8s (ID 161914367513)
✓ qualify-ci / lint in 6m49s (ID 161914367524)
✓ qualify-ci / perf-floors in 11m16s (ID 161914367556)
✓ qualify-ci / visual-test in 29m27s (ID 161914367642)
* qualify-ci / test (3.12) (ID 161914368638)
  * Run tests (coverage leg)
* qualify-ci / test (3.13) (ID 161914368736)
  * Run tests
* qualify-ci / test (3.14) (ID 161914368959)
  * Run tests
- qualify-ci / test-shard in 0s (ID 161914370553)
X exercise in 32s (ID 161917097783)
  X Merge the legs into one exercise observation

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
build: .github#4

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0n5wyawAAAAD3c2K8bXTwS5B6oA8cvUmQUEhYMzFFREdFMDIyMABFZGdl
build: .github#7

! Failed to restore: Cache service responded with 400
build: .github#24

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, wheel): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-prepare: .github#9

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, sdist): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / prepare: .github#10

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / build-core / build-core: .github#5

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0Ep8yawAAAABbcoamcbkNQLtN+Xeq9mNEQ0gxQUEyMDMwODEzMDUyAEVkZ2U=
qualify-ci / build-core / build-core: .github#7

! Failed to restore: Cache service responded with 400
qualify-ci / build-core / build-core: .github#25

Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0-2 Release · 52347693849
Triggered via workflow_dispatch about 57 minutes ago

JOBS
✓ identity in 45s (ID 161906985086)
✓ build in 45s (ID 161907501111)
✓ exercise-legs (ubuntu-latest, wheel) in 1m1s (ID 161908030480)
X exercise-legs (macos-latest, wheel) in 15m1s (ID 161908030518)
✓ qualify-prepare in 32s (ID 161908030536)
✓ exercise-legs (ubuntu-latest, sdist) in 58s (ID 161908030537)
✓ exercise-legs (macos-latest, sdist) in 1m45s (ID 161908030548)
- stash in 0s (ID 161908033166)
✓ qualify-ci / prepare in 18s (ID 161908558720)
- qualify-ci / docs-build in 0s (ID 161908561111)
- qualify-ci / release-core-floor-smoke in 0s (ID 161908562743)
✓ qualify-ci / build-core / build-core in 8m49s (ID 161908971846)
✓ qualify-ci / ace-page-group-isolation in 1m15s (ID 161914367407)
✓ qualify-ci / tutorial-tests in 1m8s (ID 161914367513)
✓ qualify-ci / lint in 6m49s (ID 161914367524)
✓ qualify-ci / perf-floors in 11m16s (ID 161914367556)
✓ qualify-ci / visual-test in 29m27s (ID 161914367642)
* qualify-ci / test (3.12) (ID 161914368638)
  * Run tests (coverage leg)
* qualify-ci / test (3.13) (ID 161914368736)
  * Run tests
* qualify-ci / test (3.14) (ID 161914368959)
  * Run tests
- qualify-ci / test-shard in 0s (ID 161914370553)
X exercise in 32s (ID 161917097783)
  X Merge the legs into one exercise observation

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
build: .github#4

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0n5wyawAAAAD3c2K8bXTwS5B6oA8cvUmQUEhYMzFFREdFMDIyMABFZGdl
build: .github#7

! Failed to restore: Cache service responded with 400
build: .github#24

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, wheel): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-prepare: .github#9

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, sdist): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / prepare: .github#10

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / build-core / build-core: .github#5

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0Ep8yawAAAABbcoamcbkNQLtN+Xeq9mNEQ0gxQUEyMDMwODEzMDUyAEVkZ2U=
qualify-ci / build-core / build-core: .github#7

! Failed to restore: Cache service responded with 400
qualify-ci / build-core / build-core: .github#25

Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0-2 Release · 52347693849
Triggered via workflow_dispatch about 58 minutes ago

JOBS
✓ identity in 45s (ID 161906985086)
✓ build in 45s (ID 161907501111)
✓ exercise-legs (ubuntu-latest, wheel) in 1m1s (ID 161908030480)
X exercise-legs (macos-latest, wheel) in 15m1s (ID 161908030518)
✓ qualify-prepare in 32s (ID 161908030536)
✓ exercise-legs (ubuntu-latest, sdist) in 58s (ID 161908030537)
✓ exercise-legs (macos-latest, sdist) in 1m45s (ID 161908030548)
- stash in 0s (ID 161908033166)
✓ qualify-ci / prepare in 18s (ID 161908558720)
- qualify-ci / docs-build in 0s (ID 161908561111)
- qualify-ci / release-core-floor-smoke in 0s (ID 161908562743)
✓ qualify-ci / build-core / build-core in 8m49s (ID 161908971846)
✓ qualify-ci / ace-page-group-isolation in 1m15s (ID 161914367407)
✓ qualify-ci / tutorial-tests in 1m8s (ID 161914367513)
✓ qualify-ci / lint in 6m49s (ID 161914367524)
✓ qualify-ci / perf-floors in 11m16s (ID 161914367556)
✓ qualify-ci / visual-test in 29m27s (ID 161914367642)
* qualify-ci / test (3.12) (ID 161914368638)
  * Run tests (coverage leg)
* qualify-ci / test (3.13) (ID 161914368736)
  * Run tests
* qualify-ci / test (3.14) (ID 161914368959)
  * Run tests
- qualify-ci / test-shard in 0s (ID 161914370553)
X exercise in 32s (ID 161917097783)
  X Merge the legs into one exercise observation

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
build: .github#4

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0n5wyawAAAAD3c2K8bXTwS5B6oA8cvUmQUEhYMzFFREdFMDIyMABFZGdl
build: .github#7

! Failed to restore: Cache service responded with 400
build: .github#24

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, wheel): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-prepare: .github#9

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, sdist): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / prepare: .github#10

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / build-core / build-core: .github#5

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0Ep8yawAAAABbcoamcbkNQLtN+Xeq9mNEQ0gxQUEyMDMwODEzMDUyAEVkZ2U=
qualify-ci / build-core / build-core: .github#7

! Failed to restore: Cache service responded with 400
qualify-ci / build-core / build-core: .github#25

Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0-2 Release · 52347693849
Triggered via workflow_dispatch about 59 minutes ago

JOBS
✓ identity in 45s (ID 161906985086)
✓ build in 45s (ID 161907501111)
✓ exercise-legs (ubuntu-latest, wheel) in 1m1s (ID 161908030480)
X exercise-legs (macos-latest, wheel) in 15m1s (ID 161908030518)
✓ qualify-prepare in 32s (ID 161908030536)
✓ exercise-legs (ubuntu-latest, sdist) in 58s (ID 161908030537)
✓ exercise-legs (macos-latest, sdist) in 1m45s (ID 161908030548)
- stash in 0s (ID 161908033166)
✓ qualify-ci / prepare in 18s (ID 161908558720)
- qualify-ci / docs-build in 0s (ID 161908561111)
- qualify-ci / release-core-floor-smoke in 0s (ID 161908562743)
✓ qualify-ci / build-core / build-core in 8m49s (ID 161908971846)
✓ qualify-ci / ace-page-group-isolation in 1m15s (ID 161914367407)
✓ qualify-ci / tutorial-tests in 1m8s (ID 161914367513)
✓ qualify-ci / lint in 6m49s (ID 161914367524)
✓ qualify-ci / perf-floors in 11m16s (ID 161914367556)
✓ qualify-ci / visual-test in 29m27s (ID 161914367642)
* qualify-ci / test (3.12) (ID 161914368638)
  * Run tests (coverage leg)
* qualify-ci / test (3.13) (ID 161914368736)
  * Run tests
* qualify-ci / test (3.14) (ID 161914368959)
  * Run tests
- qualify-ci / test-shard in 0s (ID 161914370553)
X exercise in 32s (ID 161917097783)
  X Merge the legs into one exercise observation

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
build: .github#4

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0n5wyawAAAAD3c2K8bXTwS5B6oA8cvUmQUEhYMzFFREdFMDIyMABFZGdl
build: .github#7

! Failed to restore: Cache service responded with 400
build: .github#24

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, wheel): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-prepare: .github#9

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, sdist): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / prepare: .github#10

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / build-core / build-core: .github#5

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0Ep8yawAAAABbcoamcbkNQLtN+Xeq9mNEQ0gxQUEyMDMwODEzMDUyAEVkZ2U=
qualify-ci / build-core / build-core: .github#7

! Failed to restore: Cache service responded with 400
qualify-ci / build-core / build-core: .github#25

Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0-2 Release · 52347693849
Triggered via workflow_dispatch about 1 hour ago

JOBS
✓ identity in 45s (ID 161906985086)
✓ build in 45s (ID 161907501111)
✓ exercise-legs (ubuntu-latest, wheel) in 1m1s (ID 161908030480)
X exercise-legs (macos-latest, wheel) in 15m1s (ID 161908030518)
✓ qualify-prepare in 32s (ID 161908030536)
✓ exercise-legs (ubuntu-latest, sdist) in 58s (ID 161908030537)
✓ exercise-legs (macos-latest, sdist) in 1m45s (ID 161908030548)
- stash in 0s (ID 161908033166)
✓ qualify-ci / prepare in 18s (ID 161908558720)
- qualify-ci / docs-build in 0s (ID 161908561111)
- qualify-ci / release-core-floor-smoke in 0s (ID 161908562743)
✓ qualify-ci / build-core / build-core in 8m49s (ID 161908971846)
✓ qualify-ci / ace-page-group-isolation in 1m15s (ID 161914367407)
✓ qualify-ci / tutorial-tests in 1m8s (ID 161914367513)
✓ qualify-ci / lint in 6m49s (ID 161914367524)
✓ qualify-ci / perf-floors in 11m16s (ID 161914367556)
✓ qualify-ci / visual-test in 29m27s (ID 161914367642)
* qualify-ci / test (3.12) (ID 161914368638)
  * Run tests (coverage leg)
* qualify-ci / test (3.13) (ID 161914368736)
  * Run tests
* qualify-ci / test (3.14) (ID 161914368959)
  * Run tests
- qualify-ci / test-shard in 0s (ID 161914370553)
X exercise in 32s (ID 161917097783)
  X Merge the legs into one exercise observation

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
build: .github#4

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0n5wyawAAAAD3c2K8bXTwS5B6oA8cvUmQUEhYMzFFREdFMDIyMABFZGdl
build: .github#7

! Failed to restore: Cache service responded with 400
build: .github#24

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, wheel): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-prepare: .github#9

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, sdist): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / prepare: .github#10

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / build-core / build-core: .github#5

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0Ep8yawAAAABbcoamcbkNQLtN+Xeq9mNEQ0gxQUEyMDMwODEzMDUyAEVkZ2U=
qualify-ci / build-core / build-core: .github#7

! Failed to restore: Cache service responded with 400
qualify-ci / build-core / build-core: .github#25

Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0-2 Release · 52347693849
Triggered via workflow_dispatch about 1 hour ago

JOBS
✓ identity in 45s (ID 161906985086)
✓ build in 45s (ID 161907501111)
✓ exercise-legs (ubuntu-latest, wheel) in 1m1s (ID 161908030480)
X exercise-legs (macos-latest, wheel) in 15m1s (ID 161908030518)
✓ qualify-prepare in 32s (ID 161908030536)
✓ exercise-legs (ubuntu-latest, sdist) in 58s (ID 161908030537)
✓ exercise-legs (macos-latest, sdist) in 1m45s (ID 161908030548)
- stash in 0s (ID 161908033166)
✓ qualify-ci / prepare in 18s (ID 161908558720)
- qualify-ci / docs-build in 0s (ID 161908561111)
- qualify-ci / release-core-floor-smoke in 0s (ID 161908562743)
✓ qualify-ci / build-core / build-core in 8m49s (ID 161908971846)
✓ qualify-ci / ace-page-group-isolation in 1m15s (ID 161914367407)
✓ qualify-ci / tutorial-tests in 1m8s (ID 161914367513)
✓ qualify-ci / lint in 6m49s (ID 161914367524)
✓ qualify-ci / perf-floors in 11m16s (ID 161914367556)
✓ qualify-ci / visual-test in 29m27s (ID 161914367642)
* qualify-ci / test (3.12) (ID 161914368638)
  * Run tests (coverage leg)
* qualify-ci / test (3.13) (ID 161914368736)
  * Run tests
* qualify-ci / test (3.14) (ID 161914368959)
  * Run tests
- qualify-ci / test-shard in 0s (ID 161914370553)
X exercise in 32s (ID 161917097783)
  X Merge the legs into one exercise observation

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
build: .github#4

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0n5wyawAAAAD3c2K8bXTwS5B6oA8cvUmQUEhYMzFFREdFMDIyMABFZGdl
build: .github#7

! Failed to restore: Cache service responded with 400
build: .github#24

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, wheel): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-prepare: .github#9

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, sdist): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / prepare: .github#10

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / build-core / build-core: .github#5

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0Ep8yawAAAABbcoamcbkNQLtN+Xeq9mNEQ0gxQUEyMDMwODEzMDUyAEVkZ2U=
qualify-ci / build-core / build-core: .github#7

! Failed to restore: Cache service responded with 400
qualify-ci / build-core / build-core: .github#25

Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0-2 Release · 52347693849
Triggered via workflow_dispatch about 1 hour ago

JOBS
✓ identity in 45s (ID 161906985086)
✓ build in 45s (ID 161907501111)
✓ exercise-legs (ubuntu-latest, wheel) in 1m1s (ID 161908030480)
X exercise-legs (macos-latest, wheel) in 15m1s (ID 161908030518)
✓ qualify-prepare in 32s (ID 161908030536)
✓ exercise-legs (ubuntu-latest, sdist) in 58s (ID 161908030537)
✓ exercise-legs (macos-latest, sdist) in 1m45s (ID 161908030548)
- stash in 0s (ID 161908033166)
✓ qualify-ci / prepare in 18s (ID 161908558720)
- qualify-ci / docs-build in 0s (ID 161908561111)
- qualify-ci / release-core-floor-smoke in 0s (ID 161908562743)
✓ qualify-ci / build-core / build-core in 8m49s (ID 161908971846)
✓ qualify-ci / ace-page-group-isolation in 1m15s (ID 161914367407)
✓ qualify-ci / tutorial-tests in 1m8s (ID 161914367513)
✓ qualify-ci / lint in 6m49s (ID 161914367524)
✓ qualify-ci / perf-floors in 11m16s (ID 161914367556)
✓ qualify-ci / visual-test in 29m27s (ID 161914367642)
* qualify-ci / test (3.12) (ID 161914368638)
  * Run tests (coverage leg)
* qualify-ci / test (3.13) (ID 161914368736)
  * Run tests
* qualify-ci / test (3.14) (ID 161914368959)
  * Run tests
- qualify-ci / test-shard in 0s (ID 161914370553)
X exercise in 32s (ID 161917097783)
  X Merge the legs into one exercise observation

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
build: .github#4

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0n5wyawAAAAD3c2K8bXTwS5B6oA8cvUmQUEhYMzFFREdFMDIyMABFZGdl
build: .github#7

! Failed to restore: Cache service responded with 400
build: .github#24

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, wheel): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-prepare: .github#9

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, sdist): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / prepare: .github#10

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / build-core / build-core: .github#5

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0Ep8yawAAAABbcoamcbkNQLtN+Xeq9mNEQ0gxQUEyMDMwODEzMDUyAEVkZ2U=
qualify-ci / build-core / build-core: .github#7

! Failed to restore: Cache service responded with 400
qualify-ci / build-core / build-core: .github#25

Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0-2 Release · 52347693849
Triggered via workflow_dispatch about 1 hour ago

JOBS
✓ identity in 45s (ID 161906985086)
✓ build in 45s (ID 161907501111)
✓ exercise-legs (ubuntu-latest, wheel) in 1m1s (ID 161908030480)
X exercise-legs (macos-latest, wheel) in 15m1s (ID 161908030518)
✓ qualify-prepare in 32s (ID 161908030536)
✓ exercise-legs (ubuntu-latest, sdist) in 58s (ID 161908030537)
✓ exercise-legs (macos-latest, sdist) in 1m45s (ID 161908030548)
- stash in 0s (ID 161908033166)
✓ qualify-ci / prepare in 18s (ID 161908558720)
- qualify-ci / docs-build in 0s (ID 161908561111)
- qualify-ci / release-core-floor-smoke in 0s (ID 161908562743)
✓ qualify-ci / build-core / build-core in 8m49s (ID 161908971846)
✓ qualify-ci / ace-page-group-isolation in 1m15s (ID 161914367407)
✓ qualify-ci / tutorial-tests in 1m8s (ID 161914367513)
✓ qualify-ci / lint in 6m49s (ID 161914367524)
✓ qualify-ci / perf-floors in 11m16s (ID 161914367556)
✓ qualify-ci / visual-test in 29m27s (ID 161914367642)
* qualify-ci / test (3.12) (ID 161914368638)
  * Run tests (coverage leg)
* qualify-ci / test (3.13) (ID 161914368736)
  * Run tests
* qualify-ci / test (3.14) (ID 161914368959)
  * Run tests
- qualify-ci / test-shard in 0s (ID 161914370553)
X exercise in 32s (ID 161917097783)
  X Merge the legs into one exercise observation

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
build: .github#4

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0n5wyawAAAAD3c2K8bXTwS5B6oA8cvUmQUEhYMzFFREdFMDIyMABFZGdl
build: .github#7

! Failed to restore: Cache service responded with 400
build: .github#24

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, wheel): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-prepare: .github#9

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, sdist): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / prepare: .github#10

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / build-core / build-core: .github#5

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0Ep8yawAAAABbcoamcbkNQLtN+Xeq9mNEQ0gxQUEyMDMwODEzMDUyAEVkZ2U=
qualify-ci / build-core / build-core: .github#7

! Failed to restore: Cache service responded with 400
qualify-ci / build-core / build-core: .github#25

Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0-2 Release · 52347693849
Triggered via workflow_dispatch about 1 hour ago

JOBS
✓ identity in 45s (ID 161906985086)
✓ build in 45s (ID 161907501111)
✓ exercise-legs (ubuntu-latest, wheel) in 1m1s (ID 161908030480)
X exercise-legs (macos-latest, wheel) in 15m1s (ID 161908030518)
✓ qualify-prepare in 32s (ID 161908030536)
✓ exercise-legs (ubuntu-latest, sdist) in 58s (ID 161908030537)
✓ exercise-legs (macos-latest, sdist) in 1m45s (ID 161908030548)
- stash in 0s (ID 161908033166)
✓ qualify-ci / prepare in 18s (ID 161908558720)
- qualify-ci / docs-build in 0s (ID 161908561111)
- qualify-ci / release-core-floor-smoke in 0s (ID 161908562743)
✓ qualify-ci / build-core / build-core in 8m49s (ID 161908971846)
✓ qualify-ci / ace-page-group-isolation in 1m15s (ID 161914367407)
✓ qualify-ci / tutorial-tests in 1m8s (ID 161914367513)
✓ qualify-ci / lint in 6m49s (ID 161914367524)
✓ qualify-ci / perf-floors in 11m16s (ID 161914367556)
✓ qualify-ci / visual-test in 29m27s (ID 161914367642)
* qualify-ci / test (3.12) (ID 161914368638)
  * Run tests (coverage leg)
* qualify-ci / test (3.13) (ID 161914368736)
  * Run tests
* qualify-ci / test (3.14) (ID 161914368959)
  * Run tests
- qualify-ci / test-shard in 0s (ID 161914370553)
X exercise in 32s (ID 161917097783)
  X Merge the legs into one exercise observation

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
build: .github#4

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0n5wyawAAAAD3c2K8bXTwS5B6oA8cvUmQUEhYMzFFREdFMDIyMABFZGdl
build: .github#7

! Failed to restore: Cache service responded with 400
build: .github#24

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, wheel): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-prepare: .github#9

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, sdist): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / prepare: .github#10

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / build-core / build-core: .github#5

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0Ep8yawAAAABbcoamcbkNQLtN+Xeq9mNEQ0gxQUEyMDMwODEzMDUyAEVkZ2U=
qualify-ci / build-core / build-core: .github#7

! Failed to restore: Cache service responded with 400
qualify-ci / build-core / build-core: .github#25

Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0-2 Release · 52347693849
Triggered via workflow_dispatch about 1 hour ago

JOBS
✓ identity in 45s (ID 161906985086)
✓ build in 45s (ID 161907501111)
✓ exercise-legs (ubuntu-latest, wheel) in 1m1s (ID 161908030480)
X exercise-legs (macos-latest, wheel) in 15m1s (ID 161908030518)
✓ qualify-prepare in 32s (ID 161908030536)
✓ exercise-legs (ubuntu-latest, sdist) in 58s (ID 161908030537)
✓ exercise-legs (macos-latest, sdist) in 1m45s (ID 161908030548)
- stash in 0s (ID 161908033166)
✓ qualify-ci / prepare in 18s (ID 161908558720)
- qualify-ci / docs-build in 0s (ID 161908561111)
- qualify-ci / release-core-floor-smoke in 0s (ID 161908562743)
✓ qualify-ci / build-core / build-core in 8m49s (ID 161908971846)
✓ qualify-ci / ace-page-group-isolation in 1m15s (ID 161914367407)
✓ qualify-ci / tutorial-tests in 1m8s (ID 161914367513)
✓ qualify-ci / lint in 6m49s (ID 161914367524)
✓ qualify-ci / perf-floors in 11m16s (ID 161914367556)
✓ qualify-ci / visual-test in 29m27s (ID 161914367642)
* qualify-ci / test (3.12) (ID 161914368638)
  * Run tests (coverage leg)
* qualify-ci / test (3.13) (ID 161914368736)
  * Run tests
* qualify-ci / test (3.14) (ID 161914368959)
  * Run tests
- qualify-ci / test-shard in 0s (ID 161914370553)
X exercise in 32s (ID 161917097783)
  X Merge the legs into one exercise observation

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
build: .github#4

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0n5wyawAAAAD3c2K8bXTwS5B6oA8cvUmQUEhYMzFFREdFMDIyMABFZGdl
build: .github#7

! Failed to restore: Cache service responded with 400
build: .github#24

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, wheel): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-prepare: .github#9

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, sdist): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / prepare: .github#10

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / build-core / build-core: .github#5

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0Ep8yawAAAABbcoamcbkNQLtN+Xeq9mNEQ0gxQUEyMDMwODEzMDUyAEVkZ2U=
qualify-ci / build-core / build-core: .github#7

! Failed to restore: Cache service responded with 400
qualify-ci / build-core / build-core: .github#25

Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0-2 Release · 52347693849
Triggered via workflow_dispatch about 1 hour ago

JOBS
✓ identity in 45s (ID 161906985086)
✓ build in 45s (ID 161907501111)
✓ exercise-legs (ubuntu-latest, wheel) in 1m1s (ID 161908030480)
X exercise-legs (macos-latest, wheel) in 15m1s (ID 161908030518)
✓ qualify-prepare in 32s (ID 161908030536)
✓ exercise-legs (ubuntu-latest, sdist) in 58s (ID 161908030537)
✓ exercise-legs (macos-latest, sdist) in 1m45s (ID 161908030548)
- stash in 0s (ID 161908033166)
✓ qualify-ci / prepare in 18s (ID 161908558720)
- qualify-ci / docs-build in 0s (ID 161908561111)
- qualify-ci / release-core-floor-smoke in 0s (ID 161908562743)
✓ qualify-ci / build-core / build-core in 8m49s (ID 161908971846)
✓ qualify-ci / ace-page-group-isolation in 1m15s (ID 161914367407)
✓ qualify-ci / tutorial-tests in 1m8s (ID 161914367513)
✓ qualify-ci / lint in 6m49s (ID 161914367524)
✓ qualify-ci / perf-floors in 11m16s (ID 161914367556)
✓ qualify-ci / visual-test in 29m27s (ID 161914367642)
* qualify-ci / test (3.12) (ID 161914368638)
  * Run tests (coverage leg)
* qualify-ci / test (3.13) (ID 161914368736)
  * Run tests
* qualify-ci / test (3.14) (ID 161914368959)
  * Run tests
- qualify-ci / test-shard in 0s (ID 161914370553)
X exercise in 32s (ID 161917097783)
  X Merge the legs into one exercise observation

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
build: .github#4

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0n5wyawAAAAD3c2K8bXTwS5B6oA8cvUmQUEhYMzFFREdFMDIyMABFZGdl
build: .github#7

! Failed to restore: Cache service responded with 400
build: .github#24

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, wheel): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-prepare: .github#9

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, sdist): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / prepare: .github#10

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / build-core / build-core: .github#5

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0Ep8yawAAAABbcoamcbkNQLtN+Xeq9mNEQ0gxQUEyMDMwODEzMDUyAEVkZ2U=
qualify-ci / build-core / build-core: .github#7

! Failed to restore: Cache service responded with 400
qualify-ci / build-core / build-core: .github#25

Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0-2 Release · 52347693849
Triggered via workflow_dispatch about 1 hour ago

JOBS
✓ identity in 45s (ID 161906985086)
✓ build in 45s (ID 161907501111)
✓ exercise-legs (ubuntu-latest, wheel) in 1m1s (ID 161908030480)
X exercise-legs (macos-latest, wheel) in 15m1s (ID 161908030518)
✓ qualify-prepare in 32s (ID 161908030536)
✓ exercise-legs (ubuntu-latest, sdist) in 58s (ID 161908030537)
✓ exercise-legs (macos-latest, sdist) in 1m45s (ID 161908030548)
- stash in 0s (ID 161908033166)
✓ qualify-ci / prepare in 18s (ID 161908558720)
- qualify-ci / docs-build in 0s (ID 161908561111)
- qualify-ci / release-core-floor-smoke in 0s (ID 161908562743)
✓ qualify-ci / build-core / build-core in 8m49s (ID 161908971846)
✓ qualify-ci / ace-page-group-isolation in 1m15s (ID 161914367407)
✓ qualify-ci / tutorial-tests in 1m8s (ID 161914367513)
✓ qualify-ci / lint in 6m49s (ID 161914367524)
✓ qualify-ci / perf-floors in 11m16s (ID 161914367556)
✓ qualify-ci / visual-test in 29m27s (ID 161914367642)
* qualify-ci / test (3.12) (ID 161914368638)
  * Run tests (coverage leg)
* qualify-ci / test (3.13) (ID 161914368736)
  * Run tests
* qualify-ci / test (3.14) (ID 161914368959)
  * Run tests
- qualify-ci / test-shard in 0s (ID 161914370553)
X exercise in 32s (ID 161917097783)
  X Merge the legs into one exercise observation

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
build: .github#4

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0n5wyawAAAAD3c2K8bXTwS5B6oA8cvUmQUEhYMzFFREdFMDIyMABFZGdl
build: .github#7

! Failed to restore: Cache service responded with 400
build: .github#24

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, wheel): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-prepare: .github#9

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, sdist): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / prepare: .github#10

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / build-core / build-core: .github#5

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0Ep8yawAAAABbcoamcbkNQLtN+Xeq9mNEQ0gxQUEyMDMwODEzMDUyAEVkZ2U=
qualify-ci / build-core / build-core: .github#7

! Failed to restore: Cache service responded with 400
qualify-ci / build-core / build-core: .github#25

Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0-2 Release · 52347693849
Triggered via workflow_dispatch about 1 hour ago

JOBS
✓ identity in 45s (ID 161906985086)
✓ build in 45s (ID 161907501111)
✓ exercise-legs (ubuntu-latest, wheel) in 1m1s (ID 161908030480)
X exercise-legs (macos-latest, wheel) in 15m1s (ID 161908030518)
✓ qualify-prepare in 32s (ID 161908030536)
✓ exercise-legs (ubuntu-latest, sdist) in 58s (ID 161908030537)
✓ exercise-legs (macos-latest, sdist) in 1m45s (ID 161908030548)
- stash in 0s (ID 161908033166)
✓ qualify-ci / prepare in 18s (ID 161908558720)
- qualify-ci / docs-build in 0s (ID 161908561111)
- qualify-ci / release-core-floor-smoke in 0s (ID 161908562743)
✓ qualify-ci / build-core / build-core in 8m49s (ID 161908971846)
✓ qualify-ci / ace-page-group-isolation in 1m15s (ID 161914367407)
✓ qualify-ci / tutorial-tests in 1m8s (ID 161914367513)
✓ qualify-ci / lint in 6m49s (ID 161914367524)
✓ qualify-ci / perf-floors in 11m16s (ID 161914367556)
✓ qualify-ci / visual-test in 29m27s (ID 161914367642)
* qualify-ci / test (3.12) (ID 161914368638)
  * Run tests (coverage leg)
* qualify-ci / test (3.13) (ID 161914368736)
  * Run tests
* qualify-ci / test (3.14) (ID 161914368959)
  * Run tests
- qualify-ci / test-shard in 0s (ID 161914370553)
X exercise in 32s (ID 161917097783)
  X Merge the legs into one exercise observation

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
build: .github#4

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0n5wyawAAAAD3c2K8bXTwS5B6oA8cvUmQUEhYMzFFREdFMDIyMABFZGdl
build: .github#7

! Failed to restore: Cache service responded with 400
build: .github#24

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, wheel): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-prepare: .github#9

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, sdist): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / prepare: .github#10

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / build-core / build-core: .github#5

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0Ep8yawAAAABbcoamcbkNQLtN+Xeq9mNEQ0gxQUEyMDMwODEzMDUyAEVkZ2U=
qualify-ci / build-core / build-core: .github#7

! Failed to restore: Cache service responded with 400
qualify-ci / build-core / build-core: .github#25

Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0-2 Release · 52347693849
Triggered via workflow_dispatch about 1 hour ago

JOBS
✓ identity in 45s (ID 161906985086)
✓ build in 45s (ID 161907501111)
✓ exercise-legs (ubuntu-latest, wheel) in 1m1s (ID 161908030480)
X exercise-legs (macos-latest, wheel) in 15m1s (ID 161908030518)
✓ qualify-prepare in 32s (ID 161908030536)
✓ exercise-legs (ubuntu-latest, sdist) in 58s (ID 161908030537)
✓ exercise-legs (macos-latest, sdist) in 1m45s (ID 161908030548)
- stash in 0s (ID 161908033166)
✓ qualify-ci / prepare in 18s (ID 161908558720)
- qualify-ci / docs-build in 0s (ID 161908561111)
- qualify-ci / release-core-floor-smoke in 0s (ID 161908562743)
✓ qualify-ci / build-core / build-core in 8m49s (ID 161908971846)
✓ qualify-ci / ace-page-group-isolation in 1m15s (ID 161914367407)
✓ qualify-ci / tutorial-tests in 1m8s (ID 161914367513)
✓ qualify-ci / lint in 6m49s (ID 161914367524)
✓ qualify-ci / perf-floors in 11m16s (ID 161914367556)
✓ qualify-ci / visual-test in 29m27s (ID 161914367642)
* qualify-ci / test (3.12) (ID 161914368638)
  * Run tests (coverage leg)
* qualify-ci / test (3.13) (ID 161914368736)
  * Run tests
* qualify-ci / test (3.14) (ID 161914368959)
  * Run tests
- qualify-ci / test-shard in 0s (ID 161914370553)
X exercise in 32s (ID 161917097783)
  X Merge the legs into one exercise observation

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
build: .github#4

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0n5wyawAAAAD3c2K8bXTwS5B6oA8cvUmQUEhYMzFFREdFMDIyMABFZGdl
build: .github#7

! Failed to restore: Cache service responded with 400
build: .github#24

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, wheel): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-prepare: .github#9

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, sdist): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / prepare: .github#10

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / build-core / build-core: .github#5

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0Ep8yawAAAABbcoamcbkNQLtN+Xeq9mNEQ0gxQUEyMDMwODEzMDUyAEVkZ2U=
qualify-ci / build-core / build-core: .github#7

! Failed to restore: Cache service responded with 400
qualify-ci / build-core / build-core: .github#25

Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0-2 Release · 52347693849
Triggered via workflow_dispatch about 1 hour ago

JOBS
✓ identity in 45s (ID 161906985086)
✓ build in 45s (ID 161907501111)
✓ exercise-legs (ubuntu-latest, wheel) in 1m1s (ID 161908030480)
X exercise-legs (macos-latest, wheel) in 15m1s (ID 161908030518)
✓ qualify-prepare in 32s (ID 161908030536)
✓ exercise-legs (ubuntu-latest, sdist) in 58s (ID 161908030537)
✓ exercise-legs (macos-latest, sdist) in 1m45s (ID 161908030548)
- stash in 0s (ID 161908033166)
✓ qualify-ci / prepare in 18s (ID 161908558720)
- qualify-ci / docs-build in 0s (ID 161908561111)
- qualify-ci / release-core-floor-smoke in 0s (ID 161908562743)
✓ qualify-ci / build-core / build-core in 8m49s (ID 161908971846)
✓ qualify-ci / ace-page-group-isolation in 1m15s (ID 161914367407)
✓ qualify-ci / tutorial-tests in 1m8s (ID 161914367513)
✓ qualify-ci / lint in 6m49s (ID 161914367524)
✓ qualify-ci / perf-floors in 11m16s (ID 161914367556)
✓ qualify-ci / visual-test in 29m27s (ID 161914367642)
* qualify-ci / test (3.12) (ID 161914368638)
  * Run tests (coverage leg)
* qualify-ci / test (3.13) (ID 161914368736)
  * Run tests
* qualify-ci / test (3.14) (ID 161914368959)
  * Run tests
- qualify-ci / test-shard in 0s (ID 161914370553)
X exercise in 32s (ID 161917097783)
  X Merge the legs into one exercise observation

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
build: .github#4

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0n5wyawAAAAD3c2K8bXTwS5B6oA8cvUmQUEhYMzFFREdFMDIyMABFZGdl
build: .github#7

! Failed to restore: Cache service responded with 400
build: .github#24

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, wheel): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-prepare: .github#9

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, sdist): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / prepare: .github#10

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / build-core / build-core: .github#5

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0Ep8yawAAAABbcoamcbkNQLtN+Xeq9mNEQ0gxQUEyMDMwODEzMDUyAEVkZ2U=
qualify-ci / build-core / build-core: .github#7

! Failed to restore: Cache service responded with 400
qualify-ci / build-core / build-core: .github#25

Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0-2 Release · 52347693849
Triggered via workflow_dispatch about 1 hour ago

JOBS
✓ identity in 45s (ID 161906985086)
✓ build in 45s (ID 161907501111)
✓ exercise-legs (ubuntu-latest, wheel) in 1m1s (ID 161908030480)
X exercise-legs (macos-latest, wheel) in 15m1s (ID 161908030518)
✓ qualify-prepare in 32s (ID 161908030536)
✓ exercise-legs (ubuntu-latest, sdist) in 58s (ID 161908030537)
✓ exercise-legs (macos-latest, sdist) in 1m45s (ID 161908030548)
- stash in 0s (ID 161908033166)
✓ qualify-ci / prepare in 18s (ID 161908558720)
- qualify-ci / docs-build in 0s (ID 161908561111)
- qualify-ci / release-core-floor-smoke in 0s (ID 161908562743)
✓ qualify-ci / build-core / build-core in 8m49s (ID 161908971846)
✓ qualify-ci / ace-page-group-isolation in 1m15s (ID 161914367407)
✓ qualify-ci / tutorial-tests in 1m8s (ID 161914367513)
✓ qualify-ci / lint in 6m49s (ID 161914367524)
✓ qualify-ci / perf-floors in 11m16s (ID 161914367556)
✓ qualify-ci / visual-test in 29m27s (ID 161914367642)
* qualify-ci / test (3.12) (ID 161914368638)
  * Run tests (coverage leg)
* qualify-ci / test (3.13) (ID 161914368736)
  * Run tests
* qualify-ci / test (3.14) (ID 161914368959)
  * Run tests
- qualify-ci / test-shard in 0s (ID 161914370553)
X exercise in 32s (ID 161917097783)
  X Merge the legs into one exercise observation

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
build: .github#4

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0n5wyawAAAAD3c2K8bXTwS5B6oA8cvUmQUEhYMzFFREdFMDIyMABFZGdl
build: .github#7

! Failed to restore: Cache service responded with 400
build: .github#24

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, wheel): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-prepare: .github#9

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, sdist): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / prepare: .github#10

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / build-core / build-core: .github#5

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0Ep8yawAAAABbcoamcbkNQLtN+Xeq9mNEQ0gxQUEyMDMwODEzMDUyAEVkZ2U=
qualify-ci / build-core / build-core: .github#7

! Failed to restore: Cache service responded with 400
qualify-ci / build-core / build-core: .github#25

Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0-2 Release · 52347693849
Triggered via workflow_dispatch about 1 hour ago

JOBS
✓ identity in 45s (ID 161906985086)
✓ build in 45s (ID 161907501111)
✓ exercise-legs (ubuntu-latest, wheel) in 1m1s (ID 161908030480)
X exercise-legs (macos-latest, wheel) in 15m1s (ID 161908030518)
✓ qualify-prepare in 32s (ID 161908030536)
✓ exercise-legs (ubuntu-latest, sdist) in 58s (ID 161908030537)
✓ exercise-legs (macos-latest, sdist) in 1m45s (ID 161908030548)
- stash in 0s (ID 161908033166)
✓ qualify-ci / prepare in 18s (ID 161908558720)
- qualify-ci / docs-build in 0s (ID 161908561111)
- qualify-ci / release-core-floor-smoke in 0s (ID 161908562743)
✓ qualify-ci / build-core / build-core in 8m49s (ID 161908971846)
✓ qualify-ci / ace-page-group-isolation in 1m15s (ID 161914367407)
✓ qualify-ci / tutorial-tests in 1m8s (ID 161914367513)
✓ qualify-ci / lint in 6m49s (ID 161914367524)
✓ qualify-ci / perf-floors in 11m16s (ID 161914367556)
✓ qualify-ci / visual-test in 29m27s (ID 161914367642)
* qualify-ci / test (3.12) (ID 161914368638)
  * Run tests (coverage leg)
* qualify-ci / test (3.13) (ID 161914368736)
  * Run tests
* qualify-ci / test (3.14) (ID 161914368959)
  * Run tests
- qualify-ci / test-shard in 0s (ID 161914370553)
X exercise in 32s (ID 161917097783)
  X Merge the legs into one exercise observation

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
build: .github#4

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0n5wyawAAAAD3c2K8bXTwS5B6oA8cvUmQUEhYMzFFREdFMDIyMABFZGdl
build: .github#7

! Failed to restore: Cache service responded with 400
build: .github#24

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, wheel): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-prepare: .github#9

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, sdist): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / prepare: .github#10

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / build-core / build-core: .github#5

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0Ep8yawAAAABbcoamcbkNQLtN+Xeq9mNEQ0gxQUEyMDMwODEzMDUyAEVkZ2U=
qualify-ci / build-core / build-core: .github#7

! Failed to restore: Cache service responded with 400
qualify-ci / build-core / build-core: .github#25

Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0-2 Release · 52347693849
Triggered via workflow_dispatch about 1 hour ago

JOBS
✓ identity in 45s (ID 161906985086)
✓ build in 45s (ID 161907501111)
✓ exercise-legs (ubuntu-latest, wheel) in 1m1s (ID 161908030480)
X exercise-legs (macos-latest, wheel) in 15m1s (ID 161908030518)
✓ qualify-prepare in 32s (ID 161908030536)
✓ exercise-legs (ubuntu-latest, sdist) in 58s (ID 161908030537)
✓ exercise-legs (macos-latest, sdist) in 1m45s (ID 161908030548)
- stash in 0s (ID 161908033166)
✓ qualify-ci / prepare in 18s (ID 161908558720)
- qualify-ci / docs-build in 0s (ID 161908561111)
- qualify-ci / release-core-floor-smoke in 0s (ID 161908562743)
✓ qualify-ci / build-core / build-core in 8m49s (ID 161908971846)
✓ qualify-ci / ace-page-group-isolation in 1m15s (ID 161914367407)
✓ qualify-ci / tutorial-tests in 1m8s (ID 161914367513)
✓ qualify-ci / lint in 6m49s (ID 161914367524)
✓ qualify-ci / perf-floors in 11m16s (ID 161914367556)
✓ qualify-ci / visual-test in 29m27s (ID 161914367642)
* qualify-ci / test (3.12) (ID 161914368638)
  * Run tests (coverage leg)
* qualify-ci / test (3.13) (ID 161914368736)
  * Run tests
* qualify-ci / test (3.14) (ID 161914368959)
  * Run tests
- qualify-ci / test-shard in 0s (ID 161914370553)
X exercise in 32s (ID 161917097783)
  X Merge the legs into one exercise observation

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
build: .github#4

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0n5wyawAAAAD3c2K8bXTwS5B6oA8cvUmQUEhYMzFFREdFMDIyMABFZGdl
build: .github#7

! Failed to restore: Cache service responded with 400
build: .github#24

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, wheel): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-prepare: .github#9

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, sdist): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / prepare: .github#10

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / build-core / build-core: .github#5

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0Ep8yawAAAABbcoamcbkNQLtN+Xeq9mNEQ0gxQUEyMDMwODEzMDUyAEVkZ2U=
qualify-ci / build-core / build-core: .github#7

! Failed to restore: Cache service responded with 400
qualify-ci / build-core / build-core: .github#25

Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0-2 Release · 52347693849
Triggered via workflow_dispatch about 1 hour ago

JOBS
✓ identity in 45s (ID 161906985086)
✓ build in 45s (ID 161907501111)
✓ exercise-legs (ubuntu-latest, wheel) in 1m1s (ID 161908030480)
X exercise-legs (macos-latest, wheel) in 15m1s (ID 161908030518)
✓ qualify-prepare in 32s (ID 161908030536)
✓ exercise-legs (ubuntu-latest, sdist) in 58s (ID 161908030537)
✓ exercise-legs (macos-latest, sdist) in 1m45s (ID 161908030548)
- stash in 0s (ID 161908033166)
✓ qualify-ci / prepare in 18s (ID 161908558720)
- qualify-ci / docs-build in 0s (ID 161908561111)
- qualify-ci / release-core-floor-smoke in 0s (ID 161908562743)
✓ qualify-ci / build-core / build-core in 8m49s (ID 161908971846)
✓ qualify-ci / ace-page-group-isolation in 1m15s (ID 161914367407)
✓ qualify-ci / tutorial-tests in 1m8s (ID 161914367513)
✓ qualify-ci / lint in 6m49s (ID 161914367524)
✓ qualify-ci / perf-floors in 11m16s (ID 161914367556)
✓ qualify-ci / visual-test in 29m27s (ID 161914367642)
* qualify-ci / test (3.12) (ID 161914368638)
  * Run tests (coverage leg)
* qualify-ci / test (3.13) (ID 161914368736)
  * Run tests
* qualify-ci / test (3.14) (ID 161914368959)
  * Run tests
- qualify-ci / test-shard in 0s (ID 161914370553)
X exercise in 32s (ID 161917097783)
  X Merge the legs into one exercise observation

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
build: .github#4

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0n5wyawAAAAD3c2K8bXTwS5B6oA8cvUmQUEhYMzFFREdFMDIyMABFZGdl
build: .github#7

! Failed to restore: Cache service responded with 400
build: .github#24

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, wheel): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-prepare: .github#9

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, sdist): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / prepare: .github#10

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / build-core / build-core: .github#5

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0Ep8yawAAAABbcoamcbkNQLtN+Xeq9mNEQ0gxQUEyMDMwODEzMDUyAEVkZ2U=
qualify-ci / build-core / build-core: .github#7

! Failed to restore: Cache service responded with 400
qualify-ci / build-core / build-core: .github#25

Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0-2 Release · 52347693849
Triggered via workflow_dispatch about 1 hour ago

JOBS
✓ identity in 45s (ID 161906985086)
✓ build in 45s (ID 161907501111)
✓ exercise-legs (ubuntu-latest, wheel) in 1m1s (ID 161908030480)
X exercise-legs (macos-latest, wheel) in 15m1s (ID 161908030518)
✓ qualify-prepare in 32s (ID 161908030536)
✓ exercise-legs (ubuntu-latest, sdist) in 58s (ID 161908030537)
✓ exercise-legs (macos-latest, sdist) in 1m45s (ID 161908030548)
- stash in 0s (ID 161908033166)
✓ qualify-ci / prepare in 18s (ID 161908558720)
- qualify-ci / docs-build in 0s (ID 161908561111)
- qualify-ci / release-core-floor-smoke in 0s (ID 161908562743)
✓ qualify-ci / build-core / build-core in 8m49s (ID 161908971846)
✓ qualify-ci / ace-page-group-isolation in 1m15s (ID 161914367407)
✓ qualify-ci / tutorial-tests in 1m8s (ID 161914367513)
✓ qualify-ci / lint in 6m49s (ID 161914367524)
✓ qualify-ci / perf-floors in 11m16s (ID 161914367556)
✓ qualify-ci / visual-test in 29m27s (ID 161914367642)
* qualify-ci / test (3.12) (ID 161914368638)
  * Run tests (coverage leg)
* qualify-ci / test (3.13) (ID 161914368736)
  * Run tests
* qualify-ci / test (3.14) (ID 161914368959)
  * Run tests
- qualify-ci / test-shard in 0s (ID 161914370553)
X exercise in 32s (ID 161917097783)
  X Merge the legs into one exercise observation

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
build: .github#4

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0n5wyawAAAAD3c2K8bXTwS5B6oA8cvUmQUEhYMzFFREdFMDIyMABFZGdl
build: .github#7

! Failed to restore: Cache service responded with 400
build: .github#24

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, wheel): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-prepare: .github#9

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, sdist): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / prepare: .github#10

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / build-core / build-core: .github#5

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0Ep8yawAAAABbcoamcbkNQLtN+Xeq9mNEQ0gxQUEyMDMwODEzMDUyAEVkZ2U=
qualify-ci / build-core / build-core: .github#7

! Failed to restore: Cache service responded with 400
qualify-ci / build-core / build-core: .github#25

Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0-2 Release · 52347693849
Triggered via workflow_dispatch about 1 hour ago

JOBS
✓ identity in 45s (ID 161906985086)
✓ build in 45s (ID 161907501111)
✓ exercise-legs (ubuntu-latest, wheel) in 1m1s (ID 161908030480)
X exercise-legs (macos-latest, wheel) in 15m1s (ID 161908030518)
✓ qualify-prepare in 32s (ID 161908030536)
✓ exercise-legs (ubuntu-latest, sdist) in 58s (ID 161908030537)
✓ exercise-legs (macos-latest, sdist) in 1m45s (ID 161908030548)
- stash in 0s (ID 161908033166)
✓ qualify-ci / prepare in 18s (ID 161908558720)
- qualify-ci / docs-build in 0s (ID 161908561111)
- qualify-ci / release-core-floor-smoke in 0s (ID 161908562743)
✓ qualify-ci / build-core / build-core in 8m49s (ID 161908971846)
✓ qualify-ci / ace-page-group-isolation in 1m15s (ID 161914367407)
✓ qualify-ci / tutorial-tests in 1m8s (ID 161914367513)
✓ qualify-ci / lint in 6m49s (ID 161914367524)
✓ qualify-ci / perf-floors in 11m16s (ID 161914367556)
✓ qualify-ci / visual-test in 29m27s (ID 161914367642)
* qualify-ci / test (3.12) (ID 161914368638)
  * Run tests (coverage leg)
* qualify-ci / test (3.13) (ID 161914368736)
  * Run tests
* qualify-ci / test (3.14) (ID 161914368959)
  * Run tests
- qualify-ci / test-shard in 0s (ID 161914370553)
X exercise in 32s (ID 161917097783)
  X Merge the legs into one exercise observation

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
build: .github#4

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0n5wyawAAAAD3c2K8bXTwS5B6oA8cvUmQUEhYMzFFREdFMDIyMABFZGdl
build: .github#7

! Failed to restore: Cache service responded with 400
build: .github#24

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, wheel): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-prepare: .github#9

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, sdist): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / prepare: .github#10

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / build-core / build-core: .github#5

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0Ep8yawAAAABbcoamcbkNQLtN+Xeq9mNEQ0gxQUEyMDMwODEzMDUyAEVkZ2U=
qualify-ci / build-core / build-core: .github#7

! Failed to restore: Cache service responded with 400
qualify-ci / build-core / build-core: .github#25

Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0-2 Release · 52347693849
Triggered via workflow_dispatch about 1 hour ago

JOBS
✓ identity in 45s (ID 161906985086)
✓ build in 45s (ID 161907501111)
✓ exercise-legs (ubuntu-latest, wheel) in 1m1s (ID 161908030480)
X exercise-legs (macos-latest, wheel) in 15m1s (ID 161908030518)
✓ qualify-prepare in 32s (ID 161908030536)
✓ exercise-legs (ubuntu-latest, sdist) in 58s (ID 161908030537)
✓ exercise-legs (macos-latest, sdist) in 1m45s (ID 161908030548)
- stash in 0s (ID 161908033166)
✓ qualify-ci / prepare in 18s (ID 161908558720)
- qualify-ci / docs-build in 0s (ID 161908561111)
- qualify-ci / release-core-floor-smoke in 0s (ID 161908562743)
✓ qualify-ci / build-core / build-core in 8m49s (ID 161908971846)
✓ qualify-ci / ace-page-group-isolation in 1m15s (ID 161914367407)
✓ qualify-ci / tutorial-tests in 1m8s (ID 161914367513)
✓ qualify-ci / lint in 6m49s (ID 161914367524)
✓ qualify-ci / perf-floors in 11m16s (ID 161914367556)
✓ qualify-ci / visual-test in 29m27s (ID 161914367642)
* qualify-ci / test (3.12) (ID 161914368638)
  * Run tests (coverage leg)
* qualify-ci / test (3.13) (ID 161914368736)
  * Run tests
* qualify-ci / test (3.14) (ID 161914368959)
  * Run tests
- qualify-ci / test-shard in 0s (ID 161914370553)
X exercise in 32s (ID 161917097783)
  X Merge the legs into one exercise observation

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
build: .github#4

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0n5wyawAAAAD3c2K8bXTwS5B6oA8cvUmQUEhYMzFFREdFMDIyMABFZGdl
build: .github#7

! Failed to restore: Cache service responded with 400
build: .github#24

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, wheel): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-prepare: .github#9

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, sdist): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / prepare: .github#10

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / build-core / build-core: .github#5

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0Ep8yawAAAABbcoamcbkNQLtN+Xeq9mNEQ0gxQUEyMDMwODEzMDUyAEVkZ2U=
qualify-ci / build-core / build-core: .github#7

! Failed to restore: Cache service responded with 400
qualify-ci / build-core / build-core: .github#25

Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0-2 Release · 52347693849
Triggered via workflow_dispatch about 1 hour ago

JOBS
✓ identity in 45s (ID 161906985086)
✓ build in 45s (ID 161907501111)
✓ exercise-legs (ubuntu-latest, wheel) in 1m1s (ID 161908030480)
X exercise-legs (macos-latest, wheel) in 15m1s (ID 161908030518)
✓ qualify-prepare in 32s (ID 161908030536)
✓ exercise-legs (ubuntu-latest, sdist) in 58s (ID 161908030537)
✓ exercise-legs (macos-latest, sdist) in 1m45s (ID 161908030548)
- stash in 0s (ID 161908033166)
✓ qualify-ci / prepare in 18s (ID 161908558720)
- qualify-ci / docs-build in 0s (ID 161908561111)
- qualify-ci / release-core-floor-smoke in 0s (ID 161908562743)
✓ qualify-ci / build-core / build-core in 8m49s (ID 161908971846)
✓ qualify-ci / ace-page-group-isolation in 1m15s (ID 161914367407)
✓ qualify-ci / tutorial-tests in 1m8s (ID 161914367513)
✓ qualify-ci / lint in 6m49s (ID 161914367524)
✓ qualify-ci / perf-floors in 11m16s (ID 161914367556)
✓ qualify-ci / visual-test in 29m27s (ID 161914367642)
* qualify-ci / test (3.12) (ID 161914368638)
  * Run tests (coverage leg)
* qualify-ci / test (3.13) (ID 161914368736)
  * Run tests
* qualify-ci / test (3.14) (ID 161914368959)
  * Run tests
- qualify-ci / test-shard in 0s (ID 161914370553)
X exercise in 32s (ID 161917097783)
  X Merge the legs into one exercise observation

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
build: .github#4

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0n5wyawAAAAD3c2K8bXTwS5B6oA8cvUmQUEhYMzFFREdFMDIyMABFZGdl
build: .github#7

! Failed to restore: Cache service responded with 400
build: .github#24

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, wheel): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-prepare: .github#9

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, sdist): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / prepare: .github#10

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / build-core / build-core: .github#5

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0Ep8yawAAAABbcoamcbkNQLtN+Xeq9mNEQ0gxQUEyMDMwODEzMDUyAEVkZ2U=
qualify-ci / build-core / build-core: .github#7

! Failed to restore: Cache service responded with 400
qualify-ci / build-core / build-core: .github#25

Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0-2 Release · 52347693849
Triggered via workflow_dispatch about 1 hour ago

JOBS
✓ identity in 45s (ID 161906985086)
✓ build in 45s (ID 161907501111)
✓ exercise-legs (ubuntu-latest, wheel) in 1m1s (ID 161908030480)
X exercise-legs (macos-latest, wheel) in 15m1s (ID 161908030518)
✓ qualify-prepare in 32s (ID 161908030536)
✓ exercise-legs (ubuntu-latest, sdist) in 58s (ID 161908030537)
✓ exercise-legs (macos-latest, sdist) in 1m45s (ID 161908030548)
- stash in 0s (ID 161908033166)
✓ qualify-ci / prepare in 18s (ID 161908558720)
- qualify-ci / docs-build in 0s (ID 161908561111)
- qualify-ci / release-core-floor-smoke in 0s (ID 161908562743)
✓ qualify-ci / build-core / build-core in 8m49s (ID 161908971846)
✓ qualify-ci / ace-page-group-isolation in 1m15s (ID 161914367407)
✓ qualify-ci / tutorial-tests in 1m8s (ID 161914367513)
✓ qualify-ci / lint in 6m49s (ID 161914367524)
✓ qualify-ci / perf-floors in 11m16s (ID 161914367556)
✓ qualify-ci / visual-test in 29m27s (ID 161914367642)
* qualify-ci / test (3.12) (ID 161914368638)
  * Run tests (coverage leg)
* qualify-ci / test (3.13) (ID 161914368736)
  * Run tests
* qualify-ci / test (3.14) (ID 161914368959)
  * Run tests
- qualify-ci / test-shard in 0s (ID 161914370553)
X exercise in 32s (ID 161917097783)
  X Merge the legs into one exercise observation

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
build: .github#4

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0n5wyawAAAAD3c2K8bXTwS5B6oA8cvUmQUEhYMzFFREdFMDIyMABFZGdl
build: .github#7

! Failed to restore: Cache service responded with 400
build: .github#24

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, wheel): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-prepare: .github#9

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, sdist): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / prepare: .github#10

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / build-core / build-core: .github#5

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0Ep8yawAAAABbcoamcbkNQLtN+Xeq9mNEQ0gxQUEyMDMwODEzMDUyAEVkZ2U=
qualify-ci / build-core / build-core: .github#7

! Failed to restore: Cache service responded with 400
qualify-ci / build-core / build-core: .github#25

Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0-2 Release · 52347693849
Triggered via workflow_dispatch about 1 hour ago

JOBS
✓ identity in 45s (ID 161906985086)
✓ build in 45s (ID 161907501111)
✓ exercise-legs (ubuntu-latest, wheel) in 1m1s (ID 161908030480)
X exercise-legs (macos-latest, wheel) in 15m1s (ID 161908030518)
✓ qualify-prepare in 32s (ID 161908030536)
✓ exercise-legs (ubuntu-latest, sdist) in 58s (ID 161908030537)
✓ exercise-legs (macos-latest, sdist) in 1m45s (ID 161908030548)
- stash in 0s (ID 161908033166)
✓ qualify-ci / prepare in 18s (ID 161908558720)
- qualify-ci / docs-build in 0s (ID 161908561111)
- qualify-ci / release-core-floor-smoke in 0s (ID 161908562743)
✓ qualify-ci / build-core / build-core in 8m49s (ID 161908971846)
✓ qualify-ci / ace-page-group-isolation in 1m15s (ID 161914367407)
✓ qualify-ci / tutorial-tests in 1m8s (ID 161914367513)
✓ qualify-ci / lint in 6m49s (ID 161914367524)
✓ qualify-ci / perf-floors in 11m16s (ID 161914367556)
✓ qualify-ci / visual-test in 29m27s (ID 161914367642)
* qualify-ci / test (3.12) (ID 161914368638)
  * Run tests (coverage leg)
* qualify-ci / test (3.13) (ID 161914368736)
  * Run tests
* qualify-ci / test (3.14) (ID 161914368959)
  * Run tests
- qualify-ci / test-shard in 0s (ID 161914370553)
X exercise in 32s (ID 161917097783)
  X Merge the legs into one exercise observation

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
build: .github#4

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0n5wyawAAAAD3c2K8bXTwS5B6oA8cvUmQUEhYMzFFREdFMDIyMABFZGdl
build: .github#7

! Failed to restore: Cache service responded with 400
build: .github#24

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, wheel): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-prepare: .github#9

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, sdist): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / prepare: .github#10

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / build-core / build-core: .github#5

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0Ep8yawAAAABbcoamcbkNQLtN+Xeq9mNEQ0gxQUEyMDMwODEzMDUyAEVkZ2U=
qualify-ci / build-core / build-core: .github#7

! Failed to restore: Cache service responded with 400
qualify-ci / build-core / build-core: .github#25

Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0-2 Release · 52347693849
Triggered via workflow_dispatch about 1 hour ago

JOBS
✓ identity in 45s (ID 161906985086)
✓ build in 45s (ID 161907501111)
✓ exercise-legs (ubuntu-latest, wheel) in 1m1s (ID 161908030480)
X exercise-legs (macos-latest, wheel) in 15m1s (ID 161908030518)
✓ qualify-prepare in 32s (ID 161908030536)
✓ exercise-legs (ubuntu-latest, sdist) in 58s (ID 161908030537)
✓ exercise-legs (macos-latest, sdist) in 1m45s (ID 161908030548)
- stash in 0s (ID 161908033166)
✓ qualify-ci / prepare in 18s (ID 161908558720)
- qualify-ci / docs-build in 0s (ID 161908561111)
- qualify-ci / release-core-floor-smoke in 0s (ID 161908562743)
✓ qualify-ci / build-core / build-core in 8m49s (ID 161908971846)
✓ qualify-ci / ace-page-group-isolation in 1m15s (ID 161914367407)
✓ qualify-ci / tutorial-tests in 1m8s (ID 161914367513)
✓ qualify-ci / lint in 6m49s (ID 161914367524)
✓ qualify-ci / perf-floors in 11m16s (ID 161914367556)
✓ qualify-ci / visual-test in 29m27s (ID 161914367642)
* qualify-ci / test (3.12) (ID 161914368638)
  * Run tests (coverage leg)
* qualify-ci / test (3.13) (ID 161914368736)
  * Run tests
* qualify-ci / test (3.14) (ID 161914368959)
  * Run tests
- qualify-ci / test-shard in 0s (ID 161914370553)
X exercise in 32s (ID 161917097783)
  X Merge the legs into one exercise observation

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
build: .github#4

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0n5wyawAAAAD3c2K8bXTwS5B6oA8cvUmQUEhYMzFFREdFMDIyMABFZGdl
build: .github#7

! Failed to restore: Cache service responded with 400
build: .github#24

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, wheel): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-prepare: .github#9

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, sdist): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / prepare: .github#10

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / build-core / build-core: .github#5

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0Ep8yawAAAABbcoamcbkNQLtN+Xeq9mNEQ0gxQUEyMDMwODEzMDUyAEVkZ2U=
qualify-ci / build-core / build-core: .github#7

! Failed to restore: Cache service responded with 400
qualify-ci / build-core / build-core: .github#25

Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0-2 Release · 52347693849
Triggered via workflow_dispatch about 1 hour ago

JOBS
✓ identity in 45s (ID 161906985086)
✓ build in 45s (ID 161907501111)
✓ exercise-legs (ubuntu-latest, wheel) in 1m1s (ID 161908030480)
X exercise-legs (macos-latest, wheel) in 15m1s (ID 161908030518)
✓ qualify-prepare in 32s (ID 161908030536)
✓ exercise-legs (ubuntu-latest, sdist) in 58s (ID 161908030537)
✓ exercise-legs (macos-latest, sdist) in 1m45s (ID 161908030548)
- stash in 0s (ID 161908033166)
✓ qualify-ci / prepare in 18s (ID 161908558720)
- qualify-ci / docs-build in 0s (ID 161908561111)
- qualify-ci / release-core-floor-smoke in 0s (ID 161908562743)
✓ qualify-ci / build-core / build-core in 8m49s (ID 161908971846)
✓ qualify-ci / ace-page-group-isolation in 1m15s (ID 161914367407)
✓ qualify-ci / tutorial-tests in 1m8s (ID 161914367513)
✓ qualify-ci / lint in 6m49s (ID 161914367524)
✓ qualify-ci / perf-floors in 11m16s (ID 161914367556)
✓ qualify-ci / visual-test in 29m27s (ID 161914367642)
* qualify-ci / test (3.12) (ID 161914368638)
  * Run tests (coverage leg)
* qualify-ci / test (3.13) (ID 161914368736)
  * Run tests
* qualify-ci / test (3.14) (ID 161914368959)
  * Run tests
- qualify-ci / test-shard in 0s (ID 161914370553)
X exercise in 32s (ID 161917097783)
  X Merge the legs into one exercise observation

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
build: .github#4

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0n5wyawAAAAD3c2K8bXTwS5B6oA8cvUmQUEhYMzFFREdFMDIyMABFZGdl
build: .github#7

! Failed to restore: Cache service responded with 400
build: .github#24

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, wheel): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-prepare: .github#9

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, sdist): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / prepare: .github#10

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / build-core / build-core: .github#5

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0Ep8yawAAAABbcoamcbkNQLtN+Xeq9mNEQ0gxQUEyMDMwODEzMDUyAEVkZ2U=
qualify-ci / build-core / build-core: .github#7

! Failed to restore: Cache service responded with 400
qualify-ci / build-core / build-core: .github#25

Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0-2 Release · 52347693849
Triggered via workflow_dispatch about 1 hour ago

JOBS
✓ identity in 45s (ID 161906985086)
✓ build in 45s (ID 161907501111)
✓ exercise-legs (ubuntu-latest, wheel) in 1m1s (ID 161908030480)
X exercise-legs (macos-latest, wheel) in 15m1s (ID 161908030518)
✓ qualify-prepare in 32s (ID 161908030536)
✓ exercise-legs (ubuntu-latest, sdist) in 58s (ID 161908030537)
✓ exercise-legs (macos-latest, sdist) in 1m45s (ID 161908030548)
- stash in 0s (ID 161908033166)
✓ qualify-ci / prepare in 18s (ID 161908558720)
- qualify-ci / docs-build in 0s (ID 161908561111)
- qualify-ci / release-core-floor-smoke in 0s (ID 161908562743)
✓ qualify-ci / build-core / build-core in 8m49s (ID 161908971846)
✓ qualify-ci / ace-page-group-isolation in 1m15s (ID 161914367407)
✓ qualify-ci / tutorial-tests in 1m8s (ID 161914367513)
✓ qualify-ci / lint in 6m49s (ID 161914367524)
✓ qualify-ci / perf-floors in 11m16s (ID 161914367556)
✓ qualify-ci / visual-test in 29m27s (ID 161914367642)
* qualify-ci / test (3.12) (ID 161914368638)
  * Run tests (coverage leg)
* qualify-ci / test (3.13) (ID 161914368736)
  * Run tests
* qualify-ci / test (3.14) (ID 161914368959)
  * Run tests
- qualify-ci / test-shard in 0s (ID 161914370553)
X exercise in 32s (ID 161917097783)
  X Merge the legs into one exercise observation

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
build: .github#4

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0n5wyawAAAAD3c2K8bXTwS5B6oA8cvUmQUEhYMzFFREdFMDIyMABFZGdl
build: .github#7

! Failed to restore: Cache service responded with 400
build: .github#24

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, wheel): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-prepare: .github#9

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, sdist): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / prepare: .github#10

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / build-core / build-core: .github#5

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0Ep8yawAAAABbcoamcbkNQLtN+Xeq9mNEQ0gxQUEyMDMwODEzMDUyAEVkZ2U=
qualify-ci / build-core / build-core: .github#7

! Failed to restore: Cache service responded with 400
qualify-ci / build-core / build-core: .github#25

Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0-2 Release · 52347693849
Triggered via workflow_dispatch about 1 hour ago

JOBS
✓ identity in 45s (ID 161906985086)
✓ build in 45s (ID 161907501111)
✓ exercise-legs (ubuntu-latest, wheel) in 1m1s (ID 161908030480)
X exercise-legs (macos-latest, wheel) in 15m1s (ID 161908030518)
✓ qualify-prepare in 32s (ID 161908030536)
✓ exercise-legs (ubuntu-latest, sdist) in 58s (ID 161908030537)
✓ exercise-legs (macos-latest, sdist) in 1m45s (ID 161908030548)
- stash in 0s (ID 161908033166)
✓ qualify-ci / prepare in 18s (ID 161908558720)
- qualify-ci / docs-build in 0s (ID 161908561111)
- qualify-ci / release-core-floor-smoke in 0s (ID 161908562743)
✓ qualify-ci / build-core / build-core in 8m49s (ID 161908971846)
✓ qualify-ci / ace-page-group-isolation in 1m15s (ID 161914367407)
✓ qualify-ci / tutorial-tests in 1m8s (ID 161914367513)
✓ qualify-ci / lint in 6m49s (ID 161914367524)
✓ qualify-ci / perf-floors in 11m16s (ID 161914367556)
✓ qualify-ci / visual-test in 29m27s (ID 161914367642)
* qualify-ci / test (3.12) (ID 161914368638)
  * Run tests (coverage leg)
* qualify-ci / test (3.13) (ID 161914368736)
  * Run tests
* qualify-ci / test (3.14) (ID 161914368959)
  * Run tests
- qualify-ci / test-shard in 0s (ID 161914370553)
X exercise in 32s (ID 161917097783)
  X Merge the legs into one exercise observation

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
build: .github#4

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0n5wyawAAAAD3c2K8bXTwS5B6oA8cvUmQUEhYMzFFREdFMDIyMABFZGdl
build: .github#7

! Failed to restore: Cache service responded with 400
build: .github#24

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, wheel): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-prepare: .github#9

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, sdist): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / prepare: .github#10

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / build-core / build-core: .github#5

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0Ep8yawAAAABbcoamcbkNQLtN+Xeq9mNEQ0gxQUEyMDMwODEzMDUyAEVkZ2U=
qualify-ci / build-core / build-core: .github#7

! Failed to restore: Cache service responded with 400
qualify-ci / build-core / build-core: .github#25

Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0-2 Release · 52347693849
Triggered via workflow_dispatch about 1 hour ago

JOBS
✓ identity in 45s (ID 161906985086)
✓ build in 45s (ID 161907501111)
✓ exercise-legs (ubuntu-latest, wheel) in 1m1s (ID 161908030480)
X exercise-legs (macos-latest, wheel) in 15m1s (ID 161908030518)
✓ qualify-prepare in 32s (ID 161908030536)
✓ exercise-legs (ubuntu-latest, sdist) in 58s (ID 161908030537)
✓ exercise-legs (macos-latest, sdist) in 1m45s (ID 161908030548)
- stash in 0s (ID 161908033166)
✓ qualify-ci / prepare in 18s (ID 161908558720)
- qualify-ci / docs-build in 0s (ID 161908561111)
- qualify-ci / release-core-floor-smoke in 0s (ID 161908562743)
✓ qualify-ci / build-core / build-core in 8m49s (ID 161908971846)
✓ qualify-ci / ace-page-group-isolation in 1m15s (ID 161914367407)
✓ qualify-ci / tutorial-tests in 1m8s (ID 161914367513)
✓ qualify-ci / lint in 6m49s (ID 161914367524)
✓ qualify-ci / perf-floors in 11m16s (ID 161914367556)
✓ qualify-ci / visual-test in 29m27s (ID 161914367642)
* qualify-ci / test (3.12) (ID 161914368638)
  * Run tests (coverage leg)
* qualify-ci / test (3.13) (ID 161914368736)
  * Run tests
* qualify-ci / test (3.14) (ID 161914368959)
  * Run tests
- qualify-ci / test-shard in 0s (ID 161914370553)
X exercise in 32s (ID 161917097783)
  X Merge the legs into one exercise observation

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
build: .github#4

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0n5wyawAAAAD3c2K8bXTwS5B6oA8cvUmQUEhYMzFFREdFMDIyMABFZGdl
build: .github#7

! Failed to restore: Cache service responded with 400
build: .github#24

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, wheel): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-prepare: .github#9

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, sdist): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / prepare: .github#10

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / build-core / build-core: .github#5

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0Ep8yawAAAABbcoamcbkNQLtN+Xeq9mNEQ0gxQUEyMDMwODEzMDUyAEVkZ2U=
qualify-ci / build-core / build-core: .github#7

! Failed to restore: Cache service responded with 400
qualify-ci / build-core / build-core: .github#25

Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0-2 Release · 52347693849
Triggered via workflow_dispatch about 1 hour ago

JOBS
✓ identity in 45s (ID 161906985086)
✓ build in 45s (ID 161907501111)
✓ exercise-legs (ubuntu-latest, wheel) in 1m1s (ID 161908030480)
X exercise-legs (macos-latest, wheel) in 15m1s (ID 161908030518)
✓ qualify-prepare in 32s (ID 161908030536)
✓ exercise-legs (ubuntu-latest, sdist) in 58s (ID 161908030537)
✓ exercise-legs (macos-latest, sdist) in 1m45s (ID 161908030548)
- stash in 0s (ID 161908033166)
✓ qualify-ci / prepare in 18s (ID 161908558720)
- qualify-ci / docs-build in 0s (ID 161908561111)
- qualify-ci / release-core-floor-smoke in 0s (ID 161908562743)
✓ qualify-ci / build-core / build-core in 8m49s (ID 161908971846)
✓ qualify-ci / ace-page-group-isolation in 1m15s (ID 161914367407)
✓ qualify-ci / tutorial-tests in 1m8s (ID 161914367513)
✓ qualify-ci / lint in 6m49s (ID 161914367524)
✓ qualify-ci / perf-floors in 11m16s (ID 161914367556)
✓ qualify-ci / visual-test in 29m27s (ID 161914367642)
* qualify-ci / test (3.12) (ID 161914368638)
  * Run tests (coverage leg)
* qualify-ci / test (3.13) (ID 161914368736)
  * Run tests
* qualify-ci / test (3.14) (ID 161914368959)
  * Run tests
- qualify-ci / test-shard in 0s (ID 161914370553)
X exercise in 32s (ID 161917097783)
  X Merge the legs into one exercise observation

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
build: .github#4

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0n5wyawAAAAD3c2K8bXTwS5B6oA8cvUmQUEhYMzFFREdFMDIyMABFZGdl
build: .github#7

! Failed to restore: Cache service responded with 400
build: .github#24

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, wheel): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-prepare: .github#9

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, sdist): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / prepare: .github#10

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / build-core / build-core: .github#5

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0Ep8yawAAAABbcoamcbkNQLtN+Xeq9mNEQ0gxQUEyMDMwODEzMDUyAEVkZ2U=
qualify-ci / build-core / build-core: .github#7

! Failed to restore: Cache service responded with 400
qualify-ci / build-core / build-core: .github#25

Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0-2 Release · 52347693849
Triggered via workflow_dispatch about 1 hour ago

JOBS
✓ identity in 45s (ID 161906985086)
✓ build in 45s (ID 161907501111)
✓ exercise-legs (ubuntu-latest, wheel) in 1m1s (ID 161908030480)
X exercise-legs (macos-latest, wheel) in 15m1s (ID 161908030518)
✓ qualify-prepare in 32s (ID 161908030536)
✓ exercise-legs (ubuntu-latest, sdist) in 58s (ID 161908030537)
✓ exercise-legs (macos-latest, sdist) in 1m45s (ID 161908030548)
- stash in 0s (ID 161908033166)
✓ qualify-ci / prepare in 18s (ID 161908558720)
- qualify-ci / docs-build in 0s (ID 161908561111)
- qualify-ci / release-core-floor-smoke in 0s (ID 161908562743)
✓ qualify-ci / build-core / build-core in 8m49s (ID 161908971846)
✓ qualify-ci / ace-page-group-isolation in 1m15s (ID 161914367407)
✓ qualify-ci / tutorial-tests in 1m8s (ID 161914367513)
✓ qualify-ci / lint in 6m49s (ID 161914367524)
✓ qualify-ci / perf-floors in 11m16s (ID 161914367556)
✓ qualify-ci / visual-test in 29m27s (ID 161914367642)
* qualify-ci / test (3.12) (ID 161914368638)
  * Run tests (coverage leg)
* qualify-ci / test (3.13) (ID 161914368736)
  * Run tests
* qualify-ci / test (3.14) (ID 161914368959)
  * Run tests
- qualify-ci / test-shard in 0s (ID 161914370553)
X exercise in 32s (ID 161917097783)
  X Merge the legs into one exercise observation

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
build: .github#4

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0n5wyawAAAAD3c2K8bXTwS5B6oA8cvUmQUEhYMzFFREdFMDIyMABFZGdl
build: .github#7

! Failed to restore: Cache service responded with 400
build: .github#24

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, wheel): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-prepare: .github#9

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, sdist): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / prepare: .github#10

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / build-core / build-core: .github#5

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0Ep8yawAAAABbcoamcbkNQLtN+Xeq9mNEQ0gxQUEyMDMwODEzMDUyAEVkZ2U=
qualify-ci / build-core / build-core: .github#7

! Failed to restore: Cache service responded with 400
qualify-ci / build-core / build-core: .github#25

Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0-2 Release · 52347693849
Triggered via workflow_dispatch about 1 hour ago

JOBS
✓ identity in 45s (ID 161906985086)
✓ build in 45s (ID 161907501111)
✓ exercise-legs (ubuntu-latest, wheel) in 1m1s (ID 161908030480)
X exercise-legs (macos-latest, wheel) in 15m1s (ID 161908030518)
✓ qualify-prepare in 32s (ID 161908030536)
✓ exercise-legs (ubuntu-latest, sdist) in 58s (ID 161908030537)
✓ exercise-legs (macos-latest, sdist) in 1m45s (ID 161908030548)
- stash in 0s (ID 161908033166)
✓ qualify-ci / prepare in 18s (ID 161908558720)
- qualify-ci / docs-build in 0s (ID 161908561111)
- qualify-ci / release-core-floor-smoke in 0s (ID 161908562743)
✓ qualify-ci / build-core / build-core in 8m49s (ID 161908971846)
✓ qualify-ci / ace-page-group-isolation in 1m15s (ID 161914367407)
✓ qualify-ci / tutorial-tests in 1m8s (ID 161914367513)
✓ qualify-ci / lint in 6m49s (ID 161914367524)
✓ qualify-ci / perf-floors in 11m16s (ID 161914367556)
✓ qualify-ci / visual-test in 29m27s (ID 161914367642)
* qualify-ci / test (3.12) (ID 161914368638)
  * Run tests (coverage leg)
* qualify-ci / test (3.13) (ID 161914368736)
  * Run tests
* qualify-ci / test (3.14) (ID 161914368959)
  * Run tests
- qualify-ci / test-shard in 0s (ID 161914370553)
X exercise in 32s (ID 161917097783)
  X Merge the legs into one exercise observation

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
build: .github#4

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0n5wyawAAAAD3c2K8bXTwS5B6oA8cvUmQUEhYMzFFREdFMDIyMABFZGdl
build: .github#7

! Failed to restore: Cache service responded with 400
build: .github#24

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, wheel): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-prepare: .github#9

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, sdist): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / prepare: .github#10

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / build-core / build-core: .github#5

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0Ep8yawAAAABbcoamcbkNQLtN+Xeq9mNEQ0gxQUEyMDMwODEzMDUyAEVkZ2U=
qualify-ci / build-core / build-core: .github#7

! Failed to restore: Cache service responded with 400
qualify-ci / build-core / build-core: .github#25

Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0-2 Release · 52347693849
Triggered via workflow_dispatch about 1 hour ago

JOBS
✓ identity in 45s (ID 161906985086)
✓ build in 45s (ID 161907501111)
✓ exercise-legs (ubuntu-latest, wheel) in 1m1s (ID 161908030480)
X exercise-legs (macos-latest, wheel) in 15m1s (ID 161908030518)
✓ qualify-prepare in 32s (ID 161908030536)
✓ exercise-legs (ubuntu-latest, sdist) in 58s (ID 161908030537)
✓ exercise-legs (macos-latest, sdist) in 1m45s (ID 161908030548)
- stash in 0s (ID 161908033166)
✓ qualify-ci / prepare in 18s (ID 161908558720)
- qualify-ci / docs-build in 0s (ID 161908561111)
- qualify-ci / release-core-floor-smoke in 0s (ID 161908562743)
✓ qualify-ci / build-core / build-core in 8m49s (ID 161908971846)
✓ qualify-ci / ace-page-group-isolation in 1m15s (ID 161914367407)
✓ qualify-ci / tutorial-tests in 1m8s (ID 161914367513)
✓ qualify-ci / lint in 6m49s (ID 161914367524)
✓ qualify-ci / perf-floors in 11m16s (ID 161914367556)
✓ qualify-ci / visual-test in 29m27s (ID 161914367642)
* qualify-ci / test (3.12) (ID 161914368638)
  * Run tests (coverage leg)
* qualify-ci / test (3.13) (ID 161914368736)
  * Run tests
* qualify-ci / test (3.14) (ID 161914368959)
  * Run tests
- qualify-ci / test-shard in 0s (ID 161914370553)
X exercise in 32s (ID 161917097783)
  X Merge the legs into one exercise observation

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
build: .github#4

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0n5wyawAAAAD3c2K8bXTwS5B6oA8cvUmQUEhYMzFFREdFMDIyMABFZGdl
build: .github#7

! Failed to restore: Cache service responded with 400
build: .github#24

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, wheel): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-prepare: .github#9

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, sdist): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / prepare: .github#10

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / build-core / build-core: .github#5

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0Ep8yawAAAABbcoamcbkNQLtN+Xeq9mNEQ0gxQUEyMDMwODEzMDUyAEVkZ2U=
qualify-ci / build-core / build-core: .github#7

! Failed to restore: Cache service responded with 400
qualify-ci / build-core / build-core: .github#25

Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0-2 Release · 52347693849
Triggered via workflow_dispatch about 1 hour ago

JOBS
✓ identity in 45s (ID 161906985086)
✓ build in 45s (ID 161907501111)
✓ exercise-legs (ubuntu-latest, wheel) in 1m1s (ID 161908030480)
X exercise-legs (macos-latest, wheel) in 15m1s (ID 161908030518)
✓ qualify-prepare in 32s (ID 161908030536)
✓ exercise-legs (ubuntu-latest, sdist) in 58s (ID 161908030537)
✓ exercise-legs (macos-latest, sdist) in 1m45s (ID 161908030548)
- stash in 0s (ID 161908033166)
✓ qualify-ci / prepare in 18s (ID 161908558720)
- qualify-ci / docs-build in 0s (ID 161908561111)
- qualify-ci / release-core-floor-smoke in 0s (ID 161908562743)
✓ qualify-ci / build-core / build-core in 8m49s (ID 161908971846)
✓ qualify-ci / ace-page-group-isolation in 1m15s (ID 161914367407)
✓ qualify-ci / tutorial-tests in 1m8s (ID 161914367513)
✓ qualify-ci / lint in 6m49s (ID 161914367524)
✓ qualify-ci / perf-floors in 11m16s (ID 161914367556)
✓ qualify-ci / visual-test in 29m27s (ID 161914367642)
* qualify-ci / test (3.12) (ID 161914368638)
  * Run tests (coverage leg)
✓ qualify-ci / test (3.13) in 1h18m23s (ID 161914368736)
* qualify-ci / test (3.14) (ID 161914368959)
  * Run tests
- qualify-ci / test-shard in 0s (ID 161914370553)
X exercise in 32s (ID 161917097783)
  X Merge the legs into one exercise observation

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
build: .github#4

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0n5wyawAAAAD3c2K8bXTwS5B6oA8cvUmQUEhYMzFFREdFMDIyMABFZGdl
build: .github#7

! Failed to restore: Cache service responded with 400
build: .github#24

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, wheel): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-prepare: .github#9

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, sdist): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / prepare: .github#10

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / build-core / build-core: .github#5

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0Ep8yawAAAABbcoamcbkNQLtN+Xeq9mNEQ0gxQUEyMDMwODEzMDUyAEVkZ2U=
qualify-ci / build-core / build-core: .github#7

! Failed to restore: Cache service responded with 400
qualify-ci / build-core / build-core: .github#25

Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0-2 Release · 52347693849
Triggered via workflow_dispatch about 1 hour ago

JOBS
✓ identity in 45s (ID 161906985086)
✓ build in 45s (ID 161907501111)
✓ exercise-legs (ubuntu-latest, wheel) in 1m1s (ID 161908030480)
X exercise-legs (macos-latest, wheel) in 15m1s (ID 161908030518)
✓ qualify-prepare in 32s (ID 161908030536)
✓ exercise-legs (ubuntu-latest, sdist) in 58s (ID 161908030537)
✓ exercise-legs (macos-latest, sdist) in 1m45s (ID 161908030548)
- stash in 0s (ID 161908033166)
✓ qualify-ci / prepare in 18s (ID 161908558720)
- qualify-ci / docs-build in 0s (ID 161908561111)
- qualify-ci / release-core-floor-smoke in 0s (ID 161908562743)
✓ qualify-ci / build-core / build-core in 8m49s (ID 161908971846)
✓ qualify-ci / ace-page-group-isolation in 1m15s (ID 161914367407)
✓ qualify-ci / tutorial-tests in 1m8s (ID 161914367513)
✓ qualify-ci / lint in 6m49s (ID 161914367524)
✓ qualify-ci / perf-floors in 11m16s (ID 161914367556)
✓ qualify-ci / visual-test in 29m27s (ID 161914367642)
* qualify-ci / test (3.12) (ID 161914368638)
  * Run tests (coverage leg)
✓ qualify-ci / test (3.13) in 1h18m23s (ID 161914368736)
* qualify-ci / test (3.14) (ID 161914368959)
  * Run tests
- qualify-ci / test-shard in 0s (ID 161914370553)
X exercise in 32s (ID 161917097783)
  X Merge the legs into one exercise observation

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
build: .github#4

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0n5wyawAAAAD3c2K8bXTwS5B6oA8cvUmQUEhYMzFFREdFMDIyMABFZGdl
build: .github#7

! Failed to restore: Cache service responded with 400
build: .github#24

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, wheel): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-prepare: .github#9

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, sdist): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / prepare: .github#10

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / build-core / build-core: .github#5

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0Ep8yawAAAABbcoamcbkNQLtN+Xeq9mNEQ0gxQUEyMDMwODEzMDUyAEVkZ2U=
qualify-ci / build-core / build-core: .github#7

! Failed to restore: Cache service responded with 400
qualify-ci / build-core / build-core: .github#25

Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0-2 Release · 52347693849
Triggered via workflow_dispatch about 1 hour ago

JOBS
✓ identity in 45s (ID 161906985086)
✓ build in 45s (ID 161907501111)
✓ exercise-legs (ubuntu-latest, wheel) in 1m1s (ID 161908030480)
X exercise-legs (macos-latest, wheel) in 15m1s (ID 161908030518)
✓ qualify-prepare in 32s (ID 161908030536)
✓ exercise-legs (ubuntu-latest, sdist) in 58s (ID 161908030537)
✓ exercise-legs (macos-latest, sdist) in 1m45s (ID 161908030548)
- stash in 0s (ID 161908033166)
✓ qualify-ci / prepare in 18s (ID 161908558720)
- qualify-ci / docs-build in 0s (ID 161908561111)
- qualify-ci / release-core-floor-smoke in 0s (ID 161908562743)
✓ qualify-ci / build-core / build-core in 8m49s (ID 161908971846)
✓ qualify-ci / ace-page-group-isolation in 1m15s (ID 161914367407)
✓ qualify-ci / tutorial-tests in 1m8s (ID 161914367513)
✓ qualify-ci / lint in 6m49s (ID 161914367524)
✓ qualify-ci / perf-floors in 11m16s (ID 161914367556)
✓ qualify-ci / visual-test in 29m27s (ID 161914367642)
* qualify-ci / test (3.12) (ID 161914368638)
  * Run tests (coverage leg)
✓ qualify-ci / test (3.13) in 1h18m23s (ID 161914368736)
* qualify-ci / test (3.14) (ID 161914368959)
  * Run tests
- qualify-ci / test-shard in 0s (ID 161914370553)
X exercise in 32s (ID 161917097783)
  X Merge the legs into one exercise observation

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
build: .github#4

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0n5wyawAAAAD3c2K8bXTwS5B6oA8cvUmQUEhYMzFFREdFMDIyMABFZGdl
build: .github#7

! Failed to restore: Cache service responded with 400
build: .github#24

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, wheel): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-prepare: .github#9

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, sdist): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / prepare: .github#10

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / build-core / build-core: .github#5

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0Ep8yawAAAABbcoamcbkNQLtN+Xeq9mNEQ0gxQUEyMDMwODEzMDUyAEVkZ2U=
qualify-ci / build-core / build-core: .github#7

! Failed to restore: Cache service responded with 400
qualify-ci / build-core / build-core: .github#25

Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0-2 Release · 52347693849
Triggered via workflow_dispatch about 1 hour ago

JOBS
✓ identity in 45s (ID 161906985086)
✓ build in 45s (ID 161907501111)
✓ exercise-legs (ubuntu-latest, wheel) in 1m1s (ID 161908030480)
X exercise-legs (macos-latest, wheel) in 15m1s (ID 161908030518)
✓ qualify-prepare in 32s (ID 161908030536)
✓ exercise-legs (ubuntu-latest, sdist) in 58s (ID 161908030537)
✓ exercise-legs (macos-latest, sdist) in 1m45s (ID 161908030548)
- stash in 0s (ID 161908033166)
✓ qualify-ci / prepare in 18s (ID 161908558720)
- qualify-ci / docs-build in 0s (ID 161908561111)
- qualify-ci / release-core-floor-smoke in 0s (ID 161908562743)
✓ qualify-ci / build-core / build-core in 8m49s (ID 161908971846)
✓ qualify-ci / ace-page-group-isolation in 1m15s (ID 161914367407)
✓ qualify-ci / tutorial-tests in 1m8s (ID 161914367513)
✓ qualify-ci / lint in 6m49s (ID 161914367524)
✓ qualify-ci / perf-floors in 11m16s (ID 161914367556)
✓ qualify-ci / visual-test in 29m27s (ID 161914367642)
* qualify-ci / test (3.12) (ID 161914368638)
  * Run tests (coverage leg)
✓ qualify-ci / test (3.13) in 1h18m23s (ID 161914368736)
* qualify-ci / test (3.14) (ID 161914368959)
  * Run tests
- qualify-ci / test-shard in 0s (ID 161914370553)
X exercise in 32s (ID 161917097783)
  X Merge the legs into one exercise observation

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
build: .github#4

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0n5wyawAAAAD3c2K8bXTwS5B6oA8cvUmQUEhYMzFFREdFMDIyMABFZGdl
build: .github#7

! Failed to restore: Cache service responded with 400
build: .github#24

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, wheel): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-prepare: .github#9

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, sdist): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / prepare: .github#10

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / build-core / build-core: .github#5

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0Ep8yawAAAABbcoamcbkNQLtN+Xeq9mNEQ0gxQUEyMDMwODEzMDUyAEVkZ2U=
qualify-ci / build-core / build-core: .github#7

! Failed to restore: Cache service responded with 400
qualify-ci / build-core / build-core: .github#25

Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0-2 Release · 52347693849
Triggered via workflow_dispatch about 1 hour ago

JOBS
✓ identity in 45s (ID 161906985086)
✓ build in 45s (ID 161907501111)
✓ exercise-legs (ubuntu-latest, wheel) in 1m1s (ID 161908030480)
X exercise-legs (macos-latest, wheel) in 15m1s (ID 161908030518)
✓ qualify-prepare in 32s (ID 161908030536)
✓ exercise-legs (ubuntu-latest, sdist) in 58s (ID 161908030537)
✓ exercise-legs (macos-latest, sdist) in 1m45s (ID 161908030548)
- stash in 0s (ID 161908033166)
✓ qualify-ci / prepare in 18s (ID 161908558720)
- qualify-ci / docs-build in 0s (ID 161908561111)
- qualify-ci / release-core-floor-smoke in 0s (ID 161908562743)
✓ qualify-ci / build-core / build-core in 8m49s (ID 161908971846)
✓ qualify-ci / ace-page-group-isolation in 1m15s (ID 161914367407)
✓ qualify-ci / tutorial-tests in 1m8s (ID 161914367513)
✓ qualify-ci / lint in 6m49s (ID 161914367524)
✓ qualify-ci / perf-floors in 11m16s (ID 161914367556)
✓ qualify-ci / visual-test in 29m27s (ID 161914367642)
* qualify-ci / test (3.12) (ID 161914368638)
  * Run tests (coverage leg)
✓ qualify-ci / test (3.13) in 1h18m23s (ID 161914368736)
* qualify-ci / test (3.14) (ID 161914368959)
  * Run tests
- qualify-ci / test-shard in 0s (ID 161914370553)
X exercise in 32s (ID 161917097783)
  X Merge the legs into one exercise observation

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
build: .github#4

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0n5wyawAAAAD3c2K8bXTwS5B6oA8cvUmQUEhYMzFFREdFMDIyMABFZGdl
build: .github#7

! Failed to restore: Cache service responded with 400
build: .github#24

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, wheel): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-prepare: .github#9

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, sdist): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / prepare: .github#10

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / build-core / build-core: .github#5

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0Ep8yawAAAABbcoamcbkNQLtN+Xeq9mNEQ0gxQUEyMDMwODEzMDUyAEVkZ2U=
qualify-ci / build-core / build-core: .github#7

! Failed to restore: Cache service responded with 400
qualify-ci / build-core / build-core: .github#25

Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0-2 Release · 52347693849
Triggered via workflow_dispatch about 1 hour ago

JOBS
✓ identity in 45s (ID 161906985086)
✓ build in 45s (ID 161907501111)
✓ exercise-legs (ubuntu-latest, wheel) in 1m1s (ID 161908030480)
X exercise-legs (macos-latest, wheel) in 15m1s (ID 161908030518)
✓ qualify-prepare in 32s (ID 161908030536)
✓ exercise-legs (ubuntu-latest, sdist) in 58s (ID 161908030537)
✓ exercise-legs (macos-latest, sdist) in 1m45s (ID 161908030548)
- stash in 0s (ID 161908033166)
✓ qualify-ci / prepare in 18s (ID 161908558720)
- qualify-ci / docs-build in 0s (ID 161908561111)
- qualify-ci / release-core-floor-smoke in 0s (ID 161908562743)
✓ qualify-ci / build-core / build-core in 8m49s (ID 161908971846)
✓ qualify-ci / ace-page-group-isolation in 1m15s (ID 161914367407)
✓ qualify-ci / tutorial-tests in 1m8s (ID 161914367513)
✓ qualify-ci / lint in 6m49s (ID 161914367524)
✓ qualify-ci / perf-floors in 11m16s (ID 161914367556)
✓ qualify-ci / visual-test in 29m27s (ID 161914367642)
* qualify-ci / test (3.12) (ID 161914368638)
  * Run tests (coverage leg)
✓ qualify-ci / test (3.13) in 1h18m23s (ID 161914368736)
* qualify-ci / test (3.14) (ID 161914368959)
  * Run tests
- qualify-ci / test-shard in 0s (ID 161914370553)
X exercise in 32s (ID 161917097783)
  X Merge the legs into one exercise observation

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
build: .github#4

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0n5wyawAAAAD3c2K8bXTwS5B6oA8cvUmQUEhYMzFFREdFMDIyMABFZGdl
build: .github#7

! Failed to restore: Cache service responded with 400
build: .github#24

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, wheel): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-prepare: .github#9

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, sdist): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / prepare: .github#10

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / build-core / build-core: .github#5

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0Ep8yawAAAABbcoamcbkNQLtN+Xeq9mNEQ0gxQUEyMDMwODEzMDUyAEVkZ2U=
qualify-ci / build-core / build-core: .github#7

! Failed to restore: Cache service responded with 400
qualify-ci / build-core / build-core: .github#25

Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0-2 Release · 52347693849
Triggered via workflow_dispatch about 1 hour ago

JOBS
✓ identity in 45s (ID 161906985086)
✓ build in 45s (ID 161907501111)
✓ exercise-legs (ubuntu-latest, wheel) in 1m1s (ID 161908030480)
X exercise-legs (macos-latest, wheel) in 15m1s (ID 161908030518)
✓ qualify-prepare in 32s (ID 161908030536)
✓ exercise-legs (ubuntu-latest, sdist) in 58s (ID 161908030537)
✓ exercise-legs (macos-latest, sdist) in 1m45s (ID 161908030548)
- stash in 0s (ID 161908033166)
✓ qualify-ci / prepare in 18s (ID 161908558720)
- qualify-ci / docs-build in 0s (ID 161908561111)
- qualify-ci / release-core-floor-smoke in 0s (ID 161908562743)
✓ qualify-ci / build-core / build-core in 8m49s (ID 161908971846)
✓ qualify-ci / ace-page-group-isolation in 1m15s (ID 161914367407)
✓ qualify-ci / tutorial-tests in 1m8s (ID 161914367513)
✓ qualify-ci / lint in 6m49s (ID 161914367524)
✓ qualify-ci / perf-floors in 11m16s (ID 161914367556)
✓ qualify-ci / visual-test in 29m27s (ID 161914367642)
* qualify-ci / test (3.12) (ID 161914368638)
  * Run tests (coverage leg)
✓ qualify-ci / test (3.13) in 1h18m23s (ID 161914368736)
* qualify-ci / test (3.14) (ID 161914368959)
  * Run tests
- qualify-ci / test-shard in 0s (ID 161914370553)
X exercise in 32s (ID 161917097783)
  X Merge the legs into one exercise observation

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
build: .github#4

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0n5wyawAAAAD3c2K8bXTwS5B6oA8cvUmQUEhYMzFFREdFMDIyMABFZGdl
build: .github#7

! Failed to restore: Cache service responded with 400
build: .github#24

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, wheel): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-prepare: .github#9

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, sdist): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / prepare: .github#10

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / build-core / build-core: .github#5

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0Ep8yawAAAABbcoamcbkNQLtN+Xeq9mNEQ0gxQUEyMDMwODEzMDUyAEVkZ2U=
qualify-ci / build-core / build-core: .github#7

! Failed to restore: Cache service responded with 400
qualify-ci / build-core / build-core: .github#25

Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0-2 Release · 52347693849
Triggered via workflow_dispatch about 1 hour ago

JOBS
✓ identity in 45s (ID 161906985086)
✓ build in 45s (ID 161907501111)
✓ exercise-legs (ubuntu-latest, wheel) in 1m1s (ID 161908030480)
X exercise-legs (macos-latest, wheel) in 15m1s (ID 161908030518)
✓ qualify-prepare in 32s (ID 161908030536)
✓ exercise-legs (ubuntu-latest, sdist) in 58s (ID 161908030537)
✓ exercise-legs (macos-latest, sdist) in 1m45s (ID 161908030548)
- stash in 0s (ID 161908033166)
✓ qualify-ci / prepare in 18s (ID 161908558720)
- qualify-ci / docs-build in 0s (ID 161908561111)
- qualify-ci / release-core-floor-smoke in 0s (ID 161908562743)
✓ qualify-ci / build-core / build-core in 8m49s (ID 161908971846)
✓ qualify-ci / ace-page-group-isolation in 1m15s (ID 161914367407)
✓ qualify-ci / tutorial-tests in 1m8s (ID 161914367513)
✓ qualify-ci / lint in 6m49s (ID 161914367524)
✓ qualify-ci / perf-floors in 11m16s (ID 161914367556)
✓ qualify-ci / visual-test in 29m27s (ID 161914367642)
* qualify-ci / test (3.12) (ID 161914368638)
  * Run tests (coverage leg)
✓ qualify-ci / test (3.13) in 1h18m23s (ID 161914368736)
* qualify-ci / test (3.14) (ID 161914368959)
  * Run tests
- qualify-ci / test-shard in 0s (ID 161914370553)
X exercise in 32s (ID 161917097783)
  X Merge the legs into one exercise observation

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
build: .github#4

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0n5wyawAAAAD3c2K8bXTwS5B6oA8cvUmQUEhYMzFFREdFMDIyMABFZGdl
build: .github#7

! Failed to restore: Cache service responded with 400
build: .github#24

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, wheel): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-prepare: .github#9

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, sdist): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / prepare: .github#10

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / build-core / build-core: .github#5

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0Ep8yawAAAABbcoamcbkNQLtN+Xeq9mNEQ0gxQUEyMDMwODEzMDUyAEVkZ2U=
qualify-ci / build-core / build-core: .github#7

! Failed to restore: Cache service responded with 400
qualify-ci / build-core / build-core: .github#25

Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0-2 Release · 52347693849
Triggered via workflow_dispatch about 1 hour ago

JOBS
✓ identity in 45s (ID 161906985086)
✓ build in 45s (ID 161907501111)
✓ exercise-legs (ubuntu-latest, wheel) in 1m1s (ID 161908030480)
X exercise-legs (macos-latest, wheel) in 15m1s (ID 161908030518)
✓ qualify-prepare in 32s (ID 161908030536)
✓ exercise-legs (ubuntu-latest, sdist) in 58s (ID 161908030537)
✓ exercise-legs (macos-latest, sdist) in 1m45s (ID 161908030548)
- stash in 0s (ID 161908033166)
✓ qualify-ci / prepare in 18s (ID 161908558720)
- qualify-ci / docs-build in 0s (ID 161908561111)
- qualify-ci / release-core-floor-smoke in 0s (ID 161908562743)
✓ qualify-ci / build-core / build-core in 8m49s (ID 161908971846)
✓ qualify-ci / ace-page-group-isolation in 1m15s (ID 161914367407)
✓ qualify-ci / tutorial-tests in 1m8s (ID 161914367513)
✓ qualify-ci / lint in 6m49s (ID 161914367524)
✓ qualify-ci / perf-floors in 11m16s (ID 161914367556)
✓ qualify-ci / visual-test in 29m27s (ID 161914367642)
* qualify-ci / test (3.12) (ID 161914368638)
  * Run tests (coverage leg)
✓ qualify-ci / test (3.13) in 1h18m23s (ID 161914368736)
* qualify-ci / test (3.14) (ID 161914368959)
  * Run tests
- qualify-ci / test-shard in 0s (ID 161914370553)
X exercise in 32s (ID 161917097783)
  X Merge the legs into one exercise observation

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
build: .github#4

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0n5wyawAAAAD3c2K8bXTwS5B6oA8cvUmQUEhYMzFFREdFMDIyMABFZGdl
build: .github#7

! Failed to restore: Cache service responded with 400
build: .github#24

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, wheel): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-prepare: .github#9

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, sdist): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / prepare: .github#10

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / build-core / build-core: .github#5

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0Ep8yawAAAABbcoamcbkNQLtN+Xeq9mNEQ0gxQUEyMDMwODEzMDUyAEVkZ2U=
qualify-ci / build-core / build-core: .github#7

! Failed to restore: Cache service responded with 400
qualify-ci / build-core / build-core: .github#25

Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0-2 Release · 52347693849
Triggered via workflow_dispatch about 1 hour ago

JOBS
✓ identity in 45s (ID 161906985086)
✓ build in 45s (ID 161907501111)
✓ exercise-legs (ubuntu-latest, wheel) in 1m1s (ID 161908030480)
X exercise-legs (macos-latest, wheel) in 15m1s (ID 161908030518)
✓ qualify-prepare in 32s (ID 161908030536)
✓ exercise-legs (ubuntu-latest, sdist) in 58s (ID 161908030537)
✓ exercise-legs (macos-latest, sdist) in 1m45s (ID 161908030548)
- stash in 0s (ID 161908033166)
✓ qualify-ci / prepare in 18s (ID 161908558720)
- qualify-ci / docs-build in 0s (ID 161908561111)
- qualify-ci / release-core-floor-smoke in 0s (ID 161908562743)
✓ qualify-ci / build-core / build-core in 8m49s (ID 161908971846)
✓ qualify-ci / ace-page-group-isolation in 1m15s (ID 161914367407)
✓ qualify-ci / tutorial-tests in 1m8s (ID 161914367513)
✓ qualify-ci / lint in 6m49s (ID 161914367524)
✓ qualify-ci / perf-floors in 11m16s (ID 161914367556)
✓ qualify-ci / visual-test in 29m27s (ID 161914367642)
* qualify-ci / test (3.12) (ID 161914368638)
  * Run tests (coverage leg)
✓ qualify-ci / test (3.13) in 1h18m23s (ID 161914368736)
* qualify-ci / test (3.14) (ID 161914368959)
  * Run tests
- qualify-ci / test-shard in 0s (ID 161914370553)
X exercise in 32s (ID 161917097783)
  X Merge the legs into one exercise observation

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
build: .github#4

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0n5wyawAAAAD3c2K8bXTwS5B6oA8cvUmQUEhYMzFFREdFMDIyMABFZGdl
build: .github#7

! Failed to restore: Cache service responded with 400
build: .github#24

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, wheel): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-prepare: .github#9

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, sdist): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / prepare: .github#10

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / build-core / build-core: .github#5

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0Ep8yawAAAABbcoamcbkNQLtN+Xeq9mNEQ0gxQUEyMDMwODEzMDUyAEVkZ2U=
qualify-ci / build-core / build-core: .github#7

! Failed to restore: Cache service responded with 400
qualify-ci / build-core / build-core: .github#25

Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0-2 Release · 52347693849
Triggered via workflow_dispatch about 1 hour ago

JOBS
✓ identity in 45s (ID 161906985086)
✓ build in 45s (ID 161907501111)
✓ exercise-legs (ubuntu-latest, wheel) in 1m1s (ID 161908030480)
X exercise-legs (macos-latest, wheel) in 15m1s (ID 161908030518)
✓ qualify-prepare in 32s (ID 161908030536)
✓ exercise-legs (ubuntu-latest, sdist) in 58s (ID 161908030537)
✓ exercise-legs (macos-latest, sdist) in 1m45s (ID 161908030548)
- stash in 0s (ID 161908033166)
✓ qualify-ci / prepare in 18s (ID 161908558720)
- qualify-ci / docs-build in 0s (ID 161908561111)
- qualify-ci / release-core-floor-smoke in 0s (ID 161908562743)
✓ qualify-ci / build-core / build-core in 8m49s (ID 161908971846)
✓ qualify-ci / ace-page-group-isolation in 1m15s (ID 161914367407)
✓ qualify-ci / tutorial-tests in 1m8s (ID 161914367513)
✓ qualify-ci / lint in 6m49s (ID 161914367524)
✓ qualify-ci / perf-floors in 11m16s (ID 161914367556)
✓ qualify-ci / visual-test in 29m27s (ID 161914367642)
* qualify-ci / test (3.12) (ID 161914368638)
  * Run tests (coverage leg)
✓ qualify-ci / test (3.13) in 1h18m23s (ID 161914368736)
X qualify-ci / test (3.14) in 1h28m59s (ID 161914368959)
  X Run tests
- qualify-ci / test-shard in 0s (ID 161914370553)
X exercise in 32s (ID 161917097783)
  X Merge the legs into one exercise observation

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
build: .github#4

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0n5wyawAAAAD3c2K8bXTwS5B6oA8cvUmQUEhYMzFFREdFMDIyMABFZGdl
build: .github#7

! Failed to restore: Cache service responded with 400
build: .github#24

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, wheel): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-prepare: .github#9

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, sdist): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / prepare: .github#10

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / build-core / build-core: .github#5

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0Ep8yawAAAABbcoamcbkNQLtN+Xeq9mNEQ0gxQUEyMDMwODEzMDUyAEVkZ2U=
qualify-ci / build-core / build-core: .github#7

! Failed to restore: Cache service responded with 400
qualify-ci / build-core / build-core: .github#25

Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0-2 Release · 52347693849
Triggered via workflow_dispatch about 1 hour ago

JOBS
✓ identity in 45s (ID 161906985086)
✓ build in 45s (ID 161907501111)
✓ exercise-legs (ubuntu-latest, wheel) in 1m1s (ID 161908030480)
X exercise-legs (macos-latest, wheel) in 15m1s (ID 161908030518)
✓ qualify-prepare in 32s (ID 161908030536)
✓ exercise-legs (ubuntu-latest, sdist) in 58s (ID 161908030537)
✓ exercise-legs (macos-latest, sdist) in 1m45s (ID 161908030548)
- stash in 0s (ID 161908033166)
✓ qualify-ci / prepare in 18s (ID 161908558720)
- qualify-ci / docs-build in 0s (ID 161908561111)
- qualify-ci / release-core-floor-smoke in 0s (ID 161908562743)
✓ qualify-ci / build-core / build-core in 8m49s (ID 161908971846)
✓ qualify-ci / ace-page-group-isolation in 1m15s (ID 161914367407)
✓ qualify-ci / tutorial-tests in 1m8s (ID 161914367513)
✓ qualify-ci / lint in 6m49s (ID 161914367524)
✓ qualify-ci / perf-floors in 11m16s (ID 161914367556)
✓ qualify-ci / visual-test in 29m27s (ID 161914367642)
* qualify-ci / test (3.12) (ID 161914368638)
  * Run tests (coverage leg)
✓ qualify-ci / test (3.13) in 1h18m23s (ID 161914368736)
X qualify-ci / test (3.14) in 1h28m59s (ID 161914368959)
  X Run tests
- qualify-ci / test-shard in 0s (ID 161914370553)
X exercise in 32s (ID 161917097783)
  X Merge the legs into one exercise observation

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
build: .github#4

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0n5wyawAAAAD3c2K8bXTwS5B6oA8cvUmQUEhYMzFFREdFMDIyMABFZGdl
build: .github#7

! Failed to restore: Cache service responded with 400
build: .github#24

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, wheel): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-prepare: .github#9

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, sdist): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / prepare: .github#10

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / build-core / build-core: .github#5

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0Ep8yawAAAABbcoamcbkNQLtN+Xeq9mNEQ0gxQUEyMDMwODEzMDUyAEVkZ2U=
qualify-ci / build-core / build-core: .github#7

! Failed to restore: Cache service responded with 400
qualify-ci / build-core / build-core: .github#25

Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0-2 Release · 52347693849
Triggered via workflow_dispatch about 1 hour ago

JOBS
✓ identity in 45s (ID 161906985086)
✓ build in 45s (ID 161907501111)
✓ exercise-legs (ubuntu-latest, wheel) in 1m1s (ID 161908030480)
X exercise-legs (macos-latest, wheel) in 15m1s (ID 161908030518)
✓ qualify-prepare in 32s (ID 161908030536)
✓ exercise-legs (ubuntu-latest, sdist) in 58s (ID 161908030537)
✓ exercise-legs (macos-latest, sdist) in 1m45s (ID 161908030548)
- stash in 0s (ID 161908033166)
✓ qualify-ci / prepare in 18s (ID 161908558720)
- qualify-ci / docs-build in 0s (ID 161908561111)
- qualify-ci / release-core-floor-smoke in 0s (ID 161908562743)
✓ qualify-ci / build-core / build-core in 8m49s (ID 161908971846)
✓ qualify-ci / ace-page-group-isolation in 1m15s (ID 161914367407)
✓ qualify-ci / tutorial-tests in 1m8s (ID 161914367513)
✓ qualify-ci / lint in 6m49s (ID 161914367524)
✓ qualify-ci / perf-floors in 11m16s (ID 161914367556)
✓ qualify-ci / visual-test in 29m27s (ID 161914367642)
* qualify-ci / test (3.12) (ID 161914368638)
  * Run tests (coverage leg)
✓ qualify-ci / test (3.13) in 1h18m23s (ID 161914368736)
X qualify-ci / test (3.14) in 1h28m59s (ID 161914368959)
  X Run tests
- qualify-ci / test-shard in 0s (ID 161914370553)
X exercise in 32s (ID 161917097783)
  X Merge the legs into one exercise observation

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
build: .github#4

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0n5wyawAAAAD3c2K8bXTwS5B6oA8cvUmQUEhYMzFFREdFMDIyMABFZGdl
build: .github#7

! Failed to restore: Cache service responded with 400
build: .github#24

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, wheel): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-prepare: .github#9

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, sdist): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / prepare: .github#10

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / build-core / build-core: .github#5

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0Ep8yawAAAABbcoamcbkNQLtN+Xeq9mNEQ0gxQUEyMDMwODEzMDUyAEVkZ2U=
qualify-ci / build-core / build-core: .github#7

! Failed to restore: Cache service responded with 400
qualify-ci / build-core / build-core: .github#25

Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0-2 Release · 52347693849
Triggered via workflow_dispatch about 1 hour ago

JOBS
✓ identity in 45s (ID 161906985086)
✓ build in 45s (ID 161907501111)
✓ exercise-legs (ubuntu-latest, wheel) in 1m1s (ID 161908030480)
X exercise-legs (macos-latest, wheel) in 15m1s (ID 161908030518)
✓ qualify-prepare in 32s (ID 161908030536)
✓ exercise-legs (ubuntu-latest, sdist) in 58s (ID 161908030537)
✓ exercise-legs (macos-latest, sdist) in 1m45s (ID 161908030548)
- stash in 0s (ID 161908033166)
✓ qualify-ci / prepare in 18s (ID 161908558720)
- qualify-ci / docs-build in 0s (ID 161908561111)
- qualify-ci / release-core-floor-smoke in 0s (ID 161908562743)
✓ qualify-ci / build-core / build-core in 8m49s (ID 161908971846)
✓ qualify-ci / ace-page-group-isolation in 1m15s (ID 161914367407)
✓ qualify-ci / tutorial-tests in 1m8s (ID 161914367513)
✓ qualify-ci / lint in 6m49s (ID 161914367524)
✓ qualify-ci / perf-floors in 11m16s (ID 161914367556)
✓ qualify-ci / visual-test in 29m27s (ID 161914367642)
* qualify-ci / test (3.12) (ID 161914368638)
  * Run tests (coverage leg)
✓ qualify-ci / test (3.13) in 1h18m23s (ID 161914368736)
X qualify-ci / test (3.14) in 1h28m59s (ID 161914368959)
  X Run tests
- qualify-ci / test-shard in 0s (ID 161914370553)
X exercise in 32s (ID 161917097783)
  X Merge the legs into one exercise observation

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
build: .github#4

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0n5wyawAAAAD3c2K8bXTwS5B6oA8cvUmQUEhYMzFFREdFMDIyMABFZGdl
build: .github#7

! Failed to restore: Cache service responded with 400
build: .github#24

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, wheel): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-prepare: .github#9

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, sdist): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / prepare: .github#10

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / build-core / build-core: .github#5

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0Ep8yawAAAABbcoamcbkNQLtN+Xeq9mNEQ0gxQUEyMDMwODEzMDUyAEVkZ2U=
qualify-ci / build-core / build-core: .github#7

! Failed to restore: Cache service responded with 400
qualify-ci / build-core / build-core: .github#25

Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0-2 Release · 52347693849
Triggered via workflow_dispatch about 1 hour ago

JOBS
✓ identity in 45s (ID 161906985086)
✓ build in 45s (ID 161907501111)
✓ exercise-legs (ubuntu-latest, wheel) in 1m1s (ID 161908030480)
X exercise-legs (macos-latest, wheel) in 15m1s (ID 161908030518)
✓ qualify-prepare in 32s (ID 161908030536)
✓ exercise-legs (ubuntu-latest, sdist) in 58s (ID 161908030537)
✓ exercise-legs (macos-latest, sdist) in 1m45s (ID 161908030548)
- stash in 0s (ID 161908033166)
✓ qualify-ci / prepare in 18s (ID 161908558720)
- qualify-ci / docs-build in 0s (ID 161908561111)
- qualify-ci / release-core-floor-smoke in 0s (ID 161908562743)
✓ qualify-ci / build-core / build-core in 8m49s (ID 161908971846)
✓ qualify-ci / ace-page-group-isolation in 1m15s (ID 161914367407)
✓ qualify-ci / tutorial-tests in 1m8s (ID 161914367513)
✓ qualify-ci / lint in 6m49s (ID 161914367524)
✓ qualify-ci / perf-floors in 11m16s (ID 161914367556)
✓ qualify-ci / visual-test in 29m27s (ID 161914367642)
✓ qualify-ci / test (3.12) in 1h32m25s (ID 161914368638)
✓ qualify-ci / test (3.13) in 1h18m23s (ID 161914368736)
X qualify-ci / test (3.14) in 1h28m59s (ID 161914368959)
  X Run tests
- qualify-ci / test-shard in 0s (ID 161914370553)
X exercise in 32s (ID 161917097783)
  X Merge the legs into one exercise observation
* qualify (ID 161970146003)
  * Evaluate the qualification evidence

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
build: .github#4

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0n5wyawAAAAD3c2K8bXTwS5B6oA8cvUmQUEhYMzFFREdFMDIyMABFZGdl
build: .github#7

! Failed to restore: Cache service responded with 400
build: .github#24

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, wheel): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-prepare: .github#9

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, sdist): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / prepare: .github#10

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / build-core / build-core: .github#5

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0Ep8yawAAAABbcoamcbkNQLtN+Xeq9mNEQ0gxQUEyMDMwODEzMDUyAEVkZ2U=
qualify-ci / build-core / build-core: .github#7

! Failed to restore: Cache service responded with 400
qualify-ci / build-core / build-core: .github#25

X release/v0.20.0-2 Release · 52347693849
Triggered via workflow_dispatch about 1 hour ago

JOBS
✓ identity in 45s (ID 161906985086)
✓ build in 45s (ID 161907501111)
✓ exercise-legs (ubuntu-latest, wheel) in 1m1s (ID 161908030480)
X exercise-legs (macos-latest, wheel) in 15m1s (ID 161908030518)
✓ qualify-prepare in 32s (ID 161908030536)
✓ exercise-legs (ubuntu-latest, sdist) in 58s (ID 161908030537)
✓ exercise-legs (macos-latest, sdist) in 1m45s (ID 161908030548)
- stash in 0s (ID 161908033166)
✓ qualify-ci / prepare in 18s (ID 161908558720)
- qualify-ci / docs-build in 0s (ID 161908561111)
- qualify-ci / release-core-floor-smoke in 0s (ID 161908562743)
✓ qualify-ci / build-core / build-core in 8m49s (ID 161908971846)
✓ qualify-ci / ace-page-group-isolation in 1m15s (ID 161914367407)
✓ qualify-ci / tutorial-tests in 1m8s (ID 161914367513)
✓ qualify-ci / lint in 6m49s (ID 161914367524)
✓ qualify-ci / perf-floors in 11m16s (ID 161914367556)
✓ qualify-ci / visual-test in 29m27s (ID 161914367642)
✓ qualify-ci / test (3.12) in 1h32m25s (ID 161914368638)
✓ qualify-ci / test (3.13) in 1h18m23s (ID 161914368736)
X qualify-ci / test (3.14) in 1h28m59s (ID 161914368959)
  X Run tests
- qualify-ci / test-shard in 0s (ID 161914370553)
X exercise in 32s (ID 161917097783)
  X Merge the legs into one exercise observation
X qualify in 34s (ID 161970146003)
  X Fail the verdict when qualification is red
X publish in 31s (ID 161970571404)
  X Run the promotion predicate for this candidate
- confirm-install in 0s (ID 161970953975)
- confirm in 0s (ID 161970955727)

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
identity: .github#7

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
build: .github#4

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0n5wyawAAAAD3c2K8bXTwS5B6oA8cvUmQUEhYMzFFREdFMDIyMABFZGdl
build: .github#7

! Failed to restore: Cache service responded with 400
build: .github#24

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, wheel): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-prepare: .github#9

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
exercise-legs (ubuntu-latest, sdist): .github#2

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / prepare: .github#10

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify-ci / build-core / build-core: .github#5

! Failed to save: <h2>Our services aren't available right now</h2><p>We're working to restore all services as soon as possible. Please check back soon.</p>0Ep8yawAAAABbcoamcbkNQLtN+Xeq9mNEQ0gxQUEyMDMwODEzMDUyAEVkZ2U=
qualify-ci / build-core / build-core: .github#7

! Failed to restore: Cache service responded with 400
qualify-ci / build-core / build-core: .github#25

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify: .github#12

X Process completed with exit code 1.
qualify: .github#35

X QUALIFY_RED(test (3.14):tests)
qualify: .github#34

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
publish: .github#3

X Process completed with exit code 1.
publish: .github#86

X qualification: QUALIFY_RED(test (3.14):tests); exercise: required evidence missing: no exercise observation
publish: .github#85

! Failed to restore: Cache service responded with 400
publish: .github#24


