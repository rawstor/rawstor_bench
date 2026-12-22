[&lt; back](..)

# perftest-file-4k-2-1

2026-12-22 16:28:26

refs/heads/main

[5cac128](https://github.com/rawstor/librawstor/commit/5cac128e114af036a8c42acbcac66ef94dac6aa0)

rw = randread, bs = 4k, iodepth = 2, numjobs = 1

```

randread: (groupid=0, jobs=1): err= 0: pid=16933: Tue Dec 22 16:25:53 2026
  read: IOPS=374k, BW=1463MiB/s (1534MB/s)(14.3GiB/10001msec)
    slat (nsec): min=460, max=38342, avg=548.67, stdev=263.90
    clat (nsec): min=3176, max=96891, avg=4561.15, stdev=823.20
     lat (nsec): min=3727, max=97402, avg=5109.82, stdev=878.29
    clat percentiles (nsec):
     |  1.00th=[ 4128],  5.00th=[ 4192], 10.00th=[ 4256], 20.00th=[ 4320],
     | 30.00th=[ 4384], 40.00th=[ 4448], 50.00th=[ 4448], 60.00th=[ 4512],
     | 70.00th=[ 4576], 80.00th=[ 4640], 90.00th=[ 4768], 95.00th=[ 4832],
     | 99.00th=[ 6560], 99.50th=[ 8896], 99.90th=[15040], 99.95th=[17536],
     | 99.99th=[25472]
   bw (  MiB/s): min= 1442, max= 1477, per=100.00%, avg=1463.48, stdev= 8.84, samples=20
   iops        : min=369180, max=378140, avg=374651.30, stdev=2263.10, samples=20
  lat (usec)   : 4=0.25%, 10=99.27%, 20=0.44%, 50=0.04%, 100=0.01%
  cpu          : usr=44.84%, sys=55.14%, ctx=58, majf=0, minf=37
  IO depths    : 1=0.0%, 2=100.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=3744407,0,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=2
randwrite: (groupid=1, jobs=1): err= 0: pid=16936: Tue Dec 22 16:25:53 2026
  write: IOPS=4710, BW=18.4MiB/s (19.3MB/s)(184MiB/10001msec); 0 zone resets
    slat (nsec): min=591, max=76243, avg=2563.88, stdev=1368.81
    clat (usec): min=236, max=9246, avg=420.55, stdev=270.05
     lat (usec): min=240, max=9247, avg=423.11, stdev=269.98
    clat percentiles (usec):
     |  1.00th=[  265],  5.00th=[  281], 10.00th=[  297], 20.00th=[  322],
     | 30.00th=[  334], 40.00th=[  355], 50.00th=[  371], 60.00th=[  396],
     | 70.00th=[  424], 80.00th=[  474], 90.00th=[  578], 95.00th=[  644],
     | 99.00th=[  889], 99.50th=[ 1811], 99.90th=[ 4015], 99.95th=[ 5932],
     | 99.99th=[ 8029]
   bw (  KiB/s): min=17816, max=19400, per=100.00%, avg=18853.05, stdev=390.29, samples=20
   iops        : min= 4454, max= 4850, avg=4713.20, stdev=97.53, samples=20
  lat (usec)   : 250=0.10%, 500=82.74%, 750=15.11%, 1000=1.29%
  lat (msec)   : 2=0.27%, 4=0.38%, 10=0.10%
  cpu          : usr=4.37%, sys=4.82%, ctx=49435, majf=0, minf=37
  IO depths    : 1=0.0%, 2=100.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=0,47114,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=2

Run status group 0 (all jobs):
   READ: bw=1463MiB/s (1534MB/s), 1463MiB/s-1463MiB/s (1534MB/s-1534MB/s), io=14.3GiB (15.3GB), run=10001-10001msec

Run status group 1 (all jobs):
  WRITE: bw=18.4MiB/s (19.3MB/s), 18.4MiB/s-18.4MiB/s (19.3MB/s-19.3MB/s), io=184MiB (193MB), run=10001-10001msec

Disk stats (read/write):
  sda: ios=0/113210, sectors=0/2578136, merge=0/180772, ticks=0/14433, in_queue=14433, util=33.63%
```
