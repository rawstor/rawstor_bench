[&lt; back](..)

# perftest--without-liburing-ost-4k-2-1

2026-12-15 14:39:24

refs/heads/rawlogstore/04a-store-core

[60ea373](https://github.com/rawstor/librawstor/commit/60ea373cf7b8bbcda6f7bdf8af60be9498ac72b2)

rw = randread, bs = 4k, iodepth = 2, numjobs = 1

```

randread: (groupid=0, jobs=1): err= 0: pid=17224: Tue Dec 15 14:38:56 2026
  read: IOPS=40.4k, BW=158MiB/s (166MB/s)(1579MiB/10001msec)
    slat (nsec): min=363, max=87726, avg=1544.02, stdev=960.70
    clat (usec): min=20, max=1166, avg=47.67, stdev=18.86
     lat (usec): min=21, max=1168, avg=49.21, stdev=18.78
    clat percentiles (usec):
     |  1.00th=[   23],  5.00th=[   26], 10.00th=[   28], 20.00th=[   31],
     | 30.00th=[   35], 40.00th=[   42], 50.00th=[   51], 60.00th=[   56],
     | 70.00th=[   59], 80.00th=[   61], 90.00th=[   64], 95.00th=[   69],
     | 99.00th=[   83], 99.50th=[   91], 99.90th=[  265], 99.95th=[  314],
     | 99.99th=[  433]
   bw (  KiB/s): min=147888, max=185992, per=100.00%, avg=161825.80, stdev=11687.51, samples=20
   iops        : min=36972, max=46498, avg=40456.35, stdev=2921.90, samples=20
  lat (usec)   : 50=49.82%, 100=49.86%, 250=0.20%, 500=0.12%, 750=0.01%
  lat (usec)   : 1000=0.01%
  lat (msec)   : 2=0.01%
  cpu          : usr=25.58%, sys=30.77%, ctx=239776, majf=0, minf=36
  IO depths    : 1=0.0%, 2=100.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=404346,0,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=2
randwrite: (groupid=1, jobs=1): err= 0: pid=17229: Tue Dec 15 14:38:56 2026
  write: IOPS=5608, BW=21.9MiB/s (23.0MB/s)(219MiB/10001msec); 0 zone resets
    slat (nsec): min=596, max=35621, avg=3286.53, stdev=2296.70
    clat (usec): min=148, max=1325, avg=352.86, stdev=95.92
     lat (usec): min=151, max=1327, avg=356.14, stdev=95.66
    clat percentiles (usec):
     |  1.00th=[  196],  5.00th=[  212], 10.00th=[  227], 20.00th=[  247],
     | 30.00th=[  265], 40.00th=[  347], 50.00th=[  379], 60.00th=[  400],
     | 70.00th=[  424], 80.00th=[  441], 90.00th=[  457], 95.00th=[  469],
     | 99.00th=[  553], 99.50th=[  619], 99.90th=[  717], 99.95th=[  791],
     | 99.99th=[ 1172]
   bw (  KiB/s): min=21608, max=23158, per=100.00%, avg=22445.60, stdev=478.69, samples=20
   iops        : min= 5402, max= 5789, avg=5611.30, stdev=119.66, samples=20
  lat (usec)   : 250=21.67%, 500=76.38%, 750=1.88%, 1000=0.05%
  lat (msec)   : 2=0.02%
  cpu          : usr=5.33%, sys=5.51%, ctx=31500, majf=0, minf=36
  IO depths    : 1=0.0%, 2=100.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=0,56087,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=2

Run status group 0 (all jobs):
   READ: bw=158MiB/s (166MB/s), 158MiB/s-158MiB/s (166MB/s-166MB/s), io=1579MiB (1656MB), run=10001-10001msec

Run status group 1 (all jobs):
  WRITE: bw=21.9MiB/s (23.0MB/s), 21.9MiB/s-21.9MiB/s (23.0MB/s-23.0MB/s), io=219MiB (230MB), run=10001-10001msec

Disk stats (read/write):
    dm-0: ios=0/355258, sectors=0/2842064, merge=0/0, ticks=0/75079, in_queue=75079, util=26.93%, aggrios=0/111245, aggsectors=0/1673340, aggrmerge=0/97922, aggrticks=0/3987, aggrin_queue=3987, aggrutil=23.17%
  nvme0n1: ios=0/0, sectors=0/0, merge=0/0, ticks=0/0, in_queue=0, util=0.00%
  nvme1n1: ios=0/222491, sectors=0/3346680, merge=0/195844, ticks=0/7974, in_queue=7974, util=23.17%
```
