[&lt; back](..)

# perftest-file-4k-2-1

2026-12-23 21:28:50

refs/heads/add/s3-gateway-design

[6b78cab](https://github.com/rawstor/librawstor/commit/6b78cab6ef1e5ffc88993552dbdafae4c56c2bff)

rw = randread, bs = 4k, iodepth = 2, numjobs = 1

```

randread: (groupid=0, jobs=1): err= 0: pid=17234: Wed Dec 23 21:18:58 2026
  read: IOPS=621k, BW=2426MiB/s (2544MB/s)(23.7GiB/10001msec)
    slat (nsec): min=300, max=108724, avg=411.58, stdev=349.71
    clat (nsec): min=1827, max=114604, avg=2670.24, stdev=1009.63
     lat (usec): min=2, max=116, avg= 3.08, stdev= 1.09
    clat percentiles (nsec):
     |  1.00th=[ 2256],  5.00th=[ 2352], 10.00th=[ 2416], 20.00th=[ 2480],
     | 30.00th=[ 2512], 40.00th=[ 2576], 50.00th=[ 2608], 60.00th=[ 2640],
     | 70.00th=[ 2704], 80.00th=[ 2736], 90.00th=[ 2832], 95.00th=[ 2928],
     | 99.00th=[ 3216], 99.50th=[ 4048], 99.90th=[21376], 99.95th=[22400],
     | 99.99th=[23424]
   bw (  MiB/s): min= 2400, max= 2453, per=100.00%, avg=2428.13, stdev=16.27, samples=20
   iops        : min=614649, max=628160, avg=621601.60, stdev=4166.27, samples=20
  lat (usec)   : 2=0.01%, 4=99.48%, 10=0.22%, 20=0.10%, 50=0.19%
  lat (usec)   : 100=0.01%, 250=0.01%
  cpu          : usr=50.22%, sys=49.76%, ctx=65, majf=0, minf=36
  IO depths    : 1=0.0%, 2=100.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=6211905,0,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=2
randwrite: (groupid=1, jobs=1): err= 0: pid=17239: Wed Dec 23 21:18:58 2026
  write: IOPS=9505, BW=37.1MiB/s (38.9MB/s)(371MiB/10001msec); 0 zone resets
    slat (nsec): min=473, max=34695, avg=1358.11, stdev=1196.67
    clat (usec): min=105, max=1444, avg=208.47, stdev=58.93
     lat (usec): min=106, max=1448, avg=209.83, stdev=58.93
    clat percentiles (usec):
     |  1.00th=[  149],  5.00th=[  159], 10.00th=[  165], 20.00th=[  172],
     | 30.00th=[  176], 40.00th=[  180], 50.00th=[  186], 60.00th=[  192],
     | 70.00th=[  204], 80.00th=[  235], 90.00th=[  318], 95.00th=[  338],
     | 99.00th=[  388], 99.50th=[  408], 99.90th=[  478], 99.95th=[  578],
     | 99.99th=[  758]
   bw (  KiB/s): min=37018, max=38664, per=100.00%, avg=38043.20, stdev=458.69, samples=20
   iops        : min= 9254, max= 9666, avg=9510.65, stdev=114.74, samples=20
  lat (usec)   : 250=82.64%, 500=17.28%, 750=0.08%, 1000=0.01%
  lat (msec)   : 2=0.01%
  cpu          : usr=4.74%, sys=2.87%, ctx=93525, majf=0, minf=36
  IO depths    : 1=0.0%, 2=100.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=0,95064,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=2

Run status group 0 (all jobs):
   READ: bw=2426MiB/s (2544MB/s), 2426MiB/s-2426MiB/s (2544MB/s-2544MB/s), io=23.7GiB (25.4GB), run=10001-10001msec

Run status group 1 (all jobs):
  WRITE: bw=37.1MiB/s (38.9MB/s), 37.1MiB/s-37.1MiB/s (38.9MB/s-38.9MB/s), io=371MiB (389MB), run=10001-10001msec

Disk stats (read/write):
    dm-0: ios=0/510225, sectors=0/4081800, merge=0/0, ticks=0/72536, in_queue=72536, util=34.41%, aggrios=0/154763, aggsectors=0/2363004, aggrmerge=0/140612, aggrticks=0/4874, aggrin_queue=4874, aggrutil=29.84%
  nvme0n1: ios=0/0, sectors=0/0, merge=0/0, ticks=0/0, in_queue=0, util=0.00%
  nvme1n1: ios=0/309526, sectors=0/4726008, merge=0/281225, ticks=0/9748, in_queue=9748, util=29.84%
```
