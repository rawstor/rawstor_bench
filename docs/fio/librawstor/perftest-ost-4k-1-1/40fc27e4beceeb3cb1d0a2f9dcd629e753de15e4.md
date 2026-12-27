[&lt; back](..)

# perftest-ost-4k-1-1

2026-12-27 22:31:40

refs/heads/worktree-test-port-isolation

[40fc27e](https://github.com/rawstor/librawstor/commit/40fc27e4beceeb3cb1d0a2f9dcd629e753de15e4)

rw = randread, bs = 4k, iodepth = 1, numjobs = 1

```

randread: (groupid=0, jobs=1): err= 0: pid=18035: Sun Dec 27 22:05:31 2026
  read: IOPS=29.6k, BW=115MiB/s (121MB/s)(1155MiB/10001msec)
    slat (nsec): min=1151, max=114133, avg=1268.34, stdev=600.87
    clat (usec): min=26, max=734, avg=32.39, stdev=15.06
     lat (usec): min=27, max=735, avg=33.65, stdev=15.13
    clat percentiles (usec):
     |  1.00th=[   29],  5.00th=[   29], 10.00th=[   29], 20.00th=[   30],
     | 30.00th=[   30], 40.00th=[   30], 50.00th=[   31], 60.00th=[   32],
     | 70.00th=[   33], 80.00th=[   34], 90.00th=[   35], 95.00th=[   39],
     | 99.00th=[   49], 99.50th=[  101], 99.90th=[  269], 99.95th=[  355],
     | 99.99th=[  465]
   bw (  KiB/s): min=98600, max=130416, per=100.00%, avg=118261.30, stdev=7821.65, samples=20
   iops        : min=24650, max=32604, avg=29565.25, stdev=1955.40, samples=20
  lat (usec)   : 50=99.12%, 100=0.37%, 250=0.38%, 500=0.12%, 750=0.01%
  cpu          : usr=13.54%, sys=34.90%, ctx=295577, majf=0, minf=36
  IO depths    : 1=100.0%, 2=0.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=295580,0,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=1
randwrite: (groupid=1, jobs=1): err= 0: pid=18040: Sun Dec 27 22:05:31 2026
  write: IOPS=3223, BW=12.6MiB/s (13.2MB/s)(126MiB/10001msec); 0 zone resets
    slat (nsec): min=1592, max=18988, avg=2070.87, stdev=633.86
    clat (usec): min=227, max=14651, avg=307.83, stdev=112.16
     lat (usec): min=229, max=14653, avg=309.90, stdev=112.17
    clat percentiles (usec):
     |  1.00th=[  241],  5.00th=[  251], 10.00th=[  255], 20.00th=[  265],
     | 30.00th=[  277], 40.00th=[  293], 50.00th=[  297], 60.00th=[  306],
     | 70.00th=[  310], 80.00th=[  318], 90.00th=[  343], 95.00th=[  392],
     | 99.00th=[  652], 99.50th=[  758], 99.90th=[ 1020], 99.95th=[ 1139],
     | 99.99th=[ 1942]
   bw (  KiB/s): min=12184, max=13368, per=100.00%, avg=12898.15, stdev=311.74, samples=20
   iops        : min= 3046, max= 3342, avg=3224.50, stdev=77.91, samples=20
  lat (usec)   : 250=4.90%, 500=92.22%, 750=2.38%, 1000=0.34%
  lat (msec)   : 2=0.16%, 4=0.01%, 10=0.01%, 20=0.01%
  cpu          : usr=1.75%, sys=3.97%, ctx=32243, majf=0, minf=36
  IO depths    : 1=100.0%, 2=0.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=0,32242,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=1

Run status group 0 (all jobs):
   READ: bw=115MiB/s (121MB/s), 115MiB/s-115MiB/s (121MB/s-121MB/s), io=1155MiB (1211MB), run=10001-10001msec

Run status group 1 (all jobs):
  WRITE: bw=12.6MiB/s (13.2MB/s), 12.6MiB/s-12.6MiB/s (13.2MB/s-13.2MB/s), io=126MiB (132MB), run=10001-10001msec

Disk stats (read/write):
  nvme0n1: ios=2/82531, sectors=16/1703576, merge=0/124650, ticks=1/9556, in_queue=9558, util=34.90%
```
