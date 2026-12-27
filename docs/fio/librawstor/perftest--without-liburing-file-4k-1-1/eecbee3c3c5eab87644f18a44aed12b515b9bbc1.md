[&lt; back](..)

# perftest--without-liburing-file-4k-1-1

2026-12-27 01:00:33

refs/heads/fix/reconstruct-versions

[eecbee3](https://github.com/rawstor/librawstor/commit/eecbee3c3c5eab87644f18a44aed12b515b9bbc1)

rw = randread, bs = 4k, iodepth = 1, numjobs = 1

```

randread: (groupid=0, jobs=1): err= 0: pid=16715: Sun Dec 27 00:42:46 2026
  read: IOPS=237k, BW=926MiB/s (971MB/s)(9260MiB/10001msec)
    slat (nsec): min=1412, max=87581, avg=1631.30, stdev=425.22
    clat (nsec): min=1783, max=52158, avg=2369.73, stdev=521.69
     lat (nsec): min=3255, max=90746, avg=4001.03, stdev=685.74
    clat percentiles (nsec):
     |  1.00th=[ 2040],  5.00th=[ 2128], 10.00th=[ 2160], 20.00th=[ 2224],
     | 30.00th=[ 2256], 40.00th=[ 2288], 50.00th=[ 2320], 60.00th=[ 2352],
     | 70.00th=[ 2416], 80.00th=[ 2448], 90.00th=[ 2544], 95.00th=[ 2608],
     | 99.00th=[ 2960], 99.50th=[ 3280], 99.90th=[11072], 99.95th=[12864],
     | 99.99th=[17024]
   bw (  KiB/s): min=913707, max=966032, per=100.00%, avg=948700.80, stdev=11917.13, samples=20
   iops        : min=228426, max=241508, avg=237175.15, stdev=2979.43, samples=20
  lat (usec)   : 2=0.29%, 4=99.39%, 10=0.09%, 20=0.23%, 50=0.01%
  lat (usec)   : 100=0.01%
  cpu          : usr=42.55%, sys=57.43%, ctx=65, majf=0, minf=36
  IO depths    : 1=100.0%, 2=0.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=2370477,0,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=1
randwrite: (groupid=1, jobs=1): err= 0: pid=16724: Sun Dec 27 00:42:46 2026
  write: IOPS=2402, BW=9611KiB/s (9842kB/s)(93.9MiB/10001msec); 0 zone resets
    slat (nsec): min=2013, max=31588, avg=3095.89, stdev=1041.32
    clat (usec): min=192, max=258435, avg=412.38, stdev=1863.67
     lat (usec): min=195, max=258441, avg=415.48, stdev=1863.84
    clat percentiles (usec):
     |  1.00th=[  208],  5.00th=[  221], 10.00th=[  227], 20.00th=[  245],
     | 30.00th=[  265], 40.00th=[  277], 50.00th=[  285], 60.00th=[  297],
     | 70.00th=[  306], 80.00th=[  318], 90.00th=[  347], 95.00th=[  449],
     | 99.00th=[ 3654], 99.50th=[ 5997], 99.90th=[13960], 99.95th=[14091],
     | 99.99th=[20055]
   bw (  KiB/s): min=  488, max=14496, per=100.00%, avg=9616.30, stdev=4774.54, samples=20
   iops        : min=  122, max= 3624, avg=2404.00, stdev=1193.58, samples=20
  lat (usec)   : 250=22.30%, 500=73.13%, 750=0.54%, 1000=0.17%
  lat (msec)   : 2=2.01%, 4=1.05%, 10=0.57%, 20=0.21%, 50=0.01%
  lat (msec)   : 500=0.01%
  cpu          : usr=1.55%, sys=2.24%, ctx=24036, majf=0, minf=38
  IO depths    : 1=100.0%, 2=0.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=0,24031,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=1

Run status group 0 (all jobs):
   READ: bw=926MiB/s (971MB/s), 926MiB/s-926MiB/s (971MB/s-971MB/s), io=9260MiB (9709MB), run=10001-10001msec

Run status group 1 (all jobs):
  WRITE: bw=9611KiB/s (9842kB/s), 9611KiB/s-9611KiB/s (9842kB/s-9842kB/s), io=93.9MiB (98.4MB), run=10001-10001msec

Disk stats (read/write):
  nvme0n1: ios=1/54543, sectors=8/1337208, merge=0/81932, ticks=0/32291, in_queue=32293, util=43.23%
```
