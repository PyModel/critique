# Scheduler acceptance contract

The official mode register starts at RUN. Reads and writes must behave as one register across clients, respecting the order of non-overlapping calls. Trace on a single monotonic clock: A calls set(PAUSE) at 10 and gets success at 12. B calls get() at 14 and gets RUN at 15. These are official endpoints; there were no other writes.

The separate dashboard promises last-known inspection during a store outage: it serves a timestamped, labeled cache up to 60 seconds old, then says unavailable. All mode writes are rejected while the store is down.

Dispatch takes the queue lock then waits for a worker slot. A finishing worker retains its slot until it acquires the queue lock to publish completion. There is one slot. Neither wait has a timeout, cancellation or alternate release path.

Even with a healthy store and workers completing jobs, every accepted job that stays eligible must eventually run. Each dispatch chooses an urgent job if one is ready; urgent arrivals are not bounded. Acceptance submits one normal job, observes no completion events for that job, and checks only that every observed completion names the submitted ID. An idle run with no submissions is also valid.
