[&lt; back](..)

# perftest-file-4k-2-1

2026-12-12 22:56:56

refs/heads/add/mds-reconfiguration-plans

[1eb3f95](https://github.com/rawstor/librawstor/commit/1eb3f9585c2efde3d63afb499bbaa4e448fa47fc)

rw = randread, bs = 4k, iodepth = 2, numjobs = 1

```

randread: (groupid=0, jobs=1): err= 0: pid=16933: Sat Dec 12 22:55:41 2026
  read: IOPS=623k, BW=2434MiB/s (2552MB/s)(23.8GiB/10001msec)
    slat (nsec): min=220, max=163997, avg=272.92, stdev=173.29
    clat (nsec): min=2353, max=249045, avg=2807.81, stdev=666.22
     lat (nsec): min=2634, max=249296, avg=3080.73, stdev=691.48
    clat percentiles (nsec):
     |  1.00th=[ 2576],  5.00th=[ 2608], 10.00th=[ 2640], 20.00th=[ 2672],
     | 30.00th=[ 2704], 40.00th=[ 2736], 50.00th=[ 2768], 60.00th=[ 2800],
     | 70.00th=[ 2832], 80.00th=[ 2864], 90.00th=[ 2960], 95.00th=[ 2992],
     | 99.00th=[ 3504], 99.50th=[ 4192], 99.90th=[ 9920], 99.95th=[10560],
     | 99.99th=[14784]
   bw (  MiB/s): min= 2320, max= 2481, per=100.00%, avg=2434.29, stdev=44.63, samples=20
   iops        : min=594156, max=635372, avg=623178.80, stdev=11424.69, samples=20
  lat (usec)   : 4=99.44%, 10=0.47%, 20=0.09%, 50=0.01%, 100=0.01%
  lat (usec)   : 250=0.01%
  cpu          : usr=38.72%, sys=61.26%, ctx=74, majf=0, minf=36
  IO depths    : 1=0.0%, 2=100.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=6230438,0,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=2
randwrite: (groupid=1, jobs=1): err= 0: pid=16938: Sat Dec 12 22:55:41 2026
  write: IOPS=5689, BW=22.2MiB/s (23.3MB/s)(222MiB/10001msec); 0 zone resets
    slat (nsec): min=300, max=18839, avg=636.83, stdev=379.22
    clat (usec): min=203, max=7169, avg=350.59, stdev=124.27
     lat (usec): min=203, max=7170, avg=351.23, stdev=124.26
    clat percentiles (usec):
     |  1.00th=[  227],  5.00th=[  241], 10.00th=[  251], 20.00th=[  269],
     | 30.00th=[  285], 40.00th=[  302], 50.00th=[  318], 60.00th=[  343],
     | 70.00th=[  371], 80.00th=[  408], 90.00th=[  498], 95.00th=[  553],
     | 99.00th=[  668], 99.50th=[  758], 99.90th=[ 1614], 99.95th=[ 1991],
     | 99.99th=[ 2474]
   bw (  KiB/s): min=19919, max=23936, per=100.00%, avg=22765.95, stdev=910.55, samples=20
   iops        : min= 4979, max= 5984, avg=5691.40, stdev=227.75, samples=20
  lat (usec)   : 250=9.16%, 500=80.98%, 750=9.35%, 1000=0.25%
  lat (msec)   : 2=0.22%, 4=0.04%, 10=0.01%
  cpu          : usr=1.15%, sys=3.60%, ctx=62148, majf=0, minf=36
  IO depths    : 1=0.0%, 2=100.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=0,56896,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=2

Run status group 0 (all jobs):
   READ: bw=2434MiB/s (2552MB/s), 2434MiB/s-2434MiB/s (2552MB/s-2552MB/s), io=23.8GiB (25.5GB), run=10001-10001msec

Run status group 1 (all jobs):
  WRITE: bw=22.2MiB/s (23.3MB/s), 22.2MiB/s-22.2MiB/s (23.3MB/s-23.3MB/s), io=222MiB (233MB), run=10001-10001msec

Disk stats (read/write):
  nvme0n1: ios=1/130571, sectors=8/2878144, merge=0/203453, ticks=10/22572, in_queue=22584, util=39.74%
```
