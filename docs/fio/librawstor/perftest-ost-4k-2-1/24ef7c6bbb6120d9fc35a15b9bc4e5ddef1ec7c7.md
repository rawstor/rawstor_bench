[&lt; back](..)

# perftest-ost-4k-2-1

2026-12-28 23:33:37

refs/heads/perf/sendmsg-zc

[24ef7c6](https://github.com/rawstor/librawstor/commit/24ef7c6bbb6120d9fc35a15b9bc4e5ddef1ec7c7)

rw = randread, bs = 4k, iodepth = 2, numjobs = 1

```

randread: (groupid=0, jobs=1): err= 0: pid=18939: Mon Dec 28 23:24:03 2026
  read: IOPS=69.6k, BW=272MiB/s (285MB/s)(2720MiB/10001msec)
    slat (nsec): min=421, max=136516, avg=1328.99, stdev=454.50
    clat (usec): min=18, max=777, avg=27.23, stdev= 5.87
     lat (usec): min=19, max=779, avg=28.56, stdev= 5.93
    clat percentiles (usec):
     |  1.00th=[   20],  5.00th=[   21], 10.00th=[   21], 20.00th=[   22],
     | 30.00th=[   25], 40.00th=[   27], 50.00th=[   28], 60.00th=[   29],
     | 70.00th=[   30], 80.00th=[   31], 90.00th=[   33], 95.00th=[   35],
     | 99.00th=[   43], 99.50th=[   46], 99.90th=[   56], 99.95th=[   65],
     | 99.99th=[  188]
   bw (  KiB/s): min=247623, max=288488, per=100.00%, avg=278626.20, stdev=10337.93, samples=20
   iops        : min=61905, max=72122, avg=69656.60, stdev=2584.42, samples=20
  lat (usec)   : 20=2.40%, 50=97.38%, 100=0.19%, 250=0.02%, 500=0.01%
  lat (usec)   : 750=0.01%, 1000=0.01%
  cpu          : usr=28.59%, sys=58.83%, ctx=260402, majf=0, minf=36
  IO depths    : 1=0.0%, 2=100.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=696226,0,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=2
randwrite: (groupid=1, jobs=1): err= 0: pid=18945: Mon Dec 28 23:24:03 2026
  write: IOPS=4711, BW=18.4MiB/s (19.3MB/s)(184MiB/10001msec); 0 zone resets
    slat (nsec): min=531, max=77657, avg=2786.23, stdev=1379.23
    clat (usec): min=248, max=3235, avg=421.25, stdev=126.32
     lat (usec): min=251, max=3235, avg=424.04, stdev=126.25
    clat percentiles (usec):
     |  1.00th=[  277],  5.00th=[  297], 10.00th=[  310], 20.00th=[  334],
     | 30.00th=[  351], 40.00th=[  367], 50.00th=[  383], 60.00th=[  408],
     | 70.00th=[  449], 80.00th=[  519], 90.00th=[  578], 95.00th=[  619],
     | 99.00th=[  783], 99.50th=[  938], 99.90th=[ 1565], 99.95th=[ 1909],
     | 99.99th=[ 2835]
   bw (  KiB/s): min=17384, max=19496, per=100.00%, avg=18854.25, stdev=515.63, samples=20
   iops        : min= 4346, max= 4874, avg=4713.50, stdev=128.90, samples=20
  lat (usec)   : 250=0.01%, 500=77.29%, 750=21.54%, 1000=0.77%
  lat (msec)   : 2=0.36%, 4=0.04%
  cpu          : usr=3.46%, sys=7.21%, ctx=43898, majf=0, minf=36
  IO depths    : 1=0.0%, 2=100.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=0,47117,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=2

Run status group 0 (all jobs):
   READ: bw=272MiB/s (285MB/s), 272MiB/s-272MiB/s (285MB/s-285MB/s), io=2720MiB (2852MB), run=10001-10001msec

Run status group 1 (all jobs):
  WRITE: bw=18.4MiB/s (19.3MB/s), 18.4MiB/s-18.4MiB/s (19.3MB/s-19.3MB/s), io=184MiB (193MB), run=10001-10001msec

Disk stats (read/write):
  nvme0n1: ios=1/112951, sectors=8/2375184, merge=0/177934, ticks=0/14514, in_queue=14515, util=35.11%
```
