# Chat History - ace-run (sase-264.1.2--mon-0)

- **TIMESTAMP:** 2026-12-28 02:42:07 EST
- **MODEL:** codex/gpt-6.3-astra
- **AGENT:** sase-264.1.2--mon-0

## Prompt

sase monitor start --command 'gh run watch 52215736176 --repo sase-org/sase --interval 60 --compact' --reason 'Watch the single failed-jobs retry of release.yml rehearsal 52215736176 for frozen sase 0.20.0.'

## Response

sase: running unwrapped (no profile (monitor.tool_wrap is verify))
Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0 Release · 52215736176
Triggered via workflow_dispatch about 1 minute ago

JOBS
* exercise-legs (macos-latest, sdist) (ID 161525793712)
  * Run the exercise leg
✓ build in 45s (ID 161525794046)
* exercise-legs (macos-latest, wheel) (ID 161525794233)
  * Run the exercise leg
✓ qualify-prepare in 22s (ID 161525795176)
✓ exercise-legs (ubuntu-latest, sdist) in 53s (ID 161525795284)
- stash (ID 161525795384)
✓ exercise-legs (ubuntu-latest, wheel) in 1m13s (ID 161525795557)
✓ qualify-ci / prepare in 17s (ID 161525796188)
- qualify-ci / release-core-floor-smoke (ID 161525796458)
- qualify-ci / docs-build (ID 161525796530)
* qualify-ci / test (3.12) (ID 161525797481)
  * Run tests (coverage leg)
✓ qualify-ci / build-core / build-core in 10m19s (ID 161525797957)
✓ qualify-ci / lint in 5m6s (ID 161525798063)
- qualify-ci / test-shard (ID 161525798119)
✓ qualify-ci / tutorial-tests in 50s (ID 161525798202)
✓ qualify-ci / perf-floors in 10m29s (ID 161525798784)
✓ qualify-ci / visual-test in 33m45s (ID 161525798965)
✓ qualify-ci / test (3.14) in 1h7m13s (ID 161525798966)
✓ qualify-ci / ace-page-group-isolation in 1m45s (ID 161525799049)
✓ qualify-ci / test (3.13) in 1h23m40s (ID 161525799172)
✓ identity in 1m7s (ID 161525837126)
Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0 Release · 52215736176
Triggered via workflow_dispatch about 2 minutes ago

JOBS
✓ exercise-legs (macos-latest, sdist) in 2m24s (ID 161525793712)
✓ build in 45s (ID 161525794046)
✓ exercise-legs (macos-latest, wheel) in 2m4s (ID 161525794233)
✓ qualify-prepare in 22s (ID 161525795176)
✓ exercise-legs (ubuntu-latest, sdist) in 53s (ID 161525795284)
- stash (ID 161525795384)
✓ exercise-legs (ubuntu-latest, wheel) in 1m13s (ID 161525795557)
✓ qualify-ci / prepare in 17s (ID 161525796188)
- qualify-ci / release-core-floor-smoke (ID 161525796458)
- qualify-ci / docs-build (ID 161525796530)
* qualify-ci / test (3.12) (ID 161525797481)
  * Run tests (coverage leg)
✓ qualify-ci / build-core / build-core in 10m19s (ID 161525797957)
✓ qualify-ci / lint in 5m6s (ID 161525798063)
- qualify-ci / test-shard (ID 161525798119)
✓ qualify-ci / tutorial-tests in 50s (ID 161525798202)
✓ qualify-ci / perf-floors in 10m29s (ID 161525798784)
✓ qualify-ci / visual-test in 33m45s (ID 161525798965)
✓ qualify-ci / test (3.14) in 1h7m13s (ID 161525798966)
✓ qualify-ci / ace-page-group-isolation in 1m45s (ID 161525799049)
✓ qualify-ci / test (3.13) in 1h23m40s (ID 161525799172)
✓ identity in 1m7s (ID 161525837126)
* exercise (ID 161526808108)
Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0 Release · 52215736176
Triggered via workflow_dispatch about 3 minutes ago

JOBS
✓ exercise-legs (macos-latest, sdist) in 2m24s (ID 161525793712)
✓ build in 45s (ID 161525794046)
✓ exercise-legs (macos-latest, wheel) in 2m4s (ID 161525794233)
✓ qualify-prepare in 22s (ID 161525795176)
✓ exercise-legs (ubuntu-latest, sdist) in 53s (ID 161525795284)
- stash (ID 161525795384)
✓ exercise-legs (ubuntu-latest, wheel) in 1m13s (ID 161525795557)
✓ qualify-ci / prepare in 17s (ID 161525796188)
- qualify-ci / release-core-floor-smoke (ID 161525796458)
- qualify-ci / docs-build (ID 161525796530)
* qualify-ci / test (3.12) (ID 161525797481)
  * Run tests (coverage leg)
✓ qualify-ci / build-core / build-core in 10m19s (ID 161525797957)
✓ qualify-ci / lint in 5m6s (ID 161525798063)
- qualify-ci / test-shard (ID 161525798119)
✓ qualify-ci / tutorial-tests in 50s (ID 161525798202)
✓ qualify-ci / perf-floors in 10m29s (ID 161525798784)
✓ qualify-ci / visual-test in 33m45s (ID 161525798965)
✓ qualify-ci / test (3.14) in 1h7m13s (ID 161525798966)
✓ qualify-ci / ace-page-group-isolation in 1m45s (ID 161525799049)
✓ qualify-ci / test (3.13) in 1h23m40s (ID 161525799172)
✓ identity in 1m7s (ID 161525837126)
✓ exercise in 28s (ID 161526808108)
Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0 Release · 52215736176
Triggered via workflow_dispatch about 4 minutes ago

JOBS
✓ exercise-legs (macos-latest, sdist) in 2m24s (ID 161525793712)
✓ build in 45s (ID 161525794046)
✓ exercise-legs (macos-latest, wheel) in 2m4s (ID 161525794233)
✓ qualify-prepare in 22s (ID 161525795176)
✓ exercise-legs (ubuntu-latest, sdist) in 53s (ID 161525795284)
- stash (ID 161525795384)
✓ exercise-legs (ubuntu-latest, wheel) in 1m13s (ID 161525795557)
✓ qualify-ci / prepare in 17s (ID 161525796188)
- qualify-ci / release-core-floor-smoke (ID 161525796458)
- qualify-ci / docs-build (ID 161525796530)
* qualify-ci / test (3.12) (ID 161525797481)
  * Run tests (coverage leg)
✓ qualify-ci / build-core / build-core in 10m19s (ID 161525797957)
✓ qualify-ci / lint in 5m6s (ID 161525798063)
- qualify-ci / test-shard (ID 161525798119)
✓ qualify-ci / tutorial-tests in 50s (ID 161525798202)
✓ qualify-ci / perf-floors in 10m29s (ID 161525798784)
✓ qualify-ci / visual-test in 33m45s (ID 161525798965)
✓ qualify-ci / test (3.14) in 1h7m13s (ID 161525798966)
✓ qualify-ci / ace-page-group-isolation in 1m45s (ID 161525799049)
✓ qualify-ci / test (3.13) in 1h23m40s (ID 161525799172)
✓ identity in 1m7s (ID 161525837126)
✓ exercise in 28s (ID 161526808108)
Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0 Release · 52215736176
Triggered via workflow_dispatch about 5 minutes ago

JOBS
✓ exercise-legs (macos-latest, sdist) in 2m24s (ID 161525793712)
✓ build in 45s (ID 161525794046)
✓ exercise-legs (macos-latest, wheel) in 2m4s (ID 161525794233)
✓ qualify-prepare in 22s (ID 161525795176)
✓ exercise-legs (ubuntu-latest, sdist) in 53s (ID 161525795284)
- stash (ID 161525795384)
✓ exercise-legs (ubuntu-latest, wheel) in 1m13s (ID 161525795557)
✓ qualify-ci / prepare in 17s (ID 161525796188)
- qualify-ci / release-core-floor-smoke (ID 161525796458)
- qualify-ci / docs-build (ID 161525796530)
* qualify-ci / test (3.12) (ID 161525797481)
  * Run tests (coverage leg)
✓ qualify-ci / build-core / build-core in 10m19s (ID 161525797957)
✓ qualify-ci / lint in 5m6s (ID 161525798063)
- qualify-ci / test-shard (ID 161525798119)
✓ qualify-ci / tutorial-tests in 50s (ID 161525798202)
✓ qualify-ci / perf-floors in 10m29s (ID 161525798784)
✓ qualify-ci / visual-test in 33m45s (ID 161525798965)
✓ qualify-ci / test (3.14) in 1h7m13s (ID 161525798966)
✓ qualify-ci / ace-page-group-isolation in 1m45s (ID 161525799049)
✓ qualify-ci / test (3.13) in 1h23m40s (ID 161525799172)
✓ identity in 1m7s (ID 161525837126)
✓ exercise in 28s (ID 161526808108)
Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0 Release · 52215736176
Triggered via workflow_dispatch about 6 minutes ago

JOBS
✓ exercise-legs (macos-latest, sdist) in 2m24s (ID 161525793712)
✓ build in 45s (ID 161525794046)
✓ exercise-legs (macos-latest, wheel) in 2m4s (ID 161525794233)
✓ qualify-prepare in 22s (ID 161525795176)
✓ exercise-legs (ubuntu-latest, sdist) in 53s (ID 161525795284)
- stash (ID 161525795384)
✓ exercise-legs (ubuntu-latest, wheel) in 1m13s (ID 161525795557)
✓ qualify-ci / prepare in 17s (ID 161525796188)
- qualify-ci / release-core-floor-smoke (ID 161525796458)
- qualify-ci / docs-build (ID 161525796530)
* qualify-ci / test (3.12) (ID 161525797481)
  * Run tests (coverage leg)
✓ qualify-ci / build-core / build-core in 10m19s (ID 161525797957)
✓ qualify-ci / lint in 5m6s (ID 161525798063)
- qualify-ci / test-shard (ID 161525798119)
✓ qualify-ci / tutorial-tests in 50s (ID 161525798202)
✓ qualify-ci / perf-floors in 10m29s (ID 161525798784)
✓ qualify-ci / visual-test in 33m45s (ID 161525798965)
✓ qualify-ci / test (3.14) in 1h7m13s (ID 161525798966)
✓ qualify-ci / ace-page-group-isolation in 1m45s (ID 161525799049)
✓ qualify-ci / test (3.13) in 1h23m40s (ID 161525799172)
✓ identity in 1m7s (ID 161525837126)
✓ exercise in 28s (ID 161526808108)
Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0 Release · 52215736176
Triggered via workflow_dispatch about 7 minutes ago

JOBS
✓ exercise-legs (macos-latest, sdist) in 2m24s (ID 161525793712)
✓ build in 45s (ID 161525794046)
✓ exercise-legs (macos-latest, wheel) in 2m4s (ID 161525794233)
✓ qualify-prepare in 22s (ID 161525795176)
✓ exercise-legs (ubuntu-latest, sdist) in 53s (ID 161525795284)
- stash (ID 161525795384)
✓ exercise-legs (ubuntu-latest, wheel) in 1m13s (ID 161525795557)
✓ qualify-ci / prepare in 17s (ID 161525796188)
- qualify-ci / release-core-floor-smoke (ID 161525796458)
- qualify-ci / docs-build (ID 161525796530)
* qualify-ci / test (3.12) (ID 161525797481)
  * Run tests (coverage leg)
✓ qualify-ci / build-core / build-core in 10m19s (ID 161525797957)
✓ qualify-ci / lint in 5m6s (ID 161525798063)
- qualify-ci / test-shard (ID 161525798119)
✓ qualify-ci / tutorial-tests in 50s (ID 161525798202)
✓ qualify-ci / perf-floors in 10m29s (ID 161525798784)
✓ qualify-ci / visual-test in 33m45s (ID 161525798965)
✓ qualify-ci / test (3.14) in 1h7m13s (ID 161525798966)
✓ qualify-ci / ace-page-group-isolation in 1m45s (ID 161525799049)
✓ qualify-ci / test (3.13) in 1h23m40s (ID 161525799172)
✓ identity in 1m7s (ID 161525837126)
✓ exercise in 28s (ID 161526808108)
Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0 Release · 52215736176
Triggered via workflow_dispatch about 8 minutes ago

JOBS
✓ exercise-legs (macos-latest, sdist) in 2m24s (ID 161525793712)
✓ build in 45s (ID 161525794046)
✓ exercise-legs (macos-latest, wheel) in 2m4s (ID 161525794233)
✓ qualify-prepare in 22s (ID 161525795176)
✓ exercise-legs (ubuntu-latest, sdist) in 53s (ID 161525795284)
- stash (ID 161525795384)
✓ exercise-legs (ubuntu-latest, wheel) in 1m13s (ID 161525795557)
✓ qualify-ci / prepare in 17s (ID 161525796188)
- qualify-ci / release-core-floor-smoke (ID 161525796458)
- qualify-ci / docs-build (ID 161525796530)
* qualify-ci / test (3.12) (ID 161525797481)
  * Run tests (coverage leg)
✓ qualify-ci / build-core / build-core in 10m19s (ID 161525797957)
✓ qualify-ci / lint in 5m6s (ID 161525798063)
- qualify-ci / test-shard (ID 161525798119)
✓ qualify-ci / tutorial-tests in 50s (ID 161525798202)
✓ qualify-ci / perf-floors in 10m29s (ID 161525798784)
✓ qualify-ci / visual-test in 33m45s (ID 161525798965)
✓ qualify-ci / test (3.14) in 1h7m13s (ID 161525798966)
✓ qualify-ci / ace-page-group-isolation in 1m45s (ID 161525799049)
✓ qualify-ci / test (3.13) in 1h23m40s (ID 161525799172)
✓ identity in 1m7s (ID 161525837126)
✓ exercise in 28s (ID 161526808108)
Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0 Release · 52215736176
Triggered via workflow_dispatch about 9 minutes ago

JOBS
✓ exercise-legs (macos-latest, sdist) in 2m24s (ID 161525793712)
✓ build in 45s (ID 161525794046)
✓ exercise-legs (macos-latest, wheel) in 2m4s (ID 161525794233)
✓ qualify-prepare in 22s (ID 161525795176)
✓ exercise-legs (ubuntu-latest, sdist) in 53s (ID 161525795284)
- stash (ID 161525795384)
✓ exercise-legs (ubuntu-latest, wheel) in 1m13s (ID 161525795557)
✓ qualify-ci / prepare in 17s (ID 161525796188)
- qualify-ci / release-core-floor-smoke (ID 161525796458)
- qualify-ci / docs-build (ID 161525796530)
* qualify-ci / test (3.12) (ID 161525797481)
  * Run tests (coverage leg)
✓ qualify-ci / build-core / build-core in 10m19s (ID 161525797957)
✓ qualify-ci / lint in 5m6s (ID 161525798063)
- qualify-ci / test-shard (ID 161525798119)
✓ qualify-ci / tutorial-tests in 50s (ID 161525798202)
✓ qualify-ci / perf-floors in 10m29s (ID 161525798784)
✓ qualify-ci / visual-test in 33m45s (ID 161525798965)
✓ qualify-ci / test (3.14) in 1h7m13s (ID 161525798966)
✓ qualify-ci / ace-page-group-isolation in 1m45s (ID 161525799049)
✓ qualify-ci / test (3.13) in 1h23m40s (ID 161525799172)
✓ identity in 1m7s (ID 161525837126)
✓ exercise in 28s (ID 161526808108)
Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0 Release · 52215736176
Triggered via workflow_dispatch about 10 minutes ago

JOBS
✓ exercise-legs (macos-latest, sdist) in 2m24s (ID 161525793712)
✓ build in 45s (ID 161525794046)
✓ exercise-legs (macos-latest, wheel) in 2m4s (ID 161525794233)
✓ qualify-prepare in 22s (ID 161525795176)
✓ exercise-legs (ubuntu-latest, sdist) in 53s (ID 161525795284)
- stash (ID 161525795384)
✓ exercise-legs (ubuntu-latest, wheel) in 1m13s (ID 161525795557)
✓ qualify-ci / prepare in 17s (ID 161525796188)
- qualify-ci / release-core-floor-smoke (ID 161525796458)
- qualify-ci / docs-build (ID 161525796530)
* qualify-ci / test (3.12) (ID 161525797481)
  * Run tests (coverage leg)
✓ qualify-ci / build-core / build-core in 10m19s (ID 161525797957)
✓ qualify-ci / lint in 5m6s (ID 161525798063)
- qualify-ci / test-shard (ID 161525798119)
✓ qualify-ci / tutorial-tests in 50s (ID 161525798202)
✓ qualify-ci / perf-floors in 10m29s (ID 161525798784)
✓ qualify-ci / visual-test in 33m45s (ID 161525798965)
✓ qualify-ci / test (3.14) in 1h7m13s (ID 161525798966)
✓ qualify-ci / ace-page-group-isolation in 1m45s (ID 161525799049)
✓ qualify-ci / test (3.13) in 1h23m40s (ID 161525799172)
✓ identity in 1m7s (ID 161525837126)
✓ exercise in 28s (ID 161526808108)
Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0 Release · 52215736176
Triggered via workflow_dispatch about 12 minutes ago

JOBS
✓ exercise-legs (macos-latest, sdist) in 2m24s (ID 161525793712)
✓ build in 45s (ID 161525794046)
✓ exercise-legs (macos-latest, wheel) in 2m4s (ID 161525794233)
✓ qualify-prepare in 22s (ID 161525795176)
✓ exercise-legs (ubuntu-latest, sdist) in 53s (ID 161525795284)
- stash (ID 161525795384)
✓ exercise-legs (ubuntu-latest, wheel) in 1m13s (ID 161525795557)
✓ qualify-ci / prepare in 17s (ID 161525796188)
- qualify-ci / release-core-floor-smoke (ID 161525796458)
- qualify-ci / docs-build (ID 161525796530)
* qualify-ci / test (3.12) (ID 161525797481)
  * Run tests (coverage leg)
✓ qualify-ci / build-core / build-core in 10m19s (ID 161525797957)
✓ qualify-ci / lint in 5m6s (ID 161525798063)
- qualify-ci / test-shard (ID 161525798119)
✓ qualify-ci / tutorial-tests in 50s (ID 161525798202)
✓ qualify-ci / perf-floors in 10m29s (ID 161525798784)
✓ qualify-ci / visual-test in 33m45s (ID 161525798965)
✓ qualify-ci / test (3.14) in 1h7m13s (ID 161525798966)
✓ qualify-ci / ace-page-group-isolation in 1m45s (ID 161525799049)
✓ qualify-ci / test (3.13) in 1h23m40s (ID 161525799172)
✓ identity in 1m7s (ID 161525837126)
✓ exercise in 28s (ID 161526808108)
Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0 Release · 52215736176
Triggered via workflow_dispatch about 13 minutes ago

JOBS
✓ exercise-legs (macos-latest, sdist) in 2m24s (ID 161525793712)
✓ build in 45s (ID 161525794046)
✓ exercise-legs (macos-latest, wheel) in 2m4s (ID 161525794233)
✓ qualify-prepare in 22s (ID 161525795176)
✓ exercise-legs (ubuntu-latest, sdist) in 53s (ID 161525795284)
- stash (ID 161525795384)
✓ exercise-legs (ubuntu-latest, wheel) in 1m13s (ID 161525795557)
✓ qualify-ci / prepare in 17s (ID 161525796188)
- qualify-ci / release-core-floor-smoke (ID 161525796458)
- qualify-ci / docs-build (ID 161525796530)
* qualify-ci / test (3.12) (ID 161525797481)
  * Run tests (coverage leg)
✓ qualify-ci / build-core / build-core in 10m19s (ID 161525797957)
✓ qualify-ci / lint in 5m6s (ID 161525798063)
- qualify-ci / test-shard (ID 161525798119)
✓ qualify-ci / tutorial-tests in 50s (ID 161525798202)
✓ qualify-ci / perf-floors in 10m29s (ID 161525798784)
✓ qualify-ci / visual-test in 33m45s (ID 161525798965)
✓ qualify-ci / test (3.14) in 1h7m13s (ID 161525798966)
✓ qualify-ci / ace-page-group-isolation in 1m45s (ID 161525799049)
✓ qualify-ci / test (3.13) in 1h23m40s (ID 161525799172)
✓ identity in 1m7s (ID 161525837126)
✓ exercise in 28s (ID 161526808108)
Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0 Release · 52215736176
Triggered via workflow_dispatch about 14 minutes ago

JOBS
✓ exercise-legs (macos-latest, sdist) in 2m24s (ID 161525793712)
✓ build in 45s (ID 161525794046)
✓ exercise-legs (macos-latest, wheel) in 2m4s (ID 161525794233)
✓ qualify-prepare in 22s (ID 161525795176)
✓ exercise-legs (ubuntu-latest, sdist) in 53s (ID 161525795284)
- stash (ID 161525795384)
✓ exercise-legs (ubuntu-latest, wheel) in 1m13s (ID 161525795557)
✓ qualify-ci / prepare in 17s (ID 161525796188)
- qualify-ci / release-core-floor-smoke (ID 161525796458)
- qualify-ci / docs-build (ID 161525796530)
* qualify-ci / test (3.12) (ID 161525797481)
  * Run tests (coverage leg)
✓ qualify-ci / build-core / build-core in 10m19s (ID 161525797957)
✓ qualify-ci / lint in 5m6s (ID 161525798063)
- qualify-ci / test-shard (ID 161525798119)
✓ qualify-ci / tutorial-tests in 50s (ID 161525798202)
✓ qualify-ci / perf-floors in 10m29s (ID 161525798784)
✓ qualify-ci / visual-test in 33m45s (ID 161525798965)
✓ qualify-ci / test (3.14) in 1h7m13s (ID 161525798966)
✓ qualify-ci / ace-page-group-isolation in 1m45s (ID 161525799049)
✓ qualify-ci / test (3.13) in 1h23m40s (ID 161525799172)
✓ identity in 1m7s (ID 161525837126)
✓ exercise in 28s (ID 161526808108)
Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0 Release · 52215736176
Triggered via workflow_dispatch about 15 minutes ago

JOBS
✓ exercise-legs (macos-latest, sdist) in 2m24s (ID 161525793712)
✓ build in 45s (ID 161525794046)
✓ exercise-legs (macos-latest, wheel) in 2m4s (ID 161525794233)
✓ qualify-prepare in 22s (ID 161525795176)
✓ exercise-legs (ubuntu-latest, sdist) in 53s (ID 161525795284)
- stash (ID 161525795384)
✓ exercise-legs (ubuntu-latest, wheel) in 1m13s (ID 161525795557)
✓ qualify-ci / prepare in 17s (ID 161525796188)
- qualify-ci / release-core-floor-smoke (ID 161525796458)
- qualify-ci / docs-build (ID 161525796530)
* qualify-ci / test (3.12) (ID 161525797481)
  * Run tests (coverage leg)
✓ qualify-ci / build-core / build-core in 10m19s (ID 161525797957)
✓ qualify-ci / lint in 5m6s (ID 161525798063)
- qualify-ci / test-shard (ID 161525798119)
✓ qualify-ci / tutorial-tests in 50s (ID 161525798202)
✓ qualify-ci / perf-floors in 10m29s (ID 161525798784)
✓ qualify-ci / visual-test in 33m45s (ID 161525798965)
✓ qualify-ci / test (3.14) in 1h7m13s (ID 161525798966)
✓ qualify-ci / ace-page-group-isolation in 1m45s (ID 161525799049)
✓ qualify-ci / test (3.13) in 1h23m40s (ID 161525799172)
✓ identity in 1m7s (ID 161525837126)
✓ exercise in 28s (ID 161526808108)
Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0 Release · 52215736176
Triggered via workflow_dispatch about 16 minutes ago

JOBS
✓ exercise-legs (macos-latest, sdist) in 2m24s (ID 161525793712)
✓ build in 45s (ID 161525794046)
✓ exercise-legs (macos-latest, wheel) in 2m4s (ID 161525794233)
✓ qualify-prepare in 22s (ID 161525795176)
✓ exercise-legs (ubuntu-latest, sdist) in 53s (ID 161525795284)
- stash (ID 161525795384)
✓ exercise-legs (ubuntu-latest, wheel) in 1m13s (ID 161525795557)
✓ qualify-ci / prepare in 17s (ID 161525796188)
- qualify-ci / release-core-floor-smoke (ID 161525796458)
- qualify-ci / docs-build (ID 161525796530)
* qualify-ci / test (3.12) (ID 161525797481)
  * Run tests (coverage leg)
