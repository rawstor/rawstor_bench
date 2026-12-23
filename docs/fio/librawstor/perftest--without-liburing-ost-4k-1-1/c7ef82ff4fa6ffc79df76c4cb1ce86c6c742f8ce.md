[&lt; back](..)

# perftest--without-liburing-ost-4k-1-1

2026-12-23 12:19:43

refs/heads/fix/resync-across-close

[c7ef82f](https://github.com/rawstor/librawstor/commit/c7ef82ff4fa6ffc79df76c4cb1ce86c6c742f8ce)

rw = randread, bs = 4k, iodepth = 1, numjobs = 1

```

randread: (groupid=0, jobs=1): err= 0: pid=16883: Wed Dec 23 12:15:31 2026
  read: IOPS=15.0k, BW=58.8MiB/s (61.6MB/s)(588MiB/10001msec)
    slat (nsec): min=3064, max=48531, avg=4090.39, stdev=1340.97
    clat (usec): min=48, max=355, avg=61.72, stdev=11.06
     lat (usec): min=51, max=358, avg=65.81, stdev=11.92
    clat percentiles (usec):
     |  1.00th=[   51],  5.00th=[   52], 10.00th=[   52], 20.00th=[   53],
     | 30.00th=[   54], 40.00th=[   55], 50.00th=[   57], 60.00th=[   60],
     | 70.00th=[   69], 80.00th=[   73], 90.00th=[   77], 95.00th=[   82],
     | 99.00th=[   96], 99.50th=[  101], 99.90th=[  112], 99.95th=[  120],
     | 99.99th=[  139]
   bw (  KiB/s): min=53696, max=66044, per=100.00%, avg=60231.80, stdev=3708.96, samples=20
   iops        : min=13424, max=16511, avg=15057.90, stdev=927.19, samples=20
  lat (usec)   : 50=0.61%, 100=98.85%, 250=0.54%, 500=0.01%
  cpu          : usr=18.61%, sys=28.67%, ctx=150511, majf=0, minf=36
  IO depths    : 1=100.0%, 2=0.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=150502,0,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=1
randwrite: (groupid=1, jobs=1): err= 0: pid=16892: Wed Dec 23 12:15:31 2026
  write: IOPS=2410, BW=9644KiB/s (9875kB/s)(94.2MiB/10001msec); 0 zone resets
    slat (nsec): min=4887, max=32187, avg=8506.42, stdev=2009.70
    clat (usec): min=286, max=26000, avg=404.76, stdev=380.04
     lat (usec): min=292, max=26013, avg=413.27, stdev=380.09
    clat percentiles (usec):
     |  1.00th=[  306],  5.00th=[  318], 10.00th=[  326], 20.00th=[  347],
     | 30.00th=[  363], 40.00th=[  379], 50.00th=[  388], 60.00th=[  400],
     | 70.00th=[  408], 80.00th=[  420], 90.00th=[  441], 95.00th=[  461],
     | 99.00th=[  693], 99.50th=[  979], 99.90th=[ 4948], 99.95th=[ 8586],
     | 99.99th=[16909]
   bw (  KiB/s): min= 8808, max=10228, per=100.00%, avg=9648.70, stdev=451.67, samples=20
   iops        : min= 2202, max= 2557, avg=2412.10, stdev=112.98, samples=20
  lat (usec)   : 500=97.67%, 750=1.50%, 1000=0.35%
  lat (msec)   : 2=0.24%, 4=0.08%, 10=0.12%, 20=0.02%, 50=0.01%
  cpu          : usr=5.40%, sys=6.23%, ctx=24116, majf=0, minf=36
  IO depths    : 1=100.0%, 2=0.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=0,24112,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=1

Run status group 0 (all jobs):
   READ: bw=58.8MiB/s (61.6MB/s), 58.8MiB/s-58.8MiB/s (61.6MB/s-61.6MB/s), io=588MiB (616MB), run=10001-10001msec

Run status group 1 (all jobs):
  WRITE: bw=9644KiB/s (9875kB/s), 9644KiB/s-9644KiB/s (9875kB/s-9875kB/s), io=94.2MiB (98.8MB), run=10001-10001msec

Disk stats (read/write):
  nvme0n1: ios=1/62190, sectors=8/1486040, merge=0/93463, ticks=1/28256, in_queue=28257, util=28.76%
```
