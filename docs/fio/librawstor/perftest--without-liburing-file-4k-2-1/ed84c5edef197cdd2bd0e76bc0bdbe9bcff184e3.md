[&lt; back](..)

# perftest--without-liburing-file-4k-2-1

2026-12-30 13:01:33

refs/heads/main

[ed84c5e](https://github.com/rawstor/librawstor/commit/ed84c5edef197cdd2bd0e76bc0bdbe9bcff184e3)

rw = randread, bs = 4k, iodepth = 2, numjobs = 1

```

randread: (groupid=0, jobs=1): err= 0: pid=2363: Wed Dec 30 13:00:35 2026
  read: IOPS=433k, BW=1693MiB/s (1775MB/s)(16.5GiB/10001msec)
    slat (nsec): min=679, max=51402, avg=781.21, stdev=314.73
    clat (nsec): min=2843, max=96588, avg=3655.99, stdev=766.01
     lat (nsec): min=3606, max=97297, avg=4437.20, stdev=864.73
    clat percentiles (nsec):
     |  1.00th=[ 3280],  5.00th=[ 3376], 10.00th=[ 3408], 20.00th=[ 3472],
     | 30.00th=[ 3536], 40.00th=[ 3568], 50.00th=[ 3600], 60.00th=[ 3632],
     | 70.00th=[ 3664], 80.00th=[ 3728], 90.00th=[ 3792], 95.00th=[ 3888],
     | 99.00th=[ 4448], 99.50th=[ 7136], 99.90th=[14400], 99.95th=[19328],
     | 99.99th=[27008]
   bw (  MiB/s): min= 1686, max= 1701, per=100.00%, avg=1693.77, stdev= 3.46, samples=20
   iops        : min=431799, max=435552, avg=433604.80, stdev=886.45, samples=20
  lat (usec)   : 4=98.05%, 10=1.51%, 20=0.40%, 50=0.04%, 100=0.01%
  cpu          : usr=52.37%, sys=47.61%, ctx=81, majf=0, minf=37
  IO depths    : 1=0.0%, 2=100.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=4333894,0,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=2
randwrite: (groupid=1, jobs=1): err= 0: pid=2370: Wed Dec 30 13:00:35 2026
  write: IOPS=3110, BW=12.1MiB/s (12.7MB/s)(122MiB/10001msec); 0 zone resets
    slat (nsec): min=868, max=41434, avg=3302.59, stdev=3004.13
    clat (usec): min=258, max=151426, avg=638.82, stdev=3682.79
     lat (usec): min=261, max=151433, avg=642.12, stdev=3682.99
    clat percentiles (usec):
     |  1.00th=[   314],  5.00th=[   338], 10.00th=[   359], 20.00th=[   388],
     | 30.00th=[   416], 40.00th=[   445], 50.00th=[   474], 60.00th=[   498],
     | 70.00th=[   519], 80.00th=[   545], 90.00th=[   594], 95.00th=[   644],
     | 99.00th=[   799], 99.50th=[   947], 99.90th=[ 52691], 99.95th=[116917],
     | 99.99th=[137364]
   bw (  KiB/s): min=   80, max=16096, per=100.00%, avg=12445.25, stdev=5341.34, samples=20
   iops        : min=   20, max= 4024, avg=3111.25, stdev=1335.30, samples=20
  lat (usec)   : 500=61.69%, 750=36.88%, 1000=0.99%
  lat (msec)   : 2=0.08%, 4=0.01%, 10=0.01%, 20=0.05%, 50=0.19%
  lat (msec)   : 100=0.05%, 250=0.06%
  cpu          : usr=3.48%, sys=2.22%, ctx=27056, majf=0, minf=39
  IO depths    : 1=0.0%, 2=100.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=0,31104,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=2

Run status group 0 (all jobs):
   READ: bw=1693MiB/s (1775MB/s), 1693MiB/s-1693MiB/s (1775MB/s-1775MB/s), io=16.5GiB (17.8GB), run=10001-10001msec

Run status group 1 (all jobs):
  WRITE: bw=12.1MiB/s (12.7MB/s), 12.1MiB/s-12.1MiB/s (12.7MB/s-12.7MB/s), io=122MiB (127MB), run=10001-10001msec

Disk stats (read/write):
  nvme0n1: ios=0/76738, sectors=0/2929704, merge=0/108815, ticks=0/164640, in_queue=164677, util=43.14%
```
