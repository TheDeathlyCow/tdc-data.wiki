# Time Query Epoch<sup>[Upcoming]</sup>

Queries the current UNIX time epoch in seconds. Returned as a signed 32-bit integer mod 2147483647, so it will overflow to 0 at 03:14:07 UTC on 19 January 2038. Useful in datapacks real-world time is desired, and not subject to changes in tick speed or downtime. However, it lacks the greater precision of tick counters (using a smaller unit like deciseconds would have already overflowed). 

## Syntax

```
time query tdcdata.epoch
```
