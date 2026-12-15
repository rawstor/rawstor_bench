[&lt; back](..)

# perftest-ost-4k-1-1

2026-12-15 14:39:24

refs/heads/rawlogstore/04a-store-core

[60ea373](https://github.com/rawstor/librawstor/commit/60ea373cf7b8bbcda6f7bdf8af60be9498ac72b2)

rw = randread, bs = 4k, iodepth = 1, numjobs = 1

```

randread: (groupid=0, jobs=1): err= 0: pid=17438: Tue Dec 15 14:38:23 2026
  read: IOPS=21.6k, BW=84.4MiB/s (88.5MB/s)(845MiB/10001msec)
    slat (nsec): min=1572, max=30806, avg=2213.07, stdev=894.52
    clat (usec): min=35, max=2017, avg=43.58, stdev= 9.08
     lat (usec): min=37, max=2021, avg=45.79, stdev= 9.55
    clat percentiles (usec):
     |  1.00th=[   37],  5.00th=[   38], 10.00th=[   38], 20.00th=[   38],
     | 30.00th=[   39], 40.00th=[   40], 50.00th=[   40], 60.00th=[   42],
     | 70.00th=[   47], 80.00th=[   51], 90.00th=[   55], 95.00th=[   58],
     | 99.00th=[   70], 99.50th=[   74], 99.90th=[   83], 99.95th=[   89],
     | 99.99th=[  105]
   bw (  KiB/s): min=73456, max=96200, per=100.00%, avg=86519.35, stdev=5809.60, samples=20
   iops        : min=18364, max=24050, avg=21629.75, stdev=1452.34, samples=20
  lat (usec)   : 50=78.58%, 100=21.40%, 250=0.01%, 1000=0.01%
  lat (msec)   : 2=0.01%, 4=0.01%
  cpu          : usr=17.65%, sys=30.49%, ctx=216201, majf=0, minf=36
  IO depths    : 1=100.0%, 2=0.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=216193,0,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=1
randwrite: (groupid=1, jobs=1): err= 0: pid=17443: Tue Dec 15 14:38:23 2026
  write: IOPS=1662, BW=6650KiB/s (6810kB/s)(66.0MiB/10158msec); 0 zone resets
    slat (usec): min=3, max=139, avg= 6.24, stdev= 2.19
    clat (usec): min=237, max=336209, avg=594.00, stdev=4654.56
     lat (usec): min=243, max=336216, avg=600.25, stdev=4654.63
    clat percentiles (usec):
     |  1.00th=[   273],  5.00th=[   289], 10.00th=[   302], 20.00th=[   322],
     | 30.00th=[   338], 40.00th=[   351], 50.00th=[   363], 60.00th=[   371],
     | 70.00th=[   383], 80.00th=[   400], 90.00th=[   429], 95.00th=[   506],
     | 99.00th=[  3392], 99.50th=[  9372], 99.90th=[ 30802], 99.95th=[ 96994],
     | 99.99th=[204473]
   bw (  KiB/s): min= 4368, max= 9960, per=100.00%, avg=6756.90, stdev=1868.42, samples=20
   iops        : min= 1092, max= 2490, avg=1689.15, stdev=467.10, samples=20
  lat (usec)   : 250=0.03%, 500=94.84%, 750=2.17%, 1000=0.63%
  lat (msec)   : 2=0.98%, 4=0.43%, 10=0.43%, 20=0.30%, 50=0.11%
  lat (msec)   : 100=0.03%, 250=0.04%, 500=0.01%
  cpu          : usr=2.65%, sys=3.50%, ctx=16888, majf=0, minf=36
  IO depths    : 1=100.0%, 2=0.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=0,16888,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=1

Run status group 0 (all jobs):
   READ: bw=84.4MiB/s (88.5MB/s), 84.4MiB/s-84.4MiB/s (88.5MB/s-88.5MB/s), io=845MiB (886MB), run=10001-10001msec

Run status group 1 (all jobs):
  WRITE: bw=6650KiB/s (6810kB/s), 6650KiB/s-6650KiB/s (6810kB/s-6810kB/s), io=66.0MiB (69.2MB), run=10158-10158msec

Disk stats (read/write):
  nvme0n1: ios=1/43207, sectors=8/1286680, merge=0/64224, ticks=25/50075, in_queue=50100, util=41.61%
```
