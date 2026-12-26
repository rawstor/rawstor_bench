[&lt; back](..)

# perftest--without-liburing-ost-4k-2-1

2026-12-26 12:29:36

refs/heads/main

[fc0e95a](https://github.com/rawstor/librawstor/commit/fc0e95abbe087e6b0aadb7d52c4ac5a79af9b011)

rw = randread, bs = 4k, iodepth = 2, numjobs = 1

```

randread: (groupid=0, jobs=1): err= 0: pid=16895: Sat Dec 26 12:27:24 2026
  read: IOPS=46.9k, BW=183MiB/s (192MB/s)(1833MiB/10001msec)
    slat (nsec): min=445, max=96683, avg=2045.64, stdev=1184.94
    clat (usec): min=17, max=2432, avg=40.31, stdev=19.53
     lat (usec): min=19, max=2435, avg=42.35, stdev=19.43
    clat percentiles (usec):
     |  1.00th=[   21],  5.00th=[   23], 10.00th=[   24], 20.00th=[   26],
     | 30.00th=[   28], 40.00th=[   31], 50.00th=[   39], 60.00th=[   44],
     | 70.00th=[   52], 80.00th=[   55], 90.00th=[   58], 95.00th=[   62],
     | 99.00th=[   74], 99.50th=[   83], 99.90th=[  269], 99.95th=[  314],
     | 99.99th=[  469]
   bw (  KiB/s): min=152464, max=252904, per=100.00%, avg=187816.80, stdev=24739.42, samples=20
   iops        : min=38116, max=63226, avg=46954.10, stdev=6184.78, samples=20
  lat (usec)   : 20=0.41%, 50=67.56%, 100=31.75%, 250=0.16%, 500=0.12%
  lat (usec)   : 750=0.01%, 1000=0.01%
  lat (msec)   : 2=0.01%, 4=0.01%
  cpu          : usr=34.19%, sys=31.48%, ctx=229324, majf=0, minf=36
  IO depths    : 1=0.0%, 2=100.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=469303,0,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=2
randwrite: (groupid=1, jobs=1): err= 0: pid=16907: Sat Dec 26 12:27:24 2026
  write: IOPS=7412, BW=29.0MiB/s (30.4MB/s)(290MiB/10001msec); 0 zone resets
    slat (nsec): min=729, max=43139, avg=5245.65, stdev=3582.83
    clat (usec): min=155, max=1628, avg=263.90, stdev=36.36
     lat (usec): min=159, max=1637, avg=269.14, stdev=36.86
    clat percentiles (usec):
     |  1.00th=[  200],  5.00th=[  215], 10.00th=[  225], 20.00th=[  235],
     | 30.00th=[  245], 40.00th=[  253], 50.00th=[  262], 60.00th=[  269],
     | 70.00th=[  281], 80.00th=[  289], 90.00th=[  306], 95.00th=[  318],
     | 99.00th=[  359], 99.50th=[  392], 99.90th=[  498], 99.95th=[  545],
     | 99.99th=[  955]
   bw (  KiB/s): min=29088, max=30768, per=100.00%, avg=29668.35, stdev=470.97, samples=20
   iops        : min= 7272, max= 7692, avg=7417.00, stdev=117.79, samples=20
  lat (usec)   : 250=36.87%, 500=63.04%, 750=0.08%, 1000=0.01%
  lat (msec)   : 2=0.01%
  cpu          : usr=10.87%, sys=7.32%, ctx=41744, majf=0, minf=36
  IO depths    : 1=0.0%, 2=100.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=0,74137,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=2

Run status group 0 (all jobs):
   READ: bw=183MiB/s (192MB/s), 183MiB/s-183MiB/s (192MB/s-192MB/s), io=1833MiB (1922MB), run=10001-10001msec

Run status group 1 (all jobs):
  WRITE: bw=29.0MiB/s (30.4MB/s), 29.0MiB/s-29.0MiB/s (30.4MB/s-30.4MB/s), io=290MiB (304MB), run=10001-10001msec

Disk stats (read/write):
    dm-0: ios=0/390573, sectors=0/3124584, merge=0/0, ticks=0/63857, in_queue=63857, util=28.25%, aggrios=0/114364, aggsectors=0/1791572, aggrmerge=0/109582, aggrticks=0/3607, aggrin_queue=3607, aggrutil=22.63%
  nvme0n1: ios=0/0, sectors=0/0, merge=0/0, ticks=0/0, in_queue=0, util=0.00%
  nvme1n1: ios=0/228729, sectors=0/3583144, merge=0/219164, ticks=0/7214, in_queue=7214, util=22.63%
```
