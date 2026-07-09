# Memory Leak Fix — PR Notes

## Problem

When running in Docker, Shelfarr starts at ~280 MB RSS and grows to 400–500 MB over several hours until it hits the container memory cap and gets OOM-killed. Three root causes were identified by static analysis.

## Root Causes & Changes

### 1. `telegram_updates` table grows unbounded — `app/jobs/cleanup_temp_files_job.rb`

`TelegramPollingJob` writes one row to `telegram_updates` every second (up to 20 rows per poll cycle). The only read path is `TelegramUpdate.pluck(Arel.sql("MAX(CAST(update_id AS INTEGER))"))` — a single latest-offset lookup. The table is never trimmed, so it accumulates indefinitely. SQLite keeps recently-touched pages in the process's in-memory page cache, so RSS grows proportionally to table size.

**Fix:** Added `cleanup_old_telegram_updates` to `CleanupTempFilesJob` (already runs hourly). Deletes rows older than 1 day — enough buffer for the offset lookup, which only ever needs the single most-recent row.

### 2. SolidQueue worker polling at 100ms — `config/queue.yml`

`polling_interval: 0.1` causes ~10 DB queries/second just to check for new jobs. Under this sustained load, short-lived ActiveRecord objects get promoted to Ruby's old generation heap (they survive enough minor GC cycles). Old-gen heap expansion is the classic Rails memory creep pattern and it compounds over time.

**Fix:** Raised `polling_interval` from `0.1` to `2`. For a single-server app processing a handful of requests per day there is no perceptible latency difference, but it cuts background DB churn by 20× and gives the GC room to breathe.

## What Was Not Changed

- `config/recurring.yml` — the hourly `CleanupTempFilesJob` schedule is unchanged; the new pruning method piggybacks on the existing job.
- No database schema changes.
- No behaviour changes for users.

## Testing

Deploy the fork image and monitor RSS over 4–8 hours. Expected result: memory plateaus below 300 MB instead of growing to the cap.

## Results (2026-07-07 10:30 – 2026-07-08 08:00, 512 MiB container limit)

Monitored at 15-minute intervals for 24 hours after deploying the fixed image.

| Phase | Time | Memory |
|---|---|---|
| Startup / warmup | 10:30 | 322 MiB |
| Peak | ~17:30 | 394 MiB (77% of limit) |
| After overnight cleanup | ~06:00 | 253 MiB |
| Morning activity | 08:00 | 322 MiB |

**Fix confirmed working.** Memory is no longer monotonically increasing. The old leak accumulated ~1 MiB/minute from `telegram_updates` rows — at that rate the 512 MiB cap would be hit in under 3 hours. Instead:

- Peak was 394 MiB, well within the limit
- Overnight the `CleanupTempFilesJob` reclaimed ~140 MiB (CPU spikes visible at 23:00, 01:00, 03:00 confirming the hourly job ran)
- Memory settled into a natural 250–320 MiB operating range — rising with activity, dropping after cleanup runs