✓ qualify-ci / build-core / build-core in 10m19s (ID 161525797957)
✓ qualify-ci / lint in 5m6s (ID 161525798063)
- qualify-ci / test-shard (ID 161525798119)
✓ qualify-ci / tutorial-tests in 50s (ID 161525798202)
✓ qualify-ci / perf-floors in 10m29s (ID 161525798784)
✓ qualify-ci / visual-test in 33m45s (ID 161525798965)
✓ qualify-ci / test (3.14) in 1h7m13s (ID 161525798966)
✓ qualify-ci / ace-page-group-isolation in 1m45s (ID 161525799049)
✓ qualify-ci / test (3.13) in 1h23m40s (ID 161525799172)
✓ identity in 1m7s (ID 161525837126)
✓ exercise in 28s (ID 161526808108)
Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0 Release · 52215736176
Triggered via workflow_dispatch about 17 minutes ago

JOBS
✓ exercise-legs (macos-latest, sdist) in 2m24s (ID 161525793712)
✓ build in 45s (ID 161525794046)
✓ exercise-legs (macos-latest, wheel) in 2m4s (ID 161525794233)
✓ qualify-prepare in 22s (ID 161525795176)
✓ exercise-legs (ubuntu-latest, sdist) in 53s (ID 161525795284)
- stash (ID 161525795384)
✓ exercise-legs (ubuntu-latest, wheel) in 1m13s (ID 161525795557)
✓ qualify-ci / prepare in 17s (ID 161525796188)
- qualify-ci / release-core-floor-smoke (ID 161525796458)
- qualify-ci / docs-build (ID 161525796530)
* qualify-ci / test (3.12) (ID 161525797481)
  * Run tests (coverage leg)
✓ qualify-ci / build-core / build-core in 10m19s (ID 161525797957)
✓ qualify-ci / lint in 5m6s (ID 161525798063)
- qualify-ci / test-shard (ID 161525798119)
✓ qualify-ci / tutorial-tests in 50s (ID 161525798202)
✓ qualify-ci / perf-floors in 10m29s (ID 161525798784)
✓ qualify-ci / visual-test in 33m45s (ID 161525798965)
✓ qualify-ci / test (3.14) in 1h7m13s (ID 161525798966)
✓ qualify-ci / ace-page-group-isolation in 1m45s (ID 161525799049)
✓ qualify-ci / test (3.13) in 1h23m40s (ID 161525799172)
✓ identity in 1m7s (ID 161525837126)
✓ exercise in 28s (ID 161526808108)
Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0 Release · 52215736176
Triggered via workflow_dispatch about 18 minutes ago

JOBS
✓ exercise-legs (macos-latest, sdist) in 2m24s (ID 161525793712)
✓ build in 45s (ID 161525794046)
✓ exercise-legs (macos-latest, wheel) in 2m4s (ID 161525794233)
✓ qualify-prepare in 22s (ID 161525795176)
✓ exercise-legs (ubuntu-latest, sdist) in 53s (ID 161525795284)
- stash (ID 161525795384)
✓ exercise-legs (ubuntu-latest, wheel) in 1m13s (ID 161525795557)
✓ qualify-ci / prepare in 17s (ID 161525796188)
- qualify-ci / release-core-floor-smoke (ID 161525796458)
- qualify-ci / docs-build (ID 161525796530)
* qualify-ci / test (3.12) (ID 161525797481)
  * Run tests (coverage leg)
✓ qualify-ci / build-core / build-core in 10m19s (ID 161525797957)
✓ qualify-ci / lint in 5m6s (ID 161525798063)
- qualify-ci / test-shard (ID 161525798119)
✓ qualify-ci / tutorial-tests in 50s (ID 161525798202)
✓ qualify-ci / perf-floors in 10m29s (ID 161525798784)
✓ qualify-ci / visual-test in 33m45s (ID 161525798965)
✓ qualify-ci / test (3.14) in 1h7m13s (ID 161525798966)
✓ qualify-ci / ace-page-group-isolation in 1m45s (ID 161525799049)
✓ qualify-ci / test (3.13) in 1h23m40s (ID 161525799172)
✓ identity in 1m7s (ID 161525837126)
✓ exercise in 28s (ID 161526808108)
Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0 Release · 52215736176
Triggered via workflow_dispatch about 19 minutes ago

JOBS
✓ exercise-legs (macos-latest, sdist) in 2m24s (ID 161525793712)
✓ build in 45s (ID 161525794046)
✓ exercise-legs (macos-latest, wheel) in 2m4s (ID 161525794233)
✓ qualify-prepare in 22s (ID 161525795176)
✓ exercise-legs (ubuntu-latest, sdist) in 53s (ID 161525795284)
- stash (ID 161525795384)
✓ exercise-legs (ubuntu-latest, wheel) in 1m13s (ID 161525795557)
✓ qualify-ci / prepare in 17s (ID 161525796188)
- qualify-ci / release-core-floor-smoke (ID 161525796458)
- qualify-ci / docs-build (ID 161525796530)
* qualify-ci / test (3.12) (ID 161525797481)
  * Run tests (coverage leg)
✓ qualify-ci / build-core / build-core in 10m19s (ID 161525797957)
✓ qualify-ci / lint in 5m6s (ID 161525798063)
- qualify-ci / test-shard (ID 161525798119)
✓ qualify-ci / tutorial-tests in 50s (ID 161525798202)
✓ qualify-ci / perf-floors in 10m29s (ID 161525798784)
✓ qualify-ci / visual-test in 33m45s (ID 161525798965)
✓ qualify-ci / test (3.14) in 1h7m13s (ID 161525798966)
✓ qualify-ci / ace-page-group-isolation in 1m45s (ID 161525799049)
✓ qualify-ci / test (3.13) in 1h23m40s (ID 161525799172)
✓ identity in 1m7s (ID 161525837126)
✓ exercise in 28s (ID 161526808108)
Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0 Release · 52215736176
Triggered via workflow_dispatch about 20 minutes ago

JOBS
✓ exercise-legs (macos-latest, sdist) in 2m24s (ID 161525793712)
✓ build in 45s (ID 161525794046)
✓ exercise-legs (macos-latest, wheel) in 2m4s (ID 161525794233)
✓ qualify-prepare in 22s (ID 161525795176)
✓ exercise-legs (ubuntu-latest, sdist) in 53s (ID 161525795284)
- stash (ID 161525795384)
✓ exercise-legs (ubuntu-latest, wheel) in 1m13s (ID 161525795557)
✓ qualify-ci / prepare in 17s (ID 161525796188)
- qualify-ci / release-core-floor-smoke (ID 161525796458)
- qualify-ci / docs-build (ID 161525796530)
* qualify-ci / test (3.12) (ID 161525797481)
  * Run tests (coverage leg)
✓ qualify-ci / build-core / build-core in 10m19s (ID 161525797957)
✓ qualify-ci / lint in 5m6s (ID 161525798063)
- qualify-ci / test-shard (ID 161525798119)
✓ qualify-ci / tutorial-tests in 50s (ID 161525798202)
✓ qualify-ci / perf-floors in 10m29s (ID 161525798784)
✓ qualify-ci / visual-test in 33m45s (ID 161525798965)
✓ qualify-ci / test (3.14) in 1h7m13s (ID 161525798966)
✓ qualify-ci / ace-page-group-isolation in 1m45s (ID 161525799049)
✓ qualify-ci / test (3.13) in 1h23m40s (ID 161525799172)
✓ identity in 1m7s (ID 161525837126)
✓ exercise in 28s (ID 161526808108)
Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0 Release · 52215736176
Triggered via workflow_dispatch about 21 minutes ago

JOBS
✓ exercise-legs (macos-latest, sdist) in 2m24s (ID 161525793712)
✓ build in 45s (ID 161525794046)
✓ exercise-legs (macos-latest, wheel) in 2m4s (ID 161525794233)
✓ qualify-prepare in 22s (ID 161525795176)
✓ exercise-legs (ubuntu-latest, sdist) in 53s (ID 161525795284)
- stash (ID 161525795384)
✓ exercise-legs (ubuntu-latest, wheel) in 1m13s (ID 161525795557)
✓ qualify-ci / prepare in 17s (ID 161525796188)
- qualify-ci / release-core-floor-smoke (ID 161525796458)
- qualify-ci / docs-build (ID 161525796530)
* qualify-ci / test (3.12) (ID 161525797481)
  * Run tests (coverage leg)
✓ qualify-ci / build-core / build-core in 10m19s (ID 161525797957)
✓ qualify-ci / lint in 5m6s (ID 161525798063)
- qualify-ci / test-shard (ID 161525798119)
✓ qualify-ci / tutorial-tests in 50s (ID 161525798202)
✓ qualify-ci / perf-floors in 10m29s (ID 161525798784)
✓ qualify-ci / visual-test in 33m45s (ID 161525798965)
✓ qualify-ci / test (3.14) in 1h7m13s (ID 161525798966)
✓ qualify-ci / ace-page-group-isolation in 1m45s (ID 161525799049)
✓ qualify-ci / test (3.13) in 1h23m40s (ID 161525799172)
✓ identity in 1m7s (ID 161525837126)
✓ exercise in 28s (ID 161526808108)
Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0 Release · 52215736176
Triggered via workflow_dispatch about 22 minutes ago

JOBS
✓ exercise-legs (macos-latest, sdist) in 2m24s (ID 161525793712)
✓ build in 45s (ID 161525794046)
✓ exercise-legs (macos-latest, wheel) in 2m4s (ID 161525794233)
✓ qualify-prepare in 22s (ID 161525795176)
✓ exercise-legs (ubuntu-latest, sdist) in 53s (ID 161525795284)
- stash (ID 161525795384)
✓ exercise-legs (ubuntu-latest, wheel) in 1m13s (ID 161525795557)
✓ qualify-ci / prepare in 17s (ID 161525796188)
- qualify-ci / release-core-floor-smoke (ID 161525796458)
- qualify-ci / docs-build (ID 161525796530)
* qualify-ci / test (3.12) (ID 161525797481)
  * Run tests (coverage leg)
✓ qualify-ci / build-core / build-core in 10m19s (ID 161525797957)
✓ qualify-ci / lint in 5m6s (ID 161525798063)
- qualify-ci / test-shard (ID 161525798119)
✓ qualify-ci / tutorial-tests in 50s (ID 161525798202)
✓ qualify-ci / perf-floors in 10m29s (ID 161525798784)
✓ qualify-ci / visual-test in 33m45s (ID 161525798965)
✓ qualify-ci / test (3.14) in 1h7m13s (ID 161525798966)
✓ qualify-ci / ace-page-group-isolation in 1m45s (ID 161525799049)
✓ qualify-ci / test (3.13) in 1h23m40s (ID 161525799172)
✓ identity in 1m7s (ID 161525837126)
✓ exercise in 28s (ID 161526808108)
Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0 Release · 52215736176
Triggered via workflow_dispatch about 23 minutes ago

JOBS
✓ exercise-legs (macos-latest, sdist) in 2m24s (ID 161525793712)
✓ build in 45s (ID 161525794046)
✓ exercise-legs (macos-latest, wheel) in 2m4s (ID 161525794233)
✓ qualify-prepare in 22s (ID 161525795176)
✓ exercise-legs (ubuntu-latest, sdist) in 53s (ID 161525795284)
- stash (ID 161525795384)
✓ exercise-legs (ubuntu-latest, wheel) in 1m13s (ID 161525795557)
✓ qualify-ci / prepare in 17s (ID 161525796188)
- qualify-ci / release-core-floor-smoke (ID 161525796458)
- qualify-ci / docs-build (ID 161525796530)
* qualify-ci / test (3.12) (ID 161525797481)
  * Run tests (coverage leg)
✓ qualify-ci / build-core / build-core in 10m19s (ID 161525797957)
✓ qualify-ci / lint in 5m6s (ID 161525798063)
- qualify-ci / test-shard (ID 161525798119)
✓ qualify-ci / tutorial-tests in 50s (ID 161525798202)
✓ qualify-ci / perf-floors in 10m29s (ID 161525798784)
✓ qualify-ci / visual-test in 33m45s (ID 161525798965)
✓ qualify-ci / test (3.14) in 1h7m13s (ID 161525798966)
✓ qualify-ci / ace-page-group-isolation in 1m45s (ID 161525799049)
✓ qualify-ci / test (3.13) in 1h23m40s (ID 161525799172)
✓ identity in 1m7s (ID 161525837126)
✓ exercise in 28s (ID 161526808108)
Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0 Release · 52215736176
Triggered via workflow_dispatch about 24 minutes ago

JOBS
✓ exercise-legs (macos-latest, sdist) in 2m24s (ID 161525793712)
✓ build in 45s (ID 161525794046)
✓ exercise-legs (macos-latest, wheel) in 2m4s (ID 161525794233)
✓ qualify-prepare in 22s (ID 161525795176)
✓ exercise-legs (ubuntu-latest, sdist) in 53s (ID 161525795284)
- stash (ID 161525795384)
✓ exercise-legs (ubuntu-latest, wheel) in 1m13s (ID 161525795557)
✓ qualify-ci / prepare in 17s (ID 161525796188)
- qualify-ci / release-core-floor-smoke (ID 161525796458)
- qualify-ci / docs-build (ID 161525796530)
* qualify-ci / test (3.12) (ID 161525797481)
  * Run tests (coverage leg)
✓ qualify-ci / build-core / build-core in 10m19s (ID 161525797957)
✓ qualify-ci / lint in 5m6s (ID 161525798063)
- qualify-ci / test-shard (ID 161525798119)
✓ qualify-ci / tutorial-tests in 50s (ID 161525798202)
✓ qualify-ci / perf-floors in 10m29s (ID 161525798784)
✓ qualify-ci / visual-test in 33m45s (ID 161525798965)
✓ qualify-ci / test (3.14) in 1h7m13s (ID 161525798966)
✓ qualify-ci / ace-page-group-isolation in 1m45s (ID 161525799049)
✓ qualify-ci / test (3.13) in 1h23m40s (ID 161525799172)
✓ identity in 1m7s (ID 161525837126)
✓ exercise in 28s (ID 161526808108)
Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0 Release · 52215736176
Triggered via workflow_dispatch about 25 minutes ago

JOBS
✓ exercise-legs (macos-latest, sdist) in 2m24s (ID 161525793712)
✓ build in 45s (ID 161525794046)
✓ exercise-legs (macos-latest, wheel) in 2m4s (ID 161525794233)
✓ qualify-prepare in 22s (ID 161525795176)
✓ exercise-legs (ubuntu-latest, sdist) in 53s (ID 161525795284)
- stash (ID 161525795384)
✓ exercise-legs (ubuntu-latest, wheel) in 1m13s (ID 161525795557)
✓ qualify-ci / prepare in 17s (ID 161525796188)
- qualify-ci / release-core-floor-smoke (ID 161525796458)
- qualify-ci / docs-build (ID 161525796530)
* qualify-ci / test (3.12) (ID 161525797481)
  * Run tests (coverage leg)
✓ qualify-ci / build-core / build-core in 10m19s (ID 161525797957)
✓ qualify-ci / lint in 5m6s (ID 161525798063)
- qualify-ci / test-shard (ID 161525798119)
✓ qualify-ci / tutorial-tests in 50s (ID 161525798202)
✓ qualify-ci / perf-floors in 10m29s (ID 161525798784)
✓ qualify-ci / visual-test in 33m45s (ID 161525798965)
✓ qualify-ci / test (3.14) in 1h7m13s (ID 161525798966)
✓ qualify-ci / ace-page-group-isolation in 1m45s (ID 161525799049)
✓ qualify-ci / test (3.13) in 1h23m40s (ID 161525799172)
✓ identity in 1m7s (ID 161525837126)
✓ exercise in 28s (ID 161526808108)
Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0 Release · 52215736176
Triggered via workflow_dispatch about 26 minutes ago

JOBS
✓ exercise-legs (macos-latest, sdist) in 2m24s (ID 161525793712)
✓ build in 45s (ID 161525794046)
✓ exercise-legs (macos-latest, wheel) in 2m4s (ID 161525794233)
✓ qualify-prepare in 22s (ID 161525795176)
✓ exercise-legs (ubuntu-latest, sdist) in 53s (ID 161525795284)
- stash (ID 161525795384)
✓ exercise-legs (ubuntu-latest, wheel) in 1m13s (ID 161525795557)
✓ qualify-ci / prepare in 17s (ID 161525796188)
- qualify-ci / release-core-floor-smoke (ID 161525796458)
- qualify-ci / docs-build (ID 161525796530)
* qualify-ci / test (3.12) (ID 161525797481)
  * Run tests (coverage leg)
✓ qualify-ci / build-core / build-core in 10m19s (ID 161525797957)
✓ qualify-ci / lint in 5m6s (ID 161525798063)
- qualify-ci / test-shard (ID 161525798119)
✓ qualify-ci / tutorial-tests in 50s (ID 161525798202)
✓ qualify-ci / perf-floors in 10m29s (ID 161525798784)
✓ qualify-ci / visual-test in 33m45s (ID 161525798965)
✓ qualify-ci / test (3.14) in 1h7m13s (ID 161525798966)
✓ qualify-ci / ace-page-group-isolation in 1m45s (ID 161525799049)
✓ qualify-ci / test (3.13) in 1h23m40s (ID 161525799172)
✓ identity in 1m7s (ID 161525837126)
✓ exercise in 28s (ID 161526808108)
Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0 Release · 52215736176
Triggered via workflow_dispatch about 27 minutes ago

JOBS
✓ exercise-legs (macos-latest, sdist) in 2m24s (ID 161525793712)
✓ build in 45s (ID 161525794046)
✓ exercise-legs (macos-latest, wheel) in 2m4s (ID 161525794233)
✓ qualify-prepare in 22s (ID 161525795176)
✓ exercise-legs (ubuntu-latest, sdist) in 53s (ID 161525795284)
- stash (ID 161525795384)
✓ exercise-legs (ubuntu-latest, wheel) in 1m13s (ID 161525795557)
✓ qualify-ci / prepare in 17s (ID 161525796188)
- qualify-ci / release-core-floor-smoke (ID 161525796458)
- qualify-ci / docs-build (ID 161525796530)
* qualify-ci / test (3.12) (ID 161525797481)
  * Run tests (coverage leg)
✓ qualify-ci / build-core / build-core in 10m19s (ID 161525797957)
✓ qualify-ci / lint in 5m6s (ID 161525798063)
- qualify-ci / test-shard (ID 161525798119)
✓ qualify-ci / tutorial-tests in 50s (ID 161525798202)
✓ qualify-ci / perf-floors in 10m29s (ID 161525798784)
✓ qualify-ci / visual-test in 33m45s (ID 161525798965)
✓ qualify-ci / test (3.14) in 1h7m13s (ID 161525798966)
✓ qualify-ci / ace-page-group-isolation in 1m45s (ID 161525799049)
✓ qualify-ci / test (3.13) in 1h23m40s (ID 161525799172)
✓ identity in 1m7s (ID 161525837126)
✓ exercise in 28s (ID 161526808108)
Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0 Release · 52215736176
Triggered via workflow_dispatch about 28 minutes ago

JOBS
✓ exercise-legs (macos-latest, sdist) in 2m24s (ID 161525793712)
✓ build in 45s (ID 161525794046)
✓ exercise-legs (macos-latest, wheel) in 2m4s (ID 161525794233)
✓ qualify-prepare in 22s (ID 161525795176)
✓ exercise-legs (ubuntu-latest, sdist) in 53s (ID 161525795284)
- stash (ID 161525795384)
✓ exercise-legs (ubuntu-latest, wheel) in 1m13s (ID 161525795557)
✓ qualify-ci / prepare in 17s (ID 161525796188)
- qualify-ci / release-core-floor-smoke (ID 161525796458)
- qualify-ci / docs-build (ID 161525796530)
* qualify-ci / test (3.12) (ID 161525797481)
  * Run tests (coverage leg)
✓ qualify-ci / build-core / build-core in 10m19s (ID 161525797957)
✓ qualify-ci / lint in 5m6s (ID 161525798063)
- qualify-ci / test-shard (ID 161525798119)
✓ qualify-ci / tutorial-tests in 50s (ID 161525798202)
✓ qualify-ci / perf-floors in 10m29s (ID 161525798784)
✓ qualify-ci / visual-test in 33m45s (ID 161525798965)
✓ qualify-ci / test (3.14) in 1h7m13s (ID 161525798966)
✓ qualify-ci / ace-page-group-isolation in 1m45s (ID 161525799049)
✓ qualify-ci / test (3.13) in 1h23m40s (ID 161525799172)
✓ identity in 1m7s (ID 161525837126)
✓ exercise in 28s (ID 161526808108)
Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0 Release · 52215736176
Triggered via workflow_dispatch about 29 minutes ago

JOBS
✓ exercise-legs (macos-latest, sdist) in 2m24s (ID 161525793712)
✓ build in 45s (ID 161525794046)
✓ exercise-legs (macos-latest, wheel) in 2m4s (ID 161525794233)
✓ qualify-prepare in 22s (ID 161525795176)
✓ exercise-legs (ubuntu-latest, sdist) in 53s (ID 161525795284)
- stash (ID 161525795384)
✓ exercise-legs (ubuntu-latest, wheel) in 1m13s (ID 161525795557)
✓ qualify-ci / prepare in 17s (ID 161525796188)
- qualify-ci / release-core-floor-smoke (ID 161525796458)
- qualify-ci / docs-build (ID 161525796530)
* qualify-ci / test (3.12) (ID 161525797481)
  * Run tests (coverage leg)
✓ qualify-ci / build-core / build-core in 10m19s (ID 161525797957)
✓ qualify-ci / lint in 5m6s (ID 161525798063)
- qualify-ci / test-shard (ID 161525798119)
✓ qualify-ci / tutorial-tests in 50s (ID 161525798202)
✓ qualify-ci / perf-floors in 10m29s (ID 161525798784)
✓ qualify-ci / visual-test in 33m45s (ID 161525798965)
✓ qualify-ci / test (3.14) in 1h7m13s (ID 161525798966)
✓ qualify-ci / ace-page-group-isolation in 1m45s (ID 161525799049)
✓ qualify-ci / test (3.13) in 1h23m40s (ID 161525799172)
✓ identity in 1m7s (ID 161525837126)
✓ exercise in 28s (ID 161526808108)
Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0 Release · 52215736176
Triggered via workflow_dispatch about 30 minutes ago

JOBS
✓ exercise-legs (macos-latest, sdist) in 2m24s (ID 161525793712)
✓ build in 45s (ID 161525794046)
✓ exercise-legs (macos-latest, wheel) in 2m4s (ID 161525794233)
✓ qualify-prepare in 22s (ID 161525795176)
✓ exercise-legs (ubuntu-latest, sdist) in 53s (ID 161525795284)
- stash (ID 161525795384)
✓ exercise-legs (ubuntu-latest, wheel) in 1m13s (ID 161525795557)
✓ qualify-ci / prepare in 17s (ID 161525796188)
- qualify-ci / release-core-floor-smoke (ID 161525796458)
- qualify-ci / docs-build (ID 161525796530)
* qualify-ci / test (3.12) (ID 161525797481)
  * Run tests (coverage leg)
✓ qualify-ci / build-core / build-core in 10m19s (ID 161525797957)
✓ qualify-ci / lint in 5m6s (ID 161525798063)
- qualify-ci / test-shard (ID 161525798119)
✓ qualify-ci / tutorial-tests in 50s (ID 161525798202)
✓ qualify-ci / perf-floors in 10m29s (ID 161525798784)
✓ qualify-ci / visual-test in 33m45s (ID 161525798965)
✓ qualify-ci / test (3.14) in 1h7m13s (ID 161525798966)
✓ qualify-ci / ace-page-group-isolation in 1m45s (ID 161525799049)
✓ qualify-ci / test (3.13) in 1h23m40s (ID 161525799172)
✓ identity in 1m7s (ID 161525837126)
✓ exercise in 28s (ID 161526808108)
Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0 Release · 52215736176
Triggered via workflow_dispatch about 31 minutes ago

