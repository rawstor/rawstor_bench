[&lt; back](..)

# perftest-file-4k-2-1

2026-12-21 11:56:09

refs/heads/rawlogstore/04c-subau-ec-fastpath

[e38fab9](https://github.com/rawstor/librawstor/commit/e38fab95c3bdbaff94ee56b5c6cb2174d7e4fd4c)

rw = randread, bs = 4k, iodepth = 2, numjobs = 1

```

randread: (groupid=0, jobs=1): err= 0: pid=17456: Mon Dec 21 11:52:44 2026
  read: IOPS=432k, BW=1687MiB/s (1769MB/s)(16.5GiB/10001msec)
    slat (nsec): min=340, max=35743, avg=429.08, stdev=195.50
    clat (nsec): min=3115, max=88831, avg=4017.70, stdev=615.68
     lat (nsec): min=3535, max=89232, avg=4446.77, stdev=651.01
    clat percentiles (nsec):
     |  1.00th=[ 3536],  5.00th=[ 3664], 10.00th=[ 3728], 20.00th=[ 3824],
     | 30.00th=[ 3888], 40.00th=[ 3920], 50.00th=[ 3952], 60.00th=[ 4016],
     | 70.00th=[ 4080], 80.00th=[ 4128], 90.00th=[ 4256], 95.00th=[ 4320],
     | 99.00th=[ 5088], 99.50th=[ 6112], 99.90th=[12736], 99.95th=[14400],
     | 99.99th=[18816]
   bw (  MiB/s): min= 1674, max= 1708, per=100.00%, avg=1688.57, stdev= 7.49, samples=20
   iops        : min=428708, max=437248, avg=432274.90, stdev=1916.58, samples=20
  lat (usec)   : 4=56.99%, 10=42.61%, 20=0.40%, 50=0.01%, 100=0.01%
  cpu          : usr=39.89%, sys=60.09%, ctx=43, majf=0, minf=36
  IO depths    : 1=0.0%, 2=100.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=4320378,0,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=2
randwrite: (groupid=1, jobs=1): err= 0: pid=17486: Mon Dec 21 11:52:44 2026
  write: IOPS=5683, BW=22.2MiB/s (23.3MB/s)(222MiB/10001msec); 0 zone resets
    slat (nsec): min=481, max=58046, avg=1517.55, stdev=814.70
    clat (usec): min=182, max=30078, avg=349.61, stdev=344.48
     lat (usec): min=184, max=30079, avg=351.13, stdev=344.46
    clat percentiles (usec):
     |  1.00th=[  206],  5.00th=[  219], 10.00th=[  229], 20.00th=[  258],
     | 30.00th=[  277], 40.00th=[  293], 50.00th=[  306], 60.00th=[  326],
     | 70.00th=[  355], 80.00th=[  400], 90.00th=[  486], 95.00th=[  562],
     | 99.00th=[  865], 99.50th=[ 1057], 99.90th=[ 3785], 99.95th=[ 5276],
     | 99.99th=[17957]
   bw (  KiB/s): min=18677, max=24576, per=100.00%, avg=22746.00, stdev=1604.26, samples=20
   iops        : min= 4669, max= 6144, avg=5686.40, stdev=401.05, samples=20
  lat (usec)   : 250=17.48%, 500=73.75%, 750=7.22%, 1000=0.95%
  lat (msec)   : 2=0.39%, 4=0.12%, 10=0.07%, 20=0.02%, 50=0.01%
  cpu          : usr=3.15%, sys=3.79%, ctx=59429, majf=0, minf=36
  IO depths    : 1=0.0%, 2=100.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=0,56844,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=2

Run status group 0 (all jobs):
   READ: bw=1687MiB/s (1769MB/s), 1687MiB/s-1687MiB/s (1769MB/s-1769MB/s), io=16.5GiB (17.7GB), run=10001-10001msec

Run status group 1 (all jobs):
  WRITE: bw=22.2MiB/s (23.3MB/s), 22.2MiB/s-22.2MiB/s (23.3MB/s-23.3MB/s), io=222MiB (233MB), run=10001-10001msec

Disk stats (read/write):
  nvme0n1: ios=21/130000, sectors=1104/2801512, merge=0/191426, ticks=5/32271, in_queue=32276, util=39.80%
```
