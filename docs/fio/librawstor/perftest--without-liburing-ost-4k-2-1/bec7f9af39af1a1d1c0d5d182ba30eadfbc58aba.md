[&lt; back](..)

# perftest--without-liburing-ost-4k-2-1

2026-12-20 10:44:37

refs/heads/add/object-migrate

[bec7f9a](https://github.com/rawstor/librawstor/commit/bec7f9af39af1a1d1c0d5d182ba30eadfbc58aba)

rw = randread, bs = 4k, iodepth = 2, numjobs = 1

```

randread: (groupid=0, jobs=1): err= 0: pid=16890: Sun Dec 20 10:43:53 2026
  read: IOPS=17.3k, BW=67.5MiB/s (70.8MB/s)(675MiB/10001msec)
    slat (nsec): min=741, max=101589, avg=5951.03, stdev=2448.17
    clat (usec): min=43, max=2766, avg=108.51, stdev=24.94
     lat (usec): min=47, max=2773, avg=114.47, stdev=25.07
    clat percentiles (usec):
     |  1.00th=[   72],  5.00th=[   85], 10.00th=[   89], 20.00th=[   95],
     | 30.00th=[   99], 40.00th=[  103], 50.00th=[  108], 60.00th=[  112],
     | 70.00th=[  117], 80.00th=[  122], 90.00th=[  130], 95.00th=[  137],
     | 99.00th=[  155], 99.50th=[  165], 99.90th=[  190], 99.95th=[  212],
     | 99.99th=[  898]
   bw (  KiB/s): min=67304, max=72096, per=100.00%, avg=69146.70, stdev=1208.60, samples=20
   iops        : min=16826, max=18024, avg=17286.65, stdev=302.16, samples=20
  lat (usec)   : 50=0.03%, 100=32.49%, 250=67.46%, 500=0.01%, 750=0.01%
  lat (usec)   : 1000=0.01%
  lat (msec)   : 2=0.01%, 4=0.01%
  cpu          : usr=36.79%, sys=38.44%, ctx=89475, majf=0, minf=49
  IO depths    : 1=0.0%, 2=100.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=172783,0,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=2
randwrite: (groupid=1, jobs=1): err= 0: pid=16895: Sun Dec 20 10:43:53 2026
  write: IOPS=3120, BW=12.2MiB/s (12.8MB/s)(122MiB/10001msec); 0 zone resets
    slat (nsec): min=1022, max=51606, avg=9649.45, stdev=3837.45
    clat (usec): min=328, max=17491, avg=629.55, stdev=432.13
     lat (usec): min=338, max=17508, avg=639.20, stdev=431.94
    clat percentiles (usec):
     |  1.00th=[  375],  5.00th=[  404], 10.00th=[  424], 20.00th=[  453],
     | 30.00th=[  478], 40.00th=[  506], 50.00th=[  545], 60.00th=[  627],
     | 70.00th=[  709], 80.00th=[  766], 90.00th=[  840], 95.00th=[  922],
     | 99.00th=[ 1254], 99.50th=[ 3130], 99.90th=[ 5800], 99.95th=[ 8455],
     | 99.99th=[15926]
   bw (  KiB/s): min=11655, max=13320, per=100.00%, avg=12487.25, stdev=429.01, samples=20
   iops        : min= 2913, max= 3330, avg=3121.75, stdev=107.31, samples=20
  lat (usec)   : 500=37.73%, 750=39.27%, 1000=20.12%
  lat (msec)   : 2=2.32%, 4=0.31%, 10=0.21%, 20=0.04%
  cpu          : usr=8.75%, sys=8.88%, ctx=26403, majf=0, minf=36
  IO depths    : 1=0.0%, 2=100.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=0,31207,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=2

Run status group 0 (all jobs):
   READ: bw=67.5MiB/s (70.8MB/s), 67.5MiB/s-67.5MiB/s (70.8MB/s-70.8MB/s), io=675MiB (708MB), run=10001-10001msec

Run status group 1 (all jobs):
  WRITE: bw=12.2MiB/s (12.8MB/s), 12.2MiB/s-12.2MiB/s (12.8MB/s-12.8MB/s), io=122MiB (128MB), run=10001-10001msec

Disk stats (read/write):
  sda: ios=0/75396, sectors=0/1727752, merge=0/112216, ticks=0/11638, in_queue=11637, util=30.48%
```
