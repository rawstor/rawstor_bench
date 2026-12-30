[&lt; back](..)

# perftest--without-liburing-ost-4k-2-1

2026-12-30 18:21:12

refs/heads/rawlogstore/06-space-accounting

[bb0cfee](https://github.com/rawstor/librawstor/commit/bb0cfeef7edf39b269c13ff52af53ccd017d694a)

rw = randread, bs = 4k, iodepth = 2, numjobs = 1

```

randread: (groupid=0, jobs=1): err= 0: pid=2369: Wed Dec 30 18:20:12 2026
  read: IOPS=37.2k, BW=145MiB/s (152MB/s)(1454MiB/10001msec)
    slat (nsec): min=611, max=43282, avg=3148.63, stdev=983.94
    clat (usec): min=29, max=1149, avg=50.24, stdev=12.34
     lat (usec): min=31, max=1166, avg=53.39, stdev=12.63
    clat percentiles (usec):
     |  1.00th=[   31],  5.00th=[   32], 10.00th=[   37], 20.00th=[   41],
     | 30.00th=[   43], 40.00th=[   47], 50.00th=[   49], 60.00th=[   52],
     | 70.00th=[   57], 80.00th=[   60], 90.00th=[   65], 95.00th=[   71],
     | 99.00th=[   87], 99.50th=[   95], 99.90th=[  114], 99.95th=[  124],
     | 99.99th=[  153]
   bw (  KiB/s): min=115016, max=165050, per=100.00%, avg=148917.80, stdev=16525.68, samples=20
   iops        : min=28754, max=41262, avg=37229.35, stdev=4131.50, samples=20
  lat (usec)   : 50=56.06%, 100=43.64%, 250=0.30%, 500=0.01%
  lat (msec)   : 2=0.01%
  cpu          : usr=31.59%, sys=45.48%, ctx=173191, majf=0, minf=36
  IO depths    : 1=0.0%, 2=100.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=372119,0,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=2
randwrite: (groupid=1, jobs=1): err= 0: pid=2378: Wed Dec 30 18:20:12 2026
  write: IOPS=2790, BW=10.9MiB/s (11.4MB/s)(109MiB/10038msec); 0 zone resets
    slat (nsec): min=992, max=53186, avg=8405.76, stdev=2699.92
    clat (usec): min=275, max=356661, avg=706.80, stdev=5295.00
     lat (usec): min=282, max=356669, avg=715.20, stdev=5295.01
    clat percentiles (usec):
     |  1.00th=[   310],  5.00th=[   330], 10.00th=[   347], 20.00th=[   367],
     | 30.00th=[   383], 40.00th=[   396], 50.00th=[   408], 60.00th=[   420],
     | 70.00th=[   441], 80.00th=[   474], 90.00th=[   578], 95.00th=[   709],
     | 99.00th=[  3130], 99.50th=[ 15664], 99.90th=[ 66847], 99.95th=[ 96994],
     | 99.99th=[250610]
   bw (  KiB/s): min= 5827, max=15112, per=100.00%, avg=11210.55, stdev=3081.98, samples=20
   iops        : min= 1456, max= 3778, avg=2802.55, stdev=770.53, samples=20
  lat (usec)   : 500=84.33%, 750=11.45%, 1000=1.90%
  lat (msec)   : 2=1.15%, 4=0.28%, 10=0.26%, 20=0.25%, 50=0.28%
  lat (msec)   : 100=0.06%, 250=0.04%, 500=0.01%
  cpu          : usr=6.96%, sys=6.40%, ctx=25876, majf=0, minf=36
  IO depths    : 1=0.0%, 2=100.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=0,28015,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=2

Run status group 0 (all jobs):
   READ: bw=145MiB/s (152MB/s), 145MiB/s-145MiB/s (152MB/s-152MB/s), io=1454MiB (1524MB), run=10001-10001msec

Run status group 1 (all jobs):
  WRITE: bw=10.9MiB/s (11.4MB/s), 10.9MiB/s-10.9MiB/s (11.4MB/s-11.4MB/s), io=109MiB (115MB), run=10038-10038msec

Disk stats (read/write):
  nvme0n1: ios=8/64477, sectors=400/2214208, merge=0/93296, ticks=1/97964, in_queue=97969, util=39.63%
```
