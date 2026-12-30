[&lt; back](..)

# perftest-ost-4k-2-1

2026-12-30 13:01:33

refs/heads/main

[ed84c5e](https://github.com/rawstor/librawstor/commit/ed84c5edef197cdd2bd0e76bc0bdbe9bcff184e3)

rw = randread, bs = 4k, iodepth = 2, numjobs = 1

```

randread: (groupid=0, jobs=1): err= 0: pid=3024: Wed Dec 30 13:00:33 2026
  read: IOPS=38.3k, BW=150MiB/s (157MB/s)(1497MiB/10001msec)
    slat (nsec): min=489, max=78042, avg=2389.71, stdev=1107.74
    clat (usec): min=17, max=1302, avg=49.48, stdev=15.59
     lat (usec): min=18, max=1305, avg=51.86, stdev=15.27
    clat percentiles (usec):
     |  1.00th=[   19],  5.00th=[   20], 10.00th=[   28], 20.00th=[   40],
     | 30.00th=[   45], 40.00th=[   47], 50.00th=[   51], 60.00th=[   54],
     | 70.00th=[   57], 80.00th=[   63], 90.00th=[   67], 95.00th=[   71],
     | 99.00th=[   81], 99.50th=[   86], 99.90th=[  101], 99.95th=[  116],
     | 99.99th=[  165]
   bw (  KiB/s): min=138592, max=185563, per=100.00%, avg=153345.65, stdev=12617.83, samples=20
   iops        : min=34648, max=46390, avg=38336.30, stdev=3154.32, samples=20
  lat (usec)   : 20=6.01%, 50=42.29%, 100=51.59%, 250=0.11%, 500=0.01%
  lat (usec)   : 750=0.01%, 1000=0.01%
  lat (msec)   : 2=0.01%
  cpu          : usr=31.66%, sys=27.64%, ctx=171553, majf=0, minf=36
  IO depths    : 1=0.0%, 2=100.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=383172,0,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=2
randwrite: (groupid=1, jobs=1): err= 0: pid=3028: Wed Dec 30 13:00:33 2026
  write: IOPS=2669, BW=10.4MiB/s (10.9MB/s)(104MiB/10001msec); 0 zone resets
    slat (nsec): min=724, max=60411, avg=5430.46, stdev=3035.17
    clat (usec): min=364, max=20869, avg=743.01, stdev=1049.54
     lat (usec): min=369, max=20875, avg=748.44, stdev=1049.46
    clat percentiles (usec):
     |  1.00th=[  449],  5.00th=[  498], 10.00th=[  529], 20.00th=[  562],
     | 30.00th=[  586], 40.00th=[  611], 50.00th=[  635], 60.00th=[  660],
     | 70.00th=[  693], 80.00th=[  750], 90.00th=[  889], 95.00th=[  979],
     | 99.00th=[ 1237], 99.50th=[ 5604], 99.90th=[19006], 99.95th=[19792],
     | 99.99th=[20841]
   bw (  KiB/s): min=10112, max=11342, per=100.00%, avg=10682.70, stdev=293.69, samples=20
   iops        : min= 2528, max= 2835, avg=2670.60, stdev=73.32, samples=20
  lat (usec)   : 500=5.37%, 750=74.27%, 1000=16.20%
  lat (msec)   : 2=3.52%, 4=0.09%, 10=0.10%, 20=0.41%, 50=0.04%
  cpu          : usr=4.16%, sys=4.36%, ctx=24723, majf=0, minf=36
  IO depths    : 1=0.0%, 2=100.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=0,26698,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=2

Run status group 0 (all jobs):
   READ: bw=150MiB/s (157MB/s), 150MiB/s-150MiB/s (157MB/s-157MB/s), io=1497MiB (1569MB), run=10001-10001msec

Run status group 1 (all jobs):
  WRITE: bw=10.4MiB/s (10.9MB/s), 10.4MiB/s-10.4MiB/s (10.9MB/s-10.9MB/s), io=104MiB (109MB), run=10001-10001msec

Disk stats (read/write):
  nvme0n1: ios=5/70451, sectors=40/3579712, merge=0/98346, ticks=9/193835, in_queue=193848, util=47.39%
```
