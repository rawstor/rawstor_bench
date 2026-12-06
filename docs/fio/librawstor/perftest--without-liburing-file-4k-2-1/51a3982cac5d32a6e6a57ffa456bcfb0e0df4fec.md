[&lt; back](..)

# perftest--without-liburing-file-4k-2-1

2026-12-06 21:20:09

refs/heads/main

[51a3982](https://github.com/rawstor/librawstor/commit/51a3982cac5d32a6e6a57ffa456bcfb0e0df4fec)

rw = randread, bs = 4k, iodepth = 2, numjobs = 1

```

randread: (groupid=0, jobs=1): err= 0: pid=17224: Sun Dec  6 21:19:31 2026
  read: IOPS=433k, BW=1691MiB/s (1773MB/s)(16.5GiB/10001msec)
    slat (nsec): min=326, max=46895, avg=441.50, stdev=219.69
    clat (usec): min=2, max=105, avg= 3.95, stdev= 1.16
     lat (usec): min=2, max=105, avg= 4.39, stdev= 1.18
    clat percentiles (nsec):
     |  1.00th=[ 2480],  5.00th=[ 2608], 10.00th=[ 2800], 20.00th=[ 3216],
     | 30.00th=[ 3536], 40.00th=[ 3696], 50.00th=[ 3792], 60.00th=[ 3920],
     | 70.00th=[ 4080], 80.00th=[ 4256], 90.00th=[ 5216], 95.00th=[ 6304],
     | 99.00th=[ 6944], 99.50th=[ 8896], 99.90th=[14400], 99.95th=[16192],
     | 99.99th=[21888]
   bw (  MiB/s): min= 1650, max= 1711, per=100.00%, avg=1692.04, stdev=15.68, samples=20
   iops        : min=422478, max=438088, avg=433163.35, stdev=4014.36, samples=20
  lat (usec)   : 4=65.37%, 10=34.18%, 20=0.43%, 50=0.02%, 100=0.01%
  lat (usec)   : 250=0.01%
  cpu          : usr=56.80%, sys=43.18%, ctx=56, majf=0, minf=36
  IO depths    : 1=0.0%, 2=100.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=4329348,0,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=2
randwrite: (groupid=1, jobs=1): err= 0: pid=17230: Sun Dec  6 21:19:31 2026
  write: IOPS=3865, BW=15.1MiB/s (15.8MB/s)(151MiB/10001msec); 0 zone resets
    slat (nsec): min=634, max=27468, avg=1943.32, stdev=2001.35
    clat (usec): min=175, max=2145, avg=514.60, stdev=159.03
     lat (usec): min=176, max=2145, avg=516.55, stdev=158.81
    clat percentiles (usec):
     |  1.00th=[  198],  5.00th=[  253], 10.00th=[  326], 20.00th=[  429],
     | 30.00th=[  457], 40.00th=[  478], 50.00th=[  502], 60.00th=[  529],
     | 70.00th=[  553], 80.00th=[  594], 90.00th=[  709], 95.00th=[  791],
     | 99.00th=[  979], 99.50th=[ 1205], 99.90th=[ 1647], 99.95th=[ 1729],
     | 99.99th=[ 1991]
   bw (  KiB/s): min=13776, max=16248, per=100.00%, avg=15470.15, stdev=598.66, samples=20
   iops        : min= 3444, max= 4062, avg=3867.45, stdev=149.67, samples=20
  lat (usec)   : 250=4.72%, 500=44.77%, 750=43.41%, 1000=6.21%
  lat (msec)   : 2=0.88%, 4=0.01%
  cpu          : usr=2.53%, sys=9.63%, ctx=77847, majf=0, minf=36
  IO depths    : 1=0.0%, 2=100.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=0,38661,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=2

Run status group 0 (all jobs):
   READ: bw=1691MiB/s (1773MB/s), 1691MiB/s-1691MiB/s (1773MB/s-1773MB/s), io=16.5GiB (17.7GB), run=10001-10001msec

Run status group 1 (all jobs):
  WRITE: bw=15.1MiB/s (15.8MB/s), 15.1MiB/s-15.1MiB/s (15.8MB/s-15.8MB/s), io=151MiB (158MB), run=10001-10001msec

Disk stats (read/write):
  sda: ios=55/98192, sectors=1406/2164288, merge=943/147961, ticks=12/9642, in_queue=9673, util=35.61%
```
