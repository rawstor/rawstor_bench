[&lt; back](..)

# perftest-file-4k-2-1

2026-12-30 18:21:12

refs/heads/rawlogstore/06-space-accounting

[bb0cfee](https://github.com/rawstor/librawstor/commit/bb0cfeef7edf39b269c13ff52af53ccd017d694a)

rw = randread, bs = 4k, iodepth = 2, numjobs = 1

```

randread: (groupid=0, jobs=1): err= 0: pid=2853: Wed Dec 30 18:05:46 2026
  read: IOPS=356k, BW=1389MiB/s (1457MB/s)(13.6GiB/10001msec)
    slat (nsec): min=420, max=66709, avg=531.46, stdev=259.34
    clat (nsec): min=3575, max=101631, avg=4879.44, stdev=801.88
     lat (nsec): min=4106, max=102201, avg=5410.90, stdev=849.80
    clat percentiles (nsec):
     |  1.00th=[ 4256],  5.00th=[ 4448], 10.00th=[ 4512], 20.00th=[ 4640],
     | 30.00th=[ 4704], 40.00th=[ 4768], 50.00th=[ 4832], 60.00th=[ 4896],
     | 70.00th=[ 4960], 80.00th=[ 5024], 90.00th=[ 5088], 95.00th=[ 5216],
     | 99.00th=[ 6176], 99.50th=[11456], 99.90th=[15424], 99.95th=[18048],
     | 99.99th=[22656]
   bw (  MiB/s): min= 1357, max= 1416, per=100.00%, avg=1390.04, stdev=19.04, samples=20
   iops        : min=347392, max=362576, avg=355850.40, stdev=4874.22, samples=20
  lat (usec)   : 4=0.03%, 10=99.45%, 20=0.49%, 50=0.03%, 100=0.01%
  lat (usec)   : 250=0.01%
  cpu          : usr=40.85%, sys=59.14%, ctx=87, majf=0, minf=36
  IO depths    : 1=0.0%, 2=100.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=3556722,0,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=2
randwrite: (groupid=1, jobs=1): err= 0: pid=2858: Wed Dec 30 18:05:46 2026
  write: IOPS=4375, BW=17.1MiB/s (17.9MB/s)(171MiB/10001msec); 0 zone resets
    slat (nsec): min=520, max=25358, avg=1870.00, stdev=1171.30
    clat (usec): min=196, max=249534, avg=454.37, stdev=2220.19
     lat (usec): min=198, max=249536, avg=456.24, stdev=2220.21
    clat percentiles (usec):
     |  1.00th=[  219],  5.00th=[  233], 10.00th=[  245], 20.00th=[  273],
     | 30.00th=[  293], 40.00th=[  310], 50.00th=[  322], 60.00th=[  347],
     | 70.00th=[  375], 80.00th=[  429], 90.00th=[  529], 95.00th=[  611],
     | 99.00th=[ 1139], 99.50th=[ 2409], 99.90th=[20579], 99.95th=[43254],
     | 99.99th=[96994]
   bw (  KiB/s): min= 4776, max=21136, per=100.00%, avg=17511.20, stdev=4311.59, samples=20
   iops        : min= 1194, max= 5284, avg=4377.75, stdev=1077.87, samples=20
  lat (usec)   : 250=12.03%, 500=75.73%, 750=9.78%, 1000=1.15%
  lat (msec)   : 2=0.77%, 4=0.17%, 10=0.08%, 20=0.17%, 50=0.08%
  lat (msec)   : 100=0.02%, 250=0.01%
  cpu          : usr=2.90%, sys=3.25%, ctx=45532, majf=0, minf=36
  IO depths    : 1=0.0%, 2=100.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=0,43761,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=2

Run status group 0 (all jobs):
   READ: bw=1389MiB/s (1457MB/s), 1389MiB/s-1389MiB/s (1457MB/s-1457MB/s), io=13.6GiB (14.6GB), run=10001-10001msec

Run status group 1 (all jobs):
  WRITE: bw=17.1MiB/s (17.9MB/s), 17.1MiB/s-17.1MiB/s (17.9MB/s-17.9MB/s), io=171MiB (179MB), run=10001-10001msec

Disk stats (read/write):
  nvme0n1: ios=1/103400, sectors=8/3885504, merge=0/156387, ticks=45/213895, in_queue=213945, util=50.01%
```
