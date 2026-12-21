[&lt; back](..)

# perftest--without-liburing-ost-4k-1-1

2026-12-21 11:56:08

refs/heads/rawlogstore/04c-subau-ec-fastpath

[e38fab9](https://github.com/rawstor/librawstor/commit/e38fab95c3bdbaff94ee56b5c6cb2174d7e4fd4c)

rw = randread, bs = 4k, iodepth = 1, numjobs = 1

```

randread: (groupid=0, jobs=1): err= 0: pid=17085: Mon Dec 21 11:50:51 2026
  read: IOPS=9738, BW=38.0MiB/s (39.9MB/s)(380MiB/10001msec)
    slat (nsec): min=5390, max=40806, avg=6820.66, stdev=1957.85
    clat (usec): min=70, max=177, avg=94.55, stdev=15.31
     lat (usec): min=77, max=190, avg=101.37, stdev=16.34
    clat percentiles (usec):
     |  1.00th=[   78],  5.00th=[   80], 10.00th=[   81], 20.00th=[   81],
     | 30.00th=[   82], 40.00th=[   84], 50.00th=[   87], 60.00th=[  100],
     | 70.00th=[  106], 80.00th=[  110], 90.00th=[  114], 95.00th=[  123],
     | 99.00th=[  137], 99.50th=[  141], 99.90th=[  151], 99.95th=[  157],
     | 99.99th=[  165]
   bw (  KiB/s): min=33528, max=43262, per=100.00%, avg=38973.95, stdev=3037.89, samples=20
   iops        : min= 8382, max=10815, avg=9743.40, stdev=759.41, samples=20
  lat (usec)   : 100=60.17%, 250=39.83%
  cpu          : usr=22.66%, sys=26.98%, ctx=97399, majf=0, minf=37
  IO depths    : 1=100.0%, 2=0.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=97391,0,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=1
randwrite: (groupid=1, jobs=1): err= 0: pid=17093: Mon Dec 21 11:50:51 2026
  write: IOPS=1942, BW=7768KiB/s (7954kB/s)(75.9MiB/10001msec); 0 zone resets
    slat (nsec): min=8566, max=65713, avg=10720.02, stdev=2593.06
    clat (usec): min=349, max=11002, avg=502.31, stdev=300.71
     lat (usec): min=360, max=11012, avg=513.03, stdev=300.75
    clat percentiles (usec):
     |  1.00th=[  371],  5.00th=[  388], 10.00th=[  400], 20.00th=[  420],
     | 30.00th=[  437], 40.00th=[  453], 50.00th=[  465], 60.00th=[  482],
     | 70.00th=[  498], 80.00th=[  523], 90.00th=[  570], 95.00th=[  635],
     | 99.00th=[ 1045], 99.50th=[ 2999], 99.90th=[ 4113], 99.95th=[ 6128],
     | 99.99th=[ 8848]
   bw (  KiB/s): min= 7080, max= 8320, per=100.00%, avg=7771.40, stdev=309.33, samples=20
   iops        : min= 1770, max= 2080, avg=1942.75, stdev=77.33, samples=20
  lat (usec)   : 500=70.74%, 750=26.65%, 1000=1.55%
  lat (msec)   : 2=0.47%, 4=0.48%, 10=0.10%, 20=0.01%
  cpu          : usr=6.24%, sys=5.92%, ctx=19427, majf=0, minf=37
  IO depths    : 1=100.0%, 2=0.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=0,19422,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=1

Run status group 0 (all jobs):
   READ: bw=38.0MiB/s (39.9MB/s), 38.0MiB/s-38.0MiB/s (39.9MB/s-39.9MB/s), io=380MiB (399MB), run=10001-10001msec

Run status group 1 (all jobs):
  WRITE: bw=7768KiB/s (7954kB/s), 7768KiB/s-7768KiB/s (7954kB/s-7954kB/s), io=75.9MiB (79.6MB), run=10001-10001msec

Disk stats (read/write):
  sda: ios=0/49760, sectors=0/1230592, merge=0/75276, ticks=0/7556, in_queue=7557, util=27.20%
```
