[&lt; back](..)

# perftest--without-liburing-ost-4k-1-1

2026-12-30 18:21:12

refs/heads/rawlogstore/06-space-accounting

[bb0cfee](https://github.com/rawstor/librawstor/commit/bb0cfeef7edf39b269c13ff52af53ccd017d694a)

rw = randread, bs = 4k, iodepth = 1, numjobs = 1

```

randread: (groupid=0, jobs=1): err= 0: pid=2581: Wed Dec 30 18:20:00 2026
  read: IOPS=9266, BW=36.2MiB/s (38.0MB/s)(362MiB/10001msec)
    slat (nsec): min=5711, max=39774, avg=7286.52, stdev=2153.68
    clat (usec): min=77, max=740, avg=99.16, stdev=14.99
     lat (usec): min=83, max=746, avg=106.45, stdev=15.63
    clat percentiles (usec):
     |  1.00th=[   80],  5.00th=[   83], 10.00th=[   84], 20.00th=[   85],
     | 30.00th=[   87], 40.00th=[   90], 50.00th=[   95], 60.00th=[  108],
     | 70.00th=[  111], 80.00th=[  113], 90.00th=[  117], 95.00th=[  125],
     | 99.00th=[  139], 99.50th=[  141], 99.90th=[  151], 99.95th=[  159],
     | 99.99th=[  178]
   bw (  KiB/s): min=33856, max=39664, per=100.00%, avg=37086.90, stdev=1292.63, samples=20
   iops        : min= 8464, max= 9916, avg=9271.55, stdev=323.13, samples=20
  lat (usec)   : 100=55.19%, 250=44.81%, 500=0.01%, 750=0.01%
  cpu          : usr=24.42%, sys=25.46%, ctx=92683, majf=0, minf=36
  IO depths    : 1=100.0%, 2=0.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=92679,0,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=1
randwrite: (groupid=1, jobs=1): err= 0: pid=2588: Wed Dec 30 18:20:00 2026
  write: IOPS=1872, BW=7491KiB/s (7671kB/s)(73.2MiB/10001msec); 0 zone resets
    slat (nsec): min=8826, max=57027, avg=11371.57, stdev=2576.93
    clat (usec): min=353, max=122427, avg=520.62, stdev=952.73
     lat (usec): min=363, max=122445, avg=531.99, stdev=952.79
    clat percentiles (usec):
     |  1.00th=[  375],  5.00th=[  396], 10.00th=[  408], 20.00th=[  429],
     | 30.00th=[  445], 40.00th=[  461], 50.00th=[  474], 60.00th=[  490],
     | 70.00th=[  510], 80.00th=[  537], 90.00th=[  578], 95.00th=[  644],
     | 99.00th=[ 1336], 99.50th=[ 2507], 99.90th=[ 5669], 99.95th=[ 6849],
     | 99.99th=[17171]
   bw (  KiB/s): min= 4784, max= 8048, per=100.00%, avg=7494.55, stdev=695.61, samples=20
   iops        : min= 1196, max= 2012, avg=1873.50, stdev=173.86, samples=20
  lat (usec)   : 500=65.11%, 750=32.46%, 1000=1.12%
  lat (msec)   : 2=0.66%, 4=0.48%, 10=0.16%, 20=0.01%, 250=0.01%
  cpu          : usr=6.49%, sys=5.65%, ctx=18735, majf=0, minf=36
  IO depths    : 1=100.0%, 2=0.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=0,18730,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=1

Run status group 0 (all jobs):
   READ: bw=36.2MiB/s (38.0MB/s), 36.2MiB/s-36.2MiB/s (38.0MB/s-38.0MB/s), io=362MiB (380MB), run=10001-10001msec

Run status group 1 (all jobs):
  WRITE: bw=7491KiB/s (7671kB/s), 7491KiB/s-7491KiB/s (7671kB/s-7671kB/s), io=73.2MiB (76.7MB), run=10001-10001msec

Disk stats (read/write):
  sda: ios=1/48148, sectors=8/1330552, merge=0/72762, ticks=0/9970, in_queue=10052, util=27.89%
```
