# Jobs

- [Introduction](#introduction)
- [Creating a new job](#creating-a-new-job)
- [At fixed times](#at-fixed-times)
- [Register a job](#register-a-job)
- [Overlap prevention](#overlap-prevention)
- [Panics](#panics)
- [WebSocket integration](#websocket-integration)


## Introduction

A job is a function the app runs in the background, again and again, while the server runs. It runs either at an interval (`Interval`, such as every five minutes) or at fixed times (`At`, such as every night at 3).

A job doesn't start a new run while the previous one is still running.


## Creating a new job

Jobs can be placed anywhere, but are recommended to be placed in `app/jobs/`.

Run the CLI command:
```
art make:job CleanupJob
```

This creates a new background job:

```go
package jobs

import (
    "log"
    "github.com/nicklasjeppesen/going_internal/super/channels"
    "github.com/nicklasjeppesen/going_internal/super/jobs"
    "time"
)

func CleanupJob() jobs.Job {
    return jobs.Job{
        Interval:       5 * time.Second,    // how often the job runs. Use this or At
        Runner:         Runner,             // required: the function to execute
        Title:          "CleanupJob",       // optional: descriptive name
        TerminateAfter: 10 * time.Second,   // optional: max execution time per run
    }
}

func Runner(job jobs.Job) {
    log.Println("cleanup: start")
    for i := 0; i < 20; i++ {
        if interrupted, err := job.IsInterrupted(); interrupted {
            handleIfJobInterrupted(job)
            return
        }
        time.Sleep(1 * time.Second)
        log.Printf("cleanup: chunk %d done", i+1)
    }
    log.Println("cleanup: job finished")
}

func handleIfJobInterrupted(job jobs.Job) {
    if job.InterruptedByDeadlineExceeded() {
        log.Println("Deadline exceeded")
    } else if job.InterruptedByCanceled() {
        log.Println("Stopped by Ctrl+C")
    }
}
```

### Job context

Each job has its own context that is cancelled when the scheduler shuts down or the deadline is exceeded:

```go
func Runner(job jobs.Job) {
    ctx := job.Ctx()
    select {
    case <-ctx.Done():
        log.Println("Job context cancelled")
        return
    case <-time.After(5 * time.Second):
        log.Println("Work completed")
    }
}
```

### Checking interruption

Use these methods to check why a job was interrupted:

- `job.IsInterrupted()` - Returns true if the job was interrupted for any reason
- `job.InterruptedByDeadlineExceeded()` - Returns true if the `TerminateAfter` deadline was exceeded
- `job.InterruptedByCanceled()` - Returns true if the scheduler was stopped (e.g., via Ctrl+C)


## At fixed times

Use `At` instead of `Interval` to run a job at a time of day (from v0.1.23):

```go
func NightlyCleanup() jobs.Job {
    return jobs.Job{
        Title:  "NightlyCleanup",
        At:     jobs.Daily("03:00"),
        Runner: cleanUp,
    }
}
```

| Schedule | Runs |
|---|---|
| `jobs.Daily("03:00")` | Every day at 03:00 |
| `jobs.Weekly(time.Monday, "07:30")` | Every Monday at 07:30 |
| `jobs.Monthly(1, "06:00")` | On the first of every month at 06:00 |
| `jobs.Monthly(31, "06:00")` | On the last day of every month. A day the month doesn't have becomes its last one |

The time is written with hours and minutes on a 24-hour clock. Anything else, such as `"3"` or `"25:00"`, panics when the app starts.

### Time zone

The time is the server's local time, and servers often run in UTC. Choose the time zone with `In`:

```go
copenhagen, err := time.LoadLocation("Europe/Copenhagen")
if err != nil {
    log.Fatal(err) // the server has no time zones: install tzdata
}

At: jobs.Daily("03:00").In(copenhagen),
```

The job then runs at 3 both in summer and in winter. It also runs once on the days the clocks change.

### Good to know

- **A time that passes while the app is down is skipped.** The job doesn't catch up when the app starts, so let it handle everything that is due, not only the last day.
- **Every instance of the app runs the job.** With several, use an instance of its own for the jobs, or make the job safe to run twice.
- **It doesn't run when the app starts**, only at its next time. Neither does a job with an `Interval`: its first run is after the first interval.

### Your own schedule

`At` takes everything with the method `Next(after time.Time) time.Time`, which returns the first time after `after`, or the zero time when there are no more. A cron expression parsed with [robfig/cron](https://github.com/robfig/cron) has it:

```go
weekdays, err := cron.ParseStandard("0 8 * * 1-5") // weekdays at 08:00
if err != nil {
    log.Fatal(err)
}

At: weekdays,
```


## Register a job

Jobs are registered in `app/jobs/base.go`:

```go
func RegisterJobs(schedule *jobs.Scheduler) {
    schedule.CreateJob(CleanupJob())
    schedule.CreateJob(NightlyCleanup())
}
```

`CreateJob` returns an error, and the job never runs, when it has no `Runner`, when it has neither an `Interval` nor an `At`, or when it has both. Check it, so a mistake doesn't go unnoticed:

```go
if err := schedule.CreateJob(NightlyCleanup()); err != nil {
    log.Fatal(err)
}
```


## Overlap prevention

The scheduler prevents overlapping job executions. If a job's `Runner` is still running when it is time for the next run, that run is skipped and a warning is [logged](logging.md). This ensures that long-running jobs don't pile up.


## Panics

A panic in a `Runner` is logged as `job panicked`, with the job's title and the stack trace. The app and the other jobs go on, and the job runs again the next time.

- **What the job already did stays done.** Use a [transaction](db.md#transactions) for changes that belong together.
- **A goroutine the job starts itself isn't covered**, see [Panics](logging.md#panics).
- **Before v0.1.23** a panic in a job stopped the whole app.


## WebSocket integration

Jobs can send messages to WebSocket clients using the `channels` package:

```go
func Runner(job jobs.Job) {
    for i := 0; i < 10; i++ {
        time.Sleep(1 * time.Second)

        // Send a message to a WebSocket hub
        job.SendMessageToSocket(channels.Socket{
            URL:     "/ws/notifications",
            Message: "progress",
            Data: map[string]any{
                "progress": (i + 1) * 10,
            },
        })
    }
}
```

This triggers the `AppReceiver` method in the hub registered for `/ws/notifications`.