JOBS
✓ exercise-legs (macos-latest, sdist) in 2m24s (ID 161525793712)
✓ build in 45s (ID 161525794046)
✓ exercise-legs (macos-latest, wheel) in 2m4s (ID 161525794233)
✓ qualify-prepare in 22s (ID 161525795176)
✓ exercise-legs (ubuntu-latest, sdist) in 53s (ID 161525795284)
- stash (ID 161525795384)
✓ exercise-legs (ubuntu-latest, wheel) in 1m13s (ID 161525795557)
✓ qualify-ci / prepare in 17s (ID 161525796188)
- qualify-ci / release-core-floor-smoke (ID 161525796458)
- qualify-ci / docs-build (ID 161525796530)
* qualify-ci / test (3.12) (ID 161525797481)
  * Run tests (coverage leg)
✓ qualify-ci / build-core / build-core in 10m19s (ID 161525797957)
✓ qualify-ci / lint in 5m6s (ID 161525798063)
- qualify-ci / test-shard (ID 161525798119)
✓ qualify-ci / tutorial-tests in 50s (ID 161525798202)
✓ qualify-ci / perf-floors in 10m29s (ID 161525798784)
✓ qualify-ci / visual-test in 33m45s (ID 161525798965)
✓ qualify-ci / test (3.14) in 1h7m13s (ID 161525798966)
✓ qualify-ci / ace-page-group-isolation in 1m45s (ID 161525799049)
✓ qualify-ci / test (3.13) in 1h23m40s (ID 161525799172)
✓ identity in 1m7s (ID 161525837126)
✓ exercise in 28s (ID 161526808108)
Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0 Release · 52215736176
Triggered via workflow_dispatch about 33 minutes ago

JOBS
✓ exercise-legs (macos-latest, sdist) in 2m24s (ID 161525793712)
✓ build in 45s (ID 161525794046)
✓ exercise-legs (macos-latest, wheel) in 2m4s (ID 161525794233)
✓ qualify-prepare in 22s (ID 161525795176)
✓ exercise-legs (ubuntu-latest, sdist) in 53s (ID 161525795284)
- stash (ID 161525795384)
✓ exercise-legs (ubuntu-latest, wheel) in 1m13s (ID 161525795557)
✓ qualify-ci / prepare in 17s (ID 161525796188)
- qualify-ci / release-core-floor-smoke (ID 161525796458)
- qualify-ci / docs-build (ID 161525796530)
* qualify-ci / test (3.12) (ID 161525797481)
  * Run tests (coverage leg)
✓ qualify-ci / build-core / build-core in 10m19s (ID 161525797957)
✓ qualify-ci / lint in 5m6s (ID 161525798063)
- qualify-ci / test-shard (ID 161525798119)
✓ qualify-ci / tutorial-tests in 50s (ID 161525798202)
✓ qualify-ci / perf-floors in 10m29s (ID 161525798784)
✓ qualify-ci / visual-test in 33m45s (ID 161525798965)
✓ qualify-ci / test (3.14) in 1h7m13s (ID 161525798966)
✓ qualify-ci / ace-page-group-isolation in 1m45s (ID 161525799049)
✓ qualify-ci / test (3.13) in 1h23m40s (ID 161525799172)
✓ identity in 1m7s (ID 161525837126)
✓ exercise in 28s (ID 161526808108)
Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0 Release · 52215736176
Triggered via workflow_dispatch about 34 minutes ago

JOBS
✓ exercise-legs (macos-latest, sdist) in 2m24s (ID 161525793712)
✓ build in 45s (ID 161525794046)
✓ exercise-legs (macos-latest, wheel) in 2m4s (ID 161525794233)
✓ qualify-prepare in 22s (ID 161525795176)
✓ exercise-legs (ubuntu-latest, sdist) in 53s (ID 161525795284)
- stash (ID 161525795384)
✓ exercise-legs (ubuntu-latest, wheel) in 1m13s (ID 161525795557)
✓ qualify-ci / prepare in 17s (ID 161525796188)
- qualify-ci / release-core-floor-smoke (ID 161525796458)
- qualify-ci / docs-build (ID 161525796530)
* qualify-ci / test (3.12) (ID 161525797481)
  * Run tests (coverage leg)
✓ qualify-ci / build-core / build-core in 10m19s (ID 161525797957)
✓ qualify-ci / lint in 5m6s (ID 161525798063)
- qualify-ci / test-shard (ID 161525798119)
✓ qualify-ci / tutorial-tests in 50s (ID 161525798202)
✓ qualify-ci / perf-floors in 10m29s (ID 161525798784)
✓ qualify-ci / visual-test in 33m45s (ID 161525798965)
✓ qualify-ci / test (3.14) in 1h7m13s (ID 161525798966)
✓ qualify-ci / ace-page-group-isolation in 1m45s (ID 161525799049)
✓ qualify-ci / test (3.13) in 1h23m40s (ID 161525799172)
✓ identity in 1m7s (ID 161525837126)
✓ exercise in 28s (ID 161526808108)
Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0 Release · 52215736176
Triggered via workflow_dispatch about 35 minutes ago

JOBS
✓ exercise-legs (macos-latest, sdist) in 2m24s (ID 161525793712)
✓ build in 45s (ID 161525794046)
✓ exercise-legs (macos-latest, wheel) in 2m4s (ID 161525794233)
✓ qualify-prepare in 22s (ID 161525795176)
✓ exercise-legs (ubuntu-latest, sdist) in 53s (ID 161525795284)
- stash (ID 161525795384)
✓ exercise-legs (ubuntu-latest, wheel) in 1m13s (ID 161525795557)
✓ qualify-ci / prepare in 17s (ID 161525796188)
- qualify-ci / release-core-floor-smoke (ID 161525796458)
- qualify-ci / docs-build (ID 161525796530)
* qualify-ci / test (3.12) (ID 161525797481)
  * Run tests (coverage leg)
✓ qualify-ci / build-core / build-core in 10m19s (ID 161525797957)
✓ qualify-ci / lint in 5m6s (ID 161525798063)
- qualify-ci / test-shard (ID 161525798119)
✓ qualify-ci / tutorial-tests in 50s (ID 161525798202)
✓ qualify-ci / perf-floors in 10m29s (ID 161525798784)
✓ qualify-ci / visual-test in 33m45s (ID 161525798965)
✓ qualify-ci / test (3.14) in 1h7m13s (ID 161525798966)
✓ qualify-ci / ace-page-group-isolation in 1m45s (ID 161525799049)
✓ qualify-ci / test (3.13) in 1h23m40s (ID 161525799172)
✓ identity in 1m7s (ID 161525837126)
✓ exercise in 28s (ID 161526808108)
Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0 Release · 52215736176
Triggered via workflow_dispatch about 36 minutes ago

JOBS
✓ exercise-legs (macos-latest, sdist) in 2m24s (ID 161525793712)
✓ build in 45s (ID 161525794046)
✓ exercise-legs (macos-latest, wheel) in 2m4s (ID 161525794233)
✓ qualify-prepare in 22s (ID 161525795176)
✓ exercise-legs (ubuntu-latest, sdist) in 53s (ID 161525795284)
- stash (ID 161525795384)
✓ exercise-legs (ubuntu-latest, wheel) in 1m13s (ID 161525795557)
✓ qualify-ci / prepare in 17s (ID 161525796188)
- qualify-ci / release-core-floor-smoke (ID 161525796458)
- qualify-ci / docs-build (ID 161525796530)
* qualify-ci / test (3.12) (ID 161525797481)
  * Run tests (coverage leg)
✓ qualify-ci / build-core / build-core in 10m19s (ID 161525797957)
✓ qualify-ci / lint in 5m6s (ID 161525798063)
- qualify-ci / test-shard (ID 161525798119)
✓ qualify-ci / tutorial-tests in 50s (ID 161525798202)
✓ qualify-ci / perf-floors in 10m29s (ID 161525798784)
✓ qualify-ci / visual-test in 33m45s (ID 161525798965)
✓ qualify-ci / test (3.14) in 1h7m13s (ID 161525798966)
✓ qualify-ci / ace-page-group-isolation in 1m45s (ID 161525799049)
✓ qualify-ci / test (3.13) in 1h23m40s (ID 161525799172)
✓ identity in 1m7s (ID 161525837126)
✓ exercise in 28s (ID 161526808108)
Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0 Release · 52215736176
Triggered via workflow_dispatch about 37 minutes ago

JOBS
✓ exercise-legs (macos-latest, sdist) in 2m24s (ID 161525793712)
✓ build in 45s (ID 161525794046)
✓ exercise-legs (macos-latest, wheel) in 2m4s (ID 161525794233)
✓ qualify-prepare in 22s (ID 161525795176)
✓ exercise-legs (ubuntu-latest, sdist) in 53s (ID 161525795284)
- stash (ID 161525795384)
✓ exercise-legs (ubuntu-latest, wheel) in 1m13s (ID 161525795557)
✓ qualify-ci / prepare in 17s (ID 161525796188)
- qualify-ci / release-core-floor-smoke (ID 161525796458)
- qualify-ci / docs-build (ID 161525796530)
* qualify-ci / test (3.12) (ID 161525797481)
  * Run tests (coverage leg)
✓ qualify-ci / build-core / build-core in 10m19s (ID 161525797957)
✓ qualify-ci / lint in 5m6s (ID 161525798063)
- qualify-ci / test-shard (ID 161525798119)
✓ qualify-ci / tutorial-tests in 50s (ID 161525798202)
✓ qualify-ci / perf-floors in 10m29s (ID 161525798784)
✓ qualify-ci / visual-test in 33m45s (ID 161525798965)
✓ qualify-ci / test (3.14) in 1h7m13s (ID 161525798966)
✓ qualify-ci / ace-page-group-isolation in 1m45s (ID 161525799049)
✓ qualify-ci / test (3.13) in 1h23m40s (ID 161525799172)
✓ identity in 1m7s (ID 161525837126)
✓ exercise in 28s (ID 161526808108)
Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0 Release · 52215736176
Triggered via workflow_dispatch about 38 minutes ago

JOBS
✓ exercise-legs (macos-latest, sdist) in 2m24s (ID 161525793712)
✓ build in 45s (ID 161525794046)
✓ exercise-legs (macos-latest, wheel) in 2m4s (ID 161525794233)
✓ qualify-prepare in 22s (ID 161525795176)
✓ exercise-legs (ubuntu-latest, sdist) in 53s (ID 161525795284)
- stash (ID 161525795384)
✓ exercise-legs (ubuntu-latest, wheel) in 1m13s (ID 161525795557)
✓ qualify-ci / prepare in 17s (ID 161525796188)
- qualify-ci / release-core-floor-smoke (ID 161525796458)
- qualify-ci / docs-build (ID 161525796530)
* qualify-ci / test (3.12) (ID 161525797481)
  * Run tests (coverage leg)
✓ qualify-ci / build-core / build-core in 10m19s (ID 161525797957)
✓ qualify-ci / lint in 5m6s (ID 161525798063)
- qualify-ci / test-shard (ID 161525798119)
✓ qualify-ci / tutorial-tests in 50s (ID 161525798202)
✓ qualify-ci / perf-floors in 10m29s (ID 161525798784)
✓ qualify-ci / visual-test in 33m45s (ID 161525798965)
✓ qualify-ci / test (3.14) in 1h7m13s (ID 161525798966)
✓ qualify-ci / ace-page-group-isolation in 1m45s (ID 161525799049)
✓ qualify-ci / test (3.13) in 1h23m40s (ID 161525799172)
✓ identity in 1m7s (ID 161525837126)
✓ exercise in 28s (ID 161526808108)
Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0 Release · 52215736176
Triggered via workflow_dispatch about 39 minutes ago

JOBS
✓ exercise-legs (macos-latest, sdist) in 2m24s (ID 161525793712)
✓ build in 45s (ID 161525794046)
✓ exercise-legs (macos-latest, wheel) in 2m4s (ID 161525794233)
✓ qualify-prepare in 22s (ID 161525795176)
✓ exercise-legs (ubuntu-latest, sdist) in 53s (ID 161525795284)
- stash (ID 161525795384)
✓ exercise-legs (ubuntu-latest, wheel) in 1m13s (ID 161525795557)
✓ qualify-ci / prepare in 17s (ID 161525796188)
- qualify-ci / release-core-floor-smoke (ID 161525796458)
- qualify-ci / docs-build (ID 161525796530)
* qualify-ci / test (3.12) (ID 161525797481)
  * Run tests (coverage leg)
✓ qualify-ci / build-core / build-core in 10m19s (ID 161525797957)
✓ qualify-ci / lint in 5m6s (ID 161525798063)
- qualify-ci / test-shard (ID 161525798119)
✓ qualify-ci / tutorial-tests in 50s (ID 161525798202)
✓ qualify-ci / perf-floors in 10m29s (ID 161525798784)
✓ qualify-ci / visual-test in 33m45s (ID 161525798965)
✓ qualify-ci / test (3.14) in 1h7m13s (ID 161525798966)
✓ qualify-ci / ace-page-group-isolation in 1m45s (ID 161525799049)
✓ qualify-ci / test (3.13) in 1h23m40s (ID 161525799172)
✓ identity in 1m7s (ID 161525837126)
✓ exercise in 28s (ID 161526808108)
Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0 Release · 52215736176
Triggered via workflow_dispatch about 40 minutes ago

JOBS
✓ exercise-legs (macos-latest, sdist) in 2m24s (ID 161525793712)
✓ build in 45s (ID 161525794046)
✓ exercise-legs (macos-latest, wheel) in 2m4s (ID 161525794233)
✓ qualify-prepare in 22s (ID 161525795176)
✓ exercise-legs (ubuntu-latest, sdist) in 53s (ID 161525795284)
- stash (ID 161525795384)
✓ exercise-legs (ubuntu-latest, wheel) in 1m13s (ID 161525795557)
✓ qualify-ci / prepare in 17s (ID 161525796188)
- qualify-ci / release-core-floor-smoke (ID 161525796458)
- qualify-ci / docs-build (ID 161525796530)
* qualify-ci / test (3.12) (ID 161525797481)
  * Run tests (coverage leg)
✓ qualify-ci / build-core / build-core in 10m19s (ID 161525797957)
✓ qualify-ci / lint in 5m6s (ID 161525798063)
- qualify-ci / test-shard (ID 161525798119)
✓ qualify-ci / tutorial-tests in 50s (ID 161525798202)
✓ qualify-ci / perf-floors in 10m29s (ID 161525798784)
✓ qualify-ci / visual-test in 33m45s (ID 161525798965)
✓ qualify-ci / test (3.14) in 1h7m13s (ID 161525798966)
✓ qualify-ci / ace-page-group-isolation in 1m45s (ID 161525799049)
✓ qualify-ci / test (3.13) in 1h23m40s (ID 161525799172)
✓ identity in 1m7s (ID 161525837126)
✓ exercise in 28s (ID 161526808108)
Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0 Release · 52215736176
Triggered via workflow_dispatch about 41 minutes ago

JOBS
✓ exercise-legs (macos-latest, sdist) in 2m24s (ID 161525793712)
✓ build in 45s (ID 161525794046)
✓ exercise-legs (macos-latest, wheel) in 2m4s (ID 161525794233)
✓ qualify-prepare in 22s (ID 161525795176)
✓ exercise-legs (ubuntu-latest, sdist) in 53s (ID 161525795284)
- stash (ID 161525795384)
✓ exercise-legs (ubuntu-latest, wheel) in 1m13s (ID 161525795557)
✓ qualify-ci / prepare in 17s (ID 161525796188)
- qualify-ci / release-core-floor-smoke (ID 161525796458)
- qualify-ci / docs-build (ID 161525796530)
* qualify-ci / test (3.12) (ID 161525797481)
  * Run tests (coverage leg)
✓ qualify-ci / build-core / build-core in 10m19s (ID 161525797957)
✓ qualify-ci / lint in 5m6s (ID 161525798063)
- qualify-ci / test-shard (ID 161525798119)
✓ qualify-ci / tutorial-tests in 50s (ID 161525798202)
✓ qualify-ci / perf-floors in 10m29s (ID 161525798784)
✓ qualify-ci / visual-test in 33m45s (ID 161525798965)
✓ qualify-ci / test (3.14) in 1h7m13s (ID 161525798966)
✓ qualify-ci / ace-page-group-isolation in 1m45s (ID 161525799049)
✓ qualify-ci / test (3.13) in 1h23m40s (ID 161525799172)
✓ identity in 1m7s (ID 161525837126)
✓ exercise in 28s (ID 161526808108)
Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0 Release · 52215736176
Triggered via workflow_dispatch about 42 minutes ago

JOBS
✓ exercise-legs (macos-latest, sdist) in 2m24s (ID 161525793712)
✓ build in 45s (ID 161525794046)
✓ exercise-legs (macos-latest, wheel) in 2m4s (ID 161525794233)
✓ qualify-prepare in 22s (ID 161525795176)
✓ exercise-legs (ubuntu-latest, sdist) in 53s (ID 161525795284)
- stash (ID 161525795384)
✓ exercise-legs (ubuntu-latest, wheel) in 1m13s (ID 161525795557)
✓ qualify-ci / prepare in 17s (ID 161525796188)
- qualify-ci / release-core-floor-smoke (ID 161525796458)
- qualify-ci / docs-build (ID 161525796530)
* qualify-ci / test (3.12) (ID 161525797481)
  * Run tests (coverage leg)
✓ qualify-ci / build-core / build-core in 10m19s (ID 161525797957)
✓ qualify-ci / lint in 5m6s (ID 161525798063)
- qualify-ci / test-shard (ID 161525798119)
✓ qualify-ci / tutorial-tests in 50s (ID 161525798202)
✓ qualify-ci / perf-floors in 10m29s (ID 161525798784)
✓ qualify-ci / visual-test in 33m45s (ID 161525798965)
✓ qualify-ci / test (3.14) in 1h7m13s (ID 161525798966)
✓ qualify-ci / ace-page-group-isolation in 1m45s (ID 161525799049)
✓ qualify-ci / test (3.13) in 1h23m40s (ID 161525799172)
✓ identity in 1m7s (ID 161525837126)
✓ exercise in 28s (ID 161526808108)
Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0 Release · 52215736176
Triggered via workflow_dispatch about 43 minutes ago

JOBS
✓ exercise-legs (macos-latest, sdist) in 2m24s (ID 161525793712)
✓ build in 45s (ID 161525794046)
✓ exercise-legs (macos-latest, wheel) in 2m4s (ID 161525794233)
✓ qualify-prepare in 22s (ID 161525795176)
✓ exercise-legs (ubuntu-latest, sdist) in 53s (ID 161525795284)
- stash (ID 161525795384)
✓ exercise-legs (ubuntu-latest, wheel) in 1m13s (ID 161525795557)
✓ qualify-ci / prepare in 17s (ID 161525796188)
- qualify-ci / release-core-floor-smoke (ID 161525796458)
- qualify-ci / docs-build (ID 161525796530)
* qualify-ci / test (3.12) (ID 161525797481)
  * Run tests (coverage leg)
✓ qualify-ci / build-core / build-core in 10m19s (ID 161525797957)
✓ qualify-ci / lint in 5m6s (ID 161525798063)
- qualify-ci / test-shard (ID 161525798119)
✓ qualify-ci / tutorial-tests in 50s (ID 161525798202)
✓ qualify-ci / perf-floors in 10m29s (ID 161525798784)
✓ qualify-ci / visual-test in 33m45s (ID 161525798965)
✓ qualify-ci / test (3.14) in 1h7m13s (ID 161525798966)
✓ qualify-ci / ace-page-group-isolation in 1m45s (ID 161525799049)
✓ qualify-ci / test (3.13) in 1h23m40s (ID 161525799172)
✓ identity in 1m7s (ID 161525837126)
✓ exercise in 28s (ID 161526808108)
Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0 Release · 52215736176
Triggered via workflow_dispatch about 44 minutes ago

JOBS
✓ exercise-legs (macos-latest, sdist) in 2m24s (ID 161525793712)
✓ build in 45s (ID 161525794046)
✓ exercise-legs (macos-latest, wheel) in 2m4s (ID 161525794233)
✓ qualify-prepare in 22s (ID 161525795176)
✓ exercise-legs (ubuntu-latest, sdist) in 53s (ID 161525795284)
- stash (ID 161525795384)
✓ exercise-legs (ubuntu-latest, wheel) in 1m13s (ID 161525795557)
✓ qualify-ci / prepare in 17s (ID 161525796188)
- qualify-ci / release-core-floor-smoke (ID 161525796458)
- qualify-ci / docs-build (ID 161525796530)
* qualify-ci / test (3.12) (ID 161525797481)
  * Run tests (coverage leg)
✓ qualify-ci / build-core / build-core in 10m19s (ID 161525797957)
✓ qualify-ci / lint in 5m6s (ID 161525798063)
- qualify-ci / test-shard (ID 161525798119)
✓ qualify-ci / tutorial-tests in 50s (ID 161525798202)
✓ qualify-ci / perf-floors in 10m29s (ID 161525798784)
✓ qualify-ci / visual-test in 33m45s (ID 161525798965)
✓ qualify-ci / test (3.14) in 1h7m13s (ID 161525798966)
✓ qualify-ci / ace-page-group-isolation in 1m45s (ID 161525799049)
✓ qualify-ci / test (3.13) in 1h23m40s (ID 161525799172)
✓ identity in 1m7s (ID 161525837126)
✓ exercise in 28s (ID 161526808108)
Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0 Release · 52215736176
Triggered via workflow_dispatch about 45 minutes ago

JOBS
✓ exercise-legs (macos-latest, sdist) in 2m24s (ID 161525793712)
✓ build in 45s (ID 161525794046)
✓ exercise-legs (macos-latest, wheel) in 2m4s (ID 161525794233)
✓ qualify-prepare in 22s (ID 161525795176)
✓ exercise-legs (ubuntu-latest, sdist) in 53s (ID 161525795284)
- stash (ID 161525795384)
✓ exercise-legs (ubuntu-latest, wheel) in 1m13s (ID 161525795557)
✓ qualify-ci / prepare in 17s (ID 161525796188)
- qualify-ci / release-core-floor-smoke (ID 161525796458)
- qualify-ci / docs-build (ID 161525796530)
* qualify-ci / test (3.12) (ID 161525797481)
  * Run tests (coverage leg)
✓ qualify-ci / build-core / build-core in 10m19s (ID 161525797957)
✓ qualify-ci / lint in 5m6s (ID 161525798063)
- qualify-ci / test-shard (ID 161525798119)
✓ qualify-ci / tutorial-tests in 50s (ID 161525798202)
✓ qualify-ci / perf-floors in 10m29s (ID 161525798784)
✓ qualify-ci / visual-test in 33m45s (ID 161525798965)
✓ qualify-ci / test (3.14) in 1h7m13s (ID 161525798966)
✓ qualify-ci / ace-page-group-isolation in 1m45s (ID 161525799049)
✓ qualify-ci / test (3.13) in 1h23m40s (ID 161525799172)
✓ identity in 1m7s (ID 161525837126)
✓ exercise in 28s (ID 161526808108)
Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0 Release · 52215736176
Triggered via workflow_dispatch about 46 minutes ago

JOBS
✓ exercise-legs (macos-latest, sdist) in 2m24s (ID 161525793712)
✓ build in 45s (ID 161525794046)
✓ exercise-legs (macos-latest, wheel) in 2m4s (ID 161525794233)
✓ qualify-prepare in 22s (ID 161525795176)
✓ exercise-legs (ubuntu-latest, sdist) in 53s (ID 161525795284)
- stash (ID 161525795384)
✓ exercise-legs (ubuntu-latest, wheel) in 1m13s (ID 161525795557)
✓ qualify-ci / prepare in 17s (ID 161525796188)
- qualify-ci / release-core-floor-smoke (ID 161525796458)
- qualify-ci / docs-build (ID 161525796530)
* qualify-ci / test (3.12) (ID 161525797481)
  * Run tests (coverage leg)
