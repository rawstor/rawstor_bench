[&lt; back](..)

# perftest--without-liburing-file-4k-1-1

2026-12-23 21:28:49

refs/heads/add/s3-gateway-design

[6b78cab](https://github.com/rawstor/librawstor/commit/6b78cab6ef1e5ffc88993552dbdafae4c56c2bff)

rw = randread, bs = 4k, iodepth = 1, numjobs = 1

```

randread: (groupid=0, jobs=1): err= 0: pid=17288: Wed Dec 23 21:18:54 2026
  read: IOPS=356k, BW=1391MiB/s (1459MB/s)(13.6GiB/10001msec)
    slat (nsec): min=785, max=57990, avg=921.29, stdev=430.07
    clat (nsec): min=1071, max=76677, avg=1668.86, stdev=557.22
     lat (nsec): min=2004, max=77526, avg=2590.15, stdev=740.94
    clat percentiles (nsec):
     |  1.00th=[ 1368],  5.00th=[ 1448], 10.00th=[ 1496], 20.00th=[ 1544],
     | 30.00th=[ 1576], 40.00th=[ 1608], 50.00th=[ 1640], 60.00th=[ 1672],
     | 70.00th=[ 1704], 80.00th=[ 1736], 90.00th=[ 1800], 95.00th=[ 1864],
     | 99.00th=[ 2064], 99.50th=[ 2352], 99.90th=[10304], 99.95th=[11968],
     | 99.99th=[26240]
   bw (  MiB/s): min= 1362, max= 1404, per=100.00%, avg=1391.90, stdev= 8.37, samples=20
   iops        : min=348766, max=359472, avg=356325.95, stdev=2142.53, samples=20
  lat (usec)   : 2=98.61%, 4=1.13%, 10=0.11%, 20=0.13%, 50=0.02%
  lat (usec)   : 100=0.01%
  cpu          : usr=53.64%, sys=46.34%, ctx=67, majf=0, minf=36
  IO depths    : 1=100.0%, 2=0.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=3561478,0,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=1
randwrite: (groupid=1, jobs=1): err= 0: pid=17296: Wed Dec 23 21:18:54 2026
  write: IOPS=2222, BW=8891KiB/s (9104kB/s)(86.8MiB/10001msec); 0 zone resets
    slat (nsec): min=1621, max=29248, avg=2403.41, stdev=1267.47
    clat (usec): min=306, max=1908, avg=446.88, stdev=61.25
     lat (usec): min=308, max=1911, avg=449.28, stdev=61.32
    clat percentiles (usec):
     |  1.00th=[  347],  5.00th=[  367], 10.00th=[  379], 20.00th=[  400],
     | 30.00th=[  416], 40.00th=[  429], 50.00th=[  441], 60.00th=[  453],
     | 70.00th=[  469], 80.00th=[  486], 90.00th=[  515], 95.00th=[  545],
     | 99.00th=[  627], 99.50th=[  685], 99.90th=[  873], 99.95th=[ 1029],
     | 99.99th=[ 1483]
   bw (  KiB/s): min= 7983, max= 9288, per=100.00%, avg=8894.70, stdev=301.71, samples=20
   iops        : min= 1995, max= 2322, avg=2223.55, stdev=75.52, samples=20
  lat (usec)   : 500=85.28%, 750=14.42%, 1000=0.24%
  lat (msec)   : 2=0.05%
  cpu          : usr=2.25%, sys=1.53%, ctx=22584, majf=0, minf=38
  IO depths    : 1=100.0%, 2=0.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=0,22229,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=1

Run status group 0 (all jobs):
   READ: bw=1391MiB/s (1459MB/s), 1391MiB/s-1391MiB/s (1459MB/s-1459MB/s), io=13.6GiB (14.6GB), run=10001-10001msec

Run status group 1 (all jobs):
  WRITE: bw=8891KiB/s (9104kB/s), 8891KiB/s-8891KiB/s (9104kB/s-9104kB/s), io=86.8MiB (91.0MB), run=10001-10001msec

Disk stats (read/write):
  sda: ios=0/56567, sectors=0/1363808, merge=0/85060, ticks=0/19327, in_queue=19329, util=40.70%
```
