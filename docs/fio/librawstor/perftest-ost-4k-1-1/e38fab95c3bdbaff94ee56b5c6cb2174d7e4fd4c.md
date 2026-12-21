[&lt; back](..)

# perftest-ost-4k-1-1

2026-12-21 11:56:09

refs/heads/rawlogstore/04c-subau-ec-fastpath

[e38fab9](https://github.com/rawstor/librawstor/commit/e38fab95c3bdbaff94ee56b5c6cb2174d7e4fd4c)

rw = randread, bs = 4k, iodepth = 1, numjobs = 1

```

randread: (groupid=0, jobs=1): err= 0: pid=17454: Mon Dec 21 11:52:19 2026
  read: IOPS=17.8k, BW=69.7MiB/s (73.1MB/s)(697MiB/10001msec)
    slat (nsec): min=2113, max=62612, avg=3120.23, stdev=1220.91
    clat (usec): min=40, max=2060, avg=52.29, stdev=11.40
     lat (usec): min=42, max=2066, avg=55.41, stdev=12.03
    clat percentiles (usec):
     |  1.00th=[   43],  5.00th=[   43], 10.00th=[   44], 20.00th=[   45],
     | 30.00th=[   45], 40.00th=[   46], 50.00th=[   48], 60.00th=[   53],
     | 70.00th=[   58], 80.00th=[   61], 90.00th=[   65], 95.00th=[   70],
     | 99.00th=[   84], 99.50th=[   88], 99.90th=[   99], 99.95th=[  105],
     | 99.99th=[  141]
   bw (  KiB/s): min=60392, max=78704, per=100.00%, avg=71388.75, stdev=4822.45, samples=20
   iops        : min=15098, max=19676, avg=17847.10, stdev=1205.59, samples=20
  lat (usec)   : 50=56.06%, 100=43.86%, 250=0.08%, 750=0.01%, 1000=0.01%
  lat (msec)   : 2=0.01%, 4=0.01%
  cpu          : usr=19.65%, sys=30.04%, ctx=178393, majf=0, minf=36
  IO depths    : 1=100.0%, 2=0.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=178383,0,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=1
randwrite: (groupid=1, jobs=1): err= 0: pid=17458: Mon Dec 21 11:52:19 2026
  write: IOPS=2674, BW=10.4MiB/s (11.0MB/s)(104MiB/10001msec); 0 zone resets
    slat (nsec): min=3865, max=28452, avg=6728.46, stdev=1649.51
    clat (usec): min=260, max=20296, avg=365.78, stdev=283.20
     lat (usec): min=266, max=20306, avg=372.51, stdev=283.23
    clat percentiles (usec):
     |  1.00th=[  281],  5.00th=[  293], 10.00th=[  302], 20.00th=[  318],
     | 30.00th=[  334], 40.00th=[  343], 50.00th=[  351], 60.00th=[  359],
     | 70.00th=[  367], 80.00th=[  379], 90.00th=[  400], 95.00th=[  424],
     | 99.00th=[  570], 99.50th=[  857], 99.90th=[ 3982], 99.95th=[ 5932],
     | 99.99th=[13173]
   bw (  KiB/s): min=10000, max=11230, per=100.00%, avg=10701.30, stdev=325.16, samples=20
   iops        : min= 2500, max= 2807, avg=2675.25, stdev=81.23, samples=20
  lat (usec)   : 500=98.58%, 750=0.79%, 1000=0.19%
  lat (msec)   : 2=0.22%, 4=0.12%, 10=0.07%, 20=0.03%, 50=0.01%
  cpu          : usr=4.73%, sys=6.21%, ctx=26743, majf=0, minf=36
  IO depths    : 1=100.0%, 2=0.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=0,26743,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=1

Run status group 0 (all jobs):
   READ: bw=69.7MiB/s (73.1MB/s), 69.7MiB/s-69.7MiB/s (73.1MB/s-73.1MB/s), io=697MiB (731MB), run=10001-10001msec

Run status group 1 (all jobs):
  WRITE: bw=10.4MiB/s (11.0MB/s), 10.4MiB/s-10.4MiB/s (11.0MB/s-11.0MB/s), io=104MiB (110MB), run=10001-10001msec

Disk stats (read/write):
  nvme0n1: ios=3/69395, sectors=24/1618464, merge=0/104320, ticks=1/22535, in_queue=22537, util=30.74%
```
