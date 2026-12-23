[&lt; back](..)

# perftest--without-liburing-ost-4k-1-1

2026-12-23 09:18:47

refs/heads/add/migrate-versions

[f281d0c](https://github.com/rawstor/librawstor/commit/f281d0c5bbabdb42ab457e606ceab32a4cdac28d)

rw = randread, bs = 4k, iodepth = 1, numjobs = 1

```

randread: (groupid=0, jobs=1): err= 0: pid=16924: Wed Dec 23 09:18:07 2026
  read: IOPS=23.2k, BW=90.8MiB/s (95.2MB/s)(908MiB/10001msec)
    slat (nsec): min=1407, max=33533, avg=1752.46, stdev=882.16
    clat (usec): min=17, max=423, avg=41.04, stdev=10.99
     lat (usec): min=19, max=424, avg=42.79, stdev=11.02
    clat percentiles (usec):
     |  1.00th=[   20],  5.00th=[   21], 10.00th=[   21], 20.00th=[   29],
     | 30.00th=[   44], 40.00th=[   44], 50.00th=[   45], 60.00th=[   45],
     | 70.00th=[   46], 80.00th=[   47], 90.00th=[   50], 95.00th=[   55],
     | 99.00th=[   64], 99.50th=[   69], 99.90th=[   75], 99.95th=[   82],
     | 99.99th=[  139]
   bw (  KiB/s): min=81616, max=115320, per=100.00%, avg=93016.90, stdev=10421.88, samples=20
   iops        : min=20404, max=28830, avg=23254.20, stdev=2605.47, samples=20
  lat (usec)   : 20=3.73%, 50=86.78%, 100=9.46%, 250=0.02%, 500=0.01%
  cpu          : usr=17.33%, sys=28.02%, ctx=232445, majf=0, minf=37
  IO depths    : 1=100.0%, 2=0.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=232439,0,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=1
randwrite: (groupid=1, jobs=1): err= 0: pid=16932: Wed Dec 23 09:18:07 2026
  write: IOPS=4099, BW=16.0MiB/s (16.8MB/s)(160MiB/10001msec); 0 zone resets
    slat (nsec): min=2192, max=32879, avg=3821.10, stdev=1889.64
    clat (usec): min=159, max=3359, avg=239.56, stdev=34.18
     lat (usec): min=163, max=3362, avg=243.38, stdev=34.08
    clat percentiles (usec):
     |  1.00th=[  186],  5.00th=[  194], 10.00th=[  202], 20.00th=[  215],
     | 30.00th=[  227], 40.00th=[  233], 50.00th=[  239], 60.00th=[  245],
     | 70.00th=[  253], 80.00th=[  262], 90.00th=[  273], 95.00th=[  285],
     | 99.00th=[  318], 99.50th=[  347], 99.90th=[  469], 99.95th=[  529],
     | 99.99th=[  832]
   bw (  KiB/s): min=15094, max=17768, per=100.00%, avg=16407.15, stdev=634.58, samples=20
   iops        : min= 3773, max= 4442, avg=4101.70, stdev=158.71, samples=20
  lat (usec)   : 250=66.61%, 500=33.31%, 750=0.06%, 1000=0.01%
  lat (msec)   : 4=0.01%
  cpu          : usr=4.93%, sys=4.79%, ctx=41006, majf=0, minf=37
  IO depths    : 1=100.0%, 2=0.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=0,41004,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=1

Run status group 0 (all jobs):
   READ: bw=90.8MiB/s (95.2MB/s), 90.8MiB/s-90.8MiB/s (95.2MB/s-95.2MB/s), io=908MiB (952MB), run=10001-10001msec

Run status group 1 (all jobs):
  WRITE: bw=16.0MiB/s (16.8MB/s), 16.0MiB/s-16.0MiB/s (16.8MB/s-16.8MB/s), io=160MiB (168MB), run=10001-10001msec

Disk stats (read/write):
    dm-0: ios=0/298117, sectors=0/2384936, merge=0/0, ticks=0/63294, in_queue=63294, util=23.29%, aggrios=0/92021, aggsectors=0/1415568, aggrmerge=0/84925, aggrticks=0/3134, aggrin_queue=3134, aggrutil=20.91%
  nvme0n1: ios=0/0, sectors=0/0, merge=0/0, ticks=0/0, in_queue=0, util=0.00%
  nvme1n1: ios=0/184042, sectors=0/2831136, merge=0/169850, ticks=0/6269, in_queue=6269, util=20.91%
```
