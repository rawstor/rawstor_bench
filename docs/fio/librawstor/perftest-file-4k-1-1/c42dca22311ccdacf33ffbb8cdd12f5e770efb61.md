[&lt; back](..)

# perftest-file-4k-1-1

2026-11-28 15:17:39

refs/heads/ref/mds-database

[c42dca2](https://github.com/rawstor/librawstor/commit/c42dca22311ccdacf33ffbb8cdd12f5e770efb61)

rw = randread, bs = 4k, iodepth = 1, numjobs = 1

```

randread: (groupid=0, jobs=1): err= 0: pid=16748: Sat Nov 28 15:16:42 2026
  read: IOPS=399k, BW=1560MiB/s (1636MB/s)(15.2GiB/10001msec)
    slat (nsec): min=220, max=30104, avg=269.64, stdev=152.77
    clat (nsec): min=1542, max=71826, avg=2034.88, stdev=426.79
     lat (nsec): min=1802, max=72096, avg=2304.52, stdev=455.92
    clat percentiles (nsec):
     |  1.00th=[ 1784],  5.00th=[ 1832], 10.00th=[ 1864], 20.00th=[ 1928],
     | 30.00th=[ 1960], 40.00th=[ 1976], 50.00th=[ 2008], 60.00th=[ 2040],
     | 70.00th=[ 2064], 80.00th=[ 2128], 90.00th=[ 2160], 95.00th=[ 2224],
     | 99.00th=[ 2416], 99.50th=[ 2608], 99.90th=[ 9920], 99.95th=[10560],
     | 99.99th=[14784]
   bw (  MiB/s): min= 1545, max= 1568, per=100.00%, avg=1560.97, stdev= 5.54, samples=20
   iops        : min=395719, max=401552, avg=399609.35, stdev=1419.36, samples=20
  lat (usec)   : 2=48.62%, 4=51.14%, 10=0.15%, 20=0.08%, 50=0.01%
  lat (usec)   : 100=0.01%
  cpu          : usr=31.98%, sys=68.00%, ctx=66, majf=0, minf=36
  IO depths    : 1=100.0%, 2=0.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=3994197,0,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=1
randwrite: (groupid=1, jobs=1): err= 0: pid=16758: Sat Nov 28 15:16:42 2026
  write: IOPS=3291, BW=12.9MiB/s (13.5MB/s)(129MiB/10001msec); 0 zone resets
    slat (nsec): min=420, max=80139, avg=969.95, stdev=665.80
    clat (usec): min=181, max=87100, avg=302.29, stdev=1123.20
     lat (usec): min=182, max=87101, avg=303.26, stdev=1123.20
    clat percentiles (usec):
     |  1.00th=[  196],  5.00th=[  206], 10.00th=[  212], 20.00th=[  225],
     | 30.00th=[  241], 40.00th=[  251], 50.00th=[  260], 60.00th=[  269],
     | 70.00th=[  277], 80.00th=[  289], 90.00th=[  310], 95.00th=[  347],
     | 99.00th=[  709], 99.50th=[ 1352], 99.90th=[ 7898], 99.95th=[12911],
     | 99.99th=[77071]
   bw (  KiB/s): min= 8872, max=15336, per=100.00%, avg=13171.30, stdev=1736.25, samples=20
   iops        : min= 2218, max= 3834, avg=3292.75, stdev=434.03, samples=20
  lat (usec)   : 250=37.80%, 500=60.67%, 750=0.60%, 1000=0.22%
  lat (msec)   : 2=0.37%, 4=0.14%, 10=0.12%, 20=0.04%, 50=0.03%
  lat (msec)   : 100=0.02%
  cpu          : usr=0.86%, sys=2.23%, ctx=32917, majf=0, minf=36
  IO depths    : 1=100.0%, 2=0.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=0,32917,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=1

Run status group 0 (all jobs):
   READ: bw=1560MiB/s (1636MB/s), 1560MiB/s-1560MiB/s (1636MB/s-1636MB/s), io=15.2GiB (16.4GB), run=10001-10001msec

Run status group 1 (all jobs):
  WRITE: bw=12.9MiB/s (13.5MB/s), 12.9MiB/s-12.9MiB/s (13.5MB/s-13.5MB/s), io=129MiB (135MB), run=10001-10001msec

Disk stats (read/write):
  nvme0n1: ios=1/81924, sectors=8/1827720, merge=0/123326, ticks=1/20762, in_queue=20764, util=39.97%
```
