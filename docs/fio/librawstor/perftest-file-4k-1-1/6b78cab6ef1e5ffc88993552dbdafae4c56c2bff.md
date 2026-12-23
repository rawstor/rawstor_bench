[&lt; back](..)

# perftest-file-4k-1-1

2026-12-23 21:28:49

refs/heads/add/s3-gateway-design

[6b78cab](https://github.com/rawstor/librawstor/commit/6b78cab6ef1e5ffc88993552dbdafae4c56c2bff)

rw = randread, bs = 4k, iodepth = 1, numjobs = 1

```

randread: (groupid=0, jobs=1): err= 0: pid=17036: Wed Dec 23 21:16:19 2026
  read: IOPS=424k, BW=1657MiB/s (1738MB/s)(16.2GiB/10001msec)
    slat (nsec): min=320, max=251008, avg=387.64, stdev=467.53
    clat (nsec): min=1392, max=505632, avg=1815.74, stdev=1382.65
     lat (nsec): min=1753, max=506093, avg=2203.38, stdev=1483.13
    clat percentiles (nsec):
     |  1.00th=[ 1560],  5.00th=[ 1576], 10.00th=[ 1624], 20.00th=[ 1656],
     | 30.00th=[ 1688], 40.00th=[ 1736], 50.00th=[ 1768], 60.00th=[ 1800],
     | 70.00th=[ 1832], 80.00th=[ 1880], 90.00th=[ 1960], 95.00th=[ 2024],
     | 99.00th=[ 2256], 99.50th=[ 2448], 99.90th=[ 9792], 99.95th=[15680],
     | 99.99th=[66048]
   bw (  MiB/s): min= 1488, max= 1727, per=100.00%, avg=1658.51, stdev=61.37, samples=20
   iops        : min=381024, max=442218, avg=424578.70, stdev=15710.30, samples=20
  lat (usec)   : 2=93.75%, 4=5.99%, 10=0.17%, 20=0.05%, 50=0.02%
  lat (usec)   : 100=0.01%, 250=0.01%, 500=0.01%, 750=0.01%
  cpu          : usr=38.12%, sys=61.86%, ctx=67, majf=0, minf=36
  IO depths    : 1=100.0%, 2=0.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=4243208,0,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=1
randwrite: (groupid=1, jobs=1): err= 0: pid=17038: Wed Dec 23 21:16:19 2026
  write: IOPS=3358, BW=13.1MiB/s (13.8MB/s)(131MiB/10001msec); 0 zone resets
    slat (nsec): min=380, max=20010, avg=651.57, stdev=424.05
    clat (usec): min=211, max=2926, avg=296.82, stdev=67.93
     lat (usec): min=211, max=2926, avg=297.48, stdev=67.95
    clat percentiles (usec):
     |  1.00th=[  227],  5.00th=[  237], 10.00th=[  247], 20.00th=[  260],
     | 30.00th=[  273], 40.00th=[  281], 50.00th=[  289], 60.00th=[  297],
     | 70.00th=[  306], 80.00th=[  318], 90.00th=[  338], 95.00th=[  367],
     | 99.00th=[  545], 99.50th=[  676], 99.90th=[ 1045], 99.95th=[ 1303],
     | 99.99th=[ 1827]
   bw (  KiB/s): min=11952, max=14248, per=100.00%, avg=13440.20, stdev=511.59, samples=20
   iops        : min= 2988, max= 3562, avg=3359.90, stdev=127.88, samples=20
  lat (usec)   : 250=13.41%, 500=85.19%, 750=1.07%, 1000=0.23%
  lat (msec)   : 2=0.10%, 4=0.01%
  cpu          : usr=0.62%, sys=1.94%, ctx=33590, majf=0, minf=36
  IO depths    : 1=100.0%, 2=0.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=0,33587,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=1

Run status group 0 (all jobs):
   READ: bw=1657MiB/s (1738MB/s), 1657MiB/s-1657MiB/s (1738MB/s-1738MB/s), io=16.2GiB (17.4GB), run=10001-10001msec

Run status group 1 (all jobs):
  WRITE: bw=13.1MiB/s (13.8MB/s), 13.1MiB/s-13.1MiB/s (13.8MB/s-13.8MB/s), io=131MiB (138MB), run=10001-10001msec

Disk stats (read/write):
  nvme0n1: ios=1/86797, sectors=8/1973744, merge=0/130434, ticks=2/24548, in_queue=24551, util=39.97%
```
