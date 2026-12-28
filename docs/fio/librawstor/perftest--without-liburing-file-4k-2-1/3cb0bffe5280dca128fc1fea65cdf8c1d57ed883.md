[&lt; back](..)

# perftest--without-liburing-file-4k-2-1

2026-12-28 08:50:00

refs/heads/worktree-test-port-isolation

[3cb0bff](https://github.com/rawstor/librawstor/commit/3cb0bffe5280dca128fc1fea65cdf8c1d57ed883)

rw = randread, bs = 4k, iodepth = 2, numjobs = 1

```

randread: (groupid=0, jobs=1): err= 0: pid=18350: Mon Dec 28 08:44:27 2026
  read: IOPS=257k, BW=1005MiB/s (1054MB/s)(9.82GiB/10001msec)
    slat (nsec): min=1312, max=57536, avg=1617.48, stdev=413.81
    clat (nsec): min=4787, max=101302, avg=5958.20, stdev=841.24
     lat (nsec): min=6399, max=103065, avg=7575.68, stdev=948.33
    clat percentiles (nsec):
     |  1.00th=[ 5408],  5.00th=[ 5536], 10.00th=[ 5600], 20.00th=[ 5728],
     | 30.00th=[ 5792], 40.00th=[ 5856], 50.00th=[ 5856], 60.00th=[ 5920],
     | 70.00th=[ 5984], 80.00th=[ 6048], 90.00th=[ 6176], 95.00th=[ 6304],
     | 99.00th=[ 7584], 99.50th=[13760], 99.90th=[16064], 99.95th=[20096],
     | 99.99th=[24704]
   bw (  KiB/s): min=1018552, max=1044904, per=100.00%, avg=1030151.65, stdev=7185.61, samples=20
   iops        : min=254638, max=261226, avg=257537.85, stdev=1796.34, samples=20
  lat (usec)   : 10=99.35%, 20=0.60%, 50=0.05%, 100=0.01%, 250=0.01%
  cpu          : usr=40.08%, sys=59.90%, ctx=69, majf=0, minf=36
  IO depths    : 1=0.0%, 2=100.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=2573862,0,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=2
randwrite: (groupid=1, jobs=1): err= 0: pid=18381: Mon Dec 28 08:44:27 2026
  write: IOPS=2510, BW=9.81MiB/s (10.3MB/s)(98.6MiB/10052msec); 0 zone resets
    slat (nsec): min=1612, max=30866, avg=3402.23, stdev=1773.45
    clat (usec): min=194, max=260334, avg=794.07, stdev=3887.77
     lat (usec): min=196, max=260345, avg=797.47, stdev=3888.28
    clat percentiles (usec):
     |  1.00th=[   217],  5.00th=[   235], 10.00th=[   249], 20.00th=[   277],
     | 30.00th=[   293], 40.00th=[   310], 50.00th=[   326], 60.00th=[   347],
     | 70.00th=[   367], 80.00th=[   408], 90.00th=[   766], 95.00th=[  1893],
     | 99.00th=[ 10028], 99.50th=[ 17957], 99.90th=[ 45876], 99.95th=[ 67634],
     | 99.99th=[109577]
   bw (  KiB/s): min=  272, max=21792, per=100.00%, avg=10096.25, stdev=8414.58, samples=20
   iops        : min=   68, max= 5448, avg=2524.00, stdev=2103.66, samples=20
  lat (usec)   : 250=10.46%, 500=75.67%, 750=3.65%, 1000=2.35%
  lat (msec)   : 2=3.82%, 4=1.21%, 10=1.80%, 20=0.66%, 50=0.31%
  lat (msec)   : 100=0.05%, 250=0.02%, 500=0.01%
  cpu          : usr=2.45%, sys=1.77%, ctx=21848, majf=0, minf=38
  IO depths    : 1=0.0%, 2=100.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=0,25237,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=2

Run status group 0 (all jobs):
   READ: bw=1005MiB/s (1054MB/s), 1005MiB/s-1005MiB/s (1054MB/s-1054MB/s), io=9.82GiB (10.5GB), run=10001-10001msec

Run status group 1 (all jobs):
  WRITE: bw=9.81MiB/s (10.3MB/s), 9.81MiB/s-9.81MiB/s (10.3MB/s-10.3MB/s), io=98.6MiB (103MB), run=10052-10052msec

Disk stats (read/write):
  nvme0n1: ios=8/58330, sectors=432/1199536, merge=0/85840, ticks=2/20620, in_queue=20623, util=38.43%
```
