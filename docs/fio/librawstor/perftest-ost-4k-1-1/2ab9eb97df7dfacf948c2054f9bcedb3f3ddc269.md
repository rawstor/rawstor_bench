[&lt; back](..)

# perftest-ost-4k-1-1

2026-12-16 14:06:03

refs/heads/rawlogstore/02-primitives

[2ab9eb9](https://github.com/rawstor/librawstor/commit/2ab9eb97df7dfacf948c2054f9bcedb3f3ddc269)

rw = randread, bs = 4k, iodepth = 1, numjobs = 1

```

randread: (groupid=0, jobs=1): err= 0: pid=17190: Wed Dec 16 13:55:56 2026
  read: IOPS=30.4k, BW=119MiB/s (125MB/s)(1189MiB/10001msec)
    slat (nsec): min=1101, max=201353, avg=1196.44, stdev=643.56
    clat (usec): min=26, max=954, avg=31.49, stdev= 9.25
     lat (usec): min=28, max=955, avg=32.68, stdev= 9.32
    clat percentiles (usec):
     |  1.00th=[   29],  5.00th=[   29], 10.00th=[   29], 20.00th=[   30],
     | 30.00th=[   30], 40.00th=[   30], 50.00th=[   31], 60.00th=[   32],
     | 70.00th=[   32], 80.00th=[   33], 90.00th=[   35], 95.00th=[   37],
     | 99.00th=[   45], 99.50th=[   48], 99.90th=[  196], 99.95th=[  235],
     | 99.99th=[  367]
   bw (  KiB/s): min=105504, max=128848, per=100.00%, avg=121791.60, stdev=4815.18, samples=20
   iops        : min=26376, max=32212, avg=30447.85, stdev=1203.81, samples=20
  lat (usec)   : 50=99.66%, 100=0.15%, 250=0.14%, 500=0.04%, 750=0.01%
  lat (usec)   : 1000=0.01%
  cpu          : usr=13.39%, sys=35.67%, ctx=304414, majf=0, minf=36
  IO depths    : 1=100.0%, 2=0.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=304408,0,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=1
randwrite: (groupid=1, jobs=1): err= 0: pid=17197: Wed Dec 16 13:55:56 2026
  write: IOPS=3368, BW=13.2MiB/s (13.8MB/s)(132MiB/10001msec); 0 zone resets
    slat (nsec): min=1522, max=17717, avg=2029.59, stdev=580.26
    clat (usec): min=226, max=1744, avg=294.58, stdev=47.12
     lat (usec): min=227, max=1746, avg=296.61, stdev=47.15
    clat percentiles (usec):
     |  1.00th=[  237],  5.00th=[  247], 10.00th=[  253], 20.00th=[  265],
     | 30.00th=[  273], 40.00th=[  285], 50.00th=[  293], 60.00th=[  302],
     | 70.00th=[  306], 80.00th=[  314], 90.00th=[  326], 95.00th=[  343],
     | 99.00th=[  482], 99.50th=[  586], 99.90th=[  799], 99.95th=[  832],
     | 99.99th=[  906]
   bw (  KiB/s): min=12960, max=13960, per=100.00%, avg=13475.85, stdev=276.75, samples=20
   iops        : min= 3240, max= 3490, avg=3368.90, stdev=69.19, samples=20
  lat (usec)   : 250=8.07%, 500=91.04%, 750=0.74%, 1000=0.14%
  lat (msec)   : 2=0.01%
  cpu          : usr=1.69%, sys=4.36%, ctx=33686, majf=0, minf=36
  IO depths    : 1=100.0%, 2=0.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=0,33685,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=1

Run status group 0 (all jobs):
   READ: bw=119MiB/s (125MB/s), 119MiB/s-119MiB/s (125MB/s-125MB/s), io=1189MiB (1247MB), run=10001-10001msec

Run status group 1 (all jobs):
  WRITE: bw=13.2MiB/s (13.8MB/s), 13.2MiB/s-13.2MiB/s (13.8MB/s-13.8MB/s), io=132MiB (138MB), run=10001-10001msec

Disk stats (read/write):
  nvme0n1: ios=0/86036, sectors=0/1937504, merge=0/129406, ticks=0/26203, in_queue=26204, util=35.85%
```