✓ qualify-ci / build-core / build-core in 10m19s (ID 161525797957)
✓ qualify-ci / lint in 5m6s (ID 161525798063)
- qualify-ci / test-shard (ID 161525798119)
✓ qualify-ci / tutorial-tests in 50s (ID 161525798202)
✓ qualify-ci / perf-floors in 10m29s (ID 161525798784)
✓ qualify-ci / visual-test in 33m45s (ID 161525798965)
✓ qualify-ci / test (3.14) in 1h7m13s (ID 161525798966)
✓ qualify-ci / ace-page-group-isolation in 1m45s (ID 161525799049)
✓ qualify-ci / test (3.13) in 1h23m40s (ID 161525799172)
✓ identity in 1m7s (ID 161525837126)
✓ exercise in 28s (ID 161526808108)
Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0 Release · 52215736176
Triggered via workflow_dispatch about 47 minutes ago

JOBS
✓ exercise-legs (macos-latest, sdist) in 2m24s (ID 161525793712)
✓ build in 45s (ID 161525794046)
✓ exercise-legs (macos-latest, wheel) in 2m4s (ID 161525794233)
✓ qualify-prepare in 22s (ID 161525795176)
✓ exercise-legs (ubuntu-latest, sdist) in 53s (ID 161525795284)
- stash (ID 161525795384)
✓ exercise-legs (ubuntu-latest, wheel) in 1m13s (ID 161525795557)
✓ qualify-ci / prepare in 17s (ID 161525796188)
- qualify-ci / release-core-floor-smoke (ID 161525796458)
- qualify-ci / docs-build (ID 161525796530)
* qualify-ci / test (3.12) (ID 161525797481)
  * Run tests (coverage leg)
✓ qualify-ci / build-core / build-core in 10m19s (ID 161525797957)
✓ qualify-ci / lint in 5m6s (ID 161525798063)
- qualify-ci / test-shard (ID 161525798119)
✓ qualify-ci / tutorial-tests in 50s (ID 161525798202)
✓ qualify-ci / perf-floors in 10m29s (ID 161525798784)
✓ qualify-ci / visual-test in 33m45s (ID 161525798965)
✓ qualify-ci / test (3.14) in 1h7m13s (ID 161525798966)
✓ qualify-ci / ace-page-group-isolation in 1m45s (ID 161525799049)
✓ qualify-ci / test (3.13) in 1h23m40s (ID 161525799172)
✓ identity in 1m7s (ID 161525837126)
✓ exercise in 28s (ID 161526808108)
Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0 Release · 52215736176
Triggered via workflow_dispatch about 48 minutes ago

JOBS
✓ exercise-legs (macos-latest, sdist) in 2m24s (ID 161525793712)
✓ build in 45s (ID 161525794046)
✓ exercise-legs (macos-latest, wheel) in 2m4s (ID 161525794233)
✓ qualify-prepare in 22s (ID 161525795176)
✓ exercise-legs (ubuntu-latest, sdist) in 53s (ID 161525795284)
- stash (ID 161525795384)
✓ exercise-legs (ubuntu-latest, wheel) in 1m13s (ID 161525795557)
✓ qualify-ci / prepare in 17s (ID 161525796188)
- qualify-ci / release-core-floor-smoke (ID 161525796458)
- qualify-ci / docs-build (ID 161525796530)
* qualify-ci / test (3.12) (ID 161525797481)
  * Run tests (coverage leg)
✓ qualify-ci / build-core / build-core in 10m19s (ID 161525797957)
✓ qualify-ci / lint in 5m6s (ID 161525798063)
- qualify-ci / test-shard (ID 161525798119)
✓ qualify-ci / tutorial-tests in 50s (ID 161525798202)
✓ qualify-ci / perf-floors in 10m29s (ID 161525798784)
✓ qualify-ci / visual-test in 33m45s (ID 161525798965)
✓ qualify-ci / test (3.14) in 1h7m13s (ID 161525798966)
✓ qualify-ci / ace-page-group-isolation in 1m45s (ID 161525799049)
✓ qualify-ci / test (3.13) in 1h23m40s (ID 161525799172)
✓ identity in 1m7s (ID 161525837126)
✓ exercise in 28s (ID 161526808108)
Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0 Release · 52215736176
Triggered via workflow_dispatch about 49 minutes ago

JOBS
✓ exercise-legs (macos-latest, sdist) in 2m24s (ID 161525793712)
✓ build in 45s (ID 161525794046)
✓ exercise-legs (macos-latest, wheel) in 2m4s (ID 161525794233)
✓ qualify-prepare in 22s (ID 161525795176)
✓ exercise-legs (ubuntu-latest, sdist) in 53s (ID 161525795284)
- stash (ID 161525795384)
✓ exercise-legs (ubuntu-latest, wheel) in 1m13s (ID 161525795557)
✓ qualify-ci / prepare in 17s (ID 161525796188)
- qualify-ci / release-core-floor-smoke (ID 161525796458)
- qualify-ci / docs-build (ID 161525796530)
* qualify-ci / test (3.12) (ID 161525797481)
  * Run tests (coverage leg)
✓ qualify-ci / build-core / build-core in 10m19s (ID 161525797957)
✓ qualify-ci / lint in 5m6s (ID 161525798063)
- qualify-ci / test-shard (ID 161525798119)
✓ qualify-ci / tutorial-tests in 50s (ID 161525798202)
✓ qualify-ci / perf-floors in 10m29s (ID 161525798784)
✓ qualify-ci / visual-test in 33m45s (ID 161525798965)
✓ qualify-ci / test (3.14) in 1h7m13s (ID 161525798966)
✓ qualify-ci / ace-page-group-isolation in 1m45s (ID 161525799049)
✓ qualify-ci / test (3.13) in 1h23m40s (ID 161525799172)
✓ identity in 1m7s (ID 161525837126)
✓ exercise in 28s (ID 161526808108)
Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0 Release · 52215736176
Triggered via workflow_dispatch about 50 minutes ago

JOBS
✓ exercise-legs (macos-latest, sdist) in 2m24s (ID 161525793712)
✓ build in 45s (ID 161525794046)
✓ exercise-legs (macos-latest, wheel) in 2m4s (ID 161525794233)
✓ qualify-prepare in 22s (ID 161525795176)
✓ exercise-legs (ubuntu-latest, sdist) in 53s (ID 161525795284)
- stash (ID 161525795384)
✓ exercise-legs (ubuntu-latest, wheel) in 1m13s (ID 161525795557)
✓ qualify-ci / prepare in 17s (ID 161525796188)
- qualify-ci / release-core-floor-smoke (ID 161525796458)
- qualify-ci / docs-build (ID 161525796530)
* qualify-ci / test (3.12) (ID 161525797481)
  * Run tests (coverage leg)
✓ qualify-ci / build-core / build-core in 10m19s (ID 161525797957)
✓ qualify-ci / lint in 5m6s (ID 161525798063)
- qualify-ci / test-shard (ID 161525798119)
✓ qualify-ci / tutorial-tests in 50s (ID 161525798202)
✓ qualify-ci / perf-floors in 10m29s (ID 161525798784)
✓ qualify-ci / visual-test in 33m45s (ID 161525798965)
✓ qualify-ci / test (3.14) in 1h7m13s (ID 161525798966)
✓ qualify-ci / ace-page-group-isolation in 1m45s (ID 161525799049)
✓ qualify-ci / test (3.13) in 1h23m40s (ID 161525799172)
✓ identity in 1m7s (ID 161525837126)
✓ exercise in 28s (ID 161526808108)
Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0 Release · 52215736176
Triggered via workflow_dispatch about 51 minutes ago

JOBS
✓ exercise-legs (macos-latest, sdist) in 2m24s (ID 161525793712)
✓ build in 45s (ID 161525794046)
✓ exercise-legs (macos-latest, wheel) in 2m4s (ID 161525794233)
✓ qualify-prepare in 22s (ID 161525795176)
✓ exercise-legs (ubuntu-latest, sdist) in 53s (ID 161525795284)
- stash (ID 161525795384)
✓ exercise-legs (ubuntu-latest, wheel) in 1m13s (ID 161525795557)
✓ qualify-ci / prepare in 17s (ID 161525796188)
- qualify-ci / release-core-floor-smoke (ID 161525796458)
- qualify-ci / docs-build (ID 161525796530)
* qualify-ci / test (3.12) (ID 161525797481)
  * Run tests (coverage leg)
✓ qualify-ci / build-core / build-core in 10m19s (ID 161525797957)
✓ qualify-ci / lint in 5m6s (ID 161525798063)
- qualify-ci / test-shard (ID 161525798119)
✓ qualify-ci / tutorial-tests in 50s (ID 161525798202)
✓ qualify-ci / perf-floors in 10m29s (ID 161525798784)
✓ qualify-ci / visual-test in 33m45s (ID 161525798965)
✓ qualify-ci / test (3.14) in 1h7m13s (ID 161525798966)
✓ qualify-ci / ace-page-group-isolation in 1m45s (ID 161525799049)
✓ qualify-ci / test (3.13) in 1h23m40s (ID 161525799172)
✓ identity in 1m7s (ID 161525837126)
✓ exercise in 28s (ID 161526808108)
Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0 Release · 52215736176
Triggered via workflow_dispatch about 52 minutes ago

JOBS
✓ exercise-legs (macos-latest, sdist) in 2m24s (ID 161525793712)
✓ build in 45s (ID 161525794046)
✓ exercise-legs (macos-latest, wheel) in 2m4s (ID 161525794233)
✓ qualify-prepare in 22s (ID 161525795176)
✓ exercise-legs (ubuntu-latest, sdist) in 53s (ID 161525795284)
- stash (ID 161525795384)
✓ exercise-legs (ubuntu-latest, wheel) in 1m13s (ID 161525795557)
✓ qualify-ci / prepare in 17s (ID 161525796188)
- qualify-ci / release-core-floor-smoke (ID 161525796458)
- qualify-ci / docs-build (ID 161525796530)
* qualify-ci / test (3.12) (ID 161525797481)
  * Run tests (coverage leg)
✓ qualify-ci / build-core / build-core in 10m19s (ID 161525797957)
✓ qualify-ci / lint in 5m6s (ID 161525798063)
- qualify-ci / test-shard (ID 161525798119)
✓ qualify-ci / tutorial-tests in 50s (ID 161525798202)
✓ qualify-ci / perf-floors in 10m29s (ID 161525798784)
✓ qualify-ci / visual-test in 33m45s (ID 161525798965)
✓ qualify-ci / test (3.14) in 1h7m13s (ID 161525798966)
✓ qualify-ci / ace-page-group-isolation in 1m45s (ID 161525799049)
✓ qualify-ci / test (3.13) in 1h23m40s (ID 161525799172)
✓ identity in 1m7s (ID 161525837126)
✓ exercise in 28s (ID 161526808108)
Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0 Release · 52215736176
Triggered via workflow_dispatch about 54 minutes ago

JOBS
✓ exercise-legs (macos-latest, sdist) in 2m24s (ID 161525793712)
✓ build in 45s (ID 161525794046)
✓ exercise-legs (macos-latest, wheel) in 2m4s (ID 161525794233)
✓ qualify-prepare in 22s (ID 161525795176)
✓ exercise-legs (ubuntu-latest, sdist) in 53s (ID 161525795284)
- stash (ID 161525795384)
✓ exercise-legs (ubuntu-latest, wheel) in 1m13s (ID 161525795557)
✓ qualify-ci / prepare in 17s (ID 161525796188)
- qualify-ci / release-core-floor-smoke (ID 161525796458)
- qualify-ci / docs-build (ID 161525796530)
* qualify-ci / test (3.12) (ID 161525797481)
  * Run tests (coverage leg)
✓ qualify-ci / build-core / build-core in 10m19s (ID 161525797957)
✓ qualify-ci / lint in 5m6s (ID 161525798063)
- qualify-ci / test-shard (ID 161525798119)
✓ qualify-ci / tutorial-tests in 50s (ID 161525798202)
✓ qualify-ci / perf-floors in 10m29s (ID 161525798784)
✓ qualify-ci / visual-test in 33m45s (ID 161525798965)
✓ qualify-ci / test (3.14) in 1h7m13s (ID 161525798966)
✓ qualify-ci / ace-page-group-isolation in 1m45s (ID 161525799049)
✓ qualify-ci / test (3.13) in 1h23m40s (ID 161525799172)
✓ identity in 1m7s (ID 161525837126)
✓ exercise in 28s (ID 161526808108)
Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0 Release · 52215736176
Triggered via workflow_dispatch about 55 minutes ago

JOBS
✓ exercise-legs (macos-latest, sdist) in 2m24s (ID 161525793712)
✓ build in 45s (ID 161525794046)
✓ exercise-legs (macos-latest, wheel) in 2m4s (ID 161525794233)
✓ qualify-prepare in 22s (ID 161525795176)
✓ exercise-legs (ubuntu-latest, sdist) in 53s (ID 161525795284)
- stash (ID 161525795384)
✓ exercise-legs (ubuntu-latest, wheel) in 1m13s (ID 161525795557)
✓ qualify-ci / prepare in 17s (ID 161525796188)
- qualify-ci / release-core-floor-smoke (ID 161525796458)
- qualify-ci / docs-build (ID 161525796530)
* qualify-ci / test (3.12) (ID 161525797481)
  * Run tests (coverage leg)
✓ qualify-ci / build-core / build-core in 10m19s (ID 161525797957)
✓ qualify-ci / lint in 5m6s (ID 161525798063)
- qualify-ci / test-shard (ID 161525798119)
✓ qualify-ci / tutorial-tests in 50s (ID 161525798202)
✓ qualify-ci / perf-floors in 10m29s (ID 161525798784)
✓ qualify-ci / visual-test in 33m45s (ID 161525798965)
✓ qualify-ci / test (3.14) in 1h7m13s (ID 161525798966)
✓ qualify-ci / ace-page-group-isolation in 1m45s (ID 161525799049)
✓ qualify-ci / test (3.13) in 1h23m40s (ID 161525799172)
✓ identity in 1m7s (ID 161525837126)
✓ exercise in 28s (ID 161526808108)
Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0 Release · 52215736176
Triggered via workflow_dispatch about 56 minutes ago

JOBS
✓ exercise-legs (macos-latest, sdist) in 2m24s (ID 161525793712)
✓ build in 45s (ID 161525794046)
✓ exercise-legs (macos-latest, wheel) in 2m4s (ID 161525794233)
✓ qualify-prepare in 22s (ID 161525795176)
✓ exercise-legs (ubuntu-latest, sdist) in 53s (ID 161525795284)
- stash (ID 161525795384)
✓ exercise-legs (ubuntu-latest, wheel) in 1m13s (ID 161525795557)
✓ qualify-ci / prepare in 17s (ID 161525796188)
- qualify-ci / release-core-floor-smoke (ID 161525796458)
- qualify-ci / docs-build (ID 161525796530)
* qualify-ci / test (3.12) (ID 161525797481)
  * Run tests (coverage leg)
✓ qualify-ci / build-core / build-core in 10m19s (ID 161525797957)
✓ qualify-ci / lint in 5m6s (ID 161525798063)
- qualify-ci / test-shard (ID 161525798119)
✓ qualify-ci / tutorial-tests in 50s (ID 161525798202)
✓ qualify-ci / perf-floors in 10m29s (ID 161525798784)
✓ qualify-ci / visual-test in 33m45s (ID 161525798965)
✓ qualify-ci / test (3.14) in 1h7m13s (ID 161525798966)
✓ qualify-ci / ace-page-group-isolation in 1m45s (ID 161525799049)
✓ qualify-ci / test (3.13) in 1h23m40s (ID 161525799172)
✓ identity in 1m7s (ID 161525837126)
✓ exercise in 28s (ID 161526808108)
Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0 Release · 52215736176
Triggered via workflow_dispatch about 57 minutes ago

JOBS
✓ exercise-legs (macos-latest, sdist) in 2m24s (ID 161525793712)
✓ build in 45s (ID 161525794046)
✓ exercise-legs (macos-latest, wheel) in 2m4s (ID 161525794233)
✓ qualify-prepare in 22s (ID 161525795176)
✓ exercise-legs (ubuntu-latest, sdist) in 53s (ID 161525795284)
- stash (ID 161525795384)
✓ exercise-legs (ubuntu-latest, wheel) in 1m13s (ID 161525795557)
✓ qualify-ci / prepare in 17s (ID 161525796188)
- qualify-ci / release-core-floor-smoke (ID 161525796458)
- qualify-ci / docs-build (ID 161525796530)
* qualify-ci / test (3.12) (ID 161525797481)
  * Run tests (coverage leg)
✓ qualify-ci / build-core / build-core in 10m19s (ID 161525797957)
✓ qualify-ci / lint in 5m6s (ID 161525798063)
- qualify-ci / test-shard (ID 161525798119)
✓ qualify-ci / tutorial-tests in 50s (ID 161525798202)
✓ qualify-ci / perf-floors in 10m29s (ID 161525798784)
✓ qualify-ci / visual-test in 33m45s (ID 161525798965)
✓ qualify-ci / test (3.14) in 1h7m13s (ID 161525798966)
✓ qualify-ci / ace-page-group-isolation in 1m45s (ID 161525799049)
✓ qualify-ci / test (3.13) in 1h23m40s (ID 161525799172)
✓ identity in 1m7s (ID 161525837126)
✓ exercise in 28s (ID 161526808108)
Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0 Release · 52215736176
Triggered via workflow_dispatch about 58 minutes ago

JOBS
✓ exercise-legs (macos-latest, sdist) in 2m24s (ID 161525793712)
✓ build in 45s (ID 161525794046)
✓ exercise-legs (macos-latest, wheel) in 2m4s (ID 161525794233)
✓ qualify-prepare in 22s (ID 161525795176)
✓ exercise-legs (ubuntu-latest, sdist) in 53s (ID 161525795284)
- stash (ID 161525795384)
✓ exercise-legs (ubuntu-latest, wheel) in 1m13s (ID 161525795557)
✓ qualify-ci / prepare in 17s (ID 161525796188)
- qualify-ci / release-core-floor-smoke (ID 161525796458)
- qualify-ci / docs-build (ID 161525796530)
* qualify-ci / test (3.12) (ID 161525797481)
  * Run tests (coverage leg)
✓ qualify-ci / build-core / build-core in 10m19s (ID 161525797957)
✓ qualify-ci / lint in 5m6s (ID 161525798063)
- qualify-ci / test-shard (ID 161525798119)
✓ qualify-ci / tutorial-tests in 50s (ID 161525798202)
✓ qualify-ci / perf-floors in 10m29s (ID 161525798784)
✓ qualify-ci / visual-test in 33m45s (ID 161525798965)
✓ qualify-ci / test (3.14) in 1h7m13s (ID 161525798966)
✓ qualify-ci / ace-page-group-isolation in 1m45s (ID 161525799049)
✓ qualify-ci / test (3.13) in 1h23m40s (ID 161525799172)
✓ identity in 1m7s (ID 161525837126)
✓ exercise in 28s (ID 161526808108)
Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0 Release · 52215736176
Triggered via workflow_dispatch about 59 minutes ago

JOBS
✓ exercise-legs (macos-latest, sdist) in 2m24s (ID 161525793712)
✓ build in 45s (ID 161525794046)
✓ exercise-legs (macos-latest, wheel) in 2m4s (ID 161525794233)
✓ qualify-prepare in 22s (ID 161525795176)
✓ exercise-legs (ubuntu-latest, sdist) in 53s (ID 161525795284)
- stash (ID 161525795384)
✓ exercise-legs (ubuntu-latest, wheel) in 1m13s (ID 161525795557)
✓ qualify-ci / prepare in 17s (ID 161525796188)
- qualify-ci / release-core-floor-smoke (ID 161525796458)
- qualify-ci / docs-build (ID 161525796530)
* qualify-ci / test (3.12) (ID 161525797481)
  * Run tests (coverage leg)
✓ qualify-ci / build-core / build-core in 10m19s (ID 161525797957)
✓ qualify-ci / lint in 5m6s (ID 161525798063)
- qualify-ci / test-shard (ID 161525798119)
✓ qualify-ci / tutorial-tests in 50s (ID 161525798202)
✓ qualify-ci / perf-floors in 10m29s (ID 161525798784)
✓ qualify-ci / visual-test in 33m45s (ID 161525798965)
✓ qualify-ci / test (3.14) in 1h7m13s (ID 161525798966)
✓ qualify-ci / ace-page-group-isolation in 1m45s (ID 161525799049)
✓ qualify-ci / test (3.13) in 1h23m40s (ID 161525799172)
✓ identity in 1m7s (ID 161525837126)
✓ exercise in 28s (ID 161526808108)
Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0 Release · 52215736176
Triggered via workflow_dispatch about 1 hour ago

JOBS
✓ exercise-legs (macos-latest, sdist) in 2m24s (ID 161525793712)
✓ build in 45s (ID 161525794046)
✓ exercise-legs (macos-latest, wheel) in 2m4s (ID 161525794233)
✓ qualify-prepare in 22s (ID 161525795176)
✓ exercise-legs (ubuntu-latest, sdist) in 53s (ID 161525795284)
- stash (ID 161525795384)
✓ exercise-legs (ubuntu-latest, wheel) in 1m13s (ID 161525795557)
✓ qualify-ci / prepare in 17s (ID 161525796188)
- qualify-ci / release-core-floor-smoke (ID 161525796458)
- qualify-ci / docs-build (ID 161525796530)
* qualify-ci / test (3.12) (ID 161525797481)
  * Run tests (coverage leg)
✓ qualify-ci / build-core / build-core in 10m19s (ID 161525797957)
✓ qualify-ci / lint in 5m6s (ID 161525798063)
- qualify-ci / test-shard (ID 161525798119)
✓ qualify-ci / tutorial-tests in 50s (ID 161525798202)
✓ qualify-ci / perf-floors in 10m29s (ID 161525798784)
✓ qualify-ci / visual-test in 33m45s (ID 161525798965)
✓ qualify-ci / test (3.14) in 1h7m13s (ID 161525798966)
✓ qualify-ci / ace-page-group-isolation in 1m45s (ID 161525799049)
✓ qualify-ci / test (3.13) in 1h23m40s (ID 161525799172)
✓ identity in 1m7s (ID 161525837126)
✓ exercise in 28s (ID 161526808108)
Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0 Release · 52215736176
Triggered via workflow_dispatch about 1 hour ago

JOBS
✓ exercise-legs (macos-latest, sdist) in 2m24s (ID 161525793712)
✓ build in 45s (ID 161525794046)
✓ exercise-legs (macos-latest, wheel) in 2m4s (ID 161525794233)
✓ qualify-prepare in 22s (ID 161525795176)
✓ exercise-legs (ubuntu-latest, sdist) in 53s (ID 161525795284)
- stash (ID 161525795384)
✓ exercise-legs (ubuntu-latest, wheel) in 1m13s (ID 161525795557)
✓ qualify-ci / prepare in 17s (ID 161525796188)
- qualify-ci / release-core-floor-smoke (ID 161525796458)
- qualify-ci / docs-build (ID 161525796530)
* qualify-ci / test (3.12) (ID 161525797481)
  * Run tests (coverage leg)
✓ qualify-ci / build-core / build-core in 10m19s (ID 161525797957)
✓ qualify-ci / lint in 5m6s (ID 161525798063)
- qualify-ci / test-shard (ID 161525798119)
✓ qualify-ci / tutorial-tests in 50s (ID 161525798202)
✓ qualify-ci / perf-floors in 10m29s (ID 161525798784)
✓ qualify-ci / visual-test in 33m45s (ID 161525798965)
✓ qualify-ci / test (3.14) in 1h7m13s (ID 161525798966)
✓ qualify-ci / ace-page-group-isolation in 1m45s (ID 161525799049)
✓ qualify-ci / test (3.13) in 1h23m40s (ID 161525799172)
✓ identity in 1m7s (ID 161525837126)
✓ exercise in 28s (ID 161526808108)
Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0 Release · 52215736176
Triggered via workflow_dispatch about 1 hour ago

