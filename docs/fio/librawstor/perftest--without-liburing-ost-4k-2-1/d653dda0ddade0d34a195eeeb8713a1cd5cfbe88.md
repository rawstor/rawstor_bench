[&lt; back](..)

# perftest--without-liburing-ost-4k-2-1

2026-12-10 21:57:15

refs/heads/ref/nil-account-owner

[d653dda](https://github.com/rawstor/librawstor/commit/d653dda0ddade0d34a195eeeb8713a1cd5cfbe88)

rw = randread, bs = 4k, iodepth = 2, numjobs = 1

```

randread: (groupid=0, jobs=1): err= 0: pid=17219: Thu Dec 10 21:56:48 2026
  read: IOPS=17.4k, BW=68.2MiB/s (71.5MB/s)(682MiB/10001msec)
    slat (nsec): min=641, max=53214, avg=5360.76, stdev=2325.45
    clat (usec): min=43, max=3166, avg=108.01, stdev=26.69
     lat (usec): min=46, max=3172, avg=113.38, stdev=27.00
    clat percentiles (usec):
     |  1.00th=[   63],  5.00th=[   79], 10.00th=[   85], 20.00th=[   93],
     | 30.00th=[   98], 40.00th=[  103], 50.00th=[  108], 60.00th=[  113],
     | 70.00th=[  118], 80.00th=[  123], 90.00th=[  133], 95.00th=[  141],
     | 99.00th=[  159], 99.50th=[  167], 99.90th=[  196], 99.95th=[  215],
     | 99.99th=[  938]
   bw (  KiB/s): min=66168, max=74856, per=100.00%, avg=69829.50, stdev=2177.48, samples=20
   iops        : min=16542, max=18714, avg=17457.30, stdev=544.36, samples=20
  lat (usec)   : 50=0.08%, 100=34.58%, 250=65.32%, 500=0.01%, 750=0.01%
  lat (usec)   : 1000=0.01%
  lat (msec)   : 2=0.01%, 4=0.01%
  cpu          : usr=36.48%, sys=37.43%, ctx=93475, majf=0, minf=45
  IO depths    : 1=0.0%, 2=100.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=174502,0,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=2
randwrite: (groupid=1, jobs=1): err= 0: pid=17226: Thu Dec 10 21:56:48 2026
  write: IOPS=3624, BW=14.2MiB/s (14.8MB/s)(142MiB/10001msec); 0 zone resets
    slat (nsec): min=852, max=50103, avg=9581.88, stdev=4242.20
    clat (usec): min=334, max=7758, avg=540.56, stdev=196.99
     lat (usec): min=342, max=7771, avg=550.15, stdev=196.64
    clat percentiles (usec):
     |  1.00th=[  375],  5.00th=[  400], 10.00th=[  412], 20.00th=[  437],
     | 30.00th=[  453], 40.00th=[  469], 50.00th=[  490], 60.00th=[  510],
     | 70.00th=[  537], 80.00th=[  627], 90.00th=[  750], 95.00th=[  807],
     | 99.00th=[ 1090], 99.50th=[ 1582], 99.90th=[ 2442], 99.95th=[ 2671],
     | 99.99th=[ 7439]
   bw (  KiB/s): min=13840, max=15048, per=100.00%, avg=14503.15, stdev=331.58, samples=20
   iops        : min= 3460, max= 3762, avg=3625.75, stdev=82.96, samples=20
  lat (usec)   : 500=56.06%, 750=33.96%, 1000=8.68%
  lat (msec)   : 2=1.05%, 4=0.24%, 10=0.02%
  cpu          : usr=10.15%, sys=10.65%, ctx=30996, majf=0, minf=36
  IO depths    : 1=0.0%, 2=100.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=0,36247,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=2

Run status group 0 (all jobs):
   READ: bw=68.2MiB/s (71.5MB/s), 68.2MiB/s-68.2MiB/s (71.5MB/s-71.5MB/s), io=682MiB (715MB), run=10001-10001msec

Run status group 1 (all jobs):
  WRITE: bw=14.2MiB/s (14.8MB/s), 14.2MiB/s-14.2MiB/s (14.8MB/s-14.8MB/s), io=142MiB (148MB), run=10001-10001msec

Disk stats (read/write):
  sda: ios=0/88223, sectors=0/2027904, merge=0/141554, ticks=0/12117, in_queue=12117, util=29.36%
```
