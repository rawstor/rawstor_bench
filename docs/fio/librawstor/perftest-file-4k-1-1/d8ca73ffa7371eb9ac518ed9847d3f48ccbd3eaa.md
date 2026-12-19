[&lt; back](..)

# perftest-file-4k-1-1

2026-12-19 14:21:26

refs/heads/fix/quorum-recovery

[d8ca73f](https://github.com/rawstor/librawstor/commit/d8ca73ffa7371eb9ac518ed9847d3f48ccbd3eaa)

rw = randread, bs = 4k, iodepth = 1, numjobs = 1

```

randread: (groupid=0, jobs=1): err= 0: pid=16635: Sat Dec 19 14:19:33 2026
  read: IOPS=354k, BW=1383MiB/s (1450MB/s)(13.5GiB/10001msec)
    slat (nsec): min=390, max=43305, avg=473.82, stdev=214.59
    clat (nsec): min=1702, max=74472, avg=2141.37, stdev=449.49
     lat (nsec): min=2143, max=74942, avg=2615.19, stdev=502.93
    clat percentiles (nsec):
     |  1.00th=[ 1880],  5.00th=[ 1960], 10.00th=[ 1976], 20.00th=[ 2008],
     | 30.00th=[ 2040], 40.00th=[ 2096], 50.00th=[ 2128], 60.00th=[ 2128],
     | 70.00th=[ 2160], 80.00th=[ 2224], 90.00th=[ 2288], 95.00th=[ 2352],
     | 99.00th=[ 2576], 99.50th=[ 2800], 99.90th=[10176], 99.95th=[11200],
     | 99.99th=[15424]
   bw (  MiB/s): min= 1360, max= 1396, per=100.00%, avg=1383.68, stdev=11.72, samples=20
   iops        : min=348192, max=357609, avg=354223.25, stdev=3000.77, samples=20
  lat (usec)   : 2=16.07%, 4=83.68%, 10=0.12%, 20=0.13%, 50=0.01%
  lat (usec)   : 100=0.01%
  cpu          : usr=39.07%, sys=60.91%, ctx=65, majf=0, minf=36
  IO depths    : 1=100.0%, 2=0.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=3540459,0,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=1
randwrite: (groupid=1, jobs=1): err= 0: pid=16640: Sat Dec 19 14:19:33 2026
  write: IOPS=3441, BW=13.4MiB/s (14.1MB/s)(134MiB/10001msec); 0 zone resets
    slat (nsec): min=531, max=16806, avg=1145.15, stdev=592.44
    clat (usec): min=179, max=170193, avg=288.85, stdev=1014.75
     lat (usec): min=180, max=170194, avg=290.00, stdev=1014.75
    clat percentiles (usec):
     |  1.00th=[  198],  5.00th=[  206], 10.00th=[  212], 20.00th=[  225],
     | 30.00th=[  241], 40.00th=[  253], 50.00th=[  262], 60.00th=[  269],
     | 70.00th=[  277], 80.00th=[  289], 90.00th=[  310], 95.00th=[  351],
     | 99.00th=[  685], 99.50th=[  947], 99.90th=[ 5145], 99.95th=[ 8979],
     | 99.99th=[18482]
   bw (  KiB/s): min= 9048, max=15224, per=100.00%, avg=13773.05, stdev=1463.49, samples=20
   iops        : min= 2262, max= 3806, avg=3443.20, stdev=365.87, samples=20
  lat (usec)   : 250=36.84%, 500=61.36%, 750=0.97%, 1000=0.38%
  lat (msec)   : 2=0.20%, 4=0.13%, 10=0.10%, 20=0.03%, 50=0.01%
  lat (msec)   : 250=0.01%
  cpu          : usr=1.26%, sys=2.11%, ctx=34421, majf=0, minf=36
  IO depths    : 1=100.0%, 2=0.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=0,34419,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=1

Run status group 0 (all jobs):
   READ: bw=1383MiB/s (1450MB/s), 1383MiB/s-1383MiB/s (1450MB/s-1450MB/s), io=13.5GiB (14.5GB), run=10001-10001msec

Run status group 1 (all jobs):
  WRITE: bw=13.4MiB/s (14.1MB/s), 13.4MiB/s-13.4MiB/s (14.1MB/s-14.1MB/s), io=134MiB (141MB), run=10001-10001msec

Disk stats (read/write):
  nvme0n1: ios=2/85870, sectors=16/1932432, merge=0/129117, ticks=1/24336, in_queue=24338, util=38.91%
```
