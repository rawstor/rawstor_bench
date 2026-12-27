[&lt; back](..)

# perftest--without-liburing-file-4k-2-1

2026-12-27 23:41:20

refs/heads/worktree-fix-tests-nofile-limit

[17ae2be](https://github.com/rawstor/librawstor/commit/17ae2be2a3c944b6ded2fffb5af56efc562f4f82)

rw = randread, bs = 4k, iodepth = 2, numjobs = 1

```

randread: (groupid=0, jobs=1): err= 0: pid=18074: Sun Dec 27 23:16:00 2026
  read: IOPS=266k, BW=1038MiB/s (1089MB/s)(10.1GiB/10001msec)
    slat (nsec): min=1342, max=132228, avg=1607.69, stdev=490.10
    clat (nsec): min=4477, max=136485, avg=5719.15, stdev=905.85
     lat (usec): min=6, max=138, avg= 7.33, stdev= 1.04
    clat percentiles (nsec):
     |  1.00th=[ 5280],  5.00th=[ 5344], 10.00th=[ 5408], 20.00th=[ 5472],
     | 30.00th=[ 5536], 40.00th=[ 5600], 50.00th=[ 5664], 60.00th=[ 5664],
     | 70.00th=[ 5728], 80.00th=[ 5792], 90.00th=[ 5920], 95.00th=[ 6048],
     | 99.00th=[ 7136], 99.50th=[13248], 99.90th=[15552], 99.95th=[19072],
     | 99.99th=[35584]
   bw (  MiB/s): min= 1007, max= 1047, per=100.00%, avg=1039.04, stdev= 8.93, samples=20
   iops        : min=257808, max=268188, avg=265994.20, stdev=2286.71, samples=20
  lat (usec)   : 10=99.38%, 20=0.58%, 50=0.04%, 100=0.01%, 250=0.01%
  cpu          : usr=41.51%, sys=58.47%, ctx=67, majf=0, minf=36
  IO depths    : 1=0.0%, 2=100.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=2658634,0,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=2
randwrite: (groupid=1, jobs=1): err= 0: pid=18081: Sun Dec 27 23:16:00 2026
  write: IOPS=1852, BW=7410KiB/s (7588kB/s)(72.4MiB/10012msec); 0 zone resets
    slat (nsec): min=1682, max=93090, avg=3447.70, stdev=1612.92
    clat (usec): min=200, max=353932, avg=1078.85, stdev=9748.43
     lat (usec): min=203, max=353935, avg=1082.30, stdev=9748.46
    clat percentiles (usec):
     |  1.00th=[   231],  5.00th=[   251], 10.00th=[   269], 20.00th=[   289],
     | 30.00th=[   306], 40.00th=[   318], 50.00th=[   338], 60.00th=[   355],
     | 70.00th=[   379], 80.00th=[   416], 90.00th=[   519], 95.00th=[  1090],
     | 99.00th=[ 13960], 99.50th=[ 29492], 99.90th=[175113], 99.95th=[250610],
     | 99.99th=[354419]
   bw (  KiB/s): min= 1280, max=17888, per=100.00%, avg=7421.00, stdev=4838.26, samples=20
   iops        : min=  320, max= 4472, avg=1855.20, stdev=1209.57, samples=20
  lat (usec)   : 250=5.04%, 500=84.20%, 750=4.09%, 1000=1.34%
  lat (msec)   : 2=2.47%, 4=1.03%, 10=0.57%, 20=0.59%, 50=0.40%
  lat (msec)   : 100=0.16%, 250=0.08%, 500=0.05%
  cpu          : usr=1.57%, sys=1.51%, ctx=16910, majf=0, minf=40
  IO depths    : 1=0.0%, 2=100.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=0,18546,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=2

Run status group 0 (all jobs):
   READ: bw=1038MiB/s (1089MB/s), 1038MiB/s-1038MiB/s (1089MB/s-1089MB/s), io=10.1GiB (10.9GB), run=10001-10001msec

Run status group 1 (all jobs):
  WRITE: bw=7410KiB/s (7588kB/s), 7410KiB/s-7410KiB/s (7588kB/s-7588kB/s), io=72.4MiB (76.0MB), run=10012-10012msec

Disk stats (read/write):
  nvme0n1: ios=18/45420, sectors=920/989952, merge=0/72466, ticks=4/19386, in_queue=19391, util=44.62%
```
