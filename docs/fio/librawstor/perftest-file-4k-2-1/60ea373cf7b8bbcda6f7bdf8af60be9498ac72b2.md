[&lt; back](..)

# perftest-file-4k-2-1

2026-12-15 14:39:24

refs/heads/rawlogstore/04a-store-core

[60ea373](https://github.com/rawstor/librawstor/commit/60ea373cf7b8bbcda6f7bdf8af60be9498ac72b2)

rw = randread, bs = 4k, iodepth = 2, numjobs = 1

```

randread: (groupid=0, jobs=1): err= 0: pid=17441: Tue Dec 15 14:38:26 2026
  read: IOPS=429k, BW=1677MiB/s (1759MB/s)(16.4GiB/10001msec)
    slat (nsec): min=270, max=158037, avg=370.74, stdev=256.27
    clat (nsec): min=3084, max=162524, avg=4101.34, stdev=932.80
     lat (nsec): min=3425, max=164236, avg=4472.09, stdev=975.75
    clat percentiles (nsec):
     |  1.00th=[ 3632],  5.00th=[ 3728], 10.00th=[ 3792], 20.00th=[ 3856],
     | 30.00th=[ 3920], 40.00th=[ 3984], 50.00th=[ 4016], 60.00th=[ 4080],
     | 70.00th=[ 4128], 80.00th=[ 4192], 90.00th=[ 4320], 95.00th=[ 4448],
     | 99.00th=[ 5472], 99.50th=[ 7392], 99.90th=[13760], 99.95th=[16768],
     | 99.99th=[35584]
   bw (  MiB/s): min= 1623, max= 1721, per=100.00%, avg=1678.46, stdev=30.57, samples=20
   iops        : min=415706, max=440608, avg=429684.90, stdev=7826.99, samples=20
  lat (usec)   : 4=45.52%, 10=54.04%, 20=0.42%, 50=0.02%, 100=0.01%
  lat (usec)   : 250=0.01%
  cpu          : usr=36.36%, sys=63.62%, ctx=55, majf=0, minf=36
  IO depths    : 1=0.0%, 2=100.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=4294709,0,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=2
randwrite: (groupid=1, jobs=1): err= 0: pid=17451: Tue Dec 15 14:38:26 2026
  write: IOPS=2600, BW=10.2MiB/s (10.7MB/s)(102MiB/10001msec); 0 zone resets
    slat (nsec): min=380, max=101953, avg=1385.47, stdev=1093.94
    clat (usec): min=210, max=198391, avg=766.89, stdev=4880.45
     lat (usec): min=211, max=198393, avg=768.27, stdev=4880.47
    clat percentiles (usec):
     |  1.00th=[   235],  5.00th=[   255], 10.00th=[   273], 20.00th=[   297],
     | 30.00th=[   318], 40.00th=[   338], 50.00th=[   363], 60.00th=[   392],
     | 70.00th=[   424], 80.00th=[   494], 90.00th=[   611], 95.00th=[   816],
     | 99.00th=[  7046], 99.50th=[ 19006], 99.90th=[ 83362], 99.95th=[112722],
     | 99.99th=[193987]
   bw (  KiB/s): min= 3576, max=18632, per=100.00%, avg=10408.20, stdev=3795.61, samples=20
   iops        : min=  894, max= 4658, avg=2601.95, stdev=948.88, samples=20
  lat (usec)   : 250=3.84%, 500=76.74%, 750=13.68%, 1000=1.71%
  lat (msec)   : 2=2.05%, 4=0.70%, 10=0.56%, 20=0.27%, 50=0.28%
  lat (msec)   : 100=0.12%, 250=0.06%
  cpu          : usr=1.26%, sys=1.88%, ctx=27266, majf=0, minf=36
  IO depths    : 1=0.0%, 2=100.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=0,26011,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=2

Run status group 0 (all jobs):
   READ: bw=1677MiB/s (1759MB/s), 1677MiB/s-1677MiB/s (1759MB/s-1759MB/s), io=16.4GiB (17.6GB), run=10001-10001msec

Run status group 1 (all jobs):
  WRITE: bw=10.2MiB/s (10.7MB/s), 10.2MiB/s-10.2MiB/s (10.7MB/s-10.7MB/s), io=102MiB (107MB), run=10001-10001msec

Disk stats (read/write):
  nvme0n1: ios=0/66831, sectors=0/1527440, merge=0/98958, ticks=0/31116, in_queue=31118, util=44.20%
```
