[&lt; back](..)

# perftest--without-liburing-file-4k-1-1

2026-12-14 08:40:09

refs/heads/add/mds-writer-takeover

[6acb614](https://github.com/rawstor/librawstor/commit/6acb614d14acba07c5ec3c1d6bcf9ca17ac39bfb)

rw = randread, bs = 4k, iodepth = 1, numjobs = 1

```

randread: (groupid=0, jobs=1): err= 0: pid=17244: Mon Dec 14 08:39:44 2026
  read: IOPS=503k, BW=1965MiB/s (2060MB/s)(19.2GiB/10001msec)
    slat (nsec): min=243, max=52897, avg=362.33, stdev=296.78
    clat (nsec): min=843, max=223771, avg=1492.16, stdev=668.65
     lat (nsec): min=1109, max=224263, avg=1854.49, stdev=748.76
    clat percentiles (nsec):
     |  1.00th=[ 1096],  5.00th=[ 1192], 10.00th=[ 1256], 20.00th=[ 1336],
     | 30.00th=[ 1384], 40.00th=[ 1432], 50.00th=[ 1464], 60.00th=[ 1496],
     | 70.00th=[ 1544], 80.00th=[ 1592], 90.00th=[ 1672], 95.00th=[ 1736],
     | 99.00th=[ 1912], 99.50th=[ 2064], 99.90th=[16320], 99.95th=[17024],
     | 99.99th=[18048]
   bw (  MiB/s): min= 1945, max= 1980, per=100.00%, avg=1966.28, stdev= 9.31, samples=20
   iops        : min=497931, max=506932, avg=503366.45, stdev=2383.54, samples=20
  lat (nsec)   : 1000=0.11%
  lat (usec)   : 2=99.27%, 4=0.43%, 10=0.04%, 20=0.15%, 50=0.01%
  lat (usec)   : 100=0.01%, 250=0.01%
  cpu          : usr=50.82%, sys=49.16%, ctx=63, majf=0, minf=36
  IO depths    : 1=100.0%, 2=0.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=5030659,0,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=1
randwrite: (groupid=1, jobs=1): err= 0: pid=17247: Mon Dec 14 08:39:44 2026
  write: IOPS=5405, BW=21.1MiB/s (22.1MB/s)(211MiB/10001msec); 0 zone resets
    slat (nsec): min=792, max=33145, avg=1288.86, stdev=1056.15
    clat (usec): min=112, max=1126, avg=183.10, stdev=40.73
     lat (usec): min=114, max=1127, avg=184.39, stdev=40.86
    clat percentiles (usec):
     |  1.00th=[  141],  5.00th=[  151], 10.00th=[  155], 20.00th=[  159],
     | 30.00th=[  163], 40.00th=[  167], 50.00th=[  176], 60.00th=[  182],
     | 70.00th=[  190], 80.00th=[  198], 90.00th=[  219], 95.00th=[  243],
     | 99.00th=[  334], 99.50th=[  412], 99.90th=[  603], 99.95th=[  660],
     | 99.99th=[  840]
   bw (  KiB/s): min=19503, max=24288, per=100.00%, avg=21636.95, stdev=1421.31, samples=20
   iops        : min= 4875, max= 6072, avg=5409.10, stdev=355.31, samples=20
  lat (usec)   : 250=95.83%, 500=3.91%, 750=0.25%, 1000=0.01%
  lat (msec)   : 2=0.01%
  cpu          : usr=3.26%, sys=13.55%, ctx=109353, majf=0, minf=36
  IO depths    : 1=100.0%, 2=0.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=0,54065,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=1

Run status group 0 (all jobs):
   READ: bw=1965MiB/s (2060MB/s), 1965MiB/s-1965MiB/s (2060MB/s-2060MB/s), io=19.2GiB (20.6GB), run=10001-10001msec

Run status group 1 (all jobs):
  WRITE: bw=21.1MiB/s (22.1MB/s), 21.1MiB/s-21.1MiB/s (22.1MB/s-22.1MB/s), io=211MiB (221MB), run=10001-10001msec

Disk stats (read/write):
    dm-0: ios=0/376777, sectors=0/3014216, merge=0/0, ticks=0/74839, in_queue=74839, util=32.31%, aggrios=0/119671, aggsectors=0/1794564, aggrmerge=0/104649, aggrticks=0/5228, aggrin_queue=5228, aggrutil=28.37%
  nvme0n1: ios=0/0, sectors=0/0, merge=0/0, ticks=0/0, in_queue=0, util=0.00%
  nvme1n1: ios=0/239342, sectors=0/3589128, merge=0/209299, ticks=0/10456, in_queue=10456, util=28.37%
```
