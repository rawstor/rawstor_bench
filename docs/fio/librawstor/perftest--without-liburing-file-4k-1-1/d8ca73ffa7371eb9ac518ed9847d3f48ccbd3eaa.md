[&lt; back](..)

# perftest--without-liburing-file-4k-1-1

2026-12-19 14:21:26

refs/heads/fix/quorum-recovery

[d8ca73f](https://github.com/rawstor/librawstor/commit/d8ca73ffa7371eb9ac518ed9847d3f48ccbd3eaa)

rw = randread, bs = 4k, iodepth = 1, numjobs = 1

```

randread: (groupid=0, jobs=1): err= 0: pid=16604: Sat Dec 19 14:19:47 2026
  read: IOPS=290k, BW=1133MiB/s (1188MB/s)(11.1GiB/10001msec)
    slat (nsec): min=410, max=49413, avg=550.78, stdev=239.80
    clat (nsec): min=1873, max=98825, avg=2682.58, stdev=547.02
     lat (nsec): min=2353, max=99376, avg=3233.37, stdev=608.04
    clat percentiles (nsec):
     |  1.00th=[ 2192],  5.00th=[ 2288], 10.00th=[ 2352], 20.00th=[ 2480],
     | 30.00th=[ 2576], 40.00th=[ 2640], 50.00th=[ 2672], 60.00th=[ 2704],
     | 70.00th=[ 2768], 80.00th=[ 2800], 90.00th=[ 2896], 95.00th=[ 2960],
     | 99.00th=[ 3376], 99.50th=[ 3696], 99.90th=[11072], 99.95th=[12096],
     | 99.99th=[16192]
   bw (  MiB/s): min= 1115, max= 1152, per=100.00%, avg=1133.43, stdev= 8.51, samples=20
   iops        : min=285577, max=295072, avg=290158.10, stdev=2179.70, samples=20
  lat (usec)   : 2=0.04%, 4=99.60%, 10=0.10%, 20=0.25%, 50=0.01%
  lat (usec)   : 100=0.01%
  cpu          : usr=48.13%, sys=51.85%, ctx=67, majf=0, minf=36
  IO depths    : 1=100.0%, 2=0.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=2900130,0,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=1
randwrite: (groupid=1, jobs=1): err= 0: pid=16606: Sat Dec 19 14:19:47 2026
  write: IOPS=1766, BW=7067KiB/s (7236kB/s)(69.8MiB/10116msec); 0 zone resets
    slat (nsec): min=601, max=22934, avg=1395.09, stdev=805.13
    clat (usec): min=191, max=217484, avg=563.89, stdev=4673.50
     lat (usec): min=192, max=217485, avg=565.29, stdev=4673.54
    clat percentiles (usec):
     |  1.00th=[   210],  5.00th=[   223], 10.00th=[   233], 20.00th=[   253],
     | 30.00th=[   269], 40.00th=[   281], 50.00th=[   289], 60.00th=[   297],
     | 70.00th=[   310], 80.00th=[   326], 90.00th=[   363], 95.00th=[   433],
     | 99.00th=[  2073], 99.50th=[  8848], 99.90th=[ 73925], 99.95th=[108528],
     | 99.99th=[212861]
   bw (  KiB/s): min= 2296, max=11775, per=100.00%, avg=7151.40, stdev=2895.40, samples=20
   iops        : min=  574, max= 2943, avg=1787.80, stdev=723.81, samples=20
  lat (usec)   : 250=18.28%, 500=77.95%, 750=1.55%, 1000=0.57%
  lat (msec)   : 2=0.64%, 4=0.31%, 10=0.24%, 20=0.11%, 50=0.19%
  lat (msec)   : 100=0.11%, 250=0.05%
  cpu          : usr=0.92%, sys=3.78%, ctx=35831, majf=0, minf=36
  IO depths    : 1=100.0%, 2=0.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=0,17872,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=1

Run status group 0 (all jobs):
   READ: bw=1133MiB/s (1188MB/s), 1133MiB/s-1133MiB/s (1188MB/s-1188MB/s), io=11.1GiB (11.9GB), run=10001-10001msec

Run status group 1 (all jobs):
  WRITE: bw=7067KiB/s (7236kB/s), 7067KiB/s-7067KiB/s (7236kB/s-7236kB/s), io=69.8MiB (73.2MB), run=10116-10116msec

Disk stats (read/write):
  nvme0n1: ios=1/46234, sectors=8/1138776, merge=0/69468, ticks=0/28207, in_queue=28207, util=45.22%
```
