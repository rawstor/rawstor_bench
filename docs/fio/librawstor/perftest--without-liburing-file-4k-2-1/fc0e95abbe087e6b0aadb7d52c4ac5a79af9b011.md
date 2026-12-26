[&lt; back](..)

# perftest--without-liburing-file-4k-2-1

2026-12-26 12:29:36

refs/heads/main

[fc0e95a](https://github.com/rawstor/librawstor/commit/fc0e95abbe087e6b0aadb7d52c4ac5a79af9b011)

rw = randread, bs = 4k, iodepth = 2, numjobs = 1

```

randread: (groupid=0, jobs=1): err= 0: pid=16886: Sat Dec 26 12:27:16 2026
  read: IOPS=494k, BW=1931MiB/s (2025MB/s)(18.9GiB/10001msec)
    slat (nsec): min=568, max=106278, avg=698.06, stdev=396.67
    clat (usec): min=2, max=3281, avg= 3.21, stdev= 2.29
     lat (usec): min=2, max=3282, avg= 3.91, stdev= 2.33
    clat percentiles (nsec):
     |  1.00th=[ 2800],  5.00th=[ 2896], 10.00th=[ 2960], 20.00th=[ 3024],
     | 30.00th=[ 3056], 40.00th=[ 3088], 50.00th=[ 3152], 60.00th=[ 3184],
     | 70.00th=[ 3216], 80.00th=[ 3280], 90.00th=[ 3376], 95.00th=[ 3472],
     | 99.00th=[ 4048], 99.50th=[ 5216], 99.90th=[18816], 99.95th=[19584],
     | 99.99th=[21376]
   bw (  MiB/s): min= 1870, max= 1949, per=100.00%, avg=1932.47, stdev=18.05, samples=20
   iops        : min=478944, max=498998, avg=494713.65, stdev=4620.39, samples=20
  lat (usec)   : 4=98.94%, 10=0.68%, 20=0.35%, 50=0.03%, 100=0.01%
  lat (usec)   : 250=0.01%
  lat (msec)   : 4=0.01%
  cpu          : usr=51.37%, sys=48.61%, ctx=53, majf=0, minf=36
  IO depths    : 1=0.0%, 2=100.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=4944168,0,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=2
randwrite: (groupid=1, jobs=1): err= 0: pid=16894: Sat Dec 26 12:27:16 2026
  write: IOPS=9943, BW=38.8MiB/s (40.7MB/s)(388MiB/10001msec); 0 zone resets
    slat (nsec): min=714, max=32589, avg=1931.01, stdev=1352.62
    clat (usec): min=109, max=979, avg=198.72, stdev=26.84
     lat (usec): min=110, max=981, avg=200.65, stdev=26.98
    clat percentiles (usec):
     |  1.00th=[  153],  5.00th=[  163], 10.00th=[  169], 20.00th=[  178],
     | 30.00th=[  184], 40.00th=[  188], 50.00th=[  196], 60.00th=[  204],
     | 70.00th=[  212], 80.00th=[  221], 90.00th=[  229], 95.00th=[  239],
     | 99.00th=[  285], 99.50th=[  306], 99.90th=[  343], 99.95th=[  371],
     | 99.99th=[  498]
   bw (  KiB/s): min=37872, max=43008, per=100.00%, avg=39796.90, stdev=1393.00, samples=20
   iops        : min= 9468, max=10752, avg=9949.15, stdev=348.23, samples=20
  lat (usec)   : 250=97.11%, 500=2.88%, 750=0.01%, 1000=0.01%
  cpu          : usr=5.61%, sys=4.00%, ctx=75738, majf=0, minf=36
  IO depths    : 1=0.0%, 2=100.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=0,99444,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=2

Run status group 0 (all jobs):
   READ: bw=1931MiB/s (2025MB/s), 1931MiB/s-1931MiB/s (2025MB/s-2025MB/s), io=18.9GiB (20.3GB), run=10001-10001msec

Run status group 1 (all jobs):
  WRITE: bw=38.8MiB/s (40.7MB/s), 38.8MiB/s-38.8MiB/s (40.7MB/s-40.7MB/s), io=388MiB (407MB), run=10001-10001msec

Disk stats (read/write):
    dm-0: ios=0/495392, sectors=0/3963136, merge=0/0, ticks=0/88744, in_queue=88744, util=31.20%, aggrios=0/148646, aggsectors=0/2260156, aggrmerge=0/133873, aggrticks=0/4714, aggrin_queue=4714, aggrutil=27.42%
  nvme0n1: ios=0/0, sectors=0/0, merge=0/0, ticks=0/0, in_queue=0, util=0.00%
  nvme1n1: ios=0/297292, sectors=0/4520312, merge=0/267747, ticks=0/9429, in_queue=9429, util=27.42%
```
