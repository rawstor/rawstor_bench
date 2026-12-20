[&lt; back](..)

# perftest--without-liburing-file-4k-1-1

2026-12-20 10:44:37

refs/heads/add/object-migrate

[bec7f9a](https://github.com/rawstor/librawstor/commit/bec7f9af39af1a1d1c0d5d182ba30eadfbc58aba)

rw = randread, bs = 4k, iodepth = 1, numjobs = 1

```

randread: (groupid=0, jobs=1): err= 0: pid=16841: Sun Dec 20 10:43:52 2026
  read: IOPS=525k, BW=2050MiB/s (2149MB/s)(20.0GiB/10001msec)
    slat (nsec): min=317, max=85865, avg=445.77, stdev=335.13
    clat (nsec): min=839, max=97475, avg=1325.67, stdev=614.47
     lat (nsec): min=1209, max=97941, avg=1771.45, stdev=724.28
    clat percentiles (nsec):
     |  1.00th=[  980],  5.00th=[ 1032], 10.00th=[ 1096], 20.00th=[ 1176],
     | 30.00th=[ 1240], 40.00th=[ 1288], 50.00th=[ 1320], 60.00th=[ 1352],
     | 70.00th=[ 1384], 80.00th=[ 1400], 90.00th=[ 1448], 95.00th=[ 1512],
     | 99.00th=[ 1688], 99.50th=[ 1944], 99.90th=[16320], 99.95th=[17024],
     | 99.99th=[18048]
   bw (  MiB/s): min= 1990, max= 2064, per=100.00%, avg=2050.66, stdev=15.96, samples=20
   iops        : min=509480, max=528408, avg=524969.30, stdev=4085.33, samples=20
  lat (nsec)   : 1000=1.93%
  lat (usec)   : 2=97.60%, 4=0.31%, 10=0.03%, 20=0.13%, 50=0.01%
  lat (usec)   : 100=0.01%
  cpu          : usr=61.48%, sys=38.50%, ctx=46, majf=0, minf=37
  IO depths    : 1=100.0%, 2=0.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=5247780,0,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=1
randwrite: (groupid=1, jobs=1): err= 0: pid=16845: Sun Dec 20 10:43:52 2026
  write: IOPS=6252, BW=24.4MiB/s (25.6MB/s)(244MiB/10001msec); 0 zone resets
    slat (nsec): min=850, max=31675, avg=1159.89, stdev=699.84
    clat (usec): min=90, max=1304, avg=158.29, stdev=23.80
     lat (usec): min=91, max=1305, avg=159.45, stdev=23.81
    clat percentiles (usec):
     |  1.00th=[  129],  5.00th=[  139], 10.00th=[  141], 20.00th=[  145],
     | 30.00th=[  147], 40.00th=[  149], 50.00th=[  153], 60.00th=[  159],
     | 70.00th=[  167], 80.00th=[  172], 90.00th=[  178], 95.00th=[  184],
     | 99.00th=[  247], 99.50th=[  281], 99.90th=[  388], 99.95th=[  486],
     | 99.99th=[  644]
   bw (  KiB/s): min=23376, max=26688, per=100.00%, avg=25019.80, stdev=934.89, samples=20
   iops        : min= 5844, max= 6672, avg=6254.90, stdev=233.77, samples=20
  lat (usec)   : 100=0.01%, 250=99.08%, 500=0.87%, 750=0.04%, 1000=0.01%
  lat (msec)   : 2=0.01%
  cpu          : usr=3.49%, sys=12.16%, ctx=126873, majf=0, minf=37
  IO depths    : 1=100.0%, 2=0.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=0,62534,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=1

Run status group 0 (all jobs):
   READ: bw=2050MiB/s (2149MB/s), 2050MiB/s-2050MiB/s (2149MB/s-2149MB/s), io=20.0GiB (21.5GB), run=10001-10001msec

Run status group 1 (all jobs):
  WRITE: bw=24.4MiB/s (25.6MB/s), 24.4MiB/s-24.4MiB/s (25.6MB/s-25.6MB/s), io=244MiB (256MB), run=10001-10001msec

Disk stats (read/write):
    dm-0: ios=0/439222, sectors=0/3513776, merge=0/0, ticks=0/78894, in_queue=78894, util=30.79%, aggrios=0/141040, aggsectors=0/2093076, aggrmerge=0/120594, aggrticks=0/4286, aggrin_queue=4286, aggrutil=27.06%
  nvme0n1: ios=0/0, sectors=0/0, merge=0/0, ticks=0/0, in_queue=0, util=0.00%
  nvme1n1: ios=0/282080, sectors=0/4186152, merge=0/241189, ticks=0/8572, in_queue=8572, util=27.06%
```
