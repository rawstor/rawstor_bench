[&lt; back](..)

# perftest--without-liburing-ost-4k-1-1

2026-12-22 20:49:01

refs/heads/main

[fc0b0f7](https://github.com/rawstor/librawstor/commit/fc0b0f722bdbff04d59630ff973e5ea265daacab)

rw = randread, bs = 4k, iodepth = 1, numjobs = 1

```

randread: (groupid=0, jobs=1): err= 0: pid=16769: Tue Dec 22 20:47:33 2026
  read: IOPS=24.2k, BW=94.7MiB/s (99.3MB/s)(947MiB/10001msec)
    slat (nsec): min=1882, max=327515, avg=2125.66, stdev=823.72
    clat (usec): min=32, max=709, avg=38.92, stdev= 4.14
     lat (usec): min=34, max=1036, avg=41.05, stdev= 4.48
    clat percentiles (nsec):
     |  1.00th=[34048],  5.00th=[35072], 10.00th=[35584], 20.00th=[36096],
     | 30.00th=[36608], 40.00th=[37120], 50.00th=[38144], 60.00th=[39168],
     | 70.00th=[40192], 80.00th=[41216], 90.00th=[43264], 95.00th=[46336],
     | 99.00th=[54016], 99.50th=[56576], 99.90th=[62208], 99.95th=[67072],
     | 99.99th=[81408]
   bw (  KiB/s): min=92376, max=101667, per=100.00%, avg=97011.20, stdev=2878.07, samples=20
   iops        : min=23094, max=25416, avg=24252.70, stdev=719.50, samples=20
  lat (usec)   : 50=97.52%, 100=2.48%, 250=0.01%, 750=0.01%
  cpu          : usr=14.98%, sys=32.94%, ctx=242478, majf=0, minf=36
  IO depths    : 1=100.0%, 2=0.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=242466,0,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=1
randwrite: (groupid=1, jobs=1): err= 0: pid=16780: Tue Dec 22 20:47:33 2026
  write: IOPS=2923, BW=11.4MiB/s (12.0MB/s)(114MiB/10001msec); 0 zone resets
    slat (nsec): min=2393, max=28763, avg=3014.31, stdev=760.23
    clat (usec): min=247, max=2794, avg=338.69, stdev=80.94
     lat (usec): min=249, max=2797, avg=341.71, stdev=80.96
    clat percentiles (usec):
     |  1.00th=[  265],  5.00th=[  277], 10.00th=[  285], 20.00th=[  297],
     | 30.00th=[  314], 40.00th=[  322], 50.00th=[  330], 60.00th=[  338],
     | 70.00th=[  347], 80.00th=[  359], 90.00th=[  379], 95.00th=[  408],
     | 99.00th=[  635], 99.50th=[  807], 99.90th=[ 1483], 99.95th=[ 1582],
     | 99.99th=[ 2040]
   bw (  KiB/s): min=10472, max=12264, per=100.00%, avg=11697.80, stdev=574.46, samples=20
   iops        : min= 2618, max= 3066, avg=2924.40, stdev=143.63, samples=20
  lat (usec)   : 250=0.02%, 500=97.72%, 750=1.69%, 1000=0.31%
  lat (msec)   : 2=0.25%, 4=0.01%
  cpu          : usr=2.15%, sys=4.27%, ctx=29244, majf=0, minf=36
  IO depths    : 1=100.0%, 2=0.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=0,29240,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=1

Run status group 0 (all jobs):
   READ: bw=94.7MiB/s (99.3MB/s), 94.7MiB/s-94.7MiB/s (99.3MB/s-99.3MB/s), io=947MiB (993MB), run=10001-10001msec

Run status group 1 (all jobs):
  WRITE: bw=11.4MiB/s (12.0MB/s), 11.4MiB/s-11.4MiB/s (12.0MB/s-12.0MB/s), io=114MiB (120MB), run=10001-10001msec

Disk stats (read/write):
  nvme0n1: ios=2/75294, sectors=16/1750848, merge=0/113265, ticks=8/24359, in_queue=24369, util=34.84%
```
