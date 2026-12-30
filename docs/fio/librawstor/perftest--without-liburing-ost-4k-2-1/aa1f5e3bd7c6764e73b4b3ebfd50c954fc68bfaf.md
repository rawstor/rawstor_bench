[&lt; back](..)

# perftest--without-liburing-ost-4k-2-1

2026-12-30 13:19:31

refs/heads/fix/quali-quorum-write-failure

[aa1f5e3](https://github.com/rawstor/librawstor/commit/aa1f5e3bd7c6764e73b4b3ebfd50c954fc68bfaf)

rw = randread, bs = 4k, iodepth = 2, numjobs = 1

```

randread: (groupid=0, jobs=1): err= 0: pid=2367: Wed Dec 30 13:18:38 2026
  read: IOPS=34.5k, BW=135MiB/s (141MB/s)(1348MiB/10001msec)
    slat (nsec): min=487, max=47287, avg=2632.50, stdev=1124.90
    clat (usec): min=19, max=1041, avg=54.97, stdev=13.34
     lat (usec): min=20, max=1045, avg=57.60, stdev=13.00
    clat percentiles (usec):
     |  1.00th=[   24],  5.00th=[   35], 10.00th=[   39], 20.00th=[   45],
     | 30.00th=[   48], 40.00th=[   51], 50.00th=[   55], 60.00th=[   58],
     | 70.00th=[   64], 80.00th=[   68], 90.00th=[   71], 95.00th=[   77],
     | 99.00th=[   85], 99.50th=[   90], 99.90th=[  101], 99.95th=[  106],
     | 99.99th=[  127]
   bw (  KiB/s): min=124208, max=149376, per=100.00%, avg=138069.00, stdev=7033.34, samples=20
   iops        : min=31052, max=37344, avg=34517.20, stdev=1758.34, samples=20
  lat (usec)   : 20=0.02%, 50=38.00%, 100=61.86%, 250=0.10%, 500=0.01%
  lat (usec)   : 750=0.01%
  lat (msec)   : 2=0.01%
  cpu          : usr=34.05%, sys=29.02%, ctx=159446, majf=0, minf=36
  IO depths    : 1=0.0%, 2=100.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=345092,0,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=2
randwrite: (groupid=1, jobs=1): err= 0: pid=2375: Wed Dec 30 13:18:38 2026
  write: IOPS=2684, BW=10.5MiB/s (11.0MB/s)(105MiB/10001msec); 0 zone resets
    slat (nsec): min=723, max=37650, avg=5965.60, stdev=3049.57
    clat (usec): min=373, max=20607, avg=738.38, stdev=1039.31
     lat (usec): min=377, max=20613, avg=744.35, stdev=1039.34
    clat percentiles (usec):
     |  1.00th=[  474],  5.00th=[  523], 10.00th=[  553], 20.00th=[  586],
     | 30.00th=[  619], 40.00th=[  635], 50.00th=[  660], 60.00th=[  685],
     | 70.00th=[  709], 80.00th=[  742], 90.00th=[  791], 95.00th=[  832],
     | 99.00th=[ 1090], 99.50th=[ 4424], 99.90th=[18220], 99.95th=[19006],
     | 99.99th=[20055]
   bw (  KiB/s): min=10148, max=11296, per=100.00%, avg=10739.45, stdev=305.34, samples=20
   iops        : min= 2537, max= 2824, avg=2684.85, stdev=76.33, samples=20
  lat (usec)   : 500=2.76%, 750=80.07%, 1000=15.72%
  lat (msec)   : 2=0.89%, 4=0.07%, 10=0.10%, 20=0.39%, 50=0.01%
  cpu          : usr=5.13%, sys=3.92%, ctx=23976, majf=0, minf=36
  IO depths    : 1=0.0%, 2=100.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=0,26843,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=2

Run status group 0 (all jobs):
   READ: bw=135MiB/s (141MB/s), 135MiB/s-135MiB/s (141MB/s-141MB/s), io=1348MiB (1414MB), run=10001-10001msec

Run status group 1 (all jobs):
  WRITE: bw=10.5MiB/s (11.0MB/s), 10.5MiB/s-10.5MiB/s (11.0MB/s-11.0MB/s), io=105MiB (110MB), run=10001-10001msec

Disk stats (read/write):
  nvme0n1: ios=17/67483, sectors=136/2687008, merge=0/96064, ticks=6/94296, in_queue=94310, util=38.96%
```
