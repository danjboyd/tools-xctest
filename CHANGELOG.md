# Changelog

Releases of this fork (danjboyd/tools-xctest). Versions are tagged
`vX.Y.Z`; 0.1.x are upstream's (gnustep/tools-xctest).

## 0.9.0

UI testing for hosted tests (issue #26), and the testing guide on Windows.

- `libXCTestUI` (`#import <XCTest/XCUI.h>`): Apple's `XCUIApplication`,
  `XCUIElement` and `XCUIElementQuery` names for finding an application's
  windows, controls and menu items, clicking them, typing into them and
  waiting for the UI to change, from main-thread tests or from the UI test
  thread. An action a user couldn't perform (a disabled, hidden or
  ambiguous element) fails the test. With xctest.make, set
  `<Bundle>_XCTEST_UI = yes`; it's built when gnustep-gui is installed.
  Linux only, as `-host` is.
- Screenshots of elements, windows and the application, as attachments.
  A screenshot includes changes that haven't been drawn yet.
- Sheets: `sheets` finds a window's attached sheet (XCUIElementTypeSheet),
  under that window rather than among the application's windows. GNUstep
  runs a sheet modally, so tests answer it from the UI test thread.
- Not yet: tables, double clicks, and keys other than typed text.
- Docs: the [testing guide](Docs/testing-your-app.md) installs tools-xctest
  with `gnustep install tools-xctest` (gnustep-cli 0.1.9), and covers
  Windows; CI follows it on clean Ubuntu and Windows installs. The design
  for the remaining UI testing work is in `Docs/ui-testing-design.md`.

## 0.8.1

A fix for code coverage on Windows, and a guide for testing an app.

- Code coverage on Windows: when another process briefly has the profile
  open, or is replacing it at the same moment, `xctest` now retries the
  replacement for up to about 2 seconds instead of failing with "could not
  write". Two runs writing into the same directory both succeed.
- Docs: [Testing your app with tools-xctest](Docs/testing-your-app.md) goes
  from a gnustep-cli install to a passing test, with the example in
  `Examples/FirstTest`. CI follows it on a clean install.
- Examples: `Examples/PackagedAppTests` runs an app's tests before
  gnustep-packager builds its MSI or Linux AppImage.

## 0.8.0

Hosted tests that drive modal windows, an `xctest(1)` man page, and code
coverage reports.

- Code coverage on Windows: the merged profile replaces the previous one in
  one step (`MoveFileExW`), as elsewhere. Before, it was removed and then
  moved in, so two runs into the same directory could fail, and a failed
  move lost the previous profile.
- Hosted tests can drive modal windows: a test class whose
  `+runsOnUITestThread` returns YES runs on a separate test thread while the
  application's main thread keeps running, and reaches the application
  through `GSXCTestMainThread`. It provides queries, and actions that report
  when they're parked in a modal loop. Both have timeouts. After each test,
  modal sessions it left are ended. Other classes, and runs with no
  opted-in class, are unchanged.
- An `xctest(1)` man page, installed by gnustep-make (in the domain's man
  directory) and Meson (`mandir`). A regression check keeps its options in
  step with `xctest -h`.
- Code coverage: `xctest -enable-code-coverage YES` (or `-coverage-output
  <dir>`) merges the run's LLVM profiles, from parallel workers and hosted
  apps too, into `<dir>/<TestTarget>.profdata` for `llvm-cov`.
- `make coverage` in `xctest.make` builds the test bundles instrumented,
  runs them with coverage, and writes a summary, lcov and HTML per bundle.

## 0.7.0

Not tagged on its own; these changes were first released in 0.8.0.

Swift test targets: with a Swift toolchain that has GNUstep's Objective-C
interop, Swift test classes are built with `xctest.make` and run by
`xctest`, with an optional Swift overlay for Apple's Swift names. Without
such a toolchain, nothing changes: the Swift parts aren't built.

For Swift test targets, which need a Swift toolchain with GNUstep's
Objective-C interop:

- Throwing test methods, `-(BOOL)testFooAndReturnError:(NSError **)`, as a
  Swift `func testFoo() throws` is seen from Objective-C, are found and run,
  and reported and selected as `testFoo`. A returned error fails the test.
- The headers are installed with a `module.modulemap`, so `import XCTest`
  works from Swift and `@import XCTest;` from Objective-C with modules.