JOBS
✓ exercise-legs (macos-latest, sdist) in 2m24s (ID 161525793712)
✓ build in 45s (ID 161525794046)
✓ exercise-legs (macos-latest, wheel) in 2m4s (ID 161525794233)
✓ qualify-prepare in 22s (ID 161525795176)
✓ exercise-legs (ubuntu-latest, sdist) in 53s (ID 161525795284)
- stash (ID 161525795384)
✓ exercise-legs (ubuntu-latest, wheel) in 1m13s (ID 161525795557)
✓ qualify-ci / prepare in 17s (ID 161525796188)
- qualify-ci / release-core-floor-smoke (ID 161525796458)
- qualify-ci / docs-build (ID 161525796530)
* qualify-ci / test (3.12) (ID 161525797481)
  * Run tests (coverage leg)
✓ qualify-ci / build-core / build-core in 10m19s (ID 161525797957)
✓ qualify-ci / lint in 5m6s (ID 161525798063)
- qualify-ci / test-shard (ID 161525798119)
✓ qualify-ci / tutorial-tests in 50s (ID 161525798202)
✓ qualify-ci / perf-floors in 10m29s (ID 161525798784)
✓ qualify-ci / visual-test in 33m45s (ID 161525798965)
✓ qualify-ci / test (3.14) in 1h7m13s (ID 161525798966)
✓ qualify-ci / ace-page-group-isolation in 1m45s (ID 161525799049)
✓ qualify-ci / test (3.13) in 1h23m40s (ID 161525799172)
✓ identity in 1m7s (ID 161525837126)
✓ exercise in 28s (ID 161526808108)
Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0 Release · 52215736176
Triggered via workflow_dispatch about 1 hour ago

JOBS
✓ exercise-legs (macos-latest, sdist) in 2m24s (ID 161525793712)
✓ build in 45s (ID 161525794046)
✓ exercise-legs (macos-latest, wheel) in 2m4s (ID 161525794233)
✓ qualify-prepare in 22s (ID 161525795176)
✓ exercise-legs (ubuntu-latest, sdist) in 53s (ID 161525795284)
- stash (ID 161525795384)
✓ exercise-legs (ubuntu-latest, wheel) in 1m13s (ID 161525795557)
✓ qualify-ci / prepare in 17s (ID 161525796188)
- qualify-ci / release-core-floor-smoke (ID 161525796458)
- qualify-ci / docs-build (ID 161525796530)
* qualify-ci / test (3.12) (ID 161525797481)
  * Run tests (coverage leg)
✓ qualify-ci / build-core / build-core in 10m19s (ID 161525797957)
✓ qualify-ci / lint in 5m6s (ID 161525798063)
- qualify-ci / test-shard (ID 161525798119)
✓ qualify-ci / tutorial-tests in 50s (ID 161525798202)
✓ qualify-ci / perf-floors in 10m29s (ID 161525798784)
✓ qualify-ci / visual-test in 33m45s (ID 161525798965)
✓ qualify-ci / test (3.14) in 1h7m13s (ID 161525798966)
✓ qualify-ci / ace-page-group-isolation in 1m45s (ID 161525799049)
✓ qualify-ci / test (3.13) in 1h23m40s (ID 161525799172)
✓ identity in 1m7s (ID 161525837126)
✓ exercise in 28s (ID 161526808108)
Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0 Release · 52215736176
Triggered via workflow_dispatch about 1 hour ago

JOBS
✓ exercise-legs (macos-latest, sdist) in 2m24s (ID 161525793712)
✓ build in 45s (ID 161525794046)
✓ exercise-legs (macos-latest, wheel) in 2m4s (ID 161525794233)
✓ qualify-prepare in 22s (ID 161525795176)
✓ exercise-legs (ubuntu-latest, sdist) in 53s (ID 161525795284)
- stash (ID 161525795384)
✓ exercise-legs (ubuntu-latest, wheel) in 1m13s (ID 161525795557)
✓ qualify-ci / prepare in 17s (ID 161525796188)
- qualify-ci / release-core-floor-smoke (ID 161525796458)
- qualify-ci / docs-build (ID 161525796530)
* qualify-ci / test (3.12) (ID 161525797481)
  * Run tests (coverage leg)
✓ qualify-ci / build-core / build-core in 10m19s (ID 161525797957)
✓ qualify-ci / lint in 5m6s (ID 161525798063)
- qualify-ci / test-shard (ID 161525798119)
✓ qualify-ci / tutorial-tests in 50s (ID 161525798202)
✓ qualify-ci / perf-floors in 10m29s (ID 161525798784)
✓ qualify-ci / visual-test in 33m45s (ID 161525798965)
✓ qualify-ci / test (3.14) in 1h7m13s (ID 161525798966)
✓ qualify-ci / ace-page-group-isolation in 1m45s (ID 161525799049)
✓ qualify-ci / test (3.13) in 1h23m40s (ID 161525799172)
✓ identity in 1m7s (ID 161525837126)
✓ exercise in 28s (ID 161526808108)
Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0 Release · 52215736176
Triggered via workflow_dispatch about 1 hour ago

JOBS
✓ exercise-legs (macos-latest, sdist) in 2m24s (ID 161525793712)
✓ build in 45s (ID 161525794046)
✓ exercise-legs (macos-latest, wheel) in 2m4s (ID 161525794233)
✓ qualify-prepare in 22s (ID 161525795176)
✓ exercise-legs (ubuntu-latest, sdist) in 53s (ID 161525795284)
- stash (ID 161525795384)
✓ exercise-legs (ubuntu-latest, wheel) in 1m13s (ID 161525795557)
✓ qualify-ci / prepare in 17s (ID 161525796188)
- qualify-ci / release-core-floor-smoke (ID 161525796458)
- qualify-ci / docs-build (ID 161525796530)
* qualify-ci / test (3.12) (ID 161525797481)
  * Run tests (coverage leg)
✓ qualify-ci / build-core / build-core in 10m19s (ID 161525797957)
✓ qualify-ci / lint in 5m6s (ID 161525798063)
- qualify-ci / test-shard (ID 161525798119)
✓ qualify-ci / tutorial-tests in 50s (ID 161525798202)
✓ qualify-ci / perf-floors in 10m29s (ID 161525798784)
✓ qualify-ci / visual-test in 33m45s (ID 161525798965)
✓ qualify-ci / test (3.14) in 1h7m13s (ID 161525798966)
✓ qualify-ci / ace-page-group-isolation in 1m45s (ID 161525799049)
✓ qualify-ci / test (3.13) in 1h23m40s (ID 161525799172)
✓ identity in 1m7s (ID 161525837126)
✓ exercise in 28s (ID 161526808108)
Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0 Release · 52215736176
Triggered via workflow_dispatch about 1 hour ago

JOBS
✓ exercise-legs (macos-latest, sdist) in 2m24s (ID 161525793712)
✓ build in 45s (ID 161525794046)
✓ exercise-legs (macos-latest, wheel) in 2m4s (ID 161525794233)
✓ qualify-prepare in 22s (ID 161525795176)
✓ exercise-legs (ubuntu-latest, sdist) in 53s (ID 161525795284)
- stash (ID 161525795384)
✓ exercise-legs (ubuntu-latest, wheel) in 1m13s (ID 161525795557)
✓ qualify-ci / prepare in 17s (ID 161525796188)
- qualify-ci / release-core-floor-smoke (ID 161525796458)
- qualify-ci / docs-build (ID 161525796530)
* qualify-ci / test (3.12) (ID 161525797481)
  * Run tests (coverage leg)
✓ qualify-ci / build-core / build-core in 10m19s (ID 161525797957)
✓ qualify-ci / lint in 5m6s (ID 161525798063)
- qualify-ci / test-shard (ID 161525798119)
✓ qualify-ci / tutorial-tests in 50s (ID 161525798202)
✓ qualify-ci / perf-floors in 10m29s (ID 161525798784)
✓ qualify-ci / visual-test in 33m45s (ID 161525798965)
✓ qualify-ci / test (3.14) in 1h7m13s (ID 161525798966)
✓ qualify-ci / ace-page-group-isolation in 1m45s (ID 161525799049)
✓ qualify-ci / test (3.13) in 1h23m40s (ID 161525799172)
✓ identity in 1m7s (ID 161525837126)
✓ exercise in 28s (ID 161526808108)
Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0 Release · 52215736176
Triggered via workflow_dispatch about 1 hour ago

JOBS
✓ exercise-legs (macos-latest, sdist) in 2m24s (ID 161525793712)
✓ build in 45s (ID 161525794046)
✓ exercise-legs (macos-latest, wheel) in 2m4s (ID 161525794233)
✓ qualify-prepare in 22s (ID 161525795176)
✓ exercise-legs (ubuntu-latest, sdist) in 53s (ID 161525795284)
- stash (ID 161525795384)
✓ exercise-legs (ubuntu-latest, wheel) in 1m13s (ID 161525795557)
✓ qualify-ci / prepare in 17s (ID 161525796188)
- qualify-ci / release-core-floor-smoke (ID 161525796458)
- qualify-ci / docs-build (ID 161525796530)
* qualify-ci / test (3.12) (ID 161525797481)
  * Run tests (coverage leg)
✓ qualify-ci / build-core / build-core in 10m19s (ID 161525797957)
✓ qualify-ci / lint in 5m6s (ID 161525798063)
- qualify-ci / test-shard (ID 161525798119)
✓ qualify-ci / tutorial-tests in 50s (ID 161525798202)
✓ qualify-ci / perf-floors in 10m29s (ID 161525798784)
✓ qualify-ci / visual-test in 33m45s (ID 161525798965)
✓ qualify-ci / test (3.14) in 1h7m13s (ID 161525798966)
✓ qualify-ci / ace-page-group-isolation in 1m45s (ID 161525799049)
✓ qualify-ci / test (3.13) in 1h23m40s (ID 161525799172)
✓ identity in 1m7s (ID 161525837126)
✓ exercise in 28s (ID 161526808108)
Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0 Release · 52215736176
Triggered via workflow_dispatch about 1 hour ago

JOBS
✓ exercise-legs (macos-latest, sdist) in 2m24s (ID 161525793712)
✓ build in 45s (ID 161525794046)
✓ exercise-legs (macos-latest, wheel) in 2m4s (ID 161525794233)
✓ qualify-prepare in 22s (ID 161525795176)
✓ exercise-legs (ubuntu-latest, sdist) in 53s (ID 161525795284)
- stash (ID 161525795384)
✓ exercise-legs (ubuntu-latest, wheel) in 1m13s (ID 161525795557)
✓ qualify-ci / prepare in 17s (ID 161525796188)
- qualify-ci / release-core-floor-smoke (ID 161525796458)
- qualify-ci / docs-build (ID 161525796530)
* qualify-ci / test (3.12) (ID 161525797481)
  * Run tests (coverage leg)
✓ qualify-ci / build-core / build-core in 10m19s (ID 161525797957)
✓ qualify-ci / lint in 5m6s (ID 161525798063)
- qualify-ci / test-shard (ID 161525798119)
✓ qualify-ci / tutorial-tests in 50s (ID 161525798202)
✓ qualify-ci / perf-floors in 10m29s (ID 161525798784)
✓ qualify-ci / visual-test in 33m45s (ID 161525798965)
✓ qualify-ci / test (3.14) in 1h7m13s (ID 161525798966)
✓ qualify-ci / ace-page-group-isolation in 1m45s (ID 161525799049)
✓ qualify-ci / test (3.13) in 1h23m40s (ID 161525799172)
✓ identity in 1m7s (ID 161525837126)
✓ exercise in 28s (ID 161526808108)
Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0 Release · 52215736176
Triggered via workflow_dispatch about 1 hour ago

JOBS
✓ exercise-legs (macos-latest, sdist) in 2m24s (ID 161525793712)
✓ build in 45s (ID 161525794046)
✓ exercise-legs (macos-latest, wheel) in 2m4s (ID 161525794233)
✓ qualify-prepare in 22s (ID 161525795176)
✓ exercise-legs (ubuntu-latest, sdist) in 53s (ID 161525795284)
- stash (ID 161525795384)
✓ exercise-legs (ubuntu-latest, wheel) in 1m13s (ID 161525795557)
✓ qualify-ci / prepare in 17s (ID 161525796188)
- qualify-ci / release-core-floor-smoke (ID 161525796458)
- qualify-ci / docs-build (ID 161525796530)
* qualify-ci / test (3.12) (ID 161525797481)
  * Run tests (coverage leg)
✓ qualify-ci / build-core / build-core in 10m19s (ID 161525797957)
✓ qualify-ci / lint in 5m6s (ID 161525798063)
- qualify-ci / test-shard (ID 161525798119)
✓ qualify-ci / tutorial-tests in 50s (ID 161525798202)
✓ qualify-ci / perf-floors in 10m29s (ID 161525798784)
✓ qualify-ci / visual-test in 33m45s (ID 161525798965)
✓ qualify-ci / test (3.14) in 1h7m13s (ID 161525798966)
✓ qualify-ci / ace-page-group-isolation in 1m45s (ID 161525799049)
✓ qualify-ci / test (3.13) in 1h23m40s (ID 161525799172)
✓ identity in 1m7s (ID 161525837126)
✓ exercise in 28s (ID 161526808108)
Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0 Release · 52215736176
Triggered via workflow_dispatch about 1 hour ago

JOBS
✓ exercise-legs (macos-latest, sdist) in 2m24s (ID 161525793712)
✓ build in 45s (ID 161525794046)
✓ exercise-legs (macos-latest, wheel) in 2m4s (ID 161525794233)
✓ qualify-prepare in 22s (ID 161525795176)
✓ exercise-legs (ubuntu-latest, sdist) in 53s (ID 161525795284)
- stash (ID 161525795384)
✓ exercise-legs (ubuntu-latest, wheel) in 1m13s (ID 161525795557)
✓ qualify-ci / prepare in 17s (ID 161525796188)
- qualify-ci / release-core-floor-smoke (ID 161525796458)
- qualify-ci / docs-build (ID 161525796530)
* qualify-ci / test (3.12) (ID 161525797481)
  * Run tests (coverage leg)
✓ qualify-ci / build-core / build-core in 10m19s (ID 161525797957)
✓ qualify-ci / lint in 5m6s (ID 161525798063)
- qualify-ci / test-shard (ID 161525798119)
✓ qualify-ci / tutorial-tests in 50s (ID 161525798202)
✓ qualify-ci / perf-floors in 10m29s (ID 161525798784)
✓ qualify-ci / visual-test in 33m45s (ID 161525798965)
✓ qualify-ci / test (3.14) in 1h7m13s (ID 161525798966)
✓ qualify-ci / ace-page-group-isolation in 1m45s (ID 161525799049)
✓ qualify-ci / test (3.13) in 1h23m40s (ID 161525799172)
✓ identity in 1m7s (ID 161525837126)
✓ exercise in 28s (ID 161526808108)
Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0 Release · 52215736176
Triggered via workflow_dispatch about 1 hour ago

JOBS
✓ exercise-legs (macos-latest, sdist) in 2m24s (ID 161525793712)
✓ build in 45s (ID 161525794046)
✓ exercise-legs (macos-latest, wheel) in 2m4s (ID 161525794233)
✓ qualify-prepare in 22s (ID 161525795176)
✓ exercise-legs (ubuntu-latest, sdist) in 53s (ID 161525795284)
- stash (ID 161525795384)
✓ exercise-legs (ubuntu-latest, wheel) in 1m13s (ID 161525795557)
✓ qualify-ci / prepare in 17s (ID 161525796188)
- qualify-ci / release-core-floor-smoke (ID 161525796458)
- qualify-ci / docs-build (ID 161525796530)
* qualify-ci / test (3.12) (ID 161525797481)
  * Run tests (coverage leg)
✓ qualify-ci / build-core / build-core in 10m19s (ID 161525797957)
✓ qualify-ci / lint in 5m6s (ID 161525798063)
- qualify-ci / test-shard (ID 161525798119)
✓ qualify-ci / tutorial-tests in 50s (ID 161525798202)
✓ qualify-ci / perf-floors in 10m29s (ID 161525798784)
✓ qualify-ci / visual-test in 33m45s (ID 161525798965)
✓ qualify-ci / test (3.14) in 1h7m13s (ID 161525798966)
✓ qualify-ci / ace-page-group-isolation in 1m45s (ID 161525799049)
✓ qualify-ci / test (3.13) in 1h23m40s (ID 161525799172)
✓ identity in 1m7s (ID 161525837126)
✓ exercise in 28s (ID 161526808108)
Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0 Release · 52215736176
Triggered via workflow_dispatch about 1 hour ago

JOBS
✓ exercise-legs (macos-latest, sdist) in 2m24s (ID 161525793712)
✓ build in 45s (ID 161525794046)
✓ exercise-legs (macos-latest, wheel) in 2m4s (ID 161525794233)
✓ qualify-prepare in 22s (ID 161525795176)
✓ exercise-legs (ubuntu-latest, sdist) in 53s (ID 161525795284)
- stash (ID 161525795384)
✓ exercise-legs (ubuntu-latest, wheel) in 1m13s (ID 161525795557)
✓ qualify-ci / prepare in 17s (ID 161525796188)
- qualify-ci / release-core-floor-smoke (ID 161525796458)
- qualify-ci / docs-build (ID 161525796530)
* qualify-ci / test (3.12) (ID 161525797481)
  * Run tests (coverage leg)
✓ qualify-ci / build-core / build-core in 10m19s (ID 161525797957)
✓ qualify-ci / lint in 5m6s (ID 161525798063)
- qualify-ci / test-shard (ID 161525798119)
✓ qualify-ci / tutorial-tests in 50s (ID 161525798202)
✓ qualify-ci / perf-floors in 10m29s (ID 161525798784)
✓ qualify-ci / visual-test in 33m45s (ID 161525798965)
✓ qualify-ci / test (3.14) in 1h7m13s (ID 161525798966)
✓ qualify-ci / ace-page-group-isolation in 1m45s (ID 161525799049)
✓ qualify-ci / test (3.13) in 1h23m40s (ID 161525799172)
✓ identity in 1m7s (ID 161525837126)
✓ exercise in 28s (ID 161526808108)
Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0 Release · 52215736176
Triggered via workflow_dispatch about 1 hour ago

JOBS
✓ exercise-legs (macos-latest, sdist) in 2m24s (ID 161525793712)
✓ build in 45s (ID 161525794046)
✓ exercise-legs (macos-latest, wheel) in 2m4s (ID 161525794233)
✓ qualify-prepare in 22s (ID 161525795176)
✓ exercise-legs (ubuntu-latest, sdist) in 53s (ID 161525795284)
- stash (ID 161525795384)
✓ exercise-legs (ubuntu-latest, wheel) in 1m13s (ID 161525795557)
✓ qualify-ci / prepare in 17s (ID 161525796188)
- qualify-ci / release-core-floor-smoke (ID 161525796458)
- qualify-ci / docs-build (ID 161525796530)
* qualify-ci / test (3.12) (ID 161525797481)
  * Run tests (coverage leg)
✓ qualify-ci / build-core / build-core in 10m19s (ID 161525797957)
✓ qualify-ci / lint in 5m6s (ID 161525798063)
- qualify-ci / test-shard (ID 161525798119)
✓ qualify-ci / tutorial-tests in 50s (ID 161525798202)
✓ qualify-ci / perf-floors in 10m29s (ID 161525798784)
✓ qualify-ci / visual-test in 33m45s (ID 161525798965)
✓ qualify-ci / test (3.14) in 1h7m13s (ID 161525798966)
✓ qualify-ci / ace-page-group-isolation in 1m45s (ID 161525799049)
✓ qualify-ci / test (3.13) in 1h23m40s (ID 161525799172)
✓ identity in 1m7s (ID 161525837126)
✓ exercise in 28s (ID 161526808108)
Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0 Release · 52215736176
Triggered via workflow_dispatch about 1 hour ago

JOBS
✓ exercise-legs (macos-latest, sdist) in 2m24s (ID 161525793712)
✓ build in 45s (ID 161525794046)
✓ exercise-legs (macos-latest, wheel) in 2m4s (ID 161525794233)
✓ qualify-prepare in 22s (ID 161525795176)
✓ exercise-legs (ubuntu-latest, sdist) in 53s (ID 161525795284)
- stash (ID 161525795384)
✓ exercise-legs (ubuntu-latest, wheel) in 1m13s (ID 161525795557)
✓ qualify-ci / prepare in 17s (ID 161525796188)
- qualify-ci / release-core-floor-smoke (ID 161525796458)
- qualify-ci / docs-build (ID 161525796530)
* qualify-ci / test (3.12) (ID 161525797481)
  * Run tests (coverage leg)
✓ qualify-ci / build-core / build-core in 10m19s (ID 161525797957)
✓ qualify-ci / lint in 5m6s (ID 161525798063)
- qualify-ci / test-shard (ID 161525798119)
✓ qualify-ci / tutorial-tests in 50s (ID 161525798202)
✓ qualify-ci / perf-floors in 10m29s (ID 161525798784)
✓ qualify-ci / visual-test in 33m45s (ID 161525798965)
✓ qualify-ci / test (3.14) in 1h7m13s (ID 161525798966)
✓ qualify-ci / ace-page-group-isolation in 1m45s (ID 161525799049)
✓ qualify-ci / test (3.13) in 1h23m40s (ID 161525799172)
✓ identity in 1m7s (ID 161525837126)
✓ exercise in 28s (ID 161526808108)
Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0 Release · 52215736176
Triggered via workflow_dispatch about 1 hour ago

JOBS
✓ exercise-legs (macos-latest, sdist) in 2m24s (ID 161525793712)
✓ build in 45s (ID 161525794046)
✓ exercise-legs (macos-latest, wheel) in 2m4s (ID 161525794233)
✓ qualify-prepare in 22s (ID 161525795176)
✓ exercise-legs (ubuntu-latest, sdist) in 53s (ID 161525795284)
- stash (ID 161525795384)
✓ exercise-legs (ubuntu-latest, wheel) in 1m13s (ID 161525795557)
✓ qualify-ci / prepare in 17s (ID 161525796188)
- qualify-ci / release-core-floor-smoke (ID 161525796458)
- qualify-ci / docs-build (ID 161525796530)
* qualify-ci / test (3.12) (ID 161525797481)
  * Run tests (coverage leg)
✓ qualify-ci / build-core / build-core in 10m19s (ID 161525797957)
✓ qualify-ci / lint in 5m6s (ID 161525798063)
- qualify-ci / test-shard (ID 161525798119)
✓ qualify-ci / tutorial-tests in 50s (ID 161525798202)
✓ qualify-ci / perf-floors in 10m29s (ID 161525798784)
✓ qualify-ci / visual-test in 33m45s (ID 161525798965)
✓ qualify-ci / test (3.14) in 1h7m13s (ID 161525798966)
✓ qualify-ci / ace-page-group-isolation in 1m45s (ID 161525799049)
✓ qualify-ci / test (3.13) in 1h23m40s (ID 161525799172)
✓ identity in 1m7s (ID 161525837126)
✓ exercise in 28s (ID 161526808108)
Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0 Release · 52215736176
Triggered via workflow_dispatch about 1 hour ago

JOBS
✓ exercise-legs (macos-latest, sdist) in 2m24s (ID 161525793712)
✓ build in 45s (ID 161525794046)
✓ exercise-legs (macos-latest, wheel) in 2m4s (ID 161525794233)
✓ qualify-prepare in 22s (ID 161525795176)
✓ exercise-legs (ubuntu-latest, sdist) in 53s (ID 161525795284)
- stash (ID 161525795384)
✓ exercise-legs (ubuntu-latest, wheel) in 1m13s (ID 161525795557)
✓ qualify-ci / prepare in 17s (ID 161525796188)
- qualify-ci / release-core-floor-smoke (ID 161525796458)
- qualify-ci / docs-build (ID 161525796530)
* qualify-ci / test (3.12) (ID 161525797481)
  * Run tests (coverage leg)
✓ qualify-ci / build-core / build-core in 10m19s (ID 161525797957)
✓ qualify-ci / lint in 5m6s (ID 161525798063)
- qualify-ci / test-shard (ID 161525798119)
✓ qualify-ci / tutorial-tests in 50s (ID 161525798202)
✓ qualify-ci / perf-floors in 10m29s (ID 161525798784)
✓ qualify-ci / visual-test in 33m45s (ID 161525798965)
✓ qualify-ci / test (3.14) in 1h7m13s (ID 161525798966)
✓ qualify-ci / ace-page-group-isolation in 1m45s (ID 161525799049)
✓ qualify-ci / test (3.13) in 1h23m40s (ID 161525799172)
✓ identity in 1m7s (ID 161525837126)
✓ exercise in 28s (ID 161526808108)
Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0 Release · 52215736176
Triggered via workflow_dispatch about 1 hour ago

