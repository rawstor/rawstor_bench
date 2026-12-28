[&lt; back](..)

# perftest--without-liburing-ost-4k-2-1

2026-12-28 18:04:56

refs/heads/fix/test-mirror-dynamic-ports

[ab99cf1](https://github.com/rawstor/librawstor/commit/ab99cf175baa5da0cd3162e7e2ea28fef3775fdb)

rw = randread, bs = 4k, iodepth = 2, numjobs = 1

```

randread: (groupid=0, jobs=1): err= 0: pid=19042: Mon Dec 28 18:01:56 2026
  read: IOPS=30.7k, BW=120MiB/s (126MB/s)(1199MiB/10001msec)
    slat (nsec): min=688, max=65313, avg=4052.43, stdev=1431.54
    clat (usec): min=24, max=1276, avg=60.59, stdev=11.98
     lat (usec): min=26, max=1280, avg=64.64, stdev=11.93
    clat percentiles (usec):
     |  1.00th=[   36],  5.00th=[   46], 10.00th=[   49], 20.00th=[   53],
     | 30.00th=[   56], 40.00th=[   58], 50.00th=[   60], 60.00th=[   62],
     | 70.00th=[   64], 80.00th=[   69], 90.00th=[   74], 95.00th=[   81],
     | 99.00th=[   94], 99.50th=[  100], 99.90th=[  119], 99.95th=[  137],
     | 99.99th=[  210]
   bw (  KiB/s): min=115863, max=126861, per=100.00%, avg=122813.60, stdev=3579.99, samples=20
   iops        : min=28965, max=31715, avg=30703.30, stdev=895.09, samples=20
  lat (usec)   : 50=12.64%, 100=86.87%, 250=0.48%, 500=0.01%, 750=0.01%
  lat (usec)   : 1000=0.01%
  lat (msec)   : 2=0.01%
  cpu          : usr=46.66%, sys=30.56%, ctx=132981, majf=0, minf=37
  IO depths    : 1=0.0%, 2=100.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=306891,0,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=2
randwrite: (groupid=1, jobs=1): err= 0: pid=19051: Mon Dec 28 18:01:56 2026
  write: IOPS=3065, BW=12.0MiB/s (12.6MB/s)(120MiB/10001msec); 0 zone resets
    slat (nsec): min=1134, max=60536, avg=8639.31, stdev=3634.96
    clat (usec): min=427, max=4192, avg=642.53, stdev=107.98
     lat (usec): min=433, max=4201, avg=651.17, stdev=108.15
    clat percentiles (usec):
     |  1.00th=[  486],  5.00th=[  519], 10.00th=[  537], 20.00th=[  570],
     | 30.00th=[  586], 40.00th=[  611], 50.00th=[  627], 60.00th=[  652],
     | 70.00th=[  676], 80.00th=[  709], 90.00th=[  750], 95.00th=[  799],
     | 99.00th=[  930], 99.50th=[ 1012], 99.90th=[ 1352], 99.95th=[ 2212],
     | 99.99th=[ 3294]
   bw (  KiB/s): min=11984, max=12601, per=100.00%, avg=12266.45, stdev=203.22, samples=20
   iops        : min= 2996, max= 3150, avg=3066.60, stdev=50.78, samples=20
  lat (usec)   : 500=2.25%, 750=87.27%, 1000=9.93%
  lat (msec)   : 2=0.48%, 4=0.06%, 10=0.01%
  cpu          : usr=8.10%, sys=5.98%, ctx=29725, majf=0, minf=37
  IO depths    : 1=0.0%, 2=100.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=0,30654,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=2

Run status group 0 (all jobs):
   READ: bw=120MiB/s (126MB/s), 120MiB/s-120MiB/s (126MB/s-126MB/s), io=1199MiB (1257MB), run=10001-10001msec

Run status group 1 (all jobs):
  WRITE: bw=12.0MiB/s (12.6MB/s), 12.0MiB/s-12.0MiB/s (12.6MB/s-12.6MB/s), io=120MiB (126MB), run=10001-10001msec

Disk stats (read/write):
  sda: ios=0/76749, sectors=0/1632552, merge=0/122667, ticks=0/18189, in_queue=18190, util=32.63%
```
