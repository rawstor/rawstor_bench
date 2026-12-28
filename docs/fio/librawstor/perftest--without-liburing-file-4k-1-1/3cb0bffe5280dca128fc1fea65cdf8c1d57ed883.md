[&lt; back](..)

# perftest--without-liburing-file-4k-1-1

2026-12-28 08:50:00

refs/heads/worktree-test-port-isolation

[3cb0bff](https://github.com/rawstor/librawstor/commit/3cb0bffe5280dca128fc1fea65cdf8c1d57ed883)

rw = randread, bs = 4k, iodepth = 1, numjobs = 1

```

randread: (groupid=0, jobs=1): err= 0: pid=18497: Mon Dec 28 08:47:01 2026
  read: IOPS=473k, BW=1847MiB/s (1937MB/s)(18.0GiB/10001msec)
    slat (nsec): min=573, max=47794, avg=676.04, stdev=415.53
    clat (nsec): min=805, max=104271, avg=1304.43, stdev=622.04
     lat (nsec): min=1432, max=104870, avg=1980.47, stdev=776.37
    clat percentiles (nsec):
     |  1.00th=[ 1032],  5.00th=[ 1096], 10.00th=[ 1128], 20.00th=[ 1176],
     | 30.00th=[ 1208], 40.00th=[ 1240], 50.00th=[ 1272], 60.00th=[ 1304],
     | 70.00th=[ 1336], 80.00th=[ 1384], 90.00th=[ 1448], 95.00th=[ 1512],
     | 99.00th=[ 1672], 99.50th=[ 1816], 99.90th=[16192], 99.95th=[17024],
     | 99.99th=[18048]
   bw (  MiB/s): min= 1807, max= 1876, per=100.00%, avg=1849.04, stdev=16.41, samples=20
   iops        : min=462814, max=480280, avg=473354.15, stdev=4200.31, samples=20
  lat (nsec)   : 1000=0.38%
  lat (usec)   : 2=99.23%, 4=0.23%, 10=0.02%, 20=0.14%, 50=0.01%
  lat (usec)   : 100=0.01%, 250=0.01%
  cpu          : usr=50.46%, sys=49.53%, ctx=59, majf=0, minf=36
  IO depths    : 1=100.0%, 2=0.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=4729966,0,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=1
randwrite: (groupid=1, jobs=1): err= 0: pid=18505: Mon Dec 28 08:47:01 2026
  write: IOPS=4950, BW=19.3MiB/s (20.3MB/s)(193MiB/10001msec); 0 zone resets
    slat (nsec): min=915, max=30103, avg=2520.18, stdev=1704.98
    clat (usec): min=118, max=4819, avg=198.83, stdev=47.71
     lat (usec): min=121, max=4828, avg=201.35, stdev=47.89
    clat percentiles (usec):
     |  1.00th=[  153],  5.00th=[  161], 10.00th=[  167], 20.00th=[  176],
     | 30.00th=[  184], 40.00th=[  188], 50.00th=[  192], 60.00th=[  196],
     | 70.00th=[  204], 80.00th=[  212], 90.00th=[  225], 95.00th=[  241],
     | 99.00th=[  404], 99.50th=[  437], 99.90th=[  594], 99.95th=[  693],
     | 99.99th=[  988]
   bw (  KiB/s): min=18712, max=20744, per=100.00%, avg=19812.95, stdev=550.48, samples=20
   iops        : min= 4678, max= 5186, avg=4953.20, stdev=137.67, samples=20
  lat (usec)   : 250=95.60%, 500=4.18%, 750=0.19%, 1000=0.03%
  lat (msec)   : 2=0.01%, 10=0.01%
  cpu          : usr=4.65%, sys=3.63%, ctx=49512, majf=0, minf=36
  IO depths    : 1=100.0%, 2=0.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=0,49509,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=1

Run status group 0 (all jobs):
   READ: bw=1847MiB/s (1937MB/s), 1847MiB/s-1847MiB/s (1937MB/s-1937MB/s), io=18.0GiB (19.4GB), run=10001-10001msec

Run status group 1 (all jobs):
  WRITE: bw=19.3MiB/s (20.3MB/s), 19.3MiB/s-19.3MiB/s (20.3MB/s-20.3MB/s), io=193MiB (203MB), run=10001-10001msec

Disk stats (read/write):
    dm-0: ios=0/331025, sectors=0/2648200, merge=0/0, ticks=0/28025, in_queue=28025, util=27.58%, aggrios=0/108174, aggsectors=0/1590016, aggrmerge=0/90577, aggrticks=0/3605, aggrin_queue=3604, aggrutil=23.66%
  nvme0n1: ios=0/0, sectors=0/0, merge=0/0, ticks=0/0, in_queue=0, util=0.00%
  nvme1n1: ios=0/216349, sectors=0/3180032, merge=0/181155, ticks=0/7210, in_queue=7209, util=23.66%
```
