[&lt; back](..)

# perftest-file-4k-1-1

2026-12-22 20:49:01

refs/heads/main

[fc0b0f7](https://github.com/rawstor/librawstor/commit/fc0b0f722bdbff04d59630ff973e5ea265daacab)

rw = randread, bs = 4k, iodepth = 1, numjobs = 1

```

randread: (groupid=0, jobs=1): err= 0: pid=17199: Tue Dec 22 20:47:59 2026
  read: IOPS=340k, BW=1329MiB/s (1394MB/s)(13.0GiB/10001msec)
    slat (nsec): min=410, max=63173, avg=491.58, stdev=229.58
    clat (nsec): min=1693, max=61691, avg=2233.19, stdev=490.98
     lat (nsec): min=2143, max=66528, avg=2724.77, stdev=546.79
    clat percentiles (nsec):
     |  1.00th=[ 1960],  5.00th=[ 2008], 10.00th=[ 2064], 20.00th=[ 2096],
     | 30.00th=[ 2128], 40.00th=[ 2192], 50.00th=[ 2224], 60.00th=[ 2224],
     | 70.00th=[ 2256], 80.00th=[ 2288], 90.00th=[ 2352], 95.00th=[ 2416],
     | 99.00th=[ 2672], 99.50th=[ 2896], 99.90th=[10688], 99.95th=[11840],
     | 99.99th=[16512]
   bw (  MiB/s): min= 1309, max= 1338, per=100.00%, avg=1329.84, stdev= 7.33, samples=20
   iops        : min=335114, max=342762, avg=340439.35, stdev=1876.68, samples=20
  lat (usec)   : 2=4.53%, 4=95.21%, 10=0.07%, 20=0.20%, 50=0.01%
  lat (usec)   : 100=0.01%
  cpu          : usr=37.23%, sys=62.75%, ctx=72, majf=0, minf=36
  IO depths    : 1=100.0%, 2=0.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=3402540,0,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=1
randwrite: (groupid=1, jobs=1): err= 0: pid=17206: Tue Dec 22 20:47:59 2026
  write: IOPS=2367, BW=9469KiB/s (9697kB/s)(92.6MiB/10010msec); 0 zone resets
    slat (nsec): min=511, max=17997, avg=1181.38, stdev=647.69
    clat (usec): min=190, max=322980, avg=420.56, stdev=3694.71
     lat (usec): min=191, max=322981, avg=421.74, stdev=3694.72
    clat percentiles (usec):
     |  1.00th=[   206],  5.00th=[   217], 10.00th=[   227], 20.00th=[   243],
     | 30.00th=[   258], 40.00th=[   269], 50.00th=[   277], 60.00th=[   285],
     | 70.00th=[   293], 80.00th=[   310], 90.00th=[   343], 95.00th=[   400],
     | 99.00th=[  1336], 99.50th=[  4555], 99.90th=[ 19268], 99.95th=[ 71828],
     | 99.99th=[191890]
   bw (  KiB/s): min= 2744, max=12745, per=100.00%, avg=9482.35, stdev=3006.41, samples=20
   iops        : min=  686, max= 3186, avg=2370.50, stdev=751.59, samples=20
  lat (usec)   : 250=24.83%, 500=72.12%, 750=1.24%, 1000=0.42%
  lat (msec)   : 2=0.71%, 4=0.15%, 10=0.31%, 20=0.13%, 50=0.03%
  lat (msec)   : 100=0.03%, 250=0.03%, 500=0.01%
  cpu          : usr=0.86%, sys=1.57%, ctx=23697, majf=0, minf=36
  IO depths    : 1=100.0%, 2=0.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=0,23697,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=1

Run status group 0 (all jobs):
   READ: bw=1329MiB/s (1394MB/s), 1329MiB/s-1329MiB/s (1394MB/s-1394MB/s), io=13.0GiB (13.9GB), run=10001-10001msec

Run status group 1 (all jobs):
  WRITE: bw=9469KiB/s (9697kB/s), 9469KiB/s-9469KiB/s (9697kB/s-9697kB/s), io=92.6MiB (97.1MB), run=10010-10010msec

Disk stats (read/write):
  nvme0n1: ios=2/63100, sectors=16/1498816, merge=0/94828, ticks=1/28640, in_queue=28642, util=42.02%
```
