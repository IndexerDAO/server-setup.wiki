## Huge pages

```
head -n 1 $PGDATA/postmaster.pid ###Get `pid` of PostgreSQL instance
grep -i vmpeak /proc/{replace with PID}/status ###Find VmPeak for the instance (in kB)
grep -i hugepagesize /proc/meminfo ###Confirm huge page size = 2048 kB
VM Peak in kB / 2048 kB ###Calculate number of huge pages required (manually round up to nearest tens place, 82->100)
nano /etc/sysctl.conf 
> #Hugepage setting
> vm.nr_hugepages = Replace with rounded number of huge pages required 
systemctl stop postgresql-13 ###Stop postgres (may need to change to our specific version)
systemctl -p ###Reload kernel parameters
grep -i hugepages_total /proc/meminfo ###Validate changes went through
nano /var/lib/pgsql/13/data/postgresql.conf ###Update postgresql.conf
> huge_pages = on
systemctl start postgresql-13 ###Start postgresql
grep -i hugepages_ /proc/meminfo ###Validate changes went through
```

## Shared buffers

```
todo
```

 ## Sources
* https://dbsguru.com/steps-to-enable-hugepages-in-postgresql/