- A Swift test class is registered as `Module.Class`. It's listed and
  selected as `Class`, as Apple's test identifiers are, and its full name
  still selects it. Output and reports keep the full name. `-XCTest` also
  accepts `Module.Class.method`.
- A Swift overlay (`XCTest/Swift`) adds `XCTAssert*`, `XCTFail`,
  `XCTUnwrap`, `XCTSkip`, `XCTSkipIf` and `XCTSkipUnless` for Swift tests,
  with the signatures and messages of Apple's XCTest. It builds only with a
  GNUstep-interop `swiftc` (gnustep-make `XCTEST_SWIFTC`, Meson
  `-Dswift=enabled`), so Objective-C-only builds are unchanged.
- Async tests: `-testFooWithCompletionHandler:` methods (how a Swift
  `func testFoo() async` reaches Objective-C) run as `testFoo`, until their
  completion block is called. With an extended block signature saying the
  block takes an `NSError *` (`async throws`), that error fails or skips the
  test.
  `continueAfterFailure = false` records the failure without stopping the
  body, because unwinding through `@MainActor`'s main queue hangs later tests.
- The Swift overlay has Apple's names for expectations and waits, such as
  `expectation(description:)` and `wait(for:timeout:enforceOrder:)`.
  `XCTWaiterResult` is a Swift enum (`.completed`).
- `await fulfillment(of:timeout:enforceOrder:)` for Swift `async` tests waits
  without blocking, so a `@MainActor` test's main-queue callbacks can run.
- `-setUpWithCompletionHandler:` and `-tearDownWithCompletionHandler:`, which a
  Swift `setUp() async throws` and `tearDown() async throws` override, run first
  and last around a test.
- The Swift overlay has Apple's names for attachments, `measure(metrics:)` and
  `XCTContext.runActivity(named:block:)` and `XCTExpectFailure`'s forms.
  `XCTAttachmentLifetime` is a Swift enum (`.keepAlways`).
- `addTeardownBlock` takes an `async throws` closure from Swift.
- What Swift needs from the headers is kept in `GSXCTestSwift.h` (macros) and
  `GSXCTestSwiftOverlay.h` (methods only the overlay calls). The other headers
  are plain Objective-C unless Swift imports them; the enums keep their
  `unsigned int` size either way.
- `xctest.make` builds Swift test bundles from `<Bundle>_SWIFT_FILES`, with
  gnustep-swift's tools-make: it links the libraries the Swift objects ask
  for (which `bundle.make` doesn't) and, with `XCTEST_INCLUDE_DIR` and
  `XCTEST_LIBRARY_DIR`, an uninstalled tools-xctest's module map and Swift
  overlay. With a gnustep-make that can't build Swift, such a bundle is an
  error.
- A throwing test, `-setUpWithError:` or `-tearDownWithError:` can return
  an `NSError` in `_XCT_CONTROL_FLOW_ERROR_DOMAIN` to skip the test, or to
  end it without recording the error again (Swift's `XCTSkip` and
  `XCTUnwrap` do).
- The Swift overlay's build records its compiler (`swiftc --version`'s
  version and target) in `XCTest.swiftversion`, installed beside
  `XCTest.swiftmodule`. A module loads only in the compiler that built it,
  so `xctest.make` stops a Swift test bundle built with a different one,
  naming both, instead of failing on an unreadable module.
  `XCTEST_SWIFT_VERSION_CHECK=no` turns the check off.
- `xctest-swift-check`, installed with the Swift overlay, builds a small
  Swift test bundle with the installed tools-xctest and gnustep-swift's
  tools-make, runs it, and checks its four tests passed: a smoke test of a
  Swift-capable install, e.g. for a package's CI. `--keep` leaves the bundle.

Fixed:

- With `continueAfterFailure = NO`, a failure in a run loop callback during
  a wait no longer unwinds the callback, which left libdispatch's main queue
  stuck, so later waits on it timed out, or was swallowed by an `NSTimer`, so
  the wait itself timed out. The test now stops when the wait returns.
- gnustep-make's `make install DESTDIR=...` put the Swift overlay
  (`XCTest.swiftmodule`, `XCTest.swiftdoc`, `libXCTestSwift`) under DESTDIR
  twice. CI now checks what `make install` and `meson install` install, with
  and without the overlay, against `Tests/Install/manifest.txt`.

## 0.6.0

