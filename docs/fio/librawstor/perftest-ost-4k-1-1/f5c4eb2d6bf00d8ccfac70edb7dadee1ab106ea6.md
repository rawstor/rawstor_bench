[&lt; back](..)

# perftest-ost-4k-1-1

2026-12-10 19:12:27

refs/heads/add/raw-logstore

[f5c4eb2](https://github.com/rawstor/librawstor/commit/f5c4eb2d6bf00d8ccfac70edb7dadee1ab106ea6)

rw = randread, bs = 4k, iodepth = 1, numjobs = 1

```

randread: (groupid=0, jobs=1): err= 0: pid=17777: Thu Dec 10 19:12:02 2026
  read: IOPS=11.1k, BW=43.3MiB/s (45.4MB/s)(433MiB/10001msec)
    slat (nsec): min=3958, max=50224, avg=5171.87, stdev=1659.31
    clat (usec): min=65, max=934, avg=83.77, stdev=14.31
     lat (usec): min=70, max=956, avg=88.94, stdev=15.15
    clat percentiles (usec):
     |  1.00th=[   68],  5.00th=[   70], 10.00th=[   71], 20.00th=[   72],
     | 30.00th=[   73], 40.00th=[   75], 50.00th=[   78], 60.00th=[   87],
     | 70.00th=[   94], 80.00th=[   97], 90.00th=[  101], 95.00th=[  110],
     | 99.00th=[  124], 99.50th=[  128], 99.90th=[  141], 99.95th=[  147],
     | 99.99th=[  167]
   bw (  KiB/s): min=39440, max=49715, per=100.00%, avg=44325.95, stdev=3377.45, samples=20
   iops        : min= 9860, max=12428, avg=11081.35, stdev=844.32, samples=20
  lat (usec)   : 100=88.65%, 250=11.35%, 500=0.01%, 750=0.01%, 1000=0.01%
  cpu          : usr=21.35%, sys=28.50%, ctx=110794, majf=0, minf=36
  IO depths    : 1=100.0%, 2=0.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=110761,0,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=1
randwrite: (groupid=1, jobs=1): err= 0: pid=17786: Thu Dec 10 19:12:02 2026
  write: IOPS=2159, BW=8637KiB/s (8844kB/s)(84.4MiB/10001msec); 0 zone resets
    slat (nsec): min=7313, max=40406, avg=9941.33, stdev=2445.72
    clat (usec): min=332, max=4920, avg=451.32, stdev=107.08
     lat (usec): min=342, max=4930, avg=461.26, stdev=107.18
    clat percentiles (usec):
     |  1.00th=[  355],  5.00th=[  371], 10.00th=[  379], 20.00th=[  400],
     | 30.00th=[  416], 40.00th=[  429], 50.00th=[  441], 60.00th=[  453],
     | 70.00th=[  465], 80.00th=[  482], 90.00th=[  515], 95.00th=[  553],
     | 99.00th=[  750], 99.50th=[  898], 99.90th=[ 1500], 99.95th=[ 2212],
     | 99.99th=[ 4228]
   bw (  KiB/s): min= 8160, max= 8945, per=100.00%, avg=8641.35, stdev=230.34, samples=20
   iops        : min= 2040, max= 2236, avg=2160.30, stdev=57.55, samples=20
  lat (usec)   : 500=86.76%, 750=12.29%, 1000=0.60%
  lat (msec)   : 2=0.30%, 4=0.03%, 10=0.02%
  cpu          : usr=5.82%, sys=6.59%, ctx=21598, majf=0, minf=36
  IO depths    : 1=100.0%, 2=0.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=0,21594,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=1

Run status group 0 (all jobs):
   READ: bw=43.3MiB/s (45.4MB/s), 43.3MiB/s-43.3MiB/s (45.4MB/s-45.4MB/s), io=433MiB (454MB), run=10001-10001msec

Run status group 1 (all jobs):
  WRITE: bw=8637KiB/s (8844kB/s), 8637KiB/s-8637KiB/s (8844kB/s-8844kB/s), io=84.4MiB (88.4MB), run=10001-10001msec

Disk stats (read/write):
  sda: ios=1/54917, sectors=8/1320176, merge=0/83077, ticks=2/7287, in_queue=7290, util=26.85%
```
