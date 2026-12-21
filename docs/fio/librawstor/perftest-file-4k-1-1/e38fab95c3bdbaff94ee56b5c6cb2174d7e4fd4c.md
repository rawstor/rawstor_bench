[&lt; back](..)

# perftest-file-4k-1-1

2026-12-21 11:56:09

refs/heads/rawlogstore/04c-subau-ec-fastpath

[e38fab9](https://github.com/rawstor/librawstor/commit/e38fab95c3bdbaff94ee56b5c6cb2174d7e4fd4c)

rw = randread, bs = 4k, iodepth = 1, numjobs = 1

```

randread: (groupid=0, jobs=1): err= 0: pid=17436: Mon Dec 21 11:55:18 2026
  read: IOPS=462k, BW=1805MiB/s (1892MB/s)(17.6GiB/10001msec)
    slat (nsec): min=310, max=202683, avg=376.23, stdev=455.00
    clat (nsec): min=1302, max=282593, avg=1646.82, stdev=937.91
     lat (nsec): min=1652, max=282973, avg=2023.04, stdev=1046.81
    clat percentiles (nsec):
     |  1.00th=[ 1448],  5.00th=[ 1480], 10.00th=[ 1496], 20.00th=[ 1528],
     | 30.00th=[ 1560], 40.00th=[ 1576], 50.00th=[ 1608], 60.00th=[ 1640],
     | 70.00th=[ 1656], 80.00th=[ 1704], 90.00th=[ 1768], 95.00th=[ 1816],
     | 99.00th=[ 2024], 99.50th=[ 2160], 99.90th=[ 8640], 99.95th=[ 9152],
     | 99.99th=[47872]
   bw (  MiB/s): min= 1708, max= 1864, per=100.00%, avg=1805.68, stdev=42.89, samples=20
   iops        : min=437362, max=477398, avg=462254.80, stdev=10980.33, samples=20
  lat (usec)   : 2=98.83%, 4=0.97%, 10=0.16%, 20=0.03%, 50=0.01%
  lat (usec)   : 100=0.01%, 250=0.01%, 500=0.01%
  cpu          : usr=39.55%, sys=60.43%, ctx=63, majf=0, minf=36
  IO depths    : 1=100.0%, 2=0.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=4620696,0,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=1
randwrite: (groupid=1, jobs=1): err= 0: pid=17440: Mon Dec 21 11:55:18 2026
  write: IOPS=3333, BW=13.0MiB/s (13.7MB/s)(130MiB/10001msec); 0 zone resets
    slat (nsec): min=370, max=13220, avg=559.14, stdev=285.38
    clat (usec): min=201, max=68196, avg=299.20, stdev=406.58
     lat (usec): min=202, max=68197, avg=299.76, stdev=406.59
    clat percentiles (usec):
     |  1.00th=[  221],  5.00th=[  233], 10.00th=[  241], 20.00th=[  255],
     | 30.00th=[  269], 40.00th=[  277], 50.00th=[  289], 60.00th=[  297],
     | 70.00th=[  306], 80.00th=[  318], 90.00th=[  334], 95.00th=[  355],
     | 99.00th=[  594], 99.50th=[  898], 99.90th=[ 1827], 99.95th=[ 2180],
     | 99.99th=[ 9241]
   bw (  KiB/s): min=10960, max=14280, per=100.00%, avg=13338.10, stdev=750.71, samples=20
   iops        : min= 2740, max= 3570, avg=3334.40, stdev=187.65, samples=20
  lat (usec)   : 250=16.11%, 500=82.47%, 750=0.72%, 1000=0.28%
  lat (msec)   : 2=0.36%, 4=0.05%, 10=0.01%, 20=0.01%, 100=0.01%
  cpu          : usr=0.76%, sys=1.69%, ctx=33337, majf=0, minf=36
  IO depths    : 1=100.0%, 2=0.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=0,33336,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=1

Run status group 0 (all jobs):
   READ: bw=1805MiB/s (1892MB/s), 1805MiB/s-1805MiB/s (1892MB/s-1892MB/s), io=17.6GiB (18.9GB), run=10001-10001msec

Run status group 1 (all jobs):
  WRITE: bw=13.0MiB/s (13.7MB/s), 13.0MiB/s-13.0MiB/s (13.7MB/s-13.7MB/s), io=130MiB (137MB), run=10001-10001msec

Disk stats (read/write):
  nvme0n1: ios=2/85035, sectors=16/1934696, merge=0/127781, ticks=1/24517, in_queue=24519, util=40.47%
```
