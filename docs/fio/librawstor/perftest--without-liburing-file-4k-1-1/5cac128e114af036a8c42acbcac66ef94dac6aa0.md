[&lt; back](..)

# perftest--without-liburing-file-4k-1-1

2026-12-22 16:28:26

refs/heads/main

[5cac128](https://github.com/rawstor/librawstor/commit/5cac128e114af036a8c42acbcac66ef94dac6aa0)

rw = randread, bs = 4k, iodepth = 1, numjobs = 1

```

randread: (groupid=0, jobs=1): err= 0: pid=16737: Tue Dec 22 16:25:52 2026
  read: IOPS=414k, BW=1616MiB/s (1695MB/s)(15.8GiB/10001msec)
    slat (nsec): min=663, max=63237, avg=801.09, stdev=335.06
    clat (nsec): min=891, max=69404, avg=1419.02, stdev=450.69
     lat (nsec): min=1602, max=70126, avg=2220.12, stdev=598.35
    clat percentiles (nsec):
     |  1.00th=[ 1160],  5.00th=[ 1224], 10.00th=[ 1256], 20.00th=[ 1288],
     | 30.00th=[ 1320], 40.00th=[ 1352], 50.00th=[ 1384], 60.00th=[ 1416],
     | 70.00th=[ 1448], 80.00th=[ 1480], 90.00th=[ 1544], 95.00th=[ 1608],
     | 99.00th=[ 2192], 99.50th=[ 2608], 99.90th=[10304], 99.95th=[11072],
     | 99.99th=[15552]
   bw (  MiB/s): min= 1464, max= 1671, per=100.00%, avg=1617.18, stdev=43.94, samples=20
   iops        : min=375014, max=427937, avg=413998.45, stdev=11248.82, samples=20
  lat (nsec)   : 1000=0.01%
  lat (usec)   : 2=98.88%, 4=0.92%, 10=0.07%, 20=0.12%, 50=0.01%
  lat (usec)   : 100=0.01%
  cpu          : usr=54.50%, sys=45.49%, ctx=67, majf=0, minf=36
  IO depths    : 1=100.0%, 2=0.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=4137885,0,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=1
randwrite: (groupid=1, jobs=1): err= 0: pid=16746: Tue Dec 22 16:25:52 2026
  write: IOPS=2212, BW=8851KiB/s (9064kB/s)(86.4MiB/10001msec); 0 zone resets
    slat (nsec): min=1362, max=31419, avg=1946.00, stdev=1055.08
    clat (usec): min=260, max=28490, avg=449.49, stdev=205.96
     lat (usec): min=261, max=28492, avg=451.44, stdev=205.98
    clat percentiles (usec):
     |  1.00th=[  322],  5.00th=[  351], 10.00th=[  367], 20.00th=[  392],
     | 30.00th=[  412], 40.00th=[  424], 50.00th=[  441], 60.00th=[  457],
     | 70.00th=[  474], 80.00th=[  498], 90.00th=[  529], 95.00th=[  562],
     | 99.00th=[  676], 99.50th=[  758], 99.90th=[ 1172], 99.95th=[ 1352],
     | 99.99th=[ 3326]
   bw (  KiB/s): min= 7896, max= 9640, per=100.00%, avg=8854.65, stdev=437.74, samples=20
   iops        : min= 1974, max= 2410, avg=2213.60, stdev=109.40, samples=20
  lat (usec)   : 500=81.25%, 750=18.18%, 1000=0.41%
  lat (msec)   : 2=0.14%, 4=0.01%, 10=0.01%, 50=0.01%
  cpu          : usr=1.55%, sys=1.59%, ctx=22433, majf=0, minf=38
  IO depths    : 1=100.0%, 2=0.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=0,22130,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=1

Run status group 0 (all jobs):
   READ: bw=1616MiB/s (1695MB/s), 1616MiB/s-1616MiB/s (1695MB/s-1695MB/s), io=15.8GiB (16.9GB), run=10001-10001msec

Run status group 1 (all jobs):
  WRITE: bw=8851KiB/s (9064kB/s), 8851KiB/s-8851KiB/s (9064kB/s-9064kB/s), io=86.4MiB (90.6MB), run=10001-10001msec

Disk stats (read/write):
  nvme0n1: ios=1/56487, sectors=8/1364968, merge=0/84890, ticks=2/18680, in_queue=18683, util=40.81%
```
