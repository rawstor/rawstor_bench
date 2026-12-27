[&lt; back](..)

# perftest--without-liburing-ost-4k-1-1

2026-12-27 23:41:20

refs/heads/worktree-fix-tests-nofile-limit

[17ae2be](https://github.com/rawstor/librawstor/commit/17ae2be2a3c944b6ded2fffb5af56efc562f4f82)

rw = randread, bs = 4k, iodepth = 1, numjobs = 1

```

randread: (groupid=0, jobs=1): err= 0: pid=18697: Sun Dec 27 23:13:31 2026
  read: IOPS=9247, BW=36.1MiB/s (37.9MB/s)(361MiB/10001msec)
    slat (nsec): min=5701, max=43090, avg=7261.45, stdev=2107.21
    clat (usec): min=77, max=1501, avg=99.45, stdev=16.55
     lat (usec): min=83, max=1511, avg=106.71, stdev=17.20
    clat percentiles (usec):
     |  1.00th=[   81],  5.00th=[   84], 10.00th=[   84], 20.00th=[   86],
     | 30.00th=[   87], 40.00th=[   89], 50.00th=[   94], 60.00th=[  104],
     | 70.00th=[  112], 80.00th=[  114], 90.00th=[  119], 95.00th=[  127],
     | 99.00th=[  141], 99.50th=[  145], 99.90th=[  155], 99.95th=[  163],
     | 99.99th=[  206]
   bw (  KiB/s): min=34360, max=39304, per=100.00%, avg=37011.10, stdev=1588.69, samples=20
   iops        : min= 8590, max= 9826, avg=9252.70, stdev=397.19, samples=20
  lat (usec)   : 100=57.95%, 250=42.04%, 500=0.01%
  lat (msec)   : 2=0.01%
  cpu          : usr=24.31%, sys=25.50%, ctx=92500, majf=0, minf=36
  IO depths    : 1=100.0%, 2=0.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=92487,0,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=1
randwrite: (groupid=1, jobs=1): err= 0: pid=18708: Sun Dec 27 23:13:31 2026
  write: IOPS=2021, BW=8086KiB/s (8280kB/s)(79.0MiB/10001msec); 0 zone resets
    slat (nsec): min=8926, max=44312, avg=11525.13, stdev=2873.45
    clat (usec): min=336, max=6052, avg=481.17, stdev=144.74
     lat (usec): min=346, max=6064, avg=492.70, stdev=144.77
    clat percentiles (usec):
     |  1.00th=[  371],  5.00th=[  396], 10.00th=[  408], 20.00th=[  429],
     | 30.00th=[  449], 40.00th=[  461], 50.00th=[  469], 60.00th=[  482],
     | 70.00th=[  490], 80.00th=[  502], 90.00th=[  529], 95.00th=[  570],
     | 99.00th=[  807], 99.50th=[ 1254], 99.90th=[ 2212], 99.95th=[ 2769],
     | 99.99th=[ 4555]
   bw (  KiB/s): min= 7791, max= 8336, per=100.00%, avg=8089.95, stdev=139.09, samples=20
   iops        : min= 1947, max= 2084, avg=2022.45, stdev=34.86, samples=20
  lat (usec)   : 500=78.30%, 750=20.35%, 1000=0.71%
  lat (msec)   : 2=0.46%, 4=0.15%, 10=0.03%
  cpu          : usr=7.35%, sys=6.05%, ctx=20222, majf=0, minf=36
  IO depths    : 1=100.0%, 2=0.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=0,20218,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=1

Run status group 0 (all jobs):
   READ: bw=36.1MiB/s (37.9MB/s), 36.1MiB/s-36.1MiB/s (37.9MB/s-37.9MB/s), io=361MiB (379MB), run=10001-10001msec

Run status group 1 (all jobs):
  WRITE: bw=8086KiB/s (8280kB/s), 8086KiB/s-8086KiB/s (8280kB/s-8280kB/s), io=79.0MiB (82.8MB), run=10001-10001msec

Disk stats (read/write):
  sda: ios=0/51807, sectors=0/1088624, merge=0/78552, ticks=0/6872, in_queue=6872, util=25.04%
```
