[&lt; back](..)

# perftest-file-4k-2-1

2026-12-26 12:29:36

refs/heads/main

[fc0e95a](https://github.com/rawstor/librawstor/commit/fc0e95abbe087e6b0aadb7d52c4ac5a79af9b011)

rw = randread, bs = 4k, iodepth = 2, numjobs = 1

```

randread: (groupid=0, jobs=1): err= 0: pid=16874: Sat Dec 26 12:26:43 2026
  read: IOPS=416k, BW=1627MiB/s (1706MB/s)(15.9GiB/10001msec)
    slat (nsec): min=350, max=41042, avg=447.93, stdev=211.04
    clat (nsec): min=3234, max=95112, avg=4165.67, stdev=667.64
     lat (nsec): min=3675, max=95563, avg=4613.60, stdev=705.28
    clat percentiles (nsec):
     |  1.00th=[ 3664],  5.00th=[ 3824], 10.00th=[ 3888], 20.00th=[ 3984],
     | 30.00th=[ 4016], 40.00th=[ 4080], 50.00th=[ 4128], 60.00th=[ 4128],
     | 70.00th=[ 4192], 80.00th=[ 4256], 90.00th=[ 4384], 95.00th=[ 4448],
     | 99.00th=[ 5216], 99.50th=[ 6304], 99.90th=[13504], 99.95th=[15936],
     | 99.99th=[20352]
   bw (  MiB/s): min= 1618, max= 1644, per=100.00%, avg=1627.59, stdev= 6.41, samples=20
   iops        : min=414416, max=421032, avg=416663.50, stdev=1639.96, samples=20
  lat (usec)   : 4=25.13%, 10=74.45%, 20=0.41%, 50=0.01%, 100=0.01%
  cpu          : usr=39.90%, sys=60.08%, ctx=46, majf=0, minf=36
  IO depths    : 1=0.0%, 2=100.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=4164417,0,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=2
randwrite: (groupid=1, jobs=1): err= 0: pid=16878: Sat Dec 26 12:26:43 2026
  write: IOPS=3224, BW=12.6MiB/s (13.2MB/s)(126MiB/10001msec); 0 zone resets
    slat (nsec): min=451, max=16946, avg=1492.29, stdev=871.01
    clat (usec): min=187, max=201937, avg=617.98, stdev=4760.80
     lat (usec): min=188, max=201939, avg=619.47, stdev=4760.82
    clat percentiles (usec):
     |  1.00th=[   212],  5.00th=[   227], 10.00th=[   241], 20.00th=[   273],
     | 30.00th=[   289], 40.00th=[   306], 50.00th=[   326], 60.00th=[   355],
     | 70.00th=[   392], 80.00th=[   469], 90.00th=[   586], 95.00th=[   717],
     | 99.00th=[  1385], 99.50th=[  5211], 99.90th=[ 71828], 99.95th=[116917],
     | 99.99th=[187696]
   bw (  KiB/s): min= 2472, max=21840, per=100.00%, avg=12904.20, stdev=5535.87, samples=20
   iops        : min=  618, max= 5460, avg=3225.95, stdev=1383.92, samples=20
  lat (usec)   : 250=12.49%, 500=70.97%, 750=12.40%, 1000=2.75%
  lat (msec)   : 2=0.66%, 4=0.20%, 10=0.11%, 20=0.13%, 50=0.14%
  lat (msec)   : 100=0.10%, 250=0.07%
  cpu          : usr=1.64%, sys=2.33%, ctx=33412, majf=0, minf=36
  IO depths    : 1=0.0%, 2=100.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=0,32247,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=2

Run status group 0 (all jobs):
   READ: bw=1627MiB/s (1706MB/s), 1627MiB/s-1627MiB/s (1706MB/s-1706MB/s), io=15.9GiB (17.1GB), run=10001-10001msec

Run status group 1 (all jobs):
  WRITE: bw=12.6MiB/s (13.2MB/s), 12.6MiB/s-12.6MiB/s (13.2MB/s-13.2MB/s), io=126MiB (132MB), run=10001-10001msec

Disk stats (read/write):
  nvme0n1: ios=2/71276, sectors=16/1639744, merge=0/105029, ticks=43/35426, in_queue=35471, util=44.59%
```
