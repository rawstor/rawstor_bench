[&lt; back](..)

# perftest-file-4k-1-1

2026-12-13 22:57:02

refs/heads/add/mds-resize-operation

[8c6b611](https://github.com/rawstor/librawstor/commit/8c6b611dc52148b21dabd8e1fb7feefee2af575f)

rw = randread, bs = 4k, iodepth = 1, numjobs = 1

```

randread: (groupid=0, jobs=1): err= 0: pid=17182: Sun Dec 13 22:55:35 2026
  read: IOPS=334k, BW=1307MiB/s (1370MB/s)(12.8GiB/10001msec)
    slat (nsec): min=440, max=47127, avg=484.95, stdev=263.04
    clat (nsec): min=1803, max=96620, avg=2259.41, stdev=580.71
     lat (nsec): min=2264, max=97090, avg=2744.37, stdev=645.10
    clat percentiles (nsec):
     |  1.00th=[ 2008],  5.00th=[ 2064], 10.00th=[ 2096], 20.00th=[ 2128],
     | 30.00th=[ 2160], 40.00th=[ 2192], 50.00th=[ 2192], 60.00th=[ 2224],
     | 70.00th=[ 2256], 80.00th=[ 2320], 90.00th=[ 2416], 95.00th=[ 2512],
     | 99.00th=[ 2928], 99.50th=[ 3472], 99.90th=[11456], 99.95th=[12096],
     | 99.99th=[19840]
   bw (  MiB/s): min= 1282, max= 1320, per=100.00%, avg=1307.41, stdev= 9.49, samples=20
   iops        : min=328348, max=338038, avg=334696.35, stdev=2429.44, samples=20
  lat (usec)   : 2=0.97%, 4=98.70%, 10=0.10%, 20=0.22%, 50=0.01%
  lat (usec)   : 100=0.01%
  cpu          : usr=41.62%, sys=58.36%, ctx=65, majf=0, minf=37
  IO depths    : 1=100.0%, 2=0.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=3345136,0,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=1
randwrite: (groupid=1, jobs=1): err= 0: pid=17185: Sun Dec 13 22:55:35 2026
  write: IOPS=2858, BW=11.2MiB/s (11.7MB/s)(112MiB/10001msec); 0 zone resets
    slat (nsec): min=1163, max=27892, avg=2273.93, stdev=800.84
    clat (usec): min=231, max=9391, avg=346.18, stdev=186.13
     lat (usec): min=233, max=9393, avg=348.45, stdev=186.14
    clat percentiles (usec):
     |  1.00th=[  247],  5.00th=[  260], 10.00th=[  269], 20.00th=[  285],
     | 30.00th=[  306], 40.00th=[  318], 50.00th=[  326], 60.00th=[  338],
     | 70.00th=[  355], 80.00th=[  371], 90.00th=[  408], 95.00th=[  449],
     | 99.00th=[  660], 99.50th=[  865], 99.90th=[ 2835], 99.95th=[ 3228],
     | 99.99th=[ 8160]
   bw (  KiB/s): min=10672, max=11903, per=100.00%, avg=11440.85, stdev=304.15, samples=20
   iops        : min= 2668, max= 2975, avg=2860.10, stdev=75.99, samples=20
  lat (usec)   : 250=1.51%, 500=95.39%, 750=2.43%, 1000=0.27%
  lat (msec)   : 2=0.09%, 4=0.28%, 10=0.03%
  cpu          : usr=2.28%, sys=2.56%, ctx=28591, majf=0, minf=37
  IO depths    : 1=100.0%, 2=0.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=0,28591,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=1

Run status group 0 (all jobs):
   READ: bw=1307MiB/s (1370MB/s), 1307MiB/s-1307MiB/s (1370MB/s-1370MB/s), io=12.8GiB (13.7GB), run=10001-10001msec

Run status group 1 (all jobs):
  WRITE: bw=11.2MiB/s (11.7MB/s), 11.2MiB/s-11.2MiB/s (11.7MB/s-11.7MB/s), io=112MiB (117MB), run=10001-10001msec

Disk stats (read/write):
  sda: ios=1/72745, sectors=8/1656744, merge=0/109948, ticks=1/9363, in_queue=9365, util=35.27%
```
