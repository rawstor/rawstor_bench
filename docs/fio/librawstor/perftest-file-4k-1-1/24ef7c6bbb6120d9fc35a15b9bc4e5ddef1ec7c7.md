[&lt; back](..)

# perftest-file-4k-1-1

2026-12-28 23:33:37

refs/heads/perf/sendmsg-zc

[24ef7c6](https://github.com/rawstor/librawstor/commit/24ef7c6bbb6120d9fc35a15b9bc4e5ddef1ec7c7)

rw = randread, bs = 4k, iodepth = 1, numjobs = 1

```

randread: (groupid=0, jobs=1): err= 0: pid=18458: Mon Dec 28 23:21:34 2026
  read: IOPS=615k, BW=2402MiB/s (2519MB/s)(23.5GiB/10001msec)
    slat (nsec): min=286, max=51319, avg=405.83, stdev=326.47
    clat (nsec): min=655, max=64520, avg=1085.78, stdev=558.05
     lat (nsec): min=958, max=64913, avg=1491.62, stdev=674.87
    clat percentiles (nsec):
     |  1.00th=[  844],  5.00th=[  884], 10.00th=[  908], 20.00th=[  956],
     | 30.00th=[  996], 40.00th=[ 1020], 50.00th=[ 1048], 60.00th=[ 1080],
     | 70.00th=[ 1128], 80.00th=[ 1160], 90.00th=[ 1240], 95.00th=[ 1288],
     | 99.00th=[ 1448], 99.50th=[ 1560], 99.90th=[13248], 99.95th=[15168],
     | 99.99th=[24192]
   bw (  MiB/s): min= 2200, max= 2526, per=100.00%, avg=2403.33, stdev=126.20, samples=20
   iops        : min=563410, max=646706, avg=615253.55, stdev=32307.39, samples=20
  lat (nsec)   : 750=0.01%, 1000=32.03%
  lat (usec)   : 2=67.65%, 4=0.14%, 10=0.05%, 20=0.11%, 50=0.01%
  lat (usec)   : 100=0.01%
  cpu          : usr=49.94%, sys=50.04%, ctx=64, majf=0, minf=36
  IO depths    : 1=100.0%, 2=0.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=6150435,0,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=1
randwrite: (groupid=1, jobs=1): err= 0: pid=18467: Mon Dec 28 23:21:34 2026
  write: IOPS=1967, BW=7872KiB/s (8061kB/s)(76.9MiB/10001msec); 0 zone resets
    slat (nsec): min=1120, max=19111, avg=1571.93, stdev=750.16
    clat (usec): min=307, max=12362, avg=506.08, stdev=113.50
     lat (usec): min=308, max=12363, avg=507.65, stdev=113.50
    clat percentiles (usec):
     |  1.00th=[  375],  5.00th=[  408], 10.00th=[  429], 20.00th=[  453],
     | 30.00th=[  469], 40.00th=[  486], 50.00th=[  502], 60.00th=[  519],
     | 70.00th=[  537], 80.00th=[  553], 90.00th=[  586], 95.00th=[  611],
     | 99.00th=[  676], 99.50th=[  734], 99.90th=[ 1045], 99.95th=[ 1221],
     | 99.99th=[ 4293]
   bw (  KiB/s): min= 7288, max= 8200, per=100.00%, avg=7873.45, stdev=239.93, samples=20
   iops        : min= 1822, max= 2050, avg=1968.25, stdev=59.97, samples=20
  lat (usec)   : 500=49.08%, 750=50.44%, 1000=0.35%
  lat (msec)   : 2=0.11%, 4=0.01%, 10=0.01%, 20=0.01%
  cpu          : usr=1.07%, sys=1.39%, ctx=19681, majf=0, minf=36
  IO depths    : 1=100.0%, 2=0.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=0,19681,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=1

Run status group 0 (all jobs):
   READ: bw=2402MiB/s (2519MB/s), 2402MiB/s-2402MiB/s (2519MB/s-2519MB/s), io=23.5GiB (25.2GB), run=10001-10001msec

Run status group 1 (all jobs):
  WRITE: bw=7872KiB/s (8061kB/s), 7872KiB/s-7872KiB/s (8061kB/s-8061kB/s), io=76.9MiB (80.6MB), run=10001-10001msec

Disk stats (read/write):
  nvme0n1: ios=1/50411, sectors=8/1064024, merge=0/76365, ticks=0/10433, in_queue=10439, util=37.53%
```
