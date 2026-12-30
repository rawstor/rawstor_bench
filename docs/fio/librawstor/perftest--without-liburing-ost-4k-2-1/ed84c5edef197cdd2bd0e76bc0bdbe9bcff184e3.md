[&lt; back](..)

# perftest--without-liburing-ost-4k-2-1

2026-12-30 13:01:33

refs/heads/main

[ed84c5e](https://github.com/rawstor/librawstor/commit/ed84c5edef197cdd2bd0e76bc0bdbe9bcff184e3)

rw = randread, bs = 4k, iodepth = 2, numjobs = 1

```

randread: (groupid=0, jobs=1): err= 0: pid=2363: Wed Dec 30 13:00:36 2026
  read: IOPS=39.1k, BW=153MiB/s (160MB/s)(1527MiB/10001msec)
    slat (nsec): min=531, max=126870, avg=2802.58, stdev=973.82
    clat (usec): min=27, max=2157, avg=48.03, stdev=12.03
     lat (usec): min=29, max=2160, avg=50.83, stdev=12.12
    clat percentiles (usec):
     |  1.00th=[   31],  5.00th=[   34], 10.00th=[   37], 20.00th=[   41],
     | 30.00th=[   44], 40.00th=[   46], 50.00th=[   48], 60.00th=[   50],
     | 70.00th=[   52], 80.00th=[   55], 90.00th=[   60], 95.00th=[   65],
     | 99.00th=[   80], 99.50th=[   86], 99.90th=[  100], 99.95th=[  109],
     | 99.99th=[  151]
   bw (  KiB/s): min=134052, max=165064, per=100.00%, avg=156480.90, stdev=9554.46, samples=20
   iops        : min=33513, max=41266, avg=39120.25, stdev=2388.39, samples=20
  lat (usec)   : 50=63.64%, 100=36.26%, 250=0.09%, 500=0.01%, 750=0.01%
  lat (usec)   : 1000=0.01%
  lat (msec)   : 2=0.01%, 4=0.01%
  cpu          : usr=30.28%, sys=50.57%, ctx=183392, majf=0, minf=36
  IO depths    : 1=0.0%, 2=100.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=390998,0,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=2
randwrite: (groupid=1, jobs=1): err= 0: pid=2370: Wed Dec 30 13:00:36 2026
  write: IOPS=4300, BW=16.8MiB/s (17.6MB/s)(168MiB/10001msec); 0 zone resets
    slat (nsec): min=681, max=64126, avg=4791.24, stdev=2080.38
    clat (usec): min=292, max=20720, avg=459.66, stdev=796.40
     lat (usec): min=296, max=20725, avg=464.45, stdev=796.42
    clat percentiles (usec):
     |  1.00th=[  330],  5.00th=[  351], 10.00th=[  363], 20.00th=[  379],
     | 30.00th=[  396], 40.00th=[  404], 50.00th=[  412], 60.00th=[  424],
     | 70.00th=[  437], 80.00th=[  453], 90.00th=[  486], 95.00th=[  515],
     | 99.00th=[  635], 99.50th=[  734], 99.90th=[17695], 99.95th=[19530],
     | 99.99th=[20579]
   bw (  KiB/s): min=16024, max=17827, per=100.00%, avg=17212.90, stdev=524.46, samples=20
   iops        : min= 4006, max= 4456, avg=4303.10, stdev=131.01, samples=20
  lat (usec)   : 500=93.29%, 750=6.23%, 1000=0.13%
  lat (msec)   : 2=0.07%, 4=0.03%, 10=0.03%, 20=0.19%, 50=0.02%
  cpu          : usr=5.22%, sys=8.87%, ctx=41018, majf=0, minf=36
  IO depths    : 1=0.0%, 2=100.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=0,43013,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=2

Run status group 0 (all jobs):
   READ: bw=153MiB/s (160MB/s), 153MiB/s-153MiB/s (160MB/s-160MB/s), io=1527MiB (1602MB), run=10001-10001msec

Run status group 1 (all jobs):
  WRITE: bw=16.8MiB/s (17.6MB/s), 16.8MiB/s-16.8MiB/s (17.6MB/s-17.6MB/s), io=168MiB (176MB), run=10001-10001msec

Disk stats (read/write):
  nvme0n1: ios=0/105754, sectors=0/3573168, merge=0/163453, ticks=0/134291, in_queue=134295, util=40.61%
```
