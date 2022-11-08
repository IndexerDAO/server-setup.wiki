## Huge pages

```
head -n 1 $PGDATA/postmaster.pid ###1. Get `pid` of PostgreSQL instance
grep -i vmpeak /proc/<pid goes here>/status ###2. Find VmPeak for the instance (in kB)
grep -i hugepagesize /proc/meminfo ###3. Confirm huge page size = 2048 kB
<VM Peak> kB / 2048 kB ###4. Calculate number of huge pages required (manually round up to nearest tens place, 82->100)



```


 