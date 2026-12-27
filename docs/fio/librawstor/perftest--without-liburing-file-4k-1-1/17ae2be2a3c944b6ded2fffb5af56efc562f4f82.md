[&lt; back](..)

# perftest--without-liburing-file-4k-1-1

2026-12-27 23:41:20

refs/heads/worktree-fix-tests-nofile-limit

[17ae2be](https://github.com/rawstor/librawstor/commit/17ae2be2a3c944b6ded2fffb5af56efc562f4f82)

rw = randread, bs = 4k, iodepth = 1, numjobs = 1

```

randread: (groupid=0, jobs=1): err= 0: pid=18080: Sun Dec 27 23:00:10 2026
  read: IOPS=251k, BW=980MiB/s (1028MB/s)(9803MiB/10001msec)
    slat (nsec): min=1332, max=46010, avg=1519.66, stdev=378.72
    clat (nsec): min=1743, max=77306, avg=2248.68, stdev=476.29
     lat (nsec): min=3214, max=78829, avg=3768.33, stdev=615.77
    clat percentiles (nsec):
     |  1.00th=[ 2008],  5.00th=[ 2040], 10.00th=[ 2064], 20.00th=[ 2128],
     | 30.00th=[ 2160], 40.00th=[ 2192], 50.00th=[ 2224], 60.00th=[ 2256],
     | 70.00th=[ 2288], 80.00th=[ 2320], 90.00th=[ 2384], 95.00th=[ 2448],
     | 99.00th=[ 2672], 99.50th=[ 2928], 99.90th=[10560], 99.95th=[11456],
     | 99.99th=[15680]
   bw (  KiB/s): min=993840, max=1009728, per=100.00%, avg=1004328.75, stdev=3791.68, samples=20
   iops        : min=248460, max=252432, avg=251082.10, stdev=947.87, samples=20
  lat (usec)   : 2=0.89%, 4=98.84%, 10=0.07%, 20=0.20%, 50=0.01%
  lat (usec)   : 100=0.01%
  cpu          : usr=41.49%, sys=58.49%, ctx=58, majf=0, minf=36
  IO depths    : 1=100.0%, 2=0.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=2509492,0,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=1
randwrite: (groupid=1, jobs=1): err= 0: pid=18087: Sun Dec 27 23:00:10 2026
  write: IOPS=2669, BW=10.4MiB/s (10.9MB/s)(104MiB/10001msec); 0 zone resets
    slat (nsec): min=1833, max=25889, avg=2838.31, stdev=984.01
    clat (usec): min=195, max=51357, avg=371.13, stdev=1305.69
     lat (usec): min=198, max=51359, avg=373.97, stdev=1305.70
    clat percentiles (usec):
     |  1.00th=[  215],  5.00th=[  225], 10.00th=[  233], 20.00th=[  253],
     | 30.00th=[  269], 40.00th=[  281], 50.00th=[  289], 60.00th=[  297],
     | 70.00th=[  310], 80.00th=[  322], 90.00th=[  351], 95.00th=[  388],
     | 99.00th=[ 1012], 99.50th=[ 3326], 99.90th=[23200], 99.95th=[30016],
     | 99.99th=[48497]
   bw (  KiB/s): min= 6688, max=14328, per=100.00%, avg=10681.20, stdev=2220.57, samples=20
   iops        : min= 1672, max= 3582, avg=2670.25, stdev=555.14, samples=20
  lat (usec)   : 250=18.53%, 500=79.33%, 750=0.85%, 1000=0.27%
  lat (msec)   : 2=0.42%, 4=0.17%, 10=0.18%, 20=0.12%, 50=0.12%
  lat (msec)   : 100=0.01%
  cpu          : usr=1.73%, sys=2.13%, ctx=26699, majf=0, minf=36
  IO depths    : 1=100.0%, 2=0.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=0,26695,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=1

Run status group 0 (all jobs):
   READ: bw=980MiB/s (1028MB/s), 980MiB/s-980MiB/s (1028MB/s-1028MB/s), io=9803MiB (10.3GB), run=10001-10001msec

Run status group 1 (all jobs):
  WRITE: bw=10.4MiB/s (10.9MB/s), 10.4MiB/s-10.4MiB/s (10.9MB/s-10.9MB/s), io=104MiB (109MB), run=10001-10001msec

Disk stats (read/write):
  nvme0n1: ios=16/68444, sectors=544/1422904, merge=0/103417, ticks=9/10538, in_queue=10548, util=38.71%
```
