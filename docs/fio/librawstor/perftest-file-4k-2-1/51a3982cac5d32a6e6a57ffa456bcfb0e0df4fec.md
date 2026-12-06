[&lt; back](..)

# perftest-file-4k-2-1

2026-12-06 21:20:09

refs/heads/main

[51a3982](https://github.com/rawstor/librawstor/commit/51a3982cac5d32a6e6a57ffa456bcfb0e0df4fec)

rw = randread, bs = 4k, iodepth = 2, numjobs = 1

```

randread: (groupid=0, jobs=1): err= 0: pid=17113: Sun Dec  6 21:19:37 2026
  read: IOPS=703k, BW=2747MiB/s (2881MB/s)(26.8GiB/10001msec)
    slat (nsec): min=191, max=119803, avg=263.40, stdev=300.89
    clat (nsec): min=1636, max=125401, avg=2440.34, stdev=1025.18
     lat (nsec): min=1844, max=127254, avg=2703.74, stdev=1087.68
    clat percentiles (nsec):
     |  1.00th=[ 2040],  5.00th=[ 2128], 10.00th=[ 2192], 20.00th=[ 2256],
     | 30.00th=[ 2288], 40.00th=[ 2320], 50.00th=[ 2384], 60.00th=[ 2416],
     | 70.00th=[ 2448], 80.00th=[ 2512], 90.00th=[ 2576], 95.00th=[ 2672],
     | 99.00th=[ 3088], 99.50th=[ 4128], 99.90th=[21888], 99.95th=[23424],
     | 99.99th=[24448]
   bw (  MiB/s): min= 2677, max= 2781, per=100.00%, avg=2749.10, stdev=24.75, samples=20
   iops        : min=685370, max=712076, avg=703768.55, stdev=6337.26, samples=20
  lat (usec)   : 2=0.45%, 4=99.03%, 10=0.21%, 20=0.11%, 50=0.19%
  lat (usec)   : 100=0.01%, 250=0.01%
  cpu          : usr=43.76%, sys=56.22%, ctx=50, majf=0, minf=36
  IO depths    : 1=0.0%, 2=100.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=7033464,0,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=2
randwrite: (groupid=1, jobs=1): err= 0: pid=17119: Sun Dec  6 21:19:37 2026
  write: IOPS=9487, BW=37.1MiB/s (38.9MB/s)(371MiB/10001msec); 0 zone resets
    slat (nsec): min=422, max=30008, avg=1251.66, stdev=1088.14
    clat (usec): min=110, max=2607, avg=209.04, stdev=67.44
     lat (usec): min=111, max=2608, avg=210.29, stdev=67.45
    clat percentiles (usec):
     |  1.00th=[  151],  5.00th=[  159], 10.00th=[  163], 20.00th=[  169],
     | 30.00th=[  174], 40.00th=[  178], 50.00th=[  182], 60.00th=[  190],
     | 70.00th=[  204], 80.00th=[  235], 90.00th=[  318], 95.00th=[  343],
     | 99.00th=[  429], 99.50th=[  523], 99.90th=[  701], 99.95th=[  734],
     | 99.99th=[  881]
   bw (  KiB/s): min=36577, max=39374, per=100.00%, avg=37970.15, stdev=695.25, samples=20
   iops        : min= 9144, max= 9843, avg=9492.50, stdev=173.79, samples=20
  lat (usec)   : 250=82.20%, 500=17.23%, 750=0.53%, 1000=0.03%
  lat (msec)   : 2=0.01%, 4=0.01%
  cpu          : usr=4.13%, sys=2.69%, ctx=93043, majf=0, minf=36
  IO depths    : 1=0.0%, 2=100.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=0,94882,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=2

Run status group 0 (all jobs):
   READ: bw=2747MiB/s (2881MB/s), 2747MiB/s-2747MiB/s (2881MB/s-2881MB/s), io=26.8GiB (28.8GB), run=10001-10001msec

Run status group 1 (all jobs):
  WRITE: bw=37.1MiB/s (38.9MB/s), 37.1MiB/s-37.1MiB/s (38.9MB/s-38.9MB/s), io=371MiB (389MB), run=10001-10001msec

Disk stats (read/write):
    dm-0: ios=0/502957, sectors=0/4023656, merge=0/0, ticks=0/78659, in_queue=78659, util=35.06%, aggrios=0/156304, aggsectors=0/2330700, aggrmerge=0/135033, aggrticks=0/5962, aggrin_queue=5962, aggrutil=30.92%
  nvme0n1: ios=0/0, sectors=0/0, merge=0/0, ticks=0/0, in_queue=0, util=0.00%
  nvme1n1: ios=0/312609, sectors=0/4661400, merge=0/270066, ticks=0/11924, in_queue=11924, util=30.92%
```
