[&lt; back](..)

# perftest--without-liburing-file-4k-2-1

2026-12-13 22:57:02

refs/heads/add/mds-resize-operation

[8c6b611](https://github.com/rawstor/librawstor/commit/8c6b611dc52148b21dabd8e1fb7feefee2af575f)

rw = randread, bs = 4k, iodepth = 2, numjobs = 1

```

randread: (groupid=0, jobs=1): err= 0: pid=17281: Sun Dec 13 22:55:42 2026
  read: IOPS=334k, BW=1305MiB/s (1368MB/s)(12.7GiB/10001msec)
    slat (nsec): min=410, max=57366, avg=541.32, stdev=289.14
    clat (usec): min=2, max=108, avg= 5.22, stdev= 1.53
     lat (usec): min=3, max=108, avg= 5.76, stdev= 1.55
    clat percentiles (nsec):
     |  1.00th=[ 3344],  5.00th=[ 3536], 10.00th=[ 3760], 20.00th=[ 4384],
     | 30.00th=[ 4768], 40.00th=[ 4896], 50.00th=[ 5024], 60.00th=[ 5088],
     | 70.00th=[ 5280], 80.00th=[ 5472], 90.00th=[ 7072], 95.00th=[ 8384],
     | 99.00th=[ 9024], 99.50th=[13760], 99.90th=[18560], 99.95th=[20864],
     | 99.99th=[28800]
   bw (  MiB/s): min= 1285, max= 1314, per=100.00%, avg=1305.24, stdev= 7.57, samples=20
   iops        : min=328996, max=336554, avg=334142.05, stdev=1937.65, samples=20
  lat (usec)   : 4=17.26%, 10=82.09%, 20=0.59%, 50=0.06%, 100=0.01%
  lat (usec)   : 250=0.01%
  cpu          : usr=52.14%, sys=47.84%, ctx=56, majf=0, minf=36
  IO depths    : 1=0.0%, 2=100.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=3340084,0,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=2
randwrite: (groupid=1, jobs=1): err= 0: pid=17282: Sun Dec 13 22:55:42 2026
  write: IOPS=2619, BW=10.2MiB/s (10.7MB/s)(102MiB/10001msec); 0 zone resets
    slat (nsec): min=571, max=1217.7k, avg=2417.10, stdev=8281.56
    clat (usec): min=230, max=12774, avg=760.02, stdev=468.15
     lat (usec): min=232, max=12775, avg=762.44, stdev=468.31
    clat percentiles (usec):
     |  1.00th=[  273],  5.00th=[  334], 10.00th=[  490], 20.00th=[  586],
     | 30.00th=[  619], 40.00th=[  652], 50.00th=[  685], 60.00th=[  717],
     | 70.00th=[  766], 80.00th=[  865], 90.00th=[ 1037], 95.00th=[ 1221],
     | 99.00th=[ 2606], 99.50th=[ 3523], 99.90th=[ 5473], 99.95th=[ 7373],
     | 99.99th=[12518]
   bw (  KiB/s): min= 9536, max=11512, per=100.00%, avg=10481.85, stdev=498.23, samples=20
   iops        : min= 2384, max= 2878, avg=2620.45, stdev=124.55, samples=20
  lat (usec)   : 250=0.16%, 500=10.10%, 750=57.03%, 1000=20.79%
  lat (msec)   : 2=10.43%, 4=1.17%, 10=0.28%, 20=0.05%
  cpu          : usr=2.37%, sys=10.83%, ctx=52595, majf=0, minf=36
  IO depths    : 1=0.0%, 2=100.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=0,26193,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=2

Run status group 0 (all jobs):
   READ: bw=1305MiB/s (1368MB/s), 1305MiB/s-1305MiB/s (1368MB/s-1368MB/s), io=12.7GiB (13.7GB), run=10001-10001msec

Run status group 1 (all jobs):
  WRITE: bw=10.2MiB/s (10.7MB/s), 10.2MiB/s-10.2MiB/s (10.7MB/s-10.7MB/s), io=102MiB (107MB), run=10001-10001msec

Disk stats (read/write):
  sda: ios=1/66587, sectors=8/1543656, merge=0/100726, ticks=3/9681, in_queue=9685, util=36.33%
```
