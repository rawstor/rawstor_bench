[&lt; back](..)

# perftest-ost-4k-2-1

2026-12-26 12:29:37

refs/heads/main

[fc0e95a](https://github.com/rawstor/librawstor/commit/fc0e95abbe087e6b0aadb7d52c4ac5a79af9b011)

rw = randread, bs = 4k, iodepth = 2, numjobs = 1

```

randread: (groupid=0, jobs=1): err= 0: pid=16688: Sat Dec 26 12:26:43 2026
  read: IOPS=51.3k, BW=200MiB/s (210MB/s)(2005MiB/10001msec)
    slat (nsec): min=561, max=38747, avg=2048.60, stdev=807.01
    clat (usec): min=22, max=833, avg=36.61, stdev= 8.96
     lat (usec): min=23, max=836, avg=38.66, stdev= 9.17
    clat percentiles (usec):
     |  1.00th=[   24],  5.00th=[   24], 10.00th=[   25], 20.00th=[   32],
     | 30.00th=[   35], 40.00th=[   36], 50.00th=[   37], 60.00th=[   38],
     | 70.00th=[   39], 80.00th=[   41], 90.00th=[   46], 95.00th=[   51],
     | 99.00th=[   62], 99.50th=[   67], 99.90th=[  119], 99.95th=[  149],
     | 99.99th=[  217]
   bw (  KiB/s): min=174480, max=221242, per=100.00%, avg=205390.95, stdev=14326.51, samples=20
   iops        : min=43620, max=55310, avg=51347.65, stdev=3581.65, samples=20
  lat (usec)   : 50=94.76%, 100=5.12%, 250=0.11%, 500=0.01%, 750=0.01%
  lat (usec)   : 1000=0.01%
  cpu          : usr=33.03%, sys=51.65%, ctx=202422, majf=0, minf=36
  IO depths    : 1=0.0%, 2=100.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=513221,0,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=2
randwrite: (groupid=1, jobs=1): err= 0: pid=16696: Sat Dec 26 12:26:43 2026
  write: IOPS=1706, BW=6827KiB/s (6991kB/s)(66.7MiB/10001msec); 0 zone resets
    slat (nsec): min=822, max=33519, avg=6223.64, stdev=2129.17
    clat (usec): min=256, max=403596, avg=1164.19, stdev=11009.66
     lat (usec): min=263, max=403601, avg=1170.42, stdev=11009.73
    clat percentiles (usec):
     |  1.00th=[   289],  5.00th=[   310], 10.00th=[   326], 20.00th=[   347],
     | 30.00th=[   359], 40.00th=[   371], 50.00th=[   383], 60.00th=[   404],
     | 70.00th=[   433], 80.00th=[   494], 90.00th=[   603], 95.00th=[   906],
     | 99.00th=[  8848], 99.50th=[ 32900], 99.90th=[196084], 99.95th=[250610],
     | 99.99th=[404751]
   bw (  KiB/s): min=  624, max=14568, per=100.00%, avg=6829.40, stdev=4291.56, samples=20
   iops        : min=  156, max= 3642, avg=1707.25, stdev=1072.91, samples=20
  lat (usec)   : 500=80.85%, 750=13.01%, 1000=1.58%
  lat (msec)   : 2=2.47%, 4=0.70%, 10=0.47%, 20=0.28%, 50=0.27%
  lat (msec)   : 100=0.17%, 250=0.15%, 500=0.05%
  cpu          : usr=2.99%, sys=3.72%, ctx=16256, majf=0, minf=36
  IO depths    : 1=0.0%, 2=100.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=0,17069,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=2

Run status group 0 (all jobs):
   READ: bw=200MiB/s (210MB/s), 200MiB/s-200MiB/s (210MB/s-210MB/s), io=2005MiB (2102MB), run=10001-10001msec

Run status group 1 (all jobs):
  WRITE: bw=6827KiB/s (6991kB/s), 6827KiB/s-6827KiB/s (6991kB/s-6991kB/s), io=66.7MiB (69.9MB), run=10001-10001msec

Disk stats (read/write):
  nvme0n1: ios=1/42101, sectors=8/1108576, merge=0/66224, ticks=27/35976, in_queue=36004, util=45.87%
```
