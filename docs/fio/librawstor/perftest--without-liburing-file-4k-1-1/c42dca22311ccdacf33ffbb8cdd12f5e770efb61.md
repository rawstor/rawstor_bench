[&lt; back](..)

# perftest--without-liburing-file-4k-1-1

2026-11-28 15:17:39

refs/heads/ref/mds-database

[c42dca2](https://github.com/rawstor/librawstor/commit/c42dca22311ccdacf33ffbb8cdd12f5e770efb61)

rw = randread, bs = 4k, iodepth = 1, numjobs = 1

```

randread: (groupid=0, jobs=1): err= 0: pid=16805: Sat Nov 28 15:16:42 2026
  read: IOPS=322k, BW=1258MiB/s (1319MB/s)(12.3GiB/10001msec)
    slat (nsec): min=240, max=39909, avg=337.67, stdev=183.13
    clat (nsec): min=1812, max=59968, avg=2564.06, stdev=534.71
     lat (nsec): min=2083, max=60268, avg=2901.73, stdev=572.88
    clat percentiles (nsec):
     |  1.00th=[ 2096],  5.00th=[ 2192], 10.00th=[ 2256], 20.00th=[ 2384],
     | 30.00th=[ 2448], 40.00th=[ 2544], 50.00th=[ 2576], 60.00th=[ 2608],
     | 70.00th=[ 2640], 80.00th=[ 2672], 90.00th=[ 2768], 95.00th=[ 2800],
     | 99.00th=[ 3120], 99.50th=[ 3472], 99.90th=[11200], 99.95th=[12864],
     | 99.99th=[17024]
   bw (  MiB/s): min= 1230, max= 1270, per=100.00%, avg=1258.49, stdev=10.36, samples=20
   iops        : min=314966, max=325292, avg=322172.25, stdev=2652.87, samples=20
  lat (usec)   : 2=0.09%, 4=99.59%, 10=0.06%, 20=0.25%, 50=0.01%
  lat (usec)   : 100=0.01%
  cpu          : usr=42.38%, sys=57.60%, ctx=66, majf=0, minf=36
  IO depths    : 1=100.0%, 2=0.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=3220110,0,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=1
randwrite: (groupid=1, jobs=1): err= 0: pid=16809: Sat Nov 28 15:16:42 2026
  write: IOPS=3410, BW=13.3MiB/s (14.0MB/s)(133MiB/10001msec); 0 zone resets
    slat (nsec): min=531, max=27760, avg=1376.22, stdev=724.41
    clat (usec): min=168, max=133589, avg=291.09, stdev=1407.45
     lat (usec): min=169, max=133590, avg=292.47, stdev=1407.46
    clat percentiles (usec):
     |  1.00th=[  184],  5.00th=[  194], 10.00th=[  200], 20.00th=[  212],
     | 30.00th=[  231], 40.00th=[  241], 50.00th=[  249], 60.00th=[  255],
     | 70.00th=[  265], 80.00th=[  277], 90.00th=[  297], 95.00th=[  326],
     | 99.00th=[  502], 99.50th=[  840], 99.90th=[ 8848], 99.95th=[15795],
     | 99.99th=[61080]
   bw (  KiB/s): min= 8456, max=16480, per=100.00%, avg=13649.25, stdev=2187.08, samples=20
   iops        : min= 2114, max= 4120, avg=3412.25, stdev=546.75, samples=20
  lat (usec)   : 250=52.42%, 500=46.57%, 750=0.46%, 1000=0.11%
  lat (msec)   : 2=0.16%, 4=0.09%, 10=0.10%, 20=0.05%, 50=0.03%
  lat (msec)   : 100=0.01%, 250=0.01%
  cpu          : usr=1.82%, sys=7.14%, ctx=68549, majf=0, minf=36
  IO depths    : 1=100.0%, 2=0.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=0,34111,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=1

Run status group 0 (all jobs):
   READ: bw=1258MiB/s (1319MB/s), 1258MiB/s-1258MiB/s (1319MB/s-1319MB/s), io=12.3GiB (13.2GB), run=10001-10001msec

Run status group 1 (all jobs):
  WRITE: bw=13.3MiB/s (14.0MB/s), 13.3MiB/s-13.3MiB/s (14.0MB/s-14.0MB/s), io=133MiB (140MB), run=10001-10001msec

Disk stats (read/write):
  nvme0n1: ios=22/82250, sectors=1336/1850384, merge=29/123703, ticks=122/16585, in_queue=16708, util=41.75%
```
