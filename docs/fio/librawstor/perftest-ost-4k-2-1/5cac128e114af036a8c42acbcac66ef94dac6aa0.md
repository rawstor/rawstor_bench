[&lt; back](..)

# perftest-ost-4k-2-1

2026-12-22 16:28:26

refs/heads/main

[5cac128](https://github.com/rawstor/librawstor/commit/5cac128e114af036a8c42acbcac66ef94dac6aa0)

rw = randread, bs = 4k, iodepth = 2, numjobs = 1

```

randread: (groupid=0, jobs=1): err= 0: pid=16928: Tue Dec 22 16:26:00 2026
  read: IOPS=25.6k, BW=99.8MiB/s (105MB/s)(999MiB/10001msec)
    slat (nsec): min=792, max=61845, avg=4591.45, stdev=1800.28
    clat (usec): min=34, max=2773, avg=72.70, stdev=15.15
     lat (usec): min=37, max=2780, avg=77.29, stdev=15.16
    clat percentiles (usec):
     |  1.00th=[   39],  5.00th=[   60], 10.00th=[   62], 20.00th=[   64],
     | 30.00th=[   69], 40.00th=[   70], 50.00th=[   71], 60.00th=[   73],
     | 70.00th=[   76], 80.00th=[   82], 90.00th=[   88], 95.00th=[   96],
     | 99.00th=[  113], 99.50th=[  120], 99.90th=[  139], 99.95th=[  151],
     | 99.99th=[  190]
   bw (  KiB/s): min=97224, max=109304, per=100.00%, avg=102294.30, stdev=4227.67, samples=20
   iops        : min=24306, max=27326, avg=25573.45, stdev=1056.95, samples=20
  lat (usec)   : 50=2.66%, 100=93.99%, 250=3.35%, 500=0.01%, 750=0.01%
  lat (msec)   : 2=0.01%, 4=0.01%
  cpu          : usr=39.69%, sys=43.18%, ctx=93226, majf=0, minf=41
  IO depths    : 1=0.0%, 2=100.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=255634,0,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=2
randwrite: (groupid=1, jobs=1): err= 0: pid=16932: Tue Dec 22 16:26:00 2026
  write: IOPS=3390, BW=13.2MiB/s (13.9MB/s)(132MiB/10001msec); 0 zone resets
    slat (nsec): min=1021, max=79989, avg=9665.64, stdev=3624.96
    clat (usec): min=349, max=5961, avg=578.37, stdev=243.46
     lat (usec): min=358, max=5970, avg=588.03, stdev=243.25
    clat percentiles (usec):
     |  1.00th=[  388],  5.00th=[  416], 10.00th=[  433], 20.00th=[  457],
     | 30.00th=[  478], 40.00th=[  502], 50.00th=[  529], 60.00th=[  553],
     | 70.00th=[  603], 80.00th=[  660], 90.00th=[  750], 95.00th=[  840],
     | 99.00th=[ 1254], 99.50th=[ 2343], 99.90th=[ 3589], 99.95th=[ 4146],
     | 99.99th=[ 5800]
   bw (  KiB/s): min=12008, max=14512, per=100.00%, avg=13567.35, stdev=690.16, samples=20
   iops        : min= 3002, max= 3628, avg=3391.75, stdev=172.54, samples=20
  lat (usec)   : 500=40.03%, 750=49.96%, 1000=7.94%
  lat (msec)   : 2=1.50%, 4=0.53%, 10=0.05%
  cpu          : usr=9.64%, sys=10.90%, ctx=32536, majf=0, minf=37
  IO depths    : 1=0.0%, 2=100.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=0,33908,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=2

Run status group 0 (all jobs):
   READ: bw=99.8MiB/s (105MB/s), 99.8MiB/s-99.8MiB/s (105MB/s-105MB/s), io=999MiB (1047MB), run=10001-10001msec

Run status group 1 (all jobs):
  WRITE: bw=13.2MiB/s (13.9MB/s), 13.2MiB/s-13.2MiB/s (13.9MB/s-13.9MB/s), io=132MiB (139MB), run=10001-10001msec

Disk stats (read/write):
  sda: ios=0/84885, sectors=0/1965256, merge=0/133132, ticks=0/12687, in_queue=12688, util=32.65%
```
