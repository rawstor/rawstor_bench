[&lt; back](..)

# perftest-file-4k-1-1

2026-12-12 22:56:56

refs/heads/add/mds-reconfiguration-plans

[1eb3f95](https://github.com/rawstor/librawstor/commit/1eb3f9585c2efde3d63afb499bbaa4e448fa47fc)

rw = randread, bs = 4k, iodepth = 1, numjobs = 1

```

randread: (groupid=0, jobs=1): err= 0: pid=17199: Sat Dec 12 22:56:31 2026
  read: IOPS=343k, BW=1340MiB/s (1405MB/s)(13.1GiB/10001msec)
    slat (nsec): min=440, max=129663, avg=494.71, stdev=331.13
    clat (nsec): min=1753, max=191348, avg=2170.27, stdev=744.41
     lat (nsec): min=2234, max=191819, avg=2664.98, stdev=822.60
    clat percentiles (nsec):
     |  1.00th=[ 1880],  5.00th=[ 1992], 10.00th=[ 2008], 20.00th=[ 2064],
     | 30.00th=[ 2096], 40.00th=[ 2096], 50.00th=[ 2128], 60.00th=[ 2128],
     | 70.00th=[ 2160], 80.00th=[ 2192], 90.00th=[ 2288], 95.00th=[ 2384],
     | 99.00th=[ 2896], 99.50th=[ 3440], 99.90th=[11200], 99.95th=[13120],
     | 99.99th=[22144]
   bw (  MiB/s): min= 1291, max= 1354, per=100.00%, avg=1341.10, stdev=14.56, samples=20
   iops        : min=330585, max=346684, avg=343322.60, stdev=3727.21, samples=20
  lat (usec)   : 2=6.71%, 4=92.97%, 10=0.09%, 20=0.22%, 50=0.01%
  lat (usec)   : 100=0.01%, 250=0.01%
  cpu          : usr=40.35%, sys=59.64%, ctx=67, majf=0, minf=36
  IO depths    : 1=100.0%, 2=0.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=3431365,0,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=1
randwrite: (groupid=1, jobs=1): err= 0: pid=17207: Sat Dec 12 22:56:31 2026
  write: IOPS=2796, BW=10.9MiB/s (11.5MB/s)(109MiB/10001msec); 0 zone resets
    slat (nsec): min=1222, max=23795, avg=2338.10, stdev=904.39
    clat (usec): min=210, max=5083, avg=353.93, stdev=162.34
     lat (usec): min=212, max=5086, avg=356.27, stdev=162.36
    clat percentiles (usec):
     |  1.00th=[  249],  5.00th=[  265], 10.00th=[  273], 20.00th=[  293],
     | 30.00th=[  314], 40.00th=[  326], 50.00th=[  334], 60.00th=[  347],
     | 70.00th=[  359], 80.00th=[  375], 90.00th=[  412], 95.00th=[  469],
     | 99.00th=[  758], 99.50th=[ 1467], 99.90th=[ 2409], 99.95th=[ 2638],
     | 99.99th=[ 4948]
   bw (  KiB/s): min=10416, max=11728, per=100.00%, avg=11192.70, stdev=405.44, samples=20
   iops        : min= 2604, max= 2932, avg=2798.10, stdev=101.34, samples=20
  lat (usec)   : 250=1.17%, 500=95.09%, 750=2.74%, 1000=0.33%
  lat (msec)   : 2=0.35%, 4=0.31%, 10=0.02%
  cpu          : usr=2.27%, sys=2.48%, ctx=27973, majf=0, minf=36
  IO depths    : 1=100.0%, 2=0.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=0,27972,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=1

Run status group 0 (all jobs):
   READ: bw=1340MiB/s (1405MB/s), 1340MiB/s-1340MiB/s (1405MB/s-1405MB/s), io=13.1GiB (14.1GB), run=10001-10001msec

Run status group 1 (all jobs):
  WRITE: bw=10.9MiB/s (11.5MB/s), 10.9MiB/s-10.9MiB/s (11.5MB/s-11.5MB/s), io=109MiB (115MB), run=10001-10001msec

Disk stats (read/write):
  sda: ios=3/71407, sectors=32/1634504, merge=0/107741, ticks=1/9665, in_queue=9667, util=35.73%
```
