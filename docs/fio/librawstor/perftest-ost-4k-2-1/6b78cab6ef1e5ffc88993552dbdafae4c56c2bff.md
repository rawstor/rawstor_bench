[&lt; back](..)

# perftest-ost-4k-2-1

2026-12-23 21:28:50

refs/heads/add/s3-gateway-design

[6b78cab](https://github.com/rawstor/librawstor/commit/6b78cab6ef1e5ffc88993552dbdafae4c56c2bff)

rw = randread, bs = 4k, iodepth = 2, numjobs = 1

```

randread: (groupid=0, jobs=1): err= 0: pid=17041: Wed Dec 23 21:17:46 2026
  read: IOPS=53.8k, BW=210MiB/s (221MB/s)(2103MiB/10001msec)
    slat (nsec): min=611, max=43354, avg=1913.82, stdev=598.45
    clat (usec): min=22, max=1179, avg=34.95, stdev= 8.23
     lat (usec): min=24, max=1183, avg=36.86, stdev= 8.34
    clat percentiles (usec):
     |  1.00th=[   24],  5.00th=[   24], 10.00th=[   25], 20.00th=[   30],
     | 30.00th=[   33], 40.00th=[   35], 50.00th=[   36], 60.00th=[   37],
     | 70.00th=[   38], 80.00th=[   40], 90.00th=[   43], 95.00th=[   48],
     | 99.00th=[   58], 99.50th=[   61], 99.90th=[   73], 99.95th=[   80],
     | 99.99th=[  112]
   bw (  KiB/s): min=194936, max=224784, per=100.00%, avg=215508.65, stdev=11113.42, samples=20
   iops        : min=48734, max=56196, avg=53877.20, stdev=2778.49, samples=20
  lat (usec)   : 50=96.86%, 100=3.13%, 250=0.01%, 500=0.01%, 750=0.01%
  lat (usec)   : 1000=0.01%
  lat (msec)   : 2=0.01%
  cpu          : usr=33.49%, sys=52.05%, ctx=204894, majf=0, minf=40
  IO depths    : 1=0.0%, 2=100.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=538490,0,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=2
randwrite: (groupid=1, jobs=1): err= 0: pid=17047: Wed Dec 23 21:17:46 2026
  write: IOPS=2448, BW=9796KiB/s (10.0MB/s)(95.7MiB/10009msec); 0 zone resets
    slat (nsec): min=822, max=97373, avg=6384.01, stdev=2237.86
    clat (usec): min=256, max=137580, avg=809.30, stdev=3362.31
     lat (usec): min=262, max=137587, avg=815.68, stdev=3362.36
    clat percentiles (usec):
     |  1.00th=[   289],  5.00th=[   310], 10.00th=[   326], 20.00th=[   343],
     | 30.00th=[   359], 40.00th=[   371], 50.00th=[   383], 60.00th=[   400],
     | 70.00th=[   429], 80.00th=[   498], 90.00th=[   619], 95.00th=[  1045],
     | 99.00th=[ 13960], 99.50th=[ 16909], 99.90th=[ 41157], 99.95th=[ 72877],
     | 99.99th=[119014]
   bw (  KiB/s): min= 5952, max=11976, per=100.00%, avg=9807.50, stdev=1528.85, samples=20
   iops        : min= 1488, max= 2994, avg=2451.80, stdev=382.21, samples=20
  lat (usec)   : 500=80.36%, 750=12.77%, 1000=1.71%
  lat (msec)   : 2=2.02%, 4=0.72%, 10=0.96%, 20=1.10%, 50=0.27%
  lat (msec)   : 100=0.07%, 250=0.02%
  cpu          : usr=4.52%, sys=5.27%, ctx=23374, majf=0, minf=36
  IO depths    : 1=0.0%, 2=100.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=0,24510,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=2

Run status group 0 (all jobs):
   READ: bw=210MiB/s (221MB/s), 210MiB/s-210MiB/s (221MB/s-221MB/s), io=2103MiB (2206MB), run=10001-10001msec

Run status group 1 (all jobs):
  WRITE: bw=9796KiB/s (10.0MB/s), 9796KiB/s-9796KiB/s (10.0MB/s-10.0MB/s), io=95.7MiB (100MB), run=10009-10009msec

Disk stats (read/write):
  nvme0n1: ios=1/60304, sectors=8/1501136, merge=0/98228, ticks=1/37605, in_queue=37606, util=42.31%
```
