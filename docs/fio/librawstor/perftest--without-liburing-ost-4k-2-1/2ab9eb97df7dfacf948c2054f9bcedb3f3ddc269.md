[&lt; back](..)

# perftest--without-liburing-ost-4k-2-1

2026-12-16 14:06:03

refs/heads/rawlogstore/02-primitives

[2ab9eb9](https://github.com/rawstor/librawstor/commit/2ab9eb97df7dfacf948c2054f9bcedb3f3ddc269)

rw = randread, bs = 4k, iodepth = 2, numjobs = 1

```

randread: (groupid=0, jobs=1): err= 0: pid=17083: Wed Dec 16 13:58:53 2026
  read: IOPS=46.2k, BW=181MiB/s (189MB/s)(1807MiB/10001msec)
    slat (nsec): min=380, max=162639, avg=1545.01, stdev=614.59
    clat (usec): min=20, max=2210, avg=41.48, stdev=12.69
     lat (usec): min=22, max=2212, avg=43.02, stdev=12.74
    clat percentiles (usec):
     |  1.00th=[   25],  5.00th=[   30], 10.00th=[   33], 20.00th=[   36],
     | 30.00th=[   39], 40.00th=[   41], 50.00th=[   42], 60.00th=[   43],
     | 70.00th=[   45], 80.00th=[   46], 90.00th=[   49], 95.00th=[   53],
     | 99.00th=[   63], 99.50th=[   69], 99.90th=[  169], 99.95th=[  204],
     | 99.99th=[  449]
   bw (  KiB/s): min=158845, max=195008, per=100.00%, avg=185074.70, stdev=8262.06, samples=20
   iops        : min=39711, max=48752, avg=46268.65, stdev=2065.59, samples=20
  lat (usec)   : 50=91.95%, 100=7.85%, 250=0.17%, 500=0.02%, 750=0.01%
  lat (usec)   : 1000=0.01%
  lat (msec)   : 2=0.01%, 4=0.01%
  cpu          : usr=26.45%, sys=47.63%, ctx=243331, majf=0, minf=36
  IO depths    : 1=0.0%, 2=100.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=462474,0,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=2
randwrite: (groupid=1, jobs=1): err= 0: pid=17086: Wed Dec 16 13:58:53 2026
  write: IOPS=3401, BW=13.3MiB/s (13.9MB/s)(133MiB/10001msec); 0 zone resets
    slat (nsec): min=500, max=114895, avg=2638.72, stdev=1420.03
    clat (usec): min=251, max=5824, avg=584.81, stdev=218.14
     lat (usec): min=253, max=5826, avg=587.45, stdev=218.13
    clat percentiles (usec):
     |  1.00th=[  285],  5.00th=[  314], 10.00th=[  343], 20.00th=[  396],
     | 30.00th=[  453], 40.00th=[  529], 50.00th=[  578], 60.00th=[  619],
     | 70.00th=[  668], 80.00th=[  725], 90.00th=[  816], 95.00th=[  906],
     | 99.00th=[ 1139], 99.50th=[ 1434], 99.90th=[ 2442], 99.95th=[ 2900],
     | 99.99th=[ 4883]
   bw (  KiB/s): min=11687, max=15224, per=100.00%, avg=13613.70, stdev=1080.97, samples=20
   iops        : min= 2921, max= 3806, avg=3403.30, stdev=270.29, samples=20
  lat (usec)   : 500=36.01%, 750=46.92%, 1000=15.10%
  lat (msec)   : 2=1.78%, 4=0.19%, 10=0.02%
  cpu          : usr=2.47%, sys=4.67%, ctx=30581, majf=0, minf=36
  IO depths    : 1=0.0%, 2=100.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=0,34023,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=2

Run status group 0 (all jobs):
   READ: bw=181MiB/s (189MB/s), 181MiB/s-181MiB/s (189MB/s-189MB/s), io=1807MiB (1894MB), run=10001-10001msec

Run status group 1 (all jobs):
  WRITE: bw=13.3MiB/s (13.9MB/s), 13.3MiB/s-13.3MiB/s (13.9MB/s-13.9MB/s), io=133MiB (139MB), run=10001-10001msec

Disk stats (read/write):
  nvme0n1: ios=0/80570, sectors=0/1847880, merge=0/122760, ticks=0/37502, in_queue=37502, util=40.71%
```
