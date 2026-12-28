[&lt; back](..)

# perftest--without-liburing-file-4k-1-1

2026-12-28 18:04:56

refs/heads/fix/test-mirror-dynamic-ports

[ab99cf1](https://github.com/rawstor/librawstor/commit/ab99cf175baa5da0cd3162e7e2ea28fef3775fdb)

rw = randread, bs = 4k, iodepth = 1, numjobs = 1

```

randread: (groupid=0, jobs=1): err= 0: pid=18372: Mon Dec 28 18:01:56 2026
  read: IOPS=249k, BW=974MiB/s (1021MB/s)(9740MiB/10001msec)
    slat (nsec): min=1302, max=209519, avg=1515.33, stdev=550.65
    clat (nsec): min=1642, max=196421, avg=2285.16, stdev=972.39
     lat (usec): min=3, max=212, avg= 3.80, stdev= 1.14
    clat percentiles (nsec):
     |  1.00th=[ 1944],  5.00th=[ 2040], 10.00th=[ 2064], 20.00th=[ 2128],
     | 30.00th=[ 2160], 40.00th=[ 2192], 50.00th=[ 2256], 60.00th=[ 2288],
     | 70.00th=[ 2320], 80.00th=[ 2352], 90.00th=[ 2448], 95.00th=[ 2512],
     | 99.00th=[ 2800], 99.50th=[ 3056], 99.90th=[10688], 99.95th=[14016],
     | 99.99th=[45312]
   bw (  KiB/s): min=947160, max=1018472, per=100.00%, avg=997871.85, stdev=14115.25, samples=20
   iops        : min=236790, max=254618, avg=249467.75, stdev=3528.79, samples=20
  lat (usec)   : 2=2.18%, 4=97.48%, 10=0.16%, 20=0.15%, 50=0.02%
  lat (usec)   : 100=0.01%, 250=0.01%
  cpu          : usr=41.14%, sys=58.84%, ctx=62, majf=0, minf=36
  IO depths    : 1=100.0%, 2=0.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=2493315,0,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=1
randwrite: (groupid=1, jobs=1): err= 0: pid=18381: Mon Dec 28 18:01:56 2026
  write: IOPS=1694, BW=6776KiB/s (6939kB/s)(66.4MiB/10032msec); 0 zone resets
    slat (nsec): min=1793, max=24025, avg=2843.41, stdev=1251.69
    clat (usec): min=190, max=203439, avg=586.71, stdev=3076.67
     lat (usec): min=193, max=203441, avg=589.55, stdev=3076.72
    clat percentiles (usec):
     |  1.00th=[   219],  5.00th=[   237], 10.00th=[   249], 20.00th=[   269],
     | 30.00th=[   281], 40.00th=[   289], 50.00th=[   302], 60.00th=[   310],
     | 70.00th=[   326], 80.00th=[   343], 90.00th=[   404], 95.00th=[   603],
     | 99.00th=[  7373], 99.50th=[ 16057], 99.90th=[ 40109], 99.95th=[ 55313],
     | 99.99th=[101188]
   bw (  KiB/s): min= 2536, max=12344, per=100.00%, avg=6800.20, stdev=2858.57, samples=20
   iops        : min=  634, max= 3086, avg=1700.00, stdev=714.66, samples=20
  lat (usec)   : 250=10.23%, 500=83.44%, 750=2.12%, 1000=0.78%
  lat (msec)   : 2=1.41%, 4=0.53%, 10=0.71%, 20=0.40%, 50=0.31%
  lat (msec)   : 100=0.06%, 250=0.01%
  cpu          : usr=1.11%, sys=1.29%, ctx=17008, majf=0, minf=38
  IO depths    : 1=100.0%, 2=0.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=0,16995,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=1

Run status group 0 (all jobs):
   READ: bw=974MiB/s (1021MB/s), 974MiB/s-974MiB/s (1021MB/s-1021MB/s), io=9740MiB (10.2GB), run=10001-10001msec

Run status group 1 (all jobs):
  WRITE: bw=6776KiB/s (6939kB/s), 6776KiB/s-6776KiB/s (6939kB/s-6939kB/s), io=66.4MiB (69.6MB), run=10032-10032msec

Disk stats (read/write):
  nvme0n1: ios=1/46267, sectors=8/978104, merge=0/69917, ticks=1/11771, in_queue=11774, util=42.57%
```
