[&lt; back](..)

# perftest-ost-4k-1-1

2026-12-26 20:57:23

refs/heads/add/register-user-data

[9fa94a3](https://github.com/rawstor/librawstor/commit/9fa94a3a3b7eaa0937caaaf575afdc82e0e8ad91)

rw = randread, bs = 4k, iodepth = 1, numjobs = 1

```

randread: (groupid=0, jobs=1): err= 0: pid=16875: Sat Dec 26 20:55:30 2026
  read: IOPS=30.8k, BW=120MiB/s (126MB/s)(1204MiB/10001msec)
    slat (nsec): min=1108, max=36128, avg=1476.93, stdev=778.58
    clat (usec): min=15, max=897, avg=30.73, stdev=13.50
     lat (usec): min=16, max=899, avg=32.21, stdev=13.54
    clat percentiles (usec):
     |  1.00th=[   17],  5.00th=[   17], 10.00th=[   17], 20.00th=[   17],
     | 30.00th=[   18], 40.00th=[   20], 50.00th=[   36], 60.00th=[   42],
     | 70.00th=[   42], 80.00th=[   43], 90.00th=[   45], 95.00th=[   47],
     | 99.00th=[   58], 99.50th=[   63], 99.90th=[   74], 99.95th=[   87],
     | 99.99th=[  174]
   bw (  KiB/s): min=89368, max=159896, per=100.00%, avg=123344.05, stdev=20095.29, samples=20
   iops        : min=22342, max=39974, avg=30835.85, stdev=5023.68, samples=20
  lat (usec)   : 20=41.62%, 50=55.06%, 100=3.28%, 250=0.03%, 500=0.01%
  lat (usec)   : 750=0.01%, 1000=0.01%
  cpu          : usr=19.39%, sys=27.61%, ctx=308173, majf=0, minf=36
  IO depths    : 1=100.0%, 2=0.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=308170,0,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=1
randwrite: (groupid=1, jobs=1): err= 0: pid=16877: Sat Dec 26 20:55:30 2026
  write: IOPS=4329, BW=16.9MiB/s (17.7MB/s)(169MiB/10001msec); 0 zone resets
    slat (nsec): min=1890, max=46615, avg=3664.62, stdev=2156.15
    clat (usec): min=150, max=6078, avg=226.75, stdev=50.66
     lat (usec): min=154, max=6083, avg=230.42, stdev=50.73
    clat percentiles (usec):
     |  1.00th=[  176],  5.00th=[  184], 10.00th=[  192], 20.00th=[  202],
     | 30.00th=[  215], 40.00th=[  223], 50.00th=[  227], 60.00th=[  233],
     | 70.00th=[  239], 80.00th=[  247], 90.00th=[  258], 95.00th=[  265],
     | 99.00th=[  302], 99.50th=[  326], 99.90th=[  388], 99.95th=[  465],
     | 99.99th=[  914]
   bw (  KiB/s): min=16216, max=18656, per=100.00%, avg=17326.95, stdev=614.42, samples=20
   iops        : min= 4054, max= 4664, avg=4331.65, stdev=153.59, samples=20
  lat (usec)   : 250=84.29%, 500=15.68%, 750=0.03%, 1000=0.01%
  lat (msec)   : 2=0.01%, 10=0.01%
  cpu          : usr=4.98%, sys=5.13%, ctx=43301, majf=0, minf=36
  IO depths    : 1=100.0%, 2=0.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=0,43297,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=1

Run status group 0 (all jobs):
   READ: bw=120MiB/s (126MB/s), 120MiB/s-120MiB/s (126MB/s-126MB/s), io=1204MiB (1262MB), run=10001-10001msec

Run status group 1 (all jobs):
  WRITE: bw=16.9MiB/s (17.7MB/s), 16.9MiB/s-16.9MiB/s (17.7MB/s-17.7MB/s), io=169MiB (177MB), run=10001-10001msec

Disk stats (read/write):
    dm-0: ios=0/313390, sectors=0/2507120, merge=0/0, ticks=0/66487, in_queue=66487, util=23.50%, aggrios=0/96045, aggsectors=0/1487732, aggrmerge=0/89921, aggrticks=0/2973, aggrin_queue=2973, aggrutil=20.33%
  nvme0n1: ios=0/0, sectors=0/0, merge=0/0, ticks=0/0, in_queue=0, util=0.00%
  nvme1n1: ios=0/192091, sectors=0/2975464, merge=0/179842, ticks=0/5947, in_queue=5947, util=20.33%
```
