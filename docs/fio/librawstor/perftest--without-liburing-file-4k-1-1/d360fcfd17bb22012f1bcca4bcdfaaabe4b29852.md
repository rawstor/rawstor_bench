[&lt; back](..)

# perftest--without-liburing-file-4k-1-1

2026-12-06 21:57:50

refs/heads/docs/migration-membership

[d360fcf](https://github.com/rawstor/librawstor/commit/d360fcfd17bb22012f1bcca4bcdfaaabe4b29852)

rw = randread, bs = 4k, iodepth = 1, numjobs = 1

```

randread: (groupid=0, jobs=1): err= 0: pid=16988: Sun Dec  6 21:56:23 2026
  read: IOPS=515k, BW=2013MiB/s (2111MB/s)(19.7GiB/10001msec)
    slat (nsec): min=190, max=61913, avg=252.87, stdev=134.85
    clat (nsec): min=1162, max=71287, avg=1542.97, stdev=335.96
     lat (nsec): min=1372, max=71517, avg=1795.84, stdev=366.50
    clat percentiles (nsec):
     |  1.00th=[ 1320],  5.00th=[ 1336], 10.00th=[ 1352], 20.00th=[ 1480],
     | 30.00th=[ 1496], 40.00th=[ 1512], 50.00th=[ 1528], 60.00th=[ 1544],
     | 70.00th=[ 1576], 80.00th=[ 1624], 90.00th=[ 1656], 95.00th=[ 1704],
     | 99.00th=[ 1816], 99.50th=[ 1992], 99.90th=[ 8384], 99.95th=[ 8640],
     | 99.99th=[11712]
   bw (  MiB/s): min= 1965, max= 2032, per=100.00%, avg=2013.87, stdev=18.92, samples=20
   iops        : min=503098, max=520260, avg=515550.70, stdev=4843.86, samples=20
  lat (usec)   : 2=99.51%, 4=0.32%, 10=0.15%, 20=0.02%, 50=0.01%
  lat (usec)   : 100=0.01%
  cpu          : usr=50.31%, sys=49.68%, ctx=64, majf=0, minf=36
  IO depths    : 1=100.0%, 2=0.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=5153802,0,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=1
randwrite: (groupid=1, jobs=1): err= 0: pid=16991: Sun Dec  6 21:56:23 2026
  write: IOPS=2739, BW=10.7MiB/s (11.2MB/s)(107MiB/10001msec); 0 zone resets
    slat (nsec): min=360, max=14862, avg=573.42, stdev=301.81
    clat (usec): min=189, max=9871, avg=364.12, stdev=505.44
     lat (usec): min=190, max=9872, avg=364.69, stdev=505.45
    clat percentiles (usec):
     |  1.00th=[  206],  5.00th=[  217], 10.00th=[  227], 20.00th=[  247],
     | 30.00th=[  260], 40.00th=[  269], 50.00th=[  281], 60.00th=[  293],
     | 70.00th=[  306], 80.00th=[  326], 90.00th=[  371], 95.00th=[  562],
     | 99.00th=[ 2737], 99.50th=[ 4047], 99.90th=[ 7046], 99.95th=[ 7963],
     | 99.99th=[ 8848]
   bw (  KiB/s): min= 8552, max=12296, per=100.00%, avg=10963.25, stdev=1152.31, samples=20
   iops        : min= 2138, max= 3074, avg=2740.75, stdev=288.04, samples=20
  lat (usec)   : 250=22.38%, 500=71.87%, 750=1.80%, 1000=0.89%
  lat (msec)   : 2=1.54%, 4=1.01%, 10=0.51%
  cpu          : usr=0.58%, sys=4.61%, ctx=55030, majf=0, minf=36
  IO depths    : 1=100.0%, 2=0.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=0,27401,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=1

Run status group 0 (all jobs):
   READ: bw=2013MiB/s (2111MB/s), 2013MiB/s-2013MiB/s (2111MB/s-2111MB/s), io=19.7GiB (21.1GB), run=10001-10001msec

Run status group 1 (all jobs):
  WRITE: bw=10.7MiB/s (11.2MB/s), 10.7MiB/s-10.7MiB/s (11.2MB/s-11.2MB/s), io=107MiB (112MB), run=10001-10001msec

Disk stats (read/write):
  nvme0n1: ios=2/70455, sectors=16/1613960, merge=0/106072, ticks=1/24506, in_queue=24508, util=44.60%
```
