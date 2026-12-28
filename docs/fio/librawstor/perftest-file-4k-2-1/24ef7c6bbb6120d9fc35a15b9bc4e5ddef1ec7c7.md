[&lt; back](..)

# perftest-file-4k-2-1

2026-12-28 23:33:37

refs/heads/perf/sendmsg-zc

[24ef7c6](https://github.com/rawstor/librawstor/commit/24ef7c6bbb6120d9fc35a15b9bc4e5ddef1ec7c7)

rw = randread, bs = 4k, iodepth = 2, numjobs = 1

```

randread: (groupid=0, jobs=1): err= 0: pid=18967: Mon Dec 28 23:28:53 2026
  read: IOPS=501k, BW=1957MiB/s (2052MB/s)(19.1GiB/10001msec)
    slat (nsec): min=300, max=139501, avg=379.93, stdev=259.73
    clat (nsec): min=2634, max=166692, avg=3466.84, stdev=983.17
     lat (usec): min=3, max=167, avg= 3.85, stdev= 1.02
    clat percentiles (nsec):
     |  1.00th=[ 2960],  5.00th=[ 3088], 10.00th=[ 3152], 20.00th=[ 3248],
     | 30.00th=[ 3312], 40.00th=[ 3344], 50.00th=[ 3408], 60.00th=[ 3440],
     | 70.00th=[ 3504], 80.00th=[ 3568], 90.00th=[ 3696], 95.00th=[ 3792],
     | 99.00th=[ 4640], 99.50th=[ 5984], 99.90th=[11712], 99.95th=[17280],
     | 99.99th=[44800]
   bw (  MiB/s): min= 1834, max= 2048, per=100.00%, avg=1957.94, stdev=53.54, samples=20
   iops        : min=469579, max=524364, avg=501233.40, stdev=13707.33, samples=20
  lat (usec)   : 4=98.11%, 10=1.50%, 20=0.35%, 50=0.02%, 100=0.01%
  lat (usec)   : 250=0.01%
  cpu          : usr=39.58%, sys=60.40%, ctx=65, majf=0, minf=36
  IO depths    : 1=0.0%, 2=100.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=5009848,0,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=2
randwrite: (groupid=1, jobs=1): err= 0: pid=18975: Mon Dec 28 23:28:53 2026
  write: IOPS=5331, BW=20.8MiB/s (21.8MB/s)(208MiB/10001msec); 0 zone resets
    slat (nsec): min=370, max=84899, avg=805.66, stdev=711.00
    clat (usec): min=206, max=58514, avg=373.96, stdev=387.05
     lat (usec): min=206, max=58515, avg=374.77, stdev=387.08
    clat percentiles (usec):
     |  1.00th=[  231],  5.00th=[  245], 10.00th=[  258], 20.00th=[  277],
     | 30.00th=[  293], 40.00th=[  314], 50.00th=[  343], 60.00th=[  367],
     | 70.00th=[  392], 80.00th=[  433], 90.00th=[  529], 95.00th=[  594],
     | 99.00th=[  873], 99.50th=[ 1123], 99.90th=[ 1893], 99.95th=[ 2212],
     | 99.99th=[ 4047]
   bw (  KiB/s): min=18576, max=22837, per=100.00%, avg=21337.65, stdev=1323.33, samples=20
   iops        : min= 4644, max= 5709, avg=5334.35, stdev=330.85, samples=20
  lat (usec)   : 250=7.21%, 500=79.96%, 750=11.36%, 1000=0.79%
  lat (msec)   : 2=0.59%, 4=0.08%, 10=0.01%, 100=0.01%
  cpu          : usr=1.25%, sys=3.55%, ctx=58416, majf=0, minf=36
  IO depths    : 1=0.0%, 2=100.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=0,53320,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=2

Run status group 0 (all jobs):
   READ: bw=1957MiB/s (2052MB/s), 1957MiB/s-1957MiB/s (2052MB/s-2052MB/s), io=19.1GiB (20.5GB), run=10001-10001msec

Run status group 1 (all jobs):
  WRITE: bw=20.8MiB/s (21.8MB/s), 20.8MiB/s-20.8MiB/s (21.8MB/s-21.8MB/s), io=208MiB (218MB), run=10001-10001msec

Disk stats (read/write):
  nvme0n1: ios=2/122804, sectors=16/2476096, merge=0/181056, ticks=0/15913, in_queue=15915, util=38.21%
```
