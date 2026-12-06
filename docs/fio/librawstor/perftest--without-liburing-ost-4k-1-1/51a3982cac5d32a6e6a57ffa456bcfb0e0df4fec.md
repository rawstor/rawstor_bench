[&lt; back](..)

# perftest--without-liburing-ost-4k-1-1

2026-12-06 21:20:09

refs/heads/main

[51a3982](https://github.com/rawstor/librawstor/commit/51a3982cac5d32a6e6a57ffa456bcfb0e0df4fec)

rw = randread, bs = 4k, iodepth = 1, numjobs = 1

```

randread: (groupid=0, jobs=1): err= 0: pid=17334: Sun Dec  6 21:19:36 2026
  read: IOPS=13.1k, BW=51.1MiB/s (53.6MB/s)(511MiB/10001msec)
    slat (nsec): min=2003, max=28112, avg=3164.58, stdev=1354.77
    clat (usec): min=56, max=2099, avg=72.56, stdev=14.35
     lat (usec): min=58, max=2107, avg=75.73, stdev=14.94
    clat percentiles (usec):
     |  1.00th=[   59],  5.00th=[   60], 10.00th=[   61], 20.00th=[   62],
     | 30.00th=[   63], 40.00th=[   65], 50.00th=[   68], 60.00th=[   77],
     | 70.00th=[   81], 80.00th=[   84], 90.00th=[   88], 95.00th=[   95],
     | 99.00th=[  110], 99.50th=[  114], 99.90th=[  126], 99.95th=[  133],
     | 99.99th=[  153]
   bw (  KiB/s): min=47640, max=59583, per=100.00%, avg=52369.40, stdev=3044.59, samples=20
   iops        : min=11910, max=14895, avg=13092.25, stdev=761.10, samples=20
  lat (usec)   : 100=96.84%, 250=3.16%, 500=0.01%, 1000=0.01%
  lat (msec)   : 2=0.01%, 4=0.01%
  cpu          : usr=17.87%, sys=25.73%, ctx=130866, majf=0, minf=36
  IO depths    : 1=100.0%, 2=0.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=130856,0,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=1
randwrite: (groupid=1, jobs=1): err= 0: pid=17337: Sun Dec  6 21:19:36 2026
  write: IOPS=2856, BW=11.2MiB/s (11.7MB/s)(112MiB/10001msec); 0 zone resets
    slat (nsec): min=4937, max=35474, avg=7990.44, stdev=2093.31
    clat (usec): min=238, max=1742, avg=340.61, stdev=56.40
     lat (usec): min=243, max=1751, avg=348.60, stdev=56.63
    clat percentiles (usec):
     |  1.00th=[  262],  5.00th=[  273], 10.00th=[  281], 20.00th=[  297],
     | 30.00th=[  314], 40.00th=[  330], 50.00th=[  338], 60.00th=[  351],
     | 70.00th=[  359], 80.00th=[  371], 90.00th=[  392], 95.00th=[  416],
     | 99.00th=[  510], 99.50th=[  586], 99.90th=[  865], 99.95th=[  963],
     | 99.99th=[ 1401]
   bw (  KiB/s): min=10661, max=12080, per=100.00%, avg=11430.80, stdev=355.31, samples=20
   iops        : min= 2665, max= 3020, avg=2857.55, stdev=88.79, samples=20
  lat (usec)   : 250=0.12%, 500=98.78%, 750=0.83%, 1000=0.22%
  lat (msec)   : 2=0.04%
  cpu          : usr=6.28%, sys=7.06%, ctx=28571, majf=0, minf=36
  IO depths    : 1=100.0%, 2=0.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=0,28566,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=1

Run status group 0 (all jobs):
   READ: bw=51.1MiB/s (53.6MB/s), 51.1MiB/s-51.1MiB/s (53.6MB/s-53.6MB/s), io=511MiB (536MB), run=10001-10001msec

Run status group 1 (all jobs):
  WRITE: bw=11.2MiB/s (11.7MB/s), 11.2MiB/s-11.2MiB/s (11.7MB/s-11.7MB/s), io=112MiB (117MB), run=10001-10001msec

Disk stats (read/write):
  sda: ios=0/73752, sectors=0/1670224, merge=0/111474, ticks=0/6828, in_queue=6830, util=25.12%
```
