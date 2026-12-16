[&lt; back](..)

# perftest--without-liburing-file-4k-1-1

2026-12-16 14:06:03

refs/heads/rawlogstore/02-primitives

[2ab9eb9](https://github.com/rawstor/librawstor/commit/2ab9eb97df7dfacf948c2054f9bcedb3f3ddc269)

rw = randread, bs = 4k, iodepth = 1, numjobs = 1

```

randread: (groupid=0, jobs=1): err= 0: pid=17038: Wed Dec 16 14:05:32 2026
  read: IOPS=293k, BW=1144MiB/s (1199MB/s)(11.2GiB/10001msec)
    slat (nsec): min=370, max=53529, avg=505.10, stdev=237.10
    clat (nsec): min=1883, max=54010, avg=2703.60, stdev=537.12
     lat (nsec): min=2303, max=56433, avg=3208.70, stdev=594.70
    clat percentiles (nsec):
     |  1.00th=[ 2192],  5.00th=[ 2320], 10.00th=[ 2384], 20.00th=[ 2512],
     | 30.00th=[ 2608], 40.00th=[ 2640], 50.00th=[ 2704], 60.00th=[ 2768],
     | 70.00th=[ 2800], 80.00th=[ 2832], 90.00th=[ 2896], 95.00th=[ 2960],
     | 99.00th=[ 3216], 99.50th=[ 3600], 99.90th=[11200], 99.95th=[12224],
     | 99.99th=[16512]
   bw (  MiB/s): min= 1127, max= 1156, per=100.00%, avg=1144.26, stdev= 9.69, samples=20
   iops        : min=288651, max=296034, avg=292931.20, stdev=2479.49, samples=20
  lat (usec)   : 2=0.05%, 4=99.61%, 10=0.07%, 20=0.26%, 50=0.01%
  lat (usec)   : 100=0.01%
  cpu          : usr=45.75%, sys=54.23%, ctx=64, majf=0, minf=36
  IO depths    : 1=100.0%, 2=0.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=2927740,0,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=1
randwrite: (groupid=1, jobs=1): err= 0: pid=17040: Wed Dec 16 14:05:32 2026
  write: IOPS=2027, BW=8108KiB/s (8303kB/s)(79.2MiB/10001msec); 0 zone resets
    slat (nsec): min=661, max=21521, avg=1487.90, stdev=785.13
    clat (usec): min=174, max=150798, avg=490.96, stdev=2825.54
     lat (usec): min=175, max=150799, avg=492.45, stdev=2825.54
    clat percentiles (usec):
     |  1.00th=[   196],  5.00th=[   210], 10.00th=[   223], 20.00th=[   243],
     | 30.00th=[   258], 40.00th=[   269], 50.00th=[   281], 60.00th=[   293],
     | 70.00th=[   302], 80.00th=[   318], 90.00th=[   355], 95.00th=[   490],
     | 99.00th=[  4178], 99.50th=[  9241], 99.90th=[ 36963], 99.95th=[ 63177],
     | 99.99th=[108528]
   bw (  KiB/s): min= 3784, max=11200, per=100.00%, avg=8111.30, stdev=1889.30, samples=20
   iops        : min=  946, max= 2800, avg=2027.75, stdev=472.39, samples=20
  lat (usec)   : 250=24.81%, 500=70.31%, 750=1.50%, 1000=0.58%
  lat (msec)   : 2=1.34%, 4=0.44%, 10=0.55%, 20=0.24%, 50=0.16%
  lat (msec)   : 100=0.06%, 250=0.01%
  cpu          : usr=1.09%, sys=4.44%, ctx=40630, majf=0, minf=36
  IO depths    : 1=100.0%, 2=0.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=0,20273,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=1

Run status group 0 (all jobs):
   READ: bw=1144MiB/s (1199MB/s), 1144MiB/s-1144MiB/s (1199MB/s-1199MB/s), io=11.2GiB (12.0GB), run=10001-10001msec

Run status group 1 (all jobs):
  WRITE: bw=8108KiB/s (8303kB/s), 8108KiB/s-8108KiB/s (8303kB/s-8303kB/s), io=79.2MiB (83.0MB), run=10001-10001msec

Disk stats (read/write):
  nvme0n1: ios=2/48513, sectors=16/1188520, merge=0/72868, ticks=4/27783, in_queue=27788, util=45.84%
```