JOBS
✓ exercise-legs (macos-latest, sdist) in 2m24s (ID 161525793712)
✓ build in 45s (ID 161525794046)
✓ exercise-legs (macos-latest, wheel) in 2m4s (ID 161525794233)
✓ qualify-prepare in 22s (ID 161525795176)
✓ exercise-legs (ubuntu-latest, sdist) in 53s (ID 161525795284)
- stash (ID 161525795384)
✓ exercise-legs (ubuntu-latest, wheel) in 1m13s (ID 161525795557)
✓ qualify-ci / prepare in 17s (ID 161525796188)
- qualify-ci / release-core-floor-smoke (ID 161525796458)
- qualify-ci / docs-build (ID 161525796530)
* qualify-ci / test (3.12) (ID 161525797481)
  * Run tests (coverage leg)
✓ qualify-ci / build-core / build-core in 10m19s (ID 161525797957)
✓ qualify-ci / lint in 5m6s (ID 161525798063)
- qualify-ci / test-shard (ID 161525798119)
✓ qualify-ci / tutorial-tests in 50s (ID 161525798202)
✓ qualify-ci / perf-floors in 10m29s (ID 161525798784)
✓ qualify-ci / visual-test in 33m45s (ID 161525798965)
✓ qualify-ci / test (3.14) in 1h7m13s (ID 161525798966)
✓ qualify-ci / ace-page-group-isolation in 1m45s (ID 161525799049)
✓ qualify-ci / test (3.13) in 1h23m40s (ID 161525799172)
✓ identity in 1m7s (ID 161525837126)
✓ exercise in 28s (ID 161526808108)
Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0 Release · 52215736176
Triggered via workflow_dispatch about 1 hour ago

JOBS
✓ exercise-legs (macos-latest, sdist) in 2m24s (ID 161525793712)
✓ build in 45s (ID 161525794046)
✓ exercise-legs (macos-latest, wheel) in 2m4s (ID 161525794233)
✓ qualify-prepare in 22s (ID 161525795176)
✓ exercise-legs (ubuntu-latest, sdist) in 53s (ID 161525795284)
- stash (ID 161525795384)
✓ exercise-legs (ubuntu-latest, wheel) in 1m13s (ID 161525795557)
✓ qualify-ci / prepare in 17s (ID 161525796188)
- qualify-ci / release-core-floor-smoke (ID 161525796458)
- qualify-ci / docs-build (ID 161525796530)
* qualify-ci / test (3.12) (ID 161525797481)
  * Run tests (coverage leg)
✓ qualify-ci / build-core / build-core in 10m19s (ID 161525797957)
✓ qualify-ci / lint in 5m6s (ID 161525798063)
- qualify-ci / test-shard (ID 161525798119)
✓ qualify-ci / tutorial-tests in 50s (ID 161525798202)
✓ qualify-ci / perf-floors in 10m29s (ID 161525798784)
✓ qualify-ci / visual-test in 33m45s (ID 161525798965)
✓ qualify-ci / test (3.14) in 1h7m13s (ID 161525798966)
✓ qualify-ci / ace-page-group-isolation in 1m45s (ID 161525799049)
✓ qualify-ci / test (3.13) in 1h23m40s (ID 161525799172)
✓ identity in 1m7s (ID 161525837126)
✓ exercise in 28s (ID 161526808108)
Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0 Release · 52215736176
Triggered via workflow_dispatch about 1 hour ago

JOBS
✓ exercise-legs (macos-latest, sdist) in 2m24s (ID 161525793712)
✓ build in 45s (ID 161525794046)
✓ exercise-legs (macos-latest, wheel) in 2m4s (ID 161525794233)
✓ qualify-prepare in 22s (ID 161525795176)
✓ exercise-legs (ubuntu-latest, sdist) in 53s (ID 161525795284)
- stash (ID 161525795384)
✓ exercise-legs (ubuntu-latest, wheel) in 1m13s (ID 161525795557)
✓ qualify-ci / prepare in 17s (ID 161525796188)
- qualify-ci / release-core-floor-smoke (ID 161525796458)
- qualify-ci / docs-build (ID 161525796530)
* qualify-ci / test (3.12) (ID 161525797481)
  * Run tests (coverage leg)
✓ qualify-ci / build-core / build-core in 10m19s (ID 161525797957)
✓ qualify-ci / lint in 5m6s (ID 161525798063)
- qualify-ci / test-shard (ID 161525798119)
✓ qualify-ci / tutorial-tests in 50s (ID 161525798202)
✓ qualify-ci / perf-floors in 10m29s (ID 161525798784)
✓ qualify-ci / visual-test in 33m45s (ID 161525798965)
✓ qualify-ci / test (3.14) in 1h7m13s (ID 161525798966)
✓ qualify-ci / ace-page-group-isolation in 1m45s (ID 161525799049)
✓ qualify-ci / test (3.13) in 1h23m40s (ID 161525799172)
✓ identity in 1m7s (ID 161525837126)
✓ exercise in 28s (ID 161526808108)
Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0 Release · 52215736176
Triggered via workflow_dispatch about 1 hour ago

JOBS
✓ exercise-legs (macos-latest, sdist) in 2m24s (ID 161525793712)
✓ build in 45s (ID 161525794046)
✓ exercise-legs (macos-latest, wheel) in 2m4s (ID 161525794233)
✓ qualify-prepare in 22s (ID 161525795176)
✓ exercise-legs (ubuntu-latest, sdist) in 53s (ID 161525795284)
- stash (ID 161525795384)
✓ exercise-legs (ubuntu-latest, wheel) in 1m13s (ID 161525795557)
✓ qualify-ci / prepare in 17s (ID 161525796188)
- qualify-ci / release-core-floor-smoke (ID 161525796458)
- qualify-ci / docs-build (ID 161525796530)
* qualify-ci / test (3.12) (ID 161525797481)
  * Run tests (coverage leg)
✓ qualify-ci / build-core / build-core in 10m19s (ID 161525797957)
✓ qualify-ci / lint in 5m6s (ID 161525798063)
- qualify-ci / test-shard (ID 161525798119)
✓ qualify-ci / tutorial-tests in 50s (ID 161525798202)
✓ qualify-ci / perf-floors in 10m29s (ID 161525798784)
✓ qualify-ci / visual-test in 33m45s (ID 161525798965)
✓ qualify-ci / test (3.14) in 1h7m13s (ID 161525798966)
✓ qualify-ci / ace-page-group-isolation in 1m45s (ID 161525799049)
✓ qualify-ci / test (3.13) in 1h23m40s (ID 161525799172)
✓ identity in 1m7s (ID 161525837126)
✓ exercise in 28s (ID 161526808108)
Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0 Release · 52215736176
Triggered via workflow_dispatch about 1 hour ago

JOBS
✓ exercise-legs (macos-latest, sdist) in 2m24s (ID 161525793712)
✓ build in 45s (ID 161525794046)
✓ exercise-legs (macos-latest, wheel) in 2m4s (ID 161525794233)
✓ qualify-prepare in 22s (ID 161525795176)
✓ exercise-legs (ubuntu-latest, sdist) in 53s (ID 161525795284)
- stash (ID 161525795384)
✓ exercise-legs (ubuntu-latest, wheel) in 1m13s (ID 161525795557)
✓ qualify-ci / prepare in 17s (ID 161525796188)
- qualify-ci / release-core-floor-smoke (ID 161525796458)
- qualify-ci / docs-build (ID 161525796530)
* qualify-ci / test (3.12) (ID 161525797481)
  * Run tests (coverage leg)
✓ qualify-ci / build-core / build-core in 10m19s (ID 161525797957)
✓ qualify-ci / lint in 5m6s (ID 161525798063)
- qualify-ci / test-shard (ID 161525798119)
✓ qualify-ci / tutorial-tests in 50s (ID 161525798202)
✓ qualify-ci / perf-floors in 10m29s (ID 161525798784)
✓ qualify-ci / visual-test in 33m45s (ID 161525798965)
✓ qualify-ci / test (3.14) in 1h7m13s (ID 161525798966)
✓ qualify-ci / ace-page-group-isolation in 1m45s (ID 161525799049)
✓ qualify-ci / test (3.13) in 1h23m40s (ID 161525799172)
✓ identity in 1m7s (ID 161525837126)
✓ exercise in 28s (ID 161526808108)
Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0 Release · 52215736176
Triggered via workflow_dispatch about 1 hour ago

JOBS
✓ exercise-legs (macos-latest, sdist) in 2m24s (ID 161525793712)
✓ build in 45s (ID 161525794046)
✓ exercise-legs (macos-latest, wheel) in 2m4s (ID 161525794233)
✓ qualify-prepare in 22s (ID 161525795176)
✓ exercise-legs (ubuntu-latest, sdist) in 53s (ID 161525795284)
- stash (ID 161525795384)
✓ exercise-legs (ubuntu-latest, wheel) in 1m13s (ID 161525795557)
✓ qualify-ci / prepare in 17s (ID 161525796188)
- qualify-ci / release-core-floor-smoke (ID 161525796458)
- qualify-ci / docs-build (ID 161525796530)
* qualify-ci / test (3.12) (ID 161525797481)
  * Run tests (coverage leg)
✓ qualify-ci / build-core / build-core in 10m19s (ID 161525797957)
✓ qualify-ci / lint in 5m6s (ID 161525798063)
- qualify-ci / test-shard (ID 161525798119)
✓ qualify-ci / tutorial-tests in 50s (ID 161525798202)
✓ qualify-ci / perf-floors in 10m29s (ID 161525798784)
✓ qualify-ci / visual-test in 33m45s (ID 161525798965)
✓ qualify-ci / test (3.14) in 1h7m13s (ID 161525798966)
✓ qualify-ci / ace-page-group-isolation in 1m45s (ID 161525799049)
✓ qualify-ci / test (3.13) in 1h23m40s (ID 161525799172)
✓ identity in 1m7s (ID 161525837126)
✓ exercise in 28s (ID 161526808108)
Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0 Release · 52215736176
Triggered via workflow_dispatch about 1 hour ago

JOBS
✓ exercise-legs (macos-latest, sdist) in 2m24s (ID 161525793712)
✓ build in 45s (ID 161525794046)
✓ exercise-legs (macos-latest, wheel) in 2m4s (ID 161525794233)
✓ qualify-prepare in 22s (ID 161525795176)
✓ exercise-legs (ubuntu-latest, sdist) in 53s (ID 161525795284)
- stash (ID 161525795384)
✓ exercise-legs (ubuntu-latest, wheel) in 1m13s (ID 161525795557)
✓ qualify-ci / prepare in 17s (ID 161525796188)
- qualify-ci / release-core-floor-smoke (ID 161525796458)
- qualify-ci / docs-build (ID 161525796530)
* qualify-ci / test (3.12) (ID 161525797481)
  * Run tests (coverage leg)
✓ qualify-ci / build-core / build-core in 10m19s (ID 161525797957)
✓ qualify-ci / lint in 5m6s (ID 161525798063)
- qualify-ci / test-shard (ID 161525798119)
✓ qualify-ci / tutorial-tests in 50s (ID 161525798202)
✓ qualify-ci / perf-floors in 10m29s (ID 161525798784)
✓ qualify-ci / visual-test in 33m45s (ID 161525798965)
✓ qualify-ci / test (3.14) in 1h7m13s (ID 161525798966)
✓ qualify-ci / ace-page-group-isolation in 1m45s (ID 161525799049)
✓ qualify-ci / test (3.13) in 1h23m40s (ID 161525799172)
✓ identity in 1m7s (ID 161525837126)
✓ exercise in 28s (ID 161526808108)
Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0 Release · 52215736176
Triggered via workflow_dispatch about 1 hour ago

JOBS
✓ exercise-legs (macos-latest, sdist) in 2m24s (ID 161525793712)
✓ build in 45s (ID 161525794046)
✓ exercise-legs (macos-latest, wheel) in 2m4s (ID 161525794233)
✓ qualify-prepare in 22s (ID 161525795176)
✓ exercise-legs (ubuntu-latest, sdist) in 53s (ID 161525795284)
- stash (ID 161525795384)
✓ exercise-legs (ubuntu-latest, wheel) in 1m13s (ID 161525795557)
✓ qualify-ci / prepare in 17s (ID 161525796188)
- qualify-ci / release-core-floor-smoke (ID 161525796458)
- qualify-ci / docs-build (ID 161525796530)
* qualify-ci / test (3.12) (ID 161525797481)
  * Run tests (coverage leg)
✓ qualify-ci / build-core / build-core in 10m19s (ID 161525797957)
✓ qualify-ci / lint in 5m6s (ID 161525798063)
- qualify-ci / test-shard (ID 161525798119)
✓ qualify-ci / tutorial-tests in 50s (ID 161525798202)
✓ qualify-ci / perf-floors in 10m29s (ID 161525798784)
✓ qualify-ci / visual-test in 33m45s (ID 161525798965)
✓ qualify-ci / test (3.14) in 1h7m13s (ID 161525798966)
✓ qualify-ci / ace-page-group-isolation in 1m45s (ID 161525799049)
✓ qualify-ci / test (3.13) in 1h23m40s (ID 161525799172)
✓ identity in 1m7s (ID 161525837126)
✓ exercise in 28s (ID 161526808108)
Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0 Release · 52215736176
Triggered via workflow_dispatch about 1 hour ago

JOBS
✓ exercise-legs (macos-latest, sdist) in 2m24s (ID 161525793712)
✓ build in 45s (ID 161525794046)
✓ exercise-legs (macos-latest, wheel) in 2m4s (ID 161525794233)
✓ qualify-prepare in 22s (ID 161525795176)
✓ exercise-legs (ubuntu-latest, sdist) in 53s (ID 161525795284)
- stash (ID 161525795384)
✓ exercise-legs (ubuntu-latest, wheel) in 1m13s (ID 161525795557)
✓ qualify-ci / prepare in 17s (ID 161525796188)
- qualify-ci / release-core-floor-smoke (ID 161525796458)
- qualify-ci / docs-build (ID 161525796530)
* qualify-ci / test (3.12) (ID 161525797481)
  * Run tests (coverage leg)
✓ qualify-ci / build-core / build-core in 10m19s (ID 161525797957)
✓ qualify-ci / lint in 5m6s (ID 161525798063)
- qualify-ci / test-shard (ID 161525798119)
✓ qualify-ci / tutorial-tests in 50s (ID 161525798202)
✓ qualify-ci / perf-floors in 10m29s (ID 161525798784)
✓ qualify-ci / visual-test in 33m45s (ID 161525798965)
✓ qualify-ci / test (3.14) in 1h7m13s (ID 161525798966)
✓ qualify-ci / ace-page-group-isolation in 1m45s (ID 161525799049)
✓ qualify-ci / test (3.13) in 1h23m40s (ID 161525799172)
✓ identity in 1m7s (ID 161525837126)
✓ exercise in 28s (ID 161526808108)
Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0 Release · 52215736176
Triggered via workflow_dispatch about 1 hour ago

JOBS
✓ exercise-legs (macos-latest, sdist) in 2m24s (ID 161525793712)
✓ build in 45s (ID 161525794046)
✓ exercise-legs (macos-latest, wheel) in 2m4s (ID 161525794233)
✓ qualify-prepare in 22s (ID 161525795176)
✓ exercise-legs (ubuntu-latest, sdist) in 53s (ID 161525795284)
- stash (ID 161525795384)
✓ exercise-legs (ubuntu-latest, wheel) in 1m13s (ID 161525795557)
✓ qualify-ci / prepare in 17s (ID 161525796188)
- qualify-ci / release-core-floor-smoke (ID 161525796458)
- qualify-ci / docs-build (ID 161525796530)
* qualify-ci / test (3.12) (ID 161525797481)
  * Run tests (coverage leg)
✓ qualify-ci / build-core / build-core in 10m19s (ID 161525797957)
✓ qualify-ci / lint in 5m6s (ID 161525798063)
- qualify-ci / test-shard (ID 161525798119)
✓ qualify-ci / tutorial-tests in 50s (ID 161525798202)
✓ qualify-ci / perf-floors in 10m29s (ID 161525798784)
✓ qualify-ci / visual-test in 33m45s (ID 161525798965)
✓ qualify-ci / test (3.14) in 1h7m13s (ID 161525798966)
✓ qualify-ci / ace-page-group-isolation in 1m45s (ID 161525799049)
✓ qualify-ci / test (3.13) in 1h23m40s (ID 161525799172)
✓ identity in 1m7s (ID 161525837126)
✓ exercise in 28s (ID 161526808108)
Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0 Release · 52215736176
Triggered via workflow_dispatch about 1 hour ago

JOBS
✓ exercise-legs (macos-latest, sdist) in 2m24s (ID 161525793712)
✓ build in 45s (ID 161525794046)
✓ exercise-legs (macos-latest, wheel) in 2m4s (ID 161525794233)
✓ qualify-prepare in 22s (ID 161525795176)
✓ exercise-legs (ubuntu-latest, sdist) in 53s (ID 161525795284)
- stash (ID 161525795384)
✓ exercise-legs (ubuntu-latest, wheel) in 1m13s (ID 161525795557)
✓ qualify-ci / prepare in 17s (ID 161525796188)
- qualify-ci / release-core-floor-smoke (ID 161525796458)
- qualify-ci / docs-build (ID 161525796530)
* qualify-ci / test (3.12) (ID 161525797481)
  * Run tests (coverage leg)
✓ qualify-ci / build-core / build-core in 10m19s (ID 161525797957)
✓ qualify-ci / lint in 5m6s (ID 161525798063)
- qualify-ci / test-shard (ID 161525798119)
✓ qualify-ci / tutorial-tests in 50s (ID 161525798202)
✓ qualify-ci / perf-floors in 10m29s (ID 161525798784)
✓ qualify-ci / visual-test in 33m45s (ID 161525798965)
✓ qualify-ci / test (3.14) in 1h7m13s (ID 161525798966)
✓ qualify-ci / ace-page-group-isolation in 1m45s (ID 161525799049)
✓ qualify-ci / test (3.13) in 1h23m40s (ID 161525799172)
✓ identity in 1m7s (ID 161525837126)
✓ exercise in 28s (ID 161526808108)
Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0 Release · 52215736176
Triggered via workflow_dispatch about 1 hour ago

JOBS
✓ exercise-legs (macos-latest, sdist) in 2m24s (ID 161525793712)
✓ build in 45s (ID 161525794046)
✓ exercise-legs (macos-latest, wheel) in 2m4s (ID 161525794233)
✓ qualify-prepare in 22s (ID 161525795176)
✓ exercise-legs (ubuntu-latest, sdist) in 53s (ID 161525795284)
- stash (ID 161525795384)
✓ exercise-legs (ubuntu-latest, wheel) in 1m13s (ID 161525795557)
✓ qualify-ci / prepare in 17s (ID 161525796188)
- qualify-ci / release-core-floor-smoke (ID 161525796458)
- qualify-ci / docs-build (ID 161525796530)
* qualify-ci / test (3.12) (ID 161525797481)
  * Run tests (coverage leg)
✓ qualify-ci / build-core / build-core in 10m19s (ID 161525797957)
✓ qualify-ci / lint in 5m6s (ID 161525798063)
- qualify-ci / test-shard (ID 161525798119)
✓ qualify-ci / tutorial-tests in 50s (ID 161525798202)
✓ qualify-ci / perf-floors in 10m29s (ID 161525798784)
✓ qualify-ci / visual-test in 33m45s (ID 161525798965)
✓ qualify-ci / test (3.14) in 1h7m13s (ID 161525798966)
✓ qualify-ci / ace-page-group-isolation in 1m45s (ID 161525799049)
✓ qualify-ci / test (3.13) in 1h23m40s (ID 161525799172)
✓ identity in 1m7s (ID 161525837126)
✓ exercise in 28s (ID 161526808108)
Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0 Release · 52215736176
Triggered via workflow_dispatch about 1 hour ago

JOBS
✓ exercise-legs (macos-latest, sdist) in 2m24s (ID 161525793712)
✓ build in 45s (ID 161525794046)
✓ exercise-legs (macos-latest, wheel) in 2m4s (ID 161525794233)
✓ qualify-prepare in 22s (ID 161525795176)
✓ exercise-legs (ubuntu-latest, sdist) in 53s (ID 161525795284)
- stash (ID 161525795384)
✓ exercise-legs (ubuntu-latest, wheel) in 1m13s (ID 161525795557)
✓ qualify-ci / prepare in 17s (ID 161525796188)
- qualify-ci / release-core-floor-smoke (ID 161525796458)
- qualify-ci / docs-build (ID 161525796530)
* qualify-ci / test (3.12) (ID 161525797481)
  * Run tests (coverage leg)
✓ qualify-ci / build-core / build-core in 10m19s (ID 161525797957)
✓ qualify-ci / lint in 5m6s (ID 161525798063)
- qualify-ci / test-shard (ID 161525798119)
✓ qualify-ci / tutorial-tests in 50s (ID 161525798202)
✓ qualify-ci / perf-floors in 10m29s (ID 161525798784)
✓ qualify-ci / visual-test in 33m45s (ID 161525798965)
✓ qualify-ci / test (3.14) in 1h7m13s (ID 161525798966)
✓ qualify-ci / ace-page-group-isolation in 1m45s (ID 161525799049)
✓ qualify-ci / test (3.13) in 1h23m40s (ID 161525799172)
✓ identity in 1m7s (ID 161525837126)
✓ exercise in 28s (ID 161526808108)
Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0 Release · 52215736176
Triggered via workflow_dispatch about 1 hour ago

JOBS
✓ exercise-legs (macos-latest, sdist) in 2m24s (ID 161525793712)
✓ build in 45s (ID 161525794046)
✓ exercise-legs (macos-latest, wheel) in 2m4s (ID 161525794233)
✓ qualify-prepare in 22s (ID 161525795176)
✓ exercise-legs (ubuntu-latest, sdist) in 53s (ID 161525795284)
- stash (ID 161525795384)
✓ exercise-legs (ubuntu-latest, wheel) in 1m13s (ID 161525795557)
✓ qualify-ci / prepare in 17s (ID 161525796188)
- qualify-ci / release-core-floor-smoke (ID 161525796458)
- qualify-ci / docs-build (ID 161525796530)
* qualify-ci / test (3.12) (ID 161525797481)
  * Run tests (coverage leg)
✓ qualify-ci / build-core / build-core in 10m19s (ID 161525797957)
✓ qualify-ci / lint in 5m6s (ID 161525798063)
- qualify-ci / test-shard (ID 161525798119)
✓ qualify-ci / tutorial-tests in 50s (ID 161525798202)
✓ qualify-ci / perf-floors in 10m29s (ID 161525798784)
✓ qualify-ci / visual-test in 33m45s (ID 161525798965)
✓ qualify-ci / test (3.14) in 1h7m13s (ID 161525798966)
✓ qualify-ci / ace-page-group-isolation in 1m45s (ID 161525799049)
✓ qualify-ci / test (3.13) in 1h23m40s (ID 161525799172)
✓ identity in 1m7s (ID 161525837126)
✓ exercise in 28s (ID 161526808108)
Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0 Release · 52215736176
Triggered via workflow_dispatch about 1 hour ago

JOBS
✓ exercise-legs (macos-latest, sdist) in 2m24s (ID 161525793712)
✓ build in 45s (ID 161525794046)
✓ exercise-legs (macos-latest, wheel) in 2m4s (ID 161525794233)
✓ qualify-prepare in 22s (ID 161525795176)
✓ exercise-legs (ubuntu-latest, sdist) in 53s (ID 161525795284)
- stash (ID 161525795384)
✓ exercise-legs (ubuntu-latest, wheel) in 1m13s (ID 161525795557)
✓ qualify-ci / prepare in 17s (ID 161525796188)
- qualify-ci / release-core-floor-smoke (ID 161525796458)
- qualify-ci / docs-build (ID 161525796530)
* qualify-ci / test (3.12) (ID 161525797481)
  * Run tests (coverage leg)
