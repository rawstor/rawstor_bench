[&lt; back](..)

# perftest--without-liburing-ost-4k-1-1

2026-12-30 13:19:31

refs/heads/fix/quali-quorum-write-failure

[aa1f5e3](https://github.com/rawstor/librawstor/commit/aa1f5e3bd7c6764e73b4b3ebfd50c954fc68bfaf)

rw = randread, bs = 4k, iodepth = 1, numjobs = 1

```

randread: (groupid=0, jobs=1): err= 0: pid=2365: Wed Dec 30 13:18:36 2026
  read: IOPS=23.7k, BW=92.6MiB/s (97.1MB/s)(927MiB/10001msec)
    slat (nsec): min=1963, max=148201, avg=2179.97, stdev=872.05
    clat (usec): min=31, max=1603, avg=39.76, stdev=10.43
     lat (usec): min=34, max=1605, avg=41.94, stdev=10.57
    clat percentiles (usec):
     |  1.00th=[   36],  5.00th=[   36], 10.00th=[   36], 20.00th=[   37],
     | 30.00th=[   37], 40.00th=[   38], 50.00th=[   39], 60.00th=[   40],
     | 70.00th=[   41], 80.00th=[   42], 90.00th=[   44], 95.00th=[   48],
     | 99.00th=[   58], 99.50th=[   62], 99.90th=[  182], 99.95th=[  262],
     | 99.99th=[  416]
   bw (  KiB/s): min=82517, max=99552, per=100.00%, avg=94920.45, stdev=3873.67, samples=20
   iops        : min=20629, max=24888, avg=23730.00, stdev=968.41, samples=20
  lat (usec)   : 50=96.31%, 100=3.50%, 250=0.13%, 500=0.05%, 750=0.01%
  lat (usec)   : 1000=0.01%
  lat (msec)   : 2=0.01%
  cpu          : usr=15.34%, sys=32.40%, ctx=237208, majf=0, minf=36
  IO depths    : 1=100.0%, 2=0.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=237203,0,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=1
randwrite: (groupid=1, jobs=1): err= 0: pid=2377: Wed Dec 30 13:18:36 2026
  write: IOPS=2472, BW=9890KiB/s (10.1MB/s)(96.6MiB/10001msec); 0 zone resets
    slat (nsec): min=2513, max=81481, avg=3464.10, stdev=1242.48
    clat (usec): min=251, max=22097, avg=400.57, stdev=861.66
     lat (usec): min=254, max=22100, avg=404.03, stdev=861.69
    clat percentiles (usec):
     |  1.00th=[  277],  5.00th=[  293], 10.00th=[  302], 20.00th=[  318],
     | 30.00th=[  330], 40.00th=[  343], 50.00th=[  351], 60.00th=[  359],
     | 70.00th=[  371], 80.00th=[  379], 90.00th=[  400], 95.00th=[  416],
     | 99.00th=[  515], 99.50th=[  668], 99.90th=[17171], 99.95th=[19268],
     | 99.99th=[20317]
   bw (  KiB/s): min= 9466, max=10488, per=100.00%, avg=9893.85, stdev=282.05, samples=20
   iops        : min= 2366, max= 2622, avg=2473.40, stdev=70.59, samples=20
  lat (usec)   : 500=98.88%, 750=0.69%, 1000=0.03%
  lat (msec)   : 2=0.05%, 4=0.02%, 10=0.04%, 20=0.28%, 50=0.02%
  cpu          : usr=2.22%, sys=3.66%, ctx=24732, majf=0, minf=36
  IO depths    : 1=100.0%, 2=0.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=0,24727,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=1

Run status group 0 (all jobs):
   READ: bw=92.6MiB/s (97.1MB/s), 92.6MiB/s-92.6MiB/s (97.1MB/s-97.1MB/s), io=927MiB (972MB), run=10001-10001msec

Run status group 1 (all jobs):
  WRITE: bw=9890KiB/s (10.1MB/s), 9890KiB/s-9890KiB/s (10.1MB/s-10.1MB/s), io=96.6MiB (101MB), run=10001-10001msec

Disk stats (read/write):
  nvme0n1: ios=12/65810, sectors=96/2797232, merge=0/94889, ticks=3/44252, in_queue=44258, util=39.89%
```
