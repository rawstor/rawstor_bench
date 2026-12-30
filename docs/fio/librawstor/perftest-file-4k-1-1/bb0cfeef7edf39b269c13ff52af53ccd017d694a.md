[&lt; back](..)

# perftest-file-4k-1-1

2026-12-30 18:21:12

refs/heads/rawlogstore/06-space-accounting

[bb0cfee](https://github.com/rawstor/librawstor/commit/bb0cfeef7edf39b269c13ff52af53ccd017d694a)

rw = randread, bs = 4k, iodepth = 1, numjobs = 1

```

randread: (groupid=0, jobs=1): err= 0: pid=2629: Wed Dec 30 18:17:23 2026
  read: IOPS=400k, BW=1561MiB/s (1637MB/s)(15.2GiB/10001msec)
    slat (nsec): min=574, max=68300, avg=637.55, stdev=265.12
    clat (nsec): min=1193, max=63649, avg=1624.51, stdev=496.00
     lat (nsec): min=1804, max=71030, avg=2262.06, stdev=571.55
    clat percentiles (nsec):
     |  1.00th=[ 1368],  5.00th=[ 1416], 10.00th=[ 1448], 20.00th=[ 1480],
     | 30.00th=[ 1496], 40.00th=[ 1528], 50.00th=[ 1560], 60.00th=[ 1592],
     | 70.00th=[ 1640], 80.00th=[ 1704], 90.00th=[ 1832], 95.00th=[ 1912],
     | 99.00th=[ 2192], 99.50th=[ 2832], 99.90th=[10176], 99.95th=[10944],
     | 99.99th=[15296]
   bw (  MiB/s): min= 1545, max= 1580, per=100.00%, avg=1562.35, stdev= 8.46, samples=20
   iops        : min=395528, max=404552, avg=399960.25, stdev=2165.22, samples=20
  lat (usec)   : 2=97.37%, 4=2.22%, 10=0.27%, 20=0.13%, 50=0.01%
  lat (usec)   : 100=0.01%
  cpu          : usr=53.46%, sys=46.52%, ctx=57, majf=0, minf=36
  IO depths    : 1=100.0%, 2=0.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=3997609,0,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=1
randwrite: (groupid=1, jobs=1): err= 0: pid=2639: Wed Dec 30 18:17:23 2026
  write: IOPS=3658, BW=14.3MiB/s (15.0MB/s)(143MiB/10001msec); 0 zone resets
    slat (nsec): min=1085, max=25613, avg=1730.22, stdev=847.72
    clat (usec): min=181, max=1500, avg=270.88, stdev=56.50
     lat (usec): min=182, max=1504, avg=272.61, stdev=56.55
    clat percentiles (usec):
     |  1.00th=[  200],  5.00th=[  210], 10.00th=[  217], 20.00th=[  227],
     | 30.00th=[  241], 40.00th=[  255], 50.00th=[  265], 60.00th=[  277],
     | 70.00th=[  285], 80.00th=[  297], 90.00th=[  326], 95.00th=[  359],
     | 99.00th=[  474], 99.50th=[  553], 99.90th=[  783], 99.95th=[  865],
     | 99.99th=[ 1172]
   bw (  KiB/s): min=14108, max=15160, per=100.00%, avg=14638.55, stdev=315.80, samples=20
   iops        : min= 3527, max= 3790, avg=3659.60, stdev=78.94, samples=20
  lat (usec)   : 250=35.45%, 500=63.77%, 750=0.66%, 1000=0.10%
  lat (msec)   : 2=0.02%
  cpu          : usr=2.54%, sys=2.09%, ctx=36620, majf=0, minf=36
  IO depths    : 1=100.0%, 2=0.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=0,36584,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=1

Run status group 0 (all jobs):
   READ: bw=1561MiB/s (1637MB/s), 1561MiB/s-1561MiB/s (1637MB/s-1637MB/s), io=15.2GiB (16.4GB), run=10001-10001msec

Run status group 1 (all jobs):
  WRITE: bw=14.3MiB/s (15.0MB/s), 14.3MiB/s-14.3MiB/s (15.0MB/s-15.0MB/s), io=143MiB (150MB), run=10001-10001msec

Disk stats (read/write):
  sda: ios=4/93127, sectors=80/2153128, merge=0/140674, ticks=1/8776, in_queue=8777, util=32.24%
```