✓ qualify-ci / build-core / build-core in 10m19s (ID 161525797957)
✓ qualify-ci / lint in 5m6s (ID 161525798063)
- qualify-ci / test-shard (ID 161525798119)
✓ qualify-ci / tutorial-tests in 50s (ID 161525798202)
✓ qualify-ci / perf-floors in 10m29s (ID 161525798784)
✓ qualify-ci / visual-test in 33m45s (ID 161525798965)
✓ qualify-ci / test (3.14) in 1h7m13s (ID 161525798966)
✓ qualify-ci / ace-page-group-isolation in 1m45s (ID 161525799049)
✓ qualify-ci / test (3.13) in 1h23m40s (ID 161525799172)
✓ identity in 1m7s (ID 161525837126)
✓ exercise in 28s (ID 161526808108)
Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0 Release · 52215736176
Triggered via workflow_dispatch about 1 hour ago

JOBS
✓ exercise-legs (macos-latest, sdist) in 2m24s (ID 161525793712)
✓ build in 45s (ID 161525794046)
✓ exercise-legs (macos-latest, wheel) in 2m4s (ID 161525794233)
✓ qualify-prepare in 22s (ID 161525795176)
✓ exercise-legs (ubuntu-latest, sdist) in 53s (ID 161525795284)
- stash (ID 161525795384)
✓ exercise-legs (ubuntu-latest, wheel) in 1m13s (ID 161525795557)
✓ qualify-ci / prepare in 17s (ID 161525796188)
- qualify-ci / release-core-floor-smoke (ID 161525796458)
- qualify-ci / docs-build (ID 161525796530)
* qualify-ci / test (3.12) (ID 161525797481)
  * Run tests (coverage leg)
✓ qualify-ci / build-core / build-core in 10m19s (ID 161525797957)
✓ qualify-ci / lint in 5m6s (ID 161525798063)
- qualify-ci / test-shard (ID 161525798119)
✓ qualify-ci / tutorial-tests in 50s (ID 161525798202)
✓ qualify-ci / perf-floors in 10m29s (ID 161525798784)
✓ qualify-ci / visual-test in 33m45s (ID 161525798965)
✓ qualify-ci / test (3.14) in 1h7m13s (ID 161525798966)
✓ qualify-ci / ace-page-group-isolation in 1m45s (ID 161525799049)
✓ qualify-ci / test (3.13) in 1h23m40s (ID 161525799172)
✓ identity in 1m7s (ID 161525837126)
✓ exercise in 28s (ID 161526808108)
Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0 Release · 52215736176
Triggered via workflow_dispatch about 1 hour ago

JOBS
✓ exercise-legs (macos-latest, sdist) in 2m24s (ID 161525793712)
✓ build in 45s (ID 161525794046)
✓ exercise-legs (macos-latest, wheel) in 2m4s (ID 161525794233)
✓ qualify-prepare in 22s (ID 161525795176)
✓ exercise-legs (ubuntu-latest, sdist) in 53s (ID 161525795284)
- stash (ID 161525795384)
✓ exercise-legs (ubuntu-latest, wheel) in 1m13s (ID 161525795557)
✓ qualify-ci / prepare in 17s (ID 161525796188)
- qualify-ci / release-core-floor-smoke (ID 161525796458)
- qualify-ci / docs-build (ID 161525796530)
* qualify-ci / test (3.12) (ID 161525797481)
  * Run tests (coverage leg)
✓ qualify-ci / build-core / build-core in 10m19s (ID 161525797957)
✓ qualify-ci / lint in 5m6s (ID 161525798063)
- qualify-ci / test-shard (ID 161525798119)
✓ qualify-ci / tutorial-tests in 50s (ID 161525798202)
✓ qualify-ci / perf-floors in 10m29s (ID 161525798784)
✓ qualify-ci / visual-test in 33m45s (ID 161525798965)
✓ qualify-ci / test (3.14) in 1h7m13s (ID 161525798966)
✓ qualify-ci / ace-page-group-isolation in 1m45s (ID 161525799049)
✓ qualify-ci / test (3.13) in 1h23m40s (ID 161525799172)
✓ identity in 1m7s (ID 161525837126)
✓ exercise in 28s (ID 161526808108)
Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0 Release · 52215736176
Triggered via workflow_dispatch about 1 hour ago

JOBS
✓ exercise-legs (macos-latest, sdist) in 2m24s (ID 161525793712)
✓ build in 45s (ID 161525794046)
✓ exercise-legs (macos-latest, wheel) in 2m4s (ID 161525794233)
✓ qualify-prepare in 22s (ID 161525795176)
✓ exercise-legs (ubuntu-latest, sdist) in 53s (ID 161525795284)
- stash (ID 161525795384)
✓ exercise-legs (ubuntu-latest, wheel) in 1m13s (ID 161525795557)
✓ qualify-ci / prepare in 17s (ID 161525796188)
- qualify-ci / release-core-floor-smoke (ID 161525796458)
- qualify-ci / docs-build (ID 161525796530)
* qualify-ci / test (3.12) (ID 161525797481)
  * Run tests (coverage leg)
✓ qualify-ci / build-core / build-core in 10m19s (ID 161525797957)
✓ qualify-ci / lint in 5m6s (ID 161525798063)
- qualify-ci / test-shard (ID 161525798119)
✓ qualify-ci / tutorial-tests in 50s (ID 161525798202)
✓ qualify-ci / perf-floors in 10m29s (ID 161525798784)
✓ qualify-ci / visual-test in 33m45s (ID 161525798965)
✓ qualify-ci / test (3.14) in 1h7m13s (ID 161525798966)
✓ qualify-ci / ace-page-group-isolation in 1m45s (ID 161525799049)
✓ qualify-ci / test (3.13) in 1h23m40s (ID 161525799172)
✓ identity in 1m7s (ID 161525837126)
✓ exercise in 28s (ID 161526808108)
Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0 Release · 52215736176
Triggered via workflow_dispatch about 1 hour ago

JOBS
✓ exercise-legs (macos-latest, sdist) in 2m24s (ID 161525793712)
✓ build in 45s (ID 161525794046)
✓ exercise-legs (macos-latest, wheel) in 2m4s (ID 161525794233)
✓ qualify-prepare in 22s (ID 161525795176)
✓ exercise-legs (ubuntu-latest, sdist) in 53s (ID 161525795284)
- stash (ID 161525795384)
✓ exercise-legs (ubuntu-latest, wheel) in 1m13s (ID 161525795557)
✓ qualify-ci / prepare in 17s (ID 161525796188)
- qualify-ci / release-core-floor-smoke (ID 161525796458)
- qualify-ci / docs-build (ID 161525796530)
* qualify-ci / test (3.12) (ID 161525797481)
  * Run tests (coverage leg)
✓ qualify-ci / build-core / build-core in 10m19s (ID 161525797957)
✓ qualify-ci / lint in 5m6s (ID 161525798063)
- qualify-ci / test-shard (ID 161525798119)
✓ qualify-ci / tutorial-tests in 50s (ID 161525798202)
✓ qualify-ci / perf-floors in 10m29s (ID 161525798784)
✓ qualify-ci / visual-test in 33m45s (ID 161525798965)
✓ qualify-ci / test (3.14) in 1h7m13s (ID 161525798966)
✓ qualify-ci / ace-page-group-isolation in 1m45s (ID 161525799049)
✓ qualify-ci / test (3.13) in 1h23m40s (ID 161525799172)
✓ identity in 1m7s (ID 161525837126)
✓ exercise in 28s (ID 161526808108)
Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0 Release · 52215736176
Triggered via workflow_dispatch about 1 hour ago

JOBS
✓ exercise-legs (macos-latest, sdist) in 2m24s (ID 161525793712)
✓ build in 45s (ID 161525794046)
✓ exercise-legs (macos-latest, wheel) in 2m4s (ID 161525794233)
✓ qualify-prepare in 22s (ID 161525795176)
✓ exercise-legs (ubuntu-latest, sdist) in 53s (ID 161525795284)
- stash (ID 161525795384)
✓ exercise-legs (ubuntu-latest, wheel) in 1m13s (ID 161525795557)
✓ qualify-ci / prepare in 17s (ID 161525796188)
- qualify-ci / release-core-floor-smoke (ID 161525796458)
- qualify-ci / docs-build (ID 161525796530)
* qualify-ci / test (3.12) (ID 161525797481)
  * Run tests (coverage leg)
✓ qualify-ci / build-core / build-core in 10m19s (ID 161525797957)
✓ qualify-ci / lint in 5m6s (ID 161525798063)
- qualify-ci / test-shard (ID 161525798119)
✓ qualify-ci / tutorial-tests in 50s (ID 161525798202)
✓ qualify-ci / perf-floors in 10m29s (ID 161525798784)
✓ qualify-ci / visual-test in 33m45s (ID 161525798965)
✓ qualify-ci / test (3.14) in 1h7m13s (ID 161525798966)
✓ qualify-ci / ace-page-group-isolation in 1m45s (ID 161525799049)
✓ qualify-ci / test (3.13) in 1h23m40s (ID 161525799172)
✓ identity in 1m7s (ID 161525837126)
✓ exercise in 28s (ID 161526808108)
Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0 Release · 52215736176
Triggered via workflow_dispatch about 1 hour ago

JOBS
✓ exercise-legs (macos-latest, sdist) in 2m24s (ID 161525793712)
✓ build in 45s (ID 161525794046)
✓ exercise-legs (macos-latest, wheel) in 2m4s (ID 161525794233)
✓ qualify-prepare in 22s (ID 161525795176)
✓ exercise-legs (ubuntu-latest, sdist) in 53s (ID 161525795284)
- stash (ID 161525795384)
✓ exercise-legs (ubuntu-latest, wheel) in 1m13s (ID 161525795557)
✓ qualify-ci / prepare in 17s (ID 161525796188)
- qualify-ci / release-core-floor-smoke (ID 161525796458)
- qualify-ci / docs-build (ID 161525796530)
* qualify-ci / test (3.12) (ID 161525797481)
  * Run tests (coverage leg)
✓ qualify-ci / build-core / build-core in 10m19s (ID 161525797957)
✓ qualify-ci / lint in 5m6s (ID 161525798063)
- qualify-ci / test-shard (ID 161525798119)
✓ qualify-ci / tutorial-tests in 50s (ID 161525798202)
✓ qualify-ci / perf-floors in 10m29s (ID 161525798784)
✓ qualify-ci / visual-test in 33m45s (ID 161525798965)
✓ qualify-ci / test (3.14) in 1h7m13s (ID 161525798966)
✓ qualify-ci / ace-page-group-isolation in 1m45s (ID 161525799049)
✓ qualify-ci / test (3.13) in 1h23m40s (ID 161525799172)
✓ identity in 1m7s (ID 161525837126)
✓ exercise in 28s (ID 161526808108)
Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0 Release · 52215736176
Triggered via workflow_dispatch about 1 hour ago

JOBS
✓ exercise-legs (macos-latest, sdist) in 2m24s (ID 161525793712)
✓ build in 45s (ID 161525794046)
✓ exercise-legs (macos-latest, wheel) in 2m4s (ID 161525794233)
✓ qualify-prepare in 22s (ID 161525795176)
✓ exercise-legs (ubuntu-latest, sdist) in 53s (ID 161525795284)
- stash (ID 161525795384)
✓ exercise-legs (ubuntu-latest, wheel) in 1m13s (ID 161525795557)
✓ qualify-ci / prepare in 17s (ID 161525796188)
- qualify-ci / release-core-floor-smoke (ID 161525796458)
- qualify-ci / docs-build (ID 161525796530)
* qualify-ci / test (3.12) (ID 161525797481)
  * Run tests (coverage leg)
✓ qualify-ci / build-core / build-core in 10m19s (ID 161525797957)
✓ qualify-ci / lint in 5m6s (ID 161525798063)
- qualify-ci / test-shard (ID 161525798119)
✓ qualify-ci / tutorial-tests in 50s (ID 161525798202)
✓ qualify-ci / perf-floors in 10m29s (ID 161525798784)
✓ qualify-ci / visual-test in 33m45s (ID 161525798965)
✓ qualify-ci / test (3.14) in 1h7m13s (ID 161525798966)
✓ qualify-ci / ace-page-group-isolation in 1m45s (ID 161525799049)
✓ qualify-ci / test (3.13) in 1h23m40s (ID 161525799172)
✓ identity in 1m7s (ID 161525837126)
✓ exercise in 28s (ID 161526808108)
Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0 Release · 52215736176
Triggered via workflow_dispatch about 1 hour ago

JOBS
✓ exercise-legs (macos-latest, sdist) in 2m24s (ID 161525793712)
✓ build in 45s (ID 161525794046)
✓ exercise-legs (macos-latest, wheel) in 2m4s (ID 161525794233)
✓ qualify-prepare in 22s (ID 161525795176)
✓ exercise-legs (ubuntu-latest, sdist) in 53s (ID 161525795284)
- stash (ID 161525795384)
✓ exercise-legs (ubuntu-latest, wheel) in 1m13s (ID 161525795557)
✓ qualify-ci / prepare in 17s (ID 161525796188)
- qualify-ci / release-core-floor-smoke (ID 161525796458)
- qualify-ci / docs-build (ID 161525796530)
* qualify-ci / test (3.12) (ID 161525797481)
  * Run tests (coverage leg)
✓ qualify-ci / build-core / build-core in 10m19s (ID 161525797957)
✓ qualify-ci / lint in 5m6s (ID 161525798063)
- qualify-ci / test-shard (ID 161525798119)
✓ qualify-ci / tutorial-tests in 50s (ID 161525798202)
✓ qualify-ci / perf-floors in 10m29s (ID 161525798784)
✓ qualify-ci / visual-test in 33m45s (ID 161525798965)
✓ qualify-ci / test (3.14) in 1h7m13s (ID 161525798966)
✓ qualify-ci / ace-page-group-isolation in 1m45s (ID 161525799049)
✓ qualify-ci / test (3.13) in 1h23m40s (ID 161525799172)
✓ identity in 1m7s (ID 161525837126)
✓ exercise in 28s (ID 161526808108)
Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0 Release · 52215736176
Triggered via workflow_dispatch about 1 hour ago

JOBS
✓ exercise-legs (macos-latest, sdist) in 2m24s (ID 161525793712)
✓ build in 45s (ID 161525794046)
✓ exercise-legs (macos-latest, wheel) in 2m4s (ID 161525794233)
✓ qualify-prepare in 22s (ID 161525795176)
✓ exercise-legs (ubuntu-latest, sdist) in 53s (ID 161525795284)
- stash (ID 161525795384)
✓ exercise-legs (ubuntu-latest, wheel) in 1m13s (ID 161525795557)
✓ qualify-ci / prepare in 17s (ID 161525796188)
- qualify-ci / release-core-floor-smoke (ID 161525796458)
- qualify-ci / docs-build (ID 161525796530)
* qualify-ci / test (3.12) (ID 161525797481)
  * Run tests (coverage leg)
✓ qualify-ci / build-core / build-core in 10m19s (ID 161525797957)
✓ qualify-ci / lint in 5m6s (ID 161525798063)
- qualify-ci / test-shard (ID 161525798119)
✓ qualify-ci / tutorial-tests in 50s (ID 161525798202)
✓ qualify-ci / perf-floors in 10m29s (ID 161525798784)
✓ qualify-ci / visual-test in 33m45s (ID 161525798965)
✓ qualify-ci / test (3.14) in 1h7m13s (ID 161525798966)
✓ qualify-ci / ace-page-group-isolation in 1m45s (ID 161525799049)
✓ qualify-ci / test (3.13) in 1h23m40s (ID 161525799172)
✓ identity in 1m7s (ID 161525837126)
✓ exercise in 28s (ID 161526808108)
Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0 Release · 52215736176
Triggered via workflow_dispatch about 1 hour ago

JOBS
✓ exercise-legs (macos-latest, sdist) in 2m24s (ID 161525793712)
✓ build in 45s (ID 161525794046)
✓ exercise-legs (macos-latest, wheel) in 2m4s (ID 161525794233)
✓ qualify-prepare in 22s (ID 161525795176)
✓ exercise-legs (ubuntu-latest, sdist) in 53s (ID 161525795284)
- stash (ID 161525795384)
✓ exercise-legs (ubuntu-latest, wheel) in 1m13s (ID 161525795557)
✓ qualify-ci / prepare in 17s (ID 161525796188)
- qualify-ci / release-core-floor-smoke (ID 161525796458)
- qualify-ci / docs-build (ID 161525796530)
* qualify-ci / test (3.12) (ID 161525797481)
  * Run tests (coverage leg)
✓ qualify-ci / build-core / build-core in 10m19s (ID 161525797957)
✓ qualify-ci / lint in 5m6s (ID 161525798063)
- qualify-ci / test-shard (ID 161525798119)
✓ qualify-ci / tutorial-tests in 50s (ID 161525798202)
✓ qualify-ci / perf-floors in 10m29s (ID 161525798784)
✓ qualify-ci / visual-test in 33m45s (ID 161525798965)
✓ qualify-ci / test (3.14) in 1h7m13s (ID 161525798966)
✓ qualify-ci / ace-page-group-isolation in 1m45s (ID 161525799049)
✓ qualify-ci / test (3.13) in 1h23m40s (ID 161525799172)
✓ identity in 1m7s (ID 161525837126)
✓ exercise in 28s (ID 161526808108)
Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0 Release · 52215736176
Triggered via workflow_dispatch about 1 hour ago

JOBS
✓ exercise-legs (macos-latest, sdist) in 2m24s (ID 161525793712)
✓ build in 45s (ID 161525794046)
✓ exercise-legs (macos-latest, wheel) in 2m4s (ID 161525794233)
✓ qualify-prepare in 22s (ID 161525795176)
✓ exercise-legs (ubuntu-latest, sdist) in 53s (ID 161525795284)
- stash (ID 161525795384)
✓ exercise-legs (ubuntu-latest, wheel) in 1m13s (ID 161525795557)
✓ qualify-ci / prepare in 17s (ID 161525796188)
- qualify-ci / release-core-floor-smoke (ID 161525796458)
- qualify-ci / docs-build (ID 161525796530)
* qualify-ci / test (3.12) (ID 161525797481)
  * Run tests (coverage leg)
✓ qualify-ci / build-core / build-core in 10m19s (ID 161525797957)
✓ qualify-ci / lint in 5m6s (ID 161525798063)
- qualify-ci / test-shard (ID 161525798119)
✓ qualify-ci / tutorial-tests in 50s (ID 161525798202)
✓ qualify-ci / perf-floors in 10m29s (ID 161525798784)
✓ qualify-ci / visual-test in 33m45s (ID 161525798965)
✓ qualify-ci / test (3.14) in 1h7m13s (ID 161525798966)
✓ qualify-ci / ace-page-group-isolation in 1m45s (ID 161525799049)
✓ qualify-ci / test (3.13) in 1h23m40s (ID 161525799172)
✓ identity in 1m7s (ID 161525837126)
✓ exercise in 28s (ID 161526808108)
Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0 Release · 52215736176
Triggered via workflow_dispatch about 1 hour ago

JOBS
✓ exercise-legs (macos-latest, sdist) in 2m24s (ID 161525793712)
✓ build in 45s (ID 161525794046)
✓ exercise-legs (macos-latest, wheel) in 2m4s (ID 161525794233)
✓ qualify-prepare in 22s (ID 161525795176)
✓ exercise-legs (ubuntu-latest, sdist) in 53s (ID 161525795284)
- stash (ID 161525795384)
✓ exercise-legs (ubuntu-latest, wheel) in 1m13s (ID 161525795557)
✓ qualify-ci / prepare in 17s (ID 161525796188)
- qualify-ci / release-core-floor-smoke (ID 161525796458)
- qualify-ci / docs-build (ID 161525796530)
* qualify-ci / test (3.12) (ID 161525797481)
  * Run tests (coverage leg)
✓ qualify-ci / build-core / build-core in 10m19s (ID 161525797957)
✓ qualify-ci / lint in 5m6s (ID 161525798063)
- qualify-ci / test-shard (ID 161525798119)
✓ qualify-ci / tutorial-tests in 50s (ID 161525798202)
✓ qualify-ci / perf-floors in 10m29s (ID 161525798784)
✓ qualify-ci / visual-test in 33m45s (ID 161525798965)
✓ qualify-ci / test (3.14) in 1h7m13s (ID 161525798966)
✓ qualify-ci / ace-page-group-isolation in 1m45s (ID 161525799049)
✓ qualify-ci / test (3.13) in 1h23m40s (ID 161525799172)
✓ identity in 1m7s (ID 161525837126)
✓ exercise in 28s (ID 161526808108)
Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0 Release · 52215736176
Triggered via workflow_dispatch about 1 hour ago

JOBS
✓ exercise-legs (macos-latest, sdist) in 2m24s (ID 161525793712)
✓ build in 45s (ID 161525794046)
✓ exercise-legs (macos-latest, wheel) in 2m4s (ID 161525794233)
✓ qualify-prepare in 22s (ID 161525795176)
✓ exercise-legs (ubuntu-latest, sdist) in 53s (ID 161525795284)
- stash (ID 161525795384)
✓ exercise-legs (ubuntu-latest, wheel) in 1m13s (ID 161525795557)
✓ qualify-ci / prepare in 17s (ID 161525796188)
- qualify-ci / release-core-floor-smoke (ID 161525796458)
- qualify-ci / docs-build (ID 161525796530)
* qualify-ci / test (3.12) (ID 161525797481)
  * Run tests (coverage leg)
✓ qualify-ci / build-core / build-core in 10m19s (ID 161525797957)
✓ qualify-ci / lint in 5m6s (ID 161525798063)
- qualify-ci / test-shard (ID 161525798119)
✓ qualify-ci / tutorial-tests in 50s (ID 161525798202)
✓ qualify-ci / perf-floors in 10m29s (ID 161525798784)
✓ qualify-ci / visual-test in 33m45s (ID 161525798965)
✓ qualify-ci / test (3.14) in 1h7m13s (ID 161525798966)
✓ qualify-ci / ace-page-group-isolation in 1m45s (ID 161525799049)
✓ qualify-ci / test (3.13) in 1h23m40s (ID 161525799172)
✓ identity in 1m7s (ID 161525837126)
✓ exercise in 28s (ID 161526808108)
Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0 Release · 52215736176
Triggered via workflow_dispatch about 1 hour ago

JOBS
✓ exercise-legs (macos-latest, sdist) in 2m24s (ID 161525793712)
✓ build in 45s (ID 161525794046)
✓ exercise-legs (macos-latest, wheel) in 2m4s (ID 161525794233)
✓ qualify-prepare in 22s (ID 161525795176)
✓ exercise-legs (ubuntu-latest, sdist) in 53s (ID 161525795284)
- stash (ID 161525795384)
✓ exercise-legs (ubuntu-latest, wheel) in 1m13s (ID 161525795557)
✓ qualify-ci / prepare in 17s (ID 161525796188)
- qualify-ci / release-core-floor-smoke (ID 161525796458)
- qualify-ci / docs-build (ID 161525796530)
* qualify-ci / test (3.12) (ID 161525797481)
  * Run tests (coverage leg)
✓ qualify-ci / build-core / build-core in 10m19s (ID 161525797957)
✓ qualify-ci / lint in 5m6s (ID 161525798063)
- qualify-ci / test-shard (ID 161525798119)
✓ qualify-ci / tutorial-tests in 50s (ID 161525798202)
✓ qualify-ci / perf-floors in 10m29s (ID 161525798784)
✓ qualify-ci / visual-test in 33m45s (ID 161525798965)
✓ qualify-ci / test (3.14) in 1h7m13s (ID 161525798966)
✓ qualify-ci / ace-page-group-isolation in 1m45s (ID 161525799049)
✓ qualify-ci / test (3.13) in 1h23m40s (ID 161525799172)
✓ identity in 1m7s (ID 161525837126)
✓ exercise in 28s (ID 161526808108)
Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0 Release · 52215736176
Triggered via workflow_dispatch about 1 hour ago

