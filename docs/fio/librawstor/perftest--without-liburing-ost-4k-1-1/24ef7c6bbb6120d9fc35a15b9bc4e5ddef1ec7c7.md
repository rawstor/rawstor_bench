[&lt; back](..)

# perftest--without-liburing-ost-4k-1-1

2026-12-28 23:33:37

refs/heads/perf/sendmsg-zc

[24ef7c6](https://github.com/rawstor/librawstor/commit/24ef7c6bbb6120d9fc35a15b9bc4e5ddef1ec7c7)

rw = randread, bs = 4k, iodepth = 1, numjobs = 1

```

randread: (groupid=0, jobs=1): err= 0: pid=18593: Mon Dec 28 23:16:28 2026
  read: IOPS=25.7k, BW=101MiB/s (105MB/s)(1005MiB/10001msec)
    slat (nsec): min=1872, max=60501, avg=2045.03, stdev=452.33
    clat (usec): min=29, max=528, avg=36.62, stdev= 4.05
     lat (usec): min=31, max=531, avg=38.67, stdev= 4.13
    clat percentiles (nsec):
     |  1.00th=[32640],  5.00th=[33024], 10.00th=[33536], 20.00th=[34048],
     | 30.00th=[34560], 40.00th=[35072], 50.00th=[36096], 60.00th=[36608],
     | 70.00th=[37632], 80.00th=[38144], 90.00th=[40192], 95.00th=[43776],
     | 99.00th=[50944], 99.50th=[52992], 99.90th=[58624], 99.95th=[62720],
     | 99.99th=[84480]
   bw (  KiB/s): min=98368, max=106504, per=100.00%, avg=102991.05, stdev=2125.76, samples=20
   iops        : min=24592, max=26626, avg=25747.75, stdev=531.45, samples=20
  lat (usec)   : 50=98.75%, 100=1.25%, 250=0.01%, 500=0.01%, 750=0.01%
  cpu          : usr=15.29%, sys=33.05%, ctx=257411, majf=0, minf=36
  IO depths    : 1=100.0%, 2=0.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=257407,0,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=1
randwrite: (groupid=1, jobs=1): err= 0: pid=18602: Mon Dec 28 23:16:28 2026
  write: IOPS=2988, BW=11.7MiB/s (12.2MB/s)(117MiB/10001msec); 0 zone resets
    slat (nsec): min=2354, max=19830, avg=3185.93, stdev=809.85
    clat (usec): min=243, max=1376, avg=331.07, stdev=66.43
     lat (usec): min=246, max=1385, avg=334.26, stdev=66.46
    clat percentiles (usec):
     |  1.00th=[  262],  5.00th=[  273], 10.00th=[  281], 20.00th=[  293],
     | 30.00th=[  306], 40.00th=[  314], 50.00th=[  322], 60.00th=[  330],
     | 70.00th=[  338], 80.00th=[  347], 90.00th=[  367], 95.00th=[  404],
     | 99.00th=[  660], 99.50th=[  725], 99.90th=[  857], 99.95th=[  898],
     | 99.99th=[ 1106]
   bw (  KiB/s): min=11288, max=12384, per=100.00%, avg=11956.80, stdev=242.20, samples=20
   iops        : min= 2822, max= 3096, avg=2989.20, stdev=60.55, samples=20
  lat (usec)   : 250=0.06%, 500=96.78%, 750=2.77%, 1000=0.37%
  lat (msec)   : 2=0.01%
  cpu          : usr=2.34%, sys=4.31%, ctx=29892, majf=0, minf=36
  IO depths    : 1=100.0%, 2=0.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=0,29887,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=1

Run status group 0 (all jobs):
   READ: bw=101MiB/s (105MB/s), 101MiB/s-101MiB/s (105MB/s-105MB/s), io=1005MiB (1054MB), run=10001-10001msec

Run status group 1 (all jobs):
  WRITE: bw=11.7MiB/s (12.2MB/s), 11.7MiB/s-11.7MiB/s (12.2MB/s-12.2MB/s), io=117MiB (122MB), run=10001-10001msec

Disk stats (read/write):
  nvme0n1: ios=2/76831, sectors=16/1592440, merge=0/116145, ticks=10/9795, in_queue=9806, util=33.56%
```
