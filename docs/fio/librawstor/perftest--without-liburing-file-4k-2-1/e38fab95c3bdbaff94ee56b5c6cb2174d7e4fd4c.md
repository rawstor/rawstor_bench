[&lt; back](..)

# perftest--without-liburing-file-4k-2-1

2026-12-21 11:56:08

refs/heads/rawlogstore/04c-subau-ec-fastpath

[e38fab9](https://github.com/rawstor/librawstor/commit/e38fab95c3bdbaff94ee56b5c6cb2174d7e4fd4c)

rw = randread, bs = 4k, iodepth = 2, numjobs = 1

```

randread: (groupid=0, jobs=1): err= 0: pid=16868: Mon Dec 21 11:54:06 2026
  read: IOPS=266k, BW=1039MiB/s (1090MB/s)(10.2GiB/10001msec)
    slat (nsec): min=1312, max=54061, avg=1572.46, stdev=389.31
    clat (nsec): min=3045, max=115904, avg=5750.78, stdev=808.38
     lat (nsec): min=4527, max=117517, avg=7323.23, stdev=906.28
    clat percentiles (nsec):
     |  1.00th=[ 5216],  5.00th=[ 5344], 10.00th=[ 5408], 20.00th=[ 5536],
     | 30.00th=[ 5600], 40.00th=[ 5600], 50.00th=[ 5664], 60.00th=[ 5728],
     | 70.00th=[ 5792], 80.00th=[ 5856], 90.00th=[ 5920], 95.00th=[ 6048],
     | 99.00th=[ 7456], 99.50th=[13504], 99.90th=[15808], 99.95th=[18304],
     | 99.99th=[22912]
   bw (  MiB/s): min= 1014, max= 1050, per=100.00%, avg=1039.99, stdev= 7.67, samples=20
   iops        : min=259692, max=268839, avg=266236.25, stdev=1963.11, samples=20
  lat (usec)   : 4=0.01%, 10=99.34%, 20=0.63%, 50=0.02%, 100=0.01%
  lat (usec)   : 250=0.01%
  cpu          : usr=39.18%, sys=60.79%, ctx=65, majf=0, minf=36
  IO depths    : 1=0.0%, 2=100.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=2661077,0,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=2
randwrite: (groupid=1, jobs=1): err= 0: pid=16876: Mon Dec 21 11:54:06 2026
  write: IOPS=4172, BW=16.3MiB/s (17.1MB/s)(163MiB/10013msec); 0 zone resets
    slat (nsec): min=1592, max=30406, avg=3122.01, stdev=1127.73
    clat (usec): min=196, max=208295, avg=475.75, stdev=3736.21
     lat (usec): min=198, max=208300, avg=478.87, stdev=3736.22
    clat percentiles (usec):
     |  1.00th=[   223],  5.00th=[   237], 10.00th=[   249], 20.00th=[   273],
     | 30.00th=[   289], 40.00th=[   302], 50.00th=[   318], 60.00th=[   334],
     | 70.00th=[   351], 80.00th=[   371], 90.00th=[   408], 95.00th=[   478],
     | 99.00th=[  1467], 99.50th=[  3195], 99.90th=[ 26608], 99.95th=[ 99091],
     | 99.99th=[179307]
   bw (  KiB/s): min= 4560, max=24641, per=100.00%, avg=16719.60, stdev=5407.59, samples=20
   iops        : min= 1140, max= 6160, avg=4179.85, stdev=1351.91, samples=20
  lat (usec)   : 250=10.73%, 500=85.07%, 750=1.91%, 1000=0.60%
  lat (msec)   : 2=1.01%, 4=0.24%, 10=0.22%, 20=0.11%, 50=0.04%
  lat (msec)   : 100=0.02%, 250=0.05%
  cpu          : usr=2.93%, sys=3.55%, ctx=35994, majf=0, minf=36
  IO depths    : 1=0.0%, 2=100.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=0,41783,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=2

Run status group 0 (all jobs):
   READ: bw=1039MiB/s (1090MB/s), 1039MiB/s-1039MiB/s (1090MB/s-1090MB/s), io=10.2GiB (10.9GB), run=10001-10001msec

Run status group 1 (all jobs):
  WRITE: bw=16.3MiB/s (17.1MB/s), 16.3MiB/s-16.3MiB/s (17.1MB/s-17.1MB/s), io=163MiB (171MB), run=10013-10013msec

Disk stats (read/write):
  nvme0n1: ios=7/96737, sectors=56/2135128, merge=0/141611, ticks=2/33974, in_queue=33977, util=41.18%
```
