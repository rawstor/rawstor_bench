[&lt; back](..)

# perftest--without-liburing-file-4k-2-1

2026-12-06 21:57:51

refs/heads/docs/migration-membership

[d360fcf](https://github.com/rawstor/librawstor/commit/d360fcfd17bb22012f1bcca4bcdfaaabe4b29852)

rw = randread, bs = 4k, iodepth = 2, numjobs = 1

```

randread: (groupid=0, jobs=1): err= 0: pid=16989: Sun Dec  6 21:56:50 2026
  read: IOPS=570k, BW=2226MiB/s (2334MB/s)(21.7GiB/10001msec)
    slat (nsec): min=181, max=72805, avg=315.27, stdev=251.28
    clat (nsec): min=1364, max=105621, avg=3052.45, stdev=1119.38
     lat (nsec): min=1588, max=106015, avg=3367.72, stdev=1153.32
    clat percentiles (nsec):
     |  1.00th=[ 1800],  5.00th=[ 1992], 10.00th=[ 2160], 20.00th=[ 2480],
     | 30.00th=[ 2736], 40.00th=[ 2832], 50.00th=[ 2928], 60.00th=[ 3024],
     | 70.00th=[ 3120], 80.00th=[ 3280], 90.00th=[ 4048], 95.00th=[ 4768],
     | 99.00th=[ 5280], 99.50th=[ 5664], 99.90th=[18304], 99.95th=[19584],
     | 99.99th=[24704]
   bw (  MiB/s): min= 2168, max= 2446, per=100.00%, avg=2227.63, stdev=68.56, samples=20
   iops        : min=555132, max=626334, avg=570273.50, stdev=17551.67, samples=20
  lat (usec)   : 2=5.02%, 4=84.72%, 10=9.94%, 20=0.28%, 50=0.04%
  lat (usec)   : 100=0.01%, 250=0.01%
  cpu          : usr=51.36%, sys=48.62%, ctx=58, majf=0, minf=36
  IO depths    : 1=0.0%, 2=100.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=5699847,0,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=2
randwrite: (groupid=1, jobs=1): err= 0: pid=16991: Sun Dec  6 21:56:50 2026
  write: IOPS=2047, BW=8192KiB/s (8389kB/s)(80.0MiB/10001msec); 0 zone resets
    slat (nsec): min=390, max=21254, avg=1145.15, stdev=932.91
    clat (usec): min=327, max=77121, avg=974.93, stdev=849.77
     lat (usec): min=328, max=77121, avg=976.08, stdev=849.72
    clat percentiles (usec):
     |  1.00th=[  404],  5.00th=[  469], 10.00th=[  586], 20.00th=[  848],
     | 30.00th=[  889], 40.00th=[  922], 50.00th=[  955], 60.00th=[  979],
     | 70.00th=[ 1020], 80.00th=[ 1074], 90.00th=[ 1303], 95.00th=[ 1467],
     | 99.00th=[ 1663], 99.50th=[ 1762], 99.90th=[ 2114], 99.95th=[ 2540],
     | 99.99th=[32637]
   bw (  KiB/s): min= 7040, max= 8729, per=100.00%, avg=8195.65, stdev=383.95, samples=20
   iops        : min= 1760, max= 2182, avg=2048.90, stdev=95.97, samples=20
  lat (usec)   : 500=7.25%, 750=3.69%, 1000=54.34%
  lat (msec)   : 2=34.57%, 4=0.13%, 10=0.01%, 50=0.01%, 100=0.01%
  cpu          : usr=0.85%, sys=3.73%, ctx=41065, majf=0, minf=36
  IO depths    : 1=0.0%, 2=100.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=0,20482,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=2

Run status group 0 (all jobs):
   READ: bw=2226MiB/s (2334MB/s), 2226MiB/s-2226MiB/s (2334MB/s-2334MB/s), io=21.7GiB (23.3GB), run=10001-10001msec

Run status group 1 (all jobs):
  WRITE: bw=8192KiB/s (8389kB/s), 8192KiB/s-8192KiB/s (8389kB/s-8389kB/s), io=80.0MiB (83.9MB), run=10001-10001msec

Disk stats (read/write):
  nvme0n1: ios=2/52753, sectors=16/1257576, merge=0/79404, ticks=1/19988, in_queue=19991, util=42.16%
```
