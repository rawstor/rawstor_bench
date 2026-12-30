[&lt; back](..)

# perftest--without-liburing-file-4k-2-1

2026-12-30 11:19:13

refs/heads/add/exclusive-writer

[95381e4](https://github.com/rawstor/librawstor/commit/95381e41dbca5baf3a993dbffd566c6afdfc5d2f)

rw = randread, bs = 4k, iodepth = 2, numjobs = 1

```

randread: (groupid=0, jobs=1): err= 0: pid=2376: Wed Dec 30 11:17:46 2026
  read: IOPS=270k, BW=1054MiB/s (1105MB/s)(10.3GiB/10001msec)
    slat (nsec): min=1312, max=54621, avg=1584.91, stdev=378.85
    clat (nsec): min=4466, max=104355, avg=5637.52, stdev=749.77
     lat (nsec): min=6069, max=105937, avg=7222.42, stdev=849.59
    clat percentiles (nsec):
     |  1.00th=[ 5216],  5.00th=[ 5280], 10.00th=[ 5344], 20.00th=[ 5408],
     | 30.00th=[ 5472], 40.00th=[ 5536], 50.00th=[ 5536], 60.00th=[ 5600],
     | 70.00th=[ 5664], 80.00th=[ 5728], 90.00th=[ 5792], 95.00th=[ 5920],
     | 99.00th=[ 7136], 99.50th=[13248], 99.90th=[15552], 99.95th=[17280],
     | 99.99th=[21120]
   bw (  MiB/s): min= 1038, max= 1060, per=100.00%, avg=1054.55, stdev= 5.81, samples=20
   iops        : min=265834, max=271592, avg=269964.90, stdev=1487.38, samples=20
  lat (usec)   : 10=99.42%, 20=0.56%, 50=0.02%, 100=0.01%, 250=0.01%
  cpu          : usr=40.37%, sys=59.61%, ctx=69, majf=0, minf=36
  IO depths    : 1=0.0%, 2=100.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=2698464,0,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=2
randwrite: (groupid=1, jobs=1): err= 0: pid=2384: Wed Dec 30 11:17:46 2026
  write: IOPS=3962, BW=15.5MiB/s (16.2MB/s)(155MiB/10001msec); 0 zone resets
    slat (nsec): min=1602, max=40320, avg=3253.47, stdev=1279.32
    clat (usec): min=190, max=372306, avg=500.67, stdev=4712.62
     lat (usec): min=192, max=372310, avg=503.92, stdev=4712.63
    clat percentiles (usec):
     |  1.00th=[   212],  5.00th=[   225], 10.00th=[   237], 20.00th=[   260],
     | 30.00th=[   277], 40.00th=[   289], 50.00th=[   302], 60.00th=[   318],
     | 70.00th=[   338], 80.00th=[   363], 90.00th=[   429], 95.00th=[   619],
     | 99.00th=[  1303], 99.50th=[  3130], 99.90th=[ 23462], 99.95th=[ 87557],
     | 99.99th=[233833]
   bw (  KiB/s): min= 5080, max=22896, per=100.00%, avg=15858.45, stdev=5670.93, samples=20
   iops        : min= 1270, max= 5724, avg=3964.55, stdev=1417.76, samples=20
  lat (usec)   : 250=15.87%, 500=77.38%, 750=3.15%, 1000=1.68%
  lat (msec)   : 2=1.29%, 4=0.20%, 10=0.13%, 20=0.14%, 50=0.09%
  lat (msec)   : 100=0.03%, 250=0.04%, 500=0.01%
  cpu          : usr=2.89%, sys=3.54%, ctx=36256, majf=0, minf=38
  IO depths    : 1=0.0%, 2=100.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=0,39633,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=2

Run status group 0 (all jobs):
   READ: bw=1054MiB/s (1105MB/s), 1054MiB/s-1054MiB/s (1105MB/s-1105MB/s), io=10.3GiB (11.1GB), run=10001-10001msec

Run status group 1 (all jobs):
  WRITE: bw=15.5MiB/s (16.2MB/s), 15.5MiB/s-15.5MiB/s (16.2MB/s-16.2MB/s), io=155MiB (162MB), run=10001-10001msec

Disk stats (read/write):
  nvme0n1: ios=1/94774, sectors=8/2929896, merge=0/147649, ticks=0/54184, in_queue=54188, util=40.95%
```
