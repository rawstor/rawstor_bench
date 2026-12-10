[&lt; back](..)

# perftest--without-liburing-file-4k-2-1

2026-12-10 19:12:26

refs/heads/add/raw-logstore

[f5c4eb2](https://github.com/rawstor/librawstor/commit/f5c4eb2d6bf00d8ccfac70edb7dadee1ab106ea6)

rw = randread, bs = 4k, iodepth = 2, numjobs = 1

```

randread: (groupid=0, jobs=1): err= 0: pid=17669: Thu Dec 10 19:11:41 2026
  read: IOPS=344k, BW=1343MiB/s (1408MB/s)(13.1GiB/10001msec)
    slat (nsec): min=390, max=95909, avg=520.45, stdev=378.70
    clat (usec): min=2, max=187, avg= 5.07, stdev= 1.72
     lat (usec): min=3, max=188, avg= 5.59, stdev= 1.76
    clat percentiles (nsec):
     |  1.00th=[ 3248],  5.00th=[ 3440], 10.00th=[ 3632], 20.00th=[ 4192],
     | 30.00th=[ 4512], 40.00th=[ 4704], 50.00th=[ 4832], 60.00th=[ 4960],
     | 70.00th=[ 5088], 80.00th=[ 5344], 90.00th=[ 6944], 95.00th=[ 8096],
     | 99.00th=[ 9024], 99.50th=[13376], 99.90th=[20352], 99.95th=[25728],
     | 99.99th=[47360]
   bw (  MiB/s): min= 1242, max= 1384, per=100.00%, avg=1343.53, stdev=37.32, samples=20
   iops        : min=318100, max=354324, avg=343942.80, stdev=9553.28, samples=20
  lat (usec)   : 4=17.92%, 10=81.35%, 20=0.64%, 50=0.10%, 100=0.01%
  lat (usec)   : 250=0.01%
  cpu          : usr=53.64%, sys=46.34%, ctx=84, majf=0, minf=36
  IO depths    : 1=0.0%, 2=100.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=3437452,0,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=2
randwrite: (groupid=1, jobs=1): err= 0: pid=18071: Thu Dec 10 19:11:41 2026
  write: IOPS=3247, BW=12.7MiB/s (13.3MB/s)(127MiB/10001msec); 0 zone resets
    slat (nsec): min=591, max=28714, avg=2032.16, stdev=1256.00
    clat (usec): min=214, max=11529, avg=612.94, stdev=257.90
     lat (usec): min=217, max=11530, avg=614.97, stdev=257.70
    clat percentiles (usec):
     |  1.00th=[  247],  5.00th=[  289], 10.00th=[  396], 20.00th=[  519],
     | 30.00th=[  545], 40.00th=[  562], 50.00th=[  586], 60.00th=[  603],
     | 70.00th=[  635], 80.00th=[  693], 90.00th=[  840], 95.00th=[  930],
     | 99.00th=[ 1254], 99.50th=[ 1614], 99.90th=[ 2835], 99.95th=[ 4293],
     | 99.99th=[11469]
   bw (  KiB/s): min=12136, max=13680, per=100.00%, avg=12994.25, stdev=361.89, samples=20
   iops        : min= 3034, max= 3420, avg=3248.50, stdev=90.42, samples=20
  lat (usec)   : 250=1.34%, 500=13.49%, 750=69.54%, 1000=12.78%
  lat (msec)   : 2=2.60%, 4=0.18%, 10=0.05%, 20=0.02%
  cpu          : usr=2.30%, sys=11.63%, ctx=65422, majf=0, minf=36
  IO depths    : 1=0.0%, 2=100.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=0,32474,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=2

Run status group 0 (all jobs):
   READ: bw=1343MiB/s (1408MB/s), 1343MiB/s-1343MiB/s (1408MB/s-1408MB/s), io=13.1GiB (14.1GB), run=10001-10001msec

Run status group 1 (all jobs):
  WRITE: bw=12.7MiB/s (13.3MB/s), 12.7MiB/s-12.7MiB/s (13.3MB/s-13.3MB/s), io=127MiB (133MB), run=10001-10001msec

Disk stats (read/write):
  sda: ios=5732/83167, sectors=76368/1877904, merge=29/125690, ticks=1229/9842, in_queue=11074, util=41.32%
```
