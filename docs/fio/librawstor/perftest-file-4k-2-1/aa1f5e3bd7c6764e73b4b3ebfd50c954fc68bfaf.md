[&lt; back](..)

# perftest-file-4k-2-1

2026-12-30 13:19:31

refs/heads/fix/quali-quorum-write-failure

[aa1f5e3](https://github.com/rawstor/librawstor/commit/aa1f5e3bd7c6764e73b4b3ebfd50c954fc68bfaf)

rw = randread, bs = 4k, iodepth = 2, numjobs = 1

```

randread: (groupid=0, jobs=1): err= 0: pid=2538: Wed Dec 30 13:19:05 2026
  read: IOPS=637k, BW=2489MiB/s (2610MB/s)(24.3GiB/10001msec)
    slat (nsec): min=305, max=102673, avg=407.69, stdev=353.34
    clat (nsec): min=1863, max=106526, avg=2593.93, stdev=997.65
     lat (usec): min=2, max=108, avg= 3.00, stdev= 1.08
    clat percentiles (nsec):
     |  1.00th=[ 2192],  5.00th=[ 2288], 10.00th=[ 2352], 20.00th=[ 2416],
     | 30.00th=[ 2448], 40.00th=[ 2480], 50.00th=[ 2512], 60.00th=[ 2576],
     | 70.00th=[ 2608], 80.00th=[ 2672], 90.00th=[ 2736], 95.00th=[ 2800],
     | 99.00th=[ 3280], 99.50th=[ 4448], 99.90th=[21632], 99.95th=[22400],
     | 99.99th=[23424]
   bw (  MiB/s): min= 2426, max= 2529, per=100.00%, avg=2490.67, stdev=23.30, samples=20
   iops        : min=621200, max=647460, avg=637611.20, stdev=5965.58, samples=20
  lat (usec)   : 2=0.01%, 4=99.41%, 10=0.30%, 20=0.09%, 50=0.20%
  lat (usec)   : 100=0.01%, 250=0.01%
  cpu          : usr=52.17%, sys=47.81%, ctx=51, majf=0, minf=37
  IO depths    : 1=0.0%, 2=100.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=6372286,0,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=2
randwrite: (groupid=1, jobs=1): err= 0: pid=2543: Wed Dec 30 13:19:05 2026
  write: IOPS=9500, BW=37.1MiB/s (38.9MB/s)(371MiB/10001msec); 0 zone resets
    slat (nsec): min=502, max=44780, avg=1507.09, stdev=1356.75
    clat (usec): min=76, max=2872, avg=208.43, stdev=62.95
     lat (usec): min=78, max=2873, avg=209.94, stdev=62.96
    clat percentiles (usec):
     |  1.00th=[  129],  5.00th=[  155], 10.00th=[  161], 20.00th=[  169],
     | 30.00th=[  176], 40.00th=[  180], 50.00th=[  186], 60.00th=[  194],
     | 70.00th=[  210], 80.00th=[  237], 90.00th=[  314], 95.00th=[  338],
     | 99.00th=[  396], 99.50th=[  424], 99.90th=[  586], 99.95th=[  619],
     | 99.99th=[  979]
   bw (  KiB/s): min=36793, max=38904, per=100.00%, avg=38023.65, stdev=646.83, samples=20
   iops        : min= 9198, max= 9726, avg=9505.85, stdev=161.73, samples=20
  lat (usec)   : 100=0.03%, 250=82.35%, 500=17.42%, 750=0.18%, 1000=0.01%
  lat (msec)   : 2=0.01%, 4=0.01%
  cpu          : usr=5.24%, sys=3.18%, ctx=94358, majf=0, minf=37
  IO depths    : 1=0.0%, 2=100.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=0,95019,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=2

Run status group 0 (all jobs):
   READ: bw=2489MiB/s (2610MB/s), 2489MiB/s-2489MiB/s (2610MB/s-2610MB/s), io=24.3GiB (26.1GB), run=10001-10001msec

Run status group 1 (all jobs):
  WRITE: bw=37.1MiB/s (38.9MB/s), 37.1MiB/s-37.1MiB/s (38.9MB/s-38.9MB/s), io=371MiB (389MB), run=10001-10001msec

Disk stats (read/write):
    dm-0: ios=0/495119, sectors=0/3960952, merge=0/0, ticks=0/22084, in_queue=22084, util=34.29%, aggrios=0/159068, aggsectors=0/2309684, aggrmerge=0/129642, aggrticks=0/4958, aggrin_queue=4958, aggrutil=30.17%
  nvme0n1: ios=0/1, sectors=0/16, merge=0/1, ticks=0/1, in_queue=1, util=0.00%
  nvme1n1: ios=0/318135, sectors=0/4619352, merge=0/259284, ticks=0/9916, in_queue=9916, util=30.17%
```
