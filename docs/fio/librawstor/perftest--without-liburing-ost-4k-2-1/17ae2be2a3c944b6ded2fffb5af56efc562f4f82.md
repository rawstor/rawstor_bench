[&lt; back](..)

# perftest--without-liburing-ost-4k-2-1

2026-12-27 23:41:20

refs/heads/worktree-fix-tests-nofile-limit

[17ae2be](https://github.com/rawstor/librawstor/commit/17ae2be2a3c944b6ded2fffb5af56efc562f4f82)

rw = randread, bs = 4k, iodepth = 2, numjobs = 1

```

randread: (groupid=0, jobs=1): err= 0: pid=18064: Sun Dec 27 23:17:07 2026
  read: IOPS=31.0k, BW=121MiB/s (127MB/s)(1210MiB/10001msec)
    slat (nsec): min=548, max=76445, avg=2994.76, stdev=1374.64
    clat (usec): min=21, max=2356, avg=61.17, stdev=17.67
     lat (usec): min=23, max=2359, avg=64.16, stdev=17.40
    clat percentiles (usec):
     |  1.00th=[   26],  5.00th=[   29], 10.00th=[   40], 20.00th=[   50],
     | 30.00th=[   56], 40.00th=[   58], 50.00th=[   61], 60.00th=[   65],
     | 70.00th=[   69], 80.00th=[   75], 90.00th=[   81], 95.00th=[   87],
     | 99.00th=[  103], 99.50th=[  112], 99.90th=[  145], 99.95th=[  174],
     | 99.99th=[  225]
   bw (  KiB/s): min=112560, max=150312, per=100.00%, avg=124020.65, stdev=8867.81, samples=20
   iops        : min=28140, max=37578, avg=31005.00, stdev=2216.96, samples=20
  lat (usec)   : 50=20.81%, 100=77.91%, 250=1.28%, 500=0.01%
  lat (msec)   : 4=0.01%
  cpu          : usr=33.79%, sys=26.69%, ctx=148543, majf=0, minf=36
  IO depths    : 1=0.0%, 2=100.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=309868,0,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=2
randwrite: (groupid=1, jobs=1): err= 0: pid=18081: Sun Dec 27 23:17:07 2026
  write: IOPS=2558, BW=9.99MiB/s (10.5MB/s)(99.9MiB/10001msec); 0 zone resets
    slat (nsec): min=860, max=75070, avg=7833.24, stdev=4257.84
    clat (usec): min=411, max=27543, avg=772.74, stdev=460.27
     lat (usec): min=418, max=27552, avg=780.58, stdev=460.44
    clat percentiles (usec):
     |  1.00th=[  529],  5.00th=[  570], 10.00th=[  594], 20.00th=[  635],
     | 30.00th=[  668], 40.00th=[  693], 50.00th=[  725], 60.00th=[  758],
     | 70.00th=[  799], 80.00th=[  873], 90.00th=[  979], 95.00th=[ 1074],
     | 99.00th=[ 1270], 99.50th=[ 1483], 99.90th=[ 5669], 99.95th=[ 9110],
     | 99.99th=[23725]
   bw (  KiB/s): min= 8865, max=11264, per=100.00%, avg=10237.35, stdev=725.62, samples=20
   iops        : min= 2216, max= 2816, avg=2559.25, stdev=181.44, samples=20
  lat (usec)   : 500=0.34%, 750=58.30%, 1000=32.65%
  lat (msec)   : 2=8.43%, 4=0.14%, 10=0.09%, 20=0.02%, 50=0.02%
  cpu          : usr=6.47%, sys=4.95%, ctx=21922, majf=0, minf=36
  IO depths    : 1=0.0%, 2=100.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=0,25583,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=2

Run status group 0 (all jobs):
   READ: bw=121MiB/s (127MB/s), 121MiB/s-121MiB/s (127MB/s-127MB/s), io=1210MiB (1269MB), run=10001-10001msec

Run status group 1 (all jobs):
  WRITE: bw=9.99MiB/s (10.5MB/s), 9.99MiB/s-9.99MiB/s (10.5MB/s-10.5MB/s), io=99.9MiB (105MB), run=10001-10001msec

Disk stats (read/write):
  nvme0n1: ios=25/59106, sectors=1184/1218472, merge=0/87260, ticks=7/16251, in_queue=16262, util=33.15%
```
