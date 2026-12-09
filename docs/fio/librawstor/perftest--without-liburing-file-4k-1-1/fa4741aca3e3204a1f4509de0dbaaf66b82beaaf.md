[&lt; back](..)

# perftest--without-liburing-file-4k-1-1

2026-12-09 16:48:59

refs/heads/add/mds-membership-records

[fa4741a](https://github.com/rawstor/librawstor/commit/fa4741aca3e3204a1f4509de0dbaaf66b82beaaf)

rw = randread, bs = 4k, iodepth = 1, numjobs = 1

```

randread: (groupid=0, jobs=1): err= 0: pid=16983: Wed Dec  9 16:47:29 2026
  read: IOPS=435k, BW=1697MiB/s (1780MB/s)(16.6GiB/10001msec)
    slat (nsec): min=200, max=183924, avg=280.51, stdev=335.08
    clat (nsec): min=1252, max=315180, avg=1864.49, stdev=935.39
     lat (nsec): min=1492, max=315500, avg=2145.01, stdev=999.07
    clat percentiles (nsec):
     |  1.00th=[ 1480],  5.00th=[ 1560], 10.00th=[ 1640], 20.00th=[ 1704],
     | 30.00th=[ 1752], 40.00th=[ 1800], 50.00th=[ 1832], 60.00th=[ 1880],
     | 70.00th=[ 1912], 80.00th=[ 1976], 90.00th=[ 2040], 95.00th=[ 2128],
     | 99.00th=[ 2384], 99.50th=[ 2608], 99.90th=[ 9408], 99.95th=[10048],
     | 99.99th=[27776]
   bw (  MiB/s): min= 1532, max= 1775, per=100.00%, avg=1698.39, stdev=46.92, samples=20
   iops        : min=392220, max=454614, avg=434788.40, stdev=12012.72, samples=20
  lat (usec)   : 2=84.61%, 4=15.15%, 10=0.19%, 20=0.04%, 50=0.01%
  lat (usec)   : 100=0.01%, 250=0.01%, 500=0.01%
  cpu          : usr=47.62%, sys=52.35%, ctx=76, majf=0, minf=36
  IO depths    : 1=100.0%, 2=0.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=4345543,0,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=1
randwrite: (groupid=1, jobs=1): err= 0: pid=16987: Wed Dec  9 16:47:29 2026
  write: IOPS=3289, BW=12.8MiB/s (13.5MB/s)(128MiB/10001msec); 0 zone resets
    slat (nsec): min=400, max=42303, avg=652.85, stdev=478.54
    clat (usec): min=201, max=6756, avg=303.03, stdev=85.19
     lat (usec): min=202, max=6756, avg=303.68, stdev=85.20
    clat percentiles (usec):
     |  1.00th=[  227],  5.00th=[  239], 10.00th=[  249], 20.00th=[  265],
     | 30.00th=[  277], 40.00th=[  289], 50.00th=[  297], 60.00th=[  306],
     | 70.00th=[  314], 80.00th=[  326], 90.00th=[  343], 95.00th=[  367],
     | 99.00th=[  529], 99.50th=[  742], 99.90th=[ 1319], 99.95th=[ 1385],
     | 99.99th=[ 2311]
   bw (  KiB/s): min=11256, max=13779, per=100.00%, avg=13162.95, stdev=696.52, samples=20
   iops        : min= 2814, max= 3444, avg=3290.60, stdev=174.07, samples=20
  lat (usec)   : 250=10.86%, 500=88.00%, 750=0.65%, 1000=0.18%
  lat (msec)   : 2=0.30%, 4=0.01%, 10=0.01%
  cpu          : usr=0.59%, sys=6.64%, ctx=66149, majf=0, minf=36
  IO depths    : 1=100.0%, 2=0.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=0,32894,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=1

Run status group 0 (all jobs):
   READ: bw=1697MiB/s (1780MB/s), 1697MiB/s-1697MiB/s (1780MB/s-1780MB/s), io=16.6GiB (17.8GB), run=10001-10001msec

Run status group 1 (all jobs):
  WRITE: bw=12.8MiB/s (13.5MB/s), 12.8MiB/s-12.8MiB/s (13.5MB/s-13.5MB/s), io=128MiB (135MB), run=10001-10001msec

Disk stats (read/write):
  nvme0n1: ios=16/83191, sectors=128/1869912, merge=0/125100, ticks=6/21201, in_queue=21208, util=42.28%
```
