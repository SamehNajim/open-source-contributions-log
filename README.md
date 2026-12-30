# Open-source contributions log

A record of open-source work by [Sameh Najim](https://github.com/SamehNajim). Each entry links to its
source, so every status can be checked on GitHub.

## Pull requests

| Date | Repository | Change | Status |
| --- | --- | --- | --- |
| 2026-12-29 | [npgsql/npgsql](https://github.com/npgsql/npgsql) | [#6829 Abort two-phase commit when the transaction has failed](https://github.com/npgsql/npgsql/pull/6829) | Submitted, waiting for a review |
| 2026-12-29 | [DapperLib/Dapper](https://github.com/DapperLib/Dapper) | [#2331 Read unsigned columns into signed and floating-point members correctly](https://github.com/DapperLib/Dapper/pull/2331) | Submitted, waiting for the CLA and a review |
| 2026-12-29 | [dotnet/yarp](https://github.com/dotnet/yarp) | [#3099 Use TimeProvider for the delays in Limiter.WaitAsync](https://github.com/dotnet/yarp/pull/3099) | Submitted, waiting for a review |
| 2026-12-29 | [dotnet/docs](https://github.com/dotnet/docs) | [#57301 Correct how to update a distributed cache value](https://github.com/dotnet/docs/pull/57301) | Submitted, waiting for a review |
| 2026-12-29 | [dotnet/docs](https://github.com/dotnet/docs) | [#57302 Correct closed-channel, back pressure, and capacity statements in the Channels article](https://github.com/dotnet/docs/pull/57302) | Submitted, waiting for a review |
| 2026-12-29 | [dotnet/docs](https://github.com/dotnet/docs) | [#57305 Fix the CA3005 guidance and add an escaping example](https://github.com/dotnet/docs/pull/57305) | Submitted, waiting for a review |
| 2026-12-29 | [dotnet/docs](https://github.com/dotnet/docs) | [#57306 Correct why CA1052 recommends the static modifier](https://github.com/dotnet/docs/pull/57306) | Submitted, waiting for a review |
| 2026-12-30 | [dotnet/docs](https://github.com/dotnet/docs) | [#57309 Fix the CA2215 example so that TypeB always calls the base Dispose](https://github.com/dotnet/docs/pull/57309) | Submitted, waiting for a review |
| 2026-12-30 | [FluentValidation/FluentValidation](https://github.com/FluentValidation/FluentValidation) | [#2384 Fix test helper matching a parent collection for errors in nested collections](https://github.com/FluentValidation/FluentValidation/pull/2384) | Submitted, waiting for a review |
| 2026-12-30 | [dotnet/EntityFramework.Docs](https://github.com/dotnet/EntityFramework.Docs) | [#5617 Fix the ambient transaction sample in the connection resiliency article](https://github.com/dotnet/EntityFramework.Docs/pull/5617) | Submitted, waiting for a review |
| 2026-12-30 | [dotnetcore/CAP](https://github.com/dotnetcore/CAP) | [#1831 Persist retry count in the in-memory storage](https://github.com/dotnetcore/CAP/pull/1831) | Submitted, waiting for a review |
| 2026-12-30 | [rabbitmq/rabbitmq-website](https://github.com/rabbitmq/rabbitmq-website) | [#2769 Update the .NET examples in the AMQP 0-9-1 guides to the 7.x client API](https://github.com/rabbitmq/rabbitmq-website/pull/2769) | Submitted, waiting for a review |

## Issues investigated

| Date | Issue | Finding | Outcome |
| --- | --- | --- | --- |
| 2026-12-29 | [npgsql/npgsql#6641](https://github.com/npgsql/npgsql/issues/6641) | PostgreSQL answers `PREPARE TRANSACTION` on a failed transaction with `ROLLBACK`, not an error, so other participants could commit alone | Reproduced, pull request submitted |
| 2026-12-29 | [DapperLib/Dapper#753](https://github.com/DapperLib/Dapper/issues/753) | A `uint` column above `int.MaxValue` becomes negative in a `long` member. Closed in 2017 as not reproducible | Reproduced, pull request submitted |
| 2026-12-29 | [dotnet/yarp#1357](https://github.com/dotnet/yarp/issues/1357) | `Limiter.WaitAsync` ignored its `TimeProvider`, so two tests measured real time and were skipped as flaky | Commented, pull request submitted |
| 2026-12-29 | [rabbitmq/rabbitmq-dotnet-client#2212](https://github.com/rabbitmq/rabbitmq-dotnet-client/issues/2212) | `BasicGet` uses the same context extractor as deliveries, which replaces the caller's baggage | Read the source only. Not reproduced, nothing submitted |
| 2026-12-29 | [dotnet/docs#27758](https://github.com/dotnet/docs/issues/27758) | The Visual Basic example for CA3005 did not compile, and the page had no example of a fix | Compiled the old and new samples, pull request submitted |
| 2026-12-29 | [dotnet/docs#28632](https://github.com/dotnet/docs/issues/28632) | The CA1052 page explained `static` with the reason for `sealed` | Checked against the analyzers, pull request submitted |
| 2026-12-29 | [dotnet/Open-XML-SDK#2184](https://github.com/dotnet/Open-XML-SDK/issues/2184) | `WriteElementAsync` drops the children and text of an element without an error | Reproduced, fix prepared. Asked the reporter first, because they have a fix of their own |
| 2026-12-30 | [dotnet/docs#27818](https://github.com/dotnet/docs/issues/27818) | The CA2215 sample described as correct skips the base class cleanup on `Dispose()` | Ran the old and new samples in C# and Visual Basic, pull request submitted |

## Code reviews

None yet.

## Discussions

None yet.

## Notes

- **A clock abstraction only helps if every delay uses it.** `Task.Delay` has an overload that takes a
  `TimeProvider`. Without it, code that looks testable still waits for real time.
- **Repeat a test before you call it stable.** The first version of the YARP test passed on most runs and failed once
  in 500, because it polled a list that another thread was changing. A semaphore signal removed the race.
- **Check what a counter counts.** EF Core's `ReadCount` leaves out the child readers of a split query. A test in
  [dotnet-failure-modes](https://github.com/SamehNajim/dotnet-failure-modes) failed because of it, and now
  replays each command and counts the rows directly.

## Status values

| Status | Meaning |
| --- | --- |
| Prepared | The change exists but has not been published |
| Approved | Ready to publish |
| Submitted | The pull request, review or comment is public |
| Accepted | A maintainer approved it |
| Merged | GitHub shows it as merged |
| Closed | Closed without a merge |

Planned work is not listed.
