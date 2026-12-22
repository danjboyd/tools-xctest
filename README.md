# tools-xctest

An Objective-C XCTest compatibility library and command-line test runner for
GNUstep. Build with `make` in a configured GNUstep development environment.
The library requires Objective-C exceptions and blocks support.

Link test bundles or standalone test programs against `libXCTest` and import
`<XCTest/XCTest.h>`. For an uninstalled build, add this repository to the header
search path and `XCTest/obj` to the library search path. On Linux, put
`XCTest/obj` in `LD_LIBRARY_PATH` when running against the local library.

```sh
xctest path/to/Tests.bundle
xctest -XCTest ExampleTests path/to/Tests.bundle
xctest -XCTest ExampleTests.testAddition,OtherTests.testParsing path/to/Tests.bundle
```

`-XCTest All` runs all discovered tests. Apple's `Class/method` form works as
well as `Class.method`. Exit status is zero only when at least one test executes
and every selected test succeeds. Invalid bundles, unknown options, unmatched
filters (each selection is checked), empty runs, assertion failures, and
uncaught exceptions return nonzero.

## Installing

If you installed GNUstep with gnustep-cli,
[Testing your app with tools-xctest](Docs/testing-your-app.md) goes step by
step from installing tools-xctest to a passing test.

Each [release](https://github.com/danjboyd/tools-xctest/releases) has a source
archive and a Windows (MSYS2 clang64) build; unzip the Windows build into the
MSYS2 root.

Build and install with GNUstep Make, in a shell where `GNUstep.sh` has been
sourced (install as a user who can write to the GNUstep domain, or with
`sudo -E`):

```sh
make
make check        # optional: the regression suite
make install
```

This installs `libXCTest`, the headers, the `xctest` runner and its man page
(`man xctest` lists every option), `libXCTestHost` for hosted tests, and the
`xctest.make` and `xctest-bundle` build helpers.

On Windows, in an MSYS2 CLANG64 shell:

```sh
pacman -S make mingw-w64-clang-x86_64-clang mingw-w64-clang-x86_64-libobjc2 \
  mingw-w64-clang-x86_64-libdispatch mingw-w64-clang-x86_64-gnustep-make \
  mingw-w64-clang-x86_64-gnustep-base
. /clang64/share/GNUstep/Makefiles/GNUstep.sh
export ADDITIONAL_CPPFLAGS=-DHAVE_MODE_T   # MSYS2's libdispatch headers
make && make install
```

With clang 23, MSYS2's gnustep-base 1.31.1-10 fails to compile
`NSBackgroundActivityScheduler.h` ("'__block' is not allowed on an Objective-C
instance variable"). Until MSYS2 picks up the fix (gnustep/libs-base#809),
remove `BLOCK_SCOPE` from the `_block` instance variable in
`/clang64/include/Foundation/NSBackgroundActivityScheduler.h`.

## Example

```objc
#import <XCTest/XCTest.h>

@interface CalculatorTests : XCTestCase
@end

@implementation CalculatorTests

- (void)testAddition
{
  XCTAssertEqual(2 + 2, 4);
}

- (void)testDivision
{
  XCTAssertEqualWithAccuracy(1.0 / 3.0, 0.33, 0.001, @"rounding");
}

- (void)testSortPerformance
{
  [self measureBlock:^{
    NSMutableArray *a = [NSMutableArray array];
    for (int i = 0; i < 20000; i++)
      [a addObject:[NSNumber numberWithInt:(i * 7919) % 20000]];
    [a sortUsingSelector:@selector(compare:)];
  }];
}

@end
```

Built into `CalculatorTests.xctest` (see [Building test bundles](#building-test-bundles))
and run with `xctest -output-format apple CalculatorTests.xctest`:

```
Test Suite 'All tests' started at 2026-10-15 16:43:57.916.
Test Suite 'CalculatorTests.xctest' started at 2026-10-15 16:43:57.916.
Test Suite 'CalculatorTests' started at 2026-10-15 16:43:57.917.
Test Case '-[CalculatorTests testAddition]' started.
Test Case '-[CalculatorTests testAddition]' passed (0.000 seconds).
Test Case '-[CalculatorTests testDivision]' started.
CalculatorTests.m:15: error: -[CalculatorTests testDivision] : ((1.0 / 3.0) equal to (0.33) +/- (0.001)) failed: ("0.33333333333333331") is not equal to ("0.33") +/- ("0.001"): rounding
Test Case '-[CalculatorTests testDivision]' failed (0.000 seconds).
Test Case '-[CalculatorTests testSortPerformance]' started.
Test Case '-[CalculatorTests testSortPerformance]' measured [Time, seconds] average: 0.008, relative standard deviation: 6.517%, values: [0.008655, 0.006624, 0.008087, 0.008146, 0.008069, 0.008280, 0.008082, 0.008091, 0.007997, 0.008061], performanceMetricID:com.apple.XCTPerformanceMetric_WallClockTime, baselineName: "", baselineAverage: , polarity: prefers smaller, maxPercentRegression: 10.000%
Test Case '-[CalculatorTests testSortPerformance]' passed (0.081 seconds).
Test Suite 'CalculatorTests' failed at 2026-10-15 16:43:57.998.
	 Executed 3 tests, with 1 failure (0 unexpected) in 0.081 (0.081) seconds
Test Suite 'CalculatorTests.xctest' failed at 2026-10-15 16:43:57.998.
	 Executed 3 tests, with 1 failure (0 unexpected) in 0.081 (0.082) seconds
Test Suite 'All tests' failed at 2026-10-15 16:43:57.998.
	 Executed 3 tests, with 1 failure (0 unexpected) in 0.081 (0.082) seconds

Failing tests:
	-[CalculatorTests testDivision]: CalculatorTests.m:15: ((1.0 / 3.0) equal to (0.33) +/- (0.001)) failed: ("0.33333333333333331") is not equal to ("0.33") +/- ("0.001"): rounding
```

`xctest` exits with status 1 because a test failed. Without `-output-format
apple`, the same results are logged as `XCTest: ...` lines, ending in a
summary of the failed tests. `-junit-report results.xml` writes them as JUnit
XML for CI.

## Building with Meson

As an alternative to GNUstep Make, use Meson with Clang and a configured
GNUstep environment:

```sh
OBJC=clang meson setup build
meson compile -C build
meson install -C build
```

The runner is part of `libXCTest`; its public header is
`<XCTest/GSXCTestRunner.h>`.

It also builds and runs on Windows with MSYS2 (clang64) and GNUstep Make,
except for hosted tests (`-host`), which need `LD_PRELOAD`. There, test bundles'
executables are `<Name>.dll`.

There's no macOS build: clang implements the GNUstep Objective-C runtime's
v2 ABI (`gnustep-2.x`, which libobjc2 and xctest use) only for ELF and COFF,
not macOS's Mach-O, so libobjc2 doesn't build there.

## Supported behavior

- Discovery of `void` instance methods whose names start with `test` and which
  take no arguments, including inherited methods and subclass overrides.
  Classes and methods run in alphabetical order, with a fresh instance per test.
- Throwing tests: `-(BOOL)testFooAndReturnError:(NSError **)error`, which is
  how a Swift `func testFoo() throws` appears to Objective-C, is a test named
  `testFoo` (in output, reports and `-only-testing:`). Returning `NO` fails
  it with the error's description.
- Swift test classes, which the Swift runtime registers under
  module-qualified names (`MyTests.FooTests`): identifiers (`-list-tests`,
  `-only-testing:`, `-skip-testing:`, `-XCTest`) leave the module out, as
  Apple's do (`MyTests/FooTests/testBar`). The full name also selects them,
  and output and reports show it (`-[MyTests.FooTests testBar]`).
- Class `+setUp` / `+tearDown` and instance `-setUp` / `-tearDown`, plus
  `-setUpWithError:`, `-tearDownWithError:` and `-addTeardownBlock:`. Instance
  teardown runs even when setup or the test throws; class teardown runs after
  class setup failures. Uncaught exceptions are recorded as failures.
- Selector- and invocation-based test construction, `name`, `invocation`,
  `invokeTest`, `continueAfterFailure` (default `YES`), and overridable
  `recordFailureWithDescription:inFile:atLine:expected:` and `recordIssue:`.
  The GNUstep extension `failureCount` reports failures for the latest run.
  Standalone cases work without linking the runner.
- Boolean, nil, object/scalar equality, identity, ordering, accuracy, and
  exception assertions. Diagnostics include expressions, values, file/line, and
  optional formatted messages. Expressions are evaluated once; an exception
  thrown while evaluating them is an unexpected failure.
  Accuracy comparisons support integers and floating-point values without
  integer subtraction overflow. NaN operands or a negative/NaN accuracy never
  yield equality, and ordering assertions fail for NaN operands.
- `XCTSkip`, `XCTSkipIf` and `XCTSkipUnless`, in a test or in `+setUp` (which
  skips the whole class), and `XCTExpectFailure` for known failures.
- `XCTestExpectation`, fulfillment counts, inverted expectations, and
  over-fulfillment checks (`assertForOverFulfill`, on by default for
  expectations a test case creates). `fulfill` is thread-safe.
  `waitForExpectationsWithTimeout:handler:` and
  `waitForExpectations:timeout:` (and `enforceOrder:`) pump the calling thread's
  default run loop. Timeouts and expectation violations record failures;
  completion handlers receive an `NSError` on failure. Case-created expectations
  must be waited on. Notification, KVO and predicate expectations, and
  `XCTWaiter` for waiting without failing the test.
- Apple's object model: `XCTestSuite`, `XCTestRun` (`XCTestCaseRun`,
  `XCTestSuiteRun`), `XCTestObservation` and `XCTestObservationCenter`, and
  `XCTIssue` for every failure.
- `XCTContext` activities, `XCTAttachment`, and performance tests
  (`measureBlock:` and the `XCTMetric` API).
- In the runner: Apple-style `-only-testing` / `-skip-testing` filters,
  Apple-format output, JUnit reports, test listing, repetition, random order,
  per-test time limits, parallel runs, and running tests inside an application.
  `xctest.make` and `xctest-bundle` build test bundles.

Create and wait on expectations on the test thread; callbacks on other threads
may fulfill them. Inverted expectations require waiting for the entire timeout.
Empty expectation lists are rejected. A wait may be started from a run loop
callback during another wait. Fulfilling an expectation again after its wait
has completed is reported when `assertForOverFulfill` is set.

This is a subset of XCTest, not full Apple XCTest compatibility. UI testing
(`XCUIApplication`) runs inside the application rather than driving it from
outside, and covers part of XCUITest (see
[Finding and driving controls](#finding-and-driving-controls-xcuiapplication)).
The CPU metric doesn't report Apple's cycle and instruction counts.

The sections below describe these in more detail.

### Writing tests

```objc
#import <XCTest/XCTest.h>

@interface MyTestCase : XCTestCase
@end

@implementation MyTestCase
- (void)testExample
{
    XCTAssertEqual(1 + 1, 2, @"Basic arithmetic doesn't seem to work!");
}
@end
```

Each test gets a fresh instance and runs `-setUpWithError:`, `-setUp`, the test
method, any blocks registered with `-addTeardownBlock:` (last added first),
`-tearDown`, then `-tearDownWithError:`. Set `continueAfterFailure = NO` to stop
a test at its first failed assertion. A failure in a run loop callback during a
wait stops the test when the wait returns, not in the callback.

Call `XCTSkip(...)`, `XCTSkipIf(condition, ...)` or `XCTSkipUnless(condition,
...)` to skip the rest of a test, for example when it needs a display or a
platform feature that isn't available. Skipped tests are reported separately and
don't fail the run; teardown still runs. Call `XCTExpectFailure(@"reason")` (or
`XCTExpectFailureInBlock`) to mark known failures: they are reported as expected
and don't fail the test, and a strict expectation fails the test if nothing
failed. `XCTExpectedFailureOptions` makes it non-strict, disables it, or matches
only some issues.

### Asynchronous tests

Code driven by the run loop (timers, notifications, `NSURLConnection`,
`NSTask`, `performSelector:afterDelay:`) can be tested with expectations.
Waiting runs the current run loop until the expectations are fulfilled or the
timeout passes; a timeout is a test failure.

```objc
- (void)testDownload
{
    XCTestExpectation *done = [self expectationWithDescription:@"download finished"];
    [downloader fetchWithCompletion:^(NSData *data) {
        XCTAssertNotNil(data);
        [done fulfill];
    }];
    [self waitForExpectationsWithTimeout:5 handler:nil];
}
```

Also available: `expectationForNotification:object:handler:`,
`keyValueObservingExpectationForObject:keyPath:expectedValue:`,
`expectationForPredicate:evaluatedWithObject:handler:`, and `XCTWaiter`.

### Test suites, runs and observers

Each test is an `XCTestCase` instance bound to one test method, grouped in
`XCTestSuite`s, and its results are kept in an `XCTestRun`. This means you can:

- Override `+defaultTestSuite` or `+testInvocations` to change which tests a
  class has. For example, an abstract base class can return an empty suite so
  its tests only run in subclasses.
- Override `-invokeTest` to wrap each test, or `-recordIssue:` to see, change or
  drop failures. Every failure is an `XCTIssue` with a type (assertion failure,
  thrown error, uncaught exception, performance regression, ...), a source
  location and, for errors from `-setUpWithError:`, the `associatedError`;
  `XCTMutableIssue` lets an override change one. Overrides of
  `-recordFailureWithDescription:inFile:atLine:expected:` still work.
- Build and run suites yourself, and check the run's counts (`failureCount`,
  `skipCount`, `hasSucceeded`, ...). Calling `-invokeTest` directly runs the test
  in a run of its own, and `-[XCTestCase failureCount]` gives its failures.
- Register an `XCTestObservation` observer (it gets `testCase:didRecordIssue:`
  for each failure) with `XCTestObservationCenter` to follow progress. To
  register one before any test runs, do it in the `-init` of the bundle's
  principal class (with gnustep-make, `MyTests_PRINCIPAL_CLASS =
  MyObserverRegistrar`); `xctest` creates it before running tests.

### Activities and attachments

`[XCTContext runActivityNamed:@"Log in" block:^(id<XCTActivity> activity) {
... }]` runs part of a test as a named step. Activities nest (on each thread),
and failures recorded inside one are reported with its path, e.g. `Log in >
Enter password: ((valid) is true) failed`, in the console, `-output-format
apple` (which also prints Apple's `t = 0.01s Log in` lines) and JUnit reports.

Keep logs, files, images or archived objects with a test's results: `[self
addAttachment:[XCTAttachment attachmentWithString:log]]`, or from an activity
(`[activity addAttachment:...]`) or an issue (`XCTMutableIssue
-addAttachment:`). `XCTAttachment` has Apple's constructors for data, files,
strings, property lists, archivable objects and `NSImage` (saved as PNG, or JPEG
for lower qualities; AppKit must be loaded, as in hosted tests).

`xctest -attachments-path <dir>` saves them as
`<dir>/<TestClass>/<testMethod>/<name>.<ext>`; with `-junit-report results.xml`
and no `-attachments-path` they go in `results-attachments/`, and the report
links each one with a `[[ATTACHMENT|path]]` line in the test's `<system-out>`,
which Jenkins and GitLab pick up. As in Apple's XCTest, an attachment is only
kept if its test fails, unless its `lifetime` is
`XCTAttachmentLifetimeKeepAlways`.

### Performance tests

`measureBlock:` runs a block 10 times and reports the average wall-clock time,
relative standard deviation, median and minimum. `measureMetrics:automaticallyStartMeasuring:NO
forBlock:` with `startMeasuring`/`stopMeasuring` measures only part of each run.

To catch regressions, keep baselines in a JSON file keyed by
`TestClass/testMethod`:

```json
{ "ParserTests/testParseLargeFile": { "average": 0.120, "maxPercentRegression": 10 } }
```

`xctest -performance-baselines baselines.json ...` fails a measured test whose
average is worse than its baseline by more than `maxPercentRegression` (default
10%). Add `-update-performance-baselines` to record the current averages into
the file instead (keeping each entry's settings). Apple keeps baselines in the
Xcode project; this file is the GNUstep equivalent.

`measureWithMetrics:options:block:` (and `measureWithMetrics:block:`,
`measureWithOptions:block:`) runs the block once as a warm-up, which isn't
counted, then `iterationCount` times (default 5), as Apple's XCTest does,
with any `XCTMetric`s: `XCTClockMetric` (the default), `XCTCPUMetric` (CPU time,
for the process or the current thread, and on Linux the instructions retired
and cycles; see below), `XCTMemoryMetric` (resident memory
change and peak, in kB) and `XCTStorageMetric` (logical writes, in kB), read
from `getrusage` and `/proc` (on Windows, from the process and thread APIs,
where the memory peak is the process's peak so far), or your own class
conforming to `XCTMetric`. `XCTMeasureOptions` can leave starting or stopping to
the block (`-startMeasuring`/`-stopMeasuring`). Baselines for these go under the
test's `"metrics"`, by measurement identifier, and a measurement's polarity says
whether larger or smaller is worse:

```json
{ "ParserTests/testParse": { "metrics": { "com.apple.dt.XCTMetric_CPU.time": { "average": 0.05, "maxPercentRegression": 20 } } } }
```

`-performance-warmup-iterations <n>` sets the number of warm-up runs for all
measure methods (`measureBlock:` has none by default).

On a busy machine, such as a shared CI runner, a test can come out slower than
its baseline by chance. `-update-performance-baselines` therefore also records
each measurement's standard deviation and number of values (`"stddev"` and
`"count"`, in a `"version": 2` file; older versions of `xctest` ignore them).
With these, a test only fails when it is past `maxPercentRegression` **and**
significantly worse (a one-sided Welch's t-test, p < 0.05). Past the threshold
but not significantly worse is *inconclusive*: the test passes, with a warning
in the console and JUnit report. An entry can also set
`maxPercentRelativeStandardDeviation`: a measurement noisier than that is
inconclusive too, unless it significantly regressed.

```json
{ "version": 2,
  "ParserTests/testParseLargeFile": { "average": 0.120, "stddev": 0.004, "count": 10,
                                      "maxPercentRegression": 10, "maxPercentRelativeStandardDeviation": 15 } }
```

`-performance-inconclusive-fails YES` fails inconclusive tests as well. Entries
without `stddev` and `count` are judged by `maxPercentRegression` alone, as
before.

A laptop's baseline is no use on a CI runner, so an entry can also have
baselines for particular machines, under `"machines"`. This machine's override
the entry's own, key by key (so `maxPercentRegression` can be set once for all
machines):

```json
{ "ParserTests/testParseLargeFile": { "average": 0.120, "maxPercentRegression": 10,
    "machines": { "ci": { "average": 0.180, "stddev": 0.010, "count": 10 },
                  "AMD EPYC 7763 64-Core Processor, 4 cores, x86_64": { "average": 0.150 } } } }
```

A machine is named by `-performance-machine-id <id>` or `XCTEST_MACHINE_ID`,
or otherwise by its CPU, number of cores and architecture, which `xctest` logs
when it reads baselines. A CPU-based name stays the same across a CI service's
runners, unlike a host name. When a machine is named (`auto` names it by its
CPU), `-update-performance-baselines` records its baselines under `"machines"`,
as it does for tests that already have baselines for machines; otherwise it
records them in the entry, as before.

For dashboards and trend charts, `-performance-report <path>` writes every
measurement of the run as JSON, with its statistics, the baseline it was
compared with and the verdict:

```json
{ "version": 1, "bundle": "ParserTests.xctest", "machine": "ci", "date": "2026-10-15T23:10:00",
  "measurements": [ { "test": "ParserTests/testParseLargeFile", "metric": "com.apple.XCTPerformanceMetric_WallClockTime",
                      "displayName": "Time", "unit": "seconds", "polarity": "prefers smaller",
                      "values": [0.121, 0.119, ...], "average": 0.120, "median": 0.120, "min": 0.118, "max": 0.123,
                      "stddev": 0.0015, "relativeStandardDeviation": 1.25,
                      "baseline": { "average": 0.118, "stddev": 0.002, "count": 10, "maxPercentRegression": 10 },
                      "verdict": "passed", "percentWorse": 1.7, "pValue": 0.04 } ] }
```

`baseline`, `verdict`, `percentWorse` and `pValue` are `null` when there's
nothing to compare with; `iteration` is added when tests are repeated. A run
that can't write the report fails. The JUnit report also gives each test's
measurements as `<properties>` (`performance.<metric>.average`, `.median`,
`.relativeStandardDeviation`, `.unit`, `.baselineAverage` and `.verdict`),
which Jenkins and GitLab show with the test.

#### Hardware counters

On Linux, `XCTCPUMetric` also reports the instructions retired and cycles of
the measured code (`"CPU Instructions Retired", kI` and `"CPU Cycles", kC`, as
Apple's does), and `GSXCTHardwareCounterMetric`, which Apple's XCTest doesn't
have, reports last-level cache misses and mispredicted branches. Instruction
counts hardly change from run to run, even on a busy CI machine, so they make
much steadier baselines than times:

```objc
[self measureWithMetrics:[NSArray arrayWithObject:[[[XCTCPUMetric alloc] init] autorelease]]
                   block:^{ [parser parse:data]; }];
```

They're read straight from the kernel (`perf_event_open`, user-mode work only;
no library is needed). The kernel only allows that if
`/proc/sys/kernel/perf_event_paranoid` is 2 or less, and Debian and Ubuntu set it
to 3 or more by default; containers and virtual machines may not have the
counters at all. Where they're unavailable, `xctest` logs the reason once,
leaves those measurements out and doesn't fail the test; elsewhere than Linux
they're always unavailable. To allow them on a development machine:

```sh
sudo sysctl kernel.perf_event_paranoid=2
```

`XCTEST_PERF_COUNTERS=0` turns them off; `[GSXCTHardwareCounterMetric isAvailable]`
says whether they can be read.

### Hosted tests (running inside your application)

To test code that needs a running `NSApplication` (controllers, windows,
nib/gorm loading, the responder chain), run the bundle inside your app:

```sh
xctest -host MyApp.app MyAppTests.bundle
```

`xctest` launches the app with `libXCTestHost` preloaded. Once the app has
finished launching (after its own `applicationDidFinishLaunching:`), the test
bundle is loaded and its tests run on the main thread inside the app, which then
exits with the result. The app needs no changes. Filters, `-output-format` and
`-junit-report` work as usual. If the app hasn't started the tests within 60
seconds (`-host-launch-timeout <seconds>`; 0 waits forever), `xctest` stops it
and fails; the tests themselves have no time limit. On a headless machine, run
it under `xvfb-run -a`. Tests that also run without a host can skip themselves
with `XCTSkipUnless(NSApp != nil)`.

To debug the tests inside the app, start the debugger waiting for it
(`lldb -n MyApp -w`, an IDE's attach to a process by name) and run xctest
with `-host-debuggable`. On Linux a debugger may otherwise trace only what
it started itself (Yama's `ptrace_scope` 1, Ubuntu's default); with it, the
app lets any of your processes trace it from its first instruction.
Where `ptrace_scope` is 2 (only root may trace) or 3 (none may), it changes
nothing.

#### Driving modal windows from a test thread

On the main thread, a test that opens a modal window (`-[NSAlert runModal]`,
`runModalForWindow:`) is stuck inside the modal loop until the window
closes, so it can never press its buttons. A hosted test class can instead
run on a separate test thread, while the main thread keeps running the
application. It reaches the application only through `GSXCTestMainThread`
(`#import <XCTest/GSXCTestMainThread.h>`, a GNUstep extension):

```objc
@implementation AlertTests
+ (BOOL) runsOnUITestThread { return YES; }

- (void) testCancelCloses
{
    GSXCTestMainThreadAction *open = [GSXCTestMainThread performAction:^id {
        [[NSApp delegate] showDeleteConfirmation:nil];   // runs an NSAlert
        return nil;
    } timeout:5];
    XCTAssertEqual([open state], GSXCTestMainThreadActionInNestedLoop);

    [GSXCTestMainThread performAction:^id {
        [cancelButtonIn([NSApp modalWindow]) performClick:nil];
        return nil;
    } timeout:5];
    XCTAssertTrue([GSXCTestMainThread waitForIdleWithTimeout:5]);
}
@end
```

- **Queries and actions.** `performQuery:timeout:timedOut:` runs a block on
  the main thread and returns its result. `performAction:timeout:` dispatches
  a block and reports whether it completed, is running a nested loop (a modal
  session), never started, or is blocked because the main thread isn't
  servicing its run loop. Both are serviced in the default, modal-panel and
  event-tracking run-loop modes, so they work while an alert is up. They time
  out instead of hanging.
- **Ordinary classes are unchanged.** Classes that don't opt in still run on
  the main thread, in their usual order. A run with no opted-in class
  behaves exactly as before. Without `-host`, the option has no effect.
- **After each opted-in test**, a test that left actions running or a modal
  session open fails, and those sessions are ended (`abortModal`) so the next
  test starts clean.
- **A stopped application.** If the main thread doesn't answer after a test,
  the application is treated as stopped: the remaining tests fail without
  running, and the run ends with the results written.
- **Not supported yet:** menu tracking, and more than three nested modal
  sessions (a sheet is one, as GNUstep runs it modally). For finding controls, clicking and typing, see the next
  section. Linux only, as `-host` is.

#### Finding and driving controls (XCUIApplication)

`libXCTestUI` (`#import <XCTest/XCUI.h>`) finds an application's windows,
controls and menu items, acts on them the way a user would, and waits for
the UI to change. The names are Apple's (`XCUIApplication`, `XCUIElement`,
`XCUIElementQuery`), so tests read like Xcode UI tests:

```objc
#import <XCTest/XCUI.h>

- (void) testGreeting
{
    XCUIApplication *app = [XCUIApplication currentApplication];
    XCUIElement *name = app.textFields[@"nameField"];   // identifier, title or label

    [name click];
    [name typeText:@"Ada\n"];
    XCTAssertEqualObjects([app.staticTexts[@"greetingLabel"] value], @"Hello, Ada");

    [app.menuItems[@"Reset"] click];
    [app.buttons[@"Open Later"] click];
    XCTAssertTrue([app.windows[@"Second"] waitForExistenceWithTimeout:5]);
}
```

With xctest.make, set `MyTests_XCTEST_UI = yes` to link it (along with
`XCTEST_HOST`). It's built with tools-xctest when gnustep-gui is installed
(`-Dui=enabled|disabled` with Meson, `XCTEST_UI=no` with gnustep-make).

- **It isn't XCUITest.** The tests run inside the application, which
  `xctest -host` launches: there's no `-launch` or `-terminate`, and no other
  application can be queried. Elements are found by walking AppKit's
  windows, views and menus, not through accessibility, and `frame` is in
  GNUstep's screen coordinates (origin at the bottom left).
- **Queries.** `windows`, `sheets` (found under the window they're attached
  to, not among the application's windows), `buttons`, `checkBoxes`, `radioButtons`,
  `popUpButtons`, `textFields`, `secureTextFields`, `staticTexts`,
  `textViews`, `menuBarItems` (the main menu's items), `menuItems` and
  `otherElements`, from the application or any element, or
  `descendantsMatchingType:` / `childrenMatchingType:`. Narrow them with a
  subscript, `matchingIdentifier:`, `matchingPredicate:` (keys
  `identifier`, `title`, `label`, `value`, `placeholderValue`,
  `elementType`, `enabled`, `selected`, `hasFocus`) or
  `matchingType:identifier:`, and pick with `element`, `firstMatch`,
  `elementBoundByIndex:` or `count`. An element is resolved again each time
  it's used.
- **Actions.** `click` sends a control's action (`performClick:`), focuses a
  text field, performs a menu item or makes a window key; `typeText:` sends
  key events through the window, so field editors and delegates see them
  (`"\n"` is Return). An element that doesn't exist, isn't unique, or isn't
  hittable (disabled, hidden, or outside its window) fails the test instead
  of being acted on. Occlusion by other windows isn't checked yet.
- **Waiting.** `waitForExistenceWithTimeout:` and
  `waitForNonExistenceWithTimeout:`.
- **Screenshots.** `[element screenshot]` draws a view or window as it is
  now (the application's is of its key window); keep it with
  `[self addAttachment:[XCTAttachment attachmentWithScreenshot:shot]]`, or
  read `image` / `PNGRepresentation`.
- **Threads.** It works from main-thread tests, and from a class that runs
  on the UI test thread (above), where a click that opens an alert returns
  while the alert is up and the test can then press its buttons:
  `[app.buttons[@"Cancel"] click]`. A sheet is answered the same way:
  `[app.windows[@"Main"].sheets.firstMatch.buttons[@"Done"] click]`.
- **Not yet:** tables, double clicks, and keys other than typed text. See
  issue #26.

## Building test bundles

With gnustep-make, include the `xctest.make` that tools-xctest installs:

```make
include $(GNUSTEP_MAKEFILES)/common.make

XCTEST_BUNDLE_NAME = MyTests
MyTests_OBJC_FILES = FooTests.m BarTests.m

include $(GNUSTEP_MAKEFILES)/Auxiliary/xctest.make
```

`make` builds `MyTests.xctest`, linked with XCTest, and `make check` runs it with
`xctest`, failing if any test fails. Test bundles aren't installed.
`XCTEST_BUNDLE_NAME` can list several bundles; the usual bundle variables
(`MyTests_INCLUDE_DIRS`, `MyTests_BUNDLE_LIBS`, ...) still apply. Options for the
run go in `XCTEST_FLAGS` (e.g. `make check XCTEST_FLAGS="-junit-report
results.xml"`) or `MyTests_XCTEST_FLAGS`; `XCTEST_HOST=MyApp.app` runs the tests
inside an application, and `XCTEST_LAUNCHER="xvfb-run -a"` runs `xctest` under
another command. See the comments at the top of `xctest.make` for the rest.

With Meson (or anything that can build a shared library), build the tests as a
shared module and wrap it as a bundle with the installed `xctest-bundle` script:

```meson
xctest = find_program('xctest')
xctest_bundle = find_program('xctest-bundle')

my_tests_lib = shared_module('MyTests', 'FooTests.m', 'BarTests.m',
                             dependencies: [gnustep_dep],
                             link_args: ['-lXCTest'],
                             name_prefix: '')
my_tests = custom_target('MyTests.xctest',
                         input: my_tests_lib,
                         output: 'MyTests.xctest',
                         command: [xctest_bundle, '@OUTPUT@', '@INPUT@'],
                         build_by_default: true)
test('MyTests', xctest, args: [my_tests.full_path()], depends: [my_tests])
```

The headers are installed with a Clang module map, so `@import XCTest;` (with
`-fmodules`), or `import XCTest` from Swift (see [Swift tests](#swift-tests)),
needs only the header directory on the include path. GNUstep's runner is a
separate submodule, `XCTest.GSXCTestRunner`.

To run an app's tests in CI before it's packaged, see
[Examples/PackagedAppTests](Examples/PackagedAppTests/README.md). There,
gnustep-packager's workflow builds the app, runs its test bundle, and makes the
Windows MSI and the Linux AppImage only if the tests pass.

To build and run the test targets of an Xcode project, use `buildtool test`
from [libs-xcode](https://github.com/gnustep/libs-xcode); it runs each
`.xctest` bundle with `xctest`, inside the app named by the target's
`TEST_HOST` if it has one.

## Swift tests

Swift test bundles need a Swift toolchain with GNUstep's Objective-C interop
(`-gnustep-objc-interop`). A stock Linux Swift can't import Objective-C, so it
can't use XCTest here. Tests are written as on Apple's platforms:

```swift
import XCTest

class ParserTests: XCTestCase {
    var parser: Parser!

    override func setUp() async throws {
        try XCTSkipUnless(Parser.isAvailable, "no parser here")
        parser = Parser()
    }

    func testEmptyInput() throws {
        let result = try XCTUnwrap(parser.parse(""))
        XCTAssertEqual(result.score, 0.5, accuracy: 0.01)
    }

    @MainActor
    func testCallback() async {
        let called = expectation(description: "called back")
        parser.parse("x") { _ in called.fulfill() }
        await fulfillment(of: [called], timeout: 5)
    }
}
```

### Opting in

Swift support is built only on request, so an Objective-C-only build is
unchanged:

```sh
make XCTEST_SWIFTC=/path/to/swiftc XCTEST_SWIFTFLAGS="-gnustep-objc-interop ..."
meson setup build -Dswift=enabled -Dswiftc=/path/to/swiftc -Dxctest_swift_flags=...
```

The flags are the toolchain's `swiftc` driver flags; pass frontend-only ones
with `-Xfrontend`. This builds a Swift module named `XCTest` over the
Objective-C one, so one `import XCTest` gives both. It installs
`XCTest.swiftmodule` next to the headers' `XCTest/` directory, and
`libXCTestSwift` with the libraries. The overlay links the libobjc in
GNUstep's library directories (or `GNUSTEP_SWIFT_LIBOBJC2_LIBDIR`), not GCC's
`libobjc.so.4`; if libobjc2 is elsewhere, add `-L<its directory>`.

What Swift needs from the headers lives in `XCTest/GSXCTestSwift.h` (macros
that take effect only when Swift imports the headers) and
`XCTest/GSXCTestSwiftOverlay.h` (methods only the overlay calls). To an
Objective-C compiler, the other headers are plain Objective-C.

### What works

- **Discovery and names.** `func testX()`, `throws` and `async` tests are found
  through the Objective-C runtime, with no `@objc`. Classes register as
  `Module.Class`. Output shows that, while selection leaves the module out, as
  Apple's does: `-only-testing:MyTests/ParserTests/testEmptyInput`.
- **Assertions:** `XCTAssert*`, `XCTFail`, `XCTUnwrap`, `XCTSkip`, `XCTSkipIf`
  and `XCTSkipUnless`, with Apple's signatures and messages. Failures are
  reported at the caller's file and line.
- **Async:** `async` and `async throws` tests; `setUp() async throws` and
  `tearDown() async throws`, which run first and last; and `addTeardownBlock`
  with an `async throws` closure.
- **Expectations,** with Apple's names: `expectation(description:)`,
  `wait(for:timeout:enforceOrder:)`, `waitForExpectations(timeout:handler:)`,
  and the notification, predicate and KVO forms. `XCTWaiter` has them as class
  and instance methods, with `XCTWaiter.Result`.
- **`await fulfillment(of:timeout:enforceOrder:)`** waits on a thread of its
  own, so a `@MainActor` test's main-queue callbacks run while it waits.
  `wait(for:)` warns in `async` code.
- **`XCTAttachment(string:)`** and the `data:`, `contentsOfFile:`,
  `plistObject:` and `archivableObject:` forms, with `.lifetime`.
- **Measuring:** `measure { }`, `measure(metrics:)`, `measure(options:)`, and
  `XCTMeasureOptions.default`.
- **`XCTContext.runActivity(named:block:)`,** which returns its block's result
  and can throw.
- **`XCTExpectFailure`** with `strict:`, `enabled:`, `issueMatcher:`,
  `options:` and a failing block.

### Not supported, or different

- **`continueAfterFailure = false` doesn't stop an `async` test's body.** The
  failure is recorded and the body carries on, because stopping a test takes
  an exception, which can't unwind safely through Swift's executor. End one
  early with `try XCTUnwrap`, `return` or `throw`. Synchronous tests stop as
  usual. Apple's XCTest has the same limit: from Xcode 26, an Apple engineer
  [describes](https://developer.apple.com/forums/thread/809989) it relaunching
  its runner after such a test, where this runner carries on in the same
  process.
- **Failures in callbacks that outlive their test** are recorded on whichever
  test is running then. Swift's `XCTFail` takes no test argument, so nothing
  can tell which test a `DispatchQueue` callback belongs to. swift-corelibs-xctest
  does the same. Have each test wait for its callbacks.
- **A notification name is a `String`,** because GNUstep has no
  `NSNotification.Name`.
- **`XCTExpectFailure`'s `file:` and `line:`** are accepted and not used; a
  failure is reported at its own location.
- **`NSLog` from Swift** needs a Foundation overlay that provides it; otherwise
  use `print`.

### Building a test bundle

With gnustep-make, list the Swift sources in `<Bundle>_SWIFT_FILES` and include
`xctest.make`, as for Objective-C tests. Swift and Objective-C files can share a
bundle:

```make
include $(GNUSTEP_MAKEFILES)/common.make

XCTEST_BUNDLE_NAME = ParserTests
ParserTests_SWIFT_FILES = ParserTests.swift

include $(GNUSTEP_MAKEFILES)/Auxiliary/xctest.make
```

This needs a gnustep-make that compiles `_SWIFT_FILES` and links `swiftrt.o`.
`xctest.make` adds the libraries the Swift objects ask for (`libXCTestSwift`,
the Swift runtime, ...), which `bundle.make` doesn't link for bundles. With a
gnustep-make that can't build Swift, a bundle with `_SWIFT_FILES` is an error
rather than a bundle without its tests. `Examples/SwiftTests` is such a
bundle.

Without gnustep-make, compile with `-parse-as-library`, link a shared library
with `-lXCTestSwift -lXCTest`, and put it in a bundle whose
`Resources/Info-gnustep.plist` names it as `NSExecutable`. Link through
`swiftc`, or, with `clang`, put the toolchain's `lib/swift/linux/<arch>/swiftrt.o`
first: without it the image's Swift metadata isn't registered, and protocol
casts (including the one that gives `XCTSkip` its message) fail.

### Packaging

The Swift overlay can be packaged separately from the rest of tools-xctest. A
build with it installs the same files as one without it, plus four:

| File | Installed in |
| --- | --- |
| `XCTest.swiftmodule`, `XCTest.swiftdoc` | beside the headers' `XCTest/` directory |
| `XCTest.swiftversion` | the same place |
| `libXCTestSwift` | with `libXCTest` |
| `xctest-swift-check` | with `xctest` |

`module.modulemap`, `GSXCTestSwift.h` and `GSXCTestSwiftOverlay.h` are
installed either way, so a Swift package can depend on an Objective-C one
built from the same source, and add only these four files.

The module loads only in the Swift compiler that built it. So a Swift package
is tied to one toolchain version, where the Objective-C one isn't.
`XCTest.swiftversion` records that compiler (the version and target from
`swiftc --version`). When a Swift test bundle is built with a different
compiler, `xctest.make` stops and names both. `XCTEST_SWIFT_VERSION_CHECK=no`
turns the check off.

`xctest-swift-check` is a smoke test for an install, e.g. in a package's CI.
It builds a small Swift test bundle with the installed `xctest.make` and
runs it. It needs the same gnustep-make as any Swift test bundle; `--keep`
leaves the bundle for a look.

CI checks what `make install DESTDIR=...` and `meson install --destdir`
install, with and without the overlay, against `Tests/Install/manifest.txt`
(`.github/scripts/check-install.sh`).

## Running tests

Besides `-XCTest`, the runner takes Apple's `xcodebuild` filter syntax for
selecting or excluding tests:

```sh
xctest MyTests.bundle -only-testing:MyTests/FooTests/testBar
xctest MyTests.bundle -skip-testing:MyTests/SlowTests
```

Test identifiers use the form `TestTarget[/TestClass[/TestMethod]]`, where
`TestTarget` is the bundle name without its `.bundle` or `.xctest` extension.
For a Swift class, `TestClass` is the class name without its module, or the
module-qualified name. In `-XCTest`'s dot form, write a Swift test as
`Module.Class.method`; `Module.Class` alone reads as `Class.method`, so select
a whole class by its name.

By default results are logged as `XCTest: ...` lines. Pass `-output-format
apple` to print them on stdout in the same format as Apple's `xctest`, including
per-test timings, so tools that parse Apple's output (xcpretty, xcbeautify,
editor integrations) work too:

```
Test Case '-[FooTests testBar]' started.
FooTests.m:12: error: -[FooTests testBar] : ((1 + 1) equal to (3)) failed: ("2") is not equal to ("3")
Test Case '-[FooTests testBar]' failed (0.001 seconds).
```

For CI, `-junit-report <path>` also writes the results as JUnit XML (one
`<testsuite>` per test class; assertion failures as `<failure>`, uncaught
exceptions as `<error>`, skips as `<skipped>`), which GitHub Actions, GitLab CI
and Jenkins can display.

To see which tests a run would select without running them, add `-list-tests`
(one `TestTarget/TestClass/testMethod` identifier per line) or
`-list-tests-json`. Filters apply, so this is a quick way to check an
`-only-testing`/`-skip-testing` combination:

```sh
xctest MyTests.bundle -list-tests -only-testing:MyTests/FooTests
```

To find flaky tests, `-test-iterations <n>` runs each test n times. With
`-run-tests-until-failure` a test repeats until it fails (at most 100 times, or
n), and with `-retry-tests-on-failure` a failing test is retried until it passes
(at most 3 times, or n); failed attempts followed by a pass don't count. Each
run uses a fresh test case; class `+setUp`/`+tearDown` still run once.

To catch tests that only pass because of what ran before them,
`-test-execution-order random` shuffles the test classes, and the tests within
each class (a class's tests still run together, between its `+setUp` and
`+tearDown`). The seed is logged and recorded in the JUnit report;
`-test-execution-order-seed <n>` repeats that order exactly, and `-list-tests`
shows it.

To keep a hung test from hanging CI, give tests a time limit: with
`-test-timeouts-enabled YES`, each test (including its set up and teardown) may
run for its `executionTimeAllowance`, 600 seconds unless
`-default-test-execution-time-allowance <seconds>` says otherwise. A test can
change its own allowance (e.g. `self.executionTimeAllowance = 120` in
`-setUp`), and `-maximum-test-execution-time-allowance <seconds>` caps it.
Either allowance option turns time limits on. A test that runs out of time
fails; the console output, JUnit report and observers are finished for the
tests that ran, and `xctest` exits with a failure without running the remaining
tests (Apple's XCTest restarts the process instead, and rounds allowances up to
whole minutes, which this doesn't). This works with `-host` too.

Large suites can run in parallel: `-parallel-testing-enabled YES` runs each test
class in a separate `xctest` worker process, `-parallel-testing-worker-count
<n>` at a time (default: one per CPU; giving a count turns parallel testing on).
Each class's output is printed as one block when it finishes, followed by the
usual summary; the JUnit report and exit status cover everything. Filters,
random order, repetition, time limits and attachments work as in a single run.
A worker that crashes fails only its own class's tests, and with time limits a
hung test stops only its own worker, so the rest of the run carries on. Classes
must not depend on running in the same process; observers registered by the
bundle see each worker's classes separately. It can't be combined with `-host`
or `-update-performance-baselines`.

For code coverage, build the test bundle, and the code it tests, with clang's
`-fprofile-instr-generate -fcoverage-mapping` (in `MyTests_OBJCFLAGS`, and
`-fprofile-instr-generate` when linking), then run with
`-enable-code-coverage YES` or `-coverage-output <dir>`:

```sh
xctest -coverage-output coverage MyTests.xctest
llvm-cov report MyTests.xctest/MyTests -instr-profile coverage/MyTests.profdata
```

`xctest` runs the tests in a child process with `LLVM_PROFILE_FILE` set, so the
bundle, parallel workers and a `-host` application each write a raw profile,
in a new `<dir>/profraw-<unique>` directory of that run's own. Once they have
finished, it merges them with `llvm-profdata merge` into
`<dir>/<TestTarget>.profdata` (default directory: `coverage`) and removes the
raw profiles, or keeps them if the merge fails. Nothing else in `<dir>` is
touched, so runs into the same directory can overlap: each replaces the
profile in one step with a whole profile of its own, so the last to finish
wins, and a replacement that fails leaves the previous profile as it was. It finds
`llvm-profdata` on `PATH`, or the highest-numbered `llvm-profdata-<n>` as
Debian installs it; `XCTEST_LLVM_PROFDATA` overrides that. The run fails if
nothing was instrumented or the merge fails; otherwise the tests decide the
exit status. `llvm-cov show -format=html` and `llvm-cov export -format=lcov`
turn the profile into HTML or lcov for CI services.

With `xctest.make`, `make coverage` does all of that: it builds the bundles
again instrumented (in `obj/xctest-coverage`, leaving the ordinary build
alone), runs them with `-coverage-output coverage`, and writes
`coverage/<Bundle>.txt` (also printed), `<Bundle>.lcov` and `<Bundle>-html/`,
leaving out GNUstep's and XCTest's headers. It fails if a test fails. Code
built outside the bundles is measured if it's built with
`$(XCTEST_COVERAGE_FLAGS)`; list its binaries in `XCTEST_COVERAGE_OBJECTS` to
report on them too.

## Regression tests

```sh
sh Tests/run.sh
```

This builds a standalone regression program and a loadable test bundle, checks
assertions, lifecycle, discovery, filtering, asynchronous waits, and CLI exit
statuses. Some fixtures fail deliberately; the script succeeds only when these
failures are detected correctly.

`make check` (or `meson test -C build`) runs it together with the
`Tests/run-*-tests.sh` scripts, each of which builds a fixture bundle and checks
one area of the runner's behaviour and output.

## License

The license for some files is in their headers. Files without an explicit
license are under the LGPL; see COPYING.LIB.
