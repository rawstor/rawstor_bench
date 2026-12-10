[&lt; back](..)

# perftest--without-liburing-file-4k-2-1

2026-12-10 21:57:15

refs/heads/ref/nil-account-owner

[d653dda](https://github.com/rawstor/librawstor/commit/d653dda0ddade0d34a195eeeb8713a1cd5cfbe88)

rw = randread, bs = 4k, iodepth = 2, numjobs = 1

```

randread: (groupid=0, jobs=1): err= 0: pid=16660: Thu Dec 10 21:56:29 2026
  read: IOPS=507k, BW=1980MiB/s (2076MB/s)(19.3GiB/10001msec)
    slat (nsec): min=230, max=65929, avg=322.52, stdev=178.57
    clat (nsec): min=1813, max=97667, avg=3481.75, stdev=1003.07
     lat (nsec): min=2093, max=97997, avg=3804.27, stdev=1011.61
    clat percentiles (nsec):
     |  1.00th=[ 2160],  5.00th=[ 2352], 10.00th=[ 2512], 20.00th=[ 2928],
     | 30.00th=[ 3152], 40.00th=[ 3280], 50.00th=[ 3344], 60.00th=[ 3440],
     | 70.00th=[ 3536], 80.00th=[ 3664], 90.00th=[ 4832], 95.00th=[ 5600],
     | 99.00th=[ 5984], 99.50th=[ 6304], 99.90th=[12352], 99.95th=[13760],
     | 99.99th=[19584]
   bw (  MiB/s): min= 1954, max= 2048, per=100.00%, avg=1980.91, stdev=28.91, samples=20
   iops        : min=500452, max=524400, avg=507112.60, stdev=7402.14, samples=20
  lat (usec)   : 2=0.04%, 4=86.90%, 10=12.74%, 20=0.32%, 50=0.01%
  lat (usec)   : 100=0.01%
  cpu          : usr=49.64%, sys=50.34%, ctx=69, majf=0, minf=36
  IO depths    : 1=0.0%, 2=100.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=5068331,0,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=2
randwrite: (groupid=1, jobs=1): err= 0: pid=16663: Thu Dec 10 21:56:29 2026
  write: IOPS=3848, BW=15.0MiB/s (15.8MB/s)(150MiB/10001msec); 0 zone resets
    slat (nsec): min=340, max=17186, avg=643.30, stdev=421.74
    clat (usec): min=184, max=96387, avg=518.74, stdev=1076.87
     lat (usec): min=185, max=96387, avg=519.39, stdev=1076.86
    clat percentiles (usec):
     |  1.00th=[  215],  5.00th=[  253], 10.00th=[  285], 20.00th=[  449],
     | 30.00th=[  474], 40.00th=[  486], 50.00th=[  494], 60.00th=[  510],
     | 70.00th=[  529], 80.00th=[  545], 90.00th=[  701], 95.00th=[  758],
     | 99.00th=[  848], 99.50th=[  930], 99.90th=[ 1172], 99.95th=[ 1287],
     | 99.99th=[84411]
   bw (  KiB/s): min=12808, max=16096, per=100.00%, avg=15400.25, stdev=1023.98, samples=20
   iops        : min= 3202, max= 4024, avg=3850.00, stdev=255.98, samples=20
  lat (usec)   : 250=4.58%, 500=49.11%, 750=40.72%, 1000=5.36%
  lat (msec)   : 2=0.20%, 20=0.01%, 50=0.01%, 100=0.02%
  cpu          : usr=0.84%, sys=7.28%, ctx=77495, majf=0, minf=36
  IO depths    : 1=0.0%, 2=100.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=0,38486,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=2

Run status group 0 (all jobs):
   READ: bw=1980MiB/s (2076MB/s), 1980MiB/s-1980MiB/s (2076MB/s-2076MB/s), io=19.3GiB (20.8GB), run=10001-10001msec

Run status group 1 (all jobs):
  WRITE: bw=15.0MiB/s (15.8MB/s), 15.0MiB/s-15.0MiB/s (15.8MB/s-15.8MB/s), io=150MiB (158MB), run=10001-10001msec

Disk stats (read/write):
  nvme0n1: ios=2/97908, sectors=16/2162632, merge=0/147124, ticks=1/21194, in_queue=21196, util=41.26%
```
