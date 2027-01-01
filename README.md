![Idempotent Job Processor · Payment reliability](cover.png)

# Idempotent Job Processor

**Charge the customer once, even when everything goes wrong.** This system runs important background jobs, such as payments, so that none is lost and none takes effect twice.

## Why it matters

A payment worker crashes just after a charge goes through. Did it work? Try again and you may charge the customer twice. Don't, and you may lose the order. This project is built for exactly that moment.

## What it does

- **Accepts each request once.** Press "Pay" five times and there is still one job.
- **Recovers from crashes.** Another worker picks up the job where one died.
- **Retries sensibly,** waiting longer each time, and stops when a retry cannot help.
- **Sets failed jobs aside** so they can be checked and run again.
- **Schedules jobs for later.**
- **Shows every job** on a dashboard.

## Results

Three test runs killed workers at random while thousands of simulated payments were in progress.

| | Result |
|---|---|
| Simulated payments | 15,000 |
| Workers forcibly stopped | 180 |
| Jobs lost | **0** |
| Customers charged twice | **0** |
| Jobs already charged when they ran again | 196, none charged twice |
| Typical time to finish an interrupted job | 10 to 11 seconds |

To check that the test can fail, one protection was switched off: 27 customers were then charged twice in a run of 2,000 jobs. All runs were on one laptop.

## Built with

TypeScript, Node.js, PostgreSQL, Redis, Kafka and Docker.

---

[More projects](https://github.com/eatncodee) · Source code is private.
