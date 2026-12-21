[&lt; back](..)

# perftest--without-liburing-file-4k-1-1

2026-12-21 11:56:08

refs/heads/rawlogstore/04c-subau-ec-fastpath

[e38fab9](https://github.com/rawstor/librawstor/commit/e38fab95c3bdbaff94ee56b5c6cb2174d7e4fd4c)

rw = randread, bs = 4k, iodepth = 1, numjobs = 1

```

randread: (groupid=0, jobs=1): err= 0: pid=17412: Mon Dec 21 11:55:09 2026
  read: IOPS=253k, BW=990MiB/s (1038MB/s)(9899MiB/10001msec)
    slat (nsec): min=1262, max=174953, avg=1471.19, stdev=618.75
    clat (nsec): min=1553, max=399982, avg=2264.12, stdev=1327.96
     lat (usec): min=2, max=401, avg= 3.74, stdev= 1.51
    clat percentiles (nsec):
     |  1.00th=[ 1880],  5.00th=[ 1992], 10.00th=[ 2040], 20.00th=[ 2096],
     | 30.00th=[ 2128], 40.00th=[ 2160], 50.00th=[ 2224], 60.00th=[ 2256],
     | 70.00th=[ 2288], 80.00th=[ 2320], 90.00th=[ 2384], 95.00th=[ 2448],
     | 99.00th=[ 2800], 99.50th=[ 3184], 99.90th=[12864], 99.95th=[22144],
     | 99.99th=[61696]
   bw (  KiB/s): min=958096, max=1032432, per=100.00%, avg=1014217.65, stdev=20423.70, samples=20
   iops        : min=239524, max=258108, avg=253554.40, stdev=5105.64, samples=20
  lat (usec)   : 2=5.44%, 4=94.18%, 10=0.14%, 20=0.19%, 50=0.04%
  lat (usec)   : 100=0.01%, 250=0.01%, 500=0.01%
  cpu          : usr=40.87%, sys=59.11%, ctx=66, majf=0, minf=36
  IO depths    : 1=100.0%, 2=0.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=2534111,0,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=1
randwrite: (groupid=1, jobs=1): err= 0: pid=17419: Mon Dec 21 11:55:09 2026
  write: IOPS=2296, BW=9188KiB/s (9408kB/s)(89.8MiB/10007msec); 0 zone resets
    slat (nsec): min=1823, max=109805, avg=2748.97, stdev=1209.77
    clat (usec): min=190, max=230150, avg=431.87, stdev=2460.82
     lat (usec): min=192, max=230152, avg=434.62, stdev=2460.84
    clat percentiles (usec):
     |  1.00th=[   212],  5.00th=[   227], 10.00th=[   239], 20.00th=[   260],
     | 30.00th=[   273], 40.00th=[   285], 50.00th=[   293], 60.00th=[   306],
     | 70.00th=[   318], 80.00th=[   334], 90.00th=[   371], 95.00th=[   429],
     | 99.00th=[  2245], 99.50th=[  6587], 99.90th=[ 25822], 99.95th=[ 33162],
     | 99.99th=[115868]
   bw (  KiB/s): min= 4136, max=13096, per=100.00%, avg=9197.10, stdev=2990.31, samples=20
   iops        : min= 1034, max= 3274, avg=2299.20, stdev=747.59, samples=20
  lat (usec)   : 250=14.92%, 500=81.52%, 750=1.38%, 1000=0.37%
  lat (msec)   : 2=0.70%, 4=0.38%, 10=0.37%, 20=0.23%, 50=0.09%
  lat (msec)   : 100=0.02%, 250=0.01%
  cpu          : usr=1.52%, sys=1.78%, ctx=22992, majf=0, minf=38
  IO depths    : 1=100.0%, 2=0.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=0,22986,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=1

Run status group 0 (all jobs):
   READ: bw=990MiB/s (1038MB/s), 990MiB/s-990MiB/s (1038MB/s-1038MB/s), io=9899MiB (10.4GB), run=10001-10001msec

Run status group 1 (all jobs):
  WRITE: bw=9188KiB/s (9408kB/s), 9188KiB/s-9188KiB/s (9408kB/s-9408kB/s), io=89.8MiB (94.1MB), run=10007-10007msec

Disk stats (read/write):
  nvme0n1: ios=2/51524, sectors=16/1271712, merge=0/77382, ticks=40/23846, in_queue=23887, util=43.34%
```
