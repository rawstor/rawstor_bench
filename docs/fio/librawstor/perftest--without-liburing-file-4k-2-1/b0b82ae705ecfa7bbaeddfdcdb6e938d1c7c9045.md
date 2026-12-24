[&lt; back](..)

# perftest--without-liburing-file-4k-2-1

2026-12-24 21:16:37

refs/heads/del/vhost-qemu

[b0b82ae](https://github.com/rawstor/librawstor/commit/b0b82ae705ecfa7bbaeddfdcdb6e938d1c7c9045)

rw = randread, bs = 4k, iodepth = 2, numjobs = 1

```

randread: (groupid=0, jobs=1): err= 0: pid=16705: Thu Dec 24 21:15:17 2026
  read: IOPS=260k, BW=1016MiB/s (1065MB/s)(9.92GiB/10001msec)
    slat (nsec): min=1292, max=134469, avg=1595.13, stdev=415.66
    clat (nsec): min=4697, max=138555, avg=5895.73, stdev=847.93
     lat (nsec): min=6299, max=140638, avg=7490.85, stdev=957.04
    clat percentiles (nsec):
     |  1.00th=[ 5344],  5.00th=[ 5536], 10.00th=[ 5600], 20.00th=[ 5664],
     | 30.00th=[ 5728], 40.00th=[ 5792], 50.00th=[ 5792], 60.00th=[ 5856],
     | 70.00th=[ 5920], 80.00th=[ 5984], 90.00th=[ 6048], 95.00th=[ 6176],
     | 99.00th=[ 7456], 99.50th=[13632], 99.90th=[16768], 99.95th=[19584],
     | 99.99th=[26240]
   bw (  KiB/s): min=1030404, max=1045920, per=100.00%, avg=1040778.45, stdev=4048.46, samples=20
   iops        : min=257601, max=261480, avg=260194.50, stdev=1012.12, samples=20
  lat (usec)   : 10=99.38%, 20=0.57%, 50=0.04%, 100=0.01%, 250=0.01%
  cpu          : usr=39.21%, sys=60.77%, ctx=66, majf=0, minf=36
  IO depths    : 1=0.0%, 2=100.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=2600388,0,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=2
randwrite: (groupid=1, jobs=1): err= 0: pid=16714: Thu Dec 24 21:15:17 2026
  write: IOPS=3488, BW=13.6MiB/s (14.3MB/s)(136MiB/10001msec); 0 zone resets
    slat (nsec): min=1623, max=93469, avg=3087.47, stdev=1443.72
    clat (usec): min=185, max=209212, avg=569.48, stdev=4368.94
     lat (usec): min=188, max=209216, avg=572.57, stdev=4368.96
    clat percentiles (usec):
     |  1.00th=[   215],  5.00th=[   229], 10.00th=[   241], 20.00th=[   265],
     | 30.00th=[   281], 40.00th=[   293], 50.00th=[   310], 60.00th=[   322],
     | 70.00th=[   343], 80.00th=[   375], 90.00th=[   469], 95.00th=[   758],
     | 99.00th=[  1844], 99.50th=[  7046], 99.90th=[ 66847], 99.95th=[105382],
     | 99.99th=[189793]
   bw (  KiB/s): min= 5904, max=20585, per=100.00%, avg=13959.30, stdev=4689.98, samples=20
   iops        : min= 1476, max= 5146, avg=3489.75, stdev=1172.46, samples=20
  lat (usec)   : 250=13.95%, 500=77.18%, 750=3.78%, 1000=2.16%
  lat (msec)   : 2=1.97%, 4=0.26%, 10=0.29%, 20=0.19%, 50=0.11%
  lat (msec)   : 100=0.06%, 250=0.06%
  cpu          : usr=2.55%, sys=2.92%, ctx=32200, majf=0, minf=38
  IO depths    : 1=0.0%, 2=100.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=0,34884,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=2

Run status group 0 (all jobs):
   READ: bw=1016MiB/s (1065MB/s), 1016MiB/s-1016MiB/s (1065MB/s-1065MB/s), io=9.92GiB (10.7GB), run=10001-10001msec

Run status group 1 (all jobs):
  WRITE: bw=13.6MiB/s (14.3MB/s), 13.6MiB/s-13.6MiB/s (14.3MB/s-14.3MB/s), io=136MiB (143MB), run=10001-10001msec

Disk stats (read/write):
  nvme0n1: ios=1/82117, sectors=8/2399936, merge=0/131961, ticks=33/60254, in_queue=60288, util=42.88%
```
