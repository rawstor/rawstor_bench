[&lt; back](..)

# perftest-ost-4k-2-1

2026-12-20 10:44:37

refs/heads/add/object-migrate

[bec7f9a](https://github.com/rawstor/librawstor/commit/bec7f9af39af1a1d1c0d5d182ba30eadfbc58aba)

rw = randread, bs = 4k, iodepth = 2, numjobs = 1

```

randread: (groupid=0, jobs=1): err= 0: pid=17068: Sun Dec 20 10:44:08 2026
  read: IOPS=25.3k, BW=98.7MiB/s (104MB/s)(987MiB/10001msec)
    slat (nsec): min=842, max=62436, avg=4526.80, stdev=1772.66
    clat (usec): min=35, max=2370, avg=73.66, stdev=16.26
     lat (usec): min=37, max=2379, avg=78.18, stdev=16.47
    clat percentiles (usec):
     |  1.00th=[   39],  5.00th=[   58], 10.00th=[   64], 20.00th=[   68],
     | 30.00th=[   69], 40.00th=[   70], 50.00th=[   71], 60.00th=[   73],
     | 70.00th=[   76], 80.00th=[   83], 90.00th=[   91], 95.00th=[   98],
     | 99.00th=[  117], 99.50th=[  126], 99.90th=[  145], 99.95th=[  153],
     | 99.99th=[  253]
   bw (  KiB/s): min=87000, max=107568, per=100.00%, avg=101160.80, stdev=6210.57, samples=20
   iops        : min=21750, max=26892, avg=25290.10, stdev=1552.72, samples=20
  lat (usec)   : 50=3.34%, 100=92.65%, 250=3.99%, 500=0.01%, 750=0.01%
  lat (usec)   : 1000=0.01%
  lat (msec)   : 2=0.01%, 4=0.01%
  cpu          : usr=38.62%, sys=42.03%, ctx=112751, majf=0, minf=54
  IO depths    : 1=0.0%, 2=100.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=252765,0,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=2
randwrite: (groupid=1, jobs=1): err= 0: pid=17072: Sun Dec 20 10:44:08 2026
  write: IOPS=3276, BW=12.8MiB/s (13.4MB/s)(128MiB/10001msec); 0 zone resets
    slat (nsec): min=1032, max=53120, avg=9757.42, stdev=3367.20
    clat (usec): min=348, max=73627, avg=598.92, stdev=1123.87
     lat (usec): min=355, max=73637, avg=608.67, stdev=1123.84
    clat percentiles (usec):
     |  1.00th=[  388],  5.00th=[  420], 10.00th=[  441], 20.00th=[  465],
     | 30.00th=[  486], 40.00th=[  506], 50.00th=[  529], 60.00th=[  553],
     | 70.00th=[  586], 80.00th=[  644], 90.00th=[  742], 95.00th=[  840],
     | 99.00th=[ 1156], 99.50th=[ 1631], 99.90th=[ 5276], 99.95th=[ 7373],
     | 99.99th=[67634]
   bw (  KiB/s): min=11056, max=14288, per=100.00%, avg=13110.45, stdev=888.82, samples=20
   iops        : min= 2764, max= 3572, avg=3277.50, stdev=222.14, samples=20
  lat (usec)   : 500=36.73%, 750=53.81%, 1000=7.62%
  lat (msec)   : 2=1.40%, 4=0.19%, 10=0.21%, 50=0.02%, 100=0.02%
  cpu          : usr=9.14%, sys=10.63%, ctx=31163, majf=0, minf=36
  IO depths    : 1=0.0%, 2=100.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=0,32764,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=2

Run status group 0 (all jobs):
   READ: bw=98.7MiB/s (104MB/s), 98.7MiB/s-98.7MiB/s (104MB/s-104MB/s), io=987MiB (1035MB), run=10001-10001msec

Run status group 1 (all jobs):
  WRITE: bw=12.8MiB/s (13.4MB/s), 12.8MiB/s-12.8MiB/s (13.4MB/s-13.4MB/s), io=128MiB (134MB), run=10001-10001msec

Disk stats (read/write):
  sda: ios=0/81996, sectors=0/1862296, merge=0/122770, ticks=0/13426, in_queue=13426, util=32.56%
```
