[&lt; back](..)

# perftest--without-liburing-ost-4k-2-1

2026-12-22 20:49:01

refs/heads/main

[fc0b0f7](https://github.com/rawstor/librawstor/commit/fc0b0f722bdbff04d59630ff973e5ea265daacab)

rw = randread, bs = 4k, iodepth = 2, numjobs = 1

```

randread: (groupid=0, jobs=1): err= 0: pid=16783: Tue Dec 22 20:48:21 2026
  read: IOPS=36.2k, BW=141MiB/s (148MB/s)(1414MiB/10001msec)
    slat (nsec): min=542, max=113656, avg=2764.70, stdev=1286.28
    clat (usec): min=20, max=3131, avg=52.16, stdev=17.44
     lat (usec): min=22, max=3134, avg=54.92, stdev=17.39
    clat percentiles (usec):
     |  1.00th=[   27],  5.00th=[   36], 10.00th=[   41], 20.00th=[   45],
     | 30.00th=[   48], 40.00th=[   49], 50.00th=[   51], 60.00th=[   54],
     | 70.00th=[   57], 80.00th=[   60], 90.00th=[   65], 95.00th=[   71],
     | 99.00th=[   85], 99.50th=[   91], 99.90th=[  112], 99.95th=[  123],
     | 99.99th=[  371]
   bw (  KiB/s): min=133320, max=158504, per=100.00%, avg=144850.20, stdev=6220.11, samples=20
   iops        : min=33330, max=39626, avg=36212.45, stdev=1555.05, samples=20
  lat (usec)   : 50=44.75%, 100=55.02%, 250=0.22%, 500=0.01%, 750=0.01%
  lat (usec)   : 1000=0.01%
  lat (msec)   : 2=0.01%, 4=0.01%
  cpu          : usr=37.44%, sys=31.23%, ctx=167824, majf=0, minf=36
  IO depths    : 1=0.0%, 2=100.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=361971,0,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=2
randwrite: (groupid=1, jobs=1): err= 0: pid=16791: Tue Dec 22 20:48:21 2026
  write: IOPS=3796, BW=14.8MiB/s (15.6MB/s)(148MiB/10001msec); 0 zone resets
    slat (nsec): min=837, max=69982, avg=5328.68, stdev=2930.49
    clat (usec): min=341, max=41298, avg=520.72, stdev=305.98
     lat (usec): min=345, max=41305, avg=526.05, stdev=306.01
    clat percentiles (usec):
     |  1.00th=[  388],  5.00th=[  416], 10.00th=[  433], 20.00th=[  457],
     | 30.00th=[  474], 40.00th=[  490], 50.00th=[  506], 60.00th=[  529],
     | 70.00th=[  545], 80.00th=[  578], 90.00th=[  619], 95.00th=[  652],
     | 99.00th=[  766], 99.50th=[  816], 99.90th=[  947], 99.95th=[ 1106],
     | 99.99th=[ 1762]
   bw (  KiB/s): min=13272, max=15808, per=100.00%, avg=15194.35, stdev=570.41, samples=20
   iops        : min= 3318, max= 3952, avg=3798.50, stdev=142.56, samples=20
  lat (usec)   : 500=45.88%, 750=52.89%, 1000=1.17%
  lat (msec)   : 2=0.06%, 50=0.01%
  cpu          : usr=7.17%, sys=5.36%, ctx=35866, majf=0, minf=36
  IO depths    : 1=0.0%, 2=100.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=0,37972,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=2

Run status group 0 (all jobs):
   READ: bw=141MiB/s (148MB/s), 141MiB/s-141MiB/s (148MB/s-148MB/s), io=1414MiB (1483MB), run=10001-10001msec

Run status group 1 (all jobs):
  WRITE: bw=14.8MiB/s (15.6MB/s), 14.8MiB/s-14.8MiB/s (15.6MB/s-15.6MB/s), io=148MiB (156MB), run=10001-10001msec

Disk stats (read/write):
  nvme0n1: ios=1/93916, sectors=8/2203672, merge=0/151868, ticks=2/34076, in_queue=34078, util=33.97%
```
