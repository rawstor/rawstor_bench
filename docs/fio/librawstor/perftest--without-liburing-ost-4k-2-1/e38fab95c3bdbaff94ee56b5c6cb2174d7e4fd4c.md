[&lt; back](..)

# perftest--without-liburing-ost-4k-2-1

2026-12-21 11:56:08

refs/heads/rawlogstore/04c-subau-ec-fastpath

[e38fab9](https://github.com/rawstor/librawstor/commit/e38fab95c3bdbaff94ee56b5c6cb2174d7e4fd4c)

rw = randread, bs = 4k, iodepth = 2, numjobs = 1

```

randread: (groupid=0, jobs=1): err= 0: pid=17075: Mon Dec 21 11:50:52 2026
  read: IOPS=28.9k, BW=113MiB/s (118MB/s)(1129MiB/10001msec)
    slat (nsec): min=815, max=53851, avg=4486.61, stdev=1689.93
    clat (usec): min=26, max=4017, avg=64.00, stdev=22.20
     lat (usec): min=29, max=4020, avg=68.49, stdev=22.29
    clat percentiles (usec):
     |  1.00th=[   33],  5.00th=[   45], 10.00th=[   50], 20.00th=[   55],
     | 30.00th=[   58], 40.00th=[   60], 50.00th=[   62], 60.00th=[   65],
     | 70.00th=[   69], 80.00th=[   74], 90.00th=[   81], 95.00th=[   89],
     | 99.00th=[  108], 99.50th=[  116], 99.90th=[  141], 99.95th=[  163],
     | 99.99th=[  603]
   bw (  KiB/s): min=100720, max=122880, per=100.00%, avg=115705.45, stdev=6058.57, samples=20
   iops        : min=25180, max=30720, avg=28926.25, stdev=1514.61, samples=20
  lat (usec)   : 50=10.96%, 100=87.28%, 250=1.73%, 500=0.02%, 750=0.01%
  lat (usec)   : 1000=0.01%
  lat (msec)   : 2=0.01%, 4=0.01%, 10=0.01%
  cpu          : usr=41.00%, sys=33.53%, ctx=125792, majf=0, minf=36
  IO depths    : 1=0.0%, 2=100.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=289148,0,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=2
randwrite: (groupid=1, jobs=1): err= 0: pid=17086: Mon Dec 21 11:50:52 2026
  write: IOPS=4787, BW=18.7MiB/s (19.6MB/s)(187MiB/10001msec); 0 zone resets
    slat (nsec): min=1206, max=100023, avg=9346.53, stdev=3556.38
    clat (usec): min=262, max=8403, avg=406.73, stdev=205.37
     lat (usec): min=268, max=8411, avg=416.08, stdev=205.38
    clat percentiles (usec):
     |  1.00th=[  310],  5.00th=[  326], 10.00th=[  338], 20.00th=[  355],
     | 30.00th=[  367], 40.00th=[  379], 50.00th=[  388], 60.00th=[  400],
     | 70.00th=[  416], 80.00th=[  433], 90.00th=[  465], 95.00th=[  502],
     | 99.00th=[  668], 99.50th=[  840], 99.90th=[ 4555], 99.95th=[ 5800],
     | 99.99th=[ 7308]
   bw (  KiB/s): min=18797, max=19791, per=100.00%, avg=19158.45, stdev=222.74, samples=20
   iops        : min= 4699, max= 4947, avg=4789.50, stdev=55.53, samples=20
  lat (usec)   : 500=94.88%, 750=4.43%, 1000=0.34%
  lat (msec)   : 2=0.20%, 4=0.04%, 10=0.11%
  cpu          : usr=12.54%, sys=10.84%, ctx=42694, majf=0, minf=36
  IO depths    : 1=0.0%, 2=100.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=0,47878,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=2

Run status group 0 (all jobs):
   READ: bw=113MiB/s (118MB/s), 113MiB/s-113MiB/s (118MB/s-118MB/s), io=1129MiB (1184MB), run=10001-10001msec

Run status group 1 (all jobs):
  WRITE: bw=18.7MiB/s (19.6MB/s), 18.7MiB/s-18.7MiB/s (19.6MB/s-19.6MB/s), io=187MiB (196MB), run=10001-10001msec

Disk stats (read/write):
  sda: ios=0/118056, sectors=0/2668568, merge=0/185917, ticks=0/12225, in_queue=12226, util=27.49%
```
