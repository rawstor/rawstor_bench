[&lt; back](..)

# perftest--without-liburing-file-4k-2-1

2026-12-28 23:33:37

refs/heads/perf/sendmsg-zc

[24ef7c6](https://github.com/rawstor/librawstor/commit/24ef7c6bbb6120d9fc35a15b9bc4e5ddef1ec7c7)

rw = randread, bs = 4k, iodepth = 2, numjobs = 1

```

randread: (groupid=0, jobs=1): err= 0: pid=18636: Mon Dec 28 23:28:57 2026
  read: IOPS=490k, BW=1915MiB/s (2008MB/s)(18.7GiB/10001msec)
    slat (nsec): min=578, max=97386, avg=714.77, stdev=358.80
    clat (nsec): min=2440, max=111190, avg=3228.27, stdev=844.49
     lat (nsec): min=3138, max=111849, avg=3943.04, stdev=945.41
    clat percentiles (nsec):
     |  1.00th=[ 2832],  5.00th=[ 2928], 10.00th=[ 2992], 20.00th=[ 3056],
     | 30.00th=[ 3088], 40.00th=[ 3120], 50.00th=[ 3152], 60.00th=[ 3184],
     | 70.00th=[ 3248], 80.00th=[ 3280], 90.00th=[ 3376], 95.00th=[ 3440],
     | 99.00th=[ 4128], 99.50th=[ 5088], 99.90th=[17280], 99.95th=[17536],
     | 99.99th=[19072]
   bw (  MiB/s): min= 1862, max= 1949, per=100.00%, avg=1916.16, stdev=19.86, samples=20
   iops        : min=476801, max=499156, avg=490536.35, stdev=5083.17, samples=20
  lat (usec)   : 4=98.81%, 10=0.83%, 20=0.35%, 50=0.01%, 100=0.01%
  lat (usec)   : 250=0.01%
  cpu          : usr=52.76%, sys=47.22%, ctx=59, majf=0, minf=36
  IO depths    : 1=0.0%, 2=100.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=4902775,0,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=2
randwrite: (groupid=1, jobs=1): err= 0: pid=18647: Mon Dec 28 23:28:57 2026
  write: IOPS=9853, BW=38.5MiB/s (40.4MB/s)(385MiB/10001msec); 0 zone resets
    slat (nsec): min=778, max=148133, avg=1907.83, stdev=1357.48
    clat (usec): min=106, max=1916, avg=200.64, stdev=35.05
     lat (usec): min=108, max=1918, avg=202.55, stdev=35.12
    clat percentiles (usec):
     |  1.00th=[  151],  5.00th=[  163], 10.00th=[  169], 20.00th=[  178],
     | 30.00th=[  182], 40.00th=[  188], 50.00th=[  196], 60.00th=[  204],
     | 70.00th=[  215], 80.00th=[  221], 90.00th=[  233], 95.00th=[  249],
     | 99.00th=[  310], 99.50th=[  359], 99.90th=[  482], 99.95th=[  553],
     | 99.99th=[  914]
   bw (  KiB/s): min=36488, max=42016, per=100.00%, avg=39435.00, stdev=1595.96, samples=20
   iops        : min= 9122, max=10504, avg=9858.70, stdev=398.96, samples=20
  lat (usec)   : 250=95.28%, 500=4.65%, 750=0.06%, 1000=0.01%
  lat (msec)   : 2=0.01%
  cpu          : usr=5.70%, sys=3.89%, ctx=77137, majf=0, minf=36
  IO depths    : 1=0.0%, 2=100.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=0,98543,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=2

Run status group 0 (all jobs):
   READ: bw=1915MiB/s (2008MB/s), 1915MiB/s-1915MiB/s (2008MB/s-2008MB/s), io=18.7GiB (20.1GB), run=10001-10001msec

Run status group 1 (all jobs):
  WRITE: bw=38.5MiB/s (40.4MB/s), 38.5MiB/s-38.5MiB/s (40.4MB/s-40.4MB/s), io=385MiB (404MB), run=10001-10001msec

Disk stats (read/write):
    dm-0: ios=0/498223, sectors=0/3985784, merge=0/0, ticks=0/26656, in_queue=26656, util=32.44%, aggrios=0/147940, aggsectors=0/2275864, aggrmerge=0/136543, aggrticks=0/4900, aggrin_queue=4899, aggrutil=29.57%
  nvme0n1: ios=0/0, sectors=0/0, merge=0/0, ticks=0/0, in_queue=0, util=0.00%
  nvme1n1: ios=0/295880, sectors=0/4551728, merge=0/273086, ticks=0/9800, in_queue=9799, util=29.57%
```
