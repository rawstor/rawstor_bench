[&lt; back](..)

# perftest--without-liburing-file-4k-2-1

2026-12-14 08:40:09

refs/heads/add/mds-writer-takeover

[6acb614](https://github.com/rawstor/librawstor/commit/6acb614d14acba07c5ec3c1d6bcf9ca17ac39bfb)

rw = randread, bs = 4k, iodepth = 2, numjobs = 1

```

randread: (groupid=0, jobs=1): err= 0: pid=16990: Mon Dec 14 08:38:10 2026
  read: IOPS=493k, BW=1925MiB/s (2018MB/s)(18.8GiB/10001msec)
    slat (nsec): min=230, max=190156, avg=329.23, stdev=505.96
    clat (nsec): min=1873, max=309305, avg=3584.16, stdev=2134.12
     lat (usec): min=2, max=309, avg= 3.91, stdev= 2.20
    clat percentiles (usec):
     |  1.00th=[    3],  5.00th=[    3], 10.00th=[    3], 20.00th=[    3],
     | 30.00th=[    4], 40.00th=[    4], 50.00th=[    4], 60.00th=[    4],
     | 70.00th=[    4], 80.00th=[    4], 90.00th=[    5], 95.00th=[    6],
     | 99.00th=[    7], 99.50th=[    8], 99.90th=[   16], 99.95th=[   34],
     | 99.99th=[  104]
   bw (  MiB/s): min= 1727, max= 2022, per=100.00%, avg=1925.83, stdev=77.72, samples=20
   iops        : min=442224, max=517728, avg=493012.10, stdev=19896.38, samples=20
  lat (usec)   : 2=0.01%, 4=85.72%, 10=13.84%, 20=0.36%, 50=0.03%
  lat (usec)   : 100=0.03%, 250=0.01%, 500=0.01%
  cpu          : usr=48.97%, sys=51.01%, ctx=71, majf=0, minf=36
  IO depths    : 1=0.0%, 2=100.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=4927469,0,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=2
randwrite: (groupid=1, jobs=1): err= 0: pid=16994: Mon Dec 14 08:38:10 2026
  write: IOPS=3604, BW=14.1MiB/s (14.8MB/s)(141MiB/10001msec); 0 zone resets
    slat (nsec): min=330, max=75002, avg=595.99, stdev=540.28
    clat (usec): min=200, max=2982, avg=554.01, stdev=159.98
     lat (usec): min=200, max=2983, avg=554.60, stdev=159.98
    clat percentiles (usec):
     |  1.00th=[  229],  5.00th=[  269], 10.00th=[  326], 20.00th=[  490],
     | 30.00th=[  510], 40.00th=[  529], 50.00th=[  545], 60.00th=[  562],
     | 70.00th=[  578], 80.00th=[  611], 90.00th=[  766], 95.00th=[  840],
     | 99.00th=[  988], 99.50th=[ 1123], 99.90th=[ 1762], 99.95th=[ 2278],
     | 99.99th=[ 2802]
   bw (  KiB/s): min=12624, max=14920, per=100.00%, avg=14423.30, stdev=480.98, samples=20
   iops        : min= 3156, max= 3730, avg=3605.80, stdev=120.24, samples=20
  lat (usec)   : 250=2.78%, 500=22.58%, 750=63.56%, 1000=10.20%
  lat (msec)   : 2=0.82%, 4=0.06%
  cpu          : usr=0.87%, sys=6.60%, ctx=72575, majf=0, minf=36
  IO depths    : 1=0.0%, 2=100.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=0,36044,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=2

Run status group 0 (all jobs):
   READ: bw=1925MiB/s (2018MB/s), 1925MiB/s-1925MiB/s (2018MB/s-2018MB/s), io=18.8GiB (20.2GB), run=10001-10001msec

Run status group 1 (all jobs):
  WRITE: bw=14.1MiB/s (14.8MB/s), 14.1MiB/s-14.1MiB/s (14.8MB/s-14.8MB/s), io=141MiB (148MB), run=10001-10001msec

Disk stats (read/write):
  nvme0n1: ios=2/92267, sectors=16/2058672, merge=0/138632, ticks=0/16338, in_queue=16339, util=41.70%
```
