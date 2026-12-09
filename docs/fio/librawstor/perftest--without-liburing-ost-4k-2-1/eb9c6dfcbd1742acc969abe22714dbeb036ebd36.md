[&lt; back](..)

# perftest--without-liburing-ost-4k-2-1

2026-12-09 17:42:22

refs/heads/add/raw-logstore

[eb9c6df](https://github.com/rawstor/librawstor/commit/eb9c6dfcbd1742acc969abe22714dbeb036ebd36)

rw = randread, bs = 4k, iodepth = 2, numjobs = 1

```

randread: (groupid=0, jobs=1): err= 0: pid=17159: Wed Dec  9 17:40:46 2026
  read: IOPS=44.6k, BW=174MiB/s (183MB/s)(1743MiB/10001msec)
    slat (nsec): min=280, max=229857, avg=1404.19, stdev=1030.23
    clat (usec): min=21, max=1245, avg=43.21, stdev=12.96
     lat (usec): min=22, max=1247, avg=44.61, stdev=13.11
    clat percentiles (usec):
     |  1.00th=[   26],  5.00th=[   32], 10.00th=[   36], 20.00th=[   39],
     | 30.00th=[   41], 40.00th=[   42], 50.00th=[   43], 60.00th=[   44],
     | 70.00th=[   46], 80.00th=[   47], 90.00th=[   51], 95.00th=[   55],
     | 99.00th=[   64], 99.50th=[   73], 99.90th=[  217], 99.95th=[  285],
     | 99.99th=[  433]
   bw (  KiB/s): min=164977, max=186468, per=100.00%, avg=178539.80, stdev=7283.56, samples=20
   iops        : min=41244, max=46617, avg=44634.90, stdev=1820.96, samples=20
  lat (usec)   : 50=89.56%, 100=10.11%, 250=0.25%, 500=0.07%, 750=0.01%
  lat (usec)   : 1000=0.01%
  lat (msec)   : 2=0.01%
  cpu          : usr=24.79%, sys=49.13%, ctx=231328, majf=0, minf=36
  IO depths    : 1=0.0%, 2=100.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=446178,0,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=2
randwrite: (groupid=1, jobs=1): err= 0: pid=17161: Wed Dec  9 17:40:46 2026
  write: IOPS=3859, BW=15.1MiB/s (15.8MB/s)(151MiB/10001msec); 0 zone resets
    slat (nsec): min=491, max=109235, avg=2526.77, stdev=1331.07
    clat (usec): min=252, max=54874, avg=515.39, stdev=447.99
     lat (usec): min=254, max=54876, avg=517.92, stdev=447.99
    clat percentiles (usec):
     |  1.00th=[  277],  5.00th=[  302], 10.00th=[  322], 20.00th=[  359],
     | 30.00th=[  404], 40.00th=[  453], 50.00th=[  537], 60.00th=[  578],
     | 70.00th=[  603], 80.00th=[  635], 90.00th=[  668], 95.00th=[  709],
     | 99.00th=[  816], 99.50th=[  898], 99.90th=[ 2147], 99.95th=[ 2769],
     | 99.99th=[17433]
   bw (  KiB/s): min=13568, max=16328, per=100.00%, avg=15440.35, stdev=789.97, samples=20
   iops        : min= 3392, max= 4082, avg=3860.05, stdev=197.48, samples=20
  lat (usec)   : 500=45.13%, 750=52.63%, 1000=1.86%
  lat (msec)   : 2=0.27%, 4=0.10%, 10=0.01%, 20=0.01%, 100=0.01%
  cpu          : usr=2.67%, sys=5.25%, ctx=34070, majf=0, minf=37
  IO depths    : 1=0.0%, 2=100.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=0,38594,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=2

Run status group 0 (all jobs):
   READ: bw=174MiB/s (183MB/s), 174MiB/s-174MiB/s (183MB/s-183MB/s), io=1743MiB (1828MB), run=10001-10001msec

Run status group 1 (all jobs):
  WRITE: bw=15.1MiB/s (15.8MB/s), 15.1MiB/s-15.1MiB/s (15.8MB/s-15.8MB/s), io=151MiB (158MB), run=10001-10001msec

Disk stats (read/write):
  nvme0n1: ios=2/94741, sectors=16/2210128, merge=0/146687, ticks=3/28711, in_queue=28713, util=38.78%
```
