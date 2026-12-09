[&lt; back](..)

# perftest--without-liburing-ost-4k-2-1

2026-12-09 16:48:59

refs/heads/add/mds-membership-records

[fa4741a](https://github.com/rawstor/librawstor/commit/fa4741aca3e3204a1f4509de0dbaaf66b82beaaf)

rw = randread, bs = 4k, iodepth = 2, numjobs = 1

```

randread: (groupid=0, jobs=1): err= 0: pid=16994: Wed Dec  9 16:47:47 2026
  read: IOPS=29.3k, BW=115MiB/s (120MB/s)(1146MiB/10001msec)
    slat (nsec): min=340, max=38888, avg=2461.90, stdev=1171.26
    clat (usec): min=30, max=3166, avg=65.19, stdev=17.31
     lat (usec): min=32, max=3169, avg=67.66, stdev=17.36
    clat percentiles (usec):
     |  1.00th=[   42],  5.00th=[   49], 10.00th=[   52], 20.00th=[   56],
     | 30.00th=[   59], 40.00th=[   62], 50.00th=[   65], 60.00th=[   69],
     | 70.00th=[   71], 80.00th=[   75], 90.00th=[   80], 95.00th=[   85],
     | 99.00th=[   98], 99.50th=[  104], 99.90th=[  126], 99.95th=[  141],
     | 99.99th=[  388]
   bw (  KiB/s): min=102840, max=124032, per=100.00%, avg=117377.40, stdev=5530.00, samples=20
   iops        : min=25710, max=31008, avg=29344.30, stdev=1382.48, samples=20
  lat (usec)   : 50=6.66%, 100=92.56%, 250=0.77%, 500=0.01%, 750=0.01%
  lat (usec)   : 1000=0.01%
  lat (msec)   : 2=0.01%, 4=0.01%
  cpu          : usr=28.41%, sys=40.24%, ctx=156293, majf=0, minf=48
  IO depths    : 1=0.0%, 2=100.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=293319,0,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=2
randwrite: (groupid=1, jobs=1): err= 0: pid=16998: Wed Dec  9 16:47:47 2026
  write: IOPS=2558, BW=10.00MiB/s (10.5MB/s)(100MiB/10042msec); 0 zone resets
    slat (nsec): min=771, max=42933, avg=5946.55, stdev=2213.24
    clat (usec): min=251, max=441012, avg=774.40, stdev=5958.87
     lat (usec): min=256, max=441016, avg=780.34, stdev=5958.87
    clat percentiles (usec):
     |  1.00th=[   285],  5.00th=[   310], 10.00th=[   334], 20.00th=[   363],
     | 30.00th=[   396], 40.00th=[   449], 50.00th=[   529], 60.00th=[   570],
     | 70.00th=[   603], 80.00th=[   635], 90.00th=[   676], 95.00th=[   750],
     | 99.00th=[  3163], 99.50th=[  9896], 99.90th=[ 58459], 99.95th=[ 90702],
     | 99.99th=[270533]
   bw (  KiB/s): min=  384, max=14813, per=100.00%, avg=10282.95, stdev=4108.51, samples=20
   iops        : min=   96, max= 3703, avg=2570.65, stdev=1027.12, samples=20
  lat (usec)   : 500=44.99%, 750=50.07%, 1000=2.40%
  lat (msec)   : 2=1.28%, 4=0.39%, 10=0.38%, 20=0.26%, 50=0.11%
  lat (msec)   : 100=0.09%, 250=0.02%, 500=0.02%
  cpu          : usr=4.14%, sys=5.12%, ctx=22892, majf=0, minf=36
  IO depths    : 1=0.0%, 2=100.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=0,25697,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=2

Run status group 0 (all jobs):
   READ: bw=115MiB/s (120MB/s), 115MiB/s-115MiB/s (120MB/s-120MB/s), io=1146MiB (1201MB), run=10001-10001msec

Run status group 1 (all jobs):
  WRITE: bw=10.00MiB/s (10.5MB/s), 10.00MiB/s-10.00MiB/s (10.5MB/s-10.5MB/s), io=100MiB (105MB), run=10042-10042msec

Disk stats (read/write):
  nvme0n1: ios=3/65130, sectors=24/1498976, merge=0/97044, ticks=1/24523, in_queue=24525, util=38.87%
```
