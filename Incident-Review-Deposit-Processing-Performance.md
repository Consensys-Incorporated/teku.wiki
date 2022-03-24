# Post Incident Review: Deposit Processing Performance

## Incident Overview

On March 15 2022 from approximately 17:02 UTC (slot 3378308) a large number of Teku nodes began exhibiting increased garbage collection activity resulting in high CPU usage. Depending on the node this persisted for 30-60 minutes and may have caused the node to fall behind.

A smaller recurrance of this occurred from approximately slot 3380288 and a third smaller still at approximately slot 3386466.

### Prior Anomalies

For 20 minutes prior to the initial increased GC activity, monitoring showed Teku consistently lagging one slot behind, indicating slow import of blocks. During this period CPU usage was significantly lower than normal.

A similar pattern was observed for the second and third events.


### Impact

During the major incidents mentioned above, most Teku nodes could not keep up with the current beacon chain head. This resulted in varying combinations of increased rates of incorrect head votes, increased attestation inclusion delays or entirely missed attestations. Some nodes may have crashed with `OutOfMemoryError`.

Outside of the major incidents, any block containing deposits is likely to have been imported late resulting in Teku producing attestations with the incorrect head block.

Validator keys were not at risk.

### Resolution

Teku 22.3.2 has been released with a fix for the performance issue in deposit processing that was the root cause of this problem. Users are recommended to upgrade to 22.3.2.

Further work is on-going to improve the resiliency and performance of Teku and avoid the escalation of problems seen in this incident. See the detailed technical analysis for further information.