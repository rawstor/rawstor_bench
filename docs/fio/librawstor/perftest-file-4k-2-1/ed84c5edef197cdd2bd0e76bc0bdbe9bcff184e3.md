[&lt; back](..)

# perftest-file-4k-2-1

2026-12-30 13:01:33

refs/heads/main

[ed84c5e](https://github.com/rawstor/librawstor/commit/ed84c5edef197cdd2bd0e76bc0bdbe9bcff184e3)

rw = randread, bs = 4k, iodepth = 2, numjobs = 1

```

randread: (groupid=0, jobs=1): err= 0: pid=2369: Wed Dec 30 13:00:36 2026
  read: IOPS=398k, BW=1553MiB/s (1628MB/s)(15.2GiB/10001msec)
    slat (nsec): min=380, max=105166, avg=471.08, stdev=218.25
    clat (nsec): min=3355, max=109363, avg=4370.94, stdev=669.73
     lat (nsec): min=3826, max=109794, avg=4842.01, stdev=710.08
    clat percentiles (nsec):
     |  1.00th=[ 3856],  5.00th=[ 4016], 10.00th=[ 4080], 20.00th=[ 4192],
     | 30.00th=[ 4192], 40.00th=[ 4256], 50.00th=[ 4320], 60.00th=[ 4384],
     | 70.00th=[ 4448], 80.00th=[ 4448], 90.00th=[ 4576], 95.00th=[ 4640],
     | 99.00th=[ 5536], 99.50th=[ 7200], 99.90th=[13376], 99.95th=[15424],
     | 99.99th=[19840]
   bw (  MiB/s): min= 1540, max= 1566, per=100.00%, avg=1553.98, stdev= 6.65, samples=20
   iops        : min=394396, max=400912, avg=397818.75, stdev=1702.14, samples=20
  lat (usec)   : 4=4.18%, 10=95.38%, 20=0.43%, 50=0.01%, 100=0.01%
  lat (usec)   : 250=0.01%
  cpu          : usr=39.79%, sys=60.19%, ctx=54, majf=0, minf=36
  IO depths    : 1=0.0%, 2=100.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=3976142,0,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=2
randwrite: (groupid=1, jobs=1): err= 0: pid=2373: Wed Dec 30 13:00:36 2026
  write: IOPS=3608, BW=14.1MiB/s (14.8MB/s)(141MiB/10001msec); 0 zone resets
    slat (nsec): min=511, max=19458, avg=1707.95, stdev=986.84
    clat (usec): min=190, max=160373, avg=551.67, stdev=2781.28
     lat (usec): min=191, max=160374, avg=553.38, stdev=2781.29
    clat percentiles (usec):
     |  1.00th=[   217],  5.00th=[   235], 10.00th=[   251], 20.00th=[   281],
     | 30.00th=[   302], 40.00th=[   318], 50.00th=[   343], 60.00th=[   367],
     | 70.00th=[   404], 80.00th=[   469], 90.00th=[   586], 95.00th=[   775],
     | 99.00th=[  3654], 99.50th=[ 10028], 99.90th=[ 20579], 99.95th=[ 32900],
     | 99.99th=[154141]
   bw (  KiB/s): min= 6565, max=18160, per=100.00%, avg=14440.70, stdev=3205.83, samples=20
   iops        : min= 1641, max= 4540, avg=3610.10, stdev=801.49, samples=20
  lat (usec)   : 250=9.47%, 500=73.65%, 750=11.58%, 1000=2.24%
  lat (msec)   : 2=1.69%, 4=0.45%, 10=0.40%, 20=0.39%, 50=0.07%
  lat (msec)   : 100=0.02%, 250=0.02%
  cpu          : usr=2.07%, sys=2.52%, ctx=37729, majf=0, minf=36
  IO depths    : 1=0.0%, 2=100.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=0,36090,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=2

Run status group 0 (all jobs):
   READ: bw=1553MiB/s (1628MB/s), 1553MiB/s-1553MiB/s (1628MB/s-1628MB/s), io=15.2GiB (16.3GB), run=10001-10001msec

Run status group 1 (all jobs):
  WRITE: bw=14.1MiB/s (14.8MB/s), 14.1MiB/s-14.1MiB/s (14.8MB/s-14.8MB/s), io=141MiB (148MB), run=10001-10001msec

Disk stats (read/write):
  nvme0n1: ios=0/85056, sectors=0/3105208, merge=0/121896, ticks=0/138158, in_queue=138161, util=48.49%
```
