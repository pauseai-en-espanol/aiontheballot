---
'@aiontheballot/api': patch
'@aiontheballot/migrations': patch
---

The test of an index entry too large holds on Postgres 19 too, which compresses values another way, and the schema dump
is version 19's.
