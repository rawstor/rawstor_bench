[&lt; back](..)

# perftest--without-liburing-ost-4k-2-1

2026-12-28 23:33:37

refs/heads/perf/sendmsg-zc

[24ef7c6](https://github.com/rawstor/librawstor/commit/24ef7c6bbb6120d9fc35a15b9bc4e5ddef1ec7c7)

rw = randread, bs = 4k, iodepth = 2, numjobs = 1

```

randread: (groupid=0, jobs=1): err= 0: pid=18774: Mon Dec 28 23:27:00 2026
  read: IOPS=19.3k, BW=75.3MiB/s (79.0MB/s)(753MiB/10001msec)
    slat (nsec): min=871, max=90869, avg=6742.96, stdev=2750.63
    clat (usec): min=43, max=1242, avg=95.83, stdev=21.28
     lat (usec): min=47, max=1249, avg=102.58, stdev=21.70
    clat percentiles (usec):
     |  1.00th=[   49],  5.00th=[   63], 10.00th=[   74], 20.00th=[   82],
     | 30.00th=[   86], 40.00th=[   92], 50.00th=[   96], 60.00th=[  100],
     | 70.00th=[  104], 80.00th=[  111], 90.00th=[  121], 95.00th=[  129],
     | 99.00th=[  151], 99.50th=[  161], 99.90th=[  184], 99.95th=[  194],
     | 99.99th=[  314]
   bw (  KiB/s): min=70028, max=83799, per=100.00%, avg=77180.90, stdev=3633.30, samples=20
   iops        : min=17507, max=20949, avg=19295.10, stdev=908.25, samples=20
  lat (usec)   : 50=1.66%, 100=60.06%, 250=38.27%, 500=0.01%, 750=0.01%
  lat (usec)   : 1000=0.01%
  lat (msec)   : 2=0.01%
  cpu          : usr=41.72%, sys=39.12%, ctx=76198, majf=0, minf=46
  IO depths    : 1=0.0%, 2=100.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=192867,0,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=2
randwrite: (groupid=1, jobs=1): err= 0: pid=18783: Mon Dec 28 23:27:00 2026
  write: IOPS=3627, BW=14.2MiB/s (14.9MB/s)(142MiB/10001msec); 0 zone resets
    slat (nsec): min=1142, max=69379, avg=12677.19, stdev=4438.59
    clat (usec): min=346, max=11691, avg=536.82, stdev=281.92
     lat (usec): min=357, max=11702, avg=549.50, stdev=281.89
    clat percentiles (usec):
     |  1.00th=[  404],  5.00th=[  429], 10.00th=[  441], 20.00th=[  461],
     | 30.00th=[  478], 40.00th=[  494], 50.00th=[  510], 60.00th=[  523],
     | 70.00th=[  537], 80.00th=[  562], 90.00th=[  603], 95.00th=[  660],
     | 99.00th=[ 1012], 99.50th=[ 1745], 99.90th=[ 4490], 99.95th=[ 7635],
     | 99.99th=[10290]
   bw (  KiB/s): min=13504, max=15016, per=100.00%, avg=14515.35, stdev=402.98, samples=20
   iops        : min= 3376, max= 3754, avg=3628.80, stdev=100.71, samples=20
  lat (usec)   : 500=44.12%, 750=53.56%, 1000=1.31%
  lat (msec)   : 2=0.57%, 4=0.33%, 10=0.10%, 20=0.01%
  cpu          : usr=12.29%, sys=13.26%, ctx=33561, majf=0, minf=37
  IO depths    : 1=0.0%, 2=100.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=0,36275,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=2

Run status group 0 (all jobs):
   READ: bw=75.3MiB/s (79.0MB/s), 75.3MiB/s-75.3MiB/s (79.0MB/s-79.0MB/s), io=753MiB (790MB), run=10001-10001msec

Run status group 1 (all jobs):
  WRITE: bw=14.2MiB/s (14.9MB/s), 14.2MiB/s-14.2MiB/s (14.9MB/s-14.9MB/s), io=142MiB (149MB), run=10001-10001msec

Disk stats (read/write):
  sda: ios=1/90581, sectors=8/1853840, merge=0/135286, ticks=0/12333, in_queue=12335, util=29.79%
```
