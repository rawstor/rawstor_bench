[&lt; back](..)

# perftest-ost-4k-1-1

2026-12-30 13:01:33

refs/heads/main

[ed84c5e](https://github.com/rawstor/librawstor/commit/ed84c5edef197cdd2bd0e76bc0bdbe9bcff184e3)

rw = randread, bs = 4k, iodepth = 1, numjobs = 1

```

randread: (groupid=0, jobs=1): err= 0: pid=2545: Wed Dec 30 13:01:03 2026
  read: IOPS=30.4k, BW=119MiB/s (125MB/s)(1189MiB/10001msec)
    slat (nsec): min=1186, max=38244, avg=1671.36, stdev=817.68
    clat (usec): min=16, max=5753, avg=30.93, stdev=18.23
     lat (usec): min=17, max=5755, avg=32.60, stdev=18.24
    clat percentiles (usec):
     |  1.00th=[   17],  5.00th=[   18], 10.00th=[   18], 20.00th=[   18],
     | 30.00th=[   19], 40.00th=[   20], 50.00th=[   25], 60.00th=[   42],
     | 70.00th=[   43], 80.00th=[   43], 90.00th=[   46], 95.00th=[   49],
     | 99.00th=[   59], 99.50th=[   63], 99.90th=[   75], 99.95th=[   95],
     | 99.99th=[  225]
   bw (  KiB/s): min=91056, max=170592, per=100.00%, avg=121827.70, stdev=23686.31, samples=20
   iops        : min=22764, max=42648, avg=30456.90, stdev=5921.57, samples=20
  lat (usec)   : 20=40.81%, 50=55.00%, 100=4.14%, 250=0.04%, 500=0.01%
  lat (usec)   : 750=0.01%
  lat (msec)   : 2=0.01%, 4=0.01%, 10=0.01%
  cpu          : usr=20.28%, sys=27.04%, ctx=304383, majf=0, minf=36
  IO depths    : 1=100.0%, 2=0.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=304378,0,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=1
randwrite: (groupid=1, jobs=1): err= 0: pid=2551: Wed Dec 30 13:01:03 2026
  write: IOPS=3932, BW=15.4MiB/s (16.1MB/s)(154MiB/10001msec); 0 zone resets
    slat (nsec): min=1916, max=46344, avg=3945.66, stdev=1987.43
    clat (usec): min=151, max=3076, avg=249.73, stdev=41.35
     lat (usec): min=156, max=3092, avg=253.68, stdev=41.50
    clat percentiles (usec):
     |  1.00th=[  188],  5.00th=[  202], 10.00th=[  212], 20.00th=[  225],
     | 30.00th=[  233], 40.00th=[  239], 50.00th=[  245], 60.00th=[  253],
     | 70.00th=[  262], 80.00th=[  273], 90.00th=[  289], 95.00th=[  306],
     | 99.00th=[  359], 99.50th=[  404], 99.90th=[  627], 99.95th=[  791],
     | 99.99th=[ 1205]
   bw (  KiB/s): min=14376, max=16880, per=100.00%, avg=15739.90, stdev=629.66, samples=20
   iops        : min= 3594, max= 4220, avg=3934.90, stdev=157.40, samples=20
  lat (usec)   : 250=56.15%, 500=43.65%, 750=0.15%, 1000=0.04%
  lat (msec)   : 2=0.02%, 4=0.01%
  cpu          : usr=4.80%, sys=4.58%, ctx=39334, majf=0, minf=36
  IO depths    : 1=100.0%, 2=0.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=0,39331,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=1

Run status group 0 (all jobs):
   READ: bw=119MiB/s (125MB/s), 119MiB/s-119MiB/s (125MB/s-125MB/s), io=1189MiB (1247MB), run=10001-10001msec

Run status group 1 (all jobs):
  WRITE: bw=15.4MiB/s (16.1MB/s), 15.4MiB/s-15.4MiB/s (16.1MB/s-16.1MB/s), io=154MiB (161MB), run=10001-10001msec

Disk stats (read/write):
    dm-0: ios=0/274746, sectors=0/2197968, merge=0/0, ticks=0/54496, in_queue=54496, util=25.55%, aggrios=0/86708, aggsectors=0/1308428, aggrmerge=0/76845, aggrticks=0/3402, aggrin_queue=3401, aggrutil=23.32%
  nvme0n1: ios=0/1, sectors=0/16, merge=0/1, ticks=0/1, in_queue=1, util=0.00%
  nvme1n1: ios=0/173416, sectors=0/2616840, merge=0/153689, ticks=0/6803, in_queue=6802, util=23.32%
```
