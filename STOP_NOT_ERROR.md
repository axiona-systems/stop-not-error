# STOP ≠ ERROR

## What does STOP mean?
STOP is a deliberate system state: execution cannot continue because a critical condition is not proven.

## Why is STOP valuable?
Because it prevents processes from drifting silently into invalid states.  
STOP is not a freeze — it is a protective decision.

## What must a good STOP provide?
- a precise reason (which condition failed)
- the last proven step
- auditability (logs / evidence)
- deterministic reproducibility

## In short
A good system is not safe because it always runs.  
It is safe because when it stops, **you know exactly why**.
