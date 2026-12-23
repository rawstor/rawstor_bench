[&lt; back](..)

# perftest--without-liburing-file-4k-2-1

2026-12-23 12:19:43

refs/heads/fix/resync-across-close

[c7ef82f](https://github.com/rawstor/librawstor/commit/c7ef82ff4fa6ffc79df76c4cb1ce86c6c742f8ce)

rw = randread, bs = 4k, iodepth = 2, numjobs = 1

```

randread: (groupid=0, jobs=1): err= 0: pid=17483: Wed Dec 23 12:09:30 2026
  read: IOPS=260k, BW=1017MiB/s (1066MB/s)(9.93GiB/10001msec)
    slat (nsec): min=1503, max=335146, avg=1633.39, stdev=534.66
    clat (usec): min=4, max=339, avg= 5.82, stdev= 1.06
     lat (usec): min=6, max=351, avg= 7.45, stdev= 1.23
    clat percentiles (nsec):
     |  1.00th=[ 5280],  5.00th=[ 5408], 10.00th=[ 5472], 20.00th=[ 5536],
     | 30.00th=[ 5600], 40.00th=[ 5664], 50.00th=[ 5728], 60.00th=[ 5792],
     | 70.00th=[ 5792], 80.00th=[ 5920], 90.00th=[ 6048], 95.00th=[ 6176],
     | 99.00th=[ 8640], 99.50th=[15040], 99.90th=[20608], 99.95th=[24960],
     | 99.99th=[30848]
   bw (  KiB/s): min=1029811, max=1057827, per=100.00%, avg=1041848.60, stdev=6899.61, samples=20
   iops        : min=257452, max=264458, avg=260462.15, stdev=1725.12, samples=20
  lat (usec)   : 10=99.29%, 20=0.61%, 50=0.10%, 100=0.01%, 250=0.01%
  lat (usec)   : 500=0.01%
  cpu          : usr=47.70%, sys=52.28%, ctx=70, majf=0, minf=36
  IO depths    : 1=0.0%, 2=100.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=2603225,0,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=2
randwrite: (groupid=1, jobs=1): err= 0: pid=17571: Wed Dec 23 12:09:30 2026
  write: IOPS=4209, BW=16.4MiB/s (17.2MB/s)(164MiB/10001msec); 0 zone resets
    slat (nsec): min=1803, max=40435, avg=4638.99, stdev=1947.99
    clat (usec): min=249, max=37682, avg=468.92, stdev=339.13
     lat (usec): min=252, max=37686, avg=473.56, stdev=339.15
    clat percentiles (usec):
     |  1.00th=[  306],  5.00th=[  334], 10.00th=[  351], 20.00th=[  375],
     | 30.00th=[  396], 40.00th=[  416], 50.00th=[  437], 60.00th=[  457],
     | 70.00th=[  482], 80.00th=[  515], 90.00th=[  578], 95.00th=[  652],
     | 99.00th=[  963], 99.50th=[ 1565], 99.90th=[ 3359], 99.95th=[ 3851],
     | 99.99th=[13042]
   bw (  KiB/s): min=14632, max=18260, per=100.00%, avg=16847.65, stdev=977.99, samples=20
   iops        : min= 3658, max= 4565, avg=4211.85, stdev=244.49, samples=20
  lat (usec)   : 250=0.01%, 500=75.82%, 750=21.71%, 1000=1.57%
  lat (msec)   : 2=0.50%, 4=0.36%, 10=0.03%, 20=0.01%, 50=0.01%
  cpu          : usr=5.53%, sys=4.87%, ctx=38276, majf=0, minf=36
  IO depths    : 1=0.0%, 2=100.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=0,42102,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=2

Run status group 0 (all jobs):
   READ: bw=1017MiB/s (1066MB/s), 1017MiB/s-1017MiB/s (1066MB/s-1066MB/s), io=9.93GiB (10.7GB), run=10001-10001msec

Run status group 1 (all jobs):
  WRITE: bw=16.4MiB/s (17.2MB/s), 16.4MiB/s-16.4MiB/s (17.2MB/s-17.2MB/s), io=164MiB (172MB), run=10001-10001msec

Disk stats (read/write):
  sda: ios=1/103195, sectors=8/2431528, merge=0/171121, ticks=0/16676, in_queue=16678, util=33.86%
```
