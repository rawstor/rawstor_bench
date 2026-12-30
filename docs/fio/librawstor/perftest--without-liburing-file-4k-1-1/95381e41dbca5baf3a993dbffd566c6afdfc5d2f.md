[&lt; back](..)

# perftest--without-liburing-file-4k-1-1

2026-12-30 11:19:12

refs/heads/add/exclusive-writer

[95381e4](https://github.com/rawstor/librawstor/commit/95381e41dbca5baf3a993dbffd566c6afdfc5d2f)

rw = randread, bs = 4k, iodepth = 1, numjobs = 1

```

randread: (groupid=0, jobs=1): err= 0: pid=2577: Wed Dec 30 11:17:50 2026
  read: IOPS=370k, BW=1446MiB/s (1517MB/s)(14.1GiB/10001msec)
    slat (nsec): min=783, max=52188, avg=875.10, stdev=396.34
    clat (nsec): min=1000, max=75788, avg=1601.08, stdev=560.55
     lat (nsec): min=1866, max=76659, avg=2476.19, stdev=734.37
    clat percentiles (nsec):
     |  1.00th=[ 1336],  5.00th=[ 1400], 10.00th=[ 1432], 20.00th=[ 1480],
     | 30.00th=[ 1512], 40.00th=[ 1544], 50.00th=[ 1560], 60.00th=[ 1592],
     | 70.00th=[ 1624], 80.00th=[ 1672], 90.00th=[ 1736], 95.00th=[ 1784],
     | 99.00th=[ 1960], 99.50th=[ 2192], 99.90th=[10432], 99.95th=[12352],
     | 99.99th=[23936]
   bw (  MiB/s): min= 1419, max= 1460, per=100.00%, avg=1447.34, stdev= 8.88, samples=20
   iops        : min=363316, max=373861, avg=370519.75, stdev=2274.30, samples=20
  lat (usec)   : 2=99.17%, 4=0.60%, 10=0.08%, 20=0.13%, 50=0.02%
  lat (usec)   : 100=0.01%
  cpu          : usr=55.08%, sys=44.90%, ctx=59, majf=0, minf=36
  IO depths    : 1=100.0%, 2=0.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=3703203,0,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=1
randwrite: (groupid=1, jobs=1): err= 0: pid=2586: Wed Dec 30 11:17:50 2026
  write: IOPS=2336, BW=9344KiB/s (9569kB/s)(91.3MiB/10001msec); 0 zone resets
    slat (nsec): min=1983, max=43308, avg=2784.81, stdev=1385.10
    clat (usec): min=304, max=22345, avg=424.69, stdev=236.45
     lat (usec): min=306, max=22347, avg=427.47, stdev=236.48
    clat percentiles (usec):
     |  1.00th=[  338],  5.00th=[  351], 10.00th=[  363], 20.00th=[  379],
     | 30.00th=[  396], 40.00th=[  412], 50.00th=[  424], 60.00th=[  433],
     | 70.00th=[  441], 80.00th=[  457], 90.00th=[  478], 95.00th=[  498],
     | 99.00th=[  562], 99.50th=[  627], 99.90th=[  840], 99.95th=[  971],
     | 99.99th=[19006]
   bw (  KiB/s): min= 8304, max= 9704, per=100.00%, avg=9348.35, stdev=326.39, samples=20
   iops        : min= 2076, max= 2426, avg=2337.00, stdev=81.57, samples=20
  lat (usec)   : 500=95.61%, 750=4.21%, 1000=0.13%
  lat (msec)   : 2=0.03%, 4=0.01%, 20=0.01%, 50=0.01%
  cpu          : usr=2.47%, sys=1.69%, ctx=23542, majf=0, minf=38
  IO depths    : 1=100.0%, 2=0.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=0,23363,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=1

Run status group 0 (all jobs):
   READ: bw=1446MiB/s (1517MB/s), 1446MiB/s-1446MiB/s (1517MB/s-1517MB/s), io=14.1GiB (15.2GB), run=10001-10001msec

Run status group 1 (all jobs):
  WRITE: bw=9344KiB/s (9569kB/s), 9344KiB/s-9344KiB/s (9569kB/s-9569kB/s), io=91.3MiB (95.7MB), run=10001-10001msec

Disk stats (read/write):
  sda: ios=1/60818, sectors=8/2365600, merge=0/88378, ticks=0/234086, in_queue=234093, util=48.29%
```
