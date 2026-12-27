[&lt; back](..)

# perftest-ost-4k-2-1

2026-12-27 23:41:20

refs/heads/worktree-fix-tests-nofile-limit

[17ae2be](https://github.com/rawstor/librawstor/commit/17ae2be2a3c944b6ded2fffb5af56efc562f4f82)

rw = randread, bs = 4k, iodepth = 2, numjobs = 1

```

randread: (groupid=0, jobs=1): err= 0: pid=18308: Sun Dec 27 23:12:41 2026
  read: IOPS=44.6k, BW=174MiB/s (183MB/s)(1743MiB/10001msec)
    slat (nsec): min=471, max=71636, avg=1585.98, stdev=896.34
    clat (usec): min=15, max=550, avg=43.01, stdev=16.65
     lat (usec): min=16, max=552, avg=44.59, stdev=16.43
    clat percentiles (usec):
     |  1.00th=[   18],  5.00th=[   18], 10.00th=[   19], 20.00th=[   21],
     | 30.00th=[   26], 40.00th=[   50], 50.00th=[   51], 60.00th=[   52],
     | 70.00th=[   53], 80.00th=[   54], 90.00th=[   57], 95.00th=[   62],
     | 99.00th=[   76], 99.50th=[   82], 99.90th=[   98], 99.95th=[  123],
     | 99.99th=[  233]
   bw (  KiB/s): min=145240, max=221720, per=100.00%, avg=178569.30, stdev=21793.27, samples=20
   iops        : min=36310, max=55430, avg=44642.25, stdev=5448.33, samples=20
  lat (usec)   : 20=17.59%, 50=21.76%, 100=60.57%, 250=0.08%, 500=0.01%
  lat (usec)   : 750=0.01%
  cpu          : usr=27.71%, sys=32.39%, ctx=184036, majf=0, minf=36
  IO depths    : 1=0.0%, 2=100.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=446162,0,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=2
randwrite: (groupid=1, jobs=1): err= 0: pid=18313: Sun Dec 27 23:12:41 2026
  write: IOPS=7143, BW=27.9MiB/s (29.3MB/s)(279MiB/10001msec); 0 zone resets
    slat (nsec): min=770, max=41714, avg=5972.23, stdev=3929.53
    clat (usec): min=132, max=5746, avg=273.27, stdev=71.65
     lat (usec): min=138, max=5749, avg=279.24, stdev=71.38
    clat percentiles (usec):
     |  1.00th=[  188],  5.00th=[  204], 10.00th=[  212], 20.00th=[  227],
     | 30.00th=[  237], 40.00th=[  247], 50.00th=[  260], 60.00th=[  273],
     | 70.00th=[  293], 80.00th=[  318], 90.00th=[  359], 95.00th=[  388],
     | 99.00th=[  441], 99.50th=[  465], 99.90th=[  523], 99.95th=[  553],
     | 99.99th=[ 2008]
   bw (  KiB/s): min=27376, max=29712, per=100.00%, avg=28590.25, stdev=623.41, samples=20
   iops        : min= 6844, max= 7428, avg=7147.45, stdev=155.86, samples=20
  lat (usec)   : 250=43.03%, 500=56.79%, 750=0.15%, 1000=0.01%
  lat (msec)   : 2=0.01%, 4=0.01%, 10=0.01%
  cpu          : usr=11.48%, sys=8.18%, ctx=62909, majf=0, minf=36
  IO depths    : 1=0.0%, 2=100.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=0,71441,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=2

Run status group 0 (all jobs):
   READ: bw=174MiB/s (183MB/s), 174MiB/s-174MiB/s (183MB/s-183MB/s), io=1743MiB (1827MB), run=10001-10001msec

Run status group 1 (all jobs):
  WRITE: bw=27.9MiB/s (29.3MB/s), 27.9MiB/s-27.9MiB/s (29.3MB/s-29.3MB/s), io=279MiB (293MB), run=10001-10001msec

Disk stats (read/write):
    dm-0: ios=25/450088, sectors=200/3600704, merge=0/0, ticks=0/26656, in_queue=26656, util=32.14%, aggrios=0/141625, aggsectors=100/2139800, aggrmerge=12/125850, aggrticks=0/4438, aggrin_queue=4438, aggrutil=26.90%
  nvme0n1: ios=1/0, sectors=200/0, merge=24/0, ticks=0/0, in_queue=1, util=0.00%
  nvme1n1: ios=0/283250, sectors=0/4279600, merge=0/251700, ticks=0/8876, in_queue=8876, util=26.90%
```
