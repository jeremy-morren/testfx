# Leave skipped tests out of test reports and console output: research and decisions

## Problem and contract

Report files and the console count skipped tests in their totals, so tests that were never meant to run in CI lower a pass rate calculated from the total. Examples are xUnit's `[Fact(Explicit = true)]`, which xUnit v3 reports to the platform as skipped, and `Assert.Skip()` on a machine that lacks a prerequisite.

`--report-exclude-skipped` leaves every test reported as `SkippedTestNodeStateProperty` out of the TRX, JUnit, CTRF and HTML reports, including their totals.

- Off by default. [#3767](https://github.com/microsoft/testfx/issues/3767) established that skipped tests appear in the TRX.
- `--console-exclude-skipped` does the same for the terminal: per-test results, progress and summary counts, the slowest tests and the retry summary. The two switches are independent.
- The exit code never changes. It keeps using the real counts.
- When every test is skipped, the run looks like a run with no tests: the reports are empty and the console says `Zero tests ran`. That is correct, because no test ran. The exit code still follows `--zero-tests-policy`, so it is 0 by default and 8 with `strict`.
- The report switch has no effect when no report is requested, so it can be passed to a solution where only some projects produce reports.
- Non-goals: telling explicit tests apart from other skips, and changing extensions that report directly to a CI system. The plain-text output used in browser and WASI hosts, and `dotnet test`, are not changed either. In MTP mode `dotnet test` draws its own console output from a copy of the terminal reporter in dotnet/sdk.

## Research and experiments

- 2026-12-24: Ran xUnit v3 4.0.4 with one passing, one `Skip = "..."`, one `Assert.Skip()` and one explicit test. All three that did not run reach the platform as skipped. Only the explanation text differs.
- 2026-12-24: Read [#2538](https://github.com/microsoft/testfx/issues/2538), which asked for a separate state for explicit tests and was closed as not planned. A framework can report nothing for them, or report them as skipped. This option helps with the second choice, and with runtime skips, which have to be reported.
- 2026-12-24: Prototyped the filtering in xUnit's adapter instead. It works, but runtime skips are only known at the end of the test, so the adapter had to stop sending in-progress updates for every test. That removes the running-test information used by progress output and hang diagnostics.
- 2026-12-24: Prototyped a TRX-only option, `--report-trx-exclude-skipped`. It works, but the other formats have the same problem.

## Alternatives and decision

- No change: a test filter can remove explicit tests that also carry a trait, but not runtime skips.
- One option per report extension: four options that do the same thing, and reports from one run can disagree.
- The same option registered by each extension: not possible, because the platform rejects an option name declared by two providers.
- A list of outcomes: more flexible, but leaving out failed tests produces a report that looks clean for a run that failed.
- One platform option read by the report generators: chosen. `TrxReportGenerator` and `ReportGeneratorBase` (JUnit, CTRF and HTML) each need one check, and it works for every test framework. Skipped results never reach the TRX streaming store or the report journals, so a report recovered after a crash also leaves them out.

For the console, `--show-test-results` already hides skipped results but deliberately keeps them in the totals, so a separate switch is needed. The terminal reporter keeps the real counts to decide whether the run failed, and leaves skipped tests out only where it displays them. Dropping the results earlier would have made an all-skipped run count as failed.

The cost is that forgotten skips are easier to miss. The platform also gains an option that only has an effect when a report extension is present.

Reconsider if the platform gains a separate state for tests that were not run, which [#2538](https://github.com/microsoft/testfx/issues/2538) decided against.

## Validation

| Requirement / risk | Evidence |
| --- | --- |
| TRX leaves out skipped results, definitions, entries and counters | `Session_ExcludeSkippedOmitsOnlySkippedResults` |
| JUnit, CTRF and HTML leave out skipped results and totals, and their journals match; default unchanged | `ExcludeSkipped_OmitsOnlySkippedResultsFromReportAndJournal` |
| TRX default unchanged | `Session_FullLifecycleStreamsOnlyFinalResultsAndPublishesContract` (existing) |
| Only the report changes, with and without a controller | `Trx_WhenExcludingSkippedTests_OnlyTheReportChanges` (acceptance) |
| Console results and counts leave out skipped tests; default unchanged | `TerminalTestReporter_ExcludeSkipped_LeavesSkippedTestsOutOfResultsAndCounts` |
| All-skipped run says zero tests ran, and is not shown as failed unless `strict` | `TerminalTestReporter_ExcludeSkipped_WhenAllTestsAreSkipped_SaysZeroTestsRan`, `Console_WhenExcludingSkippedTestsAndAllAreSkipped_SaysZeroTestsRanWithoutChangingExitCode` (acceptance) |
| Retry summary matches the run summary | `Summary_ExcludeSkippedLeavesSkippedTestsOutOfCounts` |
| Help and info list the options | `HelpInfoTests` and `HelpInfoAllExtensionsTests` (acceptance) |

## Open questions

- Is a yes/no switch enough, or should the options take a list of outcomes?
