[&lt; back](..)

# perftest-file-4k-2-1

2026-12-20 10:44:37

refs/heads/add/object-migrate

[bec7f9a](https://github.com/rawstor/librawstor/commit/bec7f9af39af1a1d1c0d5d182ba30eadfbc58aba)

rw = randread, bs = 4k, iodepth = 2, numjobs = 1

```

randread: (groupid=0, jobs=1): err= 0: pid=16702: Sun Dec 20 10:43:39 2026
  read: IOPS=394k, BW=1540MiB/s (1615MB/s)(15.0GiB/10001msec)
    slat (nsec): min=360, max=173222, avg=459.81, stdev=324.60
    clat (usec): min=3, max=213, avg= 4.42, stdev= 1.50
     lat (usec): min=3, max=214, avg= 4.88, stdev= 1.55
    clat percentiles (nsec):
     |  1.00th=[ 3888],  5.00th=[ 4016], 10.00th=[ 4128], 20.00th=[ 4192],
     | 30.00th=[ 4256], 40.00th=[ 4256], 50.00th=[ 4320], 60.00th=[ 4384],
     | 70.00th=[ 4448], 80.00th=[ 4512], 90.00th=[ 4576], 95.00th=[ 4704],
     | 99.00th=[ 5728], 99.50th=[11712], 99.90th=[17280], 99.95th=[25472],
     | 99.99th=[74240]
   bw (  MiB/s): min= 1440, max= 1562, per=100.00%, avg=1541.00, stdev=34.02, samples=20
   iops        : min=368856, max=399934, avg=394496.45, stdev=8708.66, samples=20
  lat (usec)   : 4=3.84%, 10=95.64%, 20=0.45%, 50=0.05%, 100=0.02%
  lat (usec)   : 250=0.01%
  cpu          : usr=38.21%, sys=61.77%, ctx=50, majf=0, minf=36
  IO depths    : 1=0.0%, 2=100.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=3942578,0,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=2
randwrite: (groupid=1, jobs=1): err= 0: pid=16709: Sun Dec 20 10:43:39 2026
  write: IOPS=3134, BW=12.2MiB/s (12.8MB/s)(123MiB/10019msec); 0 zone resets
    slat (nsec): min=460, max=45860, avg=1407.93, stdev=922.86
    clat (usec): min=180, max=424090, avg=635.86, stdev=6880.09
     lat (usec): min=181, max=424093, avg=637.27, stdev=6880.12
    clat percentiles (usec):
     |  1.00th=[   212],  5.00th=[   227], 10.00th=[   239], 20.00th=[   265],
     | 30.00th=[   277], 40.00th=[   293], 50.00th=[   310], 60.00th=[   330],
     | 70.00th=[   363], 80.00th=[   412], 90.00th=[   515], 95.00th=[   619],
     | 99.00th=[  2573], 99.50th=[  5735], 99.90th=[ 78119], 99.95th=[158335],
     | 99.99th=[396362]
   bw (  KiB/s): min= 1755, max=22256, per=100.00%, avg=12565.80, stdev=5702.02, samples=20
   iops        : min=  438, max= 5564, avg=3141.35, stdev=1425.58, samples=20
  lat (usec)   : 250=14.21%, 500=74.64%, 750=7.52%, 1000=0.82%
  lat (msec)   : 2=1.46%, 4=0.69%, 10=0.38%, 20=0.10%, 50=0.07%
  lat (msec)   : 100=0.06%, 250=0.06%, 500=0.02%
  cpu          : usr=1.68%, sys=2.13%, ctx=33177, majf=0, minf=36
  IO depths    : 1=0.0%, 2=100.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=0,31402,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=2

Run status group 0 (all jobs):
   READ: bw=1540MiB/s (1615MB/s), 1540MiB/s-1540MiB/s (1615MB/s-1615MB/s), io=15.0GiB (16.1GB), run=10001-10001msec

Run status group 1 (all jobs):
  WRITE: bw=12.2MiB/s (12.8MB/s), 12.2MiB/s-12.2MiB/s (12.8MB/s-12.8MB/s), io=123MiB (129MB), run=10019-10019msec

Disk stats (read/write):
  nvme0n1: ios=1/72764, sectors=8/1738720, merge=0/115818, ticks=1/44022, in_queue=44024, util=42.70%
```
