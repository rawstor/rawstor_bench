[&lt; back](..)

# perftest--without-liburing-ost-4k-2-1

2026-12-19 14:21:26

refs/heads/fix/quorum-recovery

[d8ca73f](https://github.com/rawstor/librawstor/commit/d8ca73ffa7371eb9ac518ed9847d3f48ccbd3eaa)

rw = randread, bs = 4k, iodepth = 2, numjobs = 1

```

randread: (groupid=0, jobs=1): err= 0: pid=16664: Sat Dec 19 14:20:01 2026
  read: IOPS=38.4k, BW=150MiB/s (157MB/s)(1499MiB/10001msec)
    slat (nsec): min=561, max=1044.2k, avg=2142.57, stdev=1880.97
    clat (usec): min=30, max=1096, avg=49.63, stdev=10.85
     lat (usec): min=32, max=1157, avg=51.77, stdev=11.48
    clat percentiles (usec):
     |  1.00th=[   39],  5.00th=[   41], 10.00th=[   42], 20.00th=[   43],
     | 30.00th=[   44], 40.00th=[   45], 50.00th=[   46], 60.00th=[   48],
     | 70.00th=[   50], 80.00th=[   54], 90.00th=[   67], 95.00th=[   75],
     | 99.00th=[   88], 99.50th=[   92], 99.90th=[  106], 99.95th=[  116],
     | 99.99th=[  149]
   bw (  KiB/s): min=98344, max=167568, per=100.00%, avg=153615.85, stdev=19073.40, samples=20
   iops        : min=24586, max=41892, avg=38403.90, stdev=4768.36, samples=20
  lat (usec)   : 50=70.90%, 100=28.92%, 250=0.18%, 500=0.01%
  lat (msec)   : 2=0.01%
  cpu          : usr=30.41%, sys=40.31%, ctx=271692, majf=0, minf=36
  IO depths    : 1=0.0%, 2=100.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=383861,0,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=2
randwrite: (groupid=1, jobs=1): err= 0: pid=16666: Sat Dec 19 14:20:01 2026
  write: IOPS=3711, BW=14.5MiB/s (15.2MB/s)(145MiB/10001msec); 0 zone resets
    slat (nsec): min=761, max=93612, avg=6122.18, stdev=2536.01
    clat (usec): min=255, max=131176, avg=531.57, stdev=1445.53
     lat (usec): min=259, max=131183, avg=537.69, stdev=1445.52
    clat percentiles (usec):
     |  1.00th=[  289],  5.00th=[  314], 10.00th=[  330], 20.00th=[  355],
     | 30.00th=[  375], 40.00th=[  396], 50.00th=[  420], 60.00th=[  457],
     | 70.00th=[  537], 80.00th=[  611], 90.00th=[  676], 95.00th=[  750],
     | 99.00th=[ 1844], 99.50th=[ 2147], 99.90th=[10814], 99.95th=[19530],
     | 99.99th=[93848]
   bw (  KiB/s): min= 7000, max=17568, per=100.00%, avg=14851.30, stdev=2620.99, samples=20
   iops        : min= 1750, max= 4392, avg=3712.80, stdev=655.23, samples=20
  lat (usec)   : 500=66.37%, 750=28.55%, 1000=2.68%
  lat (msec)   : 2=1.76%, 4=0.39%, 10=0.14%, 20=0.06%, 50=0.04%
  lat (msec)   : 100=0.01%, 250=0.01%
  cpu          : usr=6.08%, sys=8.05%, ctx=31450, majf=0, minf=36
  IO depths    : 1=0.0%, 2=100.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=0,37114,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=2

Run status group 0 (all jobs):
   READ: bw=150MiB/s (157MB/s), 150MiB/s-150MiB/s (157MB/s-157MB/s), io=1499MiB (1572MB), run=10001-10001msec

Run status group 1 (all jobs):
  WRITE: bw=14.5MiB/s (15.2MB/s), 14.5MiB/s-14.5MiB/s (15.2MB/s-15.2MB/s), io=145MiB (152MB), run=10001-10001msec

Disk stats (read/write):
  nvme0n1: ios=1/76010, sectors=8/1781856, merge=0/119253, ticks=1/50389, in_queue=50390, util=42.20%
```
