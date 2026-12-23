[&lt; back](..)

# perftest--without-liburing-file-4k-1-1

2026-12-23 12:19:43

refs/heads/fix/resync-across-close

[c7ef82f](https://github.com/rawstor/librawstor/commit/c7ef82ff4fa6ffc79df76c4cb1ce86c6c742f8ce)

rw = randread, bs = 4k, iodepth = 1, numjobs = 1

```

randread: (groupid=0, jobs=1): err= 0: pid=16746: Wed Dec 23 12:16:52 2026
  read: IOPS=256k, BW=1000MiB/s (1049MB/s)(9.77GiB/10001msec)
    slat (nsec): min=1282, max=57495, avg=1500.19, stdev=390.71
    clat (nsec): min=1662, max=75021, avg=2198.44, stdev=487.42
     lat (nsec): min=3135, max=76843, avg=3698.63, stdev=641.76
    clat percentiles (nsec):
     |  1.00th=[ 1944],  5.00th=[ 1976], 10.00th=[ 2008], 20.00th=[ 2064],
     | 30.00th=[ 2096], 40.00th=[ 2128], 50.00th=[ 2160], 60.00th=[ 2192],
     | 70.00th=[ 2224], 80.00th=[ 2256], 90.00th=[ 2352], 95.00th=[ 2416],
     | 99.00th=[ 2832], 99.50th=[ 3088], 99.90th=[10432], 99.95th=[12352],
     | 99.99th=[16512]
   bw (  KiB/s): min=980632, max=1038456, per=100.00%, avg=1024806.40, stdev=14637.50, samples=20
   iops        : min=245158, max=259614, avg=256201.85, stdev=3659.49, samples=20
  lat (usec)   : 2=8.24%, 4=91.45%, 10=0.17%, 20=0.14%, 50=0.01%
  lat (usec)   : 100=0.01%
  cpu          : usr=41.91%, sys=58.07%, ctx=63, majf=0, minf=36
  IO depths    : 1=100.0%, 2=0.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=2560870,0,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=1
randwrite: (groupid=1, jobs=1): err= 0: pid=17416: Wed Dec 23 12:16:52 2026
  write: IOPS=2282, BW=9129KiB/s (9348kB/s)(89.2MiB/10001msec); 0 zone resets
    slat (nsec): min=1692, max=42703, avg=2714.64, stdev=998.57
    clat (usec): min=188, max=204105, avg=434.80, stdev=3672.30
     lat (usec): min=190, max=204108, avg=437.51, stdev=3672.32
    clat percentiles (usec):
     |  1.00th=[   204],  5.00th=[   215], 10.00th=[   225], 20.00th=[   245],
     | 30.00th=[   262], 40.00th=[   273], 50.00th=[   285], 60.00th=[   297],
     | 70.00th=[   310], 80.00th=[   326], 90.00th=[   363], 95.00th=[   449],
     | 99.00th=[  1532], 99.50th=[  3458], 99.90th=[ 25297], 99.95th=[ 44303],
     | 99.99th=[196084]
   bw (  KiB/s): min= 1112, max=12840, per=100.00%, avg=9133.20, stdev=4094.74, samples=20
   iops        : min=  278, max= 3210, avg=2283.30, stdev=1023.69, samples=20
  lat (usec)   : 250=22.66%, 500=73.38%, 750=1.76%, 1000=0.53%
  lat (msec)   : 2=0.96%, 4=0.26%, 10=0.23%, 20=0.10%, 50=0.07%
  lat (msec)   : 100=0.01%, 250=0.04%
  cpu          : usr=1.37%, sys=1.77%, ctx=22829, majf=0, minf=38
  IO depths    : 1=100.0%, 2=0.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=0,22825,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=1

Run status group 0 (all jobs):
   READ: bw=1000MiB/s (1049MB/s), 1000MiB/s-1000MiB/s (1049MB/s-1049MB/s), io=9.77GiB (10.5GB), run=10001-10001msec

Run status group 1 (all jobs):
  WRITE: bw=9129KiB/s (9348kB/s), 9129KiB/s-9129KiB/s (9348kB/s-9348kB/s), io=89.2MiB (93.5MB), run=10001-10001msec

Disk stats (read/write):
  nvme0n1: ios=4666/60210, sectors=66416/1446976, merge=29/90805, ticks=6598/24069, in_queue=30674, util=64.42%
```
