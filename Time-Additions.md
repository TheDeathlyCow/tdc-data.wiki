# Time Query Epoch

Queries the current UNIX time epoch. Returned as a signed 32-bit integer mod 2147483647, so will overflow to 0 at 03:14:07 UTC on 19 January 2038.

## Syntax

```
time query tdcdata.epoch
```
