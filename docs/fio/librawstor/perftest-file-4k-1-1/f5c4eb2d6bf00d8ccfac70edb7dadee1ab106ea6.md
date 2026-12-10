[&lt; back](..)

# perftest-file-4k-1-1

2026-12-10 19:12:27

refs/heads/add/raw-logstore

[f5c4eb2](https://github.com/rawstor/librawstor/commit/f5c4eb2d6bf00d8ccfac70edb7dadee1ab106ea6)

rw = randread, bs = 4k, iodepth = 1, numjobs = 1

```

randread: (groupid=0, jobs=1): err= 0: pid=17294: Thu Dec 10 19:11:19 2026
  read: IOPS=379k, BW=1481MiB/s (1553MB/s)(14.5GiB/10001msec)
    slat (nsec): min=301, max=72828, avg=377.82, stdev=197.99
    clat (nsec): min=1622, max=43815, avg=2052.34, stdev=440.78
     lat (nsec): min=1953, max=75182, avg=2430.16, stdev=486.93
    clat percentiles (nsec):
     |  1.00th=[ 1848],  5.00th=[ 1896], 10.00th=[ 1896], 20.00th=[ 1928],
     | 30.00th=[ 1960], 40.00th=[ 2008], 50.00th=[ 2024], 60.00th=[ 2040],
     | 70.00th=[ 2064], 80.00th=[ 2128], 90.00th=[ 2160], 95.00th=[ 2224],
     | 99.00th=[ 2416], 99.50th=[ 2608], 99.90th=[10304], 99.95th=[11072],
     | 99.99th=[14784]
   bw (  MiB/s): min= 1472, max= 1486, per=100.00%, avg=1482.07, stdev= 3.50, samples=20
   iops        : min=376847, max=380484, avg=379411.05, stdev=895.81, samples=20
  lat (usec)   : 2=38.31%, 4=61.45%, 10=0.10%, 20=0.14%, 50=0.01%
  cpu          : usr=35.45%, sys=64.53%, ctx=67, majf=0, minf=36
  IO depths    : 1=100.0%, 2=0.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=3792217,0,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=1
randwrite: (groupid=1, jobs=1): err= 0: pid=17300: Thu Dec 10 19:11:19 2026
  write: IOPS=3642, BW=14.2MiB/s (14.9MB/s)(142MiB/10001msec); 0 zone resets
    slat (nsec): min=471, max=17366, avg=1065.21, stdev=565.37
    clat (usec): min=195, max=15549, avg=272.82, stdev=168.57
     lat (usec): min=195, max=15550, avg=273.88, stdev=168.58
    clat percentiles (usec):
     |  1.00th=[  206],  5.00th=[  215], 10.00th=[  223], 20.00th=[  229],
     | 30.00th=[  241], 40.00th=[  260], 50.00th=[  269], 60.00th=[  277],
     | 70.00th=[  285], 80.00th=[  293], 90.00th=[  306], 95.00th=[  330],
     | 99.00th=[  437], 99.50th=[  537], 99.90th=[ 1860], 99.95th=[ 3752],
     | 99.99th=[ 8094]
   bw (  KiB/s): min=13752, max=15270, per=100.00%, avg=14576.90, stdev=501.46, samples=20
   iops        : min= 3438, max= 3817, avg=3644.15, stdev=125.37, samples=20
  lat (usec)   : 250=34.12%, 500=65.29%, 750=0.35%, 1000=0.05%
  lat (msec)   : 2=0.10%, 4=0.06%, 10=0.03%, 20=0.01%
  cpu          : usr=1.39%, sys=2.17%, ctx=36433, majf=0, minf=36
  IO depths    : 1=100.0%, 2=0.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=0,36431,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=1

Run status group 0 (all jobs):
   READ: bw=1481MiB/s (1553MB/s), 1481MiB/s-1481MiB/s (1553MB/s-1553MB/s), io=14.5GiB (15.5GB), run=10001-10001msec

Run status group 1 (all jobs):
  WRITE: bw=14.2MiB/s (14.9MB/s), 14.2MiB/s-14.2MiB/s (14.9MB/s-14.9MB/s), io=142MiB (149MB), run=10001-10001msec

Disk stats (read/write):
  nvme0n1: ios=20/92152, sectors=1184/2061224, merge=0/138547, ticks=4/25177, in_queue=25181, util=39.13%
```
