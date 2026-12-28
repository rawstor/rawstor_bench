[&lt; back](..)

# perftest--without-liburing-file-4k-1-1

2026-12-28 23:33:37

refs/heads/perf/sendmsg-zc

[24ef7c6](https://github.com/rawstor/librawstor/commit/24ef7c6bbb6120d9fc35a15b9bc4e5ddef1ec7c7)

rw = randread, bs = 4k, iodepth = 1, numjobs = 1

```

randread: (groupid=0, jobs=1): err= 0: pid=18498: Mon Dec 28 23:29:55 2026
  read: IOPS=247k, BW=966MiB/s (1012MB/s)(9656MiB/10001msec)
    slat (nsec): min=1362, max=155495, avg=1557.46, stdev=389.54
    clat (nsec): min=1652, max=171199, avg=2280.09, stdev=523.97
     lat (nsec): min=3155, max=172962, avg=3837.56, stdev=663.77
    clat percentiles (nsec):
     |  1.00th=[ 1992],  5.00th=[ 2064], 10.00th=[ 2128], 20.00th=[ 2160],
     | 30.00th=[ 2192], 40.00th=[ 2224], 50.00th=[ 2256], 60.00th=[ 2288],
     | 70.00th=[ 2320], 80.00th=[ 2352], 90.00th=[ 2416], 95.00th=[ 2480],
     | 99.00th=[ 2896], 99.50th=[ 3184], 99.90th=[10432], 99.95th=[11328],
     | 99.99th=[16064]
   bw (  KiB/s): min=938248, max=1000536, per=100.00%, avg=989349.05, stdev=12860.44, samples=20
   iops        : min=234562, max=250136, avg=247337.45, stdev=3215.27, samples=20
  lat (usec)   : 2=1.10%, 4=98.60%, 10=0.14%, 20=0.15%, 50=0.01%
  lat (usec)   : 100=0.01%, 250=0.01%
  cpu          : usr=41.69%, sys=58.29%, ctx=72, majf=0, minf=36
  IO depths    : 1=100.0%, 2=0.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=2471995,0,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=1
randwrite: (groupid=1, jobs=1): err= 0: pid=18508: Mon Dec 28 23:29:55 2026
  write: IOPS=3050, BW=11.9MiB/s (12.5MB/s)(119MiB/10001msec); 0 zone resets
    slat (nsec): min=1842, max=101704, avg=2815.07, stdev=1398.03
    clat (usec): min=186, max=131320, avg=324.26, stdev=1119.07
     lat (usec): min=188, max=131323, avg=327.08, stdev=1119.11
    clat percentiles (usec):
     |  1.00th=[  202],  5.00th=[  210], 10.00th=[  219], 20.00th=[  235],
     | 30.00th=[  253], 40.00th=[  265], 50.00th=[  277], 60.00th=[  289],
     | 70.00th=[  297], 80.00th=[  314], 90.00th=[  338], 95.00th=[  375],
     | 99.00th=[  906], 99.50th=[ 1696], 99.90th=[ 8455], 99.95th=[15664],
     | 99.99th=[43254]
   bw (  KiB/s): min= 9466, max=14432, per=100.00%, avg=12207.40, stdev=1288.60, samples=20
   iops        : min= 2366, max= 3608, avg=3051.75, stdev=322.26, samples=20
  lat (usec)   : 250=28.33%, 500=68.92%, 750=1.40%, 1000=0.46%
  lat (msec)   : 2=0.47%, 4=0.21%, 10=0.12%, 20=0.05%, 50=0.03%
  lat (msec)   : 100=0.01%, 250=0.01%
  cpu          : usr=2.17%, sys=2.32%, ctx=30519, majf=0, minf=36
  IO depths    : 1=100.0%, 2=0.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=0,30510,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=1

Run status group 0 (all jobs):
   READ: bw=966MiB/s (1012MB/s), 966MiB/s-966MiB/s (1012MB/s-1012MB/s), io=9656MiB (10.1GB), run=10001-10001msec

Run status group 1 (all jobs):
  WRITE: bw=11.9MiB/s (12.5MB/s), 11.9MiB/s-11.9MiB/s (12.5MB/s-12.5MB/s), io=119MiB (125MB), run=10001-10001msec

Disk stats (read/write):
  nvme0n1: ios=19/77558, sectors=1080/1608360, merge=0/117247, ticks=59/10634, in_queue=10694, util=37.99%
```
