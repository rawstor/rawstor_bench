[&lt; back](..)

# perftest--without-liburing-ost-4k-1-1

2026-12-13 22:57:02

refs/heads/add/mds-resize-operation

[8c6b611](https://github.com/rawstor/librawstor/commit/8c6b611dc52148b21dabd8e1fb7feefee2af575f)

rw = randread, bs = 4k, iodepth = 1, numjobs = 1

```

randread: (groupid=0, jobs=1): err= 0: pid=17215: Sun Dec 13 22:55:20 2026
  read: IOPS=9979, BW=39.0MiB/s (40.9MB/s)(390MiB/10001msec)
    slat (nsec): min=3827, max=39954, avg=5339.37, stdev=1878.72
    clat (usec): min=72, max=1083, avg=93.61, stdev=15.58
     lat (usec): min=76, max=1088, avg=98.95, stdev=16.39
    clat percentiles (usec):
     |  1.00th=[   75],  5.00th=[   78], 10.00th=[   78], 20.00th=[   79],
     | 30.00th=[   81], 40.00th=[   84], 50.00th=[   92], 60.00th=[  102],
     | 70.00th=[  104], 80.00th=[  105], 90.00th=[  111], 95.00th=[  120],
     | 99.00th=[  133], 99.50th=[  137], 99.90th=[  147], 99.95th=[  155],
     | 99.99th=[  184]
   bw (  KiB/s): min=34680, max=45616, per=100.00%, avg=39935.55, stdev=2906.01, samples=20
   iops        : min= 8670, max=11404, avg=9983.80, stdev=726.55, samples=20
  lat (usec)   : 100=57.21%, 250=42.79%, 500=0.01%, 750=0.01%, 1000=0.01%
  lat (msec)   : 2=0.01%
  cpu          : usr=20.95%, sys=25.04%, ctx=99813, majf=0, minf=36
  IO depths    : 1=100.0%, 2=0.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=99803,0,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=1
randwrite: (groupid=1, jobs=1): err= 0: pid=17219: Sun Dec 13 22:55:20 2026
  write: IOPS=2089, BW=8358KiB/s (8559kB/s)(81.6MiB/10001msec); 0 zone resets
    slat (nsec): min=6943, max=80080, avg=9115.69, stdev=2236.52
    clat (usec): min=320, max=6458, avg=467.70, stdev=196.69
     lat (usec): min=328, max=6467, avg=476.81, stdev=196.76
    clat percentiles (usec):
     |  1.00th=[  343],  5.00th=[  363], 10.00th=[  375], 20.00th=[  396],
     | 30.00th=[  412], 40.00th=[  429], 50.00th=[  441], 60.00th=[  457],
     | 70.00th=[  474], 80.00th=[  502], 90.00th=[  553], 95.00th=[  611],
     | 99.00th=[  881], 99.50th=[ 1369], 99.90th=[ 3195], 99.95th=[ 3884],
     | 99.99th=[ 5800]
   bw (  KiB/s): min= 7951, max= 8832, per=100.00%, avg=8361.55, stdev=284.79, samples=20
   iops        : min= 1987, max= 2208, avg=2090.35, stdev=71.25, samples=20
  lat (usec)   : 500=79.62%, 750=18.74%, 1000=0.86%
  lat (msec)   : 2=0.33%, 4=0.40%, 10=0.04%
  cpu          : usr=5.55%, sys=6.23%, ctx=20909, majf=0, minf=36
  IO depths    : 1=100.0%, 2=0.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=0,20898,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=1

Run status group 0 (all jobs):
   READ: bw=39.0MiB/s (40.9MB/s), 39.0MiB/s-39.0MiB/s (40.9MB/s-40.9MB/s), io=390MiB (409MB), run=10001-10001msec

Run status group 1 (all jobs):
  WRITE: bw=8358KiB/s (8559kB/s), 8358KiB/s-8358KiB/s (8559kB/s-8559kB/s), io=81.6MiB (85.6MB), run=10001-10001msec

Disk stats (read/write):
  sda: ios=1/53589, sectors=8/1289536, merge=0/81125, ticks=5/8029, in_queue=8034, util=29.27%
```
