[&lt; back](..)

# perftest--without-liburing-file-4k-2-1

2026-12-30 13:19:31

refs/heads/fix/quali-quorum-write-failure

[aa1f5e3](https://github.com/rawstor/librawstor/commit/aa1f5e3bd7c6764e73b4b3ebfd50c954fc68bfaf)

rw = randread, bs = 4k, iodepth = 2, numjobs = 1

```

randread: (groupid=0, jobs=1): err= 0: pid=3060: Wed Dec 30 13:18:38 2026
  read: IOPS=256k, BW=1000MiB/s (1049MB/s)(9.77GiB/10001msec)
    slat (nsec): min=1603, max=117881, avg=1725.70, stdev=543.33
    clat (usec): min=4, max=121, avg= 5.83, stdev= 1.06
     lat (usec): min=6, max=124, avg= 7.56, stdev= 1.23
    clat percentiles (nsec):
     |  1.00th=[ 5344],  5.00th=[ 5472], 10.00th=[ 5472], 20.00th=[ 5600],
     | 30.00th=[ 5600], 40.00th=[ 5664], 50.00th=[ 5728], 60.00th=[ 5792],
     | 70.00th=[ 5792], 80.00th=[ 5920], 90.00th=[ 5984], 95.00th=[ 6112],
     | 99.00th=[ 8896], 99.50th=[14656], 99.90th=[17792], 99.95th=[22656],
     | 99.99th=[30592]
   bw (  KiB/s): min=1011808, max=1033184, per=100.00%, avg=1024719.90, stdev=4695.99, samples=20
   iops        : min=252952, max=258296, avg=256179.90, stdev=1174.16, samples=20
  lat (usec)   : 10=99.28%, 20=0.65%, 50=0.07%, 100=0.01%, 250=0.01%
  cpu          : usr=50.74%, sys=49.24%, ctx=72, majf=0, minf=37
  IO depths    : 1=0.0%, 2=100.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=2560668,0,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=2
randwrite: (groupid=1, jobs=1): err= 0: pid=3067: Wed Dec 30 13:18:38 2026
  write: IOPS=4188, BW=16.4MiB/s (17.2MB/s)(164MiB/10001msec); 0 zone resets
    slat (nsec): min=1903, max=44934, avg=5042.96, stdev=1916.32
    clat (usec): min=239, max=8637, avg=471.01, stdev=358.95
     lat (usec): min=242, max=8644, avg=476.05, stdev=358.99
    clat percentiles (usec):
     |  1.00th=[  289],  5.00th=[  314], 10.00th=[  330], 20.00th=[  355],
     | 30.00th=[  379], 40.00th=[  400], 50.00th=[  420], 60.00th=[  441],
     | 70.00th=[  469], 80.00th=[  510], 90.00th=[  578], 95.00th=[  676],
     | 99.00th=[ 1319], 99.50th=[ 3425], 99.90th=[ 5735], 99.95th=[ 6521],
     | 99.99th=[ 7701]
   bw (  KiB/s): min=13496, max=18136, per=100.00%, avg=16760.05, stdev=1161.47, samples=20
   iops        : min= 3374, max= 4534, avg=4189.95, stdev=290.39, samples=20
  lat (usec)   : 250=0.01%, 500=78.44%, 750=18.17%, 1000=1.82%
  lat (msec)   : 2=0.83%, 4=0.37%, 10=0.36%
  cpu          : usr=5.98%, sys=4.42%, ctx=37183, majf=0, minf=37
  IO depths    : 1=0.0%, 2=100.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=0,41887,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=2

Run status group 0 (all jobs):
   READ: bw=1000MiB/s (1049MB/s), 1000MiB/s-1000MiB/s (1049MB/s-1049MB/s), io=9.77GiB (10.5GB), run=10001-10001msec

Run status group 1 (all jobs):
  WRITE: bw=16.4MiB/s (17.2MB/s), 16.4MiB/s-16.4MiB/s (17.2MB/s-17.2MB/s), io=164MiB (172MB), run=10001-10001msec

Disk stats (read/write):
  sda: ios=0/101624, sectors=0/2200464, merge=0/160985, ticks=0/16405, in_queue=16407, util=34.62%
```
