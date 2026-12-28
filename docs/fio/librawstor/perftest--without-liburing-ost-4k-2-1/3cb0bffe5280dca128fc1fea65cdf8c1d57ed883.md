[&lt; back](..)

# perftest--without-liburing-ost-4k-2-1

2026-12-28 08:50:00

refs/heads/worktree-test-port-isolation

[3cb0bff](https://github.com/rawstor/librawstor/commit/3cb0bffe5280dca128fc1fea65cdf8c1d57ed883)

rw = randread, bs = 4k, iodepth = 2, numjobs = 1

```

randread: (groupid=0, jobs=1): err= 0: pid=18574: Mon Dec 28 08:42:11 2026
  read: IOPS=36.6k, BW=143MiB/s (150MB/s)(1429MiB/10001msec)
    slat (nsec): min=489, max=90354, avg=1825.76, stdev=978.28
    clat (usec): min=17, max=2873, avg=52.59, stdev=15.62
     lat (usec): min=18, max=2874, avg=54.42, stdev=15.37
    clat percentiles (usec):
     |  1.00th=[   22],  5.00th=[   24], 10.00th=[   27], 20.00th=[   49],
     | 30.00th=[   55], 40.00th=[   56], 50.00th=[   57], 60.00th=[   58],
     | 70.00th=[   58], 80.00th=[   60], 90.00th=[   64], 95.00th=[   70],
     | 99.00th=[   81], 99.50th=[   88], 99.90th=[  101], 99.95th=[  133],
     | 99.99th=[  231]
   bw (  KiB/s): min=133266, max=173144, per=100.00%, avg=146423.75, stdev=12762.42, samples=20
   iops        : min=33316, max=43286, avg=36605.80, stdev=3190.61, samples=20
  lat (usec)   : 20=0.29%, 50=20.02%, 100=79.58%, 250=0.10%, 500=0.01%
  lat (usec)   : 750=0.01%
  lat (msec)   : 2=0.01%, 4=0.01%
  cpu          : usr=24.17%, sys=32.55%, ctx=178862, majf=0, minf=36
  IO depths    : 1=0.0%, 2=100.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=365847,0,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=2
randwrite: (groupid=1, jobs=1): err= 0: pid=18585: Mon Dec 28 08:42:11 2026
  write: IOPS=7352, BW=28.7MiB/s (30.1MB/s)(287MiB/10001msec); 0 zone resets
    slat (nsec): min=704, max=38493, avg=5095.30, stdev=3397.72
    clat (usec): min=147, max=2058, avg=266.28, stdev=36.81
     lat (usec): min=151, max=2066, avg=271.37, stdev=37.20
    clat percentiles (usec):
     |  1.00th=[  200],  5.00th=[  217], 10.00th=[  225], 20.00th=[  237],
     | 30.00th=[  247], 40.00th=[  255], 50.00th=[  265], 60.00th=[  273],
     | 70.00th=[  285], 80.00th=[  293], 90.00th=[  310], 95.00th=[  322],
     | 99.00th=[  363], 99.50th=[  379], 99.90th=[  424], 99.95th=[  453],
     | 99.99th=[  988]
   bw (  KiB/s): min=27768, max=30544, per=100.00%, avg=29423.80, stdev=671.51, samples=20
   iops        : min= 6942, max= 7636, avg=7355.80, stdev=167.85, samples=20
  lat (usec)   : 250=34.10%, 500=65.86%, 750=0.02%, 1000=0.01%
  lat (msec)   : 2=0.01%, 4=0.01%
  cpu          : usr=10.51%, sys=7.81%, ctx=41633, majf=0, minf=36
  IO depths    : 1=0.0%, 2=100.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=0,73528,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=2

Run status group 0 (all jobs):
   READ: bw=143MiB/s (150MB/s), 143MiB/s-143MiB/s (150MB/s-150MB/s), io=1429MiB (1499MB), run=10001-10001msec

Run status group 1 (all jobs):
  WRITE: bw=28.7MiB/s (30.1MB/s), 28.7MiB/s-28.7MiB/s (30.1MB/s-30.1MB/s), io=287MiB (301MB), run=10001-10001msec

Disk stats (read/write):
    dm-0: ios=25/381873, sectors=200/3054984, merge=0/0, ticks=25/23565, in_queue=23590, util=24.99%, aggrios=0/113389, aggsectors=100/1755084, aggrmerge=12/105996, aggrticks=0/3568, aggrin_queue=3568, aggrutil=21.76%
  nvme0n1: ios=1/0, sectors=200/0, merge=24/0, ticks=1/0, in_queue=1, util=0.00%
  nvme1n1: ios=0/226778, sectors=0/3510168, merge=0/211993, ticks=0/7136, in_queue=7136, util=21.76%
```
