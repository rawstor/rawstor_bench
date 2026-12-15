[&lt; back](..)

# perftest--without-liburing-file-4k-2-1

2026-12-15 14:39:24

refs/heads/rawlogstore/04a-store-core

[60ea373](https://github.com/rawstor/librawstor/commit/60ea373cf7b8bbcda6f7bdf8af60be9498ac72b2)

rw = randread, bs = 4k, iodepth = 2, numjobs = 1

```

randread: (groupid=0, jobs=1): err= 0: pid=17048: Tue Dec 15 14:38:20 2026
  read: IOPS=359k, BW=1401MiB/s (1469MB/s)(13.7GiB/10001msec)
    slat (nsec): min=290, max=43319, avg=412.67, stdev=208.78
    clat (nsec): min=2744, max=90574, avg=4978.22, stdev=1361.26
     lat (nsec): min=3114, max=90904, avg=5390.89, stdev=1367.57
    clat percentiles (nsec):
     |  1.00th=[ 3120],  5.00th=[ 3376], 10.00th=[ 3632], 20.00th=[ 4192],
     | 30.00th=[ 4512], 40.00th=[ 4704], 50.00th=[ 4768], 60.00th=[ 4896],
     | 70.00th=[ 5024], 80.00th=[ 5216], 90.00th=[ 6880], 95.00th=[ 7968],
     | 99.00th=[ 8512], 99.50th=[11584], 99.90th=[16064], 99.95th=[17792],
     | 99.99th=[22656]
   bw (  MiB/s): min= 1389, max= 1410, per=100.00%, avg=1401.99, stdev= 5.92, samples=20
   iops        : min=355746, max=361134, avg=358909.85, stdev=1516.70, samples=20
  lat (usec)   : 4=17.80%, 10=81.63%, 20=0.54%, 50=0.02%, 100=0.01%
  cpu          : usr=43.60%, sys=56.38%, ctx=62, majf=0, minf=36
  IO depths    : 1=0.0%, 2=100.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=3587297,0,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=2
randwrite: (groupid=1, jobs=1): err= 0: pid=17051: Tue Dec 15 14:38:20 2026
  write: IOPS=1860, BW=7441KiB/s (7620kB/s)(72.7MiB/10001msec); 0 zone resets
    slat (nsec): min=380, max=15674, avg=1183.88, stdev=782.54
    clat (usec): min=179, max=222838, avg=1081.50, stdev=6942.58
     lat (usec): min=180, max=222839, avg=1082.69, stdev=6942.61
    clat percentiles (usec):
     |  1.00th=[   217],  5.00th=[   269], 10.00th=[   383], 20.00th=[   469],
     | 30.00th=[   498], 40.00th=[   523], 50.00th=[   545], 60.00th=[   570],
     | 70.00th=[   603], 80.00th=[   693], 90.00th=[   865], 95.00th=[  1172],
     | 99.00th=[  9241], 99.50th=[ 22152], 99.90th=[135267], 99.95th=[179307],
     | 99.99th=[223347]
   bw (  KiB/s): min=  760, max=12304, per=100.00%, avg=7444.40, stdev=3691.89, samples=20
   iops        : min=  190, max= 3076, avg=1861.00, stdev=922.94, samples=20
  lat (usec)   : 250=3.04%, 500=28.26%, 750=52.47%, 1000=9.68%
  lat (msec)   : 2=4.22%, 4=0.88%, 10=0.49%, 20=0.41%, 50=0.30%
  lat (msec)   : 100=0.10%, 250=0.15%
  cpu          : usr=0.73%, sys=4.00%, ctx=37294, majf=0, minf=36
  IO depths    : 1=0.0%, 2=100.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=0,18604,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=2

Run status group 0 (all jobs):
   READ: bw=1401MiB/s (1469MB/s), 1401MiB/s-1401MiB/s (1469MB/s-1469MB/s), io=13.7GiB (14.7GB), run=10001-10001msec

Run status group 1 (all jobs):
  WRITE: bw=7441KiB/s (7620kB/s), 7441KiB/s-7441KiB/s (7620kB/s-7620kB/s), io=72.7MiB (76.2MB), run=10001-10001msec

Disk stats (read/write):
  nvme0n1: ios=1/48299, sectors=8/1163400, merge=0/72681, ticks=2/31349, in_queue=31351, util=45.72%
```
