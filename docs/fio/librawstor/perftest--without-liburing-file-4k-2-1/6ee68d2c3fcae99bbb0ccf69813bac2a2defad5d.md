[&lt; back](..)

# perftest--without-liburing-file-4k-2-1

2026-12-15 15:25:45

refs/heads/add/reconstruct-membership

[6ee68d2](https://github.com/rawstor/librawstor/commit/6ee68d2c3fcae99bbb0ccf69813bac2a2defad5d)

rw = randread, bs = 4k, iodepth = 2, numjobs = 1

```

randread: (groupid=0, jobs=1): err= 0: pid=17628: Tue Dec 15 15:25:12 2026
  read: IOPS=345k, BW=1349MiB/s (1415MB/s)(13.2GiB/10001msec)
    slat (nsec): min=420, max=35797, avg=568.86, stdev=258.50
    clat (nsec): min=2975, max=91271, avg=4989.11, stdev=1446.39
     lat (nsec): min=3526, max=91902, avg=5557.98, stdev=1460.84
    clat percentiles (nsec):
     |  1.00th=[ 3280],  5.00th=[ 3408], 10.00th=[ 3568], 20.00th=[ 4192],
     | 30.00th=[ 4512], 40.00th=[ 4704], 50.00th=[ 4768], 60.00th=[ 4896],
     | 70.00th=[ 5024], 80.00th=[ 5216], 90.00th=[ 6752], 95.00th=[ 8096],
     | 99.00th=[ 8640], 99.50th=[12736], 99.90th=[17280], 99.95th=[19072],
     | 99.99th=[26496]
   bw (  MiB/s): min= 1328, max= 1357, per=100.00%, avg=1350.14, stdev= 6.88, samples=20
   iops        : min=340200, max=347412, avg=345635.35, stdev=1761.54, samples=20
  lat (usec)   : 4=18.85%, 10=80.51%, 20=0.60%, 50=0.04%, 100=0.01%
  cpu          : usr=55.70%, sys=44.28%, ctx=66, majf=0, minf=36
  IO depths    : 1=0.0%, 2=100.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=3454629,0,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=2
randwrite: (groupid=1, jobs=1): err= 0: pid=17630: Tue Dec 15 15:25:12 2026
  write: IOPS=3063, BW=12.0MiB/s (12.5MB/s)(120MiB/10001msec); 0 zone resets
    slat (nsec): min=621, max=24987, avg=2039.80, stdev=1304.96
    clat (usec): min=230, max=7378, avg=649.89, stdev=293.11
     lat (usec): min=233, max=7378, avg=651.93, stdev=292.90
    clat percentiles (usec):
     |  1.00th=[  258],  5.00th=[  310], 10.00th=[  396], 20.00th=[  545],
     | 30.00th=[  570], 40.00th=[  594], 50.00th=[  619], 60.00th=[  635],
     | 70.00th=[  660], 80.00th=[  709], 90.00th=[  889], 95.00th=[  979],
     | 99.00th=[ 1745], 99.50th=[ 2343], 99.90th=[ 3228], 99.95th=[ 5997],
     | 99.99th=[ 6980]
   bw (  KiB/s): min=11592, max=12777, per=100.00%, avg=12257.20, stdev=293.85, samples=20
   iops        : min= 2898, max= 3194, avg=3064.25, stdev=73.52, samples=20
  lat (usec)   : 250=0.42%, 500=11.36%, 750=71.11%, 1000=12.91%
  lat (msec)   : 2=3.43%, 4=0.69%, 10=0.08%
  cpu          : usr=2.19%, sys=11.00%, ctx=61552, majf=0, minf=36
  IO depths    : 1=0.0%, 2=100.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=0,30634,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=2

Run status group 0 (all jobs):
   READ: bw=1349MiB/s (1415MB/s), 1349MiB/s-1349MiB/s (1415MB/s-1415MB/s), io=13.2GiB (14.1GB), run=10001-10001msec

Run status group 1 (all jobs):
  WRITE: bw=12.0MiB/s (12.5MB/s), 12.0MiB/s-12.0MiB/s (12.5MB/s-12.5MB/s), io=120MiB (125MB), run=10001-10001msec

Disk stats (read/write):
  sda: ios=0/77781, sectors=0/1779976, merge=0/117462, ticks=0/10075, in_queue=10075, util=37.62%
```
