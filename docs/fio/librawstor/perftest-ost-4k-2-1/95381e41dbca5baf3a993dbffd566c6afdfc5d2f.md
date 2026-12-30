[&lt; back](..)

# perftest-ost-4k-2-1

2026-12-30 11:19:13

refs/heads/add/exclusive-writer

[95381e4](https://github.com/rawstor/librawstor/commit/95381e41dbca5baf3a993dbffd566c6afdfc5d2f)

rw = randread, bs = 4k, iodepth = 2, numjobs = 1

```

randread: (groupid=0, jobs=1): err= 0: pid=2535: Wed Dec 30 11:18:28 2026
  read: IOPS=43.8k, BW=171MiB/s (179MB/s)(1710MiB/10001msec)
    slat (nsec): min=470, max=60354, avg=1543.17, stdev=848.90
    clat (usec): min=15, max=1608, avg=43.92, stdev=15.10
     lat (usec): min=16, max=1609, avg=45.46, stdev=14.87
    clat percentiles (usec):
     |  1.00th=[   18],  5.00th=[   19], 10.00th=[   19], 20.00th=[   23],
     | 30.00th=[   48], 40.00th=[   50], 50.00th=[   50], 60.00th=[   51],
     | 70.00th=[   51], 80.00th=[   52], 90.00th=[   55], 95.00th=[   61],
     | 99.00th=[   71], 99.50th=[   76], 99.90th=[   88], 99.95th=[   96],
     | 99.99th=[  159]
   bw (  KiB/s): min=143863, max=225344, per=100.00%, avg=175207.65, stdev=22392.86, samples=20
   iops        : min=35965, max=56336, avg=43801.80, stdev=5598.30, samples=20
  lat (usec)   : 20=13.79%, 50=34.18%, 100=51.99%, 250=0.03%, 500=0.01%
  lat (msec)   : 2=0.01%
  cpu          : usr=24.14%, sys=34.69%, ctx=189250, majf=0, minf=37
  IO depths    : 1=0.0%, 2=100.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=437796,0,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=2
randwrite: (groupid=1, jobs=1): err= 0: pid=2540: Wed Dec 30 11:18:28 2026
  write: IOPS=7668, BW=30.0MiB/s (31.4MB/s)(300MiB/10001msec); 0 zone resets
    slat (nsec): min=771, max=50485, avg=5634.34, stdev=3670.08
    clat (usec): min=136, max=1425, avg=254.43, stdev=53.06
     lat (usec): min=139, max=1429, avg=260.07, stdev=52.78
    clat percentiles (usec):
     |  1.00th=[  180],  5.00th=[  194], 10.00th=[  202], 20.00th=[  215],
     | 30.00th=[  223], 40.00th=[  233], 50.00th=[  243], 60.00th=[  253],
     | 70.00th=[  269], 80.00th=[  289], 90.00th=[  330], 95.00th=[  367],
     | 99.00th=[  424], 99.50th=[  445], 99.90th=[  494], 99.95th=[  519],
     | 99.99th=[  709]
   bw (  KiB/s): min=29192, max=31688, per=100.00%, avg=30692.00, stdev=609.62, samples=20
   iops        : min= 7298, max= 7922, avg=7672.90, stdev=152.40, samples=20
  lat (usec)   : 250=57.41%, 500=42.50%, 750=0.08%, 1000=0.01%
  lat (msec)   : 2=0.01%
  cpu          : usr=11.61%, sys=7.80%, ctx=62890, majf=0, minf=37
  IO depths    : 1=0.0%, 2=100.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=0,76695,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=2

Run status group 0 (all jobs):
   READ: bw=171MiB/s (179MB/s), 171MiB/s-171MiB/s (179MB/s-179MB/s), io=1710MiB (1793MB), run=10001-10001msec

Run status group 1 (all jobs):
  WRITE: bw=30.0MiB/s (31.4MB/s), 30.0MiB/s-30.0MiB/s (31.4MB/s-31.4MB/s), io=300MiB (314MB), run=10001-10001msec

Disk stats (read/write):
    dm-0: ios=0/489763, sectors=0/3918104, merge=0/0, ticks=0/72704, in_queue=72704, util=31.87%, aggrios=0/149625, aggsectors=0/2306448, aggrmerge=0/138681, aggrticks=0/4671, aggrin_queue=4671, aggrutil=27.31%
  nvme0n1: ios=0/1, sectors=0/16, merge=0/1, ticks=0/1, in_queue=1, util=0.00%
  nvme1n1: ios=0/299249, sectors=0/4612880, merge=0/277361, ticks=0/9342, in_queue=9342, util=27.31%
```
