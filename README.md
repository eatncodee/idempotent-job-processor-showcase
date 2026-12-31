![Idempotent Job Processor · Payment reliability](cover.png)

A payment worker crashes just after a charge goes through. Can it finish the job without charging the customer again?

- This project tests simulated payments under crashes, retries and duplicate requests.
- It checks whether every accepted job finishes and whether any customer gets charged twice.

> Across three test runs with **15,000 simulated charges** and **180 forced worker stops**, no jobs were lost and no customer was charged twice.

---

[GitHub profile](https://github.com/eatncodee) · Source code is private.
