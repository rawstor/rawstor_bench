[&lt; back](..)

# perftest--without-liburing-file-4k-2-1

2026-12-22 16:28:26

refs/heads/main

[5cac128](https://github.com/rawstor/librawstor/commit/5cac128e114af036a8c42acbcac66ef94dac6aa0)

rw = randread, bs = 4k, iodepth = 2, numjobs = 1

```

randread: (groupid=0, jobs=1): err= 0: pid=16772: Tue Dec 22 16:25:27 2026
  read: IOPS=331k, BW=1292MiB/s (1355MB/s)(12.6GiB/10001msec)
    slat (nsec): min=1181, max=132869, avg=1319.55, stdev=357.28
    clat (nsec): min=2744, max=137506, avg=4557.08, stdev=715.84
     lat (nsec): min=4056, max=138768, avg=5876.63, stdev=808.92
    clat percentiles (nsec):
     |  1.00th=[ 4048],  5.00th=[ 4192], 10.00th=[ 4256], 20.00th=[ 4320],
     | 30.00th=[ 4384], 40.00th=[ 4448], 50.00th=[ 4512], 60.00th=[ 4576],
     | 70.00th=[ 4576], 80.00th=[ 4704], 90.00th=[ 4768], 95.00th=[ 4896],
     | 99.00th=[ 5472], 99.50th=[ 7904], 99.90th=[13120], 99.95th=[15808],
     | 99.99th=[21632]
   bw (  MiB/s): min= 1264, max= 1316, per=100.00%, avg=1293.38, stdev=17.79, samples=20
   iops        : min=323627, max=337082, avg=331104.20, stdev=4553.15, samples=20
  lat (usec)   : 4=0.49%, 10=99.05%, 20=0.45%, 50=0.01%, 100=0.01%
  lat (usec)   : 250=0.01%
  cpu          : usr=46.09%, sys=53.89%, ctx=55, majf=0, minf=36
  IO depths    : 1=0.0%, 2=100.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=3309120,0,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=2
randwrite: (groupid=1, jobs=1): err= 0: pid=16780: Tue Dec 22 16:25:27 2026
  write: IOPS=5082, BW=19.9MiB/s (20.8MB/s)(199MiB/10001msec); 0 zone resets
    slat (nsec): min=1302, max=94441, avg=1811.00, stdev=975.65
    clat (usec): min=222, max=8164, avg=391.28, stdev=133.55
     lat (usec): min=224, max=8165, avg=393.09, stdev=133.60
    clat percentiles (usec):
     |  1.00th=[  251],  5.00th=[  269], 10.00th=[  285], 20.00th=[  310],
     | 30.00th=[  334], 40.00th=[  359], 50.00th=[  379], 60.00th=[  400],
     | 70.00th=[  416], 80.00th=[  441], 90.00th=[  486], 95.00th=[  545],
     | 99.00th=[  848], 99.50th=[ 1029], 99.90th=[ 1647], 99.95th=[ 1893],
     | 99.99th=[ 3425]
   bw (  KiB/s): min=17112, max=21832, per=100.00%, avg=20339.70, stdev=1102.47, samples=20
   iops        : min= 4278, max= 5458, avg=5084.80, stdev=275.63, samples=20
  lat (usec)   : 250=0.93%, 500=90.79%, 750=6.83%, 1000=0.92%
  lat (msec)   : 2=0.49%, 4=0.03%, 10=0.01%
  cpu          : usr=1.04%, sys=5.00%, ctx=43807, majf=0, minf=36
  IO depths    : 1=0.0%, 2=100.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=0,50828,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=2

Run status group 0 (all jobs):
   READ: bw=1292MiB/s (1355MB/s), 1292MiB/s-1292MiB/s (1355MB/s-1355MB/s), io=12.6GiB (13.6GB), run=10001-10001msec

Run status group 1 (all jobs):
  WRITE: bw=19.9MiB/s (20.8MB/s), 19.9MiB/s-19.9MiB/s (20.8MB/s-20.8MB/s), io=199MiB (208MB), run=10001-10001msec

Disk stats (read/write):
  nvme0n1: ios=2/115437, sectors=16/2508744, merge=0/168349, ticks=1/31479, in_queue=31482, util=36.75%
```
