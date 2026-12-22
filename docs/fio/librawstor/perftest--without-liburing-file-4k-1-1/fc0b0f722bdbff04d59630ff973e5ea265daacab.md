[&lt; back](..)

# perftest--without-liburing-file-4k-1-1

2026-12-22 20:49:01

refs/heads/main

[fc0b0f7](https://github.com/rawstor/librawstor/commit/fc0b0f722bdbff04d59630ff973e5ea265daacab)

rw = randread, bs = 4k, iodepth = 1, numjobs = 1

```

randread: (groupid=0, jobs=1): err= 0: pid=16745: Tue Dec 22 20:47:43 2026
  read: IOPS=255k, BW=997MiB/s (1045MB/s)(9970MiB/10001msec)
    slat (nsec): min=1312, max=61603, avg=1487.65, stdev=373.38
    clat (nsec): min=1722, max=50737, avg=2216.14, stdev=464.71
     lat (nsec): min=3164, max=65188, avg=3703.80, stdev=601.75
    clat percentiles (nsec):
     |  1.00th=[ 1976],  5.00th=[ 2008], 10.00th=[ 2040], 20.00th=[ 2096],
     | 30.00th=[ 2128], 40.00th=[ 2160], 50.00th=[ 2192], 60.00th=[ 2224],
     | 70.00th=[ 2256], 80.00th=[ 2288], 90.00th=[ 2352], 95.00th=[ 2416],
     | 99.00th=[ 2608], 99.50th=[ 2832], 99.90th=[10432], 99.95th=[11200],
     | 99.99th=[16320]
   bw (  KiB/s): min=1006276, max=1031544, per=100.00%, avg=1021516.40, stdev=6007.26, samples=20
   iops        : min=251569, max=257886, avg=255379.10, stdev=1501.62, samples=20
  lat (usec)   : 2=3.53%, 4=96.20%, 10=0.09%, 20=0.17%, 50=0.01%
  lat (usec)   : 100=0.01%
  cpu          : usr=41.25%, sys=58.73%, ctx=57, majf=0, minf=36
  IO depths    : 1=100.0%, 2=0.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=2552334,0,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=1
randwrite: (groupid=1, jobs=1): err= 0: pid=16753: Tue Dec 22 20:47:43 2026
  write: IOPS=3020, BW=11.8MiB/s (12.4MB/s)(118MiB/10001msec); 0 zone resets
    slat (nsec): min=1693, max=20381, avg=2590.29, stdev=846.86
    clat (usec): min=190, max=27572, avg=327.80, stdev=682.07
     lat (usec): min=192, max=27575, avg=330.39, stdev=682.09
    clat percentiles (usec):
     |  1.00th=[  208],  5.00th=[  221], 10.00th=[  227], 20.00th=[  243],
     | 30.00th=[  260], 40.00th=[  269], 50.00th=[  277], 60.00th=[  285],
     | 70.00th=[  297], 80.00th=[  310], 90.00th=[  338], 95.00th=[  383],
     | 99.00th=[ 1037], 99.50th=[ 1778], 99.90th=[14615], 99.95th=[15533],
     | 99.99th=[23200]
   bw (  KiB/s): min=10752, max=13600, per=100.00%, avg=12085.85, stdev=854.11, samples=20
   iops        : min= 2688, max= 3400, avg=3021.35, stdev=213.56, samples=20
  lat (usec)   : 250=24.38%, 500=73.16%, 750=1.01%, 1000=0.40%
  lat (msec)   : 2=0.60%, 4=0.11%, 10=0.20%, 20=0.12%, 50=0.02%
  cpu          : usr=1.56%, sys=2.65%, ctx=30207, majf=0, minf=38
  IO depths    : 1=100.0%, 2=0.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=0,30204,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=1

Run status group 0 (all jobs):
   READ: bw=997MiB/s (1045MB/s), 997MiB/s-997MiB/s (1045MB/s-1045MB/s), io=9970MiB (10.5GB), run=10001-10001msec

Run status group 1 (all jobs):
  WRITE: bw=11.8MiB/s (12.4MB/s), 11.8MiB/s-11.8MiB/s (12.4MB/s-12.4MB/s), io=118MiB (124MB), run=10001-10001msec

Disk stats (read/write):
  nvme0n1: ios=1/76122, sectors=8/1761696, merge=0/114395, ticks=0/26035, in_queue=26036, util=39.36%
```
