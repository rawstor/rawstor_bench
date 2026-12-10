[&lt; back](..)

# perftest--without-liburing-file-4k-1-1

2026-12-10 21:57:15

refs/heads/ref/nil-account-owner

[d653dda](https://github.com/rawstor/librawstor/commit/d653dda0ddade0d34a195eeeb8713a1cd5cfbe88)

rw = randread, bs = 4k, iodepth = 1, numjobs = 1

```

randread: (groupid=0, jobs=1): err= 0: pid=17012: Thu Dec 10 21:55:32 2026
  read: IOPS=300k, BW=1170MiB/s (1227MB/s)(11.4GiB/10001msec)
    slat (nsec): min=320, max=52700, avg=437.46, stdev=224.10
    clat (nsec): min=1852, max=82965, avg=2691.26, stdev=565.28
     lat (nsec): min=2213, max=83596, avg=3128.72, stdev=616.17
    clat percentiles (nsec):
     |  1.00th=[ 2192],  5.00th=[ 2320], 10.00th=[ 2384], 20.00th=[ 2480],
     | 30.00th=[ 2608], 40.00th=[ 2640], 50.00th=[ 2704], 60.00th=[ 2736],
     | 70.00th=[ 2768], 80.00th=[ 2800], 90.00th=[ 2864], 95.00th=[ 2928],
     | 99.00th=[ 3216], 99.50th=[ 3632], 99.90th=[11584], 99.95th=[12608],
     | 99.99th=[17280]
   bw (  MiB/s): min= 1149, max= 1181, per=100.00%, avg=1170.82, stdev= 6.72, samples=20
   iops        : min=294230, max=302472, avg=299729.75, stdev=1719.37, samples=20
  lat (usec)   : 2=0.06%, 4=99.58%, 10=0.09%, 20=0.27%, 50=0.01%
  lat (usec)   : 100=0.01%
  cpu          : usr=41.71%, sys=58.27%, ctx=60, majf=0, minf=36
  IO depths    : 1=100.0%, 2=0.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=2995525,0,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=1
randwrite: (groupid=1, jobs=1): err= 0: pid=17014: Thu Dec 10 21:55:32 2026
  write: IOPS=2741, BW=10.7MiB/s (11.2MB/s)(107MiB/10001msec); 0 zone resets
    slat (nsec): min=531, max=22764, avg=1315.48, stdev=754.27
    clat (usec): min=177, max=181207, avg=362.60, stdev=2064.24
     lat (usec): min=177, max=181211, avg=363.91, stdev=2064.25
    clat percentiles (usec):
     |  1.00th=[  192],  5.00th=[  202], 10.00th=[  208], 20.00th=[  225],
     | 30.00th=[  243], 40.00th=[  258], 50.00th=[  269], 60.00th=[  277],
     | 70.00th=[  285], 80.00th=[  302], 90.00th=[  322], 95.00th=[  355],
     | 99.00th=[ 1029], 99.50th=[ 2180], 99.90th=[26346], 99.95th=[47449],
     | 99.99th=[84411]
   bw (  KiB/s): min= 5408, max=14472, per=100.00%, avg=10972.35, stdev=2409.74, samples=20
   iops        : min= 1352, max= 3618, avg=2743.00, stdev=602.46, samples=20
  lat (usec)   : 250=34.60%, 500=63.51%, 750=0.62%, 1000=0.21%
  lat (msec)   : 2=0.53%, 4=0.14%, 10=0.14%, 20=0.12%, 50=0.08%
  lat (msec)   : 100=0.04%, 250=0.01%
  cpu          : usr=1.31%, sys=6.16%, ctx=55034, majf=0, minf=36
  IO depths    : 1=100.0%, 2=0.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=0,27422,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=1

Run status group 0 (all jobs):
   READ: bw=1170MiB/s (1227MB/s), 1170MiB/s-1170MiB/s (1227MB/s-1227MB/s), io=11.4GiB (12.3GB), run=10001-10001msec

Run status group 1 (all jobs):
  WRITE: bw=10.7MiB/s (11.2MB/s), 10.7MiB/s-10.7MiB/s (11.2MB/s-11.2MB/s), io=107MiB (112MB), run=10001-10001msec

Disk stats (read/write):
  nvme0n1: ios=1/68905, sectors=8/1585096, merge=0/103713, ticks=1/25008, in_queue=25009, util=43.88%
```
