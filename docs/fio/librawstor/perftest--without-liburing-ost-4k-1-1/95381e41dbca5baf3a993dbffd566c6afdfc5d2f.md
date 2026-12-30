[&lt; back](..)

# perftest--without-liburing-ost-4k-1-1

2026-12-30 11:19:13

refs/heads/add/exclusive-writer

[95381e4](https://github.com/rawstor/librawstor/commit/95381e41dbca5baf3a993dbffd566c6afdfc5d2f)

rw = randread, bs = 4k, iodepth = 1, numjobs = 1

```

randread: (groupid=0, jobs=1): err= 0: pid=3148: Wed Dec 30 11:18:43 2026
  read: IOPS=11.7k, BW=45.7MiB/s (47.9MB/s)(457MiB/10001msec)
    slat (nsec): min=4146, max=36584, avg=5818.24, stdev=1967.76
    clat (usec): min=59, max=1585, avg=78.78, stdev=15.89
     lat (usec): min=63, max=1594, avg=84.60, stdev=17.04
    clat percentiles (usec):
     |  1.00th=[   62],  5.00th=[   64], 10.00th=[   65], 20.00th=[   66],
     | 30.00th=[   68], 40.00th=[   69], 50.00th=[   73], 60.00th=[   82],
     | 70.00th=[   90], 80.00th=[   93], 90.00th=[   98], 95.00th=[  106],
     | 99.00th=[  122], 99.50th=[  127], 99.90th=[  141], 99.95th=[  147],
     | 99.99th=[  194]
   bw (  KiB/s): min=39583, max=52904, per=100.00%, avg=46789.00, stdev=3883.79, samples=20
   iops        : min= 9895, max=13226, avg=11697.10, stdev=970.83, samples=20
  lat (usec)   : 100=91.93%, 250=8.06%, 500=0.01%, 750=0.01%
  lat (msec)   : 2=0.01%
  cpu          : usr=20.94%, sys=27.26%, ctx=116920, majf=0, minf=36
  IO depths    : 1=100.0%, 2=0.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=116908,0,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=1
randwrite: (groupid=1, jobs=1): err= 0: pid=3156: Wed Dec 30 11:18:43 2026
  write: IOPS=2437, BW=9750KiB/s (9984kB/s)(95.2MiB/10001msec); 0 zone resets
    slat (nsec): min=7171, max=43614, avg=11420.89, stdev=2598.96
    clat (usec): min=289, max=4518, avg=397.01, stdev=104.35
     lat (usec): min=299, max=4529, avg=408.43, stdev=104.48
    clat percentiles (usec):
     |  1.00th=[  306],  5.00th=[  322], 10.00th=[  334], 20.00th=[  355],
     | 30.00th=[  367], 40.00th=[  379], 50.00th=[  388], 60.00th=[  400],
     | 70.00th=[  412], 80.00th=[  429], 90.00th=[  453], 95.00th=[  482],
     | 99.00th=[  570], 99.50th=[  676], 99.90th=[ 2442], 99.95th=[ 2671],
     | 99.99th=[ 2868]
   bw (  KiB/s): min= 8848, max=10328, per=100.00%, avg=9755.10, stdev=323.00, samples=20
   iops        : min= 2212, max= 2582, avg=2438.60, stdev=80.73, samples=20
  lat (usec)   : 500=96.65%, 750=2.97%, 1000=0.20%
  lat (msec)   : 2=0.04%, 4=0.14%, 10=0.01%
  cpu          : usr=7.20%, sys=7.41%, ctx=24377, majf=0, minf=36
  IO depths    : 1=100.0%, 2=0.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=0,24377,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=1

Run status group 0 (all jobs):
   READ: bw=45.7MiB/s (47.9MB/s), 45.7MiB/s-45.7MiB/s (47.9MB/s-47.9MB/s), io=457MiB (479MB), run=10001-10001msec

Run status group 1 (all jobs):
  WRITE: bw=9750KiB/s (9984kB/s), 9750KiB/s-9750KiB/s (9984kB/s-9984kB/s), io=95.2MiB (99.8MB), run=10001-10001msec

Disk stats (read/write):
  sda: ios=1/62729, sectors=24/1425056, merge=0/94849, ticks=1/6638, in_queue=6639, util=22.91%
```
