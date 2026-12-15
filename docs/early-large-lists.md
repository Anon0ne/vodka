# Early translation of long queued lists

Experimental branch based on the v0.7.3-anon.1 root binding test. No change to the defaults. The comparison uses the same executable with one environment setting changed.

## What we measured before this change

On Windows x64, Core Ultra 9 275HX, RTX 5070 Ti Laptop GPU, 2560 x 1600 DLSS Performance, frame generation off, eight translation workers. During a three-minute drive on ec91779, six frame intervals exceeded 65 ms. Five had more than 20 ms of cumulative deferred recording wait. Each of those had one submission above the 12 ms logging threshold.

| Drive offset (s) | Frame (ms) | Cumulative wait (ms) | Long submission (ms) | Last list queued over lifetime (ms) | Last list translation during submission (ms) |
| ---: | ---: | ---: | ---: | ---: | ---: |
| 25.224 | 65.6 | 33.1 | 23.25 | 11.84 | 23.14 |
| 29.112 | 67.7 | 33.4 | 22.63 | 0.13 | 22.56 |
| 30.037 | 69.6 | 33.0 | 20.49 | 8.25 | 20.42 |
| 55.202 | 71.4 | 28.6 | 18.10 | 10.50 | 18.05 |
| 57.635 | 82.1 | 23.8 | 19.20 | 0.02 | 19.10 |

Queue time can precede submission or include rescheduling after a handoff. It cannot be subtracted from frame time. The translation intervals include any time the OS descheduled a worker inside a chunk. The existing trace does not identify which commands dominated or which other recordings were available at each pick.

## Hypothesis

An older short list can delay the start of an expensive recording until a submission is already waiting. With `LARP_THIN_EARLY_LARGE=1`, when no submission is waiting and largest-first is enabled, scan at most eight jobs. Allow a recording with at least four chunks' worth of untranslated words and at least twice the backlog of the front job to go first. Keep ties in arrival order and take the front on the next ordinary pick. Submission priority and command order within a list are unchanged. A large word count is only an estimate of cost.

## How to compare

1. Run the same warm route with `LARP_THIN_THREADS=8`, `LARP_THIN_TRACE_MS=12`, `LARP_LOG=warn,larp_gpu::list::thin=info`. Use `LARP_THIN_EARLY_LARGE=0` for control and `1` for the experiment. Confirm the startup log shows the expected `early_large` value. Keep frame generation off and do not compile in the background.
2. Record timestamped GPU and CPU power, temperature and throttle flags. Compare like draw counts over three minutes and repeat in reverse order. Check busy-frame hitch counts, wait distributions, and end-to-end frame times.
3. Inspect `early_pick=true` on the last recording reported for a slow submission. It means this recording was selected early at least once in its lifetime. It does not count other recordings or submissions below the trace threshold. If long translation persists with little queue delay, profile the individual draw and descriptor operations.
4. Leave the flag off if the result is neutral or worse. No shader, save format or pipeline cache changes.

## Local validation

Windows x64 GPU library tests, 969 passed and 39 ignored. The added cases cover bounded selection, ordering, pending word counts, opt-out, abandonment, waiters, and submission priority. A synthetic eight-worker simulation of 10,000 queues with 32 already available lists of 1, 6 or 24 equal-cost chunks finished 7,827 sooner, 22 later and 2,151 unchanged. This model ignores arrivals, scheduling overhead and GPU work. Gameplay impact is unverified.
