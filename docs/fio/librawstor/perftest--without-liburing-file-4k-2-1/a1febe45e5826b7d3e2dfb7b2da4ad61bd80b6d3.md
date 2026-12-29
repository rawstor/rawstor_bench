[&lt; back](..)

# perftest--without-liburing-file-4k-2-1

2026-12-29 17:47:26

refs/heads/mds-pg/03-dbpool-ha

[a1febe4](https://github.com/rawstor/librawstor/commit/a1febe45e5826b7d3e2dfb7b2da4ad61bd80b6d3)

rw = randread, bs = 4k, iodepth = 2, numjobs = 1

```

randread: (groupid=0, jobs=1): err= 0: pid=2724: Tue Dec 29 17:46:32 2026
  read: IOPS=256k, BW=999MiB/s (1048MB/s)(9995MiB/10001msec)
    slat (nsec): min=1542, max=98234, avg=1688.10, stdev=515.17
    clat (usec): min=3, max=1207, avg= 5.88, stdev= 1.49
     lat (usec): min=6, max=1209, avg= 7.57, stdev= 1.60
    clat percentiles (nsec):
     |  1.00th=[ 5344],  5.00th=[ 5472], 10.00th=[ 5536], 20.00th=[ 5600],
     | 30.00th=[ 5664], 40.00th=[ 5728], 50.00th=[ 5792], 60.00th=[ 5792],
     | 70.00th=[ 5856], 80.00th=[ 5920], 90.00th=[ 6048], 95.00th=[ 6176],
     | 99.00th=[ 8768], 99.50th=[14784], 99.90th=[17792], 99.95th=[23936],
     | 99.99th=[32128]
   bw (  KiB/s): min=1008384, max=1049328, per=100.00%, avg=1023968.25, stdev=9657.34, samples=20
   iops        : min=252096, max=262332, avg=255991.95, stdev=2414.33, samples=20
  lat (usec)   : 4=0.01%, 10=99.26%, 20=0.66%, 50=0.08%, 100=0.01%
  lat (usec)   : 250=0.01%
  lat (msec)   : 2=0.01%
  cpu          : usr=50.65%, sys=49.32%, ctx=58, majf=0, minf=36
  IO depths    : 1=0.0%, 2=100.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=2558641,0,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=2
randwrite: (groupid=1, jobs=1): err= 0: pid=2732: Tue Dec 29 17:46:32 2026
  write: IOPS=4317, BW=16.9MiB/s (17.7MB/s)(169MiB/10001msec); 0 zone resets
    slat (nsec): min=1954, max=52848, avg=5169.07, stdev=1971.62
    clat (usec): min=245, max=30276, avg=456.56, stdev=455.33
     lat (usec): min=249, max=30283, avg=461.73, stdev=455.36
    clat percentiles (usec):
     |  1.00th=[  293],  5.00th=[  318], 10.00th=[  334], 20.00th=[  359],
     | 30.00th=[  379], 40.00th=[  400], 50.00th=[  420], 60.00th=[  441],
     | 70.00th=[  469], 80.00th=[  502], 90.00th=[  562], 95.00th=[  619],
     | 99.00th=[  865], 99.50th=[ 1483], 99.90th=[ 4080], 99.95th=[ 6259],
     | 99.99th=[27919]
   bw (  KiB/s): min=15607, max=18752, per=100.00%, avg=17278.00, stdev=793.81, samples=20
   iops        : min= 3901, max= 4688, avg=4319.40, stdev=198.52, samples=20
  lat (usec)   : 250=0.01%, 500=79.40%, 750=18.82%, 1000=1.09%
  lat (msec)   : 2=0.25%, 4=0.32%, 10=0.07%, 20=0.02%, 50=0.02%
  cpu          : usr=6.14%, sys=4.78%, ctx=38029, majf=0, minf=36
  IO depths    : 1=0.0%, 2=100.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=0,43179,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=2

Run status group 0 (all jobs):
   READ: bw=999MiB/s (1048MB/s), 999MiB/s-999MiB/s (1048MB/s-1048MB/s), io=9995MiB (10.5GB), run=10001-10001msec

Run status group 1 (all jobs):
  WRITE: bw=16.9MiB/s (17.7MB/s), 16.9MiB/s-16.9MiB/s (17.7MB/s-17.7MB/s), io=169MiB (177MB), run=10001-10001msec

Disk stats (read/write):
  sda: ios=2/101298, sectors=16/2374320, merge=0/159959, ticks=1/17007, in_queue=17008, util=34.65%
```
