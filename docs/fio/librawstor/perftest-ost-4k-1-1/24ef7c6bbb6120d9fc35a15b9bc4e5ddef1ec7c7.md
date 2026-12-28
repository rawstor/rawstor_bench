[&lt; back](..)

# perftest-ost-4k-1-1

2026-12-28 23:33:37

refs/heads/perf/sendmsg-zc

[24ef7c6](https://github.com/rawstor/librawstor/commit/24ef7c6bbb6120d9fc35a15b9bc4e5ddef1ec7c7)

rw = randread, bs = 4k, iodepth = 1, numjobs = 1

```

randread: (groupid=0, jobs=1): err= 0: pid=18741: Mon Dec 28 23:17:11 2026
  read: IOPS=10.8k, BW=42.1MiB/s (44.1MB/s)(421MiB/10001msec)
    slat (nsec): min=4509, max=66354, avg=6066.53, stdev=1728.26
    clat (usec): min=64, max=569, avg=85.43, stdev=14.24
     lat (usec): min=70, max=576, avg=91.49, stdev=15.09
    clat percentiles (usec):
     |  1.00th=[   72],  5.00th=[   73], 10.00th=[   74], 20.00th=[   75],
     | 30.00th=[   76], 40.00th=[   77], 50.00th=[   79], 60.00th=[   83],
     | 70.00th=[   94], 80.00th=[   99], 90.00th=[  103], 95.00th=[  110],
     | 99.00th=[  127], 99.50th=[  133], 99.90th=[  169], 99.95th=[  200],
     | 99.99th=[  262]
   bw (  KiB/s): min=36752, max=46893, per=100.00%, avg=43136.80, stdev=2846.37, samples=20
   iops        : min= 9188, max=11723, avg=10784.15, stdev=711.54, samples=20
  lat (usec)   : 100=84.12%, 250=15.87%, 500=0.02%, 750=0.01%
  cpu          : usr=23.89%, sys=26.87%, ctx=107797, majf=0, minf=36
  IO depths    : 1=100.0%, 2=0.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=107788,0,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=1
randwrite: (groupid=1, jobs=1): err= 0: pid=18749: Mon Dec 28 23:17:11 2026
  write: IOPS=1688, BW=6753KiB/s (6915kB/s)(66.0MiB/10001msec); 0 zone resets
    slat (nsec): min=7934, max=40886, avg=10402.97, stdev=2593.65
    clat (usec): min=348, max=11428, avg=580.03, stdev=381.82
     lat (usec): min=358, max=11439, avg=590.43, stdev=381.91
    clat percentiles (usec):
     |  1.00th=[  388],  5.00th=[  420], 10.00th=[  437], 20.00th=[  465],
     | 30.00th=[  490], 40.00th=[  510], 50.00th=[  529], 60.00th=[  553],
     | 70.00th=[  578], 80.00th=[  619], 90.00th=[  676], 95.00th=[  775],
     | 99.00th=[ 1549], 99.50th=[ 2999], 99.90th=[ 6849], 99.95th=[ 9110],
     | 99.99th=[10683]
   bw (  KiB/s): min= 5968, max= 7238, per=100.00%, avg=6756.85, stdev=262.74, samples=20
   iops        : min= 1492, max= 1809, avg=1689.15, stdev=65.63, samples=20
  lat (usec)   : 500=35.36%, 750=59.00%, 1000=3.50%
  lat (msec)   : 2=1.39%, 4=0.54%, 10=0.21%, 20=0.01%
  cpu          : usr=5.04%, sys=5.16%, ctx=16889, majf=0, minf=36
  IO depths    : 1=100.0%, 2=0.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=0,16885,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=1

Run status group 0 (all jobs):
   READ: bw=42.1MiB/s (44.1MB/s), 42.1MiB/s-42.1MiB/s (44.1MB/s-44.1MB/s), io=421MiB (441MB), run=10001-10001msec

Run status group 1 (all jobs):
  WRITE: bw=6753KiB/s (6915kB/s), 6753KiB/s-6753KiB/s (6915kB/s-6915kB/s), io=66.0MiB (69.2MB), run=10001-10001msec

Disk stats (read/write):
  sda: ios=4/43704, sectors=80/924960, merge=0/66292, ticks=1/8309, in_queue=8311, util=31.17%
```
