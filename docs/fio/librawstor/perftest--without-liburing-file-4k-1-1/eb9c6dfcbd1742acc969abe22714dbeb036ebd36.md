[&lt; back](..)

# perftest--without-liburing-file-4k-1-1

2026-12-09 17:42:22

refs/heads/add/raw-logstore

[eb9c6df](https://github.com/rawstor/librawstor/commit/eb9c6dfcbd1742acc969abe22714dbeb036ebd36)

rw = randread, bs = 4k, iodepth = 1, numjobs = 1

```

randread: (groupid=0, jobs=1): err= 0: pid=17188: Wed Dec  9 17:41:20 2026
  read: IOPS=310k, BW=1210MiB/s (1269MB/s)(11.8GiB/10001msec)
    slat (nsec): min=231, max=89626, avg=341.76, stdev=214.57
    clat (nsec): min=1853, max=114495, avg=2673.04, stdev=598.15
     lat (nsec): min=2133, max=115005, avg=3014.80, stdev=643.68
    clat percentiles (nsec):
     |  1.00th=[ 2160],  5.00th=[ 2288], 10.00th=[ 2352], 20.00th=[ 2480],
     | 30.00th=[ 2576], 40.00th=[ 2640], 50.00th=[ 2672], 60.00th=[ 2704],
     | 70.00th=[ 2768], 80.00th=[ 2800], 90.00th=[ 2864], 95.00th=[ 2928],
     | 99.00th=[ 3312], 99.50th=[ 3664], 99.90th=[10944], 99.95th=[12608],
     | 99.99th=[18560]
   bw (  MiB/s): min= 1193, max= 1224, per=100.00%, avg=1211.12, stdev= 9.15, samples=20
   iops        : min=305474, max=313350, avg=310047.55, stdev=2342.46, samples=20
  lat (usec)   : 2=0.06%, 4=99.58%, 10=0.12%, 20=0.23%, 50=0.01%
  lat (usec)   : 100=0.01%, 250=0.01%
  cpu          : usr=41.57%, sys=58.40%, ctx=55, majf=0, minf=36
  IO depths    : 1=100.0%, 2=0.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=3098930,0,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=1
randwrite: (groupid=1, jobs=1): err= 0: pid=17194: Wed Dec  9 17:41:20 2026
  write: IOPS=1222, BW=4890KiB/s (5007kB/s)(47.8MiB/10001msec); 0 zone resets
    slat (nsec): min=611, max=70888, avg=1534.39, stdev=1131.40
    clat (usec): min=184, max=134429, avg=815.68, stdev=4285.52
     lat (usec): min=185, max=134431, avg=817.22, stdev=4285.56
    clat percentiles (usec):
     |  1.00th=[   206],  5.00th=[   225], 10.00th=[   239], 20.00th=[   258],
     | 30.00th=[   269], 40.00th=[   281], 50.00th=[   289], 60.00th=[   302],
     | 70.00th=[   318], 80.00th=[   343], 90.00th=[   453], 95.00th=[  1004],
     | 99.00th=[ 15270], 99.50th=[ 26084], 99.90th=[ 78119], 99.95th=[ 82314],
     | 99.99th=[116917]
   bw (  KiB/s): min= 1544, max= 9728, per=100.00%, avg=4890.95, stdev=2180.64, samples=20
   iops        : min=  386, max= 2432, avg=1222.65, stdev=545.21, samples=20
  lat (usec)   : 250=15.44%, 500=75.50%, 750=2.76%, 1000=1.28%
  lat (msec)   : 2=1.72%, 4=0.68%, 10=1.05%, 20=0.95%, 50=0.43%
  lat (msec)   : 100=0.17%, 250=0.02%
  cpu          : usr=0.50%, sys=2.87%, ctx=24500, majf=0, minf=36
  IO depths    : 1=100.0%, 2=0.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=0,12226,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=1

Run status group 0 (all jobs):
   READ: bw=1210MiB/s (1269MB/s), 1210MiB/s-1210MiB/s (1269MB/s-1269MB/s), io=11.8GiB (12.7GB), run=10001-10001msec

Run status group 1 (all jobs):
  WRITE: bw=4890KiB/s (5007kB/s), 4890KiB/s-4890KiB/s (5007kB/s-5007kB/s), io=47.8MiB (50.1MB), run=10001-10001msec

Disk stats (read/write):
  nvme0n1: ios=1/35547, sectors=8/910928, merge=0/53377, ticks=1/22884, in_queue=22886, util=46.77%
```
