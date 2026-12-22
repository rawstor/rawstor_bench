[&lt; back](..)

# perftest-ost-4k-2-1

2026-12-22 20:49:01

refs/heads/main

[fc0b0f7](https://github.com/rawstor/librawstor/commit/fc0b0f722bdbff04d59630ff973e5ea265daacab)

rw = randread, bs = 4k, iodepth = 2, numjobs = 1

```

randread: (groupid=0, jobs=1): err= 0: pid=16884: Tue Dec 22 20:48:22 2026
  read: IOPS=49.8k, BW=194MiB/s (204MB/s)(1944MiB/10001msec)
    slat (nsec): min=428, max=420833, avg=1532.78, stdev=1168.90
    clat (usec): min=14, max=3849, avg=38.41, stdev=18.38
     lat (usec): min=16, max=3852, avg=39.95, stdev=18.23
    clat percentiles (usec):
     |  1.00th=[   18],  5.00th=[   18], 10.00th=[   19], 20.00th=[   22],
     | 30.00th=[   23], 40.00th=[   27], 50.00th=[   48], 60.00th=[   49],
     | 70.00th=[   50], 80.00th=[   51], 90.00th=[   54], 95.00th=[   59],
     | 99.00th=[   70], 99.50th=[   75], 99.90th=[   87], 99.95th=[   94],
     | 99.99th=[  184]
   bw (  KiB/s): min=153592, max=327200, per=100.00%, avg=199196.70, stdev=54573.07, samples=20
   iops        : min=38398, max=81800, avg=49799.00, stdev=13643.36, samples=20
  lat (usec)   : 20=14.84%, 50=59.28%, 100=25.84%, 250=0.04%, 500=0.01%
  lat (usec)   : 1000=0.01%
  lat (msec)   : 2=0.01%, 4=0.01%
  cpu          : usr=28.17%, sys=36.01%, ctx=200822, majf=0, minf=36
  IO depths    : 1=0.0%, 2=100.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=497726,0,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=2
randwrite: (groupid=1, jobs=1): err= 0: pid=16889: Tue Dec 22 20:48:22 2026
  write: IOPS=7666, BW=29.9MiB/s (31.4MB/s)(300MiB/10001msec); 0 zone resets
    slat (nsec): min=780, max=49212, avg=5627.97, stdev=3733.02
    clat (usec): min=133, max=5781, avg=254.50, stdev=62.95
     lat (usec): min=137, max=5786, avg=260.12, stdev=62.75
    clat percentiles (usec):
     |  1.00th=[  180],  5.00th=[  194], 10.00th=[  202], 20.00th=[  215],
     | 30.00th=[  225], 40.00th=[  233], 50.00th=[  243], 60.00th=[  253],
     | 70.00th=[  265], 80.00th=[  289], 90.00th=[  330], 95.00th=[  363],
     | 99.00th=[  420], 99.50th=[  445], 99.90th=[  529], 99.95th=[  635],
     | 99.99th=[ 1483]
   bw (  KiB/s): min=29218, max=32048, per=100.00%, avg=30684.60, stdev=712.59, samples=20
   iops        : min= 7304, max= 8012, avg=7671.05, stdev=178.15, samples=20
  lat (usec)   : 250=57.84%, 500=42.03%, 750=0.10%, 1000=0.02%
  lat (msec)   : 2=0.01%, 4=0.01%, 10=0.01%
  cpu          : usr=10.83%, sys=8.90%, ctx=63751, majf=0, minf=36
  IO depths    : 1=0.0%, 2=100.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=0,76673,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=2

Run status group 0 (all jobs):
   READ: bw=194MiB/s (204MB/s), 194MiB/s-194MiB/s (204MB/s-204MB/s), io=1944MiB (2039MB), run=10001-10001msec

Run status group 1 (all jobs):
  WRITE: bw=29.9MiB/s (31.4MB/s), 29.9MiB/s-29.9MiB/s (31.4MB/s-31.4MB/s), io=300MiB (314MB), run=10001-10001msec

Disk stats (read/write):
    dm-0: ios=65/489542, sectors=520/3916336, merge=0/0, ticks=1007/77590, in_queue=78597, util=31.57%, aggrios=6/149540, aggsectors=260/2311872, aggrmerge=26/139444, aggrticks=35/4370, aggrin_queue=4406, aggrutil=26.39%
  nvme0n1: ios=13/0, sectors=520/0, merge=52/0, ticks=71/0, in_queue=71, util=0.27%
  nvme1n1: ios=0/299080, sectors=0/4623744, merge=0/278888, ticks=0/8741, in_queue=8741, util=26.39%
```
