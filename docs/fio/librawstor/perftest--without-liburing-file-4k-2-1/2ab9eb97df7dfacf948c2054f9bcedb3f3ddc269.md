[&lt; back](..)

# perftest--without-liburing-file-4k-2-1

2026-12-16 14:06:03

refs/heads/rawlogstore/02-primitives

[2ab9eb9](https://github.com/rawstor/librawstor/commit/2ab9eb97df7dfacf948c2054f9bcedb3f3ddc269)

rw = randread, bs = 4k, iodepth = 2, numjobs = 1

```

randread: (groupid=0, jobs=1): err= 0: pid=17276: Wed Dec 16 13:57:45 2026
  read: IOPS=384k, BW=1502MiB/s (1575MB/s)(14.7GiB/10001msec)
    slat (nsec): min=378, max=69345, avg=569.36, stdev=267.86
    clat (usec): min=2, max=132, avg= 4.43, stdev= 1.36
     lat (usec): min=2, max=133, avg= 5.00, stdev= 1.38
    clat percentiles (nsec):
     |  1.00th=[ 2736],  5.00th=[ 2896], 10.00th=[ 3056], 20.00th=[ 3600],
     | 30.00th=[ 3952], 40.00th=[ 4128], 50.00th=[ 4256], 60.00th=[ 4384],
     | 70.00th=[ 4576], 80.00th=[ 4832], 90.00th=[ 5728], 95.00th=[ 7072],
     | 99.00th=[ 7840], 99.50th=[11968], 99.90th=[16768], 99.95th=[19328],
     | 99.99th=[24448]
   bw (  MiB/s): min= 1459, max= 1539, per=100.00%, avg=1502.80, stdev=29.05, samples=20
   iops        : min=373535, max=394068, avg=384716.20, stdev=7436.95, samples=20
  lat (usec)   : 4=32.08%, 10=67.32%, 20=0.56%, 50=0.04%, 100=0.01%
  lat (usec)   : 250=0.01%
  cpu          : usr=57.18%, sys=42.80%, ctx=74, majf=0, minf=36
  IO depths    : 1=0.0%, 2=100.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=3844853,0,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=2
randwrite: (groupid=1, jobs=1): err= 0: pid=17277: Wed Dec 16 13:57:45 2026
  write: IOPS=2238, BW=8954KiB/s (9169kB/s)(87.4MiB/10001msec); 0 zone resets
    slat (nsec): min=609, max=39130, avg=1834.63, stdev=2024.74
    clat (usec): min=326, max=4968, avg=890.88, stdev=230.97
     lat (usec): min=328, max=4968, avg=892.72, stdev=230.81
    clat percentiles (usec):
     |  1.00th=[  379],  5.00th=[  437], 10.00th=[  537], 20.00th=[  799],
     | 30.00th=[  832], 40.00th=[  857], 50.00th=[  881], 60.00th=[  906],
     | 70.00th=[  938], 80.00th=[  988], 90.00th=[ 1221], 95.00th=[ 1336],
     | 99.00th=[ 1500], 99.50th=[ 1582], 99.90th=[ 1942], 99.95th=[ 2180],
     | 99.99th=[ 3294]
   bw (  KiB/s): min= 8440, max= 9288, per=100.00%, avg=8957.45, stdev=215.19, samples=20
   iops        : min= 2110, max= 2322, avg=2239.30, stdev=53.81, samples=20
  lat (usec)   : 500=9.21%, 750=3.35%, 1000=69.83%
  lat (msec)   : 2=17.53%, 4=0.07%, 10=0.01%
  cpu          : usr=1.80%, sys=7.68%, ctx=44918, majf=0, minf=36
  IO depths    : 1=0.0%, 2=100.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=0,22386,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=2

Run status group 0 (all jobs):
   READ: bw=1502MiB/s (1575MB/s), 1502MiB/s-1502MiB/s (1575MB/s-1575MB/s), io=14.7GiB (15.7GB), run=10001-10001msec

Run status group 1 (all jobs):
  WRITE: bw=8954KiB/s (9169kB/s), 8954KiB/s-8954KiB/s (9169kB/s-9169kB/s), io=87.4MiB (91.7MB), run=10001-10001msec

Disk stats (read/write):
  sda: ios=0/57350, sectors=0/1348912, merge=0/86271, ticks=0/27057, in_queue=27058, util=42.69%
```
