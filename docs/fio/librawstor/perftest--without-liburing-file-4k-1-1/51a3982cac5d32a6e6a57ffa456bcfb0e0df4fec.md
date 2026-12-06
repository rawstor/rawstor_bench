[&lt; back](..)

# perftest--without-liburing-file-4k-1-1

2026-12-06 21:20:09

refs/heads/main

[51a3982](https://github.com/rawstor/librawstor/commit/51a3982cac5d32a6e6a57ffa456bcfb0e0df4fec)

rw = randread, bs = 4k, iodepth = 1, numjobs = 1

```

randread: (groupid=0, jobs=1): err= 0: pid=16994: Sun Dec  6 21:19:38 2026
  read: IOPS=460k, BW=1797MiB/s (1884MB/s)(17.5GiB/10001msec)
    slat (nsec): min=229, max=29768, avg=319.99, stdev=186.02
    clat (nsec): min=917, max=321529, avg=1685.12, stdev=502.73
     lat (nsec): min=1208, max=321798, avg=2005.11, stdev=552.11
    clat percentiles (nsec):
     |  1.00th=[ 1176],  5.00th=[ 1240], 10.00th=[ 1288], 20.00th=[ 1400],
     | 30.00th=[ 1624], 40.00th=[ 1704], 50.00th=[ 1736], 60.00th=[ 1768],
     | 70.00th=[ 1800], 80.00th=[ 1848], 90.00th=[ 1896], 95.00th=[ 1944],
     | 99.00th=[ 2064], 99.50th=[ 2256], 99.90th=[ 9792], 99.95th=[10688],
     | 99.99th=[15808]
   bw (  MiB/s): min= 1768, max= 1814, per=100.00%, avg=1797.77, stdev=11.80, samples=20
   iops        : min=452678, max=464400, avg=460230.45, stdev=3021.05, samples=20
  lat (nsec)   : 1000=0.01%
  lat (usec)   : 2=97.84%, 4=1.93%, 10=0.16%, 20=0.07%, 50=0.01%
  lat (usec)   : 100=0.01%, 500=0.01%
  cpu          : usr=56.14%, sys=43.84%, ctx=64, majf=0, minf=36
  IO depths    : 1=100.0%, 2=0.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=4600274,0,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=1
randwrite: (groupid=1, jobs=1): err= 0: pid=17000: Sun Dec  6 21:19:38 2026
  write: IOPS=2621, BW=10.2MiB/s (10.7MB/s)(102MiB/10001msec); 0 zone resets
    slat (nsec): min=857, max=33651, avg=2279.01, stdev=2997.30
    clat (usec): min=259, max=38917, avg=378.34, stdev=323.66
     lat (usec): min=260, max=38919, avg=380.62, stdev=323.68
    clat percentiles (usec):
     |  1.00th=[  285],  5.00th=[  302], 10.00th=[  310], 20.00th=[  330],
     | 30.00th=[  347], 40.00th=[  359], 50.00th=[  371], 60.00th=[  383],
     | 70.00th=[  396], 80.00th=[  412], 90.00th=[  441], 95.00th=[  465],
     | 99.00th=[  537], 99.50th=[  594], 99.90th=[  816], 99.95th=[  963],
     | 99.99th=[ 9634]
   bw (  KiB/s): min= 9824, max=11112, per=100.00%, avg=10488.80, stdev=309.75, samples=20
   iops        : min= 2456, max= 2778, avg=2622.15, stdev=77.48, samples=20
  lat (usec)   : 500=97.92%, 750=1.94%, 1000=0.09%
  lat (msec)   : 2=0.03%, 4=0.01%, 10=0.01%, 50=0.01%
  cpu          : usr=2.51%, sys=4.51%, ctx=52614, majf=0, minf=36
  IO depths    : 1=100.0%, 2=0.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=0,26214,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=1

Run status group 0 (all jobs):
   READ: bw=1797MiB/s (1884MB/s), 1797MiB/s-1797MiB/s (1884MB/s-1884MB/s), io=17.5GiB (18.8GB), run=10001-10001msec

Run status group 1 (all jobs):
  WRITE: bw=10.2MiB/s (10.7MB/s), 10.2MiB/s-10.2MiB/s (10.7MB/s-10.7MB/s), io=102MiB (107MB), run=10001-10001msec

Disk stats (read/write):
  nvme0n1: ios=1/67319, sectors=8/1546480, merge=0/101349, ticks=1/33855, in_queue=33856, util=42.11%
```
