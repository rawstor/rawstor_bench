[&lt; back](..)

# perftest-ost-4k-1-1

2026-12-15 15:25:46

refs/heads/add/reconstruct-membership

[6ee68d2](https://github.com/rawstor/librawstor/commit/6ee68d2c3fcae99bbb0ccf69813bac2a2defad5d)

rw = randread, bs = 4k, iodepth = 1, numjobs = 1

```

randread: (groupid=0, jobs=1): err= 0: pid=16870: Tue Dec 15 15:24:35 2026
  read: IOPS=20.3k, BW=79.3MiB/s (83.1MB/s)(793MiB/10001msec)
    slat (nsec): min=1729, max=36540, avg=2164.99, stdev=717.66
    clat (usec): min=27, max=980, avg=46.69, stdev=12.57
     lat (usec): min=30, max=983, avg=48.85, stdev=12.61
    clat percentiles (usec):
     |  1.00th=[   31],  5.00th=[   32], 10.00th=[   34], 20.00th=[   36],
     | 30.00th=[   38], 40.00th=[   40], 50.00th=[   43], 60.00th=[   50],
     | 70.00th=[   52], 80.00th=[   59], 90.00th=[   66], 95.00th=[   69],
     | 99.00th=[   77], 99.50th=[   83], 99.90th=[   94], 99.95th=[  103],
     | 99.99th=[  133]
   bw (  KiB/s): min=57819, max=101616, per=100.00%, avg=81237.00, stdev=12665.78, samples=20
   iops        : min=14454, max=25404, avg=20309.15, stdev=3166.46, samples=20
  lat (usec)   : 50=61.82%, 100=38.12%, 250=0.06%, 1000=0.01%
  cpu          : usr=19.52%, sys=20.52%, ctx=202996, majf=0, minf=36
  IO depths    : 1=100.0%, 2=0.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=202992,0,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=1
randwrite: (groupid=1, jobs=1): err= 0: pid=16875: Tue Dec 15 15:24:35 2026
  write: IOPS=1652, BW=6611KiB/s (6769kB/s)(64.6MiB/10001msec); 0 zone resets
    slat (nsec): min=2553, max=39004, avg=3869.84, stdev=1513.17
    clat (usec): min=372, max=42023, avg=600.55, stdev=470.93
     lat (usec): min=375, max=42027, avg=604.42, stdev=470.96
    clat percentiles (usec):
     |  1.00th=[  441],  5.00th=[  478], 10.00th=[  498], 20.00th=[  523],
     | 30.00th=[  537], 40.00th=[  553], 50.00th=[  570], 60.00th=[  586],
     | 70.00th=[  603], 80.00th=[  627], 90.00th=[  676], 95.00th=[  750],
     | 99.00th=[ 1074], 99.50th=[ 1287], 99.90th=[ 4686], 99.95th=[ 7701],
     | 99.99th=[22414]
   bw (  KiB/s): min= 5152, max= 7392, per=100.00%, avg=6613.65, stdev=497.52, samples=20
   iops        : min= 1288, max= 1848, avg=1653.35, stdev=124.35, samples=20
  lat (usec)   : 500=11.32%, 750=83.84%, 1000=3.42%
  lat (msec)   : 2=1.23%, 4=0.07%, 10=0.08%, 20=0.02%, 50=0.01%
  cpu          : usr=1.89%, sys=2.74%, ctx=16528, majf=0, minf=36
  IO depths    : 1=100.0%, 2=0.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=0,16528,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=1

Run status group 0 (all jobs):
   READ: bw=79.3MiB/s (83.1MB/s), 79.3MiB/s-79.3MiB/s (83.1MB/s-83.1MB/s), io=793MiB (831MB), run=10001-10001msec

Run status group 1 (all jobs):
  WRITE: bw=6611KiB/s (6769kB/s), 6611KiB/s-6611KiB/s (6769kB/s-6769kB/s), io=64.6MiB (67.7MB), run=10001-10001msec

Disk stats (read/write):
  nvme0n1: ios=2/41967, sectors=16/1034016, merge=0/63195, ticks=0/18401, in_queue=18402, util=35.54%
```