Performance testing: steadier regression checks, hardware counters,
baselines per machine and a JSON report, with no new dependencies. The
design choices are recorded in `Docs/decisions-0.6.md`.

Performance tests whose results change: `measureWithMetrics:options:block:`
(and its variants) now runs its block once more first, as a warm-up that isn't
counted, as Apple's XCTest does, so their averages can differ from 0.5.x.
`-performance-warmup-iterations 0` restores the old behaviour.

- Performance baselines can be judged statistically: `-update-performance-baselines`
  records each measurement's `stddev` and `count` (a `"version": 2` file), and
  a test then fails only if it is past `maxPercentRegression` and
  significantly worse (Welch's t-test). Otherwise the result is
  inconclusive: a warning, or a failure with `-performance-inconclusive-fails
  YES`. Entries can set `maxPercentRelativeStandardDeviation` too.
- Measurements report their median and minimum (console and JUnit).
- `-performance-warmup-iterations <n>` sets the number of warm-up runs.
- Hardware counters on Linux, read with `perf_event_open` (no library
  needed): `XCTCPUMetric` reports instructions retired and cycles, as
  Apple's does, and the new `GSXCTHardwareCounterMetric` cache and branch
  misses. Where the kernel doesn't allow them, they're left out with one log
  line; `XCTEST_PERF_COUNTERS=0` turns them off.
- Baselines for particular machines, in an entry's `"machines"`, override
  its own. Machines are named by `-performance-machine-id`,
  `XCTEST_MACHINE_ID`, or their CPU, cores and architecture
  (`+[GSXCTestRunner defaultPerformanceMachineIdentifier]`), and recorded
  under `"machines"` when named.
- `-performance-report <path>` writes the run's measurements as JSON, with
  their statistics, baselines and verdicts; JUnit reports give each test's
  measurements as `<properties>`.
- The metric regression checks spin on CPU time, so a busy machine doesn't
  fail them.

## 0.5.1

- The README has Install and Example sections (with real runner output), and
  a release workflow attaches a source archive and a Windows (MSYS2 clang64)
  build to each tagged GitHub release.
- Windows CI works around MSYS2's gnustep-base 1.31.1-10 header, which
  clang 23 rejects (gnustep/libs-base#809); the README says how to apply
  the same fix locally.
- Regression checks that parallel runs log each measurement and fail a test
  that regresses against its performance baseline (both already worked).
- Upstream's CRLF line endings are restored in `XCTestAssertions.h`,
  `XCTestAssertionsImpl.h` and `GSXCTestRunner.h`.
- Restored three upstream fixes the merge had lost: `+[GSXCTestRunner
  sharedRunner]` is synchronized, `expectedFulfillmentCount` rejects 0,
  and test-class discovery retries if classes are added while it runs.
- The README is upstream's again, extended with the fork's features; the
  merge had kept an older README.
- Upstream's method style in its files, and K&R braces in the runner;
  `XCTestCase.h` again declares the waiting API (via the category
  header). `AGENTS.md` describes the fork's layout and tests; `xctest.make`
  and `xctest-bundle` carry the LGPL notice.

## 0.5.0

This release is built on upstream's rewrite of tools-xctest
(gnustep/tools-xctest 5c84fc3), merged into the fork.

Runs that used to pass can now fail: a run in which no test executes,
and a `-XCTest` or `-only-testing` selection that matches no test, both
exit nonzero. `+tearDown` now also runs after a failed `+setUp`.

- CI: GitHub Actions builds and tests on Linux (clang, libobjc2; make
  check and meson test) and Windows (MSYS2 clang64; make check).
- Builds and runs on Windows (MSYS2 clang64): the CPU, memory and
  storage metrics use the Windows process APIs, parallel workers find
  `xctest` without `/proc`, and a crashed worker's status is shown in
  hex (`status 0xC0000409`). `xctest` writes `\n` line endings there
  too. `-host` and `libXCTestHost` are left out, since they need
  `LD_PRELOAD`. `xctest-bundle` names a DLL's copy `<Name>.dll`.
- The time-limit watchdog creates its lock in `+initialize` instead of
  with `pthread_once`.
- Merged upstream's rewrite (gnustep/tools-xctest 5c84fc3): its
  `AGENTS.md`, `Tests/Regression.m` and `Tests/run.sh` (now part of
  `make check` and `meson test`), and these behaviours:
  - A run in which no test executes fails, as does each `-XCTest` or
    `-only-testing` selection that matches no test ("No tests matched
    '<selection>'."), also with `-list-tests`.
  - `-XCTest` accepts `Class.method` as well as `Class/method`.
  - `+tearDown` runs even if `+setUp` failed or skipped the class.
  - `-[XCTestCase failureCount]` (GNUstep extension); `-invokeTest`
    called directly runs the test in a run of its own.
  - `-initWithSelector:` rejects selectors that aren't test methods, and
    a test case without an invocation fails.
  - Accuracy assertions take integers as well as floating-point values,
    compared without overflow; a negative or NaN accuracy never matches.
  - Assertion messages may use a non-literal format string.
  - The wait handler's timeout error names the unfulfilled expectations.
- Fixes: an exception thrown while evaluating an assertion's arguments
  is an unexpected failure, not an expected one (gnustep/tools-xctest#10);
  `XCTAssertGreaterThan`, `...LessThan` and the `OrEqual` forms fail for
  NaN operands. The fork already behaved as gnustep/tools-xctest#9 and
  #11 ask; `Tests/Regression.m` now checks those too.
- `XCTMetric`'s memory and storage errors use `XCTestErrorDomain`.
- Line endings are LF, except in upstream's CRLF files. (As released,
  0.5.0 also converted three of upstream's CRLF files to LF; the next
  release restores them.)

## 0.4.0

- Randomized execution order: `-test-execution-order random`, with the
  seed logged and recorded in JUnit reports, and
  `-test-execution-order-seed <n>` to repeat an order.
- The `XCTMetric` performance API: `measureWithMetrics:options:block:`,
  `XCTMeasureOptions`, and the clock, CPU, memory and storage metrics;
  baselines per metric.
- Parallel execution: `-parallel-testing-enabled YES` and
  `-parallel-testing-worker-count <n>` run each test class in a worker
  process; a crashed or hung worker only affects its own class.
- Apple's `-XCTest <tests>` selection syntax; `.xctest` bundles.
- Build-system helpers: `xctest.make` for gnustep-make projects
  (`include $(GNUSTEP_MAKEFILES)/Auxiliary/xctest.make`, `make check`)
  and the `xctest-bundle` script for Meson and other build systems.

## 0.3.0

- Every failure is an `XCTIssue` recorded with `-[XCTestCase recordIssue:]`,
  with a type, source location (`XCTSourceCodeContext`), associated error
  and attachments; `XCTMutableIssue`. Overrides of
  `-recordFailureWithDescription:...` keep working. Observers get
  `testCase:didRecordIssue:` and `testSuite:didRecordIssue:`.
- Per-test time limits: `executionTimeAllowance`, and
  `-test-timeouts-enabled`, `-default-test-execution-time-allowance` and
  `-maximum-test-execution-time-allowance`. A test that runs out of time
  fails, the reports are finished, and xctest exits.
- `XCTContext` activities (`runActivityNamed:block:`); failures inside
  one are reported with its path, and `-output-format apple` prints
  Apple's `t =` lines.
- `XCTAttachment`, from tests, activities and issues; saved under
  `-attachments-path` (or next to the `-junit-report`) and linked from the
  JUnit report.

## 0.2.1

- Fix a leak: test cases and their runs retained each other.
- Report failures that arrive outside their test's lifetime.
- Only void, argument-less methods are tests; assertion macro locals no
  longer collide with the caller's variables.
- Fix the XCTSkipIf/XCTSkipUnless message mangled by the macro rename.
- Fix suites that contain suites.

## 0.2.0

- Apple-style `-only-testing` / `-skip-testing` filters.
- Full test lifecycle: class and instance set up and tear down, teardown
  blocks, `continueAfterFailure`.
- `XCTSkip`, descriptive assertion messages, `XCTExpectFailure`.
- Asynchronous testing with `XCTestExpectation` and `XCTWaiter`.
- Apple's `XCTestSuite` / `XCTestRun` / `XCTestObservation` object model.
- Performance tests (`measureBlock:`) with JSON baselines.
- `-output-format apple`, JUnit reports, `-list-tests`, a failed-test
  summary, and test repetition (`-test-iterations`,
  `-run-tests-until-failure`, `-retry-tests-on-failure`).
- Hosted tests: `xctest -host App.app`, via libXCTestHost.
