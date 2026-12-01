# S2 findings

The initial predictions are preserved in `predictions.yaml`. W1 is GIL-bound and should prefer processes; W2 spends most work in hashlib C code and can benefit from threads; W3 is socket IO and should prefer async.

The process runner now passes a top-level callable/task pair, which is pickleable under `spawn`. Async execution uses a semaphore and `gather`, preserving task order while limiting in-flight work. Sharding uses a stable SHA-256 assignment over the full parcel id, avoiding Python hash randomisation and depot-level skew.

After the local matrix is run, record measured seconds and the W1 process scaling curve here. The queue policy sizes from waiting work plus cold-start demand, holds scale-down for a hysteresis window, and keeps at least the ready capacity while a burst is being drained.
