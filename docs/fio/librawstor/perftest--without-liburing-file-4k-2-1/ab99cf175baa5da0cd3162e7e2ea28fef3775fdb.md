[&lt; back](..)

# perftest--without-liburing-file-4k-2-1

2026-12-28 18:04:56

refs/heads/fix/test-mirror-dynamic-ports

[ab99cf1](https://github.com/rawstor/librawstor/commit/ab99cf175baa5da0cd3162e7e2ea28fef3775fdb)

rw = randread, bs = 4k, iodepth = 2, numjobs = 1

```

randread: (groupid=0, jobs=1): err= 0: pid=18819: Mon Dec 28 18:01:10 2026
  read: IOPS=260k, BW=1015MiB/s (1064MB/s)(9.91GiB/10001msec)
    slat (nsec): min=1342, max=51186, avg=1615.39, stdev=393.53
    clat (nsec): min=4797, max=103974, avg=5891.22, stdev=772.81
     lat (nsec): min=6389, max=105607, avg=7506.61, stdev=874.93
    clat percentiles (nsec):
     |  1.00th=[ 5344],  5.00th=[ 5536], 10.00th=[ 5600], 20.00th=[ 5664],
     | 30.00th=[ 5728], 40.00th=[ 5792], 50.00th=[ 5792], 60.00th=[ 5856],
     | 70.00th=[ 5920], 80.00th=[ 5984], 90.00th=[ 6048], 95.00th=[ 6176],
     | 99.00th=[ 7392], 99.50th=[13504], 99.90th=[15552], 99.95th=[18048],
     | 99.99th=[22656]
   bw (  KiB/s): min=1033744, max=1045352, per=100.00%, avg=1039965.45, stdev=3530.50, samples=20
   iops        : min=258436, max=261338, avg=259991.30, stdev=882.55, samples=20
  lat (usec)   : 10=99.39%, 20=0.58%, 50=0.02%, 100=0.01%, 250=0.01%
  cpu          : usr=40.09%, sys=59.89%, ctx=70, majf=0, minf=36
  IO depths    : 1=0.0%, 2=100.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=2598612,0,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=2
randwrite: (groupid=1, jobs=1): err= 0: pid=18828: Mon Dec 28 18:01:10 2026
  write: IOPS=5625, BW=22.0MiB/s (23.0MB/s)(220MiB/10001msec); 0 zone resets
    slat (nsec): min=1672, max=230602, avg=3426.65, stdev=1751.90
    clat (usec): min=189, max=21398, avg=351.24, stdev=476.89
     lat (usec): min=191, max=21401, avg=354.67, stdev=476.90
    clat percentiles (usec):
     |  1.00th=[  217],  5.00th=[  229], 10.00th=[  239], 20.00th=[  258],
     | 30.00th=[  277], 40.00th=[  289], 50.00th=[  302], 60.00th=[  314],
     | 70.00th=[  330], 80.00th=[  355], 90.00th=[  408], 95.00th=[  515],
     | 99.00th=[ 1074], 99.50th=[ 1778], 99.90th=[ 7111], 99.95th=[11863],
     | 99.99th=[18482]
   bw (  KiB/s): min=18877, max=25488, per=100.00%, avg=22511.90, stdev=1832.00, samples=20
   iops        : min= 4719, max= 6372, avg=5627.95, stdev=458.03, samples=20
  lat (usec)   : 250=16.39%, 500=78.35%, 750=2.89%, 1000=1.19%
  lat (msec)   : 2=0.73%, 4=0.19%, 10=0.20%, 20=0.06%, 50=0.01%
  cpu          : usr=4.83%, sys=4.65%, ctx=51780, majf=0, minf=38
  IO depths    : 1=0.0%, 2=100.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=0,56258,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=2

Run status group 0 (all jobs):
   READ: bw=1015MiB/s (1064MB/s), 1015MiB/s-1015MiB/s (1064MB/s-1064MB/s), io=9.91GiB (10.6GB), run=10001-10001msec

Run status group 1 (all jobs):
  WRITE: bw=22.0MiB/s (23.0MB/s), 22.0MiB/s-22.0MiB/s (23.0MB/s-23.0MB/s), io=220MiB (230MB), run=10001-10001msec

Disk stats (read/write):
  nvme0n1: ios=1/128073, sectors=8/2771464, merge=0/212607, ticks=52/17734, in_queue=17786, util=36.91%
```
