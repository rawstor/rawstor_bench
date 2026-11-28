[&lt; back](..)

# perftest--without-liburing-ost-4k-2-1

2026-11-28 15:17:39

refs/heads/ref/mds-database

[c42dca2](https://github.com/rawstor/librawstor/commit/c42dca22311ccdacf33ffbb8cdd12f5e770efb61)

rw = randread, bs = 4k, iodepth = 2, numjobs = 1

```

randread: (groupid=0, jobs=1): err= 0: pid=16953: Sat Nov 28 15:17:15 2026
  read: IOPS=43.9k, BW=172MiB/s (180MB/s)(1716MiB/10001msec)
    slat (nsec): min=304, max=32855, avg=1482.05, stdev=985.21
    clat (usec): min=20, max=2866, avg=43.78, stdev=18.01
     lat (usec): min=22, max=2867, avg=45.26, stdev=18.07
    clat percentiles (usec):
     |  1.00th=[   23],  5.00th=[   26], 10.00th=[   27], 20.00th=[   30],
     | 30.00th=[   36], 40.00th=[   40], 50.00th=[   43], 60.00th=[   47],
     | 70.00th=[   51], 80.00th=[   57], 90.00th=[   61], 95.00th=[   66],
     | 99.00th=[   78], 99.50th=[   83], 99.90th=[   98], 99.95th=[  124],
     | 99.99th=[  306]
   bw (  KiB/s): min=166992, max=196256, per=100.00%, avg=175837.15, stdev=6641.39, samples=20
   iops        : min=41748, max=49064, avg=43959.20, stdev=1660.39, samples=20
  lat (usec)   : 50=67.31%, 100=32.60%, 250=0.08%, 500=0.01%, 750=0.01%
  lat (usec)   : 1000=0.01%
  lat (msec)   : 2=0.01%, 4=0.01%
  cpu          : usr=28.59%, sys=30.64%, ctx=252238, majf=0, minf=36
  IO depths    : 1=0.0%, 2=100.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=439349,0,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=2
randwrite: (groupid=1, jobs=1): err= 0: pid=16959: Sat Nov 28 15:17:15 2026
  write: IOPS=5647, BW=22.1MiB/s (23.1MB/s)(221MiB/10001msec); 0 zone resets
    slat (nsec): min=625, max=41390, avg=4243.88, stdev=2998.40
    clat (usec): min=170, max=1401, avg=349.20, stdev=92.62
     lat (usec): min=175, max=1409, avg=353.44, stdev=92.34
    clat percentiles (usec):
     |  1.00th=[  204],  5.00th=[  219], 10.00th=[  231], 20.00th=[  249],
     | 30.00th=[  269], 40.00th=[  297], 50.00th=[  375], 60.00th=[  396],
     | 70.00th=[  412], 80.00th=[  437], 90.00th=[  465], 95.00th=[  482],
     | 99.00th=[  529], 99.50th=[  562], 99.90th=[  652], 99.95th=[  717],
     | 99.99th=[ 1074]
   bw (  KiB/s): min=21795, max=23392, per=100.00%, avg=22604.75, stdev=463.08, samples=20
   iops        : min= 5448, max= 5848, avg=5651.10, stdev=115.79, samples=20
  lat (usec)   : 250=20.21%, 500=77.39%, 750=2.37%, 1000=0.02%
  lat (msec)   : 2=0.01%
  cpu          : usr=7.10%, sys=5.47%, ctx=38707, majf=0, minf=36
  IO depths    : 1=0.0%, 2=100.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=0,56485,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=2

Run status group 0 (all jobs):
   READ: bw=172MiB/s (180MB/s), 172MiB/s-172MiB/s (180MB/s-180MB/s), io=1716MiB (1800MB), run=10001-10001msec

Run status group 1 (all jobs):
  WRITE: bw=22.1MiB/s (23.1MB/s), 22.1MiB/s-22.1MiB/s (23.1MB/s-23.1MB/s), io=221MiB (231MB), run=10001-10001msec

Disk stats (read/write):
    dm-0: ios=10/368141, sectors=80/2945128, merge=0/0, ticks=1/61657, in_queue=61658, util=28.76%, aggrios=2/115028, aggsectors=40/1735248, aggrmerge=3/101878, aggrticks=0/4448, aggrin_queue=4449, aggrutil=25.30%
  nvme0n1: ios=4/0, sectors=80/0, merge=6/0, ticks=1/0, in_queue=2, util=0.00%
  nvme1n1: ios=0/230056, sectors=0/3470496, merge=0/203756, ticks=0/8897, in_queue=8897, util=25.30%
```
