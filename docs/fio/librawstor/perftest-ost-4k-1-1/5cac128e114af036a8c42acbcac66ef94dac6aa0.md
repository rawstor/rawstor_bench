[&lt; back](..)

# perftest-ost-4k-1-1

2026-12-22 16:28:26

refs/heads/main

[5cac128](https://github.com/rawstor/librawstor/commit/5cac128e114af036a8c42acbcac66ef94dac6aa0)

rw = randread, bs = 4k, iodepth = 1, numjobs = 1

```

randread: (groupid=0, jobs=1): err= 0: pid=16721: Tue Dec 22 16:25:20 2026
  read: IOPS=20.4k, BW=79.9MiB/s (83.7MB/s)(799MiB/10001msec)
    slat (nsec): min=1882, max=58797, avg=2691.20, stdev=1038.25
    clat (usec): min=36, max=1039, avg=45.70, stdev=10.90
     lat (usec): min=38, max=1042, avg=48.39, stdev=11.48
    clat percentiles (usec):
     |  1.00th=[   38],  5.00th=[   38], 10.00th=[   39], 20.00th=[   39],
     | 30.00th=[   40], 40.00th=[   40], 50.00th=[   41], 60.00th=[   44],
     | 70.00th=[   51], 80.00th=[   55], 90.00th=[   58], 95.00th=[   61],
     | 99.00th=[   75], 99.50th=[   79], 99.90th=[  147], 99.95th=[  190],
     | 99.99th=[  343]
   bw (  KiB/s): min=69488, max=95496, per=100.00%, avg=81815.20, stdev=8622.33, samples=20
   iops        : min=17372, max=23874, avg=20453.70, stdev=2155.61, samples=20
  lat (usec)   : 50=67.75%, 100=32.12%, 250=0.11%, 500=0.02%, 750=0.01%
  lat (msec)   : 2=0.01%
  cpu          : usr=18.16%, sys=31.22%, ctx=204452, majf=0, minf=36
  IO depths    : 1=100.0%, 2=0.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=204445,0,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=1
randwrite: (groupid=1, jobs=1): err= 0: pid=16725: Tue Dec 22 16:25:20 2026
  write: IOPS=2423, BW=9694KiB/s (9926kB/s)(94.7MiB/10001msec); 0 zone resets
    slat (nsec): min=3345, max=34200, avg=6079.10, stdev=1410.88
    clat (usec): min=251, max=48134, avg=405.26, stdev=876.90
     lat (usec): min=255, max=48140, avg=411.34, stdev=876.95
    clat percentiles (usec):
     |  1.00th=[  269],  5.00th=[  277], 10.00th=[  289], 20.00th=[  306],
     | 30.00th=[  322], 40.00th=[  334], 50.00th=[  343], 60.00th=[  351],
     | 70.00th=[  363], 80.00th=[  375], 90.00th=[  400], 95.00th=[  449],
     | 99.00th=[ 1303], 99.50th=[ 2966], 99.90th=[14091], 99.95th=[16712],
     | 99.99th=[32900]
   bw (  KiB/s): min= 5872, max=11248, per=100.00%, avg=9697.85, stdev=1433.11, samples=20
   iops        : min= 1468, max= 2812, avg=2424.45, stdev=358.29, samples=20
  lat (usec)   : 500=96.29%, 750=1.75%, 1000=0.48%
  lat (msec)   : 2=0.86%, 4=0.20%, 10=0.23%, 20=0.15%, 50=0.03%
  cpu          : usr=4.13%, sys=4.93%, ctx=24238, majf=0, minf=36
  IO depths    : 1=100.0%, 2=0.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=0,24237,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=1

Run status group 0 (all jobs):
   READ: bw=79.9MiB/s (83.7MB/s), 79.9MiB/s-79.9MiB/s (83.7MB/s-83.7MB/s), io=799MiB (837MB), run=10001-10001msec

Run status group 1 (all jobs):
  WRITE: bw=9694KiB/s (9926kB/s), 9694KiB/s-9694KiB/s (9926kB/s-9926kB/s), io=94.7MiB (99.3MB), run=10001-10001msec

Disk stats (read/write):
  nvme0n1: ios=1/61677, sectors=8/1462736, merge=0/92742, ticks=1/36867, in_queue=36869, util=34.42%
```
