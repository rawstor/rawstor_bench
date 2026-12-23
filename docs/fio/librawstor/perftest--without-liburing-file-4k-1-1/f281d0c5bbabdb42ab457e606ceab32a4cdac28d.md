[&lt; back](..)

# perftest--without-liburing-file-4k-1-1

2026-12-23 09:18:47

refs/heads/add/migrate-versions

[f281d0c](https://github.com/rawstor/librawstor/commit/f281d0c5bbabdb42ab457e606ceab32a4cdac28d)

rw = randread, bs = 4k, iodepth = 1, numjobs = 1

```

randread: (groupid=0, jobs=1): err= 0: pid=16965: Wed Dec 23 09:18:04 2026
  read: IOPS=241k, BW=940MiB/s (985MB/s)(9399MiB/10001msec)
    slat (nsec): min=1563, max=365655, avg=1700.33, stdev=593.36
    clat (nsec): min=1683, max=217144, avg=2186.63, stdev=647.12
     lat (nsec): min=3316, max=370554, avg=3886.96, stdev=930.97
    clat percentiles (nsec):
     |  1.00th=[ 1896],  5.00th=[ 1944], 10.00th=[ 1992], 20.00th=[ 2008],
     | 30.00th=[ 2040], 40.00th=[ 2064], 50.00th=[ 2096], 60.00th=[ 2128],
     | 70.00th=[ 2160], 80.00th=[ 2192], 90.00th=[ 2352], 95.00th=[ 2768],
     | 99.00th=[ 3312], 99.50th=[ 3760], 99.90th=[11584], 99.95th=[16320],
     | 99.99th=[21120]
   bw (  KiB/s): min=813840, max=992601, per=100.00%, avg=962972.30, stdev=52474.71, samples=20
   iops        : min=203460, max=248150, avg=240743.10, stdev=13118.52, samples=20
  lat (usec)   : 2=13.89%, 4=85.73%, 10=0.15%, 20=0.21%, 50=0.02%
  lat (usec)   : 100=0.01%, 250=0.01%
  cpu          : usr=50.76%, sys=49.19%, ctx=301, majf=0, minf=36
  IO depths    : 1=100.0%, 2=0.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=2406016,0,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=1
randwrite: (groupid=1, jobs=1): err= 0: pid=16974: Wed Dec 23 09:18:04 2026
  write: IOPS=2505, BW=9.79MiB/s (10.3MB/s)(97.9MiB/10001msec); 0 zone resets
    slat (nsec): min=2815, max=33443, avg=4261.69, stdev=1275.25
    clat (usec): min=244, max=5666, avg=393.46, stdev=210.61
     lat (usec): min=248, max=5670, avg=397.72, stdev=210.63
    clat percentiles (usec):
     |  1.00th=[  265],  5.00th=[  281], 10.00th=[  293], 20.00th=[  318],
     | 30.00th=[  334], 40.00th=[  351], 50.00th=[  363], 60.00th=[  379],
     | 70.00th=[  404], 80.00th=[  429], 90.00th=[  482], 95.00th=[  545],
     | 99.00th=[  832], 99.50th=[ 1319], 99.90th=[ 3687], 99.95th=[ 4228],
     | 99.99th=[ 5080]
   bw (  KiB/s): min= 8664, max=11006, per=100.00%, avg=10026.75, stdev=680.38, samples=20
   iops        : min= 2166, max= 2751, avg=2506.60, stdev=170.09, samples=20
  lat (usec)   : 250=0.02%, 500=92.14%, 750=6.48%, 1000=0.68%
  lat (msec)   : 2=0.26%, 4=0.34%, 10=0.07%
  cpu          : usr=3.19%, sys=2.46%, ctx=25065, majf=0, minf=38
  IO depths    : 1=100.0%, 2=0.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=0,25058,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=1

Run status group 0 (all jobs):
   READ: bw=940MiB/s (985MB/s), 940MiB/s-940MiB/s (985MB/s-985MB/s), io=9399MiB (9855MB), run=10001-10001msec

Run status group 1 (all jobs):
  WRITE: bw=9.79MiB/s (10.3MB/s), 9.79MiB/s-9.79MiB/s (10.3MB/s-10.3MB/s), io=97.9MiB (103MB), run=10001-10001msec

Disk stats (read/write):
  sda: ios=1/64452, sectors=8/1535272, merge=0/97483, ticks=0/9593, in_queue=9594, util=35.34%
```
