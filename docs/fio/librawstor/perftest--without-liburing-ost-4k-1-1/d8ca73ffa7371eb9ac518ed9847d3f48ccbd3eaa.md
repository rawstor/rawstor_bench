[&lt; back](..)

# perftest--without-liburing-ost-4k-1-1

2026-12-19 14:21:26

refs/heads/fix/quorum-recovery

[d8ca73f](https://github.com/rawstor/librawstor/commit/d8ca73ffa7371eb9ac518ed9847d3f48ccbd3eaa)

rw = randread, bs = 4k, iodepth = 1, numjobs = 1

```

randread: (groupid=0, jobs=1): err= 0: pid=16585: Sat Dec 19 14:19:40 2026
  read: IOPS=24.6k, BW=96.1MiB/s (101MB/s)(961MiB/10001msec)
    slat (nsec): min=1221, max=173959, avg=1376.69, stdev=878.08
    clat (usec): min=32, max=722, avg=39.07, stdev= 8.27
     lat (usec): min=33, max=724, avg=40.45, stdev= 8.40
    clat percentiles (usec):
     |  1.00th=[   35],  5.00th=[   35], 10.00th=[   36], 20.00th=[   36],
     | 30.00th=[   37], 40.00th=[   37], 50.00th=[   38], 60.00th=[   39],
     | 70.00th=[   40], 80.00th=[   41], 90.00th=[   44], 95.00th=[   47],
     | 99.00th=[   57], 99.50th=[   60], 99.90th=[  163], 99.95th=[  196],
     | 99.99th=[  314]
   bw (  KiB/s): min=83440, max=107072, per=100.00%, avg=98488.80, stdev=5762.83, samples=20
   iops        : min=20860, max=26768, avg=24622.10, stdev=1440.71, samples=20
  lat (usec)   : 50=96.97%, 100=2.81%, 250=0.19%, 500=0.03%, 750=0.01%
  cpu          : usr=13.51%, sys=31.86%, ctx=246128, majf=0, minf=36
  IO depths    : 1=100.0%, 2=0.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=246127,0,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=1
randwrite: (groupid=1, jobs=1): err= 0: pid=16589: Sat Dec 19 14:19:40 2026
  write: IOPS=2621, BW=10.2MiB/s (10.7MB/s)(102MiB/10001msec); 0 zone resets
    slat (nsec): min=1693, max=100680, avg=2380.72, stdev=1128.83
    clat (usec): min=245, max=6586, avg=378.72, stdev=110.63
     lat (usec): min=247, max=6588, avg=381.10, stdev=110.76
    clat percentiles (usec):
     |  1.00th=[  269],  5.00th=[  281], 10.00th=[  293], 20.00th=[  310],
     | 30.00th=[  326], 40.00th=[  343], 50.00th=[  355], 60.00th=[  371],
     | 70.00th=[  404], 80.00th=[  449], 90.00th=[  486], 95.00th=[  529],
     | 99.00th=[  603], 99.50th=[  775], 99.90th=[ 1532], 99.95th=[ 1713],
     | 99.99th=[ 2540]
   bw (  KiB/s): min= 9523, max=11599, per=100.00%, avg=10491.15, stdev=557.05, samples=20
   iops        : min= 2380, max= 2899, avg=2622.70, stdev=139.24, samples=20
  lat (usec)   : 250=0.02%, 500=92.37%, 750=7.08%, 1000=0.16%
  lat (msec)   : 2=0.34%, 4=0.02%, 10=0.01%
  cpu          : usr=1.68%, sys=3.77%, ctx=26221, majf=0, minf=36
  IO depths    : 1=100.0%, 2=0.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=0,26218,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=1

Run status group 0 (all jobs):
   READ: bw=96.1MiB/s (101MB/s), 96.1MiB/s-96.1MiB/s (101MB/s-101MB/s), io=961MiB (1008MB), run=10001-10001msec

Run status group 1 (all jobs):
  WRITE: bw=10.2MiB/s (10.7MB/s), 10.2MiB/s-10.2MiB/s (10.7MB/s-10.7MB/s), io=102MiB (107MB), run=10001-10001msec

Disk stats (read/write):
  nvme0n1: ios=1/65455, sectors=8/1612792, merge=0/98203, ticks=3/20214, in_queue=20218, util=39.98%
```
