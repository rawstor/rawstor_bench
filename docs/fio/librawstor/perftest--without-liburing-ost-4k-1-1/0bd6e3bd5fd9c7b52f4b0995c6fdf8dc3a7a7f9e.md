[&lt; back](..)

# perftest--without-liburing-ost-4k-1-1

2026-12-27 18:41:47

refs/heads/add/rawrdma-plugin

[0bd6e3b](https://github.com/rawstor/librawstor/commit/0bd6e3bd5fd9c7b52f4b0995c6fdf8dc3a7a7f9e)

rw = randread, bs = 4k, iodepth = 1, numjobs = 1

```

randread: (groupid=0, jobs=1): err= 0: pid=18872: Sun Dec 27 18:40:47 2026
  read: IOPS=9526, BW=37.2MiB/s (39.0MB/s)(372MiB/10001msec)
    slat (nsec): min=5721, max=40516, avg=7269.35, stdev=2151.18
    clat (usec): min=75, max=832, avg=96.29, stdev=15.39
     lat (usec): min=81, max=843, avg=103.56, stdev=16.03
    clat percentiles (usec):
     |  1.00th=[   79],  5.00th=[   81], 10.00th=[   81], 20.00th=[   82],
     | 30.00th=[   84], 40.00th=[   87], 50.00th=[   91], 60.00th=[  102],
     | 70.00th=[  109], 80.00th=[  111], 90.00th=[  116], 95.00th=[  123],
     | 99.00th=[  137], 99.50th=[  141], 99.90th=[  151], 99.95th=[  155],
     | 99.99th=[  184]
   bw (  KiB/s): min=35736, max=40288, per=100.00%, avg=38123.35, stdev=1353.99, samples=20
   iops        : min= 8934, max=10072, avg=9530.75, stdev=338.46, samples=20
  lat (usec)   : 100=59.11%, 250=40.89%, 500=0.01%, 750=0.01%, 1000=0.01%
  cpu          : usr=24.08%, sys=25.75%, ctx=95296, majf=0, minf=36
  IO depths    : 1=100.0%, 2=0.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=95278,0,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=1
randwrite: (groupid=1, jobs=1): err= 0: pid=18878: Sun Dec 27 18:40:47 2026
  write: IOPS=2034, BW=8138KiB/s (8333kB/s)(79.5MiB/10001msec); 0 zone resets
    slat (nsec): min=8727, max=46146, avg=11245.25, stdev=2591.23
    clat (usec): min=353, max=10532, avg=478.42, stdev=154.00
     lat (usec): min=364, max=10542, avg=489.67, stdev=154.04
    clat percentiles (usec):
     |  1.00th=[  375],  5.00th=[  392], 10.00th=[  404], 20.00th=[  424],
     | 30.00th=[  437], 40.00th=[  449], 50.00th=[  465], 60.00th=[  478],
     | 70.00th=[  490], 80.00th=[  510], 90.00th=[  545], 95.00th=[  578],
     | 99.00th=[  766], 99.50th=[ 1029], 99.90th=[ 2540], 99.95th=[ 3654],
     | 99.99th=[ 4293]
   bw (  KiB/s): min= 7655, max= 8592, per=100.00%, avg=8140.70, stdev=227.91, samples=20
   iops        : min= 1913, max= 2148, avg=2035.10, stdev=57.09, samples=20
  lat (usec)   : 500=74.86%, 750=24.06%, 1000=0.57%
  lat (msec)   : 2=0.37%, 4=0.11%, 10=0.02%, 20=0.01%
  cpu          : usr=6.72%, sys=6.14%, ctx=20363, majf=0, minf=36
  IO depths    : 1=100.0%, 2=0.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=0,20347,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=1

Run status group 0 (all jobs):
   READ: bw=37.2MiB/s (39.0MB/s), 37.2MiB/s-37.2MiB/s (39.0MB/s-39.0MB/s), io=372MiB (390MB), run=10001-10001msec

Run status group 1 (all jobs):
  WRITE: bw=8138KiB/s (8333kB/s), 8138KiB/s-8138KiB/s (8333kB/s-8333kB/s), io=79.5MiB (83.3MB), run=10001-10001msec

Disk stats (read/write):
  sda: ios=0/52223, sectors=0/1096776, merge=0/79149, ticks=0/6978, in_queue=6978, util=26.04%
```
