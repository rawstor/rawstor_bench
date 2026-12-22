[&lt; back](..)

# perftest--without-liburing-ost-4k-2-1

2026-12-22 16:28:26

refs/heads/main

[5cac128](https://github.com/rawstor/librawstor/commit/5cac128e114af036a8c42acbcac66ef94dac6aa0)

rw = randread, bs = 4k, iodepth = 2, numjobs = 1

```

randread: (groupid=0, jobs=1): err= 0: pid=16907: Tue Dec 22 16:25:47 2026
  read: IOPS=43.0k, BW=168MiB/s (176MB/s)(1681MiB/10001msec)
    slat (nsec): min=474, max=76018, avg=1972.93, stdev=1207.33
    clat (usec): min=17, max=3131, avg=44.24, stdev=20.83
     lat (usec): min=18, max=3141, avg=46.21, stdev=20.73
    clat percentiles (usec):
     |  1.00th=[   21],  5.00th=[   23], 10.00th=[   25], 20.00th=[   28],
     | 30.00th=[   30], 40.00th=[   39], 50.00th=[   45], 60.00th=[   53],
     | 70.00th=[   56], 80.00th=[   58], 90.00th=[   62], 95.00th=[   67],
     | 99.00th=[   79], 99.50th=[   86], 99.90th=[  262], 99.95th=[  330],
     | 99.99th=[  469]
   bw (  KiB/s): min=141923, max=231344, per=100.00%, avg=172237.60, stdev=25518.19, samples=20
   iops        : min=35480, max=57836, avg=43059.40, stdev=6379.51, samples=20
  lat (usec)   : 20=0.30%, 50=56.42%, 100=43.04%, 250=0.13%, 500=0.11%
  lat (usec)   : 750=0.01%, 1000=0.01%
  lat (msec)   : 2=0.01%, 4=0.01%
  cpu          : usr=30.37%, sys=31.76%, ctx=212763, majf=0, minf=36
  IO depths    : 1=0.0%, 2=100.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=430371,0,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=2
randwrite: (groupid=1, jobs=1): err= 0: pid=16921: Tue Dec 22 16:25:47 2026
  write: IOPS=6957, BW=27.2MiB/s (28.5MB/s)(272MiB/10001msec); 0 zone resets
    slat (nsec): min=678, max=42573, avg=5223.07, stdev=3578.68
    clat (usec): min=155, max=1548, avg=281.57, stdev=37.91
     lat (usec): min=160, max=1557, avg=286.80, stdev=38.41
    clat percentiles (usec):
     |  1.00th=[  208],  5.00th=[  227], 10.00th=[  237], 20.00th=[  251],
     | 30.00th=[  262], 40.00th=[  269], 50.00th=[  281], 60.00th=[  289],
     | 70.00th=[  297], 80.00th=[  310], 90.00th=[  326], 95.00th=[  343],
     | 99.00th=[  383], 99.50th=[  404], 99.90th=[  453], 99.95th=[  474],
     | 99.99th=[  857]
   bw (  KiB/s): min=26216, max=29699, per=100.00%, avg=27846.30, stdev=1206.60, samples=20
   iops        : min= 6554, max= 7424, avg=6961.45, stdev=301.57, samples=20
  lat (usec)   : 250=19.17%, 500=80.80%, 750=0.02%, 1000=0.01%
  lat (msec)   : 2=0.01%
  cpu          : usr=10.39%, sys=7.79%, ctx=38593, majf=0, minf=36
  IO depths    : 1=0.0%, 2=100.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=0,69582,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=2

Run status group 0 (all jobs):
   READ: bw=168MiB/s (176MB/s), 168MiB/s-168MiB/s (176MB/s-176MB/s), io=1681MiB (1763MB), run=10001-10001msec

Run status group 1 (all jobs):
  WRITE: bw=27.2MiB/s (28.5MB/s), 27.2MiB/s-27.2MiB/s (28.5MB/s-28.5MB/s), io=272MiB (285MB), run=10001-10001msec

Disk stats (read/write):
    dm-0: ios=0/371403, sectors=0/2971224, merge=0/0, ticks=0/66927, in_queue=66927, util=24.94%, aggrios=0/109076, aggsectors=0/1703568, aggrmerge=0/103869, aggrticks=0/3418, aggrin_queue=3418, aggrutil=21.60%
  nvme0n1: ios=0/0, sectors=0/0, merge=0/0, ticks=0/0, in_queue=0, util=0.00%
  nvme1n1: ios=0/218153, sectors=0/3407136, merge=0/207739, ticks=0/6836, in_queue=6836, util=21.60%
```
