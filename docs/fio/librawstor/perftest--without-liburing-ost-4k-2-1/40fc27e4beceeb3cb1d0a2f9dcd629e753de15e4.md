[&lt; back](..)

# perftest--without-liburing-ost-4k-2-1

2026-12-27 22:31:40

refs/heads/worktree-test-port-isolation

[40fc27e](https://github.com/rawstor/librawstor/commit/40fc27e4beceeb3cb1d0a2f9dcd629e753de15e4)

rw = randread, bs = 4k, iodepth = 2, numjobs = 1

```

randread: (groupid=0, jobs=1): err= 0: pid=18529: Sun Dec 27 22:04:12 2026
  read: IOPS=29.8k, BW=116MiB/s (122MB/s)(1164MiB/10001msec)
    slat (nsec): min=541, max=43586, avg=3931.15, stdev=1578.21
    clat (usec): min=28, max=1811, avg=62.62, stdev=15.15
     lat (usec): min=31, max=1819, avg=66.56, stdev=15.43
    clat percentiles (usec):
     |  1.00th=[   34],  5.00th=[   43], 10.00th=[   48], 20.00th=[   53],
     | 30.00th=[   56], 40.00th=[   58], 50.00th=[   61], 60.00th=[   64],
     | 70.00th=[   69], 80.00th=[   73], 90.00th=[   80], 95.00th=[   88],
     | 99.00th=[  104], 99.50th=[  113], 99.90th=[  127], 99.95th=[  135],
     | 99.99th=[  237]
   bw (  KiB/s): min=107904, max=132296, per=100.00%, avg=119234.60, stdev=7005.84, samples=20
   iops        : min=26976, max=33074, avg=29808.60, stdev=1751.49, samples=20
  lat (usec)   : 50=13.38%, 100=85.22%, 250=1.40%, 500=0.01%, 750=0.01%
  lat (usec)   : 1000=0.01%
  lat (msec)   : 2=0.01%
  cpu          : usr=31.58%, sys=43.74%, ctx=136184, majf=0, minf=36
  IO depths    : 1=0.0%, 2=100.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=297943,0,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=2
randwrite: (groupid=1, jobs=1): err= 0: pid=18540: Sun Dec 27 22:04:12 2026
  write: IOPS=3804, BW=14.9MiB/s (15.6MB/s)(149MiB/10001msec); 0 zone resets
    slat (nsec): min=972, max=168023, avg=8532.26, stdev=3228.97
    clat (usec): min=272, max=178220, avg=515.72, stdev=3115.67
     lat (usec): min=278, max=178229, avg=524.26, stdev=3115.69
    clat percentiles (usec):
     |  1.00th=[   306],  5.00th=[   326], 10.00th=[   338], 20.00th=[   355],
     | 30.00th=[   371], 40.00th=[   383], 50.00th=[   392], 60.00th=[   404],
     | 70.00th=[   416], 80.00th=[   437], 90.00th=[   486], 95.00th=[   603],
     | 99.00th=[  1598], 99.50th=[  3130], 99.90th=[ 12518], 99.95th=[ 68682],
     | 99.99th=[158335]
   bw (  KiB/s): min= 5048, max=19432, per=100.00%, avg=15226.30, stdev=4215.58, samples=20
   iops        : min= 1262, max= 4858, avg=3806.50, stdev=1053.88, samples=20
  lat (usec)   : 500=91.27%, 750=6.19%, 1000=1.00%
  lat (msec)   : 2=0.79%, 4=0.41%, 10=0.21%, 20=0.07%, 50=0.01%
  lat (msec)   : 100=0.02%, 250=0.04%
  cpu          : usr=8.79%, sys=9.50%, ctx=35616, majf=0, minf=36
  IO depths    : 1=0.0%, 2=100.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=0,38048,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=2

Run status group 0 (all jobs):
   READ: bw=116MiB/s (122MB/s), 116MiB/s-116MiB/s (122MB/s-122MB/s), io=1164MiB (1220MB), run=10001-10001msec

Run status group 1 (all jobs):
  WRITE: bw=14.9MiB/s (15.6MB/s), 14.9MiB/s-14.9MiB/s (15.6MB/s-15.6MB/s), io=149MiB (156MB), run=10001-10001msec

Disk stats (read/write):
  nvme0n1: ios=1/90580, sectors=8/1847040, merge=0/134676, ticks=0/14951, in_queue=14952, util=34.44%
```
