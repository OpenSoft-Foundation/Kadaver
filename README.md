# Kadaver

Kadaver is the systemd-like jobs system library for UCS. It lives in its own
repository; point `KADAVAR_DIR` at any checkout of it.

## Contents

- `kernel/include/ucs/jobs.h` — job system interface header.
- `kernel/jobs.c` — job queue implementation and job functions.

### Job API

- `job_queue_init(jq)` — initialize a job queue.
- `job_queue_add(jq, fn, data, period_ms)` — register a job to run
  periodically (or once immediately with `period_ms == 0xFFFFFFFFu`).
- `job_queue_tick(jq, ticks)` — tick all jobs; a job whose next run time has
  passed is invoked with its data pointer and rescheduled.

### Jobs

- `job_startup(data)` — prints `"systemd: jobs started"` once immediately.
- `job_heartbeat(data)` — writes `"heartbeat: <ticks>"` to the kernel log
  buffer via `klog_printf` (so it shows up in `dmesg`).

The UCS kernel compiles this source from `KADAVAR_DIR`; see the UCS Makefile
for how to build (`make image ...` then `make test`).

## Notes

- `job_heartbeat` writes to `klog` instead of `kprintf` so heartbeat
  diagnostics are captured in the 16 KiB kernel log buffer and not printed
  directly to the shell prompt.
