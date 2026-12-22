[&lt; back](..)

# perftest--without-liburing-file-4k-2-1

2026-12-22 20:49:01

refs/heads/main

[fc0b0f7](https://github.com/rawstor/librawstor/commit/fc0b0f722bdbff04d59630ff973e5ea265daacab)

rw = randread, bs = 4k, iodepth = 2, numjobs = 1

```

randread: (groupid=0, jobs=1): err= 0: pid=16742: Tue Dec 22 20:47:39 2026
  read: IOPS=269k, BW=1052MiB/s (1103MB/s)(10.3GiB/10001msec)
    slat (nsec): min=1302, max=47680, avg=1579.91, stdev=400.43
    clat (nsec): min=4687, max=185167, avg=5648.67, stdev=812.35
     lat (nsec): min=6310, max=186930, avg=7228.58, stdev=919.29
    clat percentiles (nsec):
     |  1.00th=[ 5216],  5.00th=[ 5344], 10.00th=[ 5344], 20.00th=[ 5408],
     | 30.00th=[ 5472], 40.00th=[ 5536], 50.00th=[ 5600], 60.00th=[ 5600],
     | 70.00th=[ 5664], 80.00th=[ 5728], 90.00th=[ 5792], 95.00th=[ 5920],
     | 99.00th=[ 7392], 99.50th=[13376], 99.90th=[16512], 99.95th=[18560],
     | 99.99th=[22400]
   bw (  MiB/s): min= 1036, max= 1057, per=100.00%, avg=1052.77, stdev= 5.40, samples=20
   iops        : min=265350, max=270634, avg=269510.05, stdev=1383.21, samples=20
  lat (usec)   : 10=99.39%, 20=0.58%, 50=0.03%, 100=0.01%, 250=0.01%
  cpu          : usr=40.41%, sys=59.57%, ctx=343, majf=0, minf=36
  IO depths    : 1=0.0%, 2=100.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=2693793,0,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=2
randwrite: (groupid=1, jobs=1): err= 0: pid=16749: Tue Dec 22 20:47:39 2026
  write: IOPS=5847, BW=22.8MiB/s (24.0MB/s)(228MiB/10001msec); 0 zone resets
    slat (nsec): min=1602, max=21111, avg=2972.62, stdev=1050.49
    clat (usec): min=203, max=19138, avg=338.26, stdev=426.65
     lat (usec): min=206, max=19141, avg=341.23, stdev=426.67
    clat percentiles (usec):
     |  1.00th=[  227],  5.00th=[  239], 10.00th=[  247], 20.00th=[  269],
     | 30.00th=[  289], 40.00th=[  302], 50.00th=[  310], 60.00th=[  330],
     | 70.00th=[  343], 80.00th=[  359], 90.00th=[  379], 95.00th=[  420],
     | 99.00th=[  611], 99.50th=[ 1614], 99.90th=[ 3752], 99.95th=[11994],
     | 99.99th=[18482]
   bw (  KiB/s): min=20088, max=25152, per=100.00%, avg=23399.85, stdev=1179.36, samples=20
   iops        : min= 5022, max= 6288, avg=5849.90, stdev=294.83, samples=20
  lat (usec)   : 250=12.16%, 500=86.32%, 750=0.66%, 1000=0.11%
  lat (msec)   : 2=0.37%, 4=0.28%, 10=0.04%, 20=0.05%
  cpu          : usr=4.18%, sys=4.57%, ctx=50765, majf=0, minf=36
  IO depths    : 1=0.0%, 2=100.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=0,58480,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=2

Run status group 0 (all jobs):
   READ: bw=1052MiB/s (1103MB/s), 1052MiB/s-1052MiB/s (1103MB/s-1103MB/s), io=10.3GiB (11.0GB), run=10001-10001msec

Run status group 1 (all jobs):
  WRITE: bw=22.8MiB/s (24.0MB/s), 22.8MiB/s-22.8MiB/s (24.0MB/s-24.0MB/s), io=228MiB (240MB), run=10001-10001msec

Disk stats (read/write):
  nvme0n1: ios=2/130607, sectors=16/2814704, merge=0/191065, ticks=2/33477, in_queue=33479, util=38.19%
```
