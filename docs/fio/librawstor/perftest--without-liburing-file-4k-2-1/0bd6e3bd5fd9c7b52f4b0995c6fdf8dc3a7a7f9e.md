[&lt; back](..)

# perftest--without-liburing-file-4k-2-1

2026-12-27 18:41:47

refs/heads/add/rawrdma-plugin

[0bd6e3b](https://github.com/rawstor/librawstor/commit/0bd6e3bd5fd9c7b52f4b0995c6fdf8dc3a7a7f9e)

rw = randread, bs = 4k, iodepth = 2, numjobs = 1

```

randread: (groupid=0, jobs=1): err= 0: pid=18143: Sun Dec 27 18:40:08 2026
  read: IOPS=299k, BW=1169MiB/s (1226MB/s)(11.4GiB/10001msec)
    slat (nsec): min=1382, max=71118, avg=1551.83, stdev=459.08
    clat (nsec): min=2804, max=100993, avg=4947.14, stdev=886.17
     lat (usec): min=4, max=102, avg= 6.50, stdev= 1.01
    clat percentiles (nsec):
     |  1.00th=[ 4512],  5.00th=[ 4576], 10.00th=[ 4640], 20.00th=[ 4704],
     | 30.00th=[ 4768], 40.00th=[ 4832], 50.00th=[ 4896], 60.00th=[ 4896],
     | 70.00th=[ 4960], 80.00th=[ 5024], 90.00th=[ 5152], 95.00th=[ 5280],
     | 99.00th=[ 6368], 99.50th=[13376], 99.90th=[18048], 99.95th=[21376],
     | 99.99th=[30080]
   bw (  MiB/s): min= 1149, max= 1189, per=100.00%, avg=1170.26, stdev= 9.76, samples=20
   iops        : min=294160, max=304390, avg=299586.10, stdev=2499.39, samples=20
  lat (usec)   : 4=0.01%, 10=99.46%, 20=0.47%, 50=0.07%, 100=0.01%
  lat (usec)   : 250=0.01%
  cpu          : usr=47.87%, sys=52.11%, ctx=67, majf=0, minf=36
  IO depths    : 1=0.0%, 2=100.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=2994130,0,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=2
randwrite: (groupid=1, jobs=1): err= 0: pid=18151: Sun Dec 27 18:40:08 2026
  write: IOPS=5184, BW=20.3MiB/s (21.2MB/s)(203MiB/10001msec); 0 zone resets
    slat (nsec): min=1562, max=32690, avg=2141.55, stdev=831.85
    clat (usec): min=245, max=14887, avg=383.20, stdev=120.32
     lat (usec): min=247, max=14889, avg=385.34, stdev=120.35
    clat percentiles (usec):
     |  1.00th=[  273],  5.00th=[  285], 10.00th=[  293], 20.00th=[  314],
     | 30.00th=[  338], 40.00th=[  363], 50.00th=[  383], 60.00th=[  404],
     | 70.00th=[  420], 80.00th=[  433], 90.00th=[  457], 95.00th=[  486],
     | 99.00th=[  578], 99.50th=[  611], 99.90th=[  832], 99.95th=[ 1270],
     | 99.99th=[ 2966]
   bw (  KiB/s): min=19478, max=21464, per=100.00%, avg=20747.75, stdev=493.28, samples=20
   iops        : min= 4869, max= 5366, avg=5186.85, stdev=123.35, samples=20
  lat (usec)   : 250=0.02%, 500=95.92%, 750=3.92%, 1000=0.06%
  lat (msec)   : 2=0.06%, 4=0.01%, 10=0.01%, 20=0.01%
  cpu          : usr=2.65%, sys=3.76%, ctx=43439, majf=0, minf=36
  IO depths    : 1=0.0%, 2=100.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=0,51849,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=2

Run status group 0 (all jobs):
   READ: bw=1169MiB/s (1226MB/s), 1169MiB/s-1169MiB/s (1226MB/s-1226MB/s), io=11.4GiB (12.3GB), run=10001-10001msec

Run status group 1 (all jobs):
  WRITE: bw=20.3MiB/s (21.2MB/s), 20.3MiB/s-20.3MiB/s (21.2MB/s-21.2MB/s), io=203MiB (212MB), run=10001-10001msec

Disk stats (read/write):
  nvme0n1: ios=4/116210, sectors=32/2334024, merge=0/169520, ticks=1/15922, in_queue=15925, util=37.33%
```