JOBS
✓ exercise-legs (macos-latest, sdist) in 2m24s (ID 161525793712)
✓ build in 45s (ID 161525794046)
✓ exercise-legs (macos-latest, wheel) in 2m4s (ID 161525794233)
✓ qualify-prepare in 22s (ID 161525795176)
✓ exercise-legs (ubuntu-latest, sdist) in 53s (ID 161525795284)
- stash (ID 161525795384)
✓ exercise-legs (ubuntu-latest, wheel) in 1m13s (ID 161525795557)
✓ qualify-ci / prepare in 17s (ID 161525796188)
- qualify-ci / release-core-floor-smoke (ID 161525796458)
- qualify-ci / docs-build (ID 161525796530)
* qualify-ci / test (3.12) (ID 161525797481)
  * Run tests (coverage leg)
✓ qualify-ci / build-core / build-core in 10m19s (ID 161525797957)
✓ qualify-ci / lint in 5m6s (ID 161525798063)
- qualify-ci / test-shard (ID 161525798119)
✓ qualify-ci / tutorial-tests in 50s (ID 161525798202)
✓ qualify-ci / perf-floors in 10m29s (ID 161525798784)
✓ qualify-ci / visual-test in 33m45s (ID 161525798965)
✓ qualify-ci / test (3.14) in 1h7m13s (ID 161525798966)
✓ qualify-ci / ace-page-group-isolation in 1m45s (ID 161525799049)
✓ qualify-ci / test (3.13) in 1h23m40s (ID 161525799172)
✓ identity in 1m7s (ID 161525837126)
✓ exercise in 28s (ID 161526808108)
Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0 Release · 52215736176
Triggered via workflow_dispatch about 1 hour ago

JOBS
✓ exercise-legs (macos-latest, sdist) in 2m24s (ID 161525793712)
✓ build in 45s (ID 161525794046)
✓ exercise-legs (macos-latest, wheel) in 2m4s (ID 161525794233)
✓ qualify-prepare in 22s (ID 161525795176)
✓ exercise-legs (ubuntu-latest, sdist) in 53s (ID 161525795284)
- stash (ID 161525795384)
✓ exercise-legs (ubuntu-latest, wheel) in 1m13s (ID 161525795557)
✓ qualify-ci / prepare in 17s (ID 161525796188)
- qualify-ci / release-core-floor-smoke (ID 161525796458)
- qualify-ci / docs-build (ID 161525796530)
* qualify-ci / test (3.12) (ID 161525797481)
  * Run tests (coverage leg)
✓ qualify-ci / build-core / build-core in 10m19s (ID 161525797957)
✓ qualify-ci / lint in 5m6s (ID 161525798063)
- qualify-ci / test-shard (ID 161525798119)
✓ qualify-ci / tutorial-tests in 50s (ID 161525798202)
✓ qualify-ci / perf-floors in 10m29s (ID 161525798784)
✓ qualify-ci / visual-test in 33m45s (ID 161525798965)
✓ qualify-ci / test (3.14) in 1h7m13s (ID 161525798966)
✓ qualify-ci / ace-page-group-isolation in 1m45s (ID 161525799049)
✓ qualify-ci / test (3.13) in 1h23m40s (ID 161525799172)
✓ identity in 1m7s (ID 161525837126)
✓ exercise in 28s (ID 161526808108)
Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0 Release · 52215736176
Triggered via workflow_dispatch about 1 hour ago

JOBS
✓ exercise-legs (macos-latest, sdist) in 2m24s (ID 161525793712)
✓ build in 45s (ID 161525794046)
✓ exercise-legs (macos-latest, wheel) in 2m4s (ID 161525794233)
✓ qualify-prepare in 22s (ID 161525795176)
✓ exercise-legs (ubuntu-latest, sdist) in 53s (ID 161525795284)
- stash (ID 161525795384)
✓ exercise-legs (ubuntu-latest, wheel) in 1m13s (ID 161525795557)
✓ qualify-ci / prepare in 17s (ID 161525796188)
- qualify-ci / release-core-floor-smoke (ID 161525796458)
- qualify-ci / docs-build (ID 161525796530)
* qualify-ci / test (3.12) (ID 161525797481)
  * Run tests (coverage leg)
✓ qualify-ci / build-core / build-core in 10m19s (ID 161525797957)
✓ qualify-ci / lint in 5m6s (ID 161525798063)
- qualify-ci / test-shard (ID 161525798119)
✓ qualify-ci / tutorial-tests in 50s (ID 161525798202)
✓ qualify-ci / perf-floors in 10m29s (ID 161525798784)
✓ qualify-ci / visual-test in 33m45s (ID 161525798965)
✓ qualify-ci / test (3.14) in 1h7m13s (ID 161525798966)
✓ qualify-ci / ace-page-group-isolation in 1m45s (ID 161525799049)
✓ qualify-ci / test (3.13) in 1h23m40s (ID 161525799172)
✓ identity in 1m7s (ID 161525837126)
✓ exercise in 28s (ID 161526808108)
Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0 Release · 52215736176
Triggered via workflow_dispatch about 1 hour ago

JOBS
✓ exercise-legs (macos-latest, sdist) in 2m24s (ID 161525793712)
✓ build in 45s (ID 161525794046)
✓ exercise-legs (macos-latest, wheel) in 2m4s (ID 161525794233)
✓ qualify-prepare in 22s (ID 161525795176)
✓ exercise-legs (ubuntu-latest, sdist) in 53s (ID 161525795284)
- stash (ID 161525795384)
✓ exercise-legs (ubuntu-latest, wheel) in 1m13s (ID 161525795557)
✓ qualify-ci / prepare in 17s (ID 161525796188)
- qualify-ci / release-core-floor-smoke (ID 161525796458)
- qualify-ci / docs-build (ID 161525796530)
* qualify-ci / test (3.12) (ID 161525797481)
  * Run tests (coverage leg)
✓ qualify-ci / build-core / build-core in 10m19s (ID 161525797957)
✓ qualify-ci / lint in 5m6s (ID 161525798063)
- qualify-ci / test-shard (ID 161525798119)
✓ qualify-ci / tutorial-tests in 50s (ID 161525798202)
✓ qualify-ci / perf-floors in 10m29s (ID 161525798784)
✓ qualify-ci / visual-test in 33m45s (ID 161525798965)
✓ qualify-ci / test (3.14) in 1h7m13s (ID 161525798966)
✓ qualify-ci / ace-page-group-isolation in 1m45s (ID 161525799049)
✓ qualify-ci / test (3.13) in 1h23m40s (ID 161525799172)
✓ identity in 1m7s (ID 161525837126)
✓ exercise in 28s (ID 161526808108)
Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0 Release · 52215736176
Triggered via workflow_dispatch about 1 hour ago

JOBS
✓ exercise-legs (macos-latest, sdist) in 2m24s (ID 161525793712)
✓ build in 45s (ID 161525794046)
✓ exercise-legs (macos-latest, wheel) in 2m4s (ID 161525794233)
✓ qualify-prepare in 22s (ID 161525795176)
✓ exercise-legs (ubuntu-latest, sdist) in 53s (ID 161525795284)
- stash (ID 161525795384)
✓ exercise-legs (ubuntu-latest, wheel) in 1m13s (ID 161525795557)
✓ qualify-ci / prepare in 17s (ID 161525796188)
- qualify-ci / release-core-floor-smoke (ID 161525796458)
- qualify-ci / docs-build (ID 161525796530)
* qualify-ci / test (3.12) (ID 161525797481)
  * Run tests (coverage leg)
✓ qualify-ci / build-core / build-core in 10m19s (ID 161525797957)
✓ qualify-ci / lint in 5m6s (ID 161525798063)
- qualify-ci / test-shard (ID 161525798119)
✓ qualify-ci / tutorial-tests in 50s (ID 161525798202)
✓ qualify-ci / perf-floors in 10m29s (ID 161525798784)
✓ qualify-ci / visual-test in 33m45s (ID 161525798965)
✓ qualify-ci / test (3.14) in 1h7m13s (ID 161525798966)
✓ qualify-ci / ace-page-group-isolation in 1m45s (ID 161525799049)
✓ qualify-ci / test (3.13) in 1h23m40s (ID 161525799172)
✓ identity in 1m7s (ID 161525837126)
✓ exercise in 28s (ID 161526808108)
Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0 Release · 52215736176
Triggered via workflow_dispatch about 1 hour ago

JOBS
✓ exercise-legs (macos-latest, sdist) in 2m24s (ID 161525793712)
✓ build in 45s (ID 161525794046)
✓ exercise-legs (macos-latest, wheel) in 2m4s (ID 161525794233)
✓ qualify-prepare in 22s (ID 161525795176)
✓ exercise-legs (ubuntu-latest, sdist) in 53s (ID 161525795284)
- stash (ID 161525795384)
✓ exercise-legs (ubuntu-latest, wheel) in 1m13s (ID 161525795557)
✓ qualify-ci / prepare in 17s (ID 161525796188)
- qualify-ci / release-core-floor-smoke (ID 161525796458)
- qualify-ci / docs-build (ID 161525796530)
* qualify-ci / test (3.12) (ID 161525797481)
  * Run tests (coverage leg)
✓ qualify-ci / build-core / build-core in 10m19s (ID 161525797957)
✓ qualify-ci / lint in 5m6s (ID 161525798063)
- qualify-ci / test-shard (ID 161525798119)
✓ qualify-ci / tutorial-tests in 50s (ID 161525798202)
✓ qualify-ci / perf-floors in 10m29s (ID 161525798784)
✓ qualify-ci / visual-test in 33m45s (ID 161525798965)
✓ qualify-ci / test (3.14) in 1h7m13s (ID 161525798966)
✓ qualify-ci / ace-page-group-isolation in 1m45s (ID 161525799049)
✓ qualify-ci / test (3.13) in 1h23m40s (ID 161525799172)
✓ identity in 1m7s (ID 161525837126)
✓ exercise in 28s (ID 161526808108)
Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0 Release · 52215736176
Triggered via workflow_dispatch about 1 hour ago

JOBS
✓ exercise-legs (macos-latest, sdist) in 2m24s (ID 161525793712)
✓ build in 45s (ID 161525794046)
✓ exercise-legs (macos-latest, wheel) in 2m4s (ID 161525794233)
✓ qualify-prepare in 22s (ID 161525795176)
✓ exercise-legs (ubuntu-latest, sdist) in 53s (ID 161525795284)
- stash (ID 161525795384)
✓ exercise-legs (ubuntu-latest, wheel) in 1m13s (ID 161525795557)
✓ qualify-ci / prepare in 17s (ID 161525796188)
- qualify-ci / release-core-floor-smoke (ID 161525796458)
- qualify-ci / docs-build (ID 161525796530)
* qualify-ci / test (3.12) (ID 161525797481)
  * Run tests (coverage leg)
✓ qualify-ci / build-core / build-core in 10m19s (ID 161525797957)
✓ qualify-ci / lint in 5m6s (ID 161525798063)
- qualify-ci / test-shard (ID 161525798119)
✓ qualify-ci / tutorial-tests in 50s (ID 161525798202)
✓ qualify-ci / perf-floors in 10m29s (ID 161525798784)
✓ qualify-ci / visual-test in 33m45s (ID 161525798965)
✓ qualify-ci / test (3.14) in 1h7m13s (ID 161525798966)
✓ qualify-ci / ace-page-group-isolation in 1m45s (ID 161525799049)
✓ qualify-ci / test (3.13) in 1h23m40s (ID 161525799172)
✓ identity in 1m7s (ID 161525837126)
✓ exercise in 28s (ID 161526808108)
Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0 Release · 52215736176
Triggered via workflow_dispatch about 1 hour ago

JOBS
✓ exercise-legs (macos-latest, sdist) in 2m24s (ID 161525793712)
✓ build in 45s (ID 161525794046)
✓ exercise-legs (macos-latest, wheel) in 2m4s (ID 161525794233)
✓ qualify-prepare in 22s (ID 161525795176)
✓ exercise-legs (ubuntu-latest, sdist) in 53s (ID 161525795284)
- stash (ID 161525795384)
✓ exercise-legs (ubuntu-latest, wheel) in 1m13s (ID 161525795557)
✓ qualify-ci / prepare in 17s (ID 161525796188)
- qualify-ci / release-core-floor-smoke (ID 161525796458)
- qualify-ci / docs-build (ID 161525796530)
* qualify-ci / test (3.12) (ID 161525797481)
  * Run tests (coverage leg)
✓ qualify-ci / build-core / build-core in 10m19s (ID 161525797957)
✓ qualify-ci / lint in 5m6s (ID 161525798063)
- qualify-ci / test-shard (ID 161525798119)
✓ qualify-ci / tutorial-tests in 50s (ID 161525798202)
✓ qualify-ci / perf-floors in 10m29s (ID 161525798784)
✓ qualify-ci / visual-test in 33m45s (ID 161525798965)
✓ qualify-ci / test (3.14) in 1h7m13s (ID 161525798966)
✓ qualify-ci / ace-page-group-isolation in 1m45s (ID 161525799049)
✓ qualify-ci / test (3.13) in 1h23m40s (ID 161525799172)
✓ identity in 1m7s (ID 161525837126)
✓ exercise in 28s (ID 161526808108)
Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0 Release · 52215736176
Triggered via workflow_dispatch about 1 hour ago

JOBS
✓ exercise-legs (macos-latest, sdist) in 2m24s (ID 161525793712)
✓ build in 45s (ID 161525794046)
✓ exercise-legs (macos-latest, wheel) in 2m4s (ID 161525794233)
✓ qualify-prepare in 22s (ID 161525795176)
✓ exercise-legs (ubuntu-latest, sdist) in 53s (ID 161525795284)
- stash (ID 161525795384)
✓ exercise-legs (ubuntu-latest, wheel) in 1m13s (ID 161525795557)
✓ qualify-ci / prepare in 17s (ID 161525796188)
- qualify-ci / release-core-floor-smoke (ID 161525796458)
- qualify-ci / docs-build (ID 161525796530)
* qualify-ci / test (3.12) (ID 161525797481)
  * Run tests (coverage leg)
✓ qualify-ci / build-core / build-core in 10m19s (ID 161525797957)
✓ qualify-ci / lint in 5m6s (ID 161525798063)
- qualify-ci / test-shard (ID 161525798119)
✓ qualify-ci / tutorial-tests in 50s (ID 161525798202)
✓ qualify-ci / perf-floors in 10m29s (ID 161525798784)
✓ qualify-ci / visual-test in 33m45s (ID 161525798965)
✓ qualify-ci / test (3.14) in 1h7m13s (ID 161525798966)
✓ qualify-ci / ace-page-group-isolation in 1m45s (ID 161525799049)
✓ qualify-ci / test (3.13) in 1h23m40s (ID 161525799172)
✓ identity in 1m7s (ID 161525837126)
✓ exercise in 28s (ID 161526808108)
Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0 Release · 52215736176
Triggered via workflow_dispatch about 1 hour ago

JOBS
✓ exercise-legs (macos-latest, sdist) in 2m24s (ID 161525793712)
✓ build in 45s (ID 161525794046)
✓ exercise-legs (macos-latest, wheel) in 2m4s (ID 161525794233)
✓ qualify-prepare in 22s (ID 161525795176)
✓ exercise-legs (ubuntu-latest, sdist) in 53s (ID 161525795284)
- stash (ID 161525795384)
✓ exercise-legs (ubuntu-latest, wheel) in 1m13s (ID 161525795557)
✓ qualify-ci / prepare in 17s (ID 161525796188)
- qualify-ci / release-core-floor-smoke (ID 161525796458)
- qualify-ci / docs-build (ID 161525796530)
* qualify-ci / test (3.12) (ID 161525797481)
  * Run tests (coverage leg)
✓ qualify-ci / build-core / build-core in 10m19s (ID 161525797957)
✓ qualify-ci / lint in 5m6s (ID 161525798063)
- qualify-ci / test-shard (ID 161525798119)
✓ qualify-ci / tutorial-tests in 50s (ID 161525798202)
✓ qualify-ci / perf-floors in 10m29s (ID 161525798784)
✓ qualify-ci / visual-test in 33m45s (ID 161525798965)
✓ qualify-ci / test (3.14) in 1h7m13s (ID 161525798966)
✓ qualify-ci / ace-page-group-isolation in 1m45s (ID 161525799049)
✓ qualify-ci / test (3.13) in 1h23m40s (ID 161525799172)
✓ identity in 1m7s (ID 161525837126)
✓ exercise in 28s (ID 161526808108)
Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0 Release · 52215736176
Triggered via workflow_dispatch about 1 hour ago

JOBS
✓ exercise-legs (macos-latest, sdist) in 2m24s (ID 161525793712)
✓ build in 45s (ID 161525794046)
✓ exercise-legs (macos-latest, wheel) in 2m4s (ID 161525794233)
✓ qualify-prepare in 22s (ID 161525795176)
✓ exercise-legs (ubuntu-latest, sdist) in 53s (ID 161525795284)
- stash (ID 161525795384)
✓ exercise-legs (ubuntu-latest, wheel) in 1m13s (ID 161525795557)
✓ qualify-ci / prepare in 17s (ID 161525796188)
- qualify-ci / release-core-floor-smoke (ID 161525796458)
- qualify-ci / docs-build (ID 161525796530)
* qualify-ci / test (3.12) (ID 161525797481)
  * Run tests (coverage leg)
✓ qualify-ci / build-core / build-core in 10m19s (ID 161525797957)
✓ qualify-ci / lint in 5m6s (ID 161525798063)
- qualify-ci / test-shard (ID 161525798119)
✓ qualify-ci / tutorial-tests in 50s (ID 161525798202)
✓ qualify-ci / perf-floors in 10m29s (ID 161525798784)
✓ qualify-ci / visual-test in 33m45s (ID 161525798965)
✓ qualify-ci / test (3.14) in 1h7m13s (ID 161525798966)
✓ qualify-ci / ace-page-group-isolation in 1m45s (ID 161525799049)
✓ qualify-ci / test (3.13) in 1h23m40s (ID 161525799172)
✓ identity in 1m7s (ID 161525837126)
✓ exercise in 28s (ID 161526808108)
Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0 Release · 52215736176
Triggered via workflow_dispatch about 2 hours ago

JOBS
✓ exercise-legs (macos-latest, sdist) in 2m24s (ID 161525793712)
✓ build in 45s (ID 161525794046)
✓ exercise-legs (macos-latest, wheel) in 2m4s (ID 161525794233)
✓ qualify-prepare in 22s (ID 161525795176)
✓ exercise-legs (ubuntu-latest, sdist) in 53s (ID 161525795284)
- stash (ID 161525795384)
✓ exercise-legs (ubuntu-latest, wheel) in 1m13s (ID 161525795557)
✓ qualify-ci / prepare in 17s (ID 161525796188)
- qualify-ci / release-core-floor-smoke (ID 161525796458)
- qualify-ci / docs-build (ID 161525796530)
* qualify-ci / test (3.12) (ID 161525797481)
  * Run tests (coverage leg)
✓ qualify-ci / build-core / build-core in 10m19s (ID 161525797957)
✓ qualify-ci / lint in 5m6s (ID 161525798063)
- qualify-ci / test-shard (ID 161525798119)
✓ qualify-ci / tutorial-tests in 50s (ID 161525798202)
✓ qualify-ci / perf-floors in 10m29s (ID 161525798784)
✓ qualify-ci / visual-test in 33m45s (ID 161525798965)
✓ qualify-ci / test (3.14) in 1h7m13s (ID 161525798966)
✓ qualify-ci / ace-page-group-isolation in 1m45s (ID 161525799049)
✓ qualify-ci / test (3.13) in 1h23m40s (ID 161525799172)
✓ identity in 1m7s (ID 161525837126)
✓ exercise in 28s (ID 161526808108)
Refreshing run status every 60 seconds. Press Ctrl+C to quit.

* release/v0.20.0 Release · 52215736176
Triggered via workflow_dispatch about 2 hours ago

JOBS
✓ exercise-legs (macos-latest, sdist) in 2m24s (ID 161525793712)
✓ build in 45s (ID 161525794046)
✓ exercise-legs (macos-latest, wheel) in 2m4s (ID 161525794233)
✓ qualify-prepare in 22s (ID 161525795176)
✓ exercise-legs (ubuntu-latest, sdist) in 53s (ID 161525795284)
- stash (ID 161525795384)
✓ exercise-legs (ubuntu-latest, wheel) in 1m13s (ID 161525795557)
✓ qualify-ci / prepare in 17s (ID 161525796188)
- qualify-ci / release-core-floor-smoke (ID 161525796458)
- qualify-ci / docs-build (ID 161525796530)
X qualify-ci / test (3.12) in 2h0m20s (ID 161525797481)
✓ qualify-ci / build-core / build-core in 10m19s (ID 161525797957)
✓ qualify-ci / lint in 5m6s (ID 161525798063)
- qualify-ci / test-shard (ID 161525798119)
✓ qualify-ci / tutorial-tests in 50s (ID 161525798202)
✓ qualify-ci / perf-floors in 10m29s (ID 161525798784)
✓ qualify-ci / visual-test in 33m45s (ID 161525798965)
✓ qualify-ci / test (3.14) in 1h7m13s (ID 161525798966)
✓ qualify-ci / ace-page-group-isolation in 1m45s (ID 161525799049)
✓ qualify-ci / test (3.13) in 1h23m40s (ID 161525799172)
✓ identity in 1m7s (ID 161525837126)
✓ exercise in 28s (ID 161526808108)
* qualify (ID 161578067532)
  X Fail the verdict when qualification is red

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify: .github#12

X Process completed with exit code 1.
qualify: .github#35

X QUALIFY_RED(lint:harness, test (3.13):harness, test (3.14):harness, lint:missing, test (3.12):harness, test (3.13):missing, test (3.14):missing, qualification:harness)
qualify: .github#34

X release/v0.20.0 Release · 52215736176
Triggered via workflow_dispatch about 2 hours ago

JOBS
✓ exercise-legs (macos-latest, sdist) in 2m24s (ID 161525793712)
✓ build in 45s (ID 161525794046)
✓ exercise-legs (macos-latest, wheel) in 2m4s (ID 161525794233)
✓ qualify-prepare in 22s (ID 161525795176)
✓ exercise-legs (ubuntu-latest, sdist) in 53s (ID 161525795284)
- stash (ID 161525795384)
✓ exercise-legs (ubuntu-latest, wheel) in 1m13s (ID 161525795557)
✓ qualify-ci / prepare in 17s (ID 161525796188)
- qualify-ci / release-core-floor-smoke (ID 161525796458)
- qualify-ci / docs-build (ID 161525796530)
X qualify-ci / test (3.12) in 2h0m20s (ID 161525797481)
✓ qualify-ci / build-core / build-core in 10m19s (ID 161525797957)
✓ qualify-ci / lint in 5m6s (ID 161525798063)
- qualify-ci / test-shard (ID 161525798119)
✓ qualify-ci / tutorial-tests in 50s (ID 161525798202)
✓ qualify-ci / perf-floors in 10m29s (ID 161525798784)
✓ qualify-ci / visual-test in 33m45s (ID 161525798965)
✓ qualify-ci / test (3.14) in 1h7m13s (ID 161525798966)
✓ qualify-ci / ace-page-group-isolation in 1m45s (ID 161525799049)
✓ qualify-ci / test (3.13) in 1h23m40s (ID 161525799172)
✓ identity in 1m7s (ID 161525837126)
✓ exercise in 28s (ID 161526808108)
X qualify in 36s (ID 161578067532)
  X Fail the verdict when qualification is red
X publish in 31s (ID 161578399154)
  X Run the promotion predicate for this candidate
- confirm-install (ID 161578705328)
- confirm (ID 161578706385)

ANNOTATIONS
! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, actions/upload-artifact@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
qualify: .github#12

X Process completed with exit code 1.
qualify: .github#35

X QUALIFY_RED(lint:harness, test (3.13):harness, test (3.14):harness, lint:missing, test (3.12):harness, test (3.13):missing, test (3.14):missing, qualification:harness)
qualify: .github#34

! Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/download-artifact@v4, astral-sh/setup-uv@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
publish: .github#3

X Process completed with exit code 1.
publish: .github#86

X qualification: QUALIFY_RED(lint:harness, test (3.13):harness, test (3.14):harness, lint:missing, test (3.12):harness, test (3.13):missing, test (3.14):missing, qualification:harness); exercise: exercise history omits one or more earlier attempts
publish: .github#85

! Failed to restore: Cache service responded with 400
publish: .github#24


