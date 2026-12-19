[&lt; back](..)

# perftest--without-liburing-file-4k-2-1

2026-12-19 14:21:26

refs/heads/fix/quorum-recovery

[d8ca73f](https://github.com/rawstor/librawstor/commit/d8ca73ffa7371eb9ac518ed9847d3f48ccbd3eaa)

rw = randread, bs = 4k, iodepth = 2, numjobs = 1

```

randread: (groupid=0, jobs=1): err= 0: pid=16605: Sat Dec 19 14:20:43 2026
  read: IOPS=278k, BW=1086MiB/s (1138MB/s)(10.6GiB/10001msec)
    slat (nsec): min=411, max=43155, avg=621.24, stdev=300.22
    clat (usec): min=3, max=127, avg= 6.32, stdev= 1.77
     lat (usec): min=3, max=127, avg= 6.94, stdev= 1.78
    clat percentiles (nsec):
     |  1.00th=[ 4016],  5.00th=[ 4320], 10.00th=[ 4576], 20.00th=[ 5344],
     | 30.00th=[ 5728], 40.00th=[ 5920], 50.00th=[ 6048], 60.00th=[ 6176],
     | 70.00th=[ 6304], 80.00th=[ 6560], 90.00th=[ 8768], 95.00th=[10176],
     | 99.00th=[10944], 99.50th=[14912], 99.90th=[20352], 99.95th=[22912],
     | 99.99th=[28800]
   bw (  MiB/s): min= 1057, max= 1104, per=100.00%, avg=1086.45, stdev=14.67, samples=20
   iops        : min=270720, max=282745, avg=278130.45, stdev=3755.06, samples=20
  lat (usec)   : 4=1.00%, 10=92.53%, 20=6.36%, 50=0.11%, 100=0.01%
  lat (usec)   : 250=0.01%
  cpu          : usr=47.45%, sys=52.53%, ctx=67, majf=0, minf=36
  IO depths    : 1=0.0%, 2=100.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=2779635,0,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=2
randwrite: (groupid=1, jobs=1): err= 0: pid=16606: Sat Dec 19 14:20:43 2026
  write: IOPS=3687, BW=14.4MiB/s (15.1MB/s)(144MiB/10001msec); 0 zone resets
    slat (nsec): min=521, max=42585, avg=1507.46, stdev=936.34
    clat (usec): min=190, max=16435, avg=540.20, stdev=379.90
     lat (usec): min=191, max=16437, avg=541.71, stdev=379.82
    clat percentiles (usec):
     |  1.00th=[  215],  5.00th=[  260], 10.00th=[  322], 20.00th=[  457],
     | 30.00th=[  478], 40.00th=[  494], 50.00th=[  515], 60.00th=[  529],
     | 70.00th=[  553], 80.00th=[  586], 90.00th=[  717], 95.00th=[  799],
     | 99.00th=[  996], 99.50th=[ 1434], 99.90th=[ 5932], 99.95th=[ 8717],
     | 99.99th=[16188]
   bw (  KiB/s): min=13803, max=15919, per=100.00%, avg=14755.60, stdev=590.49, samples=20
   iops        : min= 3450, max= 3979, avg=3688.75, stdev=147.64, samples=20
  lat (usec)   : 250=4.02%, 500=39.03%, 750=48.74%, 1000=7.23%
  lat (msec)   : 2=0.60%, 4=0.22%, 10=0.14%, 20=0.03%
  cpu          : usr=1.86%, sys=9.28%, ctx=74215, majf=0, minf=36
  IO depths    : 1=0.0%, 2=100.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=0,36874,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=2

Run status group 0 (all jobs):
   READ: bw=1086MiB/s (1138MB/s), 1086MiB/s-1086MiB/s (1138MB/s-1138MB/s), io=10.6GiB (11.4GB), run=10001-10001msec

Run status group 1 (all jobs):
  WRITE: bw=14.4MiB/s (15.1MB/s), 14.4MiB/s-14.4MiB/s (15.1MB/s-15.1MB/s), io=144MiB (151MB), run=10001-10001msec

Disk stats (read/write):
  nvme0n1: ios=1/93360, sectors=8/2079232, merge=0/140253, ticks=0/24995, in_queue=24997, util=39.74%
```